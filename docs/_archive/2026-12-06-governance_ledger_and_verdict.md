# 资产链、上下文守卫、P4 假绿与判词口径合卷（2026-12-06）

> 主张：12-06 治理主线归为一卷：账与盘脱节、技能与代码有落差；按「入口/上下文守卫 → 假绿收敛 → 判词与读数契约」分层收口。
> 类型：实测
> 前提：794–841、1032–1043、1027/1046–1048/1064–1066/1090–1091/1093 原篇及对应单测；原件均在 `_archive/` 保号。
> 证据：各节 26/22/12/10 件总览表与单测数；回归 335 项通过；账号与守卫实测读数见各节。
> 边界：本页是证据合卷，不改判据；`docs_lint` 0 问题不等于运行时无误，守卫/判词改动须复跑对应单测与 `run.py spec --check`。
> 服役：证据
> 状态：2026-12-06 落地；2026-12-17 四卷合一，原 4 篇入 `_archive/` 保号。

## 一、资产链与台账治理（794–819）

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 794 | 新文档四层审计 | 引用/命令 0 问题；执行层一处硬坏 `splitgate KeyError`（台账未登记）；6 份结论被推翻未标 |
| 795 | 权威源表 | 判据数值只住脚本常量，含义只住本表指定的一份文档；`run.py spec --check` 抓复述 |
| 796 | guard 编排流 | 全仓属性单开 `guard`：注册表→逐个跑→总表→聚合退出码，`status` 页脚只读缓存 |
| 797 | 266 口径 | 266 是 `_rigcheck/*.py` 文件数（登记 50 / 未登记 95 / 库 56 / 测试 65）；主链仅 10 命令约 12 脚本 |
| 798 | `archive` 退役 | 四条判定 + 硬门槛筛候选；`--list` 只读，给 stem 才 `git mv` 到 `legacy/` 并在 016 标已归档 |
| 799 | 优化盘点 | 58 条命令技能包只提 34 条，直调 14 种脚本其中 9 种无台账→补 7 条；`long_shell_chain` 缺测试 |
| 800 | `spec` 复述清零 | 20 处报错里 18 处是普通数字噪音；加五条约束滤噪 + 改 6 处真复述，guard 全绿 |
| 801 | 交付主链补测 | `long_shell_chain` 6 项 + `glb_export` 7 项；补重导/VRM 入口与排障卡；修归档被测试钉住件与 3 条假 digest |
| 802 | 退役候选 14→0 | 14 件全被 docs 当操作指令引用，无一件能退；补第 ⑥ 条判定后归零（实为台账缺口） |
| 803 | `bind="na"` 契约 | 两份旧测试同步契约，`selftest` 75/75 绿；把「整份重建缺 `--gate` 静默丢 geometry」做成断言 |
| 804 | `run.py raw` | 有台账没 parser 的 11 件统一启动器：白名单 + 按 runner 分派 + 退出码透传 |
| 805 | `--python-exit-code 2` | Blender 脚本抛异常仍 exit 0 的假绿总源头；统一加 2，`sys.exit(1)` 判定失败不受影响 |
| 806 | deliver 整链首跑 | 丛雨四步跑通 `PASS_WITH_LIMITS`；14 资产 12 个 `asset.json` 指向的 GLB 不在盘（35 GLB 无一匹配） |
| 807 | OBJ vs blend vs GLB | OBJ 无 joints/weights/animations；从 `.blend` 重导 17.3s 出 3.3MB，结构闸 PASS、73 骨、5 动画、权重都在 |
| 808 | 贴图权威源 | tripo 原生 4 张 2K PBR；`.blend` 仅留 1 张且芳乃/芦花两张 0×0 未打包；`relink --write` 加贴图门禁 |
| 809 | `texlink` 选包 | 15 个「贴图生成*」包中 13 包四通道齐全；按通道齐优先、其次 2K 选包，芳乃从 `images 1 无 normal` → `base+mr+normal` |
| 810 | relink 三段链 | `texlink→texprobe→glb_export` 重建 12/12；11 件完整 PBR，小春仅 basecolor；`skin=1` 与主服装动画保留 |
| 811 | 重建 vs 账上 sha | 0/12 一致（旧文件不在且 `.blend` 改过）；抓出跨服装贴图串味（丛雨制服用了和服贴图），修后 5 件 ±5% |
| 812 | `glb_tex` 入账 | `texstamp` 记 `files.glb_tex`（包名/实际分辨率/各通道 sha256），默认只报、`--write` 才写 |
| 813 | GLB 落盘 | 产物落回账上路径并重写 sha、补 `glb_tex`；`relink --stamp` 一致 12 / 待更新 0 / 盘上无文件 6（混元无 blend） |
| 814 | relink 三桶 | 可重导 0 / 素材台账 4 / 已丢失 2 / 无源 0——全仓无「想重导但导不了」 |
| 815 | 独角兽源还在 | `deliverable_lost` ≠ 没素材：生成源 obj + 4 张 4K PBR + mtl 全在；补 `files.gen_obj`，区分源在可重做/源也无 |
| 816 | 阶段编号迁移 | `S2拆件→U1`、`S3绑骨/S4权重→U2`、`S5动作→U3/U4`、`S6` 不变；清技能包 5 处旧号与 `run.py task` 卡片，`skillnum --strict` 防漂 |
| 817 | 阶段单一来源 | 阶段定义收成 `rigcheck_util.BIND_STAGES`；`run.py stages --check` 校验 SKILL/792 等一致 |
| 818 | 技能 vs 执行层 | 9 份卡逐条对代码：命令全在、判词缺 3、U1 四件事仅 1 件能落账、deliver 不看拆件 |
| 819 | 账本单向乐观 | 12 件里 12 件账本比首屏乐观，一致 0、保守 0；根因账本只有一次 PASS、无降级路径 |

### 二、三条主线

1. **口径与台账**（794–804）：判据数值只住代码常量、含义只住 795 权威表；`guard` 是仓库级属性的汇聚点，`status` 只负责资产行；`archive` 解决「能跑但该不该留」，退役判定需先排除被 docs 当操作指令的件；技能直调脚本必须补台账（799）。
2. **交付链重建**（805–815）：`--python-exit-code 2` 根治 Blender 崩溃假绿；贴图权威走 tripo 原生包（非 `.blend`），`texlink` 选四通道齐的包，`relink --write` 三段链重建 12/12；`glb_tex` 把「用了哪套贴图」写进账以可复现；`relink` 分桶区分素材台账/已丢失/真无源，独角兽的源在生成目录里可重做。
3. **阶段与技能对账**（816–819）：绑定阶段名收成 `BIND_STAGES` 单源，`stages --check` 看住技能包与代码；`skillxref` 暴露技能卡与执行层 4 处落差（判词/落账/拆件闸）；`ledgerdrift` 暴露账本 12/12 单向乐观，需给账本补降级路径。

### 三、验证与遗留

- 验证入口：`run.py spec --check`、`run.py guard`、`archive --list`、`relink --stamp`、`skillnum --strict`、`stages --check`、`skillxref`、`ledgerdrift`、`selftest` 75/75。
- 遗留：6 件混元资产无 `.blend` 无法重导（盘上无文件）；鞍马小春只嵌 basecolor；小春/独角兽等 `deliverable_lost` 仍待重新交付；U1 四件事只有 1 件能落账、deliver 尚未看拆件闸；账本单向乐观无降级路径。
- 边界：`texlink` 选包按通道齐/2K 规则，不保证视觉观感；`glb_tex` 只记来源不判优劣；重建 sha 与旧账不同属预期（文件本就丢失/重导过）。

### 四、原件索引（`_archive/`，保号留档）

- [794-doc_audit_2026-12-06.md](_archive/794-doc_audit_2026-12-06.md)
- [795-authority_map_2026-12-06.md](_archive/795-authority_map_2026-12-06.md)
- [796-guard_orchestration_2026-12-06.md](_archive/796-guard_orchestration_2026-12-06.md)
- [797-script_count_semantics_2026-12-06.md](_archive/797-script_count_semantics_2026-12-06.md)
- [798-archive_retire_2026-12-06.md](_archive/798-archive_retire_2026-12-06.md)
- [799-optimization_audit_2026-12-06.md](_archive/799-optimization_audit_2026-12-06.md)
- [800-spec_recital_zero_2026-12-06.md](_archive/800-spec_recital_zero_2026-12-06.md)
- [801-tests_for_delivery_paths_2026-12-06.md](_archive/801-tests_for_delivery_paths_2026-12-06.md)
- [802-archive_candidates_audit_2026-12-06.md](_archive/802-archive_candidates_audit_2026-12-06.md)
- [803-bind_na_test_sync_2026-12-06.md](_archive/803-bind_na_test_sync_2026-12-06.md)
- [804-raw_launcher_2026-12-06.md](_archive/804-raw_launcher_2026-12-06.md)
- [805-python_exit_code_2026-12-06.md](_archive/805-python_exit_code_2026-12-06.md)
- [806-deliver_chain_and_ledger_drift_2026-12-06.md](_archive/806-deliver_chain_and_ledger_drift_2026-12-06.md)
- [807-obj_vs_blend_vs_glb_2026-12-06.md](_archive/807-obj_vs_blend_vs_glb_2026-12-06.md)
- [808-texture_source_2026-12-06.md](_archive/808-texture_source_2026-12-06.md)
- [809-texlink_packs_2026-12-06.md](_archive/809-texlink_packs_2026-12-06.md)
- [810-relink_chain_12of12_2026-12-06.md](_archive/810-relink_chain_12of12_2026-12-06.md)
- [811-rebuild_vs_ledger_sha_2026-12-06.md](_archive/811-rebuild_vs_ledger_sha_2026-12-06.md)
- [812-glb_tex_stamp_2026-12-06.md](_archive/812-glb_tex_stamp_2026-12-06.md)
- [813-glb_landed_2026-12-06.md](_archive/813-glb_landed_2026-12-06.md)
- [814-relink_buckets_2026-12-06.md](_archive/814-relink_buckets_2026-12-06.md)
- [815-unicorn_source_alive_2026-12-06.md](_archive/815-unicorn_source_alive_2026-12-06.md)
- [816-stage_renumber_sweep_2026-12-06.md](_archive/816-stage_renumber_sweep_2026-12-06.md)
- [817-stage_single_source_2026-12-06.md](_archive/817-stage_single_source_2026-12-06.md)
- [818-skill_vs_code_gap_2026-12-06.md](_archive/818-skill_vs_code_gap_2026-12-06.md)
- [819-ledger_one_way_drift_2026-12-06.md](_archive/819-ledger_one_way_drift_2026-12-06.md)

## 二、上下文与守卫治理（820–841）

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 820 | skill 描述剪裁 | 两份入口卡 description 320/435 字 → 219/187；「一分支一触发」，机检 E5–E8 固化 |
| 821 | 常驻上下文回归 | 修三处违反：AGENTS 路由指空、两处文件数写死、两卡仲裁整段重复；加撞车判据 |
| 822 | 正文禁令清零 | 两份入口卡正文 20 句「禁止/不许/不要」改成正向目标，E10 基线钉 0 |
| 823 | 引用层首次体检 | 36 份 3025 行：131 句禁令→113，0 孤儿，1 对 0.62 近似重复；清最脏一份并变可守 |
| 824 | 引用层按份冻结 | 总数 ratchet 升级为每份基线，113→92（`s6-verify` 清 11 句、`hard-rules` 清 10 句） |
| 825 | 预算阈值单源 | 技能包只写档名，数值只住 `BUDGET_TIERS`；E13 守卫 |
| 826 | 闸门速查去重 | `hard-rules` 与 `SKILL.md` 九条硬闸重叠 7 行 → 只留「判据在哪」 |
| 827 | 引用层禁令清零 | 27 份 references 89 句禁令改正向，E12 收成单个 0（总量 91→0，含 2 句测量假红） |
| 828 | 命令块收敛 | `viewcompare` 4 张卡各抄一份 → 收进 `viewcompare.md` 一处；E14 抓跨文件重复命令块 |
| 829 | 常驻层减 39 行 | 两份 SKILL.md 重复 References 清单与错位代码块搬/删，常驻 261→222 行 |
| 830 | 死路表压缩 | 9 条 1095 字 → 7 条 666 字（-39%）：三条局部重试并一条，其余压成触发器+处置+指针；E15 钉上限 |
| 831 | AGENTS 唯一漏网层 | 3 句禁令改正向、清掉抄写的 `面数 PC ≤8 万`；新增 E16 |
| 832 | 守卫可验证 | 每个 E 码必须有独立红例，缺一即 FAIL；当前 16/16 |
| 833 | 可达性普查 | 四入口沿链接走：394 份 `.md` 可达、49 份不可达（最大一堆是 15 篇 VRM 教程，索引只写目录名）；锐评台账本身也无人读 |
| 834 | 台账分诊 | 412 条发现中 69 挂起、13 条无 plan；机检红 9→0、结案 5；弱信号：计划点名文件存在时仅 1/6 真修好 |
| 835 | 守卫自压缩 | `entry_check` 438→276 行（1.59×，未到 1/3 因 17 条判据自身信息量）；真实仓库行为逐字相同、13 个变异态相等，抓到两个真 bug |
| 836 | 第三张卡 scope-grill | 只接「立项四问」（36 行、描述 194 字、四问各带答不上来的处置），配 E18；常驻成本=描述+AGENTS 一行 |
| 837 | 反问归属缺失 | 根因不是 AGENTS 位置，是范式句前提「信息够了」+ 归属缺失；补 D5 三类归属、一轮问全模板、E19 |
| 838 | 猜想证伪 + 两假红 | 「决策记录加速查来源」precision 太低没收编；修 future 注解未绑定名、注释 `→` 当打印两假红：doctor 4→1 |
| 839 | 顺序审查 | E17 插在 E18/E19 后（输出乱序）、doctor 把 docslint 排在 table 前、工具计数全深度 vs 根级各算一遍（误红 7）→ 新增 E20 秒级计数守卫 |
| 840 | 假说失败 + 缓存两修 | 「预算阈值两套」被否（23 处 150 全是光强/视口/角度）；唯一红是资产侧 4 个交付指针缺文件；修 guard 缓存：判词不随 HEAD 失效、`--only` 子集覆盖全量缓存 |
| 841 | 工具计数两实现 | `toollint._scripts` 数盘 vs `docgen._tool_counts` 数 HEAD，并发写脚本致 3 条假红；`_scripts` 对齐到 HEAD |

### 二、常驻上下文与引用层

- **只留一层真话**：AGENTS、两份 SKILL.md、references 共享「会变的不写死、同句只一处、指针必须指得着」；description 按一分支一触发；禁令改写为正向目标（E10/E12 最终 0）；预算数值只写档名（E13），闸门速查只留落点（826）。
- **重复块即漂移源**：`viewcompare` 命令块 4→1（E14）；常驻层 References 清单与错位围栏清理（829，261→222 行）；死路表压 39% 并设上限（E15）。
- **守卫自省**：每个 E 码配独立红例（832，16/16），`entry_check` 压到 276 行且行为逐字对拍（835）；新增 `scope-grill`（E18）与反问归属 D5（E19）。

### 三、可达性、台账与守卫运行态

- 可达性普查（833）标出 49 篇不可达，含 15 篇 VRM 教程与锐评台账；台账分诊（834）把机检红清零、结案 5 条，挂起 69 条中 13 条无 plan，提示「文件存在」不等于修好。
- doctor 从 4 红降到 1 红（838/840）：剩余唯一红为资产侧 4 个交付指针缺文件；假说类改动（决策记录索引、预算阈值两套）经实测证伪后未收编。
- 顺序与并发：E20 守住工具计数口径一致（839/841，统一数 HEAD）；guard 缓存修掉「不随 HEAD 失效」与「`--only` 覆盖全量」两处旧读数冒充新读数（840）。

### 四、验证与遗留

- 验证入口：`run.py entrycheck`（E5–E20）、`doctor`、`toollint`、`run.py guard`、`test_comment_budget` 同层基线与 `entry_check` 压缩对拍。
- 遗留：49 篇不可达文档仍有待接线（VRM 教程索引未展开）；锐评台账 69 条挂起中 13 条无 plan 仍挂着；4 个交付指针缺 `.blend/.glb` 属资产侧待决；87 条计划中仅 6 条真修好的弱信号提示台账质量需继续抽查。
- 边界：E12 的 0 含 2 句测量假红修正，口径以当前 `entrycheck` 为准；`scope-grill` 只覆盖立项四问，不接管 handoff 与 git 护栏；`doctor` 剩余 1 红不阻塞文档层门禁。

### 五、原件索引（`_archive/`，保号留档）

- [820-skill_description_trim_2026-12-06.md](_archive/820-skill_description_trim_2026-12-06.md)
- [821-context_surface_audit_2026-12-06.md](_archive/821-context_surface_audit_2026-12-06.md)
- [822-body_negation_clear_2026-12-06.md](_archive/822-body_negation_clear_2026-12-06.md)
- [823-reference_layer_sweep_2026-12-06.md](_archive/823-reference_layer_sweep_2026-12-06.md)
- [824-neg_baseline_per_file_2026-12-06.md](_archive/824-neg_baseline_per_file_2026-12-06.md)
- [825-budget_single_source_2026-12-06.md](_archive/825-budget_single_source_2026-12-06.md)
- [826-gate_table_dedup_2026-12-06.md](_archive/826-gate_table_dedup_2026-12-06.md)
- [827-reference_negation_zero_2026-12-06.md](_archive/827-reference_negation_zero_2026-12-06.md)
- [828-command_block_single_source_2026-12-06.md](_archive/828-command_block_single_source_2026-12-06.md)
- [829-always_on_trim_2026-12-06.md](_archive/829-always_on_trim_2026-12-06.md)
- [830-dead_end_compress_2026-12-06.md](_archive/830-dead_end_compress_2026-12-06.md)
- [831-agents_layer_guard_2026-12-06.md](_archive/831-agents_layer_guard_2026-12-06.md)
- [832-guard_coverage_2026-12-06.md](_archive/832-guard_coverage_2026-12-06.md)
- [833-reachability_audit_2026-12-06.md](_archive/833-reachability_audit_2026-12-06.md)
- [834-ledger_triage_2026-12-06.md](_archive/834-ledger_triage_2026-12-06.md)
- [835-guard_self_compress_2026-12-06.md](_archive/835-guard_self_compress_2026-12-06.md)
- [836-scope_grill_card_2026-12-06.md](_archive/836-scope_grill_card_2026-12-06.md)
- [837-ask_back_gap_2026-12-06.md](_archive/837-ask_back_gap_2026-12-06.md)
- [838-guard_false_reds_2026-12-06.md](_archive/838-guard_false_reds_2026-12-06.md)
- [839-order_audit_2026-12-06.md](_archive/839-order_audit_2026-12-06.md)
- [840-cache_freshness_2026-12-06.md](_archive/840-cache_freshness_2026-12-06.md)
- [841-single_source_tool_scripts_2026-12-06.md](_archive/841-single_source_tool_scripts_2026-12-06.md)

## 三、P4 假绿收敛（1032–1043）

| 原编号 | 对象 | 拆前假绿 / 问题 | 改法与判据 |
|---|---|---|---|
| 1032 | 前端 `#stats` 空态 | `loadJson()` 与 `renderStats()` 各写一套，后者覆盖前者，失败原因被吞 | `statsEmpty()` 单函数，顺序 `no_source > load_error > not_defect`；`metas` 显式入参、漏传直接抛 |
| 1033 | `spec --check` | 规格表指向的脚本缺失 / 语法坏（`_consts` 吞 `SyntaxError`→`{}`）仍 rc=0 | `verdict()`：缺件或坏语法 → rc=2；数值复述 → 1；计数复述仍只报不拦；`_consts()` 不再吞 `SyntaxError` |
| 1034 | `toollint` | `_buckets()` 吞 import 失败把工具全归错桶；`check_blender_dep()` 吞后报「0 处分叉」 | `CheckUnavailable` → rc=2 且**不打印正常统计行**；`check_index_coverage` 缺 016 由 1 升 2 |
| 1035 | `status_scan` 14 处 `except` | 接缝读数坏时页面显示 `—`，与「0.0mm」同形 | 逐处分诊：会翻判词者修（接缝坏 → 黄旗 `SEAM_JSON_BAD`），方向安全不动，只隐藏读数补旗标 |
| 1036 | `viewer_serve` 启动期 | 缺 `index.html`/`app.js` 照常监听（全 404）；端口被占 `main` 返 1 被 `__main__` 吞成 0 | `preflight()` 缺壳 rc=2 不 bind；端口占用 rc=2；`__main__` 改 `sys.exit(main(...))`；缺 vendor 只警告 |
| 1037 | `run.py` 三处兜底 | 坏 `asset.json` → `continue` 印「未执行 0」；`known_limits` 读不出与「无限制」同形；`_run_check` 把 2 压成 1 | 坏账本收进 `broken`、总结多一列、rc=2；`known_limits` 读不出打一行原因；`_run_check` 保留 0/2/1 三态 |
| 1038 | UV / 贴图读数全坏 | `_uvreports`/`_texreports` 逐份 `except: pass`，全坏时 `reports: []` 与「没有读数」同形 | 逐份失败收进 `skipped`；全坏写 `error`（含文件名）；一好一坏不判红 |
| 1039 | `_asset_dir_names()` 缓存中毒 | 读 `status.json` 失败把空表写进 60s 缓存 → 一分钟内归属全 null 且修好不自愈 | 失败不写缓存、沿用上次好值并打 stderr；`/api/status` 加 `dirs_error` |
| 1040 | 选版 / Δ 坏读数 | `_selection.json` 坏 → 画「无选版读数，先跑 variant_scan」（错建议，重跑会毁证据）；Δ 坏少一组对比 | 后端 `selection_error` / `diffs` 加 `broken`；前端先判错再画，不劝重跑 |
| 1041 | 进门报告兜底风险行 | `intake_watch.risk_lines` 导入失败退化成「只收 ⚠ 前缀」→ 空 → 绿勾「无风险」；单份读不出使整页 500 | 纯函数 `_intake_rows()`：`risk_source` 自报 `fallback`、兜底不进缓存、单份读不出留 `broken` 行；缓存读出 `deepcopy` 防别名污染 |
| 1042 | P4 收口 | 四类假绿没有统一判据与验收口径 | 提炼两条判据（§二）、退出码口径（§三）、验收口径（§四）与记债（§五） |
| 1043 | `obj_facing` 退出码 | 读失败 / 0 顶点返回 `ok=False` 与「朝向往负」同码 rc=1 | 读失败 / 0 顶点 / blender 无产出标 `refused` → rc=2；剔屑后 <500 点与朝向异常仍 rc=1 |

### 二、两条可复用判据（原 1042 §二）

1. **兜底之后，界面会不会变成「没事」？** 会 → 必须修（补旗标或拒绝执行）；变成「更红」→ 可不动（fail-closed）；只是少一行展示 → 不动。
2. **失败能不能写进缓存 / 写盘？** 不能。读取失败只许记错、打 stderr，不许产生「确定状态」（空表、`null`、`0`、`PASS`）。

判据 1 用来挡「把一件资产的图坏了升级成整棵树拒绝出报表」的方向性错误；判据 2 是 1039 与 1041 共同暴露的「缓存放大 / 别名污染」。

### 三、退出码口径（贯穿各条）

- `rc=0`：检查跑完且通过。
- `rc=1`：检查跑完，有违规（读数选择、阈值超标、朝向异常）。
- `rc=2`：**拒绝执行 / 没判**——缺输入、规格脚本缺失或语法坏、读盘失败、0 顶点、启动期缺壳、端口被占；优先于 1（1033/1034/1036/1037/1043 同口径）。

### 四、验收口径（每批同一套，原 1042 §四）

1. 单测：这批共新增 8 个测试类 30 条（`TestSpecGateVerdict` 8、`TestToollintRefusal` 4、`TestSeamReadingBad` 2、`TestViewerServePreflight` 4、`TestArchivedPlanRefusal` 4、`TestViewerReportsAllBad` 3、`TestAssetDirNamesCache` 3、`TestIntakeRowsHonesty` 4；另有前端 `empty_stats.test.mjs` 23 条、`TestPartmapBrokenReads` 4 条、`tests/test_obj_facing_rc.py` 4 条）。
2. 全量回归逐批 245 → 286 → 290 条全过（约 35s）。
3. js 12 件单测全过。
4. 四闸：`table --check` 0 过期、`docs_lint` 0 问题、`toollint` rc=0、`test_regression` 绿。
5. 真浏览器契约 `viewer/viewer_contract_check.py --fixture` 全通过。
6. 两仓提交 + 推送 + CI 绿（CI 只在工具仓 push 时触发）。

### 五、记债（未修，明码，原 1042 §六）

- `scan_md_pointers` 单文件读失败 `continue`（fail-open，少报悬空）；
- `_split_summary` 的 `None` 一码双义（没测 / 读坏），当前落 `SPLIT_UNKNOWN`，方向安全；
- `_refimgs` 读目录失败回空表（「本资产无参考图」），不进任何判词；
- `_partmap` 的 `*_meta.json` 坏件静默跳过（只影响 part_color 图数量）；
- `/api/uv` 部分坏读数只落 stderr，页面「判词基于剩余几份」仍不可见（1038 只做了全坏）；
- `/api/intake` 的 `risk_lines` 正则兜底仍是 fail-open（已有 `fallback` 自报与不缓存兜底）；
- `toollint` 的 `scripts-increment` import 兜底仍返回空（「新增未收编 0」）。

不改的理由：只影响展示完整性、不翻判词、或全改成 rc=2 会把局部小坏升级成整树拒绝出报表。

### 六、教训（写给下一个改 `except` 的人）

1. **`viewer/viewer_serve.py` 里同形状的 `except: pass` 有十几处，别拿它当补丁锚点**——第一版补丁误匹配 `_partmap` 的同形块，把贴图判断插进部件页函数（1038 §四）；改用函数内独有字符串定位。
2. **索引生成必须在工具仓干净时跑**：`table --write` 数工作树、CI 数已提交树，并行会话留未跟踪 `.py` 时本地绿、CI 红（1034 §五）。
3. **账仓的料要跟着文档一起推**：本机 `docs_lint` 绿、CI 红是「没 push」这一层的常见来源（1042 §五）。
4. **测试必须继承 `unittest.TestCase`**：裸 `def test_*` 被 `unittest discover` 静默跳过，收集到 0 条也不报错（1043 §三）。
5. **垃圾内容写成 `.obj` 时 `load_obj_faces()` 不抛异常，返回 `nv=0`**：只加 `except` 不够，必须单判「0 顶点」（1043 §四）。

### 七、原件索引（12 篇原样在 `_archive/`，编号与节号不变）

- [1032 空态三支收成单源](_archive/1032-empty_stats_single_source_2026-12-06.md) · [1033 spec --check 拒绝执行](_archive/1033-spec_gate_refuses_2026-12-06.md) · [1034 toollint 拒绝判合格](_archive/1034-toollint_refuses_2026-12-06.md) · [1035 status_scan 14 处分诊](_archive/1035-status_scan_except_audit_2026-12-06.md)
- [1036 serve 启动期失败](_archive/1036-serve_preflight_2026-12-06.md) · [1037 run.py 三处兜底](_archive/1037-run_py_except_audit_2026-12-06.md) · [1038 UV/贴图全坏报红](_archive/1038-viewer_uv_texture_bad_2026-12-06.md) · [1039 资产目录表缓存中毒](_archive/1039-dirs_cache_poison_2026-12-06.md)
- [1040 选版/Δ 坏读数](_archive/1040-partmap_broken_reads_2026-12-06.md) · [1041 进门报告兜底风险行](_archive/1041-intake_fallback_visible_2026-12-06.md) · [1042 P4 收口](_archive/1042-p4_wrapup_2026-12-06.md) · [1043 朝向判据 rc=2](_archive/1043-facing_refusal_rc_2026-12-06.md)

## 四、判词口径与读数契约（1027、1046–1048 等）

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1027 | 形变摘要单源 | 「最坏形变/超线边/接缝最坏」在 loadData、概览四卡、读数面板三处各算一份且三种措辞；收进 `js/defect_summary.js`（`seamSummary/poseSummary/gateSummary`）阈值文案只活一处；顺修老读数缺 `over` 时概览 `TypeError` 整块崩（给 `—` 不装 0） |
| 1046 | 首屏判定出口体检 | `tools/gate/verdict_audit.py` 用真读数 + 320 格形状网格扫 `_verdict` 9 条 return：无死出口，12 件真资产只走 3 条（SPLIT_BLOCKED 4 / DEFORM_FAIL_KNOWN 4 / PASS_NO_DEFORM 4），`PASS` 从未出现；抓出 4 件 `pointer=None` 被 `ptr is not None` 跳过 S3 分支误判 `PASS_NO_DEFORM` |
| 1065 | 阶段未知出口 | 采方案 A：`_verdict` 新增 `STAGE_UNKNOWN`，排在 `PASS_NO_DEFORM` 前；形变已有硬伤仍报 `DEFORM_FAIL_KNOWN`；12 件读数 PASS_NO_DEFORM 4→0、STAGE_UNKNOWN 0→4；`brief` 同时显示「阶段指针空」与「账本 PASS」 |
| 1047 | Δ 表对照类型 | 151 份 `obj_diff` 对照 151/151 是变体间（同源自比 0、跨版本回归 0），「平均 3.87 项恶化」是把设计差异当退化（相对幅度中位 37.9%，非噪声；自比 12 项 delta 全 0）；`cross_rev=0` 说明 `obj_diff` 从未做过真回归门禁；`discrim_power` 加对照类型分类 |
| 1048 | 判据方向标定 | 用合成网格做 7 个已知语义扰动：6/7 方向一致，`boundary_edges` 阶梯单调（挖 1×1/2×2/3×3 → Δ+4/+8/+12）；抓出 `sheet_comps` 两洞（开口薄片 Δ=0、平移改判）——根因是签名体积对世界原点求；12-12 结清：改 PCA 最小主轴厚度 `thin_m()`，与原点/朝向无关，测试翻正向断言 |
| 1064 | Δ 表口径版本 | `obj_diff.METRIC_REV=2`、`CHANGED_KEYS={"sheet_comps":2}`、`mark_stale/usable_worse`：旧 Δ 缺版本按 rev0，换过口径的列标「口径已换，勿比」并剔出恶化清单；前端 `js/diff_rev.js` 平行实现（不共享源，测试各自钉） |
| 1066 | 变体对照不算恶化 | `diff_json(mode="variant")` 输出 `worse=False`、`delta` 照旧，`mode` 随 Δ 落盘、页脚文案跟着换；同日修正过度一刀切（见 1093） |
| 1093 | 对照口径逐对判 | `obj_diff.pair_mode(a,b)` 唯一判据：两侧 stem 去 `-vN/_vN` 后同名且原本不等 → `rev`，否则 `variant`；`variant_scan.diff_mode` 退化为别名，`genintake` 第二个生产者同步接入；端到端合成树验证落盘正确；局限：只看文件名、存量 32 份 Δ 无 `mode` |
| 1091 | 读数新鲜度多一态 | `readout_freshness` 拆 `rev_retyped`（判据换义·不可比）与 `rev_skew`（旧判据可重跑）；顺序 missing→unpinned→stale→版本；前端 `FRESH_MARK` 加「判据换义·不可比」；`missing` 会盖住换义提示，`SEMANTIC_REVS` 当时靠手写 |
| 1090 | 换义表由指标派生 | `part_peek._METRICS` 变六元组 `(键, 全名, 表头短名, 格式, 判向, since)`，`SEMANTIC_REVS` 由 `since` 派生；`uv_peek` 补 `UV_SEMANTIC_REVS`（r3 UV 岛数改用焊后口径）；逐件表头与单元格从 `_METRICS` 取（更正：表头「带」是 `y_band` 高度带，不是薄壳）；`test_part_table` 表头逐字快照锁契约 |

### 二、四条主线

1. **「不知道」不许说成「通过/已交付」**（1046、1065、1027）：出口穷举 + `STAGE_UNKNOWN`；空读数给 `—` 不装 0；三处同判据收成一处。
2. **差异不是退化**（1047、1066、1093）：变体间只列 `delta` 不算 `worse`；同母版 `-vN/_vN` 逐对判 `rev`；存量 Δ 无 `mode` 按非 variant。
3. **方向靠受控扰动，不靠人填**（1048）：删面/翻绕向/加鳍/复制顶点/拆块/加 UV 定符号；`sheet_comps` 改 PCA 最小厚度与原点无关，平移不变性进测试。
4. **换义不许跨版本比**（1064、1091、1090）：`metric_rev` + `stale_keys`；读数新鲜度 `rev_retyped`；换义登记由指标表 `since` 派生、UV 也接同一套。

### 三、验证与遗留

- 遗留：`STAGE_UNKNOWN` 当时只在 CLI/`status.json`，前端首屏未对齐；指针空的原因未细分；`obj_diff.worse` 在 `rev` 模式下仍存在，跨版本真回归对照（同输入不同 `tool_rev`）仍为 0；`metric_rev` 只挡换义列不判同源件；`pair_mode` 只看文件名、存量 Δ 未重算；逐件表 `since` 靠人填；`_verdict` 出口审计按行号钉断言较脆；`sheet_comps` 换口径后存量读数缓存作废。

### 四、原件索引（`_archive/`，保号留档）

- [1027-defect_summary_single_source_2026-12-06.md](_archive/1027-defect_summary_single_source_2026-12-06.md)
- [1046-首屏判定出口体检_2026-12-06.md](_archive/1046-首屏判定出口体检_2026-12-06.md)
- [1047-Δ表对照类型_2026-12-06.md](_archive/1047-Δ表对照类型_2026-12-06.md)
- [1048-判据方向标定_2026-12-06.md](_archive/1048-判据方向标定_2026-12-06.md)
- [1064-Δ表口径版本_2026-12-06.md](_archive/1064-Δ表口径版本_2026-12-06.md)
- [1065-阶段未知出口_2026-12-06.md](_archive/1065-阶段未知出口_2026-12-06.md)
- [1066-变体对照不算恶化_2026-12-06.md](_archive/1066-变体对照不算恶化_2026-12-06.md)
- [1090-换义表由指标派生_2026-12-06.md](_archive/1090-换义表由指标派生_2026-12-06.md)
- [1091-读数新鲜度分换义_2026-12-06.md](_archive/1091-读数新鲜度分换义_2026-12-06.md)
- [1093-对照口径逐对判定_2026-12-06.md](_archive/1093-对照口径逐对判定_2026-12-06.md)

## 五、原件索引（`_archive/`，保号留档）

- [`2026-12-06-asset_chain_ledger_audit.md`](_archive/2026-12-06-asset_chain_ledger_audit.md)
- [`2026-12-06-context_guard_governance.md`](_archive/2026-12-06-context_guard_governance.md)
- [`2026-12-06-p4_false_green_convergence.md`](_archive/2026-12-06-p4_false_green_convergence.md)
- [`2026-12-06-verdict_semantics_and_readout_contracts.md`](_archive/2026-12-06-verdict_semantics_and_readout_contracts.md)
