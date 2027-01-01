# INDEX — 证据全量（docs 全量表，按需查）

> 一句话：**证据层全量索引**：每篇 docs 的「主张/服役/证据/状态」，从根入口迁到这里，按需查、不进必读路径。
> 服役：现役（索引自身；`docslint` 与 `table --check` 守着）
> 来源：`docs/README.md` 的 `auto:docs-index` 块（2026-12-08 迁入，文件路径未动）
> 状态：2026-12-08 迁入；根入口只留 `README.md` 一句链接

> 读旧文档或旧编号拿不准时，先看 [`HOW_TO_READ_OLD_DOCS.md`](HOW_TO_READ_OLD_DOCS.md)（三步认身份、旧编号回查、旧词速查）。

## 全量清单

> 本表是 **`auto:docs-index` 生成块**（2026-12-02 翻方向，ADR-006 选 A）：每篇 docs 的头部元数据（旧四行 `一句话/服役/来源/状态`，或结构化 `主张/类型/前提/证据/边界/服役/状态`）才是人工位，改哪篇只改哪篇；手写这张表会被 `doctor` 拦下。
> 头部写法与服役三态见 `_rigcheck/infrastructure/docs/docs_meta.py`，判据与代价见 `docs/decisions/ADR-006`。

<!-- auto:docs-index -->
| 文档 | 主张 | 服役 | 证据 | 状态 |
|---|---|---|---|---|
| [`001-RIGCHECK.md`](../001-RIGCHECK.md) | 闸门手册**：三步用法、判据口径、五条检测、`.blend` vs GLB、`run.py` 各子命令 | 现役 | 本机工具链实测 | 11-28 从 `_rigcheck/README.md` 迁入 |
| [`002-ASSET_STANDARD.md`](../002-ASSET_STANDARD.md) | 绑定前口径：面数/骨/面骨比预算硬门槛 + 交换格式取用规则（交换腿默认 OBJ，GLB 验形变交付） | 现役 | 外标+实测+自定 | 11-28 扩 |
| [`004-GEN_SIDE_NOTES.md`](../004-GEN_SIDE_NOTES.md) | 生成侧入口实测：输入互斥、ViewType 白名单、多视图限制 | 现役 | 本机调用 WorkBuddy 3D 接口 | 11-28 迁入 |
| [`007-PAPERS.md`](../007-PAPERS.md) | 论文怎么读、读哪几篇、为什么论文给不了 gate 答案 | 现役 | 本机读 PDF | 11-28 迁入 |
| [`008-bl_scripts_audit.md`](../008-bl_scripts_audit.md) | `_rigcheck` 脚本盘点：每个探针实际量什么、哪些会骗人 | 现役 | 读码 + 抽查 | 11-27 |
| [`009-topology-wireframe.md`](../009-topology-wireframe.md) | 布线/拓扑三层结论 + 2026 面数分流表 | 现役 | B 站多源字幕 | 11-27 落档 |
| [`016-tool_index_2026-11-29.md`](../016-tool_index_2026-11-29.md) | `_rigcheck/` 工具全景索引**：五层分流，每工具一句用途（条数在表内） | 现役 | 全量盘点 | 11-29（2026-12-11 测试件行移出：330+ 个 `test_*.py` 已搬 `tests/`，归 `run.py selftest`，不再逐条占本表） |
| [`017-GLOSSARY.md`](../017-GLOSSARY.md) | 术语表**：交付指针 vs 阶段指针、闸门 vs gate、两个台账、四个形变数、五种新鲜度、朝向轴 vs 左右标注——规范词 + 别名映射（实测与复算另见取证记录） | 现役 | 本机实测（R7-F17/R21-F7 结清件；2026-12-02 加 §七 R35-F1 消歧） | 12-01 建 / 12-02 补 §七 / 12-16 补 §十一（机检） / 12-18 补 §一 G/S 旧别名映射 / 12-19 补 §十三（翻面/接缝/块/指纹）、§十四（1069 合卷） |
| [`018-novice_3dgen_pipeline_scipop_2026-12-01.md`](../018-novice_3dgen_pipeline_scipop_2026-12-01.md) | 新手科普**：一张立绘怎么变成会动的角色——S0~S6 每步防什么坑、哪些回炉哪些能修（不讲工具用法，数字引自本仓实测） | 现役 | 读码汇编（证据全挂 docs） | 12-01 建 |
| [`149-agents_slim_2026-11-30.md`](../149-agents_slim_2026-11-30.md) | AGENTS.md 瘦身下沉件**：闸门/尺子分类总表（10 项 pass/fail 归属）+ 根文件移出的长证据归档（出库三坑/生成块/overlay 三坑/serve 细节） | 现役 | 对话内锐评落地（未重跑复核，档案性） | 11-30 建 · 12-02 §生成块追加工具计数口径两条 |
| [`900-pipeline_overview_2026-11-29.md`](../900-pipeline_overview_2026-11-29.md) | 全树总览（活文档）**：G0–G4 生成侧 / U1–U5 + S6 绑定侧 + 快车道 + 12 资产历史快照表；重大变化时顺手更新 | 现役 | 机读+手写快照 | 11-29 |
| [`1004-redo_weld_textured_input_2026-12-02.md`](../1004-redo_weld_textured_input_2026-12-02.md) | 65 行只删空槽，清材质在 finale 单图集回接；110 Icosphere 崩溃已修+双输入复跑数 | 现役 | 本机实跑 | — |
| [`1007-目视判定执行规范.md`](../1007-目视判定执行规范.md) | 目视判定的判据早已清单化、但执行长期自由化——本规范把「AI 渲好标准化对照图、按清单逐项问用户、三态记录、写回台账」定为唯一执行形态，AI 永远不出观感结论，裁定归用户。 | 现役 | 2026-12-03 芳乃生成版审计的改进方案（审计结论：工具侧在几何/字节域密集、在语义/图像域结构性空白，「落盘悬崖」处 AI 只够把用户送到按钮、够读落盘件，够不着浏览器内判断）；执行层雏形来自 G2 选版既有的「转述→问用户→记录→写回」模式，本规范将其推广到 S3 白模目检 / S3c 设计级忠实度 / G2 网页贴图·S5 贴图观感三处空白 | 12-03 建 |
| [`1018-拆分形态门禁_2026-12-05.md`](../1018-拆分形态门禁_2026-12-05.md) | 拆件在流水线里一直没有成本——`split_audit` 只报不拦，整模 `MONOLITH` 照样交付；`split_gate` 把 G1–G6 钉成门，绑定件（.blend）与成品（.glb）任一 ERROR 即非零退出。 | 现役 | 本机实测（`split/split_gate.py` G1–G6 判据 + `run.py splitgate` 入口 + `tests/test_split_gate.py` 守卫） | 已落地 |
| [`1031-判据选择表_2026-12-06.md`](../1031-判据选择表_2026-12-06.md) | 同一个问题有几把尺子时，先看这张表再跑脚本——骨在皮里/权重/错绑/UV/出图各选哪个、为什么、假绿在哪。 | 现役 | 2026-12-06 扫描器与复用收敛后的职责梳理 | 手工维护；与 `docs/016` 工具索引互指 |
| [`1204-重复收敛台账_2026-12-11.md`](../1204-重复收敛台账_2026-12-11.md) | 收敛不是「重复归零」，是每一组重复都有明确裁决——该收的收、不该收的写明理由；先问「这处重复有没有理由」，再问能不能合。 | 证据 | `infrastructure/lint/dupfunc_scan.py`（顶层 36 组/32 OPEN，含嵌套 50 组/43 OPEN）、文件级近重复 10 对；实现层逐行附录由 `--uf-ledger render` 生成。 | 已落地（读数 2026-12-11；摘要压缩 2026-12-17；实现层台账随 UF 登记持续更新）。 |
| [`2026-12-08-pipeline_hubs.md`](../2026-12-08-pipeline_hubs.md) | 全流水线八条主题线的唯一入口：先按路由找到现行口径与未决，细节回原文号；页面契约以 `141` 为准，流程以 `792` 为准。 | 现役 | 八节路由与证据链；覆盖 `001`/`148`/`792`/`1137`/`1146` 等主线与 12-08 落地批次。 | 2026-12-08 建 8 篇 hub；2026-12-17 合并为 1 卷，原 8 篇与两份 12-17 清单入 `_archive/` 保号；2026-12-17 二次压缩冗余总览。 |
| [`2026-12-08-tripo_image_mode_webgen.md`](../2026-12-08-tripo_image_mode_webgen.md) | 把国内站 `studio.tripo3d.com` 的「上传图 → 生图/4K → 生成多视图 → 转 3D」这条新链路写成可复核的操作底稿——四段各有各的计费与坑，四视图虽零扣费但会因提示词、子模式、槽序、侧视质量翻车；本文按「现象 → 真因 → 处置 → 代价」记失败模式，先认账再谈自动化。 | 证据 | 2026-12-08 云主机浏览器（`plane=bu`）两轮实跑（单人立绘一轮、T-pose 三视图一轮）+ 用户 16:35/16:39 手机端截图对照；样本与截图落 `.work/tripo_image_mode_2026-12-08/` | 2026-12-08 建；建模段只到「填好四图、停在按钮前」，成品质量未验 |
| [`2026-12-08-w0_final.md`](../2026-12-08-w0_final.md) | W0（4K / A′）结论：v2 图集非 hair-only 作废，改 v3（CPU 重采样 54.2%）重跑 Check1 通过；状态降级为管线/几何通过、贴图语义有缺陷。 | 现役 | W0 验收（A′ 4K 图集，Tripo p2 源） | conditional pass（4K）**：管线/几何通过，贴图语义待 B/C 解决；2K 口径不适用 |
| [`2026-12-12-裙骨绑定SOP.md`](../2026-12-12-裙骨绑定SOP.md) | 裙骨绑定的操作口径**：先跑级联探针 → route 诊断 → 按信号选路线；历史与数字全在 ADR，正文不复述 | 证据 | 本机实跑（ADR-009 二十.242/.243/.244） | 12-12 建 |
| [`2026-12-15-asset_acceptance_matrix.md`](../2026-12-15-asset_acceptance_matrix.md) | AI 角色资产验收矩阵（L0–L5 / PASS·FAIL·SKIP·UNVERIFIED / P0–P4），回答「这个 AI 生成的角色有没有资格进下一阶段」，是「验什么」的唯一登记处。 | 现役 | 2026-12-15 用户裁决（手指数从未进白模验收 → 检测体系层级错了），决策见 `decisions/ADR-016` | 已定（2026-12-15）；机器执行 = `_rigcheck/tools/gate/g1gate.py`（`G1GATE_REV=3` 起含 L1 三行）；待决 4 项见 §八 |
| [`2026-12-17-split_gate_use_tier_fixed_outfit.md`](../2026-12-17-split_gate_use_tier_fixed_outfit.md) | 拆件形态闸按用途分档**——`use_tier=fixed_outfit` 下 G1/G2/G3/G4/G6 只记录不拦（判词 `SPLIT_NA_TIER`），G5 与 G9–G11 仍硬；默认 `full_swap` 判据不变。 | 现役 | 用户 2026-12-17 拍板；莲 v24 `deliver` 实测（1/5 闸被 `SPLIT_FAIL_REGEN` 拒：G1 件数 1<8、单图集 UV 跨件）；`_rigcheck/tests/test_split_tier.py` 负控。 | 2026-12-17 落地（`split_gate` rev3→rev4）。 |
| [`2026-12-18-G1可靠性口径加固.md`](../2026-12-18-G1可靠性口径加固.md) | 琴濑 G1 体检数据可靠性复核后的判据口径加固——深穿改有符号 pen、位点分簇、WELD_STUCK 距离焊预览、身体件定义与低置信朝向回退。 | 现役 | 2026-12-18 用户授权「完善脚本逻辑」（承接同日《琴濑-G1数据可靠性分析.md》九项实测） | 已落实到 `_rigcheck`（si_split REV=2 / g1gate / g1_pick / view_compare / mesh_topology），回归与 rulebench 通过 |
| [`2026-12-19-evidence_bind_deform.md`](../2026-12-19-evidence_bind_deform.md) | 自动绑定、骨架与关节、形变归因、动作和形变基线证据合卷 | 证据 | 见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。 | 2026-12-19 由 20 篇证据合卷；原件已归档 |
| [`2026-12-19-evidence_generation_intake.md`](../2026-12-19-evidence_generation_intake.md) | 生成侧参考图、存储命名、多服饰、交付格式与资产治理证据合卷 | 证据 | 见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。 | 2026-12-19 由 30 篇证据合卷；原件已归档 |
| [`2026-12-19-evidence_model_uv_split.md`](../2026-12-19-evidence_model_uv_split.md) | 白模体检、拆件、壳与 UV 岛、贴图与 hair 证据合卷 | 证据 | 见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。 | 2026-12-19 由 20 篇证据合卷；原件已归档 |
| [`2026-12-19-evidence_tooling_governance.md`](../2026-12-19-evidence_tooling_governance.md) | 工具链、判据选择、测试口径、文档治理与仓库工程审计证据合卷（含 019–024、920 转证据） | 证据 | 见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。 | 2026-12-19 由 31 篇证据合卷；原件已归档 |
| [`2026-12-19-evidence_viewer_runtime.md`](../2026-12-19-evidence_viewer_runtime.md) | 查看器接口、渲染与截图、无头路由、运行时暗失败与跨平台契约证据合卷 | 证据 | 见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。 | 2026-12-19 由 18 篇证据合卷；原件已归档 |
| [`2026-12-19-texgen-hub.md`](../2026-12-19-texgen-hub.md) | 给「贴图生成」立一个统筹文件夹 `_rigcheck/texgen/`：读模型 → 选路线 A–E → 列门禁/产出/验收；新增外部 AI 上色路线 E（先分析确认再上色，默认 7.5 成、2K）；并按 2026-12-19 联网调研吸收了本地生成端路线与多项工作流约束。 | 证据 | `_rigcheck/texgen/texgen_plan.py`、`texgen/texgen_brief.py`、`texgen/texgen_check.py`、`texgen/texgen_routes.py` 与 `tests/test_texgen.py`。 | 生效（texgen=1）。 |
| [`2026-12-19-tutorial_huanmao_openagi_toolchain.md`](../2026-12-19-tutorial_huanmao_openagi_toolchain.md) | 外部产线教程的 5 篇合卷入口——把「AI 爬虫 / 节点工作站 / 全流程生成 / 表情与动画 / 纹理坐标与性能 / 多角度投射与 UE 拆件绑定」收成可检索的五段，判据不从这里取，只从 `tutorial-map` 指回本仓证据。 | 现役 | 原件 5 篇均已移入 `docs/_archive/`（保持编号/文件名不变），逐句原话与 BV 表按原入口 010–014 回查。 | 2026-12-19 由 010–014 五篇合卷；原件已归档 |
| [`2026-12-19-uv-auto-plan.md`](../2026-12-19-uv-auto-plan.md) | 雪菜两版零 UV 白模复现三份历史发片，自动首选两份，整模均未过闸。G1 后 UV 研究，独立发壳，米制 Y 向上、+X 正面。 | 证据 | `_rigcheck/uv/uv_auto_plan.py` 与 `_rigcheck/reports/uv/ys_auto_plan_01/`。 | 实验，未替换基准版。 |
| [`2026-12-20-glossary-evidence.md`](../2026-12-20-glossary-evidence.md) | 保留术语表建表样本的计数、复算方法与三处歧义实例。 | 证据 | 017 术语表原附录与 1069 的合卷案例。 | 2026-12-20 从规范正文拆出；历史数据未重算。 |
| [`2026-12-20-tutorial_face_topology_blender.md`](../2026-12-20-tutorial_face_topology_blender.md) | 从立方体起头的手搓五官布线，核心是「先造型、后加线」和「布线间距均匀」，并给出眼窝、曲线睫毛的可复现做法。 | 证据 | 时间戳由该视频字幕时间轴定位；画面结论只来自上述 4 帧（Blender 界面、半透明框选布线、头部镜像、分离边线转曲线）；播放/评论为 2026-12-20 抓取。 | 2026-12-20 录入 |
| [`2026-12-20-tutorial_hair_modeling_blender.md`](../2026-12-20-tutorial_hair_modeling_blender.md) | 以一小块刘海演示「路径曲线 + 圆环截面」的体块头发做法，并走通合并、UV、BodyPaint 贴图到 Blender 渲染的完整流程。 | 证据 | 时间戳由字幕时间轴定位；画面结论来自上述 4 帧（三视图参考与双视图、截面/布线调整、UV 棋盘格、Blender 节点/预览）；贴图软件在字幕里只称 BP / BP3d paint，结合 BV1QcUVzfE9R 可判为 BodyPaint 3D。 | 2026-12-20 录入 |
| [`2026-12-20-tutorial_hair_texture_painting.md`](../2026-12-20-tutorial_hair_texture_painting.md) | 二次元头发贴图的分层流程：底色 → 大光影 → 色块二分 → 高光 → 回 Blender 卡通渲染；光线按单一顶部天光理解，层次靠大组/小组色块而不是逐根发丝。 | 证据 | 时间戳由字幕时间轴定位；画面结论来自上述 4 帧（贴图绘制界面、Blender 预览、最终卡通渲染图）；播放/评论为 2026-12-20 抓取。 | 2026-12-20 录入 |
| [`2026-12-20-tutorial_yelmu_blender_modeling.md`](../2026-12-20-tutorial_yelmu_blender_modeling.md) | 一条 2 小时 Blender 人物建模直播课的可复现拆解——AI 三视图打底，上衣、肩带、两种裙子、鞋与小件的顺序做法，以及值得看的时段。 | 证据 | 时间戳由该视频字幕时间轴定位；画面结论只来自上述 4 帧；源日报为插件输出 out/2026-12-20.md。 | 2026-12-20 录入 |
| [`2026-12-20-uv-cross-model.md`](../2026-12-20-uv-cross-model.md) | 雪菜头顶发「15° 转角闸拦下的是历史反向面的纠正」这条结论，拿 4 个角色 6 份 atlas 交叉作证：机制跨模型成立，但 relocate 级联本身在别处没有前置条件，无法异地复现。续：非流形发壳是 Tripo 系统性缺陷，已在选区层修掉，朝武芳乃与丛雨首次出头顶发首选。… | 证据 | `_rigcheck/uv/uv_crown_audit.py`、`_rigcheck/uv/uv_auto_plan.py`、`_rigcheck/uv/uv_island_coarsen.py`、`_rigcheck/reports/uv/xmodel_01/`、`_rigcheck/reports/uv/xmodel_02/`、`_rigcheck/reports/uv/ys_auto_plan_01/seed69..81.json`。 | 实验，未替换基准版，未改验收口径，未动兄弟会话产物。 |
| [`2027-01-01-ai3d-toolstack-nogpu.md`](../2027-01-01-ai3d-toolstack-nogpu.md) | 推特那 20 个 AI 3D 仓库里，本机（无 GPU、4 核 7 GiB 内存、9.7 GiB 空闲盘、Blender 5.2.5）能直接用上的只有 Blender 本体与 Poly Haven CC0 素材下载；其余不是要 NVIDIA 显卡/显存，就是浏览器端或对本仓无需求。 | 证据 | 2027-01-01 本机实测（`nproc`、`free -g`、`df -h /home`、`~/bin/blender --version`、curl 各站状态码与字节数、Hugging Face 文件清单 API、extensions.blender.org API）+ 仓内 1013、1060、`docs/2026-12-19-texgen-hub.md`。 | 2027-01-01 建；只定可用性与网络/体积读数，未改任何链路、判据或资产。 |
| **合计** | 38 篇 | 现役 21 · 证据 17 · 归档 0 | 由头部生成 | `python _rigcheck\run.py table --write` |
<!-- src: docs/[0-9]*.md=38 -->
<!-- /auto -->





























