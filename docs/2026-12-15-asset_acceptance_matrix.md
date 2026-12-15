> 一句话：AI 角色资产验收矩阵（L0–L5 / PASS·FAIL·SKIP·UNVERIFIED / P0–P4），回答「这个 AI 生成的角色有没有资格进下一阶段」，是「验什么」的唯一登记处。
> 服役：现役
> 来源：2026-12-15 用户裁决（手指数从未进白模验收 → 检测体系层级错了），决策见 `decisions/ADR-016`
> 状态：已定（2026-12-15）；机器执行 = `_rigcheck/s3gate.py`（`S3GATE_REV=3` 起含 L1 三行）；待决 4 项见 §八

# AI 角色资产验收矩阵（AI_CHARACTER_ASSET_ACCEPTANCE_MATRIX）

> 这张表只回答一个问题——**这个 AI 生成的角色，有没有资格进下一阶段**。它不出读数，只规定「读数够不够、有没有、归谁、能不能放行」。
>
> 起因：手指数（五指结构 / 指间分离）从未进入白模验收清单，项目却已经在讨论拓扑流、蝶形、绕向、奇异点、面积比与绑骨迁移。**容易量化的被不断精细化，重要但难量化的被遗漏**。这不是检测不够细，是检测体系的层级错了。
>
> 读数与逐资产结论仍写进各资产 `说明.md`，不进本表。

## 一、四条铁律

1. **四态互不替代**。`PASS` 有证据且满足；`FAIL` 有证据且不满足；`SKIP` 本阶段不具备检测条件；`UNVERIFIED` 应检测但证据不足（只有人工目视或旁证）。**`SKIP ≠ PASS`，`UNVERIFIED ≠ PASS`——未验证不得默认为通过。**
2. **阶段闸**。进下一阶段前，本阶段 P0 必须全部 `PASS`；P1–P3 允许带 `known_limits` 走，但每条要写清「谁签的、什么证据、下游什么风险」。
3. **证据两件套**。一个可复跑的命令 + 一份落盘产物（图/JSON，带 `src_sha16` 与工具 `rev`）。「我看过了」不是证据（[`1007`](1007-目视判定执行规范.md)）。
4. **层级不倒挂**。自动化程度不影响优先级：P0 项哪怕只能人工判，也排在 P2 的任何数字之前；P2 数字再细，不能抵消 P0 的 `SKIP`。

## 二、六层与阶段归属

| 层 | 内容 | 归属阶段 | 硬度 |
|---|---|---|---|
| **L0** 身份与完整性 | 能否打开/导入导出、对象数与命名、V/E/F、法线、非流形、退化面、重复面、孤立顶点 | S1–S3 | 硬门槛 |
| **L1** 结构语义完整性 | 部件齐全、左右对称、手指数、指间分离、脚趾、五官、发饰、服饰结构、穿插/粘连/薄片 | S3（+U2 复核） | 硬门槛（P0） |
| **L2** 几何与拓扑质量 | Quad/Tri 分布、极点/蝶形/翻转/奇异点、长宽比/面积比、密度变化、布线连续性、自交、厚度 | S3 | 分级判定（P2） |
| **L3** 材质·UV·贴图 | UV 有无与有效性、重叠/拉伸/岛分布、材质槽、贴图引用与色彩空间、分辨率与丢失、跨格式一致性 | S3 出口 → S4/S5 | 分级判定（P3） |
| **L4** 骨架与变形准备 | 骨架层级/命名/朝向、权重覆盖与归一、手指与肩胯权重、蒙皮变形、极端姿态穿插与体积损失 | U2–U3 | 硬门槛（P4） |
| **L5** 引擎与交付 | 引擎导入一致性、材质与骨架、LOD/碰撞/资源预算、动画与姿态验证、命名/路径/版本可追溯 | S6 | 硬门槛 |

**反向约束**：L4/L5 不得向尚未绑骨的白模索取证据。白模阶段这类项一律记 `SKIP` 并注明「等 U2」，不许写成「已验」。

## 三、主表（验什么 · 怎么验 · 谁负责 · 放得下吗）

优先级：**P0 结构完整性 > P1 几何可用性 > P2 拓扑质量 > P3 可迁移性 > P4 生产准备度**。这是阶段的放行顺序，不是指标排名。

| ID | 层 | P | 检测对象 | 方法（工具入口） | 证据类型 | 硬度 | 责任阶段 |
|---|---|---|---|---|---|---|---|
| L0-01 | L0 | P1 | 能否打开/导入导出 | `run.py s3gate`、`run.py raw obj_peek` | JSON 读数 | 硬 | S3 |
| L0-02 | L0 | P3 | 对象数量与命名（禁 UUID 名进绑骨） | `run.py raw part_peek --json`、`rename_apply` | JSON + 改名前后对照 | 硬 | S3→S4 |
| L0-03 | L0 | P1 | V/E/F 与三角折算 | `obj_peek`、`run.py budget` | JSON | 硬 | S3 |
| L0-04 | L0 | P1 | 法线方向、退化面、重复面、孤立顶点 | `obj_peek`、`mesh_health` | JSON | 硬 | S3 |
| L0-05 | L0 | P1 | 非流形 / 边界边 / 重合顶点（焊接三数） | `run.py s3gate`（含 `WELD_*` 行） | JSON | 硬（三项全 0 或说明豁免） | S3 |
| L0-06 | L0 | P1 | **非流形顶点**（真 bowtie vertex：两个面扇只共用一个顶点，link 断裂） | `nonmanifold_vertex.py`（判据 `core.topo.vertex_link_stats`：link 连通 + 邻居 degree≤2）；边诱发的分叉**去重**归 L0-05 | JSON（断扇点数 + 异常点坐标 + `src_sha16`） | 硬（**阈值待批**：0 容忍会让四版 4/4 全挂，见 §四） | S3 |
| L1-01 | L1 | **P0** | 部件齐全（头/躯干/四肢/手/脚/耳/发饰/服饰） | 无机器判据：`viewcompare` 灰模三视角 + 参考图逐件对照 | 对照图 + 人工三态 | 硬（人工） | S3 |
| L1-02 | L1 | **P0** | **手指数**（每手 4 指 + 拇指） | 白模 `SKIP`（无 `DEF-hand.*` 权重）；证据走 `_rigcheck/hand_closeup.py`；结论等 `raw finger_count` | 手部特写图 + JSON 清单；U2 后为读数 | 硬 | S3 证据 / U2 结论 |
| L1-03 | L1 | **P0** | **指间分离**（指缝是否真开） | 白模仅旁证（截面连通块 / 掌背特写）；机器判据待 L4 | `hand_closeup` 掌/背/侧三视角 | 硬 | S3（旁证）/ U2（判据） |
| L1-04 | L1 | **P0** | 脚趾结构与鞋履边界 | 目检 + `foot_roll_probe`（L4 才有意义） | 特写图 | 硬（人工） | S3 |
| L1-05 | L1 | **P0** | 五官/耳/发型/发饰是否存在且不粘连 | 目检 + `head_split`、`eye_ruler` | 特写图 + 读数 | 硬（人工） | S3 |
| L1-06 | L1 | **P0** | 穿插、缺失、异常薄片 | `suspect_render.py`（按件 id 上色）+ 目检 | 分类着色图 | 硬（人工） | S3 |
| L1-07 | L1 | P1 | 左右对称 / 设计非对称是否成立 | 目检 + `body_meter` | 读数 + 人工 | 软 | S3 |
| L1-08 | L1 | **P0** | 结构连通性：双腿与躯干同壳、脚/鞋独立、裙独立 | `part_peek` 取脚(0.04H)/膝(0.25H)/腰(0.55H)/胸(0.62H)四点的 `vertex_comp` 比件号 | 件号表（见 §四） | 硬 | S3→S4b |
| L2-01 | L2 | P2 | Quad/Tri 分布（禁「拿三角说四边」） | `run.py topoflow`、`quad_paint.py` | JSON + 逐面着色图 | 软（记录） | S3 |
| L2-02 | L2 | P2 | **扭面/自交四边**（投影后边相交；旧称「蝶形」，**不是**拓扑 bowtie vertex）/ 奇异点 / 极点 | `run.py topoflow`（`quad.bowtie` 键名沿用，口径见 §六·六） | JSON | 软（分级） | S3 |
| L2-02b | L2 | **P1** | **倒置面**（`sj<0`，元素负体积/翻面） | `run.py topoflow`（`quad.flipped`） | JSON | 硬（元素倒置属 invalid，不是「质量差」） | S3 |
| L2-03 | L2 | P2 | 相邻面面积比 p95、边长 CV | `run.py topoflow` | JSON | 软（分级） | S3 |
| L2-04 | L2 | **P0** | 自交（穿模）——按**法向穿透深度毫米**四档，不再 0 容忍一刀切 | `run.py s3gate`（`SELF_INTERSECT` 行带分档）+ `si_split`（同件/跨件） | JSON（deep/mid/shallow/touch 计数 + 最深 + 高度区间 + evidence 按深度排序） | 硬：**≥20mm 阻断**；5–20mm 提醒目检；2–5mm 与 <2mm 只记读数 | S3 |
| L2-04b | L2 | P0 | 重复面 / 重合壳（同坐标写两遍） | `run.py s3gate`（`DUP_SHELL` 行） | JSON（重复面数/对数） | 硬（阻断） | S3 |
| L2-04c | L2 | P1 | 内含壳（一件整个埋进另一闭合件体内） | `run.py s3gate`（`INNER_SHELL` 行） | JSON（件号 + 顶点数） | 硬（提醒，需目检决定取舍） | S3 |
| L2-04d | L2 | P1 | 开放片侵入闭合件体内（含两端都在体外的夹墙） | `run.py s3gate`（`BURIED_SHEET` 行，面积占比） | JSON（占比 + 件号 + 位置） | 软（≥30% 需目检） | S3 |
| L2-05 | L2 | P2 | 厚度/薄壳（发丝、裙褶不算破洞） | `part_peek` b/χ + `suspect_render` | JSON + 图 | 软 | S3 |
| L2-06 | L2 | P2 | 局部密度变化与布线连续性 | `run.py topoflow`、`viewcompare` | JSON + 图 | 软 | S3 |
| L3-01 | L3 | P1 | UV 是否存在且有效 | `run.py raw uv_peek`、`glb_uv_peek` | JSON | **S3 只记录**（Tripo 智能网格无 UV 是生成端常态，S3 硬卡它等于把 4/4 全判死）；**S4a/S5 出口硬**（无 UV 无法进贴图阶段） | S3（记录）/ S4–S5（硬） |
| L3-02 | L3 | P2 | UV 重叠 / 拉伸 / 岛分布（岛数 ≤200） | `uv_overlap`、`uv_seam_metrics`、`uv_verdict` | JSON + 图 | 软（分级） | S3/S4 |
| L3-03 | L3 | P1 | 材质槽 / 贴图引用 / 色彩空间 | `tex_audit`、`package_textures` | JSON | 硬 | S5 |
| L3-04 | L3 | P2 | 贴图分辨率与缺失（2K 默认，4K 只走特写/迁移） | `glb_texture_peek`、`tex_probe` | JSON | 软 | S5 |
| L3-05 | L3 | P2 | FBX/OBJ/GLB 跨格式一致性 | `fbx_to_obj`、`glb_unpack` + 三数对拍 | 对拍读数 | 软 | S3/S6 |
| L4-01 | L4 | P4 | 骨架层级/命名/朝向 | `rig_structure`、`bone_ledger` | JSON | 硬 | U2 |
| L4-02 | L4 | P4 | 权重覆盖与归一 | `weight_audit`、`bone_cover` | JSON | 硬 | U2 |
| L4-03 | L4 | P4 | 手指/关节/肩胯权重 | `finger_count`、`hand_views`、`hand_accept` | JSON + 图 | 硬 | U2 |
| L4-04 | L4 | P4 | 蒙皮变形、极端姿态穿插与体积损失 | `probe_deform`、`pose_metric`、`skirt_verdict` | 图 + 读数 | 硬 | U3 |
| L5-01 | L5 | P4 | 引擎导入一致性 | `glb_gate`、`export_assert` | 读数 | 硬 | S6 |
| L5-02 | L5 | P4 | LOD / 碰撞 / 资源预算 | `run.py budget`、`skirt_lod` | 读数 | 硬 | S6 |
| L5-03 | L5 | P4 | 动画播放与姿态验证 | `anim_probe`、`anim_playback` | 图 + 读数 | 硬 | S6 |
| L5-04 | L5 | P4 | 命名/路径/版本可追溯 | `manifest.py`、`evidence_summary` | JSON | 硬 | S6 |

**读表规矩**：`P0` 项里凡是没有机器判据的（L1-01/03/04/05/06），出口靠**人工三态 + 落盘图**，不是靠"没发现问题"。缺图 = `UNVERIFIED`。

**`最大件占比` 不能单独读**（2026-12-15 实测反例）：v2 的 34.1% 全仓最低，看着「拆得最干净」，实际是**身体被劈成两件**——膝/大腿在 `#1`、胯以上在 `#0`，腰线处断开；v3 的 45.3% 反而是「腿+躯干+臂同一壳」的正常身体，脚与裙各自独立。单件占比低 ≠ 结构好，必须与 L1-08 的连通性一起读。

### 选版：硬裁 → 支配 → tiebreak（`run.py raw s3_pick -- a.obj b.obj c.obj`）

上面 §三 管「单版能不能过」，这里管「几版里选哪版」。顺序固定，不许跳步：

1. **硬裁三条**（结构连通性，任一不过该版不能当基准版；理由：结构错不可逆，拓扑与贴图都能修）
   - `H1 身体完整`：**身体自己**在膝带（0.20–0.30H）与胸带（0.64–0.72H）各取得 ≥5 个顶点 → 否则身体断腰。
     注意不是「两个带的**主导件**是同一件」：胸带常被上衣壳主导（v4 就是），那样判法会让上下身分件的模型也判绿——13 例负控里专门有这一例。
   - `H2 脚/鞋独立`：脚带（0.02–0.07H）的主导件 ≠ 身体件 → 否则足部权重隔离要人工切；
   - `H3 手与躯干同件`：指尖件 == 身体件 → 否则手臂是独立壳，臂长对齐与权重都要跨件补。
2. **支配分析**（十条软指标：自卷、深穿、蝶形、翻转四边、奇异点、面积比 p95、quad 占比、最大件占比、
   膝/肘/肩带 quad 流 `joint_quad_min`、关节带贯通度 `joint_thru_min`）：
   A 支配 B ⇔ A 在每条上都不差且至少一条更好。**不用加权总分**——权重得人给，给了就会被数字牵着走。
3. **tiebreak**（出现环时才用）：按返工代价 `自卷 > 深穿 > 蝶形 > 翻转 > 奇异点 > 面积比 > quad`；
   前两项落在权重扩散与变形上，后四项多在 UV/手工修阶段被吸收。

件号按**高度带统计**取，不做定点最近顶点：定点法在腰高会采到体外的裙子，把正常的身体误判成断腰（2026-12-15 实测踩过）。

本资产实测（v1–v4）：`H1` v2 不过（腿 `#1` / 躯干 `#0`）、`H2` v1/v4 不过（脚与身体同件）、`H3` v2 不过（臂是独立壳）；
唯一全过者为 **v3**，且不被任何版支配 → 基准版。

关节带两轴读数（`joint_loops`，取最差关节）：

| 版 | 关节带 quad 流 | 关节带贯通 | 读法 |
|---|---|---|---|
| v1 | 50% | 0.93 | 贯通尚可，带内 quad 一般 |
| v2 | 37% | 0.80 | **两轴都最差**，与它布线四项垫底一致 |
| v3 | 53% | 0.93 | 与 v1 同档贯通，quad 略高 |
| v4 | 60% | 0.89 | quad 最高但贯通掉，肩/肘有一处环没接上 |

这两轴是**为了补「八条指标全是整模统计、没有一条看关节」**而加的：绑骨后最先出事的位置恰好是膝/肘/肩，
而整模 quad 占比对它们的描述力很弱。加进来后 v3 仍不被支配（结论没被新指标推翻，属稳健性验证，不是事后找理由）。

## 四、本资产 S3 现状代入（特莉波卡-夏日装扮，2026-12-15）

| 项 | 四态 | 依据 |
|---|---|---|
| L0-03 面数/顶点 | `PASS` | v1–v4 四版读数见 `说明.md`；v3 28,831 面 / 27,123 顶点 |
| L0-05 焊接三数 | `PASS_WITH_LIMITS` | `s3gate` 提醒碎件/未焊，不上闸；四版 72–88 件 |
| L1-01 部件齐全 | `UNVERIFIED` | 灰模三视角已对照，缺正式三态签收 |
| L1-02 手指数 | `SKIP`（白模不可测） | 无 `DEF-hand.*`；`finger_count` 抛 `RuntimeError` |
| L1-03 指间分离 | `UNVERIFIED` | 已有 v1–v4 × 左右 × 掌/背/侧 24 张特写（`.work/hand_probe_2026-12-15/`），未逐版签三态 |
| L2-01 Quad 占比 | `PASS`（记录） | v3 79.0% / v4 78.7% / v1 74.7% / v2 72.6% |
| L2-02 蝶形/翻转/奇异点 | `PASS_WITH_LIMITS` | v3 17/11/49 最优；v2 29/31/138 最差 |
| L3-01 UV | `FAIL` | 四版 UV=0（`grep -c "^vt "` 为 0） |
| L3-03 贴图 | `FAIL` | FBX 无 `.mtl`、无贴图引用 → S3 不收，须在进 S4 前定路线 |
| L0-02 对象命名 | `FAIL` | `v4.fbx` 内对象名为 UUID |

结论口径：**S3 出口当前不成立**——`L3-01/L3-03/L0-02` 三条 FAIL，`L1-01/L1-03` 两条 UNVERIFIED。拓扑领先（v3）不能抵消结构层与 UV 的缺口。

## 五、`s3gate` 怎么执行这张表

机器能判的 L0/L2/L3 早就进了退出码；缺的是 L1。`S3GATE_REV=3` 起追加三行（`STRUCT_CODES`）：

| 代码 | 四态默认 | 含义 |
|---|---|---|
| `STRUCT_PARTS_PRESENT` | `UNVERIFIED` | 部件齐全无机器判据 |
| `STRUCT_HAND_COUNT` | `SKIPPED` | 白模无手骨权重，指管数不可测 |
| `STRUCT_HAND_SPLIT` | `UNVERIFIED` | 指间分离只有旁证 |

三种严格度（同一批行，不同门槛）：

- **缺省**：`PASS_WITH_LIMITS`，不阻断开（存量资产不会被一夜判死），但三行照常出现在输出与 JSON 里——不冒充通过，只是不拦。
- **`--require-structure`**：三条无证据即升 `BLOCKED`，rc=1。S3 出口真闸。
- **`--accept-struct STRUCT_HAND_COUNT[,...]`**：逐条人工签字放行，签字记录进 JSON（谁签、签的是哪条）。

不变式写在 `_row()` 里：**`exec=UNVERIFIED` 不得配 `level=PASS`**。负控测试 `tests/test_s3gate_structure.py` 四条（默认不阻断 / 严格模式 rc 0→1 / 签收后回基线且有痕 / 拼错代码不生效）。

### 5.1 区分力审计（2026-12-15，`tests/test_s3gate_discrimination.py`）

只验「闸门写得对不对」不够，还要问「它能不能红、红对人没有、红得准不准」。做法是十几个几十面的合成件直接喂 `s3gate.gate()`（该链路不依赖 Blender）。`@expectedFailure` 的那几条是**已知洞**：闸门宣称能判、实测判不出；补上就会变成 `unexpected success`，正好提醒来改本文。

| 判据 | 有负控（会不会红） | 四版上有区分度 | 审计结论 |
|---|---|---|---|
| `WELD_OK` | 有（合成双盒/碎壳） | 4/4 过 | 只判连通块与边界边，不判「该不该拆」 |
| `PARTS_OK` / `PART_WARN` | 有 | 需目检 **3/3/4/2**，接缝读数另列 16/4/11/9 | 已按 severity 拆三级（见下），73% 误判消掉 |
| `DUP_SHELL` | 有（同坐标双壳必红） | 4/4 无重复面 | **本轮新增**：按面指纹（1e-5）查，`part_peek` 焊后看不出重合壳，这里补上 |
| `INNER_SHELL` | 有（盒中盒必报） | 4/4 无内含壳 | **本轮新增**：bbox 内含 + 三轴射线奇偶，判「闭合件包住整件」 |
| `BURIED_SHEET` | 有（片横穿盒必报 33%） | 显著项 v3 1 对 / v2 3 对 / v1·v4 0 | **本轮新增**：开放片按面积抽∞细分质心判体内，报「占自身面积几成」——补自交与内含壳都管不到的夹墙 |
| `UV_ABSENT` | 无（从不阻断） | 4/4 报 | **与本节 L3-01 写「硬」冲突**：零 UV 的件 rc=0。口径待拍板（见七） |
| `TRI_BUDGET` | 有 | 4/4 pc 过 | 唯一真正卡面数的行 |
| `FACE_BONE_RATIO` | 数学上不可能先红 | 4/4 同向 | 白模无骨 → 恒为 `tri ÷ 60`；首次 WARN 需 120,000 面，而 pc 预算 80,000 已 BLOCKED → **被 `TRI_BUDGET` 严格支配**。已标 `exec=UNVERIFIED` |
| `FACING` | 有 | 4/4 `PASS_WITH_LIMITS` | 判得出方向；「判不出」时原记 `exec=OK`，已改 `UNVERIFIED` |
| `JOINT_LOOPS` | 部分 | 4/4 `PASS_WITH_LIMITS` | 代码自承「圈数需边环游走才能数，本行只判连通性与密度」——名字要的东西它没测 |
| `SELF_INTERSECT` | 有：双轴错位 / 旋转 17° 必红 | 4/4 BLOCKED，但深穿数分成 37 / 4 / 20 / 5 | 2026-12-15 改为四档后**开始有区分力**：原来「真穿模 7,724 vs 6,731」判不出谁更好，现在 v2 只有 4 处 ≥20mm、v1 有 37 处；仍抓不到「体内夹墙」与「重合壳」（另两行的活） |

已补的三处（本轮）：

1. `判不出` / `预测` 的行一律 `exec=UNVERIFIED`，并按不变式降到 `PASS_WITH_LIMITS`（上限是提醒，不是通过）。
2. `PART_SUSPECT` 按 `part_peek.severity` 拆三级：`ERR`（翻转/碎壳 → 阻断）、`WARN`（非流形 → 目检清单）、`INFO`（开放薄面接缝 → 只报数不计数）。四版从「可疑件 9/3/6/3」变成「需目检 3/3/4/2 + 接缝读数 16/4/11/9」。
3. 新增 `DUP_SHELL`（BLOCKED）与 `INNER_SHELL`（PASS_WITH_LIMITS）两行，补上 `part_peek` 焊后口径看不见的两类缺陷。

**一条自测纠错（重要）**：本轮曾把「轴对齐两盒互穿 5 cm 不报」当成自交漏报写进上表，复核后撤回。单轴错位、另两轴等长时，两盒的面共面、边贴边，**几何上确实没有横向穿模**，`self_intersect` 报 contact 40 / coplanar 12 / trans 0 是对的；改成双轴错位（xy 5/3 cm）→ `trans=6` 立刻 FAIL，旋转 30° → `trans=12` FAIL。所以自交不是「轴对齐就瞎」，而是「共面构型不产生穿透」——真正没判据的是**形状整个埋在另一件体内**，由 `INNER_SHELL` 承担。

仍开着的洞（按排期）：① `UV_ABSENT` 硬/软口径与 L3-01 不一致（口径题，最便宜）② `JOINT_LOOPS` 名不副实（要么改名，要么真去游走边环）③ 两端全开放的体内夹墙已从「无判据」降为「有读数、需人判」（`BURIED_SHEET` 面积占比），但**没有硬阈值**——袖子/发片少量穿躯干是正常的，成片夹墙不是，阈值要人拍④ `SI_LAYER` 深度线取值待拍板 ⑤ `--require-structure` 是否升默认。

### 5.2 穿透深度四档（2026-12-15 落地）：把「7,724 处穿模」换成「37 处深穿」

原来 `SELF_INTERSECT` 是 0 容忍二值：四版全 BLOCKED，读数是 7,724 / 6,731 / 7,358 / 8,301——**分不出谁更好**，而其中 70% 以上比布料碰撞厚度还浅。改成按法向穿透深度分四档（`s3gate.SI_DEEP_MM/MID_MM/SHALLOW_MM = 20/5/2`）：

| 档 | 判级 | 理由 |
|---|---|---|
| ≥20 mm | **BLOCKED** | 越过行业「深穿」量级（§六·五），任何姿态都会穿出来 |
| 5–20 mm | 提醒（`PASS_WITH_LIMITS`） | 可能是层叠被遮住，也可能是真缺陷 → 出图目检 |
| 2–5 mm | 只记读数 | 与 Style3D 的 Object Distance（2–3 mm）同量级，属缝合级 |
| <2 mm | 只记读数 | 比布料自碰撞距离（1.5 mm）还浅 |

**深度口径必须写清**：`self_intersect._penetration_depth()` 取的是「A 的顶点到 B 所在平面的有符号距离，且投影落在三角形内」，**不是 SDF 真深度**。稀疏大面上它会高估（合成两盒实测读数=位移量），密集网格上才接近真实。所以这四档是**严重度排序**，不是绝对值标定——换口径必须改 `UNIT_MM` 与档位的对照说明。

四版分档（深穿高度 y 为模型高度，1.0 = 头顶）：

| 版本 | ≥20mm | 5–20 | 2–5 | <2mm | 最深 | 深穿高度 y（中位） | 结论 |
|---|---|---|---|---|---|---|---|
| v1 | **37** | 903 | 2,022 | 5,364 | 40.9 mm | 0.557–0.871（0.765） | 最差 |
| v2 | **4** | 853 | 1,875 | 4,508 | 24.8 mm | 0.569–0.770（0.770） | 最接近过闸 |
| v3 | **20** | 1,120 | 1,876 | 4,832 | 26.0 mm | 0.144–0.919（0.893） | 分布最散（踝到头顶都有） |
| v4 | **5** | 912 | 2,102 | 5,892 | 23.0 mm | 0.742–0.768（0.757） | 集中在肩/袖一条带 |

这张表把原来判不出的排序说出来了：**v2（4 处）与 v4（5 处）明显优于 v1（37 处）**；v4 的深穿聚在 y≈0.75 的一条窄带（肩袖区），v3 散在 0.14–0.92，性质不同。

**这一步 2026-12-15 已补上**（`si_split` rev 2）：`depth_lines` 现在直接按线给出「同件自卷 / 跨件层叠」两列，不用再两个工具对着看。
同时把 5 mm 这条线做了**独立交叉验证**——四版中位边长 5.19 / 5.42 / 5.19 / 5.48 mm，`1× 中位边长 ≈ 5.2 mm`，
与布料碰撞厚度的 2×（5 mm）落在同一量级。两条依据来源完全不同（一条来自布料物理，一条来自网格分辨率），
结论重合，所以 5 mm 不是拍出来的数；反过来，1% 对角线（13 mm）= 2.6 条边，属于「整片已经跑出去」才够格，
只能当报告线。

5 mm 线两侧的读数（去重对）：

| 版本 | 同件自卷 >5 mm | 跨件层叠 >5 mm | 中位边长 |
|---|---|---|---|
| v1 | 180 | 760 | 5.19 mm |
| v2 | 146 | 711 | 5.42 mm |
| v3 | 248 | 892 | 5.19 mm |
| v4 | 215 | 702 | 5.48 mm |

按这条线，**v3 的层叠账最重**（1,140 对 >5 mm，占全仓 13.9%），v2 最轻。这与「v3 深穿最少」的旧印象相反——
旧印象来自 13 mm 线（只有 88–172 处）。结论不变（结构硬裁下只有 v3 能当基准版），但 **S4 开 UV 之前必须安排一轮 clearance**，
预算按 892 对跨件算，不是按 106 算。责任划分照旧：同件自卷（v3 248 对）得改模或回生成端，push-out 只会在同一壳里挤出褶皱；
跨件层叠（v3 892 对）走本地 clearance / 法向偏移。

## 六、`hand_closeup.py` 的职责边界（证据生成器，不是验收器）

正式保留在 `_rigcheck/`，理由不是它能判手，而是它填上了一个长期的证据缺口：让白模阶段能稳定产出足以**人工**判手部结构的标准化图。

- 固定左右手取景（左右手各一套，同一画幅口径）；
- 固定尺度：`ortho = 0.20 × 臂展`，mm/px 随 `--res` 换算并打印，跨版本可比；
- 固定三视角：`back`（手背）/ `palm`（掌面）/ `side`（侧向）；
- `--json` 清单把产物绑到字节与身份：`src_sha16`、对象名与 V/F、轴向 `axes`、`ortho`、`mm_per_px`、每视角文件名；
- **不自动宣称五指合格**，输出里明写"只出证据"；
- **不替代** `finger_count`（U2 绑骨后才有的指管数读数）。

## 六·五、外部依据：哪些阈值是行业的，哪些只能自己定（2026-12-15 查证）

结论先说：**只有「平台硬规定」类的项有公开数值**（面数、贴图内存、材质槽、骨骼数）；几何质量类（自交、非流形、体内侵入、权重）在全行业都是「二值检查 + 项目自定阈值」，连 DCC 工具都不给数字。所以本表里凡涉及毫米/百分比的线，只能是项目 ADR，但**可以用行业量级做锚**，不能凭手感。

| 本表检测项 | 外部依据 | 依据给的是方法还是数字 |
|---|---|---|
| L0-03 非流形 / 开放边 | Blender 3D Print Toolbox「Solid」（边必须恰好连 2 面，否则非流形或反向）；3ds Max STL Check「Open Edge / Multiple Edge」 | 二值方法，**无阈值** |
| L0-04 重复面 / 重合壳 | 3ds Max STL Check「Double Face」（面共享同一 3D 空间）；Autodesk「清洁几何体准则」把「双面」列为必须消除项 | 二值方法，**无阈值** |
| L0-05 退化面 | Blender 3D Print Toolbox「Degenerate」（0 面积/0 长度） | 二值方法，**无阈值** |
| L2-04 自交 | Blender 网格分析「Intersections」——**只有开/关，没有深度阈值**；3ds Max STL Check 干脆不查自交 | **无公开阈值**，全行业靠项目自定 |
| L2-04d 开放片体内侵入 / L2-04 SI_LAYER 深度线 | Style3D 衣物碰撞「Object Distance 0.002 m」起步、极端弯曲 0.003 m；Unity Cloth「Surface Penetration」把允许穿深做成可调参数；研究级工作把接触分档为「>20 mm 深穿 / <5 mm 浅叠」 | **有量级锚（2–3 mm / 5 mm / 20 mm），无统一标准** |
| 手指数 / 手部结构（L1） | VRM humanoid 规范：手指骨**可选**，必选只到 hand；但 T-Pose 定义为「掌心朝下、拇指水平且绕 Y 轴 45°」 | 结构定义有，**「必须五指」没有**——它是本项目 P0，不是行业强制 |
| 面数预算 | VRChat：PC 32,000（Excellent）/ 70,000（Poor 上限，超过即 Very Poor）；Quest 7,500 / 10,000 / 15,000 / 20,000 | **硬数字**，平台规定 |
| 贴图内存 / 材质槽 / 骨骼数 | VRChat：贴图内存 40/75/110/150 MB、材质槽 4/8/16/32、骨骼 75/150 | **硬数字**，平台规定 |
| L4 权重覆盖/归一化、L5 引擎一致性 | 无公开规范；各家引擎只报运行时症状 | **无依据**，只能项目自定 + 回归用例 |

据此把矩阵里的线分三级标注（写进每条的依据栏）：

1. **平台硬规定**——直接抄数字（面数、贴图内存、材质槽、骨骼），随目标平台版本更新。
2. **行业量级锚**——只借量级，不借具体值（碰撞厚度 2–3 mm → `SI_LAYER` 的浅叠线；20 mm → 深穿线；5 mm → 中间档）。
3. **项目自定**——无外部参考（手指数、权重覆盖、引擎一致性），必须在 ADR 里写明「这是本项目的选择，不是行业标准」，免得后人误当权威。

**给本资产的一次对照**：四版自交深度 p50 只有 1.1–1.3 mm，**低于 Style3D 的 2 mm 碰撞厚度线**→ 大部分层叠属「比布料碰撞厚度还浅」，记 known_limits 合理；而 >1% 对角线（≈13 mm）的那 88–172 处已越过 5 mm 档、逼近 20 mm 深穿档，**该修**。这条对照比「0 容忍 vs 全放行」的二元争论有用。

## 六·六、二轮查证：术语对齐 + 有公式的指标 + 六处必须改（2026-12-15）

§六·五 解决的是「有没有数字」。这一节解决另外三件事：**我们叫的名字对不对**、**权威给的指标怎么算**、**因此哪几行放错了层**。

### 6.6.1 三个名字我们对不上（先改名，再谈阈值）

| 我们的叫法 | 权威里的叫法 | 权威定义 | 结论 |
|---|---|---|---|
| 蝶形（`quad.bowtie`） | **扭面 / 自交四边**（warped / self-crossing quad） | 权威里的 **bowtie vertex 是「非流形顶点」**——两个面扇共用同一顶点、umbrella 断裂（多 chain / 多 cycle）；manifold 的定义是「任何顶点不邻接超过两条边界边，任何边不被超过两个三角共用」（Autodesk Alias、mesh repairing 综述） | 我们判的是把四边形投影后**边相交**（`seg_hit(a,b,c,d) \| seg_hit(b,c,d,a)`），属**几何畸变**，与拓扑无关。应改名 `WARPED_QUAD`；而「真正的非流形顶点」我们**一行都没验**→ 已补 **L0-06（P1 硬，工具待接→UNVERIFIED）** |
| 翻转四边（`quad.flipped`） | **倒置元素**（inverted / fold-over，负 Jacobian） | FEM 事实标准：`min det J > 0` 是**硬要求**，倒置元素被归为 invalid，不叫「质量差」；Verdict 库的 acceptable 区间是给非退化元素用的 | 应留在 **P1 硬**（L2-02b 已拆），不该在 P2 里跟「软分级」混着 |
| 奇异点（valence≠4） | **extraordinary vertex** | 内部点 valence=4 才 regular，边界非角点 3、凸角 2、凹角 4；且 Gauss–Bonnet 要求 Σ(1−k/4)π = 2πχ——**奇异点数量是拓扑必然，不是缺陷** | 数量本身不能当分数。判据要三段：连片数（已有 `singular.max_cluster`）、位置（低曲率区/解剖位）、总数。现在的 `singular` 只当排序键还算合理，**不能当验收结论** |

### 6.6.2 有公式的指标：照抄比自造好

- **四边形质量（Verdict，FEM 事实标准）**：Scaled Jacobian 可接受区间 `[0.5, 1]`、Shape `[0.3, 1]`、Skew `[0, 0.5]`、Stretch `[0.25, 1]`；HyperMesh 口径：aspect ratio **很少应超 5:1**，Gauss 点 Jacobian ≥ 0.7 可接受。我们的 `area_ratio_p95` 本质是 stretch² 的代理——**应补 scaled Jacobian p1 ≥ 0.5 与 aspect p95 ≤ 5**，面积比退为旁证（§6.6.4 第 3 条）。
- **UV 畸变（四件套，均有公式）**：面积畸变 `d(f)=min(10, max(s, 1/s))`（s 为 UV 面积比归一化）；共形畸变 `K=σ1/σ2`（Jacobian 奇异值比）；角度畸变 `Q_ang=1−mean|cosθ|`；**texel spread = 面积加权 std(log2(texel density))，单位 octave**（与全局 UV 缩放无关，这才是「密度均不均」的正确度量）。我们现在 L3-02 只有岛数/重叠，这三条是缺的。
- **自交深度**：权威做法不是「最近点距离」，而是**穿透体积**——Global Intersection Analysis（截面环 → 两侧 flood fill → 较小侧为穿透侧 → 积分体积），或广义绕数判内外。我们的 per-pair 距离只能**排序**，不能自称「穿透深度」；要定量就得换成体积或绕数。
- **三角网格最小角**：CGAL 的保证下界 20.7°（R/l_min ≥ √2），只作量级参考——渲染资产不需要满足 FEM 形状界，别拿它当门槛。

### 6.6.3 三档深度线，锚在布料厚度上（回应 §八 待决 5）

Marvelous Designer 官方：Garment 的 **Add'l Thickness–Collision 默认 1.5 mm/侧（含布料 0.5 mm，总 3 mm）**，Avatar 的 **Skin Offset 默认 3 mm**；官方社区答复紧身件**最低留 0.5 mm**。据此：

| 档 | 值 | 含义 | 处置 |
|---|---|---|---|
| 接触线 | **1.5 mm** | 比布料碰撞厚度还浅，等价于「贴合时的正常层叠」 | 放过，计入 known_limits |
| 深穿线 | **5 mm** | ≈ 2× 布料厚度 + 余量，视觉上已可见 | 要修（本资产 88–172 处 >13 mm 归此档） |
| 结构线 | **20 mm** | 人体尺度级的穿模（手臂插进躯干） | 必堵，S3 不许出闸 |

**1% 对角线（13 mm）没有外部依据**，从「候选线」降为「只记录」——它是按网格尺度自造的，而网格尺度是生成器给的，会随版本漂。

### 6.6.4 因此必须改的六处（按代价排序）

1. **改名 + 补行**：`蝶形`→`扭面/自交四边`；新增 L0-06 非流形顶点（P1 硬，暂 `UNVERIFIED`）。只改文档和 JSON 键注释，不动读数文件。
2. **翻转升 P1 硬**：L2-02b；`s3gate` 里应给它一行 `INVERTED_FACE`，不再只在 topoflow 里报数。
3. **补两个真质量口径**：`topo_flow` 出 `scaled_jacobian_p1` 与 `aspect_p95`（阈值 0.5 / 5），`area_ratio_p95` 保留为旁证。
4. **SI_LAYER 三档落地**：按 6.6.3 写进 `si_split` 分档（`shallow <1.5 / deep ≥5 / structural ≥20`），13 mm 只进报告。
5. **UV 补三读数**：conformal `σ1/σ2`、area distortion、texel spread（octave）。`uv_peek` 已能取 UV 与 3D 面积，属可低成本接入。
6. **L5 直接吃官方证据**：Khronos **glTF-Validator** 的四级严重度（Error/Warning/Info/Hint）里，「权重未归一」是 Warning、「退化三角」是 Info——也就是说**官方不把它们当阻断**，我们的严格程度要自己声明；3D Commerce Asset Validator 的 ~30 项清单（文件大小 / 三角数 / 材质数 / **贴图密度 px·m⁻¹** / 变换 / 无硬边）是「验收矩阵」的行业先例，L5-01 应直接跑 `gltf_validator --format json` 当证据。

### 6.6.5 出处

- Autodesk Alias《Mesh Repair》：degenerate / manifold / oriented / self-intersecting 的定义，且拓扑三项「必须通过才能用其它网格工具」——<https://download.autodesk.com/us/alias/2013help/files/MeshMeshRepair.htm>
- 《Algorithms for mesh repairing…》：umbrella 与奇异（非流形）顶点/边的形式定义——<http://www.shturl.cc/4fe9bcddcaa7c076d9b039f8ff675f07>
- Blender 3D Print Toolbox：Solid（非流形/反向）、Degenerate、Distorted——<https://docs.blender.org/manual/fr/3.6/addons/mesh/3d_print_toolbox.html>
- Bommes 等《State of the Art in Quad Meshing》：regular/extraordinary valence 定义、quad 质量要素——<https://air.unimi.it/retrieve/dfa8b99e-f3b0-748b-e053-3a05fe0a3a96/2012-quad-meshing-STAR.pdf>
- metric-based quad meshing：奇异点曲率 `(1−k/4)π`、Gauss–Bonnet——<https://arxiv.org/html/1811.12604v1>
- 《Hex-Mesh Generation and Processing: a Survey》+ Verdict 表：Scaled Jacobian `[0.5,1]` 等 acceptable 区间、倒置=invalid——<https://iris.unica.it/retrieve/eaaae10f-ac6e-4842-9e07-d5a1b6b1e5da/hexmesh_survey.pdf>
- Altair HyperMesh：aspect ratio 5:1、Gauss 点 Jacobian ≥0.7——<https://2022.help.altair.com/2022.2/hwdesktop/hm/topics/pre_processing/meshing/element_quality_how_its_calculated_c.htm>
- CGAL 2D Mesh：最小角 20.7° 保证——<https://doc.cgal.org/latest/Mesh_2/index.html>
- SENC / Global Intersection Analysis：自交路径与**穿透体积**——<https://arxiv.org/pdf/2407.12479v1.pdf>
- 广义绕数（内外判定）——<https://libigl.github.io/tutorial/>
- Marvelous Designer《Adjust Collision Thickness》：1.5 mm/侧默认、Skin Offset 3 mm——<https://support.marvelousdesigner.com/hc/en-us/articles/47358430412441>
- Marvelous Designer 官方社区：紧身件最低 0.5 mm——<https://support.marvelousdesigner.com/hc/en-us/community/posts/48268912853529>
- UV 四件套公式（area/conformal/angular/texel spread）——<https://arxiv.org/html/2610.02507>
- Maxon Cinema 4D 贴图密度：一/三/俯视 10.24 / 5.12 / 2.56 px·cm⁻¹——<https://help.maxon.net/c4d/2025/en-us/Content/html/Texel_Density.html>
- VRChat 性能等级（面数/贴图内存/骨骼/材质槽）——<https://docs.vrczh.org/creators.vrchat.com/avatars/avatar-performance-ranking-system>
- Khronos glTF-Validator 规则与严重度——<https://raw.githubusercontent.com/KhronosGroup/glTF-Validator/HEAD/ISSUES.md>；流水线用法——<https://docs.vulkan.org/tutorial/latest/Advanced_glTF/Tooling_Production_Pipeline/03_validation.html>
- 3D Commerce Asset Validator（~30 项清单，含贴图密度 px·m⁻¹）——<http://www.shturl.cc/fcf381793d2664e5ccb60a660a7adb62>
- SSD 体积损失量级（90° 弯曲 ≈11%）——<https://hal.science/file/index/docid/319640/filename/RHC08-pg.pdf>

## 七、加新检测项的正门（防回潮）

- 先在本表领 ID 并填「层 / 优先级 / 硬度 / 责任阶段」，**再**决定是否写脚本。不领号直接落文件 = 越界（死路表 [`149`](149-agents_slim_2026-11-30.md)）。
- **生成端 AI 不得自定验收范围**：Tripo/混元能出什么，不决定我们验什么。AI 可以生成模型，也可以写检测工具，但不能决定哪些基础常识值得检查。
- 一条人体结构常识被提出时，先查表里有没有 ID；**没有 = 表缺项，补表不是补脚本**。
- 凡是"必须等绑骨才能测"的白模项目，一律 `SKIP` 并在资产 `说明.md` 记一行，不许静默略过。

## 八、待决

1. **S3 基准版**：v3 布线最优（quad 79.0%、蝶形 17、翻转 11、奇异 49），v4 拆分更干净（72 件），v2 最大件最低（34.1%）。按本表得先清 `L3-01/L3-03/L0-02` 才能谈选版。
2. **贴图补导路线**：Tripo 重导 GLB + 2K，还是 S4a→S5a 本地重贴。
3. **`--require-structure` 是否升为 S3 出口默认**：现为可选严格模式，因存量资产会被一夜判死；如升默认，需先给存量资产一份豁免清单。
4. **本表是否做进 `run.py` 新子命令**（如 `run.py matrix <asset>` 汇总四态），还是仅文档 + `s3gate` 现有行。
5. **`SELF_INTERSECT` 拆两行**（同件自卷 / 跨件层叠）与深度线的取值：2026-12-15 `si_split` 实测四版 73–77% 是跨件层叠、深度 p50 ≈1.1–1.3 mm，>1% 对角线（≈13 mm）的只有 88–172 处。单一 0 容忍把 4/4 全判死、失去区分力，拆行与阈值要人批（先例：ADR-013/014 阈值不批准就留 null）。2026-12-15 二轮查证后：1.5 mm / 5 mm / 20 mm 三档有布料厚度锚（见 §六·六），1% 对角线（13 mm）无外部依据，降为「只记录不定门」。
6. **审计洞排期**（§5.1 末，本轮已销账三条）：~~内含壳判据~~、~~重复壳独立行~~、~~`PART_SUSPECT` 拆两类~~ 已落地；~~自交退化构型~~ 经复核不是洞（共面构型本无穿透），已撤。剩下 `UV_ABSENT` 口径统一（最便宜，建议先做）、`JOINT_LOOPS` 改名或真去游走边环、两端全开放的体内夹墙无判据。

---

**详读指针**：`docs/001` 闸门手册 · `docs/002` §3.1 资产标准 · [`1007`](1007-目视判定执行规范.md) 目视执行规范 · `docs/704` §八 什么才回生成端 · `docs/149` 死路总表 · `.agents/skills/3d-asset-pipeline/references/s3-white-model-check.md` S3 出口硬闸 · `_rigcheck/s3gate.py` `structure_rows()`。