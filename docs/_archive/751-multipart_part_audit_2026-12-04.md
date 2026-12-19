# 751 · 原生多部件的逐件审计——L0 结构闸 + UV/贴图聚合探针（2026-12-04）

> 摘要：`run.py multipart` 直读 GLB/OBJ：一层查格式引用闭合，一层出逐件 UV、UV 岛、贴图/POT/小图/draw call；莲 103 件 GLB 6,569 个 UV 岛与 OBJ 图集版 6,571 个 UV 岛对齐。
> 服役：证据
> 来源：本机实跑（莲两版 GLB + 合成 GLB 回归测试）
> 状态：2026-12-04

**触发**：用户追问「Tripo 原生拆件、每件有 UV 和贴图，CLI 怎么验证模型是否好用」，并提「Blender 转 OBJ 是不是又省一个转换」。
先说结论：**对这个问题，转 OBJ 是丢证据而不是省步骤**——`glb/glb_to_obj.py` 明确 `export_materials=False`（`docs/750` L45），
OBJ 只留静态几何 + UV，103 件各自的材料/贴图/PBR 槽恰好是要判的对象；且 FBX/OBJ 都没有 PBR 语义（`docs/114`）。
GLB 侧已有纯 Python 容器/accessor 单源 `glbchunk`（R9-F5/R16-F7），直接读它就是零转换。

---

## 一、命令与产物

```powershell
python _rigcheck\run.py multipart x.glb --out _rigcheck\reports\part\<资产>\<件>_multipart.json
python _rigcheck\run.py multipart x.obj --out _rigcheck\reports\part\<资产>\<件>_obj_multipart.json
python _rigcheck\tools/geometry/multipart_audit.py x.glb|x.obj --json 读数.json   # 探针直接入口
python _rigcheck\run.py selftest --only multipart             # 回归 12 项
```

退出码：`0` = L0 无 ERROR（成本判词 `DRAWCALL_BAD` 不算结构坏）；`1` = L0 有 ERROR；`2` = 用法错误。
`--out` 落的是全量 JSON（`rev` / `l0` / `parts[]` / `summary` / `codes` / `verdict_code`），stdout 只出人读摘要。

## 二、两层读数各管什么

| 层 | 检查 | 代表码 | 怎么读 |
|---|---|---|---|
| **L0 能不能加载** | GLB：asset.version、BIN/bufferView/accessor 越界、primitive POSITION/indices 类型与范围、material/texture/image/节点/场景引用闭合；OBJ：面索引范围、`mtllib`/`map_*` 文件闭合 | `ACCESSOR_OOR` / `INDEX_GE_VERTS` / `MATERIAL_OOR` / `TEXTURE_SOURCE_OOR` / `TEXTURE_MISSING` | ERROR → `l0.ok=false` + 退出码 1；WARN（`EXTERNAL_IMAGE`/`SPARSE_ACCESSOR`/`NON_TRI_MODE`）只提示 |
| **逐件贴图是否好用** | 件名（node）、顶点/三角、UV 层数、**逐件 UV 岛**、材质/槽位、baseColor 尺寸、2 的幂、外链、≤128² 小图、draw call | `NO_UV` / `NO_TEX` / `NON_POT` / `EXTERNAL_TEX` / `TINY_TEX` / `DRAWCALL_BAD` | 进 `verdict_code`，**不进 L0 退出码**——成本问题不是文件坏了 |

口径纪律（别把三件事混成一个分）：
- 逐件 UV 岛数是**事实读数**，不是 `docs/139` 的 200 采样闸（那闸只管「能不能本地取色」，对 6,569 UV 岛早爆表，中间档未标定，`docs/1006` D13）；
- UV 岛数算法与 `glb_uv_peek` 同源：`(世界位置, UV)` 角点 round(...,5) + 面邻接并查集，乘了 node 世界矩阵（`glbchunk.node_world_matrices`）；
- **观感密度（会糊 UV 岛 / px·m）本工具不算**，仍归 `glb_uv_peek`；本工具只出结构 + 成本判词；
- draw call 按 **primitive 数**计（GLB 里每个 primitive 一个 draw call），材质数单列；两者在原生拆件里常同时等于件数；
- `verdict_code` 不是 S3 闸门，不写 `asset.json`、不自动改交付状态。

复用而非重写：容器/accessor 走 `glbchunk`，贴图尺寸走 `glb_uv_peek.image_size`（含 2026-12-01a JPEG SOF 偏移修正），
PBR 槽位走 `glb_texture_peek.PBR_SLOTS`，draw call 阈值走 `rigcheck_util.UV_DRAWCALL_*`（20 / 50）。

## 三、莲实测（既是验收也是口径对拍）

`rigcheck-assets/永不枯萎的世界与终焉之花-莲/常服/生成源（tripo3d-p2）/原始/莲-水手服三角面_贴图.glb`：

| 读数 | 值 | 对照 |
|---|---:|---|
| node / mesh / mesh 内 primitive | 104（ROOT + 103 件）/ 103 / 每 mesh 1 | 与 Tripo 原生 `tripo_part_N` 一致 |
| L0 | errors=0 warnings=0 | 103 材质/103 贴图引用全闭合 |
| 每件 UV | 103/103 有 `TEXCOORD_0` | 已拆分 GLB 那版 0/103（只有 POSITION/NORMAL） |
| **UV 岛合计** | **6,569** | `docs/701` §三的 6,569 **逐位相同** |
| 贴图尺寸分布 | 32²×55、64²×22、128²×11、256²×9、512²×3、1024²×3 | `docs/701`「55 件 32²、88 件 ≤128²」复现 |
| draw call / 材质 | 103 / 103 | `docs/139` 手写的 `DRAWCALL_BAD` 现在由 CLI 自动出 |
| POT / 外链 | 0 / 0 | 全内嵌、全 2 的幂 |
| 显存 | ≈5.3 MB（RGBA8） | 小图虽多但总 texel 不大——问题是**调用数**不是显存 |
| 判词 | `DRAWCALL_BAD` + `TINY_TEX` | 与 `ADR-002` 翻图集指针的既有结论同向 |

典型极端件：`tripo_part_99` 4 顶点 / 2 三角 / 32² 图；`tripo_part_90` 3 顶点 / 1 三角 / 32² 图。
这类件在整模“焊后连通块 67 块”口径里根本没有位置——再次印证 `docs/119` 的语义件 ≠ 几何连通块。

## 三·补 · 同一资产的 OBJ 图集版也能测（`docs/751` 追问）

`rigcheck-assets/永不枯萎的世界与终焉之花-莲/常服/生成源（tripo3d-p2）/贴图生成（2Kpbr）/莲-水手服-v1-2kpbr.obj`
——探针同样吃 `.obj`（按 `o` 分件、MTL 解析 `map_*`、UV 岛数复用 `uv_peek.uv_island_labels`）：

| 读数 | 值 | 说明 |
|---|---:|---|
| `o` / `usemtl` | 103 / 103 行**同一个** `Material` | 原生 103 件被收进单材质图集版，正是 `ADR-002` 的翻指针形态 |
| L0 | **2 ERROR** | `map_Ns` 与 `map_refl` 指向旧 `tripo_convert_*` 文件，同目录不存在；`map_Pr`/`map_Pm` 指向的 2K 图在盘 |
| 贴图 | 4×2048²、全 POT | basecolor/metallic/roughness/normal 齐；显存≈16 MB（RGBA8 解码） |
| UV 岛 | **6,571** | 与 `uv_peek` 实测 6,571 **逐位相同**（原生逐件小图版是 6,569，两者不是同一份 UV 布局，别混读） |
| 拓扑 | 25,557v / 48,273f；焊后 67 壳 | `obj_peek`：103 原始连通块、3,332 边界边；与 GLB 的 67 几何连通块同口径 |
| 判词 | `L0_ERROR` + `MISSING_TEX_FILE` + `DRAWCALL_BAD` | 103 个 mesh 对象仍=103 draw call；**收材质不等于收对象**，要真降到 1 得走 GLB 合并 primitive |

这条实证回答了「OBJ 是不是省一个转换」：**测几何/UV 可以，测逐件贴图闭合正好要在 OBJ 上查 MTL 断链**；
GLB 版能把材料/贴图内嵌闭合，OBJ 版反而暴露了 2 条悬空贴图指针。两版互补，不能互相冒充。

## 四、边界与后续

- 不是 Khronos glTF-Validator 的替代品：不查 KHR 扩展语义、shader、法线/切线合法性、draco 解码；
  要「规范全量合法」仍需外部 validator。本工具定位是**项目自有闸 + 逐件读数聚合**。
- 展示方式（`docs/141` F3「分件预期」tab）**已接**（2026-12-04 第二批）：后端 `viewer_serve._multipart_for`
  按变体 stem 挂 `<stem>_multipart.json` / `<stem>_obj_multipart.json`（候选按扩展名对齐，OBJ 变体
  先试 obj 契约——同名 stem 双契约并存时错序会让 OBJ 挂上 GLB 读数）到 `/api/partmap` 的
  `variants[].multipart` **独立键**（白模 `parts[]` 是 part_peek 口径，两套判词别混）；前端
  `js/multipart_join.js` 纯函数按**件号** join 白模表与 multipart 表，跨表行带**顶点数守卫**
  （顶点数对不上显式「件序未对齐」，别把别件的 UV/贴图当本件读）。汇总头含判词/L0/rev/源件。
  UV 页密度轨仍走 `glb_uv_peek`，本块只组装不判。实测：莲贴图 GLB（DRAWCALL_BAD/6,569 UV 岛）与
  OBJ 图集版（L0_ERROR/6,571 UV 岛）各自挂对、判词独立。
- 若后续要给莲这类件定「拆分质量分」，先拍口径：语义件（103）还是几何连通块（67）；
  本工具的 `parts[]` 只提供读数，不替这个决定（同 `docs/139` 三问分治）。

## 五、回归

`_rigcheck/tests/test_multipart_audit.py` 合成 2 部件 GLB（A 带 UV+32² 贴图、B 裸件）钉：
逐件 UV 岛数=1 / drawcall=primitive 数 / `TINY_TEX` / `NO_UV` / `NO_TEX` / 材质越界出 `L0_ERROR` /
索引≥顶点数出 `INDEX_GE_VERTS` / 坏头退出码 1 / 合法件退出码 0；OBJ 侧另钉 `o` 分件、
逐件 UV 岛数、`MISSING_TEX_FILE` 与 32² 小图；两路 summary 均带 `rev`/`file` 溯源（2026-12-04 第二批，
顺带钉住一个真 bug：PBR 槽循环 `for slot, path, _desc in PBR_SLOTS` 曾把函数参数 `path`（输入
文件路径）遮蔽成槽路径，summary.file 被写成 `['occlusionTexture']`——循环变量已改 `slot_path`）。
挂接侧：`tests/test_regression.py` 钉 `_multipart_for` 的 stem/扩展名候选序/独立键（OBJ 变体不得挂上
同名 GLB 读数）、`_partmap` 必须写 `e["multipart"]`；`defect_viewer/js/multipart_join.test.mjs`
钉件号 join 三口径（对齐/顶点数不等/单侧缺件）、chip 渲染与汇总头，进 selftest 的 viewer JS 闸。
全量 selftest 48/48 通过（2026-12-04 第二批后）。

## 参考

`docs/750`（OBJ 库定位）、`docs/171`（OBJ 无 UV/分件两假设证伪）、`docs/114`（格式选型）、
`docs/119`/`docs/1003`（拆件策略）、`docs/139`/`docs/701`/`docs/1006`（UV 三问与量级）、`ADR-002`（莲图集指针）。
