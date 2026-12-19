# 权威源：一条判据只有一个家

> 一句话：判据的**数值**只住在脚本常量里，**含义**只住在本表指定的那一份文档里；其余文档、技能包、索引一律只引用，不复述。`run.py spec` 是这张表的机器出口，`spec --check` 负责抓复述。
> 服役：证据
> 来源：本机实测（`_rigcheck/infrastructure/registry/spec.py` AST 抽常量；14 处复述点人工核对，`u1-split-gates.md` 已改为零数值）
> 状态：已落地

## 一、为什么要有这份表

`docs/794` 审计出的六份过期文档、四处阈值复述，根因是同一个：**同一个判据在四个地方各写一份**——

1. 脚本常量（`split_gate.MIN_PARTS = 8`）
2. 文档正文（「件数 ≥8」）
3. 技能包速查表（`u1-split-gates.md` 的「≥8」列）
4. 报告 JSON 的键名（`max_shell_share` → `max_vert_share`）

改一处，另外三处当天变假话，而且没人知道自己读到的是假的。所以把四层压成两层：

```
脚本常量  ←  唯一事实源（改了立刻生效，有测试守）
    ↑ 读取
docs/795 + run.py spec  ←  唯一口径表（数值由 AST 生成，不手写）
    ↑ 引用
所有其他文档 / 技能包 / 索引  ←  只写「判什么、判词是什么、去 795 看数」
```

## 二、当前权威表

由 `python3 _rigcheck/run.py spec --md` 生成，改了常量重跑即可，**不要手改这张表**：

| 判据 | 权威文档 | 当前阈值 | 职责 |
|---|---|---|---|
| `split_gate` | `docs/793` | `SPLIT_GATE_REV=2`、`MIN_PARTS=8`、`MAX_VERT_SHARE=0.45`、`MIN_MATERIALS=3`（仅记账）、`UV_RES=256`、`MAX_TRI_SHARE=0.6`、`UNBOUND_TOLERANCE=0.2` | 拆件门禁：G1–G6；G3 自 rev2 判 UV 岛分离 |
| `split_audit` | `docs/793` | `AUDIT_REV=2` | split_gate 的读数视图（薄封装，不自带判据） |
| `bone_cover` | `docs/782` | `COVER_REV=2`、`EXPOSED_COVER=0.6`、`PARTIAL_COVER=0.9`、`FAR_MM=150.0`、`MIN_LEN_MM=40.0` | 骨方位覆盖：圆柱 12 桶，判 EXPOSED/PARTIAL |
| `bone_solid` | `docs/778` | `SOLID_REV=1`、`SOLID_MIN=0.5`、`THIN_MIN=0.1` | 立体角：骨在不在闭合面内（GWN） |
| `bone_inside` | `docs/776` | `INSIDE_REV=1`、`SKIN_MM=2.0` | 骨到表面距离（**已降级为参考**，会假绿） |
| `weight_probe` | `docs/774` | `PROBE_REV=1`、`MIN_W=0.0001`、`PURE_W=0.2`、`NO_GEOM_MOVED=20` | 形变探针：转控制骨 20°，量谁跟着动（LEAK） |
| `normals_audit` | `docs/780` | `NORMALS_REV=1`、`FLIP_W=-0.5`、`OUT_W=0.5` | 法线朝外性：FLIPPED 计数 |
| `rig_task` | `docs/792` | — | 任务卡：只读盘上事实，判当前阶段 |
| `status_scan` | `docs/790` | — | 首屏判词优先级：SPLIT_BLOCKED > 形变 > PASS |

## 三、冲突时怎么裁

1. **数值冲突**：以 `run.py spec` 为准，文档一律改引用。
2. **含义冲突**：以本表 `权威文档` 为准；其它文档的相反说法要么加「后续更正」，要么删。
3. **同一判据两份都像权威**（如 `1018` 与 `793`）：保留**收敛后**那份（`793`），另一份降级为「设计记录」并在顶部写一句「口径以 793 为准」。
4. **新工具**：合并前必须在 `infrastructure/registry/spec.py` 的 `AUTHORITY` 里登记 `doc`，否则 `spec` 直接不认它——没有权威文档的工具不进主线。

## 四、现在已知的偏离

| 位置 | 问题 | 处置 |
|---|---|---|
| `docs/1018` | 讲同一套 G1–G6，与 `793` 并行 | 顶部降级为设计记录，口径指 `793` |
| `docs/016` 工具索引 | 表里带阈值 | 篇头加「阈值见 `run.py spec`」；索引本身保留（它是检索入口，不是判据） |
| `docs/README.md` | 793 摘要曾带 8 件/0.45 | 已改为不复述数值 |
| `rig-binding/references/u1-split-gates.md` | 曾整表复述 8/0.45/3/0.6/0.2 | 已重写为零数值，只留判据名与判词 |
| `rigcheck_tools.TOOLS` | `split_gate`/`split_audit` 的 `doc` 指 1018/789 | 已统一到 `793` |

## 五、机器守卫

```
python3 _rigcheck/run.py spec           # 人读：工具 → 权威 → 常量
python3 _rigcheck/run.py spec --md      # markdown，贴回本表
python3 _rigcheck/run.py spec --check   # 复述 + 错值（内部先跑自检，自检失败 rc=2）
python3 _rigcheck/run.py spec --selfcheck  # 每个判据抽一个阈值 +1，必须被检出
```

**两个维度**（12-06 补第二维）：

| 维度 | 抓什么 | 判定 |
|---|---|---|
| 复述 | 文档里出现与当前常量同值的数字（五条过滤，见下） | 含小数 → rc=1；整数 → 只列 |
| 错值 | 同一行写了常量名 + 数字，但数字 ≠ 当前值（改常量后文档留旧值） | rc=1 |

`--check` **总是先跑 `--selfcheck`**：把每个判据的一个阈值 +1，若「检查器不跟常量走」
（恒不报），直接 rc=2 拒绝给结论。没有这一层，「检查器坏了」与「文档干净」输出都是 0。
`split_audit`/`rig_task`/`status_scan` 无数值阈值，自检跳过并在输出里点名。

`--check` 已编进 `run.py guard`（`warn` 级，`docs/796`）：全仓体检时一起跑，不进 `status` 的资产表。
**12-06 收尾：复述点 20 → 0**——阈值现在只活在脚本常量与本表（`spec --md` 生成）里。

`--check` 判「复述」要同时满足五条，缺一条都不报。少这层过滤时 20 处命中里 18 处是
「8 项」「3D」「20 行」「0.5mm 焊」这类普通数字，长期红着没人看（狼来了）：

1. 数字属于阈值型常量（后缀 `_MIN/_MAX/_COVER/_SHARE/_W/_FACTOR/_MM/_TOLERANCE/_BINS/_RATIO`，或 `MIN_/MAX_` 开头）；
2. 数字后不跟单位（`0.1mm 焊` / `20°` / `40%` 是参数示例，不是阈值）；
3. 不在命令行参数位（`--deg 20`）；
4. 不是行首序号（`3. xxx` / `### 3.`）；
5. 同一行出现该工具名（或 `split_gate` 的 `G1–G6`）**且**有判据语义词（`口径/阈值/判据/门禁/GWN/EXPOSED/MAX_/` 等）。

**README 收录表例外**：`docs/README.md` 以 `| [编号-标题](…) |` 开头的行是目录摘要（「那篇讲了什么」），
天然带历史数字，不参与复述检查。把它也管进来会死循环：改一次摘要，并行会话重写 README 又覆盖回去
（12-06 实测发生两次）。判据正文在权威文档，索引摘要不在管辖范围。

只有第 5 条同时满足「点名 + 语义」才算，所以**故意**放过不带工具名的散文
（如 `788` 里「半径口径 `R=len×0.6`」）——那条已改为指向 `782`，不靠检查器兜底。

## 六、可执行性实跑（丛雨 `congyu_walkik.blend`）

权威表写得再对，命令跑不起来也是废纸。逐条实跑，记录退出码与输出锚点：

| 步骤 | 命令 | 退出码 | 耗时 | 输出锚点 |
|---|---|---|---|---|
| 入口 | `task 千恋万花-丛雨` | 0 | 0.4s | `→ U1 拆件验收` |
| S2 | `splitgate <blend>` | **1** | 4.0s | `判词: SPLIT_FAIL` + G1/G2/G3/G4/G6 |
| S2 | `split --blend <blend>` | **1** | 3.1s | `SPLIT parts=1 ...` |
| S3 | `cover --blend --isolate leg.L --radius 40` | 0 | 3.3s | `isolate=leg.L pts=3848`、`shin.L n=0` |
| S3 | `solid --blend` | 0 | 7.0s | `SOLID` 行 |
| S3 | `inside --blend` | 0 | 3.7s | `BONE ...`（参考值） |
| S4 | `weights --blend --chain hand --side L` | 0 | 3.4s | `moved=2404 pure=982 (40.8%) L=198.7mm → LEAK` |
| S4 | `normals --blend` | 0 | 3.7s | `FLIPPED` 计数 |
| S5 | `limits --blend` | 0 | 5.4s | 关节角度表 |

九条全部可执行。注意 `splitgate`/`split` 的 `rc=1` 是**门禁语义**（判 FAIL 就非零），不是故障；`status`/`docslint`/`entrycheck` 三个守卫均为 0。

实跑又抓到第二例「脚本支持、CLI 没接」：`bone/bone_cover.py` 早就实现了 `--isolate`（`in_scope()`/`_skipped`），但 `run.py cover` 的 parser 没这个参数，`cmd_cover` 也不往下传。于是 `task` 给出的下一步 `cover --blend ... --isolate leg.L` 一敲就报 `unrecognized arguments`。已补 parser + 透传，`isolate=leg.L pts=3848` 确认生效。

这与 `splitgate` 的 `KeyError` 是同一类病：**判据在脚本里实现了，入口没登记**。凡是「文档第一步」的命令，都该进这张实跑表，而不是只做 `--help` 冒烟。

## 七、边界

- 本表只管**判据类**口径（会拦人的阈值、判词枚举）。风格、命名、目录约定仍归 `AGENTS.md` 与技能包。
- 阈值本身该不该是 8 件、0.45，是另一个问题（`docs/1003` 的依据）；本表只管「这个数只写在一个地方」。
- `spec` 用 AST 读常量，**不 import 脚本**，所以不需要 Blender、不受 bpy 影响；代价是只能读到模块级字面量，写进函数里的魔法数抓不到——那种情况按「未登记判据」处理。
