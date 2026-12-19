# 153 — 白模建议引擎 + 变体页 three 抢先显示（2026-11-30）

> 一句话：**白模建议引擎 + 变体页 3D**：`part_peek` suspect/y_band 组装「送生成端局部重建」建议（119 口径；「四边面→UV拓展」旧分流作废）；`tools/part/obj_three.py` 纯 Python 出同 schema JSON → 缺陷页渲染器直接渲连通件/可疑件；Δ 件级差值（逐顶点否决）
> 服役：证据
> 来源：本机实跑（顶点覆盖对账 + API 四例 + CDP 全动线三截图）
> 状态：11-30

> 主问题：**白模进门的数据图（`part_peek` 的 suspect + `obj_diff` 的 worse）现在只给数字，
> 下一步「哪些件该回生成端重造、哪版更该留」没有建议；变体页只有平涂 PNG，
> 不能像缺陷页那样转着看连通件与可疑件。** 本轮把两件事补上：建议由现成读数组装（不算新指标），
> 3D 复用缺陷页渲染器（不吃 GLB，吃 JSON）。

## 一、判据来源：只组装，不算新数

| 数据 | 出处 | 本轮用途 |
|---|---|---|
| 逐件 `suspect`（碎/开壳/非流形/薄壳/负体积）+ `hole_ratio`/`nm_ratio` | `part/part_peek.py` `analyze()` | 建议面板逐件列出「件#N @部位：具体病」 |
| 逐件 `y_band`（0..1 高度带）+ `verts` + `bbox` | 同上 | 部位映射（≥.85 头/顶、≥.70 颈/肩、≥.45 胸/腰、≥.20 腿/臀、其余脚） |
| `objdiff` 12 项全局指标 + `worse` 标记 | `obj_diff`（变体页 Δ 表现成） | 拓扑级判优（同拓扑比焊接健康，恶化项标橙） |
| 件数/焊后块数 | 同上 | 版本间差异提示 |

建议文案固定指向 `docs/119` 的口径：**坏件单独送生成端局部重建，不整件重跑**（119 §五）；
**贴图走生成端/S5a；UV 单网格走 S4a 网页 Smart UV（Save 后导出带 UV 件），拆分件直接贴图**（skill `g2-smart-uv`、`docs/730`；`602`/`405` 的适用范围是本地采样取色）。

**分流口径已拍板（本轮对话）**：用户提出的「四边面 → UV 拓展专属 / 三角面 → 部件拆分专属」
与仓库现行结论冲突，按现行结论执行——**四边面不是本地加工目标**（`119` §二：本地 quad remesh
判为负资产，零 UV 实锤 `405`/`603`）；**三角面照收**，拆件无损；贴图由生成端/S5a 给，UV 单网格走 S4a 网页展 UV（拆分件直接贴图，不展 UV）。
引擎据此分流：缺件/缺顶点给「送生成端重建/补件」；零 UV 单网格给「S4a 网页展 UV（Save 后导出）」；拆分件给「直接 S5a 贴图」。

**红线①**：建议面板只组装既有读数，不重算 mm、不新增判定。`suspect` 上色是把已有布尔画出来，不是新指标。

## 二、实现（纯 Python + 前端，零 Blender）

1. **`part/part_peek.py` 加 `vertex_maps=True` 非破坏开关**：`analyze()` 额外回吐
   「原始顶点（0-based）→ 件下标」映射。映射必须走焊后代表点：`find(remap.get(v+1, v+1))`，
   否则焊接掉的重复点返回 -1（本轮实测 6,743 个漏覆盖，正是重合顶点数）。
   `parts[i].verts` 是**焊后代表数**，`components` 覆盖**原始顶点**（渲染需要），两者差值 = 重合顶点数。
2. **`tools/part/obj_three.py`（新，纯 Python）**：`.obj` → 与 defect 读数**同 schema** 的 JSON
   （`positions`/`triangles`/`edges`/`components`/`suspect` + 空 `severity`/`poses`/`uvs`），
   直接喂现成渲染器（`app.js applyData` 实锤零 GLB/OBJLoader 依赖）。缓存判据同 `_want`（mtime）。
3. **`viewer/viewer_serve.py` `/api/obj-three`**：白名单 = 该资产 `model_dirs` 登记清单，
   与 `render-variant` 共用 `_whitelist_obj`（单一实现，AGENTS 规矩）；无缓存现生成（秒级）。
4. **`app.js`**：
   - 变体卡「🧊 3D」按钮 → `switchData('/api/obj-three?...', {tab:'defect'})`；
   - `tSus` 图层开关（`susAttr` 0/1 上色，可疑件整块染色）；
   - `renderVariantAdvice(pm, picks, dd)`：逐件建议 + 件级 Δ（`<details>` 折叠）；
   - `bandLabel(y_band)`：与 `part_peek` 分带口径一致的五档。
5. **`index.html`**：`tSus` 开关行。

## 三、数据边界（踩过的坑，写死在这里）

- **`parts.json` 没有逐顶点索引**——补 `vertex_maps` 即可，**不要为显示导分色 GLB**：
  渲染器吃 JSON 数组，导 GLB 是绕路。
- **Δ 不做逐顶点位移**：Tripo 各版顶点序不对齐（同件数 ≠ 同顶点序），逐顶点差 = 噪声。
  可靠粒度是**件级**：两版按 bbox 质心近邻对齐（阈值 = 模型包围盒对角 8%），
  只比 `hole_ratio` 增量；对齐失败回退全局表。`nm_ratio`/`boundary_edges` 增量数据在、展示未上。
- **件数跨版对齐未做**：全局焊后块数差有了，但按 `y_band` 分带的件数差没做（缺件定位需要它）。
  要做需 `parts.json` 按带聚合，记为下一轮。
- **建议面板的"未登记"假警**（本轮修）：`_vSel` 存完整相对路径、`stemOf(v.name)` 返回 stem，
  两者直接比永远不等 → 入口统一成 stem 再取 `pm.variants`。

## 四、验证（本机实跑）

- `tools/part/obj_three.py` 对「丛雨-和服1」：32,132 顶点 / 27,400 面，`components` 覆盖 100%，
  与 `parts.json` 对账通过（逐件差 = 焊后重合顶点 6,743，口径已知且内部一致）。
- `/api/obj-three` 四例：正常出数 / 二次命中缓存 / 未登记资产拒 / 越权路径拒（全 404 或 400）。
- CDP 全动线（`headless Edge`）：
  变体页 4 卡 × 🧊3D 按钮 → 点击后 URL 切到 `tab=defect&data=/api/obj-three?...`、
  缺陷页渲出白模 3D（连通件分色 + 可疑件高亮）；勾两版 → Δ 表 + 建议面板
  （丛雨-和服1 可疑 16/42 件逐件列出，件#3/4 腿-臀非流形 37%/41%、件#23-26 头顶负体积）。
  截图：`reports/variant_advice_cards.png`（已出库，按 docs/219 料不进库） / `variant_advice_panel.png`（已出库，按 docs/219 料不进库） / `variant_three_3d.png`（已出库，按 docs/219 料不进库）。
- **运行时日记**（`docs/152` 引入的 `window.__vlog`）：本轮最后一条"点击没触发 switchData"
  是**探测方式错误**（`window.D` 在 module 作用域探不到），不是代码问题——用 `location.search`
  复跑全动线即通。这正是 152 加 `__vlog` 的理由：纯前端失败必须有一行可读的日记。

## 五、下一轮（未做）

1. 建议面板补按 `y_band` 分带的件数差（缺件定位：「本版 18 vs 健康版 20，缺 2 件在脚部」）。
2. 件级 Δ 补 `nm_ratio` / `boundary_edges` 增量两列。
3. `tSus` 色义图例（现在只在按钮 tooltip）。
4. `obj-three` 的 `edges` = 多边形相邻顶点对（闭合成环、无向去重；四边面 4 条边，不含三角化对角线），
   前端线框默认关；如需"只看可疑件线框"再加过滤。
