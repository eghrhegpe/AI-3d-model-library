# 上下文与守卫治理合卷（820–841，2026-12-06）

> 一句话：12-06 晚班 22 篇——把常驻上下文与引用层的禁令/复述/重复块逐层清空（E5–E20 守卫固化），并把「守卫自己可验证」做成闸；同时暴露可达性与台账黑洞。
> 服役：证据
> 来源：820–841 共 22 轮上下文治理、守卫自检与台账分诊；原件已入 `_archive/` 保号。
> 状态：2026-12-06 落地；合卷 2026-12-17。配套资产链篇见 `2026-12-06-asset_chain_ledger_audit.md`（794–819）。

## 一、22 件总览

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

## 二、常驻上下文与引用层

- **只留一层真话**：AGENTS、两份 SKILL.md、references 共享「会变的不写死、同句只一处、指针必须指得着」；description 按一分支一触发；禁令改写为正向目标（E10/E12 最终 0）；预算数值只写档名（E13），闸门速查只留落点（826）。
- **重复块即漂移源**：`viewcompare` 命令块 4→1（E14）；常驻层 References 清单与错位围栏清理（829，261→222 行）；死路表压 39% 并设上限（E15）。
- **守卫自省**：每个 E 码配独立红例（832，16/16），`entry_check` 压到 276 行且行为逐字对拍（835）；新增 `scope-grill`（E18）与反问归属 D5（E19）。

## 三、可达性、台账与守卫运行态

- 可达性普查（833）标出 49 篇不可达，含 15 篇 VRM 教程与锐评台账；台账分诊（834）把机检红清零、结案 5 条，挂起 69 条中 13 条无 plan，提示「文件存在」不等于修好。
- doctor 从 4 红降到 1 红（838/840）：剩余唯一红为资产侧 4 个交付指针缺文件；假说类改动（决策记录索引、预算阈值两套）经实测证伪后未收编。
- 顺序与并发：E20 守住工具计数口径一致（839/841，统一数 HEAD）；guard 缓存修掉「不随 HEAD 失效」与「`--only` 覆盖全量」两处旧读数冒充新读数（840）。

## 四、验证与遗留

- 验证入口：`run.py entrycheck`（E5–E20）、`doctor`、`toollint`、`run.py guard`、`test_comment_budget` 同层基线与 `entry_check` 压缩对拍。
- 遗留：49 篇不可达文档仍有待接线（VRM 教程索引未展开）；锐评台账 69 条挂起中 13 条无 plan 仍挂着；4 个交付指针缺 `.blend/.glb` 属资产侧待决；87 条计划中仅 6 条真修好的弱信号提示台账质量需继续抽查。
- 边界：E12 的 0 含 2 句测量假红修正，口径以当前 `entrycheck` 为准；`scope-grill` 只覆盖立项四问，不接管 handoff 与 git 护栏；`doctor` 剩余 1 红不阻塞文档层门禁。

## 五、原件索引（`_archive/`，保号留档）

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