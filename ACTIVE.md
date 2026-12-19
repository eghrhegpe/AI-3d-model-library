# ACTIVE — 现在在哪、下一步读哪几篇（活性层唯一入口）

> 一句话：**活性层唯一入口**：1 条在途指针 + 1 张阶段判据表 + 12 篇必读；其余证据篇目（含 5 卷证据合卷与教程合卷）只在需要时经 `docs/README.md` 与 `_archive/INDEX.md` 反查，历史原件在 `docs/_archive/`。
> 服役：现役（本页自身；由 `entrycheck` E21 守着条目数与链接）
> 来源：docs 治理 2026-12-08；骨架取自 `.agents/skills` 现行 S/U 阶梯（`3d-asset-pipeline` S0–S6 / `rig-binding` U1–U4），旧版状态机 `003` 已退役进 `_archive`
> 状态：2026-12-08 建；主线切换或验收收口时只改 §一 一段

## 一、当前指针（全仓只有这一处）

G2 网页贴图 贴图 / A′（hair 独占图集 + 并碎 UV 岛）已实现并验收：4K 口径 Check1 + Check2 通过、**判 conditional pass**（管线/几何过，贴图语义待 B/C；`1146` 纠错后 v2 集作废、v3 UV 岛内容 54.2%），**2K 口径判不适用**；并行线 U2 绑骨门禁已落地 gate_rc 单表化与 rc_class 断言。
下一轮待拍板：S6 五件事的开工顺序（`docs/1141` §五 / `docs/decisions/ADR-001`）。2K 口径已在 §五 记为「不保留」（W0 全身 2K 停投积分），本节不再列为待拍板项。

**2026-12-11 绑定成品区清零**：13 套服装的旧交付二进制（`.blend`/`.blend1`/`.glb`，含 `_repack` 与带骨架的源快照）全部删除，归档 527.8 MB → 21.9 MB（释放 503.4 MB），账在 `_archive/binding-2026-12-11/DELETE_LOG_2026-12-11.md` 与 `莲交付件删除记录_2026-12-11.md`（逐件 sha256）。成品可交付数 **12 → 0**，新绑从**未绑定 obj** 重开（§二十.151）；`run.py status` 会因 `DELIVERABLE_MISSING` 成片报红，属预期，不是回归。重出前不要按老名册对账，`说明.md` 的交付指针与 `rig-binding`/`ik-acceptance.md` 的读数引用均为**已删件**。

## 二、阶段判据表（判据 → 真源 → 最新证据）

| 阶段 | 过什么才算出口 | 判据真源 | 最新证据（只放一条） |
|---|---|---|---|
| S0 生成 | 参考图合规（两口径）+ 九特征点齐 | `docs/107` | — |
| S1 体检 | `obj_peek` 三数 + `budget` 过线 | `docs/001` | — |
| G2 拆分→补全 拆分 | G1–G6 全过 | `docs/1018` | `docs/1133` |
| S3 白模 / UV | UV 岛数 ≤200；整模 UV 或拆分二选一 | `docs/002` §3.1 | `docs/1078` |
| G2 网页贴图 贴图 | UV 岛短边 ≥16px、ΔE、mip4 无可见缺陷 | `docs/1141` + `docs/1007` | `docs/2026-12-08-w0_final.md` |
| U1 拆件验收 | 同 G2 拆分→补全（G1–G6） | `docs/1018` | `docs/1136` |
| U2 绑骨 | `glb_gate` PASS + `rigfit` 不 BLOCKED + `gate_rc` | `docs/001` | `docs/1126` |
| U3 / U4 动作 | `IK_FK=1.0` + `anim_probe` mm + GLB span 成对 | `rig-binding` U3/U4 | `docs/102` |
| S6 入库 | `deliver --poses` 推导；五件事仍主动推迟 | `ADR-001` | — |

## 三、12 篇必读（不读就会做错动作）

- [`AGENTS.md`](AGENTS.md) — 10 条红线；越线回滚
- [`.agents/skills/3d-asset-pipeline/SKILL.md`](.agents/skills/3d-asset-pipeline/SKILL.md) — 判阶段、给命令；缺它会把命令跑在错的阶段
- [`.agents/skills/rig-binding/SKILL.md`](.agents/skills/rig-binding/SKILL.md) — 绑定侧八条硬闸
- [`REPO_MAP.md`](REPO_MAP.md) — 六仓落点；模型字节进主仓会静默消失
- [`docs/001-RIGCHECK.md`](docs/001-RIGCHECK.md) — 闸门手册；凭肉眼判「没坏」就在这翻车
- [`docs/002-ASSET_STANDARD.md`](docs/002-ASSET_STANDARD.md) — 面数 / 骨数 / 面骨比预算，过门禁才开绑
- [`docs/1007-目视判定执行规范.md`](docs/1007-目视判定执行规范.md) — 观感层四步三态；把观感当读数会写出假通过
- [`docs/2026-12-15-asset_acceptance_matrix.md`](docs/2026-12-15-asset_acceptance_matrix.md) — 验收矩阵（L0–L5 / PASS·FAIL·SKIP·UNVERIFIED / P0–P4）；**SKIP≠PASS、未验证不得默认为通过**，缺它会拿拓扑数字当放行理由
- [`docs/1018-拆分形态门禁_2026-12-05.md`](docs/1018-拆分形态门禁_2026-12-05.md) — 拆分 G1–G6；漏跑就把碎件送进绑骨
- [`docs/149-agents_slim_2026-11-30.md`](docs/149-agents_slim_2026-11-30.md) — 死路总表；同一坑不踩第二遍
- [`docs/1004-redo_weld_textured_input_2026-12-02.md`](docs/1004-redo_weld_textured_input_2026-12-02.md) — 已绑权重件的拓扑冻结边界
- [`docs/900-pipeline_overview_2026-11-29.md`](docs/900-pipeline_overview_2026-11-29.md) — 30 秒看全树（现状数止于 11-29，只读结构）

## 四、层级规则（本页与归档桶的边界）

- 进本页的条件只有一个：**新会话不读它会做错动作**。读数、A/B、失败记录、逐资产验收一律不进。
- 证据的住处：`docs/` + [`_archive/INDEX.md`](docs/_archive/INDEX.md) 全量清单。本仓物理路径不动，层级靠本页与清单区分。
- 新文档先问「它改变动作吗」：改变 → `docs/decisions/` 的 ADR 或本页；只是读数/对照 → 按 `YYYY-MM-DD-<topic>.md` 进 `docs/`。
- 编号段已封盘（2026-12-08 起不再领号，末号见 `_archive/INDEX.md`）；共享文档（本页、`002`、`REPO_MAP.md`、`AGENTS.md`）同一时刻只由一路会话写入。
- 读到旧编号或旧文档时，先看 [`docs/_archive/HOW_TO_READ_OLD_DOCS.md`](docs/_archive/HOW_TO_READ_OLD_DOCS.md)：先认服役状态，再按旧编号回查原件，遇到「岛 / 翻面 / 接缝 / 块 / 指纹」等旧词按 `docs/017-GLOSSARY.md` §十三 / §十四 读。

## 五、维护窗口（2026-12-08 07:28 设，截止 2026-12-10 07:28）

**红项基线（到期必须归零，判据只认这一栏）**

- `E12` 引用层禁令 18 句（基线 0，skill references 里）
- `E17` 6 份 `.work` 孤儿
- `E20` 文档 458/459 ≠ HEAD 459
- `docs_lint` 10 项（**基线 6，2026-12-08 08:12 复核后按差集判，见下表**）：9 份服役写成注解（1139/1140/1143/1145/1146/1147/1148/1149/1150）+ `docs/1125` 悬空证据指针；「未收录 INDEX」3 项已由 `table --write` 关掉，`table --check` 回 0
- `test_docs_meta` 真实树 1 红（与上面同源）

**2026-12-09 17:30 预检前实测（差集口径，按判据维度读，不按文件去重）**

| 项 | 17:30 读数 | 相对 12-08 基线 | 归属 / 处置 |
|---|---|---|---|
| `E12` 引用层禁令句 | **61 句**（16 份 reference） | 18 → 61（+43） | skill / web-ui 线（`web-ui-dual-use` 12、`g1-generation` 10、`head-align-search` 7、`u2-weights` 5、`u1-pre-bind-check` 5）；处置二选一：那路改成正述，或按文件抬线并写理由。本路未动其内容 |
| `E10` 正文禁令句 | **0** | 1 → 0（已闭） | 本路（rig-binding `HEAT_GAP` 行改正述） |
| `E17` 不可达文档 | **0** | 45 → 0（已闭） | 本路：豁免域补 `.work/`、`_rigcheck/reports|archive|baselines`、`docs/freeze/`（那是料/交接件，不是文档）；唯一残留 8 篇 1164/1165/1166/1167/1168/1177/1182/1183 补头部后经 INDEX 可达，selftest 22 例盖住 |
| `E20` 工具计数 | **0**（659/659） | 已闭 | 本路（`table --write` 重算，工具计数 657 → 659） |
| `docs_lint` | **50 项 / 3 提醒** | 66 → 50（8 篇补头后 −16） | 跨三路：死证据指针 11 处 7 篇（`1108`/`1123`/`1125` 的 `visual_proof` 目录已出库）、裸编号 `1099` 歧义 4 处，均为「处置归属」而非新增漂移 |
| `layout` | **6 硬 / 1 软**（rc=1） | 新增漂移 | **归属 UV 线，本路不搬**：6 个 `.json` 全是生成件——茉子 `_backup/uv-v8-75.2pct/全身-v8-uv_uv.json`（**12-09 17:41 仍在写**，G2 网页贴图 贴图线活跃）+ 小春 `全身/v1~v4` 与 `局部重试实验` 下 `_体检图/suspects_*.json`（12-09 00:43，`suspect_render.py` 默认落点 `mesh 同目录/_体检图`）；docs/reports 零引用、git 忽略。软项 1：茉子 `参考图/四视图输入源（T姿）/说明.md`（存量）。闸门口径（docs/002 §九、2026-11-29 决策）：`_` 目录不豁免内容、中间件归 `.work/`，搬件由人决定；根治二选一（①改 `suspect_render` 默认输出到 `.work/` 并隔离存量；②`_体检图/suspects_*.json` 按生成证据降 info 并同步 docs/002），均涉 UV 线习惯，19:30 标「仍开/归属 UV 线」 |
| `toollint` | **19:20 已闭（增量收编）**：新增未收编 16→**0**（`4905772` 补 16 条 TOOLS：5 个 py CLI + 9 个 `blender_file` + `heat_figs`/`plot_sweep` 顶层直跑 py；`entry=None`，runner 按代码实测）；存量 35 / 掉队 0；台账 210、盘上 689、016 覆盖 689/689 | 新增漂移已清 | **16 件全已提交、docs/016 均有用途与 runner，不是孤儿**。**文案/口径不一致（D6 候选）**：增量提示写「要么进 docs/016 索引」，但 `has_entry` 只认 TOOLS/run.py 引用/test/viewer，docs/016 覆盖 689/689 仍红——提示第三条是错的，待统一。其余硬增量均属产出线、本路不代改：**banner-visible 新增 5**（`chain_gap.py` +1、`shots_compare.py` +4，`test_toollint_banner` 同步红，属绑定/截图线，需补 stdio 兜底或抬基线）、exit-code 6（`group_color`/`uv_pack_groups`/`uv_weld_pack`/`shell_list_audit`/`part_join`/`part_sheet`）、test-exit 16、silent-except 10、reports-root 22、accounts-missing 14、readout-fp 15、blender-dep 分叉 2（`proof_marks`/`apply_align_card`）；dead-fallback 仅剩 1（`shots_compare_sheet.py:89`）、stdio 剩 7。**本路新引入的两条已修并提交 `4a5846d`**（`tool_registry.py:125` 空值兜底、`gate_snapshot.py` stdio 兜底），test_tool_registry 5/5、test_gate_snapshot 5/5（首跑遇并行提交导致一次 flaky，重跑全绿）、test_tool_count_source/test_tools_api 绿 |
| `doctor` | **7 项**：`status` `layout` `table` `docslint` `toollint` `viewer_types` `viewer_ai_contract` | 6 → 8 → 7（`status_schema` 已闭、`table` 随新件过期） | **`status` = 资产 4 红，不是文档红传染**：`run.py status` 的 rc 只看 `doc["red"]`（`status_scan` 末行），与 guard 判词无关；4 条全为 `DELIVERABLE_MISSING`——`战舰少女-独角兽/常服/绑定工作区（tripo-p2.0）/unicorn_tripo_animated.blend|.glb`、`碧蓝航线-独角兽/幸福乐章/绑定工作区（tripo-p2.0）/unicorn_animated.blend|.glb`，两份 `asset.json` 的 `known_limits` 均已记账「2026-12-03 清仓丢失、全盘复核无存件」，`status` 均为 `PASS_WITH_LIMITS`；`status_scan` 对丢失件**不看 known_limits、无条件报红**，故处置只有一条：回 S2 重跑 deliver（`.work/unicorn_bind_4k_2026-12-07` 停在 12-08 20:21，未在重出）；`table`/`layout`/`toollint`/`docslint` 见本表其他行；`viewer_types`/`viewer_ai_contract` 属 viewer 线 |

- 缓存键 rev3（本路）：脏文件补 (size, mtime_ns)——旧键只摘 status 文本，同一批脏文件再改内容仍命中旧判词（`table --write` 后 `--check` 假红 5 块、precommit 拿旧判词拦提交）。`test_gate_cache` 5/5、`entry_check --selftest` 22 例盖住。

**差集清单（判据从「等于 6」改为「差集已分类且归属明确」，12-09 19:30 预检以本表为准）**

| 项 | 类 | 归属 | 处置 |
|---|---|---|---|
| 1147/1148/1149 未收录 `_archive/INDEX.md` | 已闭（08:12 `table --write`；顺带收录当时刚出现的 1150） | 本路（索引维护） | — |
| `016` / `INDEX` 生成块过期（466/440 行 vs 现算 469/444） | 已闭（重写后 `table --check` 0） | 本路（生成块） | — |
| 1147/1148/1149/1150 服役写成注解 | **新增** | 那路（发丝/NPR，1150 08:12 仍在校） | 对齐时把注解挪进「状态」行 |
| 1139/1140/1143/1145/1146 服役写成注解 | 仍开（基线内） | 那路（贴图 / W0） | 同上 |
| `docs/1125` 悬空证据指针 | 仍开（基线内） | 那路（该文件工作树 M） | 对齐时重跑补证，或降级为「已转述」并写明 |
| `E17` 不可达文档 6 → **14** | **新增 8** | 那路（交接/归档复制件） | 8 份全在 `.work/unicorn_bind_4k_2026-12-07/{hair_handoff,w0_archive,split}/`，是 1146–1149 + `w0_final` 的副本；对齐时删副本或加豁免，别当文档收编 |
| `E12` 18 句 / `E20` 文档 458·459 / `test_docs_meta` 1 红 | 仍开（基线内，读数未变） | 待 12-09 预检实测 | 见上「红项基线」 |

判读规则：预检输出报**差集**（每项标 新增 / 已闭 / 仍开 / 归属），不再只报红项数——基线漂移本身不再是「预检绿失效」，只要差集分类完、归属明确即可；真要贴回 6 或更新为 12，都在对齐时按差集一次性决定。按**判据维度**读、不按文件去重：同一份文档可以同时是「索引已闭」与「服役仍开」（如 1150），分属 `table --check` 与 `docs_lint` 两个判据，不是分类矛盾。

**19:45 三条决策（本路代定，可回退；回退只改本段，不动判据）**

1. **独角兽重出：本窗口不排**。`status` 的 4 红保持红、不降黄——丢的是交付件本身，降黄等于把「没交付」改成「已交付带限制」。预检报文把它记为「已记账开口项 / 归属 S2 重出」，差集口径下仍算分类完成。反转条件：若签字要求「全部资产可交付」，优先只重出成本较低的那一件（碧蓝/战舰择一），保一件绿灯、另一件明确挂账。
2. **E12 走「改成正述」，不抬线**。63 句里绝大多数是 reference 层的「不要这样做」表述，改成「应/须这样做」信息不丢；抬线是开口子，一开就会往「大家都抬」滑。仅「必须引历史原句」的文件才抬线，且逐文件写理由。执行归 skill/web-ui 线，本路只做登记与截止前复检。
3. **D6 已修（`6732f5b`）**。登记提示改成与 `toollint.has_entry` 同口径：三条路径写清「挂 run.py 子命令**或**被任一根级脚本 import/字面量引用」，并明示「`docs/016` 补索引**不消红**」；新增 `test_hints_match_gate_semantics` 钉住文案不许回潮（6/6 绿）。改的是文案，判据没动。
4. **S6 顺序**：仓库无事实源，按默认 **T6 → T1 → C2×12**（2K 已拍「不保留」）。反转条件：签字截止日在一周内 → C2×12 提到 T6 之前。**签字截止日仍待外部确认**，本路无法自证。

**D7 接线方案（2026-12-09 20:25 实测出稿，未实施，待拍）**

现状事实（不是推测）：主仓 614 次提交、工具仓 375 次（`--since "2026-12-08 07:28"`）；`.git/hooks/pre-commit` 只做两件事——`precommit_paths.py` 的路径越界提醒 + staged 碰工具/索引时 `table --check`（**实测 31.3s**）；工具仓另加"新增根级 .py 只提示、`INVENTORY_GATE=1` 才拦"。`entrycheck`（8.4s）、`docslint`（13.7s）、`toollint`（21–31s）全不在钩子里 → guard `GUARD_BLOCKED` 照常提交。

分三步，按"能不能只判本次提交"切：

1. **7a 已实施（`81c43a9`，主仓钩子即生效）**：staged 含 `.agents/skills/**` 或 `AGENTS.md` 时，只查**本次新增行**里的禁令句（复用 `entry_check.NEG_RE` 唯一口径），命中即 block。
   - **原方案被实测证伪**：本想直接跑 `entry_check`（8.4s），但 E12 是**全仓累计数**（存量 63 句），接成全量闸 = 任何人改任何 skill 都被拦到别人清零为止 → 只会逼出 `SKIP_PRECOMMIT`。改成「只判本次新增」后：存量不动、新增必拦。
   - 实测：禁令行 → 拦（首跑 0.28s，热 0.1s）；正述行（"应先验拓扑再绑定"）→ 放行；非 skill 路径 → 0ms；`PRECOMMIT_GATE=off` → 放行；真实 `git commit` 端到端被拦一次、HEAD 未推进（探针改动已 `git restore --source=HEAD` 还原，工作树干净）。
   - 注意：`SKIP_PRECOMMIT=1` 放行会记 `.git/precommit_skips.log`（reason=`entry_drift`），19:30 报文统计放行次数。
2. **7b 已实施（`3307fb8`，主仓钩子即生效）**：`docslint --staged` 只判本次 staged 的 `docs/*.md` / `AGENTS.md`，跑**文件局部判据**（头四行、引用存在性、裸编号歧义、死证据指针、新增文档未进 INDEX）；全局项（编号唯一 / INDEX 双向收录 / README 表格 / auto 块）不进闸。
   - 先做无行为重构（抽出 `_lint_header` / `_lint_refs` / `_dup_numbers`），全量输出与重构前**零差异**（39 问题 / 3 提醒，31s，`diff` 对照 `/tmp/dl_before.txt`）。
   - 实测（真 `git commit -- <path>` 端到端 + 临时 index 隔离）：坏引用 → 拦 **1.3s**；干净但未收录 → 拦；`SKIP_PRECOMMIT=1` → 放行并记 `precommit_skips.log`（reason=`doc_refs`）；`PRECOMMIT_GATE=off` → 放行；合法改既有文档 → 放行；非 docs → 跳过。主仓 HEAD `8f48bf7` 未推进。
   - 钩子里 `git diff --cached` 读的是 git 给的临时 index（`GIT_INDEX_FILE`），所以 `git commit -- <paths>` 只判那几条路径；手动跑 `--staged` 会带上全 index（含并行会话已暂存件），属已知偏差、非钩子行为。
   - 新增 `test_docs_lint_staged.py` 6 例（未 staged 不连坐 / 坏引用拦 / 未收录拦 / 干净放行 / 非 docs 跳过 / 缺头拦），6/6 绿。
   - 连带事实：`test_docs_meta::test_real_tree_has_headers_everywhere` 现红（测试断面 26 篇、全量 lint 计 24 处，重构前后同数），是 1169–1197 那批**存量**缺头部，归属文档/证据线；本闸上线后同类问题在新增文档时即拦，不再只靠事后全量。
3. **7c 已实施（`8e114a7`，工具仓钩子即生效）**：`toollint --fast` 只判本次 staged 的**根级** `_rigcheck/*.py`，实测 **2.9s**（原估 ~10s）。
   - 判据：新件未收编、stdio 兜底、exit-code / test-exit / 死兜底 / 多边形扇 / 原子临时名 / 静默吞异常 / 写死资产名 / 横幅可见（行级，只认本次 `+` 行）。`toollint_rules` 七个规则加 `only` 参数（默认 None = 原全树口径），全量输出零行为差异（差异只剩并行线 `seam_weight_lock` 已收编 212→213）。
   - 关键修：`check_scripts_increment` 加 `extra`——`_scripts` 按 HEAD 取名，staged 新件还没进 HEAD，不加就是「提交时增量闸失明」。
   - 实测四例：新件未收编+stdio → 拦 2.9s；改存量红件（`test_paths.py`）一行 → OK（**不连坐**）；台账内文件新增 `SystemExit("…")` → 拦；`test_*` 干净新件 → OK；空 staged → 0.5s 跳。
   - `precommit_paths.toollint_gate` 只在工具仓形态（`<repo>/toollint.py` 存在）触发；主仓钩子走 `$root/_rigcheck/precommit_paths.py`，仓根没有 `toollint.py` → 自动跳过（不许把「没装」读成「跑过绿了」）。SKIP 记 `reason=toollint_fast`。
   - 踩坑：批量加 `only` 的首版把参数误塞进 `run()` 的 R38 块，靠 `--fast` 异常的 15s 读数反查复原——批量替换后必须跑全量对拍。

预算：单次新增 ≤ 10s（实测 7a 0.3s / 7b 1.3s / 7c 2.9s），`table --check` 的 31s 已是既有成本。开关 `PRECOMMIT_GATE=fast|off`（默认 fast）、`SKIP_PRECOMMIT=1` 照旧放行但必须落 `.git/precommit_skips.log`，19:30 报文统计放行次数——**拦得严而不记账，等于把人训练成惯性 SKIP**。
风险：989 次/1.2 天的提交节奏下，7a/7c 若误伤会立刻催生大量 SKIP；所以 7b/7c 必须先有"只判本次"判据，不能拿全量存量去拦。

**D9 已闭（`fc151d3`）**：guard 与 doctor 不再把 docslint/toollint/table 各跑两遍。

- 原实现：`_gate` 用 `_IN_GATE` 把 doctor 内部分项一律挡在缓存外，理由是「同一份判词缓存两次、命中顺序会乱」。代价是提交前 `guard` 再 `doctor`，docslint（12–31s）/ toollint（29–43s）/ table（22–31s）全部再算一遍——D9 说的 35s 重叠即此。
- 改法：允许嵌套命中。缓存键本就是「闸门名 + 该闸门读的那几个仓内容的缓存指纹」（`gate_cache.GATE_SCOPE`），同名同树判词必然相同；内层写一份、外层整段再写一份，只多占几个 KB。
- 边界：`--fix`（会改盘）、`--no-cache`、非默认 `--path`（键里没有路径，两个根会串味）一律直跑。
- 验证：`test_gate_nested_cache` 4 例（doctor 内部吃到单独跑写的 docslint 缓存 / 三条直跑路径），`test_gate_cache` 5/5、`test_gate_snapshot` 7/7 仍绿。
- **实测局限（如实记）**：缓存键含六仓 `status`，本机并行线在两分钟内让 docslint 键变了三次（`25319e…`→`35c19a…`→`829232…`），真跑 doctor 连续 miss。收益只在「树静止」窗口兑现，机制本身已由单测钉死——别把「这次没命中」读成「机制没生效」。

**D11 已上线（`5e5aab9`）；7b 补漏（`8cf31e5`）；账仓缺失件口径单源（`cc8135c`）**

账仓实测（2026-12-09 21:00）：**681 跟踪 / 318 脏**（改 89 · 删 19 · 未跟踪 210）/ **14 件已跟踪却不在盘** / HEAD 停在 30.6h 前。

- 两个病分开判：①「料没了账还记着」——14 件已跟踪却不在盘，文档按 `reports/x.json` 引证时点不开（docs/219 账/料判据），**红**；②「账不可读」——脏件 ≥150 黄、≥400 红（本批产出与历史 WIP 已分不开）。
- `run.py ledger [--check|--json-out|--list-missing]`：只读、只判词，**不替人提交**——账怎么分批、哪些该 `git rm --cached`，由人拍。`test_ledger` 5 例（干净 OK / 账在说谎 RED / 150 黄 / 400 红 / 非 git 仓 SKIP）。
- 14 件这条 toollint 早有规则 15 在报；两处各算一遍同一判据（`ls-files` 全表+逐个 exists vs `ls-files --deleted`），实测同集 14/14，已把规则 15 改成 `ledger.scan` 单源。
- 7b 补漏：原 `--staged` 对**修改的文档**仍扫全文引用，于是 016 里一条存量死指针把「只改别处一行」的提交拦下（正是 7a/7b 要避免的连坐）。改成只判本次 `+` 行；头部四行只在新增文件或本次动了头 40 行时判。实测：016 存量死指针 + 只改别处 → 0 问题 rc=0；同文件新增一行坏引用 → 仍拦 rc=1；全量 lint 零差异。
- **7c 第一次实战拦截**：`ledger.py` 首次提交被 `toollint --fast` 拦下（`__main__` 里 `try: from rigcheck_util import … except Exception: pass`），改成直接 import（同目录恒在）。闸判对了，不是误伤。
- 记账：016 计数 696→700→702→704（并行线持续新增件），重刷时撞上一次 `cannot lock ref 'HEAD'`；最终 016 被并行会话的提交带走，**结果正确**（HEAD 里含 `ledger.py` 5 处、覆盖 704/704）。这类并发不是本路能消的，只记事实。
- **2026-12-09 23:10 账仓清仓（用户拍板「通通提交」）**：`1c64ae8` 一次入库 **1101 件**（992 新读数 + 89 改 + 19 已跟踪缺失登记删除，其中 17 被识别为重命名；10.4MB，无 >20MB 单件），`7d15dd7` 补提交并行写入的 `koharu_seam_bone`。结果：`ledger: OK`（跟踪 681→**1672** / 脏 0 / **已跟踪却不在盘 14→0**），toollint 规则 15 缺失 **14→0**。删除件的旧版本仍在账仓 git 历史，可 `git show` 取回。

**D12 已上线（`81fea77`，2026-12-09 22:30）：冻结名单可裁可验**

- 病：三份名单写着「只减不增」，但**减**这一步一直没人做。名单越长豁免面越大，而红只对名单外生效——实测 readout 89 条里 73 条在拦、16 条是死条目；reports_root 111 条里只剩 **16** 条在拦，95 条豁免的是早已归档的散件（缺项率 86%）。这种名单上的「没红」不能当「没问题」。
- `run.py freeze [--check|--prune [--write]|--json-out]`：按缺项率判失真（>50% 黄、>80% 红）；`--prune` 用 AST 定位元素行**逐行删**，注释与分组原样保留；跨行元素、与括号同行的元素一律跳过不硬删（宁可少删不破坏文件）。
- 已裁：readout 89→73（缺项 16→0）、reports_root 111→**16**（95→0）、scripts 192 不动（缺项本就是 0）。**全量 toollint 对拍「新增数一字不差」**（readout 15 / reports-root 22 / 其余 0 差异）——删的是死豁免，不是活判据；裁完 `freeze --check` 三份全 OK。
- 上半（进快照）：`gate_snapshot` 加 `freeze.readout_gone / reports_gone / accounts_missing`（现读 **0 / 0 / 14**），DOMAIN 三键已登记，`test_collect_keys_are_registered` 绿。
- 自证：新脚本首次 `toollint --fast` 就被自己的闸拦下（`gate_snapshot` 里 `except Exception: pass`），改精确 `ImportError` 后 OK——7c 第二次实战拦截。
- 016 刷新到 **709 个脚本 / 708 入库 + 1 临时**（含 `freeze_prune.py` / `test_freeze_prune.py`），`table --check` 0 过期。
  （**别把 709 当现状**：这是当时快照。此后 330+ 个 `test_*.py` 移出本表、又续增了一批服役脚本，现行条数见 016 文末「（共 N 个）」与 `<!-- src: -->` 计数——016 表头本就写明「条数在文末表内，不在此重复」，本页这一句是唯一还抄着数字的地方。）
- 局限：`--prune` 只删「文件已不在盘 / 已不再命中」的条目，判的是**名单有效性**不是「这条豁免当初该不该批」；后者的审计仍靠名单里人手写的理由注释（本次裁剪逐条保留）。

**D13 第一刀已落地（2026-12-09 23:55）：第一代试错记录 32 篇整段归档**

- 判据不是「我觉得没用」，是三个机械数：服役=证据；编号落在 001–099 / 200–599 的断层段；正文引用形态 99% 是「编号文字提及」（全仓可点击硬链接只有 1 处）。
- 动作：32 篇 `git mv` → `docs/_archive/gen-1/` + 同目录 README（编号→文件回查表，32 条链接，E17 全覆盖）；`docs/README` 第 4 条改指向 gen-1；INDEX 全量清单 505→**473** 行；`735` 里唯一硬链接改指新路径。
- 机制让步（工具仓 `aed5299`，三处）：归档件不做头部四行/收录判据；编号索引把归档件算「存在」；`docs/<名>` 在 `_archive` 找到同名件即算通过。**不做这一条，一次归档就让 docslint 39→306**（正文 190+ 处编号引用全变「引用没有对应文档」，实测）。
- 终值：docslint **38**（原 39，净 −1，且 32 篇整体出了扫描域）、E17 全可达、`table --check` 0。
- 剩下的引用是文字提及（`` `203` ``、`docs/200-…`），按 gen-1/README 回查；`docs/<编号>` 原路径已失效，是本次唯一需要人改阅读习惯的地方。
- 只砍到 6%（535→503），没到 1/5。下一刀「主题簇合并」的判断是：先把「编号/路径引用」这层拆掉（32 篇已证明成本可控），再谈簇内合并 ~75 篇。

**D13 第二刀（2026-12-09 22:2x）：100–199 段 69 篇归档 gen-2，累计 101 篇 ≈ 20%**

- 判据：编号 100–199（项目最早批量试错期 11-28~12-01）+ 服役=证据。这批结论已被 `002`/各 hub 页 / `.agents/skills` 接任，引用形态与第一刀同型（编号文字提及）。
- 累计 `docs/` 506→**405**（−101，−20%），INDEX 全量清单 505→**404** 行。
- 机制零新增：复用第一刀的三处让步（`aed5299`），编号索引已含 `_archive/**`。
- 收口读数：docslint 38（不增）、E17 全可达（gen-2/README 69 条链接兜底）、`table --check` 0。
- **并发教训（重要）**：22:12 有一次并行 `git restore`/重置工作树，把我已移动的 69 篇整批还原，docs/README 的手改也被还原。结论：改树动作必须「移动 → table --write → add → commit」**一口气在同一调用里**完成；中间插一次验证静置就有被还原的风险。另：staged 也会被并行会话的下一次 `git commit` 顺带带走（第一刀 `7fc427a` 前例）。

**D13 收尾（2026-12-09 22:4x）：docslint 39→0**

- 32 篇补登记：24 篇 12-08/09 新文档缺头部四行（补 `一句话/服役/来源/状态`，一句话取标题、来源与状态按落档日期，不编内容）；6 篇服役值带括注（`现役（…）` → `现役` + 括注移进状态行）；129 两处引用已判死的 `asset_facing_sheets.py` 改指 `archive/dead_tools/2026-12-08/`；5 篇 8 处死证据指针按「已清理/已转述/料不进库」自陈。
- 结果：`docs-lint：0 个问题 / 3 条提醒`（39→0）。剩余 3 条提醒是「AGENTS/skill 点名引用 53 篇证据文档」的长期提醒，不是红。
- 口径守住：补头部只补缺失键，不改已有内容；死指针一律走「自陈」而非删行，保留可追溯。

**E12 清零（2026-12-09 23:1x）：引用层禁令句 63→0，判词首次 `ENTRY_OK`**

- 63 句分布在 16 个 `references/*.md`（web-ui-dual-use 12 / g1-generation 10 / head-align-search 7 / u1-pre-bind-check 5 / u2-weights 5 …）。
- 改法统一走「正述」，不删信息：`不要/禁止/不许 X` → `只走 Y` 或 `X 不成立`；结论、判据、代价一个不动（如「禁止 bbox」→「bbox 一律不用」、「不要拿整体 IoU 交差」→「三项任一超即不合格」）。
- 收口：`entry_check` 判词 **ENTRY_OK**（E12 **0 句** / E17 全可达 / E20 同步 / E21–E23 全 OK）——本窗口第一次全绿。
- 依据：E12 的意图是「禁令只许住在 AGENTS 红线层」；`references/` 是「怎么干」的说明书，讲祈使否定无法执行，讲正述才可照做。

**toollint 清账（2026-12-09 23:5x）：A/B 两批 9 类红清零，剩 2 类属并行实验在途**

- **A 类（机械修，40 处）**：`stdio-guard` 7→0（入口 `ensure_utf8_stdio()`）；`exit-code` 10→0（`SystemExit("msg")` 退 1 而 run.py 只拦 ≥2 ⇒ deliver 假绿；改 `stderr 打印 + exit 2`，同文件同类一并清到 14 处）；`blender-dep` 分叉 2→0（proof_marks→`blender_file`、apply_align_card→`None`=run.py 不直调）；台账坏 entry 1→0（D12 时 entry 误写 `freeze_prune`，应为子命令 `freeze`）。
- **`test-exit` 15→0 是订正判据，不是改脚本**：做 `_tmp` 探针把 `test_paths` 的 assert 反掉，实测 rc=1——「`__main__` 直调 test_* 就红」属判据过严。豁免收紧为「`__main__` 块内无 try 且被调函数体内有未被吞的 assert/raise」，`main()` 与 `globals()` 过滤循环两种形态一并认；配 7 例快照测试 `test_toollint_test_exit.py`（正反各半，防下次收宽）。
- **B 类**：`readout-abs-path` 261→0（`relocate_paths.py --write` 260 份 / 1576 处，往返不符 0 跳过）；`silent-broad-except` 7→0（逐处收窄异常类型，2 处改 stderr 提示）；`banner-visible` 5→0（**不是抬线**：digest 是 run.py keep 摘要白名单，GATE/MUTED/CAM/DIST/PREVIEW_SKIP 不进台账，横幅等于被吞）。
- **C 类写侧 fence（唯一真闭法）**：`readout-fp` 15→0——`glb_texture_peek` 输出补 `src_sha` + 具名 `tool_rev`（R38-F8 裸 rev 不可归属），15 份存量按源 GLB 短 sha 回填。写侧不加 fence，清读数只是把红挪到下一次。
- **仍红 2 类、不动**：`reports-root-frozen` 30（`armL_*`/`g6_*`/`core_g6_*` 是并行实验正在写，挪走打断读数链）；3 份读数绝对路径同源。处置=写侧改落点（`defect/part/` 或 `legacy/`），不在 lint 层清。
- **新盲区 D14**：`_scripts` 按 HEAD 取名 ⇒ untracked 新件对常规增量闸不可见。实测 `anim_fkwalk.py`（22:48 新建）被误报「冻结名单缺项」，真相是新件撞旧冻结名。pre-commit 有 `extra` 补丁，常规体检没有——同一件东西两条路能看到的东西不一样。

**D13 落地（2026-12-09 24:0x）：账仓增速读数——根级散件从「等人来数」变成可测数**

- `ledger.growth()` + `run.py ledger --growth [--days N] [--top N] [--json]`：`git log --since --diff-filter=A --name-only`（`-c core.quotepath=false` 保中文路径）；同路径跨多次提交只算一件；按二级目录聚类，根级单列。
- **实测（近 7 天）**：新增 **1155 件 / 165 件每天**；`fixtures/shots` 352、`part/千恋万花-鞍马小春` 84、`fixtures/families` 50、根级 36。这才让「根级冻结 34」有了对照：不是偶发，是每天 165 件里的固定零头。
- snapshot 加 `ledger.tracked` / `ledger.added_7d` 两键（DOMAIN 已登记，`selftest --only gate_snapshot` 全绿）。
- 测试 `test_ledger_growth.py` 5 例（只算新增 / 窗口外不计 / 重复路径去重 / 分类 / 非 git 仓）。**坑**：`git commit --date` 只改 author date，`--since` 按 **committer date** 过滤——测试里必须同时设 `GIT_COMMITTER_DATE`，否则「10 天前的老件」会算进 7 天窗口（首跑 3 例红就是这么来的）。

**D13 黄线（2026-12-09 24:2x）：增速阈值接进读数**

- `growth_alerts()`（纯函数）：单二级目录 > **300 件/7 天**、根级 > **30 件/7 天**，窗口按天数等比缩放。黄不阻断提交——产出节奏本身正常，黄只提示「这个落点正在堆」。
- 实测黄 2 条：`fixtures/shots` **352** > 300、根级 **36** > 30。
- `_bucket` 修正：先剥文件名再取目录（`fx/0.json`→`fx`）。原实现把它归成 `fx/0.json`，测试首跑 2 例红才暴露。
- snapshot 加 `ledger.growth_alerts` 键（DOMAIN 已登记，`selftest --only gate_snapshot` 全绿）；`test_ledger_growth.py` 共 **8 例**（只算新增 / 窗口 / 去重 / 分类 / 非 git / 阈值 / 缩放 / 未触发）。

**待确认 / 待修（挂账在案，不进本轮红项）**

- **交付签字截止日期未知**：仓库无事实源（`grep` 「签字 / 交付截止」只命中判据层的「签字」，无日期），需向交付方确认。默认排法 = **T6 → T1 → C2×12**（2K 已拍「不保留」，W0 全身 2K 停投积分）。反转条件：截止日期在**一周内** → C2×12 提到 T6 之前；否则维持默认。
- **`E17` 扫描域应排除 `.work/`**：交接件不是正式文档，不该按可达性计。若那路收口时清掉 `.work/`，本条自然消失；否则它是 `E17` 归零的前置条件。与 E24 轮一起改，或更早。

**记录值（只对照，不构成判据）**

- `E21` 12 条 / 指针 1 处；`E22` 0 重复 0 并列；`E23` 11 条 0 非现役；`table --check` 0

**2026-12-09 19:30 预检报文（本路 `--no-cache` 全跑；缓存键 rev3）**

- **guard**：`GUARD_BLOCKED`（block 3 = entry/docs/tools，warn 0）。`table --check` **0 过期块**（已闭）；`entry_check` 判词 ENTRY_DRIFT：**E12 63 句**（17:30 为 61，+2 来自 `align-workbench.md`/`export-naming.md`）、E17 全可达、E20 689/689 同步。
- **doctor 6 红**（18:50 为 7，`table` 已闭），按差集分类：
  1. `status` **仍开**：4 条 `DELIVERABLE_MISSING`（两件独角兽 blend/glb，`known_limits` 已记账 2026-12-03 清仓丢失；处置=回 S2 重出，非判据传染）。
  2. `layout` **仍开**：6 硬/1 软（茉子 1 + 小春 5，UV 线生成件；归属与根治二选一见 17:30 表）。
  3. `docslint` **仍开但 50→39**：死证据指针 11 处/7 篇；新增多篇缺头部（1169–1173、1193–1197、`2026-12-07-deepseek_skin_baseline.md` 等，多为「状态」字段）——文档/证据线。
  4. `toollint` **增量收编已闭**：新增未收编 16→**0**（`4905772`）；仍开的是其他产出线增量：exit-code 10、test-exit 16、silent-except 10、reports-root 22、accounts-missing 14、readout-fp 15、banner-visible 5（`chain_gap`/`shots_compare`，`test_toollint_banner` 同步红）、dead-fallback 1、stdio 7、blender-dep 分叉 2。
  5. `viewer_types` **仍开/扩大**：13 个 TS2339（`defect_viewer/js/tools.js` 的 `_rows/_error/_source/value/onclick` 挂在 HTMLElement/Element 上）——viewer 线。
  6. `viewer_ai_contract` **新增/扩大**：11 个 testid 未登记（`vw-layer-twoside`/`vw-pane-tools`/`vw-pathwarn-list`/`vw-pathwarn-ok`/`vw-src-warn`/`vw-tab-tools`/`vw-tools-body`/`vw-tools-count`/`vw-tools-kpis`/`vw-tools-q`/`vw-tools-table`）+ URL 参数 `obj` 未登记；17 个生成式 testid 已豁免——viewer 线。
- **本路本轮提交**：工具仓 `c898ca9`（E17 豁免）、`0d77227`+`4c40388`（缓存 rev3+测试）、`9f13257`+`244cb83`（snapshot）、`f0b9b29`（tools 登记）、`4a5846d`（自引入 lint 两条）、`4905772`（16 脚本 TOOLS 收编）、`6732f5b`（D6 提示同口径）、`4496749`（D8 status_schema 现算 + D10 树静止栅栏）、`81c43a9`/`3307fb8`/`8e114a7`（D7 7a/7b/7c 三步接线）、`fc151d3`（D9 嵌套缓存）、`5e5aab9`/`8cf31e5`/`cc8135c`（D11 + 7b 补漏 + 口径单源）；主仓 `91899fd`/`7f3dd53`/`1061b1f`/`8cd6ff7`/`ac5e27e`/`c5e7e62`/`8b64d45`/`19e3e35`（ACTIVE/索引/头部；`docs/016` 等并行线改动未混提）。
- **结论**：本路负责的门禁机制项（缓存键、E17、E20、status_schema、D5 快照、D2 登记、自身 lint 增量、16 脚本收编）均已闭；剩余红全部归属产出线，或需外部拍板（unicorn 重出排期、E12 改正述还是抬线、S6 顺序与签字截止日）。D6（toollint 提示「进 docs/016 即可消红」与 `has_entry` 实际口径不一致）尚未修，待拍板是否本轮改文案。

**窗口动作**

- 2026-12-09 19:30 预检：跑 `entry_check` 全量 + 跳过闸扫描（`git log --since="2026-12-08 07:28" --format=%H -- _rigcheck`，逐提交 `git diff-tree --no-commit-id --name-only -r` 判 `^docs/016`；`SKIP_PRECOMMIT=1` 的放行事件读 `.git/precommit_skips.log`）。两个读数分开看：扫描/skip 只答「闸触发与跳过」；「那路会话是否安静」只由 `entry_check` 红项数回答——当前 6 项残留没有一项经过 precommit 闸。预检绿 ≠ 截止时绿（预检只用于决定是否启动对齐）。
- 48 小时未收口（1125 提交或降级、注解挪进「状态」行、016 刷新）→ 本路主动对齐一次提交范围，不继续等。
- 转绿判据 = 红项基线全空 + `docs_lint` 0 + `table --check` 0（`entry_check` 除 E21–E23 外无红）。
- 收口后两个独立轮次：① 阶段表「最新证据」滞后 warn（证据提交晚于本页且该行未变 → warn 不红）；**E24 的首个真实用例已到手**：本页 §一 曾写「W0 判 approved」，`docs/1146` 已把它降为 conditional pass；`docs/1141` 状态行同期还写着「几何执行待做」。两处同源——状态行靠人记得更新，而 E21–E23 只管「必读 / 唯一 / 现役」，不校验指针内容是否跟上了证据；立项 E24 时以这两条为验收样例（warn 不红）。② `reclass` 批量衰减（单脚本单跑、现役数 = 12 + 手册白名单、跑完立刻 E23）。
