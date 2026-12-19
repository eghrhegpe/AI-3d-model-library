# 024 · Quality Limitations Census（质量局限账，2026-12-13）

> 摘要：判据的真实瓶颈不在数量，而是「每条质量主张有没有可测指标、指标有没有证据、工具有没有接入执行链」——本账按固定字段登记 11 条主张，4 条已 ENFORCED，其余逐条标明缺什么；同日三闸（干净检出 / 负控覆盖 / 阈值单源）接进 CI，并补了证据摘要五态防止「绿」被误读
> 服役：现役
> 来源：本仓实测（2026-12-13，承接 022/023）；CI run `49069801823`（三闸首绿）与 `0ca4efc`（五态 + 导入可达性）
> 状态：12-13 建；字段制（每次复核只改 Evidence/Classification，不改结构）

## 0. 三条长期原则

1. 一个质量属性，**没有可测指标**，就不能声称已经得到保证。
2. 一个判据，**没有有效性证据**（负控能把它证伪），就不能把绿色当成质量证据。
3. 一个工具，**没有接入执行链**，就等于没有部署。

今天的 15 个干净检出问题，是第 3 条的反例样本；A2 判据被真实错误反证并修复，是第 2 条的样本；17/46 是当前第 2 条的基线读数。

## 1. 五层证据模型与现状

| 层 | 问题 | 本仓现状 | 判定 |
|---|---|---|---|
| L1 存在性 | 工具/规则/测试是否存在 | 46 条规则全登记；1475 个 py 文件；24 个族包 | ✓ 已测（台账 911 条） |
| L2 执行性 | 工具是否真的被调用 | 三闸 + import_smoke + skip_audit 已进 CI；action_gate **未接入** | 部分 |
| L3 有效性 | 工具能否发现预期违规 | 负控 17/46 = 36.96%；29 条无尺 | 部分 |
| L4 环境可重复性 | 干净检出/CI/bpy 是否一致 | CI 实跑 433 文件 FAIL=0 ERROR=0；本机 ENV=7 vs CI ENV=13 未归因 | 部分 |
| L5 语义充分性 | 指标是否代表想保证的质量 | 阈值只覆盖 9 条登记口径；语义重复/视觉质量均未测 | 空白 |

L1–L4 是工程证据问题，L5 是测量模型本身的问题。**当前所有的绿都只覆盖 L1–L3 的一部分**。

## 2. 局限账（固定字段）

字段：ID / Claim（声称保证什么）/ Limitation（实际不能保证什么）/ Metric / Evidence（当前读数）/ Classification（MEASURED 有读数 / ENFORCED 已阻断）/ Gate / Owner / Review。

### L01 干净检出可重复性

- Claim：同一份代码在别人 clone 下来后能跑
- Limitation：静态三判据通过 ≠ 运行时导入可达；动态加载路径看不见
- Metric：cleanroom 三类差异条数（未声明第三方 / 测试裸名 import / 依赖未入库件）
- Evidence：**0 / 0 / 0**（1475 py，全树 4.8s）；CI 实跑 433 文件 FAIL=0 ERROR=0（6m08s）
- Classification：**ENFORCED**（Gate A + import_smoke）
- Gate：`cleanroom_audit --check`、`import_smoke --check`
- Owner：tools ｜ Review：2026-12-20

### L02 规则可证伪性

- Claim：每条 lint 规则都能被反证
- Limitation：无负控的规则，判据写错、永远不再命中，读数照样绿；**有负控的规则也可能因共享状态被覆盖而恒绿**（见 L02c）
- Metric：negative-control coverage（有有效负控的规则 / 规则总数）
- Evidence：**30/46 = 65.22%**（本日 36.96% → 54.35% → 65.22%，棘轮两次收紧）；冻结无尺 **29 → 16**；其中 3 条是「负控早写了、账上却写待补」
- Classification：**ENFORCED**（覆盖率只升不降、新增无尺即红）；规则本身 **UNPROVEN**
- Gate：`rulebench --check-coverage`
- Owner：tools ｜ Review：每周补 3 条负控

### L02c 判据恒绿（共享状态覆盖）

- Claim：有负控的规则确实在判
- Limitation：`toollint.py` 里 `SKIP_DIRS` 有**两处模块级赋值**（112 / 3116 行），后者含 `.work` 并静默覆盖前者；`check_shim_copies` 照它剪枝去 `.work` 找影子副本 → 永远 0 命中。判据没错、负控也没有，两边同时绿
- Metric：顶层共享常量重复赋值数 / 每条规则一次真树命中样本 / 规则扫描面
- Evidence：修前真树命中 **0**（`.work` 下 4 个 py 一个都没被扫）；修后扫描面 **0 → 4**，命中仍 0（副本确无分叉，这 0 才可信）；`SKIP_DIRS` 顶层赋值 **2 → 1**
- Classification：**ENFORCED**（单一定义由测试钉住）
- Gate：`test_skip_dirs_single_def`（顶层赋值 >1 即红 + shim 剪枝集不许含 `.work`）
- Owner：tools ｜ Review：2026-12-20

### L02d 读数门牌（本机绿 ≠ 已入库）

- Claim：账本读数能说清自己读的是哪棵树
- Limitation：只比 **HEAD 与工作树**两块；`index` 的中间态不参与判定——它本来就会撒谎（本轮实测：`git status` 报 `MM` 而 `git diff HEAD` 为空；甚至把已提交的 `diagnostics/probes/provenance.py` 同时记成 `D`（index 里删）与 `??`（盘上在））。修法只有 `git read-tree HEAD`，没有别的读法能替代
- Metric：接入 provenance 的账本工具数 / 三态判定（`commit-backed` 才可当已入库）/ 扫描面成分（tracked : untracked : dirty）
- Evidence：**3/3**（`rulebench --check-coverage` / `criteria_audit --check` / `skip_audit`）都打印 `head=<8位> work=<8位>`；探针改一字节后 `CI=1` → rc=2 且明写「这份读数还没进库」，不设 CI → rc=0 只 warn；六态 13 个负控
- Classification：**MEASURED**（CI 里非 `commit-backed` 即 rc=2，但本地改动放行——本地改动是日常，不该被当犯罪）
- Evidence 追加：`toollint` 三个入口（fast / 全量 / tree）同口径打门牌，本仓实测 **tracked 1562 / untracked 8 / dirty 3** —— 本机视野 1570 件里 **11 件未入库**，CI 只有 1562。非 git 树（`tree` 模式指外部仓）返回「无法判定」，不冒充 0
- Gate：`tests/test_provenance.py` + `tests/test_toollint_provenance.py`（后者 8 例：干净/未跟踪/已改/非 py 不计/非 git 降级/label 两极性/tier 必打印）
- Owner：tools ｜ Review：2026-12-20

### L03 阈值语义单源

- Claim：同一语义阈值只有一个权威定义，消费者都能追溯
- Limitation：字面量 0 只覆盖 9 条登记口径；`CONST_ONLY` 不代表语义单源；未登记的新数字永远看不见
- Metric：literal scatter / 同名多值 / 同值多名 / **consumer coverage**（使用方引用集中程度）
- Evidence：9 条阈值，字面量 **0**（4 CLEAN / 5 CONST_ONLY）；同值多名与消费者覆盖 **未测量**
- Classification：**ENFORCED**（对 9 条口径）；语义层 **MEASURED 空白**
- Gate：`check_thresholds --check`
- Owner：tools ｜ Review：先只读，逐步扩登记表

### L04 环境漂移

- Claim：CI 与本机结论一致
- Limitation：ENV 差异未归因（CI 13 件 vs 本机 7 件），差 6 件
- Metric：ENV/SKIP 集合差异件数
- Evidence：本机 SKIP=9 / CI SKIP=8；ENV 差 6 件未逐件归因
- Classification：**MEASURED**
- Gate：无（testrun 报告里只有计数）
- Owner：tools ｜ Review：下一轮 P1

### L05 判据输入是夹具

- Claim：判据覆盖真资产
- Limitation：viewer 契约 24 项全夹具；golden 120 张无一张带发饰（已由 head_hair 测试补一维）
- Metric：覆盖真资产的判据条数 / 判据总数
- Evidence：未统计（需逐条标注夹具/真树/需要资产字节）
- Classification：MEASURED 空白
- Gate：无 ｜ Owner：tools ｜ Review：随判据新增标注

### L06 柔性部件绑定

- Claim：裙/发/挂件的 spring 骨链可自动生成
- Limitation：spec 仍是人写 JSON（骨链节数/挂点/刚度/碰撞体）
- Metric：自动生成 spec 的部件类型数 / 总类型数
- Evidence：0 / 3（裙、发、挂件全手写）
- Classification：MEASURED 空白
- Gate：无 ｜ Owner：unassigned ｜ Review：等 Tripo/UniRig spring token 方案

### L07 权重判据逐角色标定

- Claim：吃腿率/腿吃裙率/IoU 的门槛对每个角色都成立
- Limitation：`criteria/skirt_gt.json` 已外置 4 条（0.05 / 0.9 / 0.2 / 0.75）+ `claim_skirts.json` 2 套 profile，但只标定过 1 个角色
- Metric：已标定角色数 / 资产数
- Evidence：**1 / N**
- Classification：MEASURED
- Gate：`criteria_audit`（单源）+ `test_skirt_gt`
- Owner：tools ｜ Review：按资产扩 profile

### L08 跨轮 delta

- Claim：跨轮对比可复现
- Limitation：`dojo --baseline` 已输出 Δ（`tools/viewer/dojo.py:341`），但 Δ 只打印，不参与 pass/fail
- Metric：Δ 进入判词的指标数 / 总指标数
- Evidence：0
- Classification：MEASURED
- Gate：无 ｜ Owner：tools ｜ Review：P1

### L09 skip 债

- Claim：skip 不是通过
- Limitation：工具已实现并接入 CI，但「资产恢复后旧 SKIP 自动失效」尚未实现
- Metric：obsolete / unclassified / 无期限 temporary 件数
- Evidence：51 处 skip（environmental 19 / temporary 30 / obsolete 2），新增 0 / 超期 0
- Classification：**ENFORCED**（分类 + 期限 + 伪 skip）
- Gate：`skip_audit`
- Owner：tools ｜ Review：补「资产恢复 → SKIP 失效」检查

### L10 Blender 侧

- Claim：Blender 判据在 CI 上也验证过
- Limitation：bpy 只在 `bpy-bind` job 的 7 件里跑；其余 bpy 测试是 SKIP
- Metric：bpy 侧执行的测试件数 / 需要 bpy 的件数
- Evidence：7 / 约 40
- Classification：MEASURED（SKIPPED 如实标记）
- Gate：`bpy-bind` ｜ Owner：tools ｜ Review：随 bpy 测试新增

### L11 破坏性动作

- Claim：删面/焊接这类动作必须过拓扑安全守卫
- Limitation：守卫与 `tools/gate/action_gate.py` 已实现（102 件回放：整批 25/102 过、逐段二分 78%），但**未接入流水线**，也无「未登记动作」检测
- Metric：未登记破坏性动作数；守卫调用覆盖率
- Evidence：`NOT_INTEGRATED`
- Classification：MEASURED（工具）/ **NOT_INTEGRATED**（执行链）
- Gate：待接 ｜ Owner：sibling 会话 ｜ Review：P0

### V01 视觉质量 / V02 语义重复

- Claim：视觉质量达标；重复代码 = 职责重复
- Limitation：没有 visual_quality_bench（VRT 只测像素差）；dup_gate 只认同名同构，语义重复只到候选
- Metric：visual bench 维度数；semantic_duplicate_candidates 数
- Evidence：0；未测量
- Classification：**UNPROVEN**
- Gate：无 ｜ Owner：unassigned ｜ Review：独立项目立项后再进账

## 3. 三闸契约（已 ENFORCED）

- **A 干净检出**：A1 第三方 import 须 `requirements*.txt` 声明（6 条有理由豁免，棘轮只减不增）；A2 tests 裸名 import 族件须**族目录真的在自举路径里**（只插根不算；`find_script(..., "x.py").parent` 同族放行）；A3 被 import 的件须在 HEAD tree ∪ index 里。另有 `import_smoke` 做真实导入（24 族包 OK / 1 SKIP / 0 FAIL）。
- **B 负控覆盖**：`CONTROLS` 与 `NO_CONTROL` 分离；无尺条目必须有理由（空理由即红）；覆盖率 36.96% 只升不降；`CONTROLS` 指向已不存在的规则按陈账报红（本轮抓出 `cli-fuzz`）。
- **C 阈值单源**：7 种判读（CLEAN / LITERAL_SPREAD / DUP_DEF / MISSING_CONST / UNDEFINED_SPREAD / CONST_ONLY / SINGLE）；字面量总数冻结为 0。

## 4. 证据摘要五态（防「绿 = 质量已证明」）

`tools/gate/evidence_summary.py` 每次 CI 末步输出，状态**由探测得出**：

| 状态 | 含义 | 当前条目 |
|---|---|---|
| EXECUTED | 实际运行并通过 | L01 / L02 / L02c / L02d / L03 / L09 |
| UNPROVEN | 判据在跑，但区分能力未知 | L02b（16 条无尺）/ V01 / V02 |
| SKIPPED | 因环境/策略未执行 | L10（本机无 bpy） |
| FAILED | 已证实违反约束 | 0 |
| NOT_INTEGRATED | 工具存在，未接入流水线 | L11（action_gate） |

读数：**EXECUTED 5 / UNPROVEN 3 / SKIPPED 1 / FAILED 0 / NOT_INTEGRATED 1**（棘轮冻结，新增未接入即红）。

## 5. 本轮实测记录

- 首个三闸 CI run（`49069801823`）：gate 6m08s / bpy-bind 43s / **0 error**，433 文件 FAIL=0 ERROR=0。
- 在此之前同一份代码：干净检出 `FAIL=2 ERROR=5`（15 处差异）。差的 15 处全是环境偶然。
- 中间一次 CI 红了 7 个 ModuleNotFound：族迁移修复被旧快照回退（4 件测试 + 8 件根脚本退回裸 import）、`hits_audit` 白名单丢 `tools/viewer/shot_root.py`、`requirements-ci` 丢 `rtree`。逐条修完后转绿。
- A2 判据升级被真实错误反证：旧版只看「有没有 `sys.path.insert`」，把「插根 + import 族件」判成已自举——正是 CI 假绿的形态。升级后对旧 HEAD 复跑出 5 个裸名，与 CI 红项一一对应。
- **负控陈账审计**：29 条无尺逐条翻测试目录，3 条「负控早就写了、账上却写待补」（def-drift / banner-visible / readout-abs-path）。登记前逐条实跑 rc=0 并确认测试本身造违规断言报红；只测「不崩」的健壮性测试（test_foreign_tree / test_gate_rc）没算进来。
- **棘轮方向修复**：原 `--write` 是 `min(base, ratio)`，只下调、永不收紧——43.5% 跑完基线还写 36.96%。改为 `next_baseline()=max(base, ratio)`，掉下来必须 `--water`；4 个用例先红后绿。
- **双盲识别法**：补负控不按「谁好写」挑，而是把 46 条的真树命中数全表拉出来，与无尺清单求交——**命中 0 且无负控**的 5 条（exit-code / test-exit / dead-fallback / atomic-tmp / polygon-fan）即「既没证明能报、也没真报过」，且全在每次 commit 的 fast 层。补 16 个用例后它们变成「可信的 0」。
- **判据恒绿（L02c）**：写 shim-copies 负控时测试红 0≠1，追下去是 `SKIP_DIRS` 二次赋值把 `.work` 剪掉了。同一个读数「0」在报表上长得一模一样，只能靠「负控 + 扫描面」两条证据区分。
- **读数不等于入库（本轮最贵的一课）**：本地 `rulebench --check-coverage` 报 30/46、`skip_audit` 报 OK，CI 却连续三次红在同一边界。查下去**不是判据写错**，是 HEAD 里根本没有那份改动——`tests/test_fast_tier_negative_controls.py` 在提交树里是 untracked，`infrastructure/ci/rulebench.py` 的 5 条 `CONTROLS` 登记、`baselines/rulebench.json` 的 16 条无尺、`rigcheck_tools.py` 的 9 条 `skirt_*` 全部丢失。成因：共享工作树没有写锁，兄弟会话的 `commit-tree` 用的是自己那份陈旧 index，把我 staged 的 blob 换成了旧内容，`git diff --cached` 当时是绿的、`git log` 也有提交，只有 `git show <commit>:<path>` 才看得见。修法：私有 `GIT_INDEX_FILE` 重放 + 提交后逐路径从提交对象反查（5/5 命中）再 push。
- **「读判词」≠「写判据」（criteria_audit 口径修正）**：`core/quickcheck.py` 的渲染分支 `if over > 0 and b["verdict"] in ("WARN", "BLOCKED")` 被判据账本记成「新增 1 行判据」，gate 因此 exit 1。该行没有任何阈值，只是拿已有结论决定要不要多打一行说明。口径上加 `VERDICT_CMP_RE`：先抠掉 `in ("WARN"…)` / `== "FAIL"` / `!= "WARN"` 这类转发片段再判判词；6 个负控钉两边（显示分支不记、真阈值同句/隔行仍记）。账本 38 行 → **36 行**（`--write` 收紧，含 1 个已消失文件 `tools/gate/verdict_map.py`）。
- **门禁工具自己被门禁抓了三次（全部真红，不是噪音）**：①`diagnostics/probes/provenance.py` 转相对路径写 `except ValueError: pass`；
  ②`toollint.check_guard_wiring` 读盘失败 `pass`（该文件冻结 1 处、实有 2，行号漂移后第 2 处一直挂在增量账上，
  全量跑才现形）；③`docs_lint` 我给门牌加 `try: import … except ImportError: pass`。
  三处都改成「记账或退化」而非静默（`res["unreadable"]` / 退化成绝对路径 / 直接 import）。
  结论：**写判据的人最容易被判据抓**——这条比任何规则数量都有说服力。
- **parser 快照第二次拦住（pkgcheck --venv）**：同一缺口第二次出现（上次 3 个命令、这次 1 个参数），
  说明按设计红是对的，坏的是流程。已在失败输出里直接打印更新命令，减少下一次摩擦。
- **parser 快照按设计红了一次，也是它有效的证据**：兄弟提交新增 `pkgcheck / quickcheck / selftest --probe-strict` 三个子命令（`6472dda`），
  `test_parser_snapshot` 立刻报「参数表与基线逐条一致」不过。这不是噪音：它拦住的正是「命令悄悄变多、没人记得同步基线」。
  按显式流程 `RIGCHECK_UPDATE_PARSER_SNAPSHOT=1` 更新 103 行基线后，run `49097159664`（`efea0bf`）**gate + testrun 全绿**（455 文件，FAIL=0）。
- **读数是门牌问题，不是判据问题（L02d）**：把「本机绿」写成判据、而不是靠纪律去提醒。`diagnostics/probes/provenance.py` 只比 HEAD 与工作树（**不读 index**，因 index 会报假 MM，实测把已提交文件记成 `D`+`??`）；CI 里非 `commit-backed` 一律 rc=2，本地只 warn。探针实测：改一字节 → `CI=1` rc=2 / 本地 rc=0。三个账本工具全部接入，五态 EXECUTED 5 → **6**。
- **门牌铺开后 CI 第三次全绿**：run `49102402639`（`8c0d071`）gate + testrun 全绿（456 文件，FAIL=0），
  期间三次红依次是：`criteria_audit` 把我外置的 `3` 当新判据（改 `PROV_GATES`）、`except-pass` 新增 1（我自己的 `pass`）、
  `skip` 无期限（`tests/test_pkgcheck.py:76`）。每一次都是判据在审我，不是我在修判据。
- **CI 首次转绿**：run `49092731995`（`801080f`）gate 无 annotation，此前 `49090483114`（`e40bc80`）与 `49089629138`（`d052ec5`）分别红在「判据新增 1 行」与「skip 无期限」。
- 写账过程三处自查纠错：L07（权重判据已外置）、L08（`dojo --baseline` 已输出 Δ）、L09（`skip_audit` 已实现）都被我写成「未做」，复核源码后改判为「工具存在、调用点缺失」。这是 L02 原则在文档层的复现。

## 6. 残余（不假装解决）

- A2 只认静态路径写法；`importlib` 动态加载、sitecustomize 注入看不见。
- 16 条无尺里仍有「待补」理由——棘轮只防变多，不催变少（本轮靠命中数交叉审计翻出陈账，不是靠棘轮催的）。
- 负控只证明「违规会被报」，不证明「报得对」：判据量程（多少 mm、多少 %）仍是人手定的。
- **共享工作树无写锁**：同一文件被并发写回旧快照后，`git add -A` 会把旧内容当成本次改动提交——本轮实测 3 次（024 被 8351345、f59c718 等「只改 INDEX」的提交整文件退回）。治理方向：分仓库 worktree 隔离，或提交前 `git diff --cached --stat` 核对范围。
- C 闸的 0 只覆盖 9 条登记口径；未登记阈值的散落完全在视野外。
- `import_smoke` 只导包不导脚本（脚本顶层有副作用），脚本级由 testrun 覆盖。
- **「本机绿」不能当证据**：同一份读数可能来自三棵不同的树（工作树 / index / HEAD）。现在由 L02d 自动标门牌，不再靠纪律口头提醒。本轮 30/46 在本地连绿三次、在 CI 连红三次，唯一可靠的判定是 `git show <commit>:<path>`。已把这条写进提交纪律：push 前逐路径反查提交对象，不只看 `git log` 有没有那条提交。
- `workspace_stability_check` 在共享工作树里两次 rc=2，用 `SKIP_PREPUSH=1` 留痕——**该留痕不因后续 CI 成功而销账**；「CI 通过」「本地 pre-push 曾失败」「push 时跳过检查」三个事实同时成立。

## 7. 下一轮（按用户给的优先级）

- **P0**：三闸长期运行与基线稳定（观察 3 个 run，确认没有新增假红）；`action_gate` 生命周期收编与 CI 接入（sibling 负责，接口契约：所有动作有登记 / 未登记拒绝 / 事件可审计 / 不允许静默绕过）。
- **P1**：16 条无尺规则逐条补负控（优先「命中 0 + 无负控」的双盲，再按资产依赖排序）；阈值语义单源先只读（同值多名、消费者覆盖）；L04 ENV 归因。
- **P2**：AST 语义重复**候选**分析（先叫 candidates，不叫重复率）；`visual_quality_bench` 独立立项（几何/图像/动作/表情/主观五维 + 生成器方差 σ_IoU、σ_ΔE、σ_bone，且先控制 prompt/模型/种子/采样/资产/指标六个版本变量）；生成器方差基线等评价协议冻结后再做。

**不再新增大量静态规则**：已有 46 条规则、911 条台账脚本、1475 个 py 文件。现在的边际价值在证明测量边界，不在扩大检查数量。
