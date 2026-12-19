# 2026-12-19 · 证据合卷：查看器 / 渲染 / 运行时 / 无头契约

> 主张：查看器接口、渲染与截图、无头路由、运行时暗失败与跨平台契约证据合卷
> 类型：实测
> 前提：本卷合并 18 篇原始证据；原件保持编号/文件名不变，统一移入 `docs/_archive/`，需要完整读数、命令与复现步骤时按原件号回查。
> 证据：见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。
> 边界：本卷不复写原始实验数据，不改原件结论；新读数或冲突先回原件，再更新对应卷。
> 服役：证据
> 状态：2026-12-19 由 18 篇证据合卷；原件已归档

## 主线结论

- 无头看图三路由：单模型 shots、缺陷走探针、控制台首页只能 CDP（150）；cdp_harness 用法见 1009；截图单位从「脚本=一次出图」改为「spec=一个镜头」，65 入口→1 引擎+5 类能力、15,378→约 3,100 行（2026-12-08-shot_code_convergence_plan）。
- 运行时暗失败：旧图/旧读数冒充成功、status 静默 stale、whitelist KeyError 等 5 类假绿；serve --log 落三层日记（156）；跨平台启动修四源发现（756）。
- 接口/前端契约：viewer_serve 接口清单 1056；八端点 AST 拆分保持 12 条探针逐字节一致（767）；契约夹具让深链/图层/台账断言真正跑起来（757）；首行三段判词（759）；白模分色 FLAG_SPEC 单源（707）。
- 数据鲁棒性：服装改名后修死判据/超时/算完就丢/url=None 四处（772）；维护成本在六类无机器守卫的可变量（773）；763 控制骨扫描 6 件×106 姿态失败率 46–98%。
- 出图/可视化：1049 盘点三条出图路并定位控制台截图为空是 WebGL 抛错；2026-12-06-viewer 17 轮修复后接口仍以 1056 为准。

## 原件清单（18 篇）

| 编号 | 原摘要 | 原件 |
|---|---|---|
| 110-brief_and_shots_2026-11-28 | `run.py brief`（资产简报，秒级）+ `run.py shots`（标准验收三视图）+ 渲染三坑 | `110-brief_and_shots_2026-11-28.md` |
| 150-headless_view_routes_2026-11-30 | **无头看图三条路由**：单模型走 shots、缺陷走探针、控制台首页只能 CDP（`tools/viewer/home_shot.py`，`--screenshot` flag 实测死路）+ 两张首页命名区分 + 立绘启发式归 viewer 勿迁 + 本轮弯路复盘 | `150-headless_view_routes_2026-11-30.md` |
| 156-runtime_dark_failures_2026-11-30 | **运行时暗失败审计 + 后端操作日记**：后端 5 高危假绿灯（旧图/旧读数冒充成功、status 静默 stale、whitelist KeyError）+ 前端选择器漂移/剪贴板假成功；`serve --log` 三层日记（subproc 耗时 rc / 错误原因 / 落盘 reports/serve.log） | `156-runtime_dark_failures_2026-11-30.md` |
| 707-part_flag_spec_single_source_2026-12-01 | 白模分色与处置同源：旧两套算法在 2,381 件里分叉 363 件；收成 `FLAG_SPEC` 单源 + `configs.js` 镜像 + toollint 镜像闸门，前端按 parts 现算。 | `707-part_flag_spec_single_source_2026-12-01.md` |
| 756-viewer_boot_cross_platform_2026-12-05 | cdp_harness 写死 Windows Edge 路径，非 Windows 机器启动即 FileNotFound，闸门成了「只有原作者那台能跑」；改四源发现，并把 vendor 与软渲前提摆上台面 | `756-viewer_boot_cross_platform_2026-12-05.md` |
| 757-viewer_contract_fixture_2026-12-05 | 查看器契约夹具补两份合成读数（2.9KB defect 等），让深链选中姿态、`?off=` 还原图层、表行换读数、台账筛选等断言首次真正跑起来。 | `757-viewer_contract_fixture_2026-12-05.md` |
| 758-dead_evidence_recurrence_2026-12-05 | 12-02 销完的 42 条死指针，12-05 再扫**还是 42 条**（同数纯属巧合）；这次不只重新归零，还把 `docs_lint` 本身搬进了 CI，并修掉它两个「哑巴」缺陷。 | `758-dead_evidence_recurrence_2026-12-05.md` |
| 759-verdict_no_bare_pass_2026-12-05 | `run.py status`/`brief` 首行改 `判定 ｜ 结构 ｜ 形变超线` 三段；8 件交付件改 `DEFORM_FAIL_KNOWN`，S1 的 S3 PASS 不再冒充交付判词，只派生显示层。 | `759-verdict_no_bare_pass_2026-12-05.md` |
| 762-where_false_green_2026-12-05 | Blender 在盘不在 PATH 揭开 run.py where 的假全绿：Rigify 约束覆盖 rotation_euler，网格没动却打印 0；加 BONE_BLOCKED 判死 + --pure-weights | `762-where_false_green_2026-12-05.md` |
| 763-controls_sweep_2026-12-05 | deform_controls_sweep：按设计摆驱动骨重跑 ±45° 单骨；6 件各 106 姿态，失败率 46–98%，四件峰值与台账逐位一致；代价是只够到 19/73 根骨 | `763-controls_sweep_2026-12-05.md` |
| 767-viewer_post_dispatch_2026-12-05 | `_do_POST_inner` 375 行不是「一个函数太大」，是**八个端点住在一起**（只共用一个 `self._json`）——所以先织「拒绝路径 + 未知端点必须有 body」的网，再用 AST 机械切成 8 块，拆前拆后 12 条探针逐字节一致。 | `767-viewer_post_dispatch_2026-12-05.md` |
| 772-outfit_rename_resilience_2026-12-05 | 数据侧改服装名后一半判据变红，红的是判据不是功能；修死判据/默认 3s 超时/算完就丢/`url=None` 崩四处，提升改数据鲁棒性。 | `772-outfit_rename_resilience_2026-12-05.md` |
| 773-variability_maintainability_2026-12-05 | 这套东西的维护成本不在「代码写得烂」，而在**可变量太多、且每个可变量都没有机器守卫**——资产、服装名、数据 schema、文档编号、生成物、多仓布局，六条轴各自能独立变，而路面上只有零星几条测试。改名那一轮已经用一个下午证明了账单：两条检查整段判红，根因是三个字符串字面量。 | `773-variability_maintainability_2026-12-05.md` |
| 1009-cdp_harness_usage_2026-12-04 | `_rigcheck/tools/viewer/cdp_harness.py` 是 13 份浏览器验证/出图脚本共用的无头 Edge 样板——本篇是**用法手册**（最小模板、API 五方法、五轴参数差异、视口锁定、ev 三族错误语义、两条会话规则），抽片过程与行数账见 `221`。 | `1009-cdp_harness_usage_2026-12-04.md` |
| 1049-判据可视化三条路_2026-12-06 | 纯数值判不了"这个数在说什么"：盘点三条出图路，云端只剩浏览器 CDP 与新写的 `mesh/mesh_view.py`；并查明控制台截图为空是 WebGL 构造抛错、顺手记下 stale 误标。 | `1049-判据可视化三条路_2026-12-06.md` |
| 1056-viewer_serve接口清单_2026-12-06 | `viewer/viewer_serve.py` 的模块注释原来兼做接口文档（40 行）；按文本预算压成一句之后，接口清单搬到这里，代码里只留指向本文的指针。 | `1056-viewer_serve接口清单_2026-12-06.md` |
| 2026-12-06-viewer_contracts_and_robustness | 查看器线归为一卷：纯函数外提不碰 DOM 契约、部件/模式/降级口径单源、首屏四刀与请求代次/超时/缓存/status SWR 收口；17 轮修复后接口清单仍见 `1056`。 | `2026-12-06-viewer_contracts_and_robustness.md` |
| 2026-12-08-shot_code_convergence_plan | 不重构脚本，重构「截图」这件事的单位——把「脚本 = 一次出图」换成「spec = 一个镜头」，65 个入口塌成 1 个引擎 + 5 类能力，15,378 行砍到约 3,100 行（1/5），而闸数与判据一个不降。 | `2026-12-08-shot_code_convergence_plan.md` |
