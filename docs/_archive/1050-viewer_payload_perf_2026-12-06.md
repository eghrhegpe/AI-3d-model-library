# 查看器首屏负载四刀：几何缓存、参考图缩略图、DPR 封顶、UV 停帧

> 一句话：参考图页原来一次拉 5.93MB 原图，模型页每次现算 4.13MB JSON；四刀都不改判据，实测参考图 5.93MB → 96KB、UV 几何 0.99s → 0.005s。
> 服役：证据
> 来源：用户「查看器用的代码性能如何，别告诉我加载预览图还不如加载模型」；`viewer_serve._uv_mesh` / `renderRefImg()` 实测。
> 状态：2026-12-06 落地；`TestViewerPayloadPerf` 6 条 + `TestUvPbrCompanion` 3 条通过。后续 compact 几何见第五节。

## 一、先量，再改

用 `千恋万花-朝武芳乃`「制服」当前服装做参考图页样本：

- 权威 4 张 + 推测 6 张 = **10 张原图，5.93MB**；`renderRefImg()` 的 `item()` 直接 `<img src="${it.url}">`，没有懒加载，也没有缩略图。
- 同一份 CSS 只把图显示到 170px 高；2K/4K 原图被浏览器按原尺寸解码。

UV 判读页同件 2K 私服：

- `/api/uvmesh` 冷请求 **0.99s / 4.13MB**；`_find_asset_glb_norm()` 单次递归 glob 约 **0.58s**，`_uv_pbr_maps()` 约 **0.18s**，GLB 本身解析约 **0.14s**。
- 4 张 PBR 合计 **2.33MB**；所以模型页不是天然比参考图轻，参考图页也不天然便宜。

结论：参考图页的主要成本是「多张全分辨率原图 + 无懒加载」，模型页的主要成本是「每次请求重找 GLB + 重拼 JSON」，两处都不改判据，可以分开治。

## 二、四刀

1. **`/api/uvmesh` 字节缓存**（`viewer_serve._uv_mesh_body`）
   - 键 `(adir, stem)` → `(glb, glb_sig, pbr_dir, pbr_sig, built_at, body_bytes)`；`glb_sig = (mtime_ns, size, ino)`。
   - 命中直接回已序列化 bytes，连 `json.dumps` 都不做；GLB 被覆盖（同路径）mtime/size 变即失效。
   - PBR 目录 mtime 变（新增/删除散图）也会失效；无 PBR 的条目 30s 内不重扫。
   - `_uv_glb_for()` 缓存「stem → GLB 路径」；缺失结果只缓存 15s，避免服务先起、后导出 GLB 时一直看不到。
   - 缓存上限 24 件，防 98 件 × 4MB 全驻留。

2. **`/api/thumb` 参考图缩略图**
   - `dir + rel + w`（默认 480，夹在 96–960）；Pillow 解码、`ImageOps.exif_transpose`、等比缩到 480px、WebP q82。
   - 内存 LRU 128 条，键含源图 `(mtime_ns, size)`；同一张图第二次直接复用 bytes。
   - 路径先走 `_asset_file` + `_is_inside`；只收 png/jpg/jpeg/webp；`_refimgs` 的 `rel` 带资产名前缀时自动剥掉。
   - 响应 `Cache-Control: no-store`：缩略图 URL 不带 mtime，⟳ 后同 URL 必须能拿新图。

3. **参考图 `<img>` 懒加载 + 异步解码**
   - `renderRefImg()` 的 `item()` 改为 `/api/thumb?...&w=480`，并加 `loading="lazy" decoding="async"`。
   - `data-full` 保留原图 URL；缩略图端点失败时 `onerror` 退回原图一次，再失败才红框，不静默空白。

4. **主舞台 DPR 封顶 + UV 隐藏停帧**
   - `stage3d.js`：`setPixelRatio(Math.min(devicePixelRatio, 2))`，与 `uv3d.js` 原有口径一致。
   - `app.js` 四象限的 CSS 宽度改除 `renderer.getPixelRatio()`，不再除未封顶的 `devicePixelRatio`，避免 3x 屏 scissor 错位。
   - `uv3d.js` 的 rAF 先 `requestAnimationFrame`，再判 `document.visibilityState === 'hidden' || canvas.offsetParent === null`，隐藏时一帧不画。

## 三、实测

| 项 | 改前 | 改后 |
|---|---:|---:|
| 参考图页 · 朝武制服 10 图 | 5.93MB 原图 | **96KB WebP**（约 1.6%） |
| 单张参考图缩略图（557KB 源） | — | 9.4KB，冷 **0.15s**，二次命中 0ms |
| `/api/uvmesh` 首请求 | 0.99s / 4.13MB | **0.99s**（仍要建一次） |
| `/api/uvmesh` 二次请求 | 0.99s | **0.005s**（HTTP 回环） |
| 主舞台 3x 屏片元量 | 9× CSS 像素 | **4×**（2x 封顶） |
| UV 3D 隐藏时 | 每帧 `render()` | **0 draw** |

## 四、验证与边界

- `TestViewerPayloadPerf`：UV 字节缓存命中/失效、缩略图 WebP + 缓存、参考图缩略图与懒加载静态契约、DPR 封顶、UV 隐藏门控，共 5 条。
- `TestUvPbrCompanion`：3 条既有 PBR 测试全过；`_uv_mesh` 返回 dict 的脚本直调路径不变。
- `viewer/viewer_serve.py` `py_compile`、`app.js`/`stage3d.js`/`uv3d.js` `node --check` 通过；临时服务 8199 实测 `/api/thumb` 200 `image/webp`、`/api/uvmesh` 两次 4,132,163 bytes 全同。
- 边界：缩略图首次仍需 Pillow 解码/编码（单张约 0.15s，10 张并发由线程分担）；无 Pillow 时 `/api/thumb` 回 500，前端退回原图；GLB 同路径覆盖能立即失效；「同 stem 新增另一个更优 GLB、旧路径仍在」不会自动切换（需重启/清缓存），也不做目录级全树指纹。

## 五、续刀：compact 几何与 UV 静止停帧（12-06 晚）

四刀之后 `/api/uvmesh` 的 **4.13MB JSON** 仍是判读页最大的单笔传输。继续压它，不动判据、不动 `_uv_mesh()` 的 dict 语义：

- **`?compact=1`**：`positions/uvs/indices` 改小端 Float32/Uint32 + base64；字段 `encoding="f32b64"`、`positions_b64`、`uvs_b64`、`indices_b64`。旧客户端不传 `compact` 仍拿原数组。
- 缓存键从 `(adir, stem)` 改成 `(adir, stem, bool(compact))`，两种格式各自缓存，互不串味。
- 前端 `uv3d.js` 的 `normalizeMeshData()` 在 `atob` 后直接建 `Float32Array/Uint32Array`，`uv.js` 判读页 URL 追加 `&compact=1`。
- `uv3d.js` 的 rAF 增加 `dirty`：`controls.update()` 返回未移动且场景未脏时连 `renderer.render()` 都不调；换几何、换标记、换选中岛、贴图异步到达、resize 都会置脏。

实测（同件 2K 私服，本机 HTTP）：

| 项 | 原数组 | compact |
|---|---:|---:|
| `/api/uvmesh` 响应 | 4,132,163 B | **1,760,303 B（-57.4%）** |
| 首请求（含冷查找，波动大） | 0.86s | **0.24s** |
| `_compact_uv_mesh` 编码 | `json.dumps` 52ms | **4ms**（编码后还要 dumps，但总量更小） |
| 顶点 / 三角读数 | 33,263 / 54,465 | **33,263 / 54,465** |

验证：`TestViewerPayloadPerf` 新增 compact 体积/字段/读数 1 条、UV 静止停帧与前端 compact URL 静态契约 1 条；全量 `test_regression` 324 条中 323 过，唯一失败仍是既有的 `bind/bind_views.py:'SHEET'` guardrail，与本次改动无关。

边界：compact 只服务判读页 three，脚本/旧页面仍走原数组；base64 有约 33% 文本膨胀，但比十进制 JSON 小；没有做二进制 `application/octet-stream` 端点，因为当前 1.76MB 已够用，再上二进制会把「旧客户端兼容」也一起换掉。
