# 资产链与台账治理合卷（794–819，2026-12-06）

> 一句话：12-06 白班 26 篇——权威源/守卫编排/退役判定/优化盘点、交付链与贴图重建（12/12 GLB 落盘）、阶段单源化与技能-执行对账；核心结论是「账与盘脱节、技能与代码有落差」。
> 服役：证据
> 来源：794–819 共 26 轮审计与修复；原件已入 `_archive/` 保号。
> 状态：2026-12-06 落地；合卷 2026-12-17。配套治理篇见 `2026-12-06-context_guard_governance.md`（820–841）。

## 一、26 件总览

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

## 二、三条主线

1. **口径与台账**（794–804）：判据数值只住代码常量、含义只住 795 权威表；`guard` 是仓库级属性的汇聚点，`status` 只负责资产行；`archive` 解决「能跑但该不该留」，退役判定需先排除被 docs 当操作指令的件；技能直调脚本必须补台账（799）。
2. **交付链重建**（805–815）：`--python-exit-code 2` 根治 Blender 崩溃假绿；贴图权威走 tripo 原生包（非 `.blend`），`texlink` 选四通道齐的包，`relink --write` 三段链重建 12/12；`glb_tex` 把「用了哪套贴图」写进账以可复现；`relink` 分桶区分素材台账/已丢失/真无源，独角兽的源在生成目录里可重做。
3. **阶段与技能对账**（816–819）：绑定阶段名收成 `BIND_STAGES` 单源，`stages --check` 看住技能包与代码；`skillxref` 暴露技能卡与执行层 4 处落差（判词/落账/拆件闸）；`ledgerdrift` 暴露账本 12/12 单向乐观，需给账本补降级路径。

## 三、验证与遗留

- 验证入口：`run.py spec --check`、`run.py guard`、`archive --list`、`relink --stamp`、`skillnum --strict`、`stages --check`、`skillxref`、`ledgerdrift`、`selftest` 75/75。
- 遗留：6 件混元资产无 `.blend` 无法重导（盘上无文件）；鞍马小春只嵌 basecolor；小春/独角兽等 `deliverable_lost` 仍待重新交付；U1 四件事只有 1 件能落账、deliver 尚未看拆件闸；账本单向乐观无降级路径。
- 边界：`texlink` 选包按通道齐/2K 规则，不保证视觉观感；`glb_tex` 只记来源不判优劣；重建 sha 与旧账不同属预期（文件本就丢失/重导过）。

## 四、原件索引（`_archive/`，保号留档）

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