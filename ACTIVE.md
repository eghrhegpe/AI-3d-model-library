# ACTIVE — 现在在哪、下一步读哪几篇（活性层唯一入口）

> 一句话：**活性层唯一入口**：1 条在途指针 + 1 张阶段判据表 + 12 篇必读；其余 430 篇是证据，只在需要时经 `docs/README.md` 全量清单反查。
> 服役：现役（本页自身；由 `entrycheck` E21 守着条目数与链接）
> 来源：docs 治理 2026-12-08，骨架取自 `docs/003`（状态机）+ `docs/900`（总览）
> 状态：2026-12-08 建；主线切换或验收收口时只改 §一 一段

## 一、当前指针（全仓只有这一处）

S5a 贴图 / A′（hair 独占图集 + 并碎岛）已实现并验收：4K 口径 Check1 + Check2 通过、**判 conditional pass**（管线/几何过，贴图语义待 B/C；`1146` 纠错后 v2 集作废、v3 岛内容 54.2%），**2K 口径判不适用**；并行线 U2 绑骨门禁已落地 gate_rc 单表化与 rc_class 断言。
下一轮待拍板：2K 是否保留、S6 五件事的开工顺序（`docs/1141` §五 / `docs/decisions/ADR-001`）。

## 二、阶段判据表（判据 → 真源 → 最新证据）

| 阶段 | 过什么才算出口 | 判据真源 | 最新证据（只放一条） |
|---|---|---|---|
| S0 生成 | 参考图合规（两口径）+ 九特征点齐 | `docs/107` | — |
| S1 体检 | `obj_peek` 三数 + `budget` 过线 | `docs/001` | — |
| S2 拆分 | G1–G6 全过 | `docs/1018` | `docs/1133` |
| S3 白模 / UV | 岛数 ≤200；整模 UV 或拆分二选一 | `docs/002` §3.1 | `docs/1078` |
| S5a 贴图 | 岛短边 ≥16px、ΔE、mip4 无可见缺陷 | `docs/1141` + `docs/1007` | `docs/w0_final_2026-12-08.md` |
| U1 拆件验收 | 同 S2（G1–G6） | `docs/1018` | `docs/1136` |
| U2 绑骨 | `glb_gate` PASS + `rigfit` 不 BLOCKED + `gate_rc` | `docs/001` | `docs/1126` |
| U3 / U4 动作 | `IK_FK=1.0` + `anim_probe` mm + GLB span 成对 | `docs/003` S4 | `docs/102` |
| S6 入库 | `deliver --poses` 推导；五件事仍主动推迟 | `docs/003` S6 / `ADR-001` | — |

## 三、12 篇必读（不读就会做错动作）

- [`AGENTS.md`](AGENTS.md) — 10 条红线；越线回滚
- [`.agents/skills/3d-asset-pipeline/SKILL.md`](.agents/skills/3d-asset-pipeline/SKILL.md) — 判阶段、给命令；缺它会把命令跑在错的阶段
- [`.agents/skills/rig-binding/SKILL.md`](.agents/skills/rig-binding/SKILL.md) — 绑定侧八条硬闸
- [`REPO_MAP.md`](REPO_MAP.md) — 六仓落点；模型字节进主仓会静默消失
- [`docs/003-PIPELINE.md`](docs/003-PIPELINE.md) — S0–S6 / U1–U5 状态机与推进规则
- [`docs/001-RIGCHECK.md`](docs/001-RIGCHECK.md) — 闸门手册；凭肉眼判「没坏」就在这翻车
- [`docs/002-ASSET_STANDARD.md`](docs/002-ASSET_STANDARD.md) — 面数 / 骨数 / 面骨比预算，过门禁才开绑
- [`docs/1007-目视判定执行规范.md`](docs/1007-目视判定执行规范.md) — 观感层四步三态；把观感当读数会写出假通过
- [`docs/1018-拆分形态门禁_2026-12-05.md`](docs/1018-拆分形态门禁_2026-12-05.md) — 拆分 G1–G6；漏跑就把碎件送进绑骨
- [`docs/149-agents_slim_2026-11-30.md`](docs/149-agents_slim_2026-11-30.md) — 死路总表；同一坑不踩第二遍
- [`docs/1004-redo_weld_textured_input_2026-12-02.md`](docs/1004-redo_weld_textured_input_2026-12-02.md) — 已绑权重件的拓扑冻结边界
- [`docs/900-pipeline_overview_2026-11-29.md`](docs/900-pipeline_overview_2026-11-29.md) — 30 秒看全树（现状数止于 11-29，只读结构）

## 四、层级规则（本页与归档桶的边界）

- 进本页的条件只有一个：**新会话不读它会做错动作**。读数、A/B、失败记录、逐资产验收一律不进。
- 证据的住处：`docs/` + [`_archive/INDEX.md`](docs/_archive/INDEX.md) 全量清单。本仓物理路径不动，层级靠本页与清单区分。
- 新文档先问「它改变动作吗」：改变 → `docs/decisions/` 的 ADR 或本页；只是读数/对照 → 按 `YYYY-MM-DD-<topic>.md` 进 `docs/`。
- 编号段已封盘（2026-12-08 起不再领号，末号见 `_archive/INDEX.md`）；共享文档（本页、`003`、`002`、`REPO_MAP.md`、`AGENTS.md`）同一时刻只由一路会话写入。

## 五、维护窗口（2026-12-08 07:28 设，截止 2026-12-10 07:28）

**红项基线（到期必须归零，判据只认这一栏）**

- `E12` 引用层禁令 18 句（基线 0，skill references 里）
- `E17` 6 份 `.work` 孤儿
- `E20` 文档 458/459 ≠ HEAD 459
- `docs_lint` 6 项：1139/1140/1143/1145/1146 把服役写成「现役（…）」、`docs/1125` 悬空证据指针
- `test_docs_meta` 真实树 1 红（与上面同源）

**记录值（只对照，不构成判据）**

- `E21` 12 条 / 指针 1 处；`E22` 0 重复 0 并列；`E23` 11 条 0 非现役；`table --check` 0

**窗口动作**

- 2026-12-09 19:30 预检：跑 `entry_check` 全量 + 跳过闸扫描（`git log --since="2026-12-08 07:28" --format=%H -- _rigcheck`，逐提交 `git diff-tree --no-commit-id --name-only -r` 判 `^docs/016`；`SKIP_PRECOMMIT=1` 的放行事件读 `.git/precommit_skips.log`）。两个读数分开看：扫描/skip 只答「闸触发与跳过」；「那路会话是否安静」只由 `entry_check` 红项数回答——当前 6 项残留没有一项经过 precommit 闸。预检绿 ≠ 截止时绿（预检只用于决定是否启动对齐）。
- 48 小时未收口（1125 提交或降级、注解挪进「状态」行、016 刷新）→ 本路主动对齐一次提交范围，不继续等。
- 转绿判据 = 红项基线全空 + `docs_lint` 0 + `table --check` 0（`entry_check` 除 E21–E23 外无红）。
- 收口后两个独立轮次：① 阶段表「最新证据」滞后 warn（证据提交晚于本页且该行未变 → warn 不红）；② `reclass` 批量衰减（单脚本单跑、现役数 = 12 + 手册白名单、跑完立刻 E23）。
