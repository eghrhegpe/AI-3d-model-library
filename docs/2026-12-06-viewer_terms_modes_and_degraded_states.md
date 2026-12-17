# 查看器口径、分页模式与降级态合卷（1024–1026、1045，2026-12-06）

> 一句话：查看器四件事收口——匿名散件目录不再冒充资产（`asset_id` 为空即红的守卫）；三种「部件」拆名（连通块/语义部件/绑定级部件，`PART_TERMS` 单源，语义部件按钮同号+顶点数守卫）；五段流程共用一个 WebGL 视口但 `vMode` 按页分槽（白模 5 模式，`uvdensity` 不进白模、深链回落、每页记住自己的模式）；UV 页缺分色图时恢复可见处置文案（不是「没有读数」，要目检重跑带 `--uvmap` 命令），契约项 24/24 转绿。
> 服役：证据
> 来源：1024、1025、1026、1045 共 4 篇；原件已入 `_archive/` 保号。
> 状态：2026-12-06 落地；`js/part_terms.test.mjs` 9 项、`js/viewer_stage_modes.test.mjs` 18 条、`viewer_contract_check --fixture` 24 项全通过。

## 一、四件总览

| 编号 | 主题 | 关键结论 / 改动 |
|---|---|---|
| 1024 | 匿名资产条目 | 仓根未跟踪 `work/` 被 `_is_asset_dir` 兜底判成资产 → 账里多 `{dir:'work', asset_id:'-', status:null}`，弄红 schema 快照两条并把短名 `work` 塞进规则 25 名字表；处置：散件挪 `.work/koharu_split_scratch/`，新增守卫 `asset_id` 为空或 `'-'` 就红；余量：`status_scan` 可把无账本目录单列 `others` 而非入 `assets[]`，临时产物一律进 `.work/` |
| 1025 | 部件口径三分 | 连通块（焊 0.1mm 拓扑连通壳，实测 1/96/105/134）≠ 语义部件（S4b 节点/对象序）≠ 绑定级部件（U1 ≥8 件/材质分家/眼件独立）；`configs.js` 的 `PART_TERMS/partTerm` 单源；3D 摘要改「连通块 N · 语义部件 M（未跑 multipart 显示 —）」，按钮/表头/图例全跟随；语义部件按钮按 `semTargetIndex`「同号+顶点数相等」守卫，不按顶点数全表搜；`part_peek` 的 `n_parts` 数据 schema 不改名；颜色算法未改、`worst_edges` 尚不在 `obj_three` |
| 1026 | 五段查看器矩阵与 vMode | 素材/台账无 3D；白模/UV 密度预览/源选版/形变/动作共用单例 `#viewport`（`borrowViewport/releaseViewport`），仅 UV 判读交付 GLB 用独立 `#uv3dCanvas`；串色根因是全局 `vMode`：改 `V_STAGE_MODES + vModeAllowed`（白模只留 `clay/comp/sus/flags/band`，UV 留 `clay/uvdensity`），`setVMode` 按当前页校验，`_vModeByStage` 每页记住模式，进白模先写回模式再 `/api/obj-three`，深链 `uvdensity` 白模回落 `sus`，删白模「UV 密度」按钮（静态 testid 199→198）；未拆五套 WebGL 上下文 |
| 1045 | UV 页缺图处置文案 | UV 页重做把 `r.uvmap` 为空时的 `pic` 渲染成空串（与「密度读数正常」同形）；PNG 不进库是合法常态，恢复 `vw-uv-map-absent` 可见提示「没有分色图，不是没有密度读数——要目检重跑带 `--uvmap` 命令」；教训：重做 UI 先问「没有数据时长什么样」，契约红先本地复现再归因；`uv.js` 暂无 js 单测靠契约 |

## 二、验证与边界

- 验证：schema 守卫 + 回归 239 条；`viewer_js_tests` 11 件/57 项；`viewer_js_syntax` 21 源 0 失败；`viewer_ai_contract`（静态 198）/`viewer_a11y_contract` 全绿；实机：白模无 `uvdensity` 按钮且深链回落 `sus`、UV 预览切回白模恢复 `sus`、语义部件按钮对齐高亮与错位 toast。
- 遗留：`status_scan` 未把无账本目录分流 `others`；同连通块多判据双色需逐边读数；`semantic` 计数依赖同 stem `*_multipart.json`；未拆每段独立 WebGL 上下文（需重构 renderer 注入）；形变页仍保留 `comp/sus` 着色；`uv.js` 无单测。

## 三、原件索引（`_archive/`，保号留档）

- [1024-anonymous_asset_guard_2026-12-06.md](_archive/1024-anonymous_asset_guard_2026-12-06.md)
- [1025-viewer_part_terms_2026-12-06.md](_archive/1025-viewer_part_terms_2026-12-06.md)
- [1026-viewer_stage_modes_2026-12-06.md](_archive/1026-viewer_stage_modes_2026-12-06.md)
- [1045-uv_missing_map_hint_2026-12-06.md](_archive/1045-uv_missing_map_hint_2026-12-06.md)