# 140 — 控制台三教程对照质疑（2026-11-29）

承接 `105-defect_viewer_2026-11-28.md`（A+B 融合定稿、信息流审计、后端审计）。本轮让三个子代理
分别对照 `010`（贴图阶段）、`011`（rigfit 绑前预检）、`014`（像素对齐贴图）教程，质疑控制台
功能分区是否脱离常见攻略步骤、各功能关键实用性、功能兼容性。

## 结论：功能分区成立

控制台定位是**「闸门后质检」视角**（结构→绑定→形变→动作四条闸门之后的观察面），生成侧步骤
（炼手办图、喂 Tripo、岛数治理）住在教程与网页端，不进控制台——这与 `docs/004`、`107` 的
两条口径分工一致。五个 pane（资产总览/进门分析/缺陷定位/数据源/口径速查）与 010/011/014
的常见攻略动线对得上：进门查 → 出数据 → 看缺陷 → 查口径。

## 采纳（共识项）

| 项 | 动作 | 依据 |
|---|---|---|
| 连通块≠UV岛 | UV 预览标题改「UV 预览（贴图底 + 连通块着色≠UV岛）」+ 悬浮注释 | 岛数闸门（200）只认 `uv_peek`；连通块着色只是碎块诊断可视化，两者不能混称 |
| 贴图边长 2 的幂 | 后端 `_tex_dims()`（PNG IHDR / JPEG SOF 头解析）+ defect_meta `tex_dims`；数据源卡与 UV 面板显示 `贴图 W×H（2 的幂 ✓ / ⚠ 非 2 的幂，mipmap 不生效）` | `014` §贴图边长硬门槛 |
| 口径速查页桥接三教程 | pane-help 重写：控制台定位声明 + 闸门口径（gate=身高×0.9%、接缝分类、岛数 200、连通块≠岛、2 的幂）+ 教程链路桥接（010 贴图阶段 / 011 rigfit / 014 像素对齐） | 防止控制台读数被脱离口径误读 |

## 拒绝（单票/冲突/过度工程）

- 011 节点图指针进控制台（单票，教程归教程）
- intake 加 P2/quad 面预检（需新探针能力，等真实需求）
- UV 面板独立成 pane（与缺陷定位同视角，平铺反而藏）

## 途中事故：模块未闭合括号 → 整页假死（教训）

改 drawUV 加 `fetch('/api/datasources')` 贴图分辨率块时，外层 `if (tex) {` 没闭合、又重复开一个
同名块 → module 整体语法错误 → **模块不执行、无报错弹到 UI，页面保持 HTML 静态「加载中…」**
（pills 全 "—"、抽屉/画布全空）。`window.__errs` 钩子会随 reload 丢失，抓不到。

排查手法（复用价值）：把内联 module 抽出来 `node --input-type=module --check`，再写 15 行
括号深度扫描器（跳过字符串/模板字面量）逐行报 depth，定位到未闭合块。

**规矩**：改 index.html 的内联模块后必须过一次 `node --check` 再进浏览器验；「页面停在加载中」
先怀疑语法错误，别先怀疑网络。

## 根治：module 抽出为 app.js（同日）

内联 module 是语法工具（`node --check`/tsc/Biome/编辑器）都摸不到的盲区——上述事故的真正根因。
处置：抽成 `_rigcheck/defect_viewer/app.js`（约 30 KB），index.html 只留
`<script type="module" src="app.js">`。**仍是零构建**（无打包器无框架，浏览器直接 ESM），
但从此 `node --check app.js` 一条命令语法把关；`tsc --allowJs --checkJs --noEmit` 也能跑
（剩余报错全是 DOM 收窄噪音如 `dataset` on `Element`，真手误如 `getElmentById` 照抓）。
**决定不上 TS**：750 行 DOM 胶水，类型成本值不回，且与仓库「零构建 vanilla」方向冲突。
拆分后浏览器终验：pills/抽屉/画布/stats 全部正常。

## 数据源下拉混入非缺陷读数（同日补，用户报告「为啥显示 json」）

`/api/datasources` 扩 glob 后 `ref_overlay_*`/`*_peek`/`rigfit` 等 B 层读数也进下拉，但它们没有
网格快照——`defect_meta` 读出「0姿态·最坏0mm」误导，点开更是白屏（ref_overlay 无 `triangles`，
`.flat()` 直接炸模块静默死，stats 永远停在「正在加载数据…」）。三层修：

1. **后端 `kind` 标记**：defect / overlay / intake / misc，datasources 每项带 `kind`
2. **下拉/卡片改标签**：非 defect 项显示「〔轮廓对照读数·不可渲染〕」，不再冒充「0姿态·最坏0mm」；
   点卡片有 confirm 提示
3. **前端守卫**：加载后 `positions/triangles/edges/uvs/...` 缺键全归一化为空数组（geometry 代码不再炸），
   stats 对无网格数据显示「⚠ 这不是缺陷导出…」说明而非一屏 NaN

教训：给下拉扩类目时，「能列出来」≠「能渲染」——schema 不同的 json 进同一个渲染管线必须先分型。

### 衍生 bug：下拉与 3D 信息打架（用户截图实锤）

选资产丛雨后，下拉显示 `ref_overlay_congyu_sym_animated.json`、stats/3D 却是 `unicorn_tripo` 的数据。
两个根因：①资产→缺陷数据的前缀回退匹配没过滤 kind（overlay 件被当成丛雨的 defect）；②
`setAsset` 在 URL 恢复（jump=null）时也执行 `srcsel.value = match.file`——**下拉被偷换、DATA 没换**，
两处信息从此各说各话。修：srcsel 只如实反映已加载 DATA（永不偷换）；匹配只在 kind=defect 里找；
jump='defect' 才导航，资产卡「缺陷定位」按钮同修。复现场景实测：选丛雨时下拉保持 unicorn_tripo
如实显示，抽屉点丛雨正确导航到 `defect_congyu_textured.json`。

- pills `PASS 0 | 超标 8 | 缺文件 4 | 红 0`，抽屉 12 项，`window.setAsset` function
- 数据源卡：`defect_unicorn_tripo.json … 1贴图 · 贴图 4096×4096 · 127.93mm`（tripo 件 pow2 ✓；
  碧蓝两份 textures b64 为空 → dims=null 正确跳过）
- UV 面板（tripo 数据源）：底部标签 `贴图 4096×4096（2 的幂 ✓）`，画布中心采样为贴图像素非背景色
- pane-help：801 字符，010/011/014 桥接与「闸门后质检」定位声明齐备

---

# 附录：预览器定位与局限性分析（2026-11-29 用户点题，同日收尾）

## 定位一句话

defect 面板**不是模型预览器，是探针读数的空间索引**。数据流：`blender -b defect_export`（重算姿态
读数 + 导出 rest 快照网格）→ `defect_*.json` → three.js 只把读数画回网格——**全程不解析
GLB/OBJ/.blend**。角色 = 四闸门质检的定位层，与 shots（观感层）、probe（数值层）互补。
当「预览器」用会系统性误读：画面是读数的投影，不是读数的来源。

明确不是的（各有替代路径）：数值权威（JS 不算指标，数字只认 `blender -b`）、观感裁定（粘土材质
无 PBR/描边，观感走 `shots`/`bl_bridge`）、通用模型查看器（AGENTS：本机已有 blender，勿重复搭建）。

## 局限性清单（按层）

| 层 | 局限 |
|---|---|
| 数据模型 | 超线边画在 rest 网格、数值是变形态（看不到变形后形态，X光/热力仅缓解）；severity 只覆盖导出 top-N 姿态非全包络；**动作闸门 3D 无落点**（缺 anim 帧级定位，只有资产卡 sparkline）；贴图 >8MB 不内嵌、不上 3D 网格 |
| 合同 | defect.json 是导出时点快照，换线后过期仍靠人纪律；R13 已把资产归属改为源路径段 + 同资产完整 GLB stem，并让探针失配显式返回，但 defect/animdefect 仍平铺，跨资产同名覆盖风险未消 |
| 渲染/服务 | WebGL2 + 必须走 http；8MB 级 JSON fetch+parse 首屏成本；`/api/defect` 只收 .glb 且同步 1–3 分钟 |

真实缺口排序：**动作帧级定位 > 变形态可视化 > 贴图上 3D**，其余是数据新鲜度纪律。

> **2026-11-30 R13 后续**：动作帧级定位已由 `anim_defect_export.py` 接入查看器（`506`）；
> 资产↔读数匹配、探针失配提示、gate 单源与状态字段富化也已落地。当前剩余边界看
> `docs/105` §「R13 代码设计修复与剩余边界」，逐条证据看锐评台账，不再沿用本节的旧局限描述。

## 实现层两洞修复（分析中实锤，同日修 + 终验）

1. **「退化 UV 三角减细」从未生效**：`index.html` drawUV 叉积第二项写成 `(u2-v0)*(v1-v0)`
   （应为 `(v1-v0)*(u2-u0)`）且模条件写反（`t%997===0` 时才 continue，命中率 1/997）。
   改为正确叉积 `Math.abs(area2) < 1e-9 && t % 997 !== 0`（退化三角每 997 留 1 示意）。
2. **img.src 二次赋值**：先按 png mime 赋 src（已触发加载）再按 b64 头改 jpeg，靠浏览器取消
   前次请求兜底。改为按 `b64[0..1]` 一次定 mime、单次赋值。
3. 修复流程按 105b 规矩：抽内联 module 过 `node --check`（Node 24 已不接受 `--input-type`
   配文件路径，靠 `.mjs` 扩展名判模块语法即可）→ 浏览器终验。

## 终验读数（unicorn_tripo 数据源，2026-11-29）

- pills `PASS 0 | 超标 8 | 缺文件 4 | 红 0`、asset 选择器 12 项、姿态列表 13 条 ×gate pill 全渲
- UV 面板：勾选后 display block，底标签 `贴图 4096×4096（2 的幂 ✓）`；画布中心采样
  `[159,177,217]`、角部 `[238,190,141]`，均为贴图实际像素（背景色是 `[11,13,16]`）——
  证明修正后的单次 mime 赋值成功解码贴图
- 3D 叠加：def 线 5,161 条 / seam 线 2,600 条在画布，屏幕截图存档（UV 花纹 + 热力叠加可见）

附：IAB 浏览器对 `getByRole/label` 之外的 CSS id 定位器解析异常（`input#tUv` 直接超时），
终验改用页面内 evaluate 触发 change 事件并读状态；此为该测试环境的定位器怪癖，与页面代码无关。

## 变形态可视化：数据合同扩展落地（2026-11-29 同一缺口收尾）

局限性清单里排第二的缺口「变形态可视化缺失」——超线读数画在 rest 静止网格上，看不到旋转/形变后的
真实形态。解决路径经论证**不读 Blender 源码、不引入 GLB 加载器**：`defect_export.py` 的形变姿态循环里
`posed = evaluate_positions(meshes, dg)` 早已算出蒙皮形变后的世界坐标（只是只用了边长增量就丢弃）。

**改动（导出端 + viewer 端，零新依赖）：**

1. **`defect_export.py`**：新增 `--posed-poses N`（默认 3，0=不带）。姿态循环里把每个导出姿态的
   `posed` 位置做与 rest **同一套** Z-up→Y-up 转换、按同一顶点偏移 `voff` 拼好，挂到该姿态记录的
   `posed_positions`；排序后剥掉前 N 之外的快照控制体积。33k 顶点 × 3 ≈ 比原文件多 ~2.3 MB。
2. **`index.html`**：新增「变形形态」开关（无快照资产自动禁用）+ 半透明青色线框层（复用同一套
   `edges` 索引、顶点序与 rest 同源，只换 position 属性）；**叠加线位置源同步跟随**（`linePosArr`），
   勾选/取消、点姿态列表项都会重建叠加层——否则超线画在 rest、变形层在旁边，两者对不上等于白做。
3. 陷阱实锤：`posed_positions` 落盘是**嵌套 list**（N×3），viewer 端必须 `.flat()` 再喂
   Float32Array；`new Float32Array(嵌套list)` 会出 NaN（rest 侧原本就用 `.flat()`，快照侧差点漏）。

**朝向担忧的核验（用户点题，「导入一个模型就遇到一次朝向不对」）**——本功能**不会引入新朝向问题**，
因 rest 与 posed 来自同一 `evaluate_positions`、同一 meshes 列表、同一世界空间，仅位置数组不同，
viewer 不做任何重新定朝向。实测证据（`defect_unicorn_tripo_posed.json`）：rest 与 posed 包围盒同为
Y 轴 0→1.00m 的 Y-up 人形区域（坐标系错位则 bbox 完全对不上）；逐顶点最大偏差 0.55 m 是
torso_twist ±45° 的真实位移，最偏顶点邻边增量仅 0.2 mm（刚性旋转特征，非错绑）；用导出快照**独立复算**
边增量 max 189.27 mm / 1547 边 ≈ 报告值 189.24 mm / 1550 边——数据自洽，绑骨阶段那种「骨摆进空气」
的朝向坑是本层数据如实呈现的观测对象，不是它引入的。

**终验读数**：新开关勾选渲染正常、点击 `torso_twist` 项选中态与变形层联动跟随、stats 增
「变形快照 3 姿态」行、13 姿态列表无异常、浏览器截图通过。

边界：快照只覆盖最坏前 N 姿态（非全姿态包络，与 severity 同口径）；数值仍只认 `blender -b`，
viewer 纯渲染不算指标。

## 资产总览改显基准立绘（2026-11-29 用户权威口径）

用户裁定：资产卡该显示**设计意图**（原始立绘/喂 Tripo 的三视图），不是产出（模型渲图）；且
「无法快速输入设计图」源于文件存放不规范。盘点实锤：8 件已绑资产 7 件 `asset.json.refs.character_art`
已登记，4 件未绑资产连 asset.json 都没有、立绘散在 `*三视图/原图/`、`.work/`、`各立绘原图/` 等各处。

**三层解析（后端 `_art_for`，/api/status 每资产带 `art`+`art_reg`）**：
1. `refs.character_art`（已登记）→ 2. `*三视图*` 目录启发式（「原始立绘」>「原图/」目录 >「原图」> 其余，
   `.work/` 不参与）→ 3. 模型渲图兜底（原 shots 逻辑）+「未登记」提示。**不依赖 asset.json**——
   未入库资产（所长/百可花/静羽/蕾娜）启发式也能出图，实测 12/12 资产卡全显真立绘。

**快速登记入口（/api/ref-art）**：进门分析页粘立绘绝对路径 + 点「登记基准立绘」→ 拷入
`资产目录/基准立绘/` + **外科手术式**更新 `asset.json.refs.character_art`（只动 refs 键，
不走 manifest.py 整体重生成——manifest 会重建 doc，单传 --ref-art 会洗掉 files/checks 段）。
无 asset.json 的资产只拷图并返回 manifest.py 登记命令。注意：POST body 必须 UTF-8
（GBK 控制台 curl 直接 -d 中文路径会 bad json，用 python urllib 或 body 文件）。
