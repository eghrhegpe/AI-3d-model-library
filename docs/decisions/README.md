# decisions/ — 决策记录（ADR）

> **定位**：记录**需要人拍板**的决策，以及拍板时的依据与验收口径。
> 文档（经验/报告/试验）走 `docs/` 顶层编号体系；**决策走这里**——两者不要混。

## 为什么单开一个目录

`docs/` 顶层是编号文档体系（`001`–`900` 与 `1000+`，收录规则见 `docs/README.md` 末节；**篇数不在此手抄**——
抄一次就漂一次，本文 2026-12-02 之前写的「74 篇」实际已是 185 篇，正是 ADR-006 的现行证据）。
决策记录有两个特征和普通文档不同：**它有状态**（待拍板 / 已定 / 已撤销）、
**它有「拍板之后要跑什么」的验收段**——混进编号体系里，这两样都会被编号的连续性冲淡。

## 写一篇 ADR 的最低要求

1. **状态**：待拍板 / 已定（YYYY-MM-DD）/ 已撤销——写清楚，不许含糊；
2. **背景**：数字与出处（哪篇文档、哪次实测），不写"感觉应该"；
3. **选项**：至少两个，每个都写代价——只有一个选项的叫工作项，不叫决策；
4. **验收口径**：拍板之后**跑哪条命令、看哪个数**才算做完了（这一段不许省）；
5. **待决**：具体到"谁回答什么问题"，不是"再看看"。

## 现有决策

<!-- auto:adr-table -->
| ADR | 状态（派生） | 一句话 | 影响 |
|---|---|---|---|
| [`ADR-001`](ADR-001-s6-终产物定调.md) | 已定调（2026-12-02 拍板） | S6 出库终产物定调（语义骨名 / morph / lookAt / 减面 / 物理） | 全树 8 件已交付件（`S6 完成件数 = 0`，见 §背景） |
| [`ADR-002`](ADR-002-莲图集翻指针.md) | 已定调（2026-12-02 拍板，合并进 ADR-001 垂直样板） | 莲：图集版是否翻主指针（draw call 103 → 1） | 已结，看文件正文 |
| [`ADR-003`](ADR-003-芳乃眼部AB.md) | 待拍板（记录倾向 B） | 芳乃：眼部细节走 A（局部重绘重生成）还是 B（保留贴图区） | 点名 1 件：千恋万花-朝武芳乃 |
| [`ADR-004`](ADR-004-小春PBR转正.md) | 待拍板 | 小春：PBR 版是否转正为主指针 | 点名 1 件：千恋万花-鞍马小春 |
| [`ADR-005`](ADR-005-两仓分治复盘.md) | 待拍板（2026-11-30 用户倾向「文档与项目分开会带来严重负面影响」，未定案） | 两仓分治复盘：文档与项目分开是否收为单仓（含 help 独立文件建议 ② 子项） | 全仓治理（三仓分治结构本身，不点名到资产） |
| [`ADR-006`](ADR-006-文档收敛总则.md) | 已定（2026-12-02）：选 A + 900 的「下一步」列一起改生成块（落地记录见文末 §落地） | 文档层收敛选 A：人工位进各篇头部四行，`docs/README` 全量清单改 `auto:docs-index` 生成块；900「下一步」列一并改派生（结 R7-F24） | `docs/` 全树 + 索引/入口层（AGENTS、skill、decisions 索引） |
| [`ADR-007`](ADR-007-stage-numbering-split.md) | 已定（2026-12-04）：两套编号分治——生成侧 G0–G4、绑定侧保留 S4–S6；旧生成编号退役为别名 | 生成侧（网页生成、白模、贴图、焊死）与绑定侧（绑骨、形变、动画、出库）状态本质不同，不共用一条编号线：生成侧用有明确阶段性的 G0–G4，绑定侧沿用 S4–S6；GUI 阶段显示分两行 | `docs/003` 状态机、`infrastructure/registry/status_scan.py` 阶段读取、`_stage_of()` 判域、GUI 状态页/资产页、各资产 `说明.md`/`asset.json` 的既有旧生成编号标注（兼容读、不批量改写） |
| [`ADR-008`](ADR-008-autorig-skippable.md) | 已定（2026-12-06）：本仓「静态 OBJ → 拆件 → 绑定」这条线不再消费自动绑骨产物 | 自动绑骨插件（rigify / Tripo `*_sym_animated.blend`）可以从这条流水线里跳过 | `bind/bind_flow.py` 新增可选段 `--defrig "L=袖件,R=袖件"`；`_rigcheck/defrig_build.py` 进工具表；丛雨私服已按此重绑 |
| [`ADR-009`](ADR-009-无骨架优先与权重降级.md) | 已定（2026-12-08，用户定调）：Tripo 网页绑骨与 autorig（heat）权重降为备选；无骨架件按本 ADR 的确定性路线处理 | 无骨架优先：weld 归一口径 + 确定性权重为主，heat / Tripo 绑骨降为备选 | S1 体检入口（新增 weld 归一读数）、`partsplit`（补无骨架分支）、`bind_flow`/`weight_rebind`（heat 不再默认主路径）、`.agents/skills/3d-asset-pipeline`（阶段命令）、`docs/1145`（碎件判据前置换算） |
| [`ADR-010`](ADR-010-交付物定为VRM.md) | 已定（2026-12-10，用户定调）：「记录交付物为 vrm」——对外交付件统一为 `.vrm`，方向按 VRChat 链（Tripo 绑骨 → 人形骨架 → 权重转移 → 骨链 → VRM → 引擎）走 | 交付物定为 VRM（1.0 容器 + 标准骨名），GLB 降为中间件 | 交付腿扩展名（`.glb` → `.vrm`）、`vrm_inject`（由「可选加扩展」升为交付必经步）、`rig_names`（补 VRM 族与手指/spine/chest/neck/shoulder）、台账与指针的扩展名统计、`docs/002` §九 格式三腿 |
| [`ADR-011`](ADR-011-UV岛定义以glb_uv_peek共享UV顶点为准.md) | 已定（2026-12-11，用户定调：把 R53-F2 定死）：viewer 的 200 UV 岛闸门与 UV 检查页只认 `glb_uv_peek.uv_islands`；2D 图必须按同一连通规则着色，截断时只报「可见子集」 | UV 岛 = 三角形经共享 UV 顶点（世界位置与 UV 都量化到 1e-5 后相同）连通的并查集；整件数只认 `glb_uv_peek.uv_islands`，2D 图不再另立一套 UV 岛定义 | `_rigcheck/glb/glb_uv_peek.py`（口径真源）、`_rigcheck/defect_viewer/js/uv_islands.js`（前端并查集改为顶点连通）、UV 检查页 2D 注记/截断提示、R53-F2、`docs/1197` 等引用 `uv_islands` 的读数；`uv_peek.uv_islands_welded` 仍只服务 S3/G2 网页 UV 跨版选版，不进入 viewer 闸门 |
| [`ADR-012`](ADR-012-提交期路径闸改为按身份判.md) | 已定（2026-12-11）：工具侧（一人一份清单 + 按身份判 + `SKIP` 出口 + 分支可见性）已落地；红线 10 已改（`git commit -- <本次路径>`，见 §五.1） | 提交期路径闸从「并集白名单」改成「我这一份」，并配一条纪律：提交只写本次路径，不用 `git add -A` | `_rigcheck/infrastructure/ci/precommit_paths.py`（`.session_paths` 多份、`PRECOMMIT_SESSION` 身份、`branch_note`）、`_rigcheck/.gitignore`（清单不入库）、`AGENTS.md` 红线 10、所有并行会话的提交习惯 |
| [`ADR-013`](ADR-013-拉伸退化判据三层口径.md) | 已定（2026-12-13 用户裁决：绝对伸长主判 / 比值辅助 / 双门确认） | 旧 1.5× 比值门废弃为观察线；新判据五态（含 INCOMPARABLE），门槛外置 `configs/stretch_gate.json` | 裙装穿透台账（60°/45° 两把尺）；后续任何「两版本读数比大小」的判据 |
| [`ADR-014`](ADR-014-裙穿透判据拆Delta与绝对双门.md) | 已定（2026-12-14 用户裁决：口径批准；阈值暂不批准，两条均显式 `null`） | 绝对穿透线同时混了「建模初始贴合」与「动画新增」，跨几何失效；拆成 Δ(peak−rest) 与绝对峰值两条，标定域升级为带证据指针与骨架指纹的结构体 | `configs/skirt_pen_gate.json`、`skirt/skirt_thresholds.PenGate`、`baselines/skirt_pen_{miko,card2}.json`、`skirt_fix_verify` 的 frames_over 读数 |
| [`ADR-015`](ADR-015-并发提交归属记账.md) | 已定（2026-12-14）：`tools/uv/attrib_scope.py`（claim / check / commit / drift）+ 10 例测试落地；`docs/decisions` 编号 015 | `precommit_paths` 只能拦「下一个提交」，救不了正在发生的那次；补一层归属记账，让「内容在、归属丢」变成可查记录而不是靠人记得 | `_rigcheck/tools/uv/attrib_scope.py`、`tests/test_attrib_scope.py`、`ledger_appended.apply()`（TOOLS 登记）、`.session_paths.<会话>`（本机状态，`.gitignore` 已含 `.session_paths.`） |
| [`ADR-016`](ADR-016-资产验收体系分层与四态.md) | 已定（2026-12-15，用户裁决：矩阵 + 四态 + P0–P4 + 「未验证不得默认通过」） | 资产验收体系分层与四态口径 | 全部 AI 生成角色资产的 S3 出口判定；`g1gate`（`G1GATE_REV=3`）、`hand_closeup`；新资产入库口径 |
| [`ADR-017`](ADR-017-方向参考不得自证.md) | 已定（2026-12-15，用户裁决：批准 3A 修参考方向，不批准直接接 3B 门禁） | 方向参考不得自证：有向缩放雅可比与 3A/3B 拆分 | `core/quad_oriented`、`quad_orient.py` 新读数；矩阵 L2-02b；`quadq` 旧口径定位为 legacy |
<!-- src: docs/decisions/ADR-*.md=17 _rigcheck/reports/status.json=1 -->
<!-- /auto -->

> **本表是生成块**（2026-12-02 起，结 ADR-006 §待决 3）：状态认各 ADR 文件的「状态」行，
> 一句话认 `| 一句话 |` 行（缺则回落 H1 标题），影响认 `| 影响 |` 行（缺则按 status 的
> `pending_decisions` 派生点名件 / 全树级）。**要改这张表就改 ADR 文件**，手改块内会被 `doctor` 的
> table 检查拦下；刷新跑 `python _rigcheck\run.py table --write`。
> 改造前它是纯手抄，实测三行待拍板只剩「待拍板」三个字、把文件里的挂起日期与用户倾向都丢了
> （ADR-001/003/005）——副本的危害是稀释，不只是漂移。

拍板后：**只改 ADR 文件的「状态」行**（改成「已定（日期）…」），本表自己会跟上；
并在对应资产的 `说明.md` 与 `asset.json` 的 `known_limits` 里落成事实（`003` 推进规则 2），
**光改 ADR 不算数**。

## 与 `status` 的关系

`python _rigcheck\run.py status .` 管**事实**（文件在不在、指针对不对、闸门过没过）；
本目录管**决定**（该走哪条路）。两者不重叠：`900` §待拍板清单只做跳转，不复述结论。
