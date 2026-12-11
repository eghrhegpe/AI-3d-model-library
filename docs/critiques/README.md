# 锐评台账 · 子代理/外部代理结论怎么存、怎么采信

> **定位**：锐评（审计 / 质疑 / 取证）的结论**唯一存放处**。机读真源 =
> `_rigcheck/reports/critique/ledger.json`（工具仓），本文件是它的人读索引 + 规矩。
> 校验：`python _rigcheck\run.py critique .`（已挂进 `doctor`）。
> 建台账：`python _rigcheck\critique_log.py --init .`；统计：`... --stats .`。
>
> **为什么有它**（2026-11-29 实测触发）：
> 仓库跑过 5 轮锐评（`105` 两篇 + `125`/`503`），但**只有「采纳/未采纳」两栏进了文档，
> 原始发现清单当场丢了**（`105-11-28` §信息流审计、后端审计两轮）。
> 丢了等于没发生——下一轮无法回归「当初提的 10 条实现了没有」，
> 也没法证明哪条结论被证伪、依据是什么。
> 另有一次**成文规矩缺失**：AGENTS 与 docs 里没有一条点名子代理输出怎么采信。

## 一、四条规矩（`critique_log.py` 机器强制）

1. **预先分类**：主题域八个（结构/绑定/形变/动作/贴图/文档/工具/流程）在**开评前定死**。
   一轮锐评必须先声明覆盖哪几个域（`declared_categories`），
   发现每条必须落在**已声明**的域里——超范围先扩声明，
   **不允许把「不知道该归哪」的发现顺手丢掉**（历史上丢的正是这些）。
2. **三档**：`已复核`（主代理用工具/读数重跑过，**必须挂能打开的证据路径**）/
   `待复核`（读了但没重跑）/ `线索`（未验证）。`线索` 不许标 `采纳`。
3. **落地必填、计划另存**：状态 `采纳` 的必须写 `landed`（落到哪个 doc 编号/段落/代码），
   否则下一轮没人知道做没做。**没做的方案写 `plan`，不许写 `landed`**——
   `landed` 专指已落地，机器强制只允许出现在「采纳」上。
   （2026-11-29 复审实测教训：30 条挂起项把计划写进 `landed`，
   下一轮读到「新增 status_consistency.py」就当成已实现，而那文件并不存在。）
4. **证伪留痕**：状态 `证伪` 的必须写 `falsified_by`（被什么读数/工具/哪篇 doc 推翻）。
   **证伪记录比结论本身值钱**——`132` 的四次自我打脸就是靠这个立住的。

状态四选一：`采纳` / `拒绝` / `证伪` / `挂起`。

## 二、轮次索引（生成块 `critique-rounds`）

<!-- auto:critique-rounds -->
| 轮次 | 日期 | 覆盖域 | 发现 | 档位（已复核/待复核/线索） | 状态（采纳/拒绝/证伪/挂起） |
|---|---|---|---|---|---|
| R1-2026-11-28-layout | 2026-11-28 | 工具、文档 | 3 | 3/0/0 | 2/1/0/0 |
| R2-2026-11-29-infoflow | 2026-11-29 | 工具 | 7 | 4/3/0 | 6/1/0/0 |
| R3-2026-11-29-backend | 2026-11-29 | 工具 | 5 | 3/2/0 | 3/2/0/0 |
| R4-2026-11-29-tutorial | 2026-11-29 | 工具、文档 | 9 | 6/3/0 | 6/3/0/0 |
| R5-2026-11-29-chirality | 2026-11-29 | 结构、文档 | 4 | 4/0/0 | 3/0/1/0 |
| R6-2026-11-29-mechanism | 2026-11-29 | 文档、工具、流程 | 5 | 4/1/0 | 3/1/0/1 |
| R7-2026-11-29-infoeng | 2026-11-29 | 文档、流程、工具 | 40 | 40/0/0 | 28/0/2/10 |
| R8-2026-11-29-codesign | 2026-11-29 | 工具 | 6 | 5/1/0 | 4/0/0/2 |
| R9-2026-11-29-dupdesign | 2026-11-29 | 工具、流程 | 9 | 8/1/0 | 7/1/0/1 |
| R10-2026-11-29-codedesign2 | 2026-11-29 | 工具、流程 | 9 | 9/0/0 | 7/0/0/2 |
| R11-2026-11-29-fixverify | 2026-11-29 | 工具、流程 | 6 | 6/0/0 | 6/0/0/0 |
| R12-2026-11-30-viewer-ux | 2026-11-30 | 工具 | 8 | 6/1/1 | 6/0/0/2 |
| R13-2026-11-30-viewer-codedesign | 2026-11-30 | 工具、流程 | 15 | 15/0/0 | 15/0/0/0 |
| R14 | 2026-11-30 | 工具、流程 | 6 | 3/3/0 | 4/0/1/1 |
| R15-2026-11-30-arch | 2026-11-30 | 工具、流程 | 10 | 10/0/0 | 7/1/1/1 |
| R16 | 2026-11-30 | 工具 | 11 | 9/2/0 | 10/0/0/1 |
| R17-2026-11-30-converge | 2026-11-30 | 工具、流程、文档 | 9 | 9/0/0 | 8/0/1/0 |
| R18 | 2026-11-30 | 工具、文档、流程 | 8 | 7/1/0 | 4/0/0/4 |
| R19 | 2026-11-30 | 工具、流程 | 4 | 4/0/0 | 2/0/2/0 |
| R20 | 2026-11-30 | 工具、文档 | 8 | 8/0/0 | 8/0/0/0 |
| R21 | 2026-11-30 | 工具、文档、流程 | 10 | 6/4/0 | 7/0/0/3 |
| R14-2026-12-01-viewer-deform-reliability | 2026-12-01 | 工具、文档 | 12 | 12/0/0 | 12/0/0/0 |
| R22-2026-12-01-ledger-display-reliability | 2026-12-01 | 工具、形变、文档 | 7 | 6/1/0 | 5/0/1/1 |
| R23 | 2026-12-01 | 工具、文档、流程 | 10 | 10/0/0 | 2/0/0/8 |
| R24 | 2026-12-01 | 工具 | 4 | 4/0/0 | 4/0/0/0 |
| R25 | 2026-12-01 | 工具 | 2 | 2/0/0 | 2/0/0/0 |
| R26 | 2026-12-01 | 工具 | 3 | 3/0/0 | 3/0/0/0 |
| R27 | 2026-12-01 | 工具 | 2 | 2/0/0 | 2/0/0/0 |
| R28-2026-12-01-viewer-cross-view-consistency | 2026-12-01 | 工具、文档 | 14 | 14/0/0 | 10/0/0/4 |
| R29-2026-12-01-uv-texture-decoupling-review | 2026-12-01 | 流程 | 1 | 1/0/0 | 0/1/0/0 |
| R31 | 2026-12-02 | 工具、流程、文档 | 10 | 8/2/0 | 5/0/2/3 |
| R32-2026-12-02-ledger-evidence-dedump | 2026-12-02 | 工具、文档 | 1 | 1/0/0 | 1/0/0/0 |
| R33-2026-12-02-external-review | 2026-12-02 | 文档、工具、流程 | 7 | 7/0/0 | 3/0/0/4 |
| R34-2026-12-02-doc-bloat | 2026-12-02 | 文档、流程 | 5 | 5/0/0 | 3/0/1/1 |
| R35-2026-12-02-left-right-logic | 2026-12-02 | 文档、流程、工具 | 9 | 9/0/0 | 9/0/0/0 |
| R36-2026-12-02-dead-evidence-reap | 2026-12-02 | 文档、工具 | 3 | 3/0/0 | 3/0/0/0 |
| R37-2026-12-02-baseline-retire | 2026-12-02 | 文档、工具 | 3 | 3/0/0 | 3/0/0/0 |
| R38-2026-12-03-script-defect-audit | 2026-12-03 | 工具、流程 | 80 | 78/2/0 | 80/0/0/0 |
| R39-2026-12-03-bloat-judgment-audit | 2026-12-03 | 工具、形变、文档、流程 | 5 | 5/0/0 | 0/0/0/5 |
| R40-2026-12-03-plan-ab-review | 2026-12-03 | 工具、形变、文档、流程 | 8 | 8/0/0 | 8/0/0/0 |
| R41-2026-12-04-phase-linkage | 2026-12-04 | 流程、工具、贴图、绑定、文档 | 6 | 1/5/0 | 3/0/0/3 |
| R42-2026-12-04-ref-chain | 2026-12-04 | 工具、流程 | 5 | 3/2/0 | 5/0/0/0 |
| R43-2026-12-05-codedesign | 2026-12-05 | 工具、流程、文档 | 8 | 8/0/0 | 6/0/0/2 |
| R44-2026-12-05-exploration | 2026-12-05 | 工具、文档、流程 | 7 | 7/0/0 | 3/0/1/3 |
| R45-2026-12-05-exploration-broadened | 2026-12-05 | 工具、文档、流程 | 8 | 6/0/2 | 0/0/1/7 |
| R46-2026-12-10-uv-dualview | 2026-12-10 | 工具 | 2 | 2/0/0 | 2/0/0/0 |
| R47-2026-12-10-viewer-tool-drift | 2026-12-10 | 工具、流程 | 6 | 6/0/0 | 5/0/0/1 |
| R48-2026-12-11-viewer-visual-design | 2026-12-11 | 工具 | 5 | 5/0/0 | 5/0/0/0 |
| R49-2026-12-11-viewer-white-model-layout | 2026-12-11 | 工具 | 7 | 7/0/0 | 6/0/0/1 |
| R50-2026-12-11-viewer-crosspage-consistency | 2026-12-11 | 工具、流程 | 6 | 0/6/0 | 3/1/2/0 |
| R51-2026-12-11-viewer-info-flow | 2026-12-11 | 工具 | 5 | 5/0/0 | 5/0/0/0 |
| R52-2026-12-11-viewer-visual-polish | 2026-12-11 | 工具 | 8 | 6/0/2 | 5/0/0/3 |
| R53-2026-12-11-viewer-inspect-views | 2026-12-11 | 工具、流程、贴图、动作、形变 | 14 | 12/0/2 | 0/0/0/14 |
<!-- src: _rigcheck/reports/critique/ledger.json=1 -->
<!-- /auto -->

## 三、未结清清单（生成块 `critique-open`）——**这一节是台账的真正用途**

<!-- auto:critique-open -->
| 发现 | 分类 | 档位 | 状态 | 结论 | 落地 / 待办 |
|---|---|---|---|---|---|
| R2-F5 | 工具 | 待复核 | 采纳 | 坏数据源点击会直接跳转；下拉 option 过长溢出 | docs/105-defect_viewer_2026-11-28.md §信息流三视角审计（第 5 条末） |
| R2-F6 | 工具 | 待复核 | 采纳 | 显示升级九项（stats 网格行 + 最坏 mm 四档色阶、姿态列表 ×gate 色阶 pill、图例条四段硬边界、… | docs/105-defect_viewer_2026-11-28.md §显示升级 |
| R6-F5 | 工具 | 待复核 | 挂起 | 锐评结论三档（已复核/待复核/线索）该由工具强制还是只靠人自律 | 计划：（critique_log.py 已实现机器强制；是否再降一档只在文档标注，未做） |
| R7-F14 | 工具 | 已复核 | 挂起 | docs_lint.py 的 RE_SCRIPT 只认 `_rigcheck/xxx.py`，status.scan… | 计划：_rigcheck/docs_lint.py 扩路径模式（.work/*.py、裸 bl_*.py），并对已自标「存档/过时」的文档放宽 |
| R7-F15 | 工具 | 已复核 | 挂起 | 缺一个「文档状态一致性」检查器：docs/126 标题已写「问题已修复」但正文仍挂着未修复的「下一步（固化）」清单；… | 计划：新增 `_rigcheck/status_consistency.py`（扫「已修复/已完成」与「未修复/下一步/待办」共现且无完成标记的 .md），挂进 doctor |
| R7-F19 | 流程 | 已复核 | 挂起 | ADR 验收口径不齐：ADR-003-芳乃眼部AB.md 完全无「验收口径」（decisions/README.md… | 计划：ADR-003 补「## 验收口径（拍板后必跑）」（选 B 走 run.py shots + glb_uv_peek；选 A 走 deliver 全链 + 四条闸门）；ADR-001 拆出独立段 |
| R7-F20 | 文档 | 已复核 | 挂起 | 12 份资产说明.md 章节骨架互不一致（丛雨「现状/下一步（阶段指针）」、茉子「阶段指针」、莲「known_lim… | 计划：docs/003-PIPELINE.md 给一份 说明.md 标准骨架（机读现状/目录/阶段指针(S几+入口命令)/known_limits/历史），并把 4 份缺「阶段指针」段落的补齐 |
| R7-F22 | 工具 | 已复核 | 挂起 | docs/505 把 `.work/anim_bone_attrib.py`/`edge_weights.py`/`… | 计划：把被文档引为「新工具/公共方法」的 .work/*.py 收敛进 _rigcheck/（precedent: worst_edges.py），docs/505 的「新工具」表改指 _rigcheck/ |
| R7-F23 | 文档 | 已复核 | 挂起 | 面数口径混用：docs/002:80 手写「45–60k 面 / 73 骨 / 面骨比 628–821」（非生成块）… | 计划：002:80 改引用 900 生成块不手写区间；116 表头标「底模 tri（导出前）」并加「交付面数以 asset.json 为准」；108:13 标旧线 |
| R7-F24 | 流程 | 已复核 | 挂起 | docs/900 §四 的「下一步」列是手写判断（900:99 自认「不生成」），必然随资产推进腐坏——S1 四件写… | 计划：doctor 增一条「说明.md / 900 的下一步与 status 阶段不匹配」告警（只提示不自动改写，因为下一步含决策依赖） |
| R7-F25 | 流程 | 已复核 | 挂起 | ADR-001 的三个待决问题（目标平台 / 命名表 / 哪几件进引擎）无任何回答记录，而 docs/900 多行「… | 计划：docs/decisions/README.md 增「待决回答状态」列；ADR-001 三问各附「回答：__（未答）」留白 |
| R7-F31 | 工具 | 已复核 | 挂起 | docs_lint.py 存在三类系统性盲区（实测 docslint 对真实断链报 0 问题）：① `docs/NN… | 计划：_rigcheck/docs_lint.py：RE_REF_BT 允许 docs/ 前缀并解析到真实文件；_resolve 命中多个 NNN-* 时红；反引号路径做通用存在性检查 |
| R7-F33 | 文档 | 已复核 | 挂起 | docs/100 与 docs/502 正文仍引用已丢失的资产路径（`莲-50k-最终绑定.blend`、`obj原… | 计划：100:295 的 --base 改为「基线件已丢失，复现前回 S2 重出」；502:6/:41 路径补（混元3d-3.1）后缀或改指现存件 |
| R8-F1 | 工具 | 已复核 | 挂起 | run.py 是 1022 行的编排+领域规则混合体：_layout_scan 连同 LAYOUT_* 七组词表常量… | 计划：layout 判据抽 layout_scan.py、STAGE_DOCS 抽 stage_docs.py、run.py 回到纯编排；2026-11-29 R10 复核：这两个文件仍不存在（landed 曾误写成完成），故降为挂起。 |
| R8-F6 | 工具 | 待复核 | 挂起 | 退出码语义过载：run() 把 returncode 1 视为正常继续（:296 只拦 not in (0,1)），… | — |
| R9-F1 | 工具 | 已复核 | 挂起 | 公共层与脚本体量严重不匹配，是重复的结构性根因：_rigcheck 100 个脚本 / 18,318 行，公共层只有… | 计划：公共层仍偏薄：riglib 112 行、24/102 脚本 import riglib、23 脚本用 rigcheck_util；opts()/GLB 容器/gate 口径已由 R9-F2~F6 部分落地。余下按 R9-F8 口径，只收『同算法多实现』（OBJ 解析三份见 R10-F9 等），不追求样板零重复。 |
| R9-F9 | 工具 | 待复核 | 采纳 | 入口样板量级已量化但收益未评估：25 处 sys.path.insert 头、62 处 __main__ guard… | 2026-11-29 定案：不做 riglib.cli 入口封装（55 个探针批量改入口风险>300 行样板收益）；改为约定 def main(argv=None) + toollint 规则 4 告警（存量 12 个豁免），docs/003 推进规则 5 同步 |
| R10-F3 | 流程 | 已复核 | 挂起 | 动作闸门实际是软闸：manifest.py:311-318 把 anim_bad 归为 PASS_WITH_LIMI… | 计划：二选一拍板：① 动作超线也进 BLOCKED（manifest 判定 + deliver 退出码计入）；② 明确动作超线归 known_limits 可接受，并把 AGENTS 动作闸门行的『不是风格问题』改成『记为 known_limits』。改前确认 6 件存量是否重判。 |
| R10-F9 | 工具 | 已复核 | 挂起 | OBJ 文本解析至少三份独立实现：obj_peek.py、uv_peek.py、flowcheck.obj_stat… | 计划：抽 _rigcheck/obj_parse.py（v/vt/f 文本解析 + 并查集）供 obj_peek/uv_peek/flowcheck 共用；按 R9-F8 口径只收『同算法多实现』，不追求零重复。 |
| R12-F7 | 工具 | 待复核 | 挂起 | 8/12 件交付件无现成 defect 数据（仅 congyu_sym_animated、unicorn_anima… | — |
| R12-F8 | 工具 | 线索 | 挂起 | 双真值：抽屉点资产=切数据+跳形变页（setAsset(dir,defect)），顶栏下拉=整页 reload 回素… | — |
| R14-F4 | 工具 | 待复核 | 采纳 | tripo_finale 重定向段与 rtt_tripo 文件级合并（docstring 自认超集）；tripo_a… | 工具仓 commit（本批）：不合并文件（docs/120 已明文「轻/重两档入口」为有意分层），而是抽 riglib.retarget_fbx_onto()——配对+多action重定向编排两份 ~40 行收敛单点；帧循环早前已抽 retarget_frame_loop。对拍：芳乃 fbx+22对map 改前后重跑，action 曲线指纹逐位一致 d100c0ad6105；action 命名从 Path().stem（会把 .001 当扩展名剥掉，多段撞名隐患）改为保留全名，属命名修正。 |
| R14-F5 | 工具 | 待复核 | 采纳 | 渲染簇 8 脚本（mesh/pose/hilite/turntable/shot_turnaround/ref_ov… | 工具仓 commit（pose_render 21af6d6 带入 + 本批 hilite_render）：两件渲图脚本正面轴改 facing.detect_facing 自动判（--front-axis 可强制），实测芳乃 +Y 族 front.png 渲出正脸（修复前必为背面）。 |
| R14-F6 | 工具 | 待复核 | 挂起 | joints_symcheck 与 fix_joints_sym 判据逐字一致（PAIRS/阈值/check 主体）… | 计划：symcheck 并入 fix_joints_sym（--check-only 批量模式）；pick_armature 统一 riglib 版（带 DEF-优先策略参数）；改动前先跑 table 回填 |
| R15-F10 | 流程 | 已复核 | 挂起 | 本轮三问的总结论：理解税在跨文件隐式约定而非文件数量（两链各仅 4-7 跳）。最大的三处隐式契约 = deliver… | 计划：架构优化排序：① 三向映射表+doctor 校验（F2/F9，收益最大）② 集中 TOOLS 表（F1/F8）③ trials/ 收编（F6）④ 指针 sidecar（F5）——F3 命名改索引不改名 |
| F9 | 工具 | 待复核 | 挂起 | smart_render/smart_metarig/smart_fingers 三处「OBJ 导入+焊 0.1mm… | 计划：下轮抽 smart 链公共 helper，逐脚本对拍 stageA.blend 输出一致 |
| F8 | 工具 | 待复核 | 采纳 | 「找原始模型目录」口径分叉：docgen._source_tri 按目录名前缀枚举（会漏 glb原始高精度模型 等新… | 见 R17-F4：docgen._source_tri 改文件系统事实口径，6 资产不再漏 |
| R18-F4 | 文档 | 已复核 | 挂起 | 12 份资产 说明.md 活文档里仍留 24 行旧目录名引用（丛雨:19 马庭芦花:21 蕾娜:8,64 小春:18… | 计划：逐资产把活指针改新命名（生成源（…）/智能网格／原始/…），历史段落（所长:12,54 丢件记录）保留原文 |
| R18-F5 | 流程 | 已复核 | 挂起 | docs/148 §七映射表的目标态未完全落地：6 个四变体资产缺层三 v1..v4（四版 obj 扁平并排在 智能… | 计划：二次搬迁轮：建 v1..v4/ 收四变体；莲的 1-/2-（选版对照）留生成源、4-UV 挪 .work/；百可花原始/ 建 v1/v2/。搬前先跑 backup_manifest 刷新。（11-30 用户裁定部分销账：莲 3-blender拆四边面模型/_split/ 六件系四边面死路试验遗留（docs/700 §方案C「仍需先焊」未采纳），已删；整模 obj 与 .work/split_check/ 取证留档；700/701 已加处置注） |
| R18-F7 | 工具 | 待复核 | 挂起 | viewer_serve 顶层 art 无 outfit 晋升时拷入 基准立绘/（v1 目录名）而非 v2 槽位 参… | 计划：晋升落点统一 参考图/原始立绘/；app.js 文案改 生成源（…）/ 口径 |
| R18-F8 | 文档 | 已复核 | 挂起 | docs/002 §11.7 槽位枚举 views/{front,left,right,back,tpose} 缺 … | 计划：docs/002 §11.7 槽位枚举补 lineart（或在文档写明 lineart 属可选槽） |
| R21-F5 | 工具 | 待复核 | 采纳 | run.py flowcheck 是孤儿命令：flowcheck.py 存在且 doctor --asset 进程内… | run.py 新增顶层 flowcheck 子命令（复用 _run_flowcheck；显式错路径 SystemExit 而非静默 SKIP）；实测 `run.py flowcheck 千恋万花-常陆茉子` 正常出 S0–S4 并按首个亮红返回 1（此前 invalid choice） |
| R21-F6 | 工具 | 待复核 | 挂起 | OBJ 解析 4 份独立实现：rigcheck_util.load_obj_faces 权威版之外，part_pee… | 计划：下一轮：part_peek 收敛到 load_obj_faces（逐字重复先收）；渲染样板下沉 riglib 要对照测试证明不减可读性再动 |
| R21-F7 | 文档 | 已复核 | 挂起 | 「asset.json 当前交付文件」四种叫法并存：交付指针(10文件)/主指针(8)/当前指针(18)/指针件(2… | 计划：术语部分已由 docs/017-GLOSSARY.md 结清（R7-F17 采纳）；本条仍欠「docs/502:6 obj原始模型/鞍马小春-和服.obj 不在 148 迁移清单内 = 漏网活指针」——另注意本条 claim 的计数（交付指针10/主指针8/当前指针18/指针件27）与 017 的实测口径不同（138 份规则文档：7/4/15/69），按 017 的复算命令为准 |
| R21-F8 | 文档 | 待复核 | 挂起 | 文档状态自相矛盾无检查器：docs/126 标题「问题已修复」但正文固化清单三步未完成；docs/133「八、未做」… | 计划：下一轮：先人工清 126/133 两处矛盾；检查器（标题状态栏 vs 下一步清单交叉校验）等出现第三例再立项，避免为两例写解析器 |
| R21-F9 | 工具 | 待复核 | 采纳 | reports/_tmp_layout138.json 在 git 跟踪中（git ls-files 命中），属临时… | git rm 跟踪件 reports/_tmp_layout138.json（caf43e3 误入的 layout 快照）；.gitignore 加 `_tmp_*`/`_work_verify_*` 防再入库；盘上未跟踪的 _work_verify_152 与 _tmp_* 渲染件已确认不存在，无需清理 |
| R22-F5 | 工具 | 待复核 | 挂起 | 存量 8 件的 copy_only 至今不可证伪：事后 --stamp-sha 只把基线建在补写时刻（当前 12 条… | 计划：下轮挑 1~2 件（建议芳乃/碧蓝独角兽，峰值低报最狠）重跑 deliver --poses + --note，验证 sha_src 从 stamped 变 freeze、STAMPED_BASELINE 归零，同时刷新 anim 侧 edges_over_gate（现为 None，docs/181 §139 同条） |
| R23-F1 | 工具 | 已复核 | 挂起 | 台账口径四数零结构化：206条finding字段并集仅11键、无任何数值字段,峰值mm/worst[0]/over_… | 计划：给数值类finding加结构化键(peak_mm/worst/over_total/failed_poses+unit+caliber),由probe回填不手抄 |
| R23-F2 | 工具 | 已复核 | 挂起 | 机读友好视图不落盘：api_view的rounds索引/coverage/stats/sha12与is_open未结… | 计划：把api_view汇总+is_open结果+status_at固化落盘(如ledger_summary.json或随save写入),让直读文件方拿到轻量索引 |
| R23-F3 | 工具 | 已复核 | 挂起 | 无--edit-finding命令：set_status只接status/landed/plan/falsified… | 计划：加--edit-finding<id>,复用set_status写前枚举/必填校验,补证据路径写时exists()检查,并补add_finding/add_round/edit_finding写前拒写测试(现写路径零测试,仅set_status有) |
| R23-F4 | 工具 | 已复核 | 挂起 | 写路径两处小缺口：add_finding不校验证据路径存在性(critique_log.py:518只判已复核必须挂… | 计划：写时逐条os.path.exists(剥:行号后)校验evidence;加next-id助手或让--id可选自动分配 |
| R23-F5 | 工具 | 已复核 | 挂起 | 正在跑的8123服务不含台账页：curl /api/critique实测404,进程启动早于viewer_serve… | 计划：重启8123即解(页面靠viewer.sha自述新旧,docs/146设计);AI走既定契约撞404前应先读/api/status比对sha |
| R23-F6 | 工具 | 已复核 | 挂起 | "数值类锐评需回blender复核"在UI缺位：台账页只有tier档位(已复核/待复核/线索),无针对待复核+数值类… | 计划：给tier=待复核的数值类finding加警示标记/tooltip,呼应F1结构化后自动识别 |
| R23-F9 | 工具 | 已复核 | 挂起 | a11y运行时校验零覆盖台账页：grep crit/ledger在viewer_a11y_check.py命中0(同… | 计划：给a11y脚本补crit页检查(筛选select可达性/搜索框label/表格语义) |
| R23-F10 | 流程 | 已复核 | 挂起 | AGENTS两条成文规矩零工具化：数值类锐评不直接采信须回blender-b复核、锐评只读不得改交付件——grep … | 计划：R6-F5同族悬案:是否在写路径加数值类须blender证据的软提示,待拍板(不自动拦截,属决策依赖) |
| R28-F2 | 文档 | 已复核 | 挂起 | 阶段轴三套口径并存：台账帮助写「素材S0→变体S1→形变S2–S3→动作S4→UV S5」，rail 与 PAGE_… | 计划：帮助文案按 STAGE_MIN 生成或改为引用教程层单一事实源。 |
| R28-F4 | 工具 | 已复核 | 挂起 | 处置优先级两套编码：app.js 手写 PART_ACTION_WEIGHT 4/3/2/1/1/0，生成件 rea… | 计划：排序权重由 FLAG_SPEC.rank 派生，别再手抄第二张优先级表。 |
| R28-F5 | 工具 | 已复核 | 挂起 | UV 热区身高带标签按 k*20+2% 等分排布，而同页 BAND_EDGES=[0,.20,.45,.70,.85… | 计划：标签 bottom 由 BAND_EDGES 中点而非等分索引计算。 |
| R28-F7 | 文档 | 已复核 | 挂起 | 注释称 rail 与页内两名「已统一成形变定位」，但 index.html rail 与页面标题仍写「形变」，app… | 计划：统一文案为 PAGE_META 的「形变定位」并删掉旧词。 |
| R31-F5 | 工具 | 已复核 | 挂起 | stdout 仍是编排层的摘要通道：1,043 处 print / 0 处 logging，DIGEST+keep … | 计划：给探针定结果 schema（单一 writer + 版本字段），同时收掉 DIGEST/keep 与各写各的落盘；工作量比本轮三件大一个量级，另开一轮 |
| R31-F6 | 工具 | 待复核 | 挂起 | 编排台账覆盖率 10%：TOOLS 登记 15 / 盘上 144 件（未收编 88、疑似重复 1）；142 件平铺仓… | 计划：先收编 run.py 实际驱动的常用件再谈包化；包化要把 142 件全搬一遍，收益不抵本轮成本——规则 15 已把「宿主可见性」这个真痛点先接住 |
| R31-F7 | 工具 | 待复核 | 挂起 | 查看器模块化只搬走 14.4%：app.js 4,035 行 vs js/*.js 合计 681 行，顶层 let/… | 计划：按渲染域再切（形变页/变体页/UV 页），每切一块把 curAsset/D/stat 等顶层可变状态收进显式 store；前置条件是 defect_viewer 契约闸随迁移更新 |
| R33-F4 | 流程 | 已复核 | 挂起 | S6=0 是产品定义缺口，不是普通待办；继续扩 S0-S1 供给只会扩大中间件库存 | 计划：先做垂直样板：一个角色+一个平台+一套动作+完整通过；建议 VRM 单角色样板补齐 Humanoid/blink/物理/单图集/引擎验收；与 ADR-001 合并拍板 |
| R33-F5 | 工具 | 已复核 | 挂起 | 验收体系容易形成'自制尺子、自己判卷、自己解释成绩'：单骨极限旋转测试多但真实动作覆盖不足，极限姿态不合格可写进 k… | 计划：验收分三类：结构完整性 / 用途适配性 / 质量回归；增加真实动作集、典型镜头视觉检查、外部商用样本、目标引擎运行验收 |
| R33-F6 | 工具 | 已复核 | 挂起 | 工具链是'脚本群岛'：大量 Python 平铺、每个脚本自己处理 sys.path、上千处 print 无统一 lo… | 计划：先做三个基础抽象：ProbeResult / ReportWriter / AssetRelease；按领域拆目录 probe/pipeline/release/viewer/governance/tests；保留 run.py 作为薄 CLI；与 docs/220 既有 backlog 合并 |
| R33-F7 | 流程 | 已复核 | 挂起 | 三仓设计把'物理路径不变'误认为'系统没有拆分'：版本、提交、恢复和引用关系都拆开了，对 AI 自动操作尤其昂贵 | 计划：收成单工程仓：文档+工具+manifest+测试+轻量验收摘要统一版本管理；大二进制继续外部存储；用 manifest 记录内容哈希；与 ADR-005 合并拍板 |
| R34-F4 | 文档 | 已复核 | 挂起 | 跨文档重复集中在 5 条高频主题墙（朝向 6 篇/焊接 3 篇/UV岛壳 4 篇/姿态通道 3 篇/ARP分件 4 … | 计划：不重写旧文（违背改判留痕）；在高频主题墙最早一篇头部加「后续判据索引」生成块，由 table --write 回填 |
| R38-F56 | 工具 | 待复核 | 采纳 | anim_render.py 的正面轴默认**硬编码 +Y**，对 ±X 朝向的资产默认渲出侧视图。:62 `axi… | 第二十批：默认轴不再硬编码 +Y。抽 facing.resolve_front（--axis 覆盖 → detect_facing 脚趾骨 → 交付基准 +Y 回退并打印原因）+ front_cam_offset / front_ortho_width 两个纯函数；布光 key/fill 改为跟 front 走（原先写死 ±Y，±X 件等于侧光）；打印 CAM front/source/loc/ortho。Blender 5.2 合成夹具（脚踝→脚趾指 +X、肩宽 Y=2.0）：旧默认相机 (0,6) ortho 1.8（侧视图当正面 + 裁掉 2.0 肩宽）→ 新默认 (6,0) ortho 2.4；--axis Y 覆盖仍回 (0,6)；--face back → (-6,0)；端到端真渲一次通过。test_anim_readout +10 |
| R38-F62 | 工具 | 待复核 | 采纳 | animlib_extract.py 盲取 action 的 slots[0] 并吞掉异常 → 多 slot 源件上… | 第二十批：盲取 slots[0] 改走 riglib.bind_action（OB+骨架名精确匹配；单 slot 且未绑到别人时兜底）；匹配不到 SKIP_SLOT 跳过、全骨恒等 CLIP_EMPTY 不写盘；clip 记 slot 出处；退出码 0/2。端到端（相机动画+骨架动画导出 GLB 再抽）：旧版写 CamSwing.json bones={} bones_moved=0 且 rc=0 无报错 → 新版 CLIP_EMPTY 未写盘 + WARN。顺带撞出第三病根：5.2 里 slot 绑错时 frame_set 不重算骨架，骨停在上一条动作末帧的姿势（实测读到 (0.924,0,0,0.383) 而非 rest）→ 每换动作先 clear_pose(keep_mode=True)，绑错必读成恒等。非回归：3 个真实源重抽与库里 clip 逐值比最大分量差 0.0；7 个源实测全 1 slot（FBX OBSlot / GLB OBArmature）。test_anim_readout +8 |
| R39-F1 | 工具 | 已复核 | 挂起 | 冻结读数不记规则版本，判据一改全部旧读数静默作废，status 查不出。实测：glb_gate.py:432-435… | 计划：落地 docs/738 §四方案 A：manifest 抄 tool_rev/src_sha256；rig_families 加 RIG_FAMILIES_REV 并入 glb_gate 的 tool_rev；probe_deform/anim_probe 加 PROBE_REV；status 出黄旗；toollint 规则 16 扩到 asset.json 的 checks。 |
| R39-F2 | 形变 | 已复核 | 挂起 | 形变闸门判据零判别力：8/8 交付件全红，超线率 32.19%–76.03%（丛雨 61.19/茉子 59.36/芳… | 计划：落地 docs/738 §四方案 B：量级横向比（面数归一）+ 同资产 vs 上一版 peak_mm 报告项；known_limits 门槛不动（否则 LIMITS_WASHED 假红）；与 R33-F3 五态分解合并拍板，不另起相对阈值。 |
| R39-F3 | 工具 | 已复核 | 挂起 | budget 闸门口径自相矛盾：(a) 重复计数——run.py:62 用 root.rglob('asset.js… | 计划：rglob 排除 _rigcheck/.work/（或只认资产根的 asset.json）；对齐退出码与文案：要么 budget 明确不是闸门（退出码 0 + 黄旗），要么升格为闸门并写清口径。 |
| R39-F4 | 工具 | 已复核 | 挂起 | E 层「存档层」永不退役：docs/016 E 层点名 46 个、盘上在 35 个、已死 11 个（1 个脚本 db… | 计划：按 docs/738 §四方案 C 分档处置：A 档进 run.py 子命令 / B 档进 TOOLS 台账 / C 档退役进 legacy；016 的 E 层改写成已退役清单 + docs 编号；toollint tools-registry 改硬红防复发。 |
| R39-F5 | 流程 | 已复核 | 挂起 | 产物目录的「维」没分开（前四个病灶都量不到的第五类臃肿）：8/8 交付件的 绑定成品/ 全是平铺，合计 107 个文… | 计划：按 docs/738 §四方案 F 分阶段：先立目录规约 + status 出黄旗 LAYOUT_FLAT；deliver 新件默认写 绑定成品/<服装>/<线>/ 且新件不经过平铺；存量只在『该资产要出第二套服装』时按需迁并同步改指针（迁移动机=业务需要，不是大扫除）；ARP 遗留移进该资产 .work/。不做一次性全迁 8 件。 |
| R41-F1 | 流程 | 待复核 | 挂起 | why层判据是约定不是结构：产物层(A)与机器判据层(B)真正共享，why层(C)靠人肉重发现。实锤断点：四视图观感… | — |
| R41-F2 | 工具 | 待复核 | 采纳 | S3及之前判定只共享产物不固化：s3gate/rigfit/budget的verdict走stdout/可选--js… | manifest --s3gate→checks.s3gate + status S3GATE_NOT_FROZEN（commit 5d79e05，test_s3gate_freeze 18 项）；run.py budget/rigfit 新增 --json 机读出口（test_cli_json 14 项，含 tool_rev 判据版本）；flowcheck 默认接线实测 0/10 假红，已拆 R41-F6 挂起并固化在 _run_flowcheck docstring |
| R41-F3 | 流程 | 待复核 | 采纳 | 人机'读共享判不共享'：人机同源共享落盘读数JSON（呈现层互通：三态判定/警告条/口径警示均落地），但裁定层割裂—… | viewer_serve.py POST /api/verdict + _s35_apply_verdict（原子写/锁/fv_*白名单）；js/uv.js S3.5 三项按钮与 window.__S35；app.js snapshot().s35 归属守卫；contract.json vw-s35-verdict/s35；测试 19 项（2026-12-06 已归并进 _rigcheck/test_verdict.py）；docs/204 §七、docs/1007 §四补记 |
| R41-F4 | 绑定 | 待复核 | 采纳 | S4形变判据版本未随读数固化：docs/738方案A只覆盖glb_gate，deform_probe/deform_… | redo_weld.py 焊接入口 WELD／BLOCKED／SKINNED_INPUT exit 2（R41-F4，commit f700aac）；三探针 RULE_SOURCES/tool_rev 已在 R39 落库（probe_deform/anim_probe/glb_probe 均有 REV+manifest 固化），存量 asset.json 缺版本属未重跑数据非代码缺口 |
| R41-F5 | 工具 | 待复核 | 挂起 | 正面清单（真的共享了思维的机制）：known_limits抗洗（manifest merge_limits默认保留+… | — |
| R41-F6 | 工具 | 已复核 | 挂起 | flowcheck 不能直接默认接 doctor：实测枚举 8 个有交付指针的资产 → 0/10 全绿，全是假红。根… | — |
| R42-F3 | 工具 | 待复核 | 采纳 | test_variant_scan 的 GROUND_TRUTH（整模变体数）与生产 obj_count（输入侧 o… | docs/739-script_defect_audit_2026-12-03.md §4.20（真值表退役）+ test_variant_scan.py 改绑 status_scan._mesh_files、8 合成 case、--selfcheck |
| R42-F5 | 工具 | 待复核 | 采纳 | obj_count 该不该有对外语义，尚无裁定（R42-F3 退役真值表时浮出）。事实：全仓 0 处业务消费方——前… | docs/739-script_defect_audit_2026-12-03.md §4.21（口径拍板：逐服装层各算）+ status_scan.py 抽出 _mesh_files_by_outfit 单源（_mesh_files 改为其 flatten）、rec.obj_by_outfit 分组计数、status 打印多组展开；test_regression 服装层用例 +2 断言（分组逐项相等、分组之和==合计）；docs/016 status 行同步 |
| R43-F1 | 工具 | 已复核 | 挂起 | _rigcheck 不是 Python 包：221 个顶层 .py、0 个 __init__.py，174 个文件靠… | 计划：长期：把 _rigcheck 改成包（相对 import）。短期护栏：toollint 加「顶层模块名黑名单」防未来与 stdlib/三方撞名。 |
| R43-F4 | 文档 | 已复核 | 挂起 | 元/过程工具体量已与引擎持平，改一次 schema 触发多点同步：纯治理文档/锐评工具 ≈ 核心探针——docgen… | 计划：把 docgen/docs_lint/docdup/critique 的公共「扫 docs + 解析生成块」抽一层；合并过度细分的规则种类。 |
| R44-F1 | 工具 | 已复核 | 挂起 | 探索成本呈双峰，由提问分辨率决定，而非总量：具体标识符级查询（over_line_poses / BUDGET_TI… | 计划：在 docs/016 增一列「常见症状关键词」，或在 AGENTS 快速表下补 10 行「症状→先跑哪个」；每行候选 ≤3 且带判据 doc 号，防止又长成第二张全量表。 |
| R44-F4 | 文档 | 已复核 | 挂起 | 文档是累积报告而不是手册：docs/ 225 篇中 200 篇文件名带日期，头部服役 现役 162 / 证据 62；… | 计划：docs/README 的全量索引已有按号入口，评估加一节「按问题域 → 现役文档」的筛选视图，或在索引里把「证据」档视觉降级；属结构性调整，先拍板，不擅自移动文件。 |
| R44-F7 | 工具 | 已复核 | 挂起 | refs 只答「谁提到我」的实时查询，不产出可分发的引用图：问「改这个签名会炸谁」仍要按脚本逐个查。144 个字符串… | 计划：把 toollint 现有的「被谁引用」检查（_script_refs）扩成可导出引用表，或至少给 144 个字符串契约脚本在头注写明调用方；不新建手写台账，避免第二真源。落点若走 reports/ 需先按 docs/219 判「账还是料」。 |
| R45-F1 | 工具 | 已复核 | 挂起 | 数据仓读数无「按资产+类型」检索入口：读数分三层（现行=asset.json checks 内联摘要、历史=repo… | — |
| R45-F2 | 文档 | 已复核 | 挂起 | 数据仓命名混杂：reports 70 子目录中英混用（中文 14/英文 56）；shots_* 目录名=生成源 GL… | — |
| R45-F3 | 流程 | 已复核 | 挂起 | 前端测试覆盖缺口：17 源模块 2,699 行仅 4 个同名 test + 2 个测 util 内函数，13 模块无… | — |
| R45-F4 | 工具 | 线索 | 挂起 | app.js 4,008 行仍是最大单文件（111 函数/38 顶层 let/var），且被 tsconfig 刻意… | — |
| R45-F5 | 文档 | 已复核 | 挂起 | 入口层症状反查缺失：症状词 fanout 高（超线 82/焊 78/岛数 56/穿模 20 篇，docs/ 全树）；… | — |
| R45-F6 | 文档 | 线索 | 挂起 | reports 一词两义未进术语表：主仓顶层 reports/=生成侧中间件（docs/004/124 认领 rep… | — |
| R45-F8 | 工具 | 已复核 | 挂起 | code_index.py 只扫 *.py（code_index.py:61 glob），前端符号无反查通道——「这… | — |
| R47-F5 | 流程 | 已复核 | 挂起 | 控制台没有 U1/U2/S6 的页面（PANESET 8 页只有形变/动作），绑定侧只有质检视角；U2 的 post… | 计划：后续单独开绑定侧页（U1/U2/S6）：先把 postbind_suite/suite.json 接成只读面板，再决定是否拆页 |
| R49-F6 | 工具 | 已复核 | 挂起 | P2 · 「白模」页概览卡挂的是分色图：vcard img src 为 part_color 连通块分色渲染 *_p… | 计划：白模页概览卡缩略图换纯灰 clay 渲染（现挂分色图）：需 part_peek 侧出 clay 截图或前端灰底重绘，属新读数链路，留 S2 下一轮 |
| R50-F1 | 工具 | 待复核 | 采纳 | 跨页空态语言不统一：八页签各写各的空态——概览用 ascii-sphere 呼吸球（home.js:38）、动作用 … | viewer.css 新增 .empty-state 公共 chrome（padding/border/radius/font-size:12px/line-height + code 命令样式 + .empty-cap 说明）+ .err 失败态变体（warn 色系区分『出错』与『真空』）+ .in-table 表格内变体（去整卡 chrome 贴合列宽）。tools.js 4 处 .empty 改 .empty-state（加载/无匹配走基础态；读不出/有毛病走 .err）——工具页 .empty 零定义是最大收益点，从 21.7px 裸字变 44.6px 有盒卡片、对比度 16.02→5.17（归一到 AA 区间）。defect_tabs.js .dempty 加 .empty-state.in-table（保留表格上下文 14px 2px、无边框无背景、11px，对比度 5.45 过 AA）。浏览器 CDP 复测两处真渲染出 chrome、对比度全过 AA。回归：a11y_check 全过、stage_labels 13/13、nogl 17/17、10 mjs 全过。范围收敛如实记：anim/ref/uv 三处不动——anim 的 .guide 琥珀卡+.anim-skeleton 骨架、ref 的 .ref-empty 槽位格、uv 的 .s35-bridge.empty 桥卡（带 publish/testid 状态副作用）都是页级特异且 chrome 自洽，强抽 .empty-state 反而破坏页级语义（A 源码审计 + B 浏览器量测双向印证）。【颜色占位事实修正】：原计划『待 R52-F5 落地 --empty-* token 后替换』——但 R52-F5 已结清（commit 5e2acb6）却只收了 --warn-*/--row-hover/--focus-ring，未做 --empty-tx/--empty-bg/--empty-line；故 .empty-state 颜色现用 --dim/--line/--warn-* 占位即当前最优，空态 token 尚未立项，留待后续单收。A 发现的 5 个碎片空态类（.pose-empty/.uv-hot-empty/.s35-art-empty/.s35-obs-empty/.cmd-empty）本轮未收，留单独轮。 |
| R50-F2 | 工具 | 待复核 | 采纳 | pane 内联样式破例：.pane 统一 padding:22px 26px 28px（viewer.css:143… | index.html:346/350 删 pane-tools/pane-ledger 的内联 padding/flex-direction（只留 display:none 初始态）；viewer.css:145 新增 #pane-ledger{padding:0;flex-direction:column} 收编台账页意图（pane 当 flex 容器、边距由内部 .ltabs/.lsec 自管），工具页归一到 .pane 默认 padding:22px 26px 28px。showPane 内联 display:flex 与 class flex-direction:column 不冲突（不同属性）。回归：test_viewer_stage_labels 13/13、test_viewer_nogl 17/17、viewer_a11y_check 全过。 |
| R50-F6 | 工具 | 待复核 | 采纳 | 数据表全部缺表格语义：工具页/锐评队列/概览检查表/动作段表/贴图表/形变表六处 <table class="pt"… | 13 处有表头的表补 scope：tools.js(7)/crit_panel.js(20，三张表)/home.js(3)/anim.js(5)/util.js(117 行 3)/uv.js(19，三张表)/variant_reads.js(12，含行首 th 用 scope=row)；viewer_a11y_check.py 加第 12 类断言「有表头的表每个 th 带 scope」，真浏览器 CDP 验过（台账 crit 页全过）。局限如实记：texture.js:105 与 util.js:150 两张是无头表（纯 tbody 数据行）不适用 scope；台账页排序是 select 下拉（index.html:362）非表头点击，无 aria-sort 可加——原 claim 的 aria-sort 半句对下拉排序不适用。回归：a11y_check 全过、stage_labels 13/13、nogl 17/17、10 个 mjs 单测全过。 |
| R52-F4 | 工具 | 线索 | 挂起 | 线索 · 子代理报「.dempty 指引 0×0 藏在 display:none 面板，用户永远看不到」，主代理复测… | 计划：激活 defect 页 + 无 GLB 资产复现，确认 dPoseTable 空态是否真不可见，再定采纳/证伪 |
| R52-F6 | 工具 | 已复核 | 挂起 | P2 · 字号阶梯无刻度：源码侧实测 10 档（9/10/11/12/13/14/15/17/20/22），孤档 1… | 计划：塌缩 6 档（10/11/12/14/17/20）：13→12、15→14、22→20、删 14 单例并入 15→14 链；与 F1 一并做需一轮视觉回归 |
| R52-F8 | 工具 | 线索 | 挂起 | 线索 · viewer.css:1106–1186（.nogl-note/.job-list/.tools-*/.p… | 计划：尾段补缩进+分节注释，顺带把段内裸 hex 换 token；可与 F5 同车 |
| R53-F1 | 贴图 | 已复核 | 挂起 | P1 · UV 双视图把 120k 顶点截断静默当全件：小春 koharu_tripo_refit_final_an… | 计划：短期：读 /api/uvmesh 的 truncated，在 3D 卡打「几何截断」badge，2D 岛数改用读数 r.uv_islands 并注明「2D 近似/截断子集」，不再把 10,246 当整件；中期：按 mesh 分块加载或后端全量轻量化，保证 2D 图完整。 |
| R53-F2 | 贴图 | 已复核 | 挂起 | P2 · 同一「UV 岛」在页面上三套口径并存：读数 517（glb_uv_peek 共享顶点并查集）、2D 视图 … | 计划：先定闸门口径（建议以 glb_uv_peek 的共享顶点并查集为唯一判据），2D 图改名「2D 连通块（近似）」或复用同一实现；UI 同时给出两个数时标注差值原因；与 R11-F1/R38-F43 合并结清。 |
| R53-F3 | 动作 | 已复核 | 挂起 | P1 · 动作表「帧」列实为采样帧数，却与「最坏帧」原片帧号并排：小春 walk_cycle 显示「帧 13 / 最… | 计划：表头改「采样帧」，并加 tooltip「采样帧数（约 25%），最坏帧为原片帧号」；若 asset.json 有总帧/采样率则并排显示，否则明确「总帧未记录」。 |
| R53-F4 | 动作 | 已复核 | 挂起 | P1 · 动作页头部在服装不符时先 early-return、后赋值 #animAsset：小春页显示「归属 未登记… | 计划：先算头部（gate 用 anim_probe.gate_mm → status.gate_mm）、再判 early-return；无逐帧 meta 但有 anim_summary 时写「动作段摘要 N 段 · 逐帧读数未登记」，不再说「本资产无动作读数」。 |
| R53-F5 | 形变 | 已复核 | 挂起 | P1 · 形变页资产级 glb_gate PASS 不读新鲜度：丛雨 files.glb.stale=content… | 计划：glbGateBriefHtml(gg, {stale, flags}) 增行：stale=content_changed → 黄条「读数过期：交付件指纹已变，PASS 是旧件判词」；有 RULE_REV_UNKNOWN → 「判据版本未固化」；不把报告项升级成 pass/fail，只做披露。 |
| R53-F6 | 流程 | 已复核 | 挂起 | P2 · 指针「槽位回找」静默改路径，页面按 raw 判归属：丛雨 asset.json 的 files.glb.r… | 计划：归属改从 files.glb.path 解析（rigcheck-dist/<asset>/<outfit>/...），并在概览/形变页显示 resolved_by 与 raw→path 对照；回找不到时继续报缺件，不把回找当 exact。 |
| R53-F7 | 工具 | 已复核 | 挂起 | P2 · 左栏切页不写 URL：showPane(k) 只切 pane/标题，不调 syncUrl；rail 处理器… | 计划：在 rail 处理器的 showPane 后统一 syncUrl()（defect 分支也补），或让 showPane 默认 sync 但内部恢复调用时带 {sync:false}；回归：四页切换后 location.search 的 tab 与可见页一致，刷新同页。 |
| R53-F8 | 工具 | 已复核 | 挂起 | P2 · 共用 3D canvas 的无障碍名固定为「3D 形变视图」，并宣称「逐条超线边与接缝读数在『读数表』子页… | 计划：updateCanvasLabel 按当前页给视图名（白模 3D/UV 3D/动作逐帧/形变），形变专属提示只在 defect 页追加；静态 label 改中性「3D 视图（读数加载中）」。 |
| R53-F9 | 贴图 | 已复核 | 挂起 | P3 · UV 成本卡的「尺寸 / 零面积三角」把两个判据塞进一格：`合规`只回答 POT 尺寸，254 个零面积三… | 计划：拆两格：「贴图尺寸」与「零面积三角」；零面积按 tris 占比着色并标容忍线；不改判据。 |
| R53-F10 | 工具 | 已复核 | 挂起 | P1 · 白模 3D 摘要把「未跑分件探针」显示成绿色 0 可疑：摘要的 n_suspect 只来自 partmap… | 计划：摘要优先用 obj_three 现算 parts 的 suspect 数，并标「未登记，3D 现算」；无现算数据时显示「—」而不是绿色 0。卡片 title 区分 broken 与未登记；未登记可开 3D 时明确写「分件现算」。 |
| R53-F11 | 贴图 | 已复核 | 挂起 | P1 · S5 桥卡「X/Y 已确认」把目视三态与去光照/分辨率/PBR 产物等非目视项混进同一分母：uv.js:5… | 计划：桥卡拆分「目视 fv_* X/Y 已判」与「全项 X/Y 已过」两个计数；resourceBar 用 fv_* 判观感进度，decision/产物项只作前置条件；不改三态判据。 |
| R53-F12 | 贴图 | 已复核 | 挂起 | P1 · UV 页顶部绿色 PASS 落在「无贴图/无密度」件上：芳乃 朝武芳乃-私服-v4-uv.glb 读数 t… | 计划：无贴图且无 pbrTwin/密度时，chip 改「布局可查 · 密度未测」并置 warn 色，title 说明 PASS 只覆盖 UV 布局/方法；有 pbrTwin 时沿用同源 PBR 读数并标来源。 |
| R53-F13 | 工具 | 线索 | 挂起 | 线索 · 白模「跨度/跨≥3 带长壳」用写死 Y 轴包围盒：app.js:506-513 bandSpan 读 bb… | 计划：用 part 的 y_band/up 轴元数据算 bandSpan，或统一由后端带出 band 跨度；找一个非 Y-up GLB 实测后再定采纳/证伪。 |
| R53-F14 | 工具 | 线索 | 挂起 | 线索 · 同批选版线索表把缺失指标渲染成 0：variant_reads.js:56-60 `Number(v.me… | 计划：缺失值保留 null 并显示「—」/不计条长，排序与「基准版」选择排除无读数版本；用部分指标资产做回归。 |
<!-- src: _rigcheck/reports/critique/ledger.json=1 -->
<!-- /auto -->

## 四、分类覆盖（生成块 `critique-coverage`）

<!-- auto:critique-coverage -->
| 主题域 | 发现数 | 未结清 |
|---|---|---|
| 结构 | 3 | 0 |
| 绑定 | 1 | 1 |
| 形变 | 5 | 2 |
| 动作 | 2 | 2 |
| 贴图 | 5 | 5 |
| 文档 | 73 | 15 |
| 工具 | 340 | 66 |
| 流程 | 36 | 15 |
<!-- src: _rigcheck/reports/critique/ledger.json=1 -->
<!-- /auto -->

## 五、开新一轮锐评怎么做

> 每轮同时遵守 [`docs/README.md` 的注意力预算](../README.md#每轮注意力预算2026-11-30)：
> 一轮一个主问题、默认不超过 10 条发现；超量按域拆轮，**不截断、不丢未分类发现**。

0. **先写开评卡**：本轮问题 / scope、覆盖域、停止条件、分片预算。
   每个子代理至多 5 条发现、200 字结论、8 个证据定位；先看本页生成块确认既有轮次，
   只有写台账时才整份加载 JSON，查询目标轮不要展开全树历史。

1. **先声明范围**：写 `id` / `date` / `scope` / `declared_categories`，
   存进 `ledger.json` 的 `rounds[]`——**先存再评**，不是评完再整理。
2. **发现逐条落**：一条发现一项 `findings[]`，`claim` 写「发现了什么」，
   `evidence` 写证据路径（仓库相对路径，机器会检查存不存在）。
3. **主代理复核**：复核过的升 `已复核` 并把证据补上；没复核的留 `待复核`。
   **数值类结论一律回 `blender -b` 复核**——锐评子代理的天然产物是散文，
   散文进编号文档前必须挂读数（`docs/README.md` §结论必须挂证据）。
4. **裁决**：采纳 / 拒绝 / 证伪 / 挂起。采纳写 `landed`，证伪写 `falsified_by`。
5. **跑校验**：`python _rigcheck\run.py critique .`（或直接 `doctor`）。
6. **刷新索引**：`python _rigcheck\run.py table --write`。
7. **收口**：写一句「本轮已答 / 仍未答 / 下一轮入口」；达到预算立即停，余项开新轮。

跨文件审计按模块拆给 Explore / 通用子代理；子代理只回传「结论 + 严重度 + `文件:行` + 证据路径」，
不回传源码 dump。主代理只复核决定性证据，重复读同一段不会增加可信度。
部分完成、仍有计划时，在 `plan` 写清剩余项，不能把计划伪装成已落地。

**推荐证据卡格式**：`Rxx-Fn｜域｜档位｜状态｜结论一句｜证据 文件:行｜landed/plan/falsified_by`。

## 六、边界

- **锐评结论不直接等于资产状态**。资产状态只认 `status.json` / `asset.json`
  （AGENTS「与手写状态冲突时以机读为准」）。台账记的是「**发现了什么、怎么处置**」。
- **本台账不替代四条闸门**。它是发现与处置的账，不是通过/不通过的判据。
- **子代理不得直接改交付件与 `asset.json`**。锐评只读——
  要动资产走正常出库链（`run.py deliver --poses`）。
