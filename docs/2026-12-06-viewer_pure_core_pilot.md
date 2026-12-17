# 查看器纯计算外提 P3 试点合卷（1021、1023、1028–1029，2026-12-06）

> 一句话：把 `app.js` 里夹在 innerHTML/事件绑定中的四块判据外移到纯函数模块（`pose_rows` / `stats_rows` / `source_picker` / `sourceCard`），DOM 契约与模板逐字符不动，由 node 单测 + 真浏览器契约双钉：姿态列表 16 条、读数面板 26 条、数据源选择 17→28 条；顺修 `Math.abs(9-9.05)>0.05` 的浮点边界 bug 与 `n_verts` 缺失崩溃；确认 `renderAssetLevel` 只有 25 行无需再拆。
> 服役：证据
> 来源：1021、1023、1028–1029 共 4 篇；原件已入 `_archive/` 保号。
> 状态：2026-12-06 落地；`viewer_contract_check.py --fixture` 全通过；`app.js` 仍约 3990 行。

## 一、四件总览

| 编号 | 模块 | 抽出的判据 | 等价性锁 / 结果 |
|---|---|---|---|
| 1021 | `js/pose_rows.js` | `poseOrder`（max_mm 降序、缺值 0、同值稳定、保原始下标）、`poseBandIndex/Bg`（2/4/8 左闭右开四档 + 四档暗底）、`poseRowView`（ratio/over/seamN/topBone） | 单测 16 条含边界 `1.99→0 / 2→1 / 3.99→1 / 4→2 / 7.99→2 / 8→3`；DOM 九条 `data-*`/onclick 一个字节未动；模板逐字符一致 |
| 1023 | `js/stats_rows.js` | `statsRows`（结构模式后缀、gate 口径差、接缝最坏全量优先 0 也算、清单有却 0 跑成、`posed_positions` 计数）、`statsRowHtml`、`GATE_DIFF_EPS=0.05` | 单测 26 条；顺修 `Math.abs(9-9.05)` IEEE754 假差（先按 0.001mm 归整再比，9 vs 9.05 不报、9 vs 9.06 报，唯一语义变化）；`n_verts` 缺失给 `—` 不再抛；`app.js` 净减 18 行 |
| 1028 | `js/source_picker.js` | 四桶（本资产本服装/本资产别服装/其他资产/不可渲染）、两套排序、三种读数标签、空组不出标题 | 单测 17 条含未选资产/未选服装/`error` 优先 `kind`/`sev_max` 缺失写 `最坏?mm`/`outfit_inferred` 加 `?`；四种尾注原文照搬；`sourceCardMeta` 与 `srcNoteFor` 留在原地 |
| 1029 | `sourceCard()`（`source_picker.js` 扩展） | 每份读数自己的 gate 上色、非 2 的幂黄标、错误截 80 字包 warn、推定服装括注 | 单测累计 28 条；`test_regression` 原 grep `app.js` 字面量改读 `js/source_picker.js` 并加「app.js 必须注入 `sevCss`」（CI 第一轮抓到空注入风险）；`data-f/bad/kind/testid` 原样保留；确认 `renderAssetLevel` 仅 25 行（三次更正，不再拆） |

## 二、边界与余量

- `renderStats` 三个空态分支（`no_source`/`load_error`/无 `positions`）需先把 `curAsset`/`matches`/`DATA` 变成显式入参，留后；`renderAssetLevel` 三块 `util.js` 报告块（`boneAxisHtml`/`seamSlipHtml`/`glbGateBriefHtml`）无单测，优先级低于前端 js 测试。
- 若阈值挪进 `configs.js`，`POSE_BAND_EDGES` 应引用该处；暗色底仍手写属主题变体。
- 方法：每个 tab 按「纯判据进 `js/`、DOM 留 `app.js`、判据单测 + 契约检查」三层走，不再逐篇解释方法论。

## 三、原件索引（`_archive/`，保号留档）

- [1021-pose_list_pure_core_2026-12-06.md](_archive/1021-pose_list_pure_core_2026-12-06.md)
- [1023-stats_rows_pure_core_2026-12-06.md](_archive/1023-stats_rows_pure_core_2026-12-06.md)
- [1028-source_picker_pure_core_2026-12-06.md](_archive/1028-source_picker_pure_core_2026-12-06.md)
- [1029-source_card_model_2026-12-06.md](_archive/1029-source_card_model_2026-12-06.md)