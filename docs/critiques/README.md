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
| R7-2026-11-29-infoeng | 2026-11-29 | 文档、流程、工具 | 40 | 40/0/0 | 25/0/2/13 |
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
| R33-2026-12-02-external-review | 2026-12-02 | 文档、工具、流程 | 7 | 7/0/0 | 2/0/0/5 |
| R34-2026-12-02-doc-bloat | 2026-12-02 | 文档、流程 | 5 | 5/0/0 | 3/0/1/1 |
| R35-2026-12-02-left-right-logic | 2026-12-02 | 文档、流程、工具 | 9 | 9/0/0 | 8/0/0/1 |
| R36-2026-12-02-dead-evidence-reap | 2026-12-02 | 文档、工具 | 3 | 3/0/0 | 3/0/0/0 |
| R37-2026-12-02-baseline-retire | 2026-12-02 | 文档、工具 | 3 | 3/0/0 | 3/0/0/0 |
| R38-2026-12-03-script-defect-audit | 2026-12-03 | 工具、流程 | 78 | 74/4/0 | 0/0/0/78 |
| R39-2026-12-03-bloat-judgment-audit | 2026-12-03 | 工具、形变、文档、流程 | 5 | 5/0/0 | 0/0/0/5 |
| R40-2026-12-03-plan-ab-review | 2026-12-03 | 工具、形变、文档、流程 | 8 | 8/0/0 | 8/0/0/0 |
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
| R7-F18 | 文档 | 已复核 | 挂起 | AGENTS.md 395 行违反自己「只写会改变行为的规则，细节引到 docs/」的约定（:376），成了技术细节… | 计划：AGENTS.md 顶部加「目录 + 每节对应 docs 编号」，重复条目标「权威在 docs/00x」，长段落收缩为「见 docs/xxx」 |
| R7-F19 | 流程 | 已复核 | 挂起 | ADR 验收口径不齐：ADR-003-芳乃眼部AB.md 完全无「验收口径」（decisions/README.md… | 计划：ADR-003 补「## 验收口径（拍板后必跑）」（选 B 走 run.py shots + glb_uv_peek；选 A 走 deliver 全链 + 四条闸门）；ADR-001 拆出独立段 |
| R7-F20 | 文档 | 已复核 | 挂起 | 12 份资产说明.md 章节骨架互不一致（丛雨「现状/下一步（阶段指针）」、茉子「阶段指针」、莲「known_lim… | 计划：docs/003-PIPELINE.md 给一份 说明.md 标准骨架（机读现状/目录/阶段指针(S几+入口命令)/known_limits/历史），并把 4 份缺「阶段指针」段落的补齐 |
| R7-F21 | 文档 | 已复核 | 挂起 | 孤儿文档两篇：`_animlib/catalog.md`（被 docs/131 引用为用法+读数+禁忌，但没进 do… | 计划：_animlib/catalog.md 进 docs/README.md 清单并标「唯一不可再生资产」；unicorn_girl_rig_QC.md 迁 docs/ 编号存档 |
| R7-F22 | 工具 | 已复核 | 挂起 | docs/505 把 `.work/anim_bone_attrib.py`/`edge_weights.py`/`… | 计划：把被文档引为「新工具/公共方法」的 .work/*.py 收敛进 _rigcheck/（precedent: worst_edges.py），docs/505 的「新工具」表改指 _rigcheck/ |
| R7-F23 | 文档 | 已复核 | 挂起 | 面数口径混用：docs/002:80 手写「45–60k 面 / 73 骨 / 面骨比 628–821」（非生成块）… | 计划：002:80 改引用 900 生成块不手写区间；116 表头标「底模 tri（导出前）」并加「交付面数以 asset.json 为准」；108:13 标旧线 |
| R7-F24 | 流程 | 已复核 | 挂起 | docs/900 §四 的「下一步」列是手写判断（900:99 自认「不生成」），必然随资产推进腐坏——S1 四件写… | 计划：doctor 增一条「说明.md / 900 的下一步与 status 阶段不匹配」告警（只提示不自动改写，因为下一步含决策依赖） |
| R7-F25 | 流程 | 已复核 | 挂起 | ADR-001 的三个待决问题（目标平台 / 命名表 / 哪几件进引擎）无任何回答记录，而 docs/900 多行「… | 计划：docs/decisions/README.md 增「待决回答状态」列；ADR-001 三问各附「回答：__（未答）」留白 |
| R7-F31 | 工具 | 已复核 | 挂起 | docs_lint.py 存在三类系统性盲区（实测 docslint 对真实断链报 0 问题）：① `docs/NN… | 计划：_rigcheck/docs_lint.py：RE_REF_BT 允许 docs/ 前缀并解析到真实文件；_resolve 命中多个 NNN-* 时红；反引号路径做通用存在性检查 |
| R7-F33 | 文档 | 已复核 | 挂起 | docs/100 与 docs/502 正文仍引用已丢失的资产路径（`莲-50k-最终绑定.blend`、`obj原… | 计划：100:295 的 --base 改为「基线件已丢失，复现前回 S2 重出」；502:6/:41 路径补（混元3d-3.1）后缀或改指现存件 |
| R7-F35 | 文档 | 已复核 | 挂起 | docs/vrm-tutorial/ 共 15 篇但目录内没有 README/索引，按「论文级长文档」入口进入的人只… | 计划：docs/vrm-tutorial/ 加 README.md（指向 00-总纲 + 逐集清单），或 docs/README「按用途读」补逐集清单 |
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
| R33-F3 | 流程 | 已复核 | 挂起 | PASS_WITH_LIMITS 语义过载：既表示'中间件结构完整'又暗示'可投入游戏使用'，全部 8 件交付件都是… | 计划：拆 RIGGED_INTERMEDIATE / ENGINE_READY / VALIDATED_WITH_LIMITS / QUALITY_BLOCKED / NOT_EVALUATED 五态；需用户决策是否改验收语义；与 ADR-001 合并拍板 |
| R33-F4 | 流程 | 已复核 | 挂起 | S6=0 是产品定义缺口，不是普通待办；继续扩 S0-S1 供给只会扩大中间件库存 | 计划：先做垂直样板：一个角色+一个平台+一套动作+完整通过；建议 VRM 单角色样板补齐 Humanoid/blink/物理/单图集/引擎验收；与 ADR-001 合并拍板 |
| R33-F5 | 工具 | 已复核 | 挂起 | 验收体系容易形成'自制尺子、自己判卷、自己解释成绩'：单骨极限旋转测试多但真实动作覆盖不足，极限姿态不合格可写进 k… | 计划：验收分三类：结构完整性 / 用途适配性 / 质量回归；增加真实动作集、典型镜头视觉检查、外部商用样本、目标引擎运行验收 |
| R33-F6 | 工具 | 已复核 | 挂起 | 工具链是'脚本群岛'：大量 Python 平铺、每个脚本自己处理 sys.path、上千处 print 无统一 lo… | 计划：先做三个基础抽象：ProbeResult / ReportWriter / AssetRelease；按领域拆目录 probe/pipeline/release/viewer/governance/tests；保留 run.py 作为薄 CLI；与 docs/220 既有 backlog 合并 |
| R33-F7 | 流程 | 已复核 | 挂起 | 三仓设计把'物理路径不变'误认为'系统没有拆分'：版本、提交、恢复和引用关系都拆开了，对 AI 自动操作尤其昂贵 | 计划：收成单工程仓：文档+工具+manifest+测试+轻量验收摘要统一版本管理；大二进制继续外部存储；用 manifest 记录内容哈希；与 ADR-005 合并拍板 |
| R34-F4 | 文档 | 已复核 | 挂起 | 跨文档重复集中在 5 条高频主题墙（朝向 6 篇/焊接 3 篇/UV岛壳 4 篇/姿态通道 3 篇/ARP分件 4 … | 计划：不重写旧文（违背改判留痕）；在高频主题墙最早一篇头部加「后续判据索引」生成块，由 table --write 回填 |
| R35-F3 | 文档 | 已复核 | 挂起 | 八件镜像取证的主证据指针已死：docs/125:120/:137 把 _rigcheck/reports/mirro… | 计划：125:120 与 :137 两处已改：证据指针改指现存可点的 reports/mirror_forensics/ 八张对照图，正文明写「机读读数已按 docs/219 出库、结论按已转述读」。余项：八件结论整体复核一次（重跑地标法取证、按 219 判据归档 dump），或明确降级为目视结论——需另开一轮 |
| R38-F1 | 工具 | 已复核 | 挂起 | write_json 原子写的 tmp 后缀是固定 '.tmp'（rigcheck_util.py:408，无 pi… | — |
| R38-F2 | 工具 | 已复核 | 挂起 | G10 组的 uv_hot_check.py / vtabs_config_check.py / render_re… | — |
| R38-F3 | 工具 | 已复核 | 挂起 | frame_worst.py:64 用硬编码 9mm 判超线边（WORST_EDGES over9mm），而项目铁律… | — |
| R38-F4 | 工具 | 已复核 | 挂起 | viewer_serve 的 POST /api/ref-art 端点：req['rel'] 声称是「仓库内相对路径… | — |
| R38-F5 | 工具 | 已复核 | 挂起 | e1_gate.py 的闸门②「相对基线不恶化」用 uv_islands（**原始**索引口径）比，而项目铁律是排序… | — |
| R38-F6 | 工具 | 已复核 | 挂起 | deliver 链的形变步固化的是 .blend 侧 probe_deform 读数，而 AGENTS 硬规矩是「交… | — |
| R38-F7 | 工具 | 已复核 | 挂起 | rig_families.family_of() 的骨名→族映射只认本项目自己的命名（upperarm/thigh/… | — |
| R38-F8 | 工具 | 已复核 | 挂起 | toollint 规则 16（reports/ 读数最小指纹契约）的判据版本键用通用名 'rev' 兜底（tooll… | — |
| R38-F9 | 工具 | 已复核 | 挂起 | manifest.py 重建 asset.json 的顶层 files 块时，保全名单只含 gen_* / prim… | — |
| R38-F10 | 工具 | 已复核 | 挂起 | toollint 规则 13（读数里不许出现仓内绝对路径）的仓根前缀是**硬编码字面量**：toollint.py:… | — |
| R38-F11 | 工具 | 已复核 | 挂起 | docs_lint 死证据闸门的「点名豁免」判据恒真：同一句（甚至同一行）里有两个死指针、只自陈了其中一个时，另一个… | — |
| R38-F12 | 工具 | 已复核 | 挂起 | glb_gate 按【文件级 OR】判 has_j/has_w：任一 primitive 有 JOINTS_0、另一… | — |
| R38-F13 | 工具 | 已复核 | 挂起 | glb_anim_peek 遇 CUBICSPLINE 采样器读数错 + 崩溃：glTF 规范里 CUBICSPLI… | — |
| R38-F14 | 工具 | 已复核 | 挂起 | pose_edge_by_obj.py 全程把 Blender 的【米】当【毫米】读数与判超线：edge_lengt… | — |
| R38-F15 | 工具 | 已复核 | 挂起 | anim_probe / worst_edges / anim_defect_export / frame_wors… | — |
| R38-F16 | 工具 | 已复核 | 挂起 | component_audit.py 对无权重顶点（dom=-1）直接喂 np.bincount 抛 ValueEr… | — |
| R38-F17 | 工具 | 已复核 | 挂起 | uv_conncomp_probe.py 的 summary 字典有【重复键 components】：行 182 '… | — |
| R38-F18 | 工具 | 已复核 | 挂起 | frame_worst.py:24 与 pose_check.py:20 用无守卫 next(generator) … | — |
| R38-F19 | 工具 | 已复核 | 挂起 | viewer_serve 的 GET /api/refimgs?dir= 无仓库内路径约束，可越出仓库根扫描图片：h… | — |
| R38-F20 | 工具 | 已复核 | 挂起 | variant_select.uv_islands_of 只比 tool_rev 不比 src_sha，把 stal… | — |
| R38-F21 | 工具 | 已复核 | 挂起 | genintake 自动补号与显式 -vN 撞 tag，同批两个 v1 → .work/variants/v1_pa… | — |
| R38-F22 | 工具 | 已复核 | 挂起 | frame_worst.py 的动作编排漏掉 NLA 静音与清姿态，读到的可能是『别的动作残留』而非指定帧：line… | — |
| R38-F23 | 工具 | 已复核 | 挂起 | docgen 行内生成块的闭合记号写成块级形态（`<!-- /auto -->` 带空格）→ 整块不受检，table… | — |
| R38-F24 | 工具 | 已复核 | 挂起 | docs_lint 死证据闸门有**第二条**假绿路径：集合词（『均已/都已/全部/上述』）绕过小句作用域，把未点名… | — |
| R38-F25 | 工具 | 已复核 | 挂起 | relocate_paths.py 的 --root 只改扫描目录、不改相对化基准 → 干跑全 0、--write … | — |
| R38-F26 | 工具 | 已复核 | 挂起 | docs_lint 悬空引用正则不认 4 位编号 → 36 处 docs/1000+ 裸引用从不被检查。RE_REF… | — |
| R38-F27 | 工具 | 已复核 | 挂起 | file_dedup.collect_refs 漏掉『路径限定文件名』引用 → 副本被活引用却判 A 级可删（误删风… | — |
| R38-F28 | 工具 | 已复核 | 挂起 | critique_log.edit_finding 的『已复核必须挂证据』守卫读到旧档位 → 无证据也能升档，坏状态… | — |
| R38-F29 | 工具 | 已复核 | 挂起 | docs_meta 的 reclass/archive/seed 用 Path.write_text 写回 → Wi… | — |
| R38-F30 | 工具 | 已复核 | 挂起 | backup_manifest 指纹范围与目的相反：第三方 upstream 大文件被收进清单，账仓内该指纹的件反而… | — |
| R38-F31 | 工具 | 已复核 | 挂起 | viewer 对照视图的前端缓存键漏掉 outfit 维度 → 多服装资产显示错套服装的参考图。后端 /api/co… | — |
| R38-F32 | 工具 | 已复核 | 挂起 | 动作页同一行里『最坏 mm 的颜色档』与『vs gate 倍数』用两套 gate 真值源，色阶与倍数互相打架。app… | — |
| R38-F33 | 工具 | 已复核 | 挂起 | cmd_deliver 的 manifest 步只拦 rc>=2 → manifest 的**校验类失败**（rc=… | — |
| R38-F34 | 工具 | 已复核 | 挂起 | flowcheck 单文件 GLB 模式**从不调 check_stage** → 对带骨架 GLB 一行都不判，恒… | — |
| R38-F35 | 工具 | 已复核 | 挂起 | flowcheck 目录模式优先挑 .work 里的废弃试验 OBJ → S0/S1/S3 的拓扑与 UV 结论下到… | — |
| R38-F36 | 工具 | 已复核 | 挂起 | flowcheck 的 GLB 闸门读数**不经返回码传导**、且走共享固定名临时文件 → FAIL 事实不生效 +… | — |
| R38-F37 | 工具 | 已复核 | 挂起 | docdup 的 SKIP_DIRS 用**子串**匹配路径 → 含 'upstream'/'vendor' 字样的… | — |
| R38-F38 | 工具 | 已复核 | 挂起 | run() 的 DIGEST keep 告警只在 returncode==0 时触发 → 探针判 FAIL（rc=1… | — |
| R38-F39 | 工具 | 已复核 | 挂起 | run.py texture 的【使用错误】与【结构硬伤】同用退出码 1，使用者无法区分。cmd_texture（r… | — |
| R38-F40 | 工具 | 已复核 | 挂起 | status_scan 的 backup_manifest 清单是**模块级永不变**的缓存 → 同进程内后续的 s… | — |
| R38-F41 | 工具 | 已复核 | 挂起 | uv_area_budget.py 在含『无 vt 面』的 OBJ 上必崩（TypeError）。两段循环按**不同… | — |
| R38-F42 | 工具 | 已复核 | 挂起 | uv_area_budget.py 的 FACE_FRAGMENT_SHELL 判据硬编码 Z 轴 → Y-up 件… | — |
| R38-F43 | 工具 | 已复核 | 挂起 | uv_island_stats.py 的岛数按 vt **索引**判等，与权威口径 uv_peek（坐标键）分叉，同… | — |
| R38-F44 | 工具 | 已复核 | 挂起 | selfint_peek.sweep_pairs 每三角形候选对上限 4000 且**静默丢弃**真实候选 → 自交… | — |
| R38-F45 | 工具 | 已复核 | 挂起 | obj_peek / part_peek / uv_peek 对 OBJ 的**负顶点索引**处理不一致：obj_p… | — |
| R38-F46 | 工具 | 已复核 | 挂起 | uv_island_stats.py 无参数运行抛 IndexError，且整脚本是**模块级执行**（无 main… | — |
| R38-F47 | 工具 | 已复核 | 挂起 | uv_area_budget.py 的岛标签被**二次解析** → 面被归错岛。face_meta 在 :190 已… | — |
| R38-F48 | 工具 | 已复核 | 挂起 | glb_uv_overlap_peek.overlap_area 的 SAT 分离轴把『共顶点/共边三角形』判为重叠… | — |
| R38-F49 | 工具 | 已复核 | 挂起 | glb_uv_overlap_peek 的 utilization 不按 bbox 归一，却自称『相对 [0,1]²… | — |
| R38-F50 | 工具 | 已复核 | 挂起 | part_peek 与 obj_peek 对同一网格的**绕向冲突边数与非流形边数不一致**（2~3 倍差），同族脚… | — |
| R38-F51 | 工具 | 已复核 | 挂起 | shot_turnaround.py 与 ref_overlay_render.py 的正面轴校验接受 ±Z（up … | — |
| R38-F52 | 工具 | 已复核 | 挂起 | anim_defect_export.py 的 --posed-frames 是无效参数：posed_positio… | — |
| R38-F53 | 工具 | 已复核 | 挂起 | crop_turnaround.py 的 --height-px 裁掉的是**头顶**而不是脚底，与注释意图相反。:… | — |
| R38-F54 | 工具 | 已复核 | 挂起 | bl_bridge.py 的 call() 超时抛 RuntimeError 不被 main() 捕获 → 裸 tr… | — |
| R38-F55 | 工具 | 已复核 | 挂起 | smart_render.py 缺必需参数时 argv.index() 抛 ValueError 裸 traceba… | — |
| R38-F56 | 工具 | 待复核 | 挂起 | anim_render.py 的正面轴默认**硬编码 +Y**，对 ±X 朝向的资产默认渲出侧视图。:62 `axi… | — |
| R38-F57 | 工具 | 已复核 | 挂起 | rigfit.py 的 UV 岛数闸门用**原始（未焊）口径**，与 uv_peek / AGENTS 的『闸门认焊… | — |
| R38-F58 | 工具 | 已复核 | 挂起 | rig_families.py 的 is_helper 判据把 Tripo 的 NeckTwist 真颈骨判成代偿骨… | — |
| R38-F59 | 工具 | 已复核 | 挂起 | rig_families.py 的 _suffix 正则要求分隔符，匹配不到无分隔符数字后缀（Spine01）→ 头… | — |
| R38-F60 | 工具 | 已复核 | 挂起 | blender_path.py 的 Blender 版本目录按**字典序**取最大，跨 10 的版本号会让旧版压过新… | — |
| R38-F61 | 工具 | 已复核 | 挂起 | rigcheck_util.duplicate_variant_scope 不区分扩展名：同一目录里同一变体的 .o… | — |
| R38-F62 | 工具 | 待复核 | 挂起 | animlib_extract.py 盲取 action 的 slots[0] 并吞掉异常 → 多 slot 源件上… | — |
| R38-F63 | 工具 | 已复核 | 挂起 | run.py selftest 报的『20/20 全绿』是**假绿**：4 个对照测试在真树上已检出真实漂移，却因 … | — |
| R38-F64 | 工具 | 已复核 | 挂起 | test_anim_side 恒「0/0 覆盖率 + S1 判定 PASS」——它要的 GLB 侧报告**永远不在盘… | — |
| R38-F65 | 工具 | 已复核 | 挂起 | test_status_class.py / test_brief_reads.py 是**脚本式测试却无 __ma… | — |
| R38-F66 | 工具 | 已复核 | 挂起 | rig_families 的 TWIST_FED 判据**阈值与自家口径文档不符**（代码 `hlp > 0`，口径… | — |
| R38-F67 | 工具 | 已复核 | 挂起 | rig_families.classify_all 的头颈回退被『名为 head/neck 的**辅助骨**』误触发… | — |
| R38-F68 | 工具 | 已复核 | 挂起 | test_stage_strategies._name_stage 是生产 status_scan._stage_o… | — |
| R38-F0 | 流程 | 已复核 | 挂起 | 【本轮元结论 · 闸门覆盖度】R38 的 68 条代码级缺陷里，**52 条（76%）逃出所有现有机器闸门** ——… | — |
| R38-F69 | 工具 | 已复核 | 挂起 | uv_hot_check.py 的空态检查 F 段：JS 异常被 cdp.ev 吞成 None 后直接下标 → Ty… | — |
| R38-F70 | 工具 | 已复核 | 挂起 | viewer_contract_check.py 的贴图页 tex_assets 扫描遇 reports/textu… | — |
| R38-F71 | 工具 | 已复核 | 挂起 | viewer_a11y_check.py 的读数挑选 `seamy[0] or cand[0]` 是**死兜底** … | — |
| R38-F72 | 工具 | 已复核 | 挂起 | variant_redesign_check.py / parts_tab_check.py 的失败路径把 None… | — |
| R38-F73 | 工具 | 已复核 | 挂起 | home_shot.py 的输出文件名**不含 --tab** → 同一资产的不同页签截图互相覆盖，且多数资产的文件… | — |
| R38-F74 | 工具 | 待复核 | 挂起 | uv_hot_check.py 的 F 段**不等就绪标志**（裸 sleep 2.5s），把『页面未就绪』误判成『… | — |
| R38-F75 | 工具 | 待复核 | 挂起 | cdp_harness.Cdp.ev 的默认 on_error="value" 把『页面 JS 抛错』与『求值成功但… | — |
| R38-F76 | 工具 | 已复核 | 挂起 | head_split_scan.py 的面面积公式对**所有顶点对**求和 ⇒ 含 n>3 顶点的面面积系统性虚高（… | — |
| R38-F77 | 工具 | 已复核 | 挂起 | gen3d_fetch.py 在**只含 GLB 的结果**（无 OBJ）时崩溃于 os.path.join(out… | — |
| R39-F1 | 工具 | 已复核 | 挂起 | 冻结读数不记规则版本，判据一改全部旧读数静默作废，status 查不出。实测：glb_gate.py:432-435… | 计划：落地 docs/738 §四方案 A：manifest 抄 tool_rev/src_sha256；rig_families 加 RIG_FAMILIES_REV 并入 glb_gate 的 tool_rev；probe_deform/anim_probe 加 PROBE_REV；status 出黄旗；toollint 规则 16 扩到 asset.json 的 checks。 |
| R39-F2 | 形变 | 已复核 | 挂起 | 形变闸门判据零判别力：8/8 交付件全红，超线率 32.19%–76.03%（丛雨 61.19/茉子 59.36/芳… | 计划：落地 docs/738 §四方案 B：量级横向比（面数归一）+ 同资产 vs 上一版 peak_mm 报告项；known_limits 门槛不动（否则 LIMITS_WASHED 假红）；与 R33-F3 五态分解合并拍板，不另起相对阈值。 |
| R39-F3 | 工具 | 已复核 | 挂起 | budget 闸门口径自相矛盾：(a) 重复计数——run.py:62 用 root.rglob('asset.js… | 计划：rglob 排除 _rigcheck/.work/（或只认资产根的 asset.json）；对齐退出码与文案：要么 budget 明确不是闸门（退出码 0 + 黄旗），要么升格为闸门并写清口径。 |
| R39-F4 | 工具 | 已复核 | 挂起 | E 层「存档层」永不退役：docs/016 E 层点名 46 个、盘上在 35 个、已死 11 个（1 个脚本 db… | 计划：按 docs/738 §四方案 C 分档处置：A 档进 run.py 子命令 / B 档进 TOOLS 台账 / C 档退役进 legacy；016 的 E 层改写成已退役清单 + docs 编号；toollint tools-registry 改硬红防复发。 |
| R39-F5 | 流程 | 已复核 | 挂起 | 产物目录的「维」没分开（前四个病灶都量不到的第五类臃肿）：8/8 交付件的 绑定成品/ 全是平铺，合计 107 个文… | 计划：按 docs/738 §四方案 F 分阶段：先立目录规约 + status 出黄旗 LAYOUT_FLAT；deliver 新件默认写 绑定成品/<服装>/<线>/ 且新件不经过平铺；存量只在『该资产要出第二套服装』时按需迁并同步改指针（迁移动机=业务需要，不是大扫除）；ARP 遗留移进该资产 .work/。不做一次性全迁 8 件。 |
<!-- src: _rigcheck/reports/critique/ledger.json=1 -->
<!-- /auto -->

## 四、分类覆盖（生成块 `critique-coverage`）

<!-- auto:critique-coverage -->
| 主题域 | 发现数 | 未结清 |
|---|---|---|
| 结构 | 3 | 0 |
| 绑定 | 0 | 0 |
| 形变 | 4 | 1 |
| 动作 | 0 | 0 |
| 贴图 | 0 | 0 |
| 文档 | 68 | 14 |
| 工具 | 275 | 118 |
| 流程 | 26 | 12 |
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
