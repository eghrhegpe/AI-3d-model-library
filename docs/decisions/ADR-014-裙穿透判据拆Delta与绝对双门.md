# ADR-014 · PenGate 从「单一绝对阈值」改为「Δ + 绝对」双判据（gate_rev 2）

| 项 | 值 |
|---|---|
| 状态 | **已定**（2026-12-14 用户裁决：口径批准；阈值暂不批准，两条均显式 `null`） |
| 一句话 | 绝对穿透线同时混了「建模初始贴合」与「动画新增」，跨几何失效；拆成 Δ(peak−rest) 与绝对峰值两条，标定域升级为带证据指针与骨架指纹的结构体 |
| 影响 | `configs/skirt_pen_gate.json`、`skirt/skirt_thresholds.PenGate`、`baselines/skirt_pen_{miko,card2}.json`、`skirt_fix_verify` 的 frames_over 读数 |
| 类别 | 判据口径 |

## 背景

第二资产盘点（2026-12-14，`裙骨第二资产盘点与标定方案_2026-12-14.md`）实测两件同骨架资产：

| 读数 | miko card1 | miko card2 | 差异 |
|---|---|---|---|
| 静止态穿深（未驱动 f1） | 4.473 mm | **10.632 mm** | 2.38× |
| 摆腿峰值 | 23.525 mm@f26 | 17.972 mm@f34 | — |
| Δ = peak − rest | **19.052 mm** | **7.340 mm** | — |
| legacy 10mm 绝对线 | 峰值判红、静止通过 | **静止态就判红，60/60 帧全红** | — |

两件资产骨架签名完全相同（`RIG-geo|52|SKIRT-8x3|sha1:a9f53c38267f9391`），
差别只在几何（同一 tripo 卡片的两次生成：裙长 z −0.384 vs −0.5，身高 0.271 vs 0.263）。
**同一骨架体系下绝对线就失效了**，说明 10mm 是被 miko 一档几何夹出来的经验值，
跨资产前必须先分辨「初始贴合深度」与「动画新增穿透」——这两件事在旧口径里被加成一个数。

另有一条反直觉读数：card2 全段最小值出现在 f26（2.797mm），**不在** rest 帧。
所以 rest 只能取未驱动的 f1/f12，不能拿「全段最小值」当基准——否则 Δ 会虚高。

## 选项

| 选项 | 代价 |
|---|---|
| A. 继续用单一绝对值，按资产各配一个 10mm 变体 | 阈值数量随资产数线性膨胀；仍无法区分「衣服本来就贴着」与「动画把它推进去」 |
| B. 只用 Δ，废掉绝对线 | 静止态自带 30mm 严重穿模会被 Δ 豁免，等于把建模缺陷洗成通过 |
| **C. Δ(peak−rest) 主判 + 绝对峰值兜底 + 点数上限（采纳）** | 需要每资产独立 rest_ref；阈值不得不在两档读数之上重新标（现有数据夹不出来） |

C 的三条判据（`PenGate.judge()`）：

- **Δ 判据（主判，`max_delta_mm`）**：动画新增穿透是否显著恶化。逐资产用 `rest_ref_mm`，跨资产可比。
- **绝对峰值（兜底，`max_absolute_mm`）**：静止态就严重穿模必须被审，不豁免。
- **点数上限（`max_points`）**：区分「一处尖刺」与「整圈陷进去」，计数线随绝对阈值一起用。

阈值状态显式二值：`threshold_status = uncalibrated | calibrated`。
`uncalibrated` 时 `max_delta_mm` / `max_absolute_mm` 必须是字面 `null`，
`judge()` 只返回 `UNVERIFIED` —— **不许出现 PASS**，「没判成」不能长得像「没问题」。
`calibrated` 时两条阈值必须同时给数字，`null` 与状态矛盾直接抛 `ConfigError`。

## 迁移策略（v1 → v2）

1. **历史读数不漂**：v1 的 10mm 语义原样保留为 `legacy_single_point_mm`，
   `PenGate.max_mm` 作为 legacy 属性只给求解器 `THRESH` 与 `skirt_fix_verify.frames_over` 读。
   miko 的 4.473mm/12 点、峰值 23.525mm 读数因此不变；该值**不参与** `judge()` 的 overall。
2. **数字只存一处**：`calibrated_for` 的条目只存 `asset_id` + `evidence`（基线文件）+ `skeleton_signature` + `status`；
   rest/peak/Δ/文件指纹全部读自 evidence 文件，`load()` 交叉校验 asset_id、骨架签名、Δ 与读数一致性。
   同一读数存两处必然分叉，这一条是防分叉而不是省字段。
3. **缺键一律抛错**：`max_delta_mm` 缺键 ≠ `max_delta_mm: null`。前者是「没写」，后者是「写了但未标定」，
   `PEN_CONFIG_KEYS` 九键缺一即 `ConfigError`。
4. **标定域升级是硬失败**：v1 的字符串式 `calibrated_for` 在 v2 直接 `ConfigError`
   （字符串分不清骨架体系、也没有证据指针）。已确认的 v1 消费方只有 `skirt_fix_verify` 一处 + 求解器 `THRESH`，
   两者都走 `max_mm` legacy 属性，迁移无其它调用方要改（2026-12-14 `grep PEN_GATE` 全仓清点）。

## 验收口径

```
python3 _rigcheck/tests/test_skirt_gate.py          # §8 schema / 缺键 / 状态矛盾
python3 _rigcheck/tests/test_skirt_pen_baseline.py  # miko 指纹 + 23.525/4.473
python3 _rigcheck/tests/test_skirt_pen_card2.py     # card2 指纹 + 17.972/10.632 + UNVERIFIED
python3 _rigcheck/toollint.py && python3 _rigcheck/toollint.py --tier fast
```

判「迁移完成」看三条：① `PenGate.coverage()` 输出 `{assets:2, calibrated:1, skeletons:1}`；
② 两资产 `judge()["overall"]` 都是 `UNVERIFIED`；③ miko 峰值/静止读数一位不差。

## 标定启动条件与采样矩阵（2026-12-14 裁决）

阈值要标定，先得有一张**可标定的样本集**。裁决把"有可复现读数"和"有足够证据定义合格边界"分开：
现在 `UNVERIFIED` 是正确状态，不是工程没做完。

| 维度 | 最低要求 | 目的 |
|---|---|---|
| 几何资产 | 同骨架体系 **≥5 件**几何独立资产 | 避免阈值只适配 miko 一类裙型 |
| 姿势强度 | **4 档**：rest(0°) / mild(20°) / medium(35°) / severe(50°) | 覆盖轻微到极端变形 |
| 左右方向 | **双侧**（`DEF-thigh.L` / `.R`） | 排除单侧骨骼、权重不对称 |
| 静止参考 | 只取**声明过的未驱动帧** | 区分原始贴合与动画新增 |
| 每件资产 | 完整 60 帧曲线 + 峰值帧 + 持续段 | 峰值、发生帧、点数都要留证 |

角度是**采样设计**，不是合格阈值。髋屈之外的侧抬腿、髋旋转等运动方向必须作为独立姿势类别记录，
不许折算成同一个角度（当前只覆盖 `hip_flexion`，其余在 `modalities.unverified` 里明写）。

**第二阶段（人工标签）**：达到 5 件也不自动解锁阈值。每件资产先要有人工判断——
哪些穿插是建模阶段的设计贴合、哪些是动画新增、哪些可接受、哪些明确不可接受。
禁止只按读数分布取 P95 / 最大值 / 均值：那是**样本分布**，不是质量标准。
5 件是启动讨论的线，不是批准发布阈值的充分条件；没有明确的合格/不合格案例就继续积累。

**rest 基准的出身规则（f26 发现的规范化）**

- `rest_ref_mm` 只允许取自声明过的未驱动帧（当前 f1/f12，驱动角 0°）。
- f1/f12 作为重复测量互校；不一致必须**报告差异**，禁止静默挑较小值。
- 全段最小值（如 card2 的 2.797mm@f26）只保留为诊断字段，**禁止进入基准计算**。
- `peak_mm` 必须带帧号，不能只记最大值。
  证据结构新增 `reference` 块（`source=undriven_pose`、`frames`、`reads`、`consistency_tolerance_mm`、
  `all_frames_min_is_diagnostic_only`），`PenGate.load()` 校验：source 不对、声明缺、两帧不一致、
  rest 值与声明帧读数对不上——一律 `ConfigError`。

**落地产物**

- `configs/skirt_calib_matrix.json`：计划（5 件启动线、4 档、双侧、7 项观测、质量标签、reference 规则）。
- `skirt/skirt_calib_matrix.py`：编排器（纯 python），每格只调 `skirt/skirt_pose_frames.py`，
  不另写驱动、不产生阈值；`--dry-run` 可先看命令。
- `baselines/skirt_calib_matrix.json`：当前 2/5 件的实测矩阵（12 格）。状态 `insufficient_evidence`。
- `tests/test_skirt_calib_matrix.py`：计划自检 + 汇总口径 + 已落盘矩阵的形状校验。

**矩阵首轮就抓到的两个事实**（也是"双侧"不是凑数的证据）

| 资产 | 左向峰值 | 右向峰值 |
|---|---|---|
| miko card1 | 23.52@medium | 19.63@medium |
| miko card2 | 19.63@severe（左向全档最高） | **38.85@severe**（右向全档 38.6–40.1） |

card2 右向峰值是左向的 2 倍、Δ 28.2 vs 8.99。只采左侧会把 card2 判成"比 miko 温和"，
采了右侧立刻变成"同体系里最差的那件"——单侧采样会系统性漏掉一半证据。
另有一处非单调：miko mild(20°) 左向峰值 20.37@f53/99 点，高于 medium 的 23.52 前的 Δ 分布，
说明"角度越大越糟"不成立，峰值出现在回摆段。

## 待决

**候选阈值扫描（2026-12-14，两档读数，只作证据不作建议）**

| 尝试 | 结果 | 结论 |
|---|---|---|
| `max_delta_mm ∈ [8, 19]` | miko FAIL / card2 PASS | 「有区分力」，但等于用阈值宣布 miko 基线是缺陷——19.052 是已复现的钉子，不能当违规 |
| `max_delta_mm ≥ 20` | 两件都 PASS | 无区分力，退化成永远通过 |
| `max_absolute_mm ∈ [18, 23]` | miko FAIL / card2 PASS | 同样在给已有基线定罪 |
| `max_absolute_mm ≥ 24` | 两件都 PASS（rest 也都 OK） | 无区分力 |
| `max_absolute_mm < 10.632` | card2 静止态即 REST_FAIL | 把「裙本来就贴着腿」判成缺陷 |

两档读数只能说明「区间存在」，夹不出可信阈值：任何落在 7.34–19.05 之间的 Δ 阈值都会翻转其中一件。要定阈值至少需要更多资产与角度（或一个「设计意图贴合深度」的独立判据），这一条留给用户拍板。

1. **阈值谁定**：`max_delta_mm` / `max_absolute_mm` 现为 `null`。上表是现有数据的全部信息量，
   不足以支撑数字；需要用户裁决「再攒几个资产/几档角度才标定」。
2. **第二骨架体系**：常陆茉子（`SkirtF/B/L/R` 4 向×2 层 + mixamo 腿 + 单网格 `outfit`）有裙骨但
   现有对象级拆分不支持；是否开 `--skirts` + 单网格顶点组拆分，等 A 线稳定后由用户拍板。
3. **莲**：`rigcheck-assets/…-莲/` 只有 glb/obj + 贴图，未绑定，不作为当前标定对象。

## 第二轮：采样器四层化（2026-12-14，`_rigcheck@6c7f2ea`）

用户裁决：A1/A2 通过并保持、阈值继续 `null`、B 线冻结；只做 P0–P3 四件事，全部不改阈值。
本轮把采样器从「一个编排函数」拆成四层，并补上一条此前缺失的判据：**有可复现读数 ≠ 有足够证据定义合格边界**。

### P0 采样协议：family / protocol 两级

- `skirt/skirt_protocol.py`：`family_id` 是「尺子 + 骨架体系」（驱动脚本 sha256、帧范围/步长、
  测量实现版本、计数线、坐标系、骨架指纹）；`protocol_id` = family + 姿势参数
  （角度、驱动骨、对象/腿骨表）+ 资产网格指纹。
- 网格指纹**刻意不进 family**：否则 card1/card2 会被判成两个 family，五件资产永远拼不成一组。
  同 family 不同角度 = `SAME_FAMILY_DIFFERENT_POSE`，禁止拼成一条统计曲线。
- 基线（固定 45° 单腿）与矩阵（20/35/50° 双侧）因此是两个 protocol：基线 23.525@f26 与
  矩阵 medium 左向 23.52@f30 的差异由协议解释，不是测量漂移。
- 基线证据文件补 `protocol` 块（`_rigcheck@6c7f2ea`），目录审计发现全部 12 格同 family；
  `PenGate` 现在拒收缺 protocol 的读数（16 位 hex + 骨架指纹须与证据一致）。

### P1 资产独立性：指纹判重，不按名字/顶点数

- `skirt/skirt_asset_fingerprint.py`：Blender 侧算「排序坐标 + 面数 + 面积和 + 包围盒」哈希
  → `mesh_fingerprint`，同时输出 `file_sha256` / `skeleton_signature` / `source_geometry_id`。
- `skirt_calib_audit.classify_asset_independence` 六态：`INDEPENDENT` / `SAME_GEOMETRY`
  （同文件或同网格指纹）/ `SAME_DERIVATIVE`（声明同一 `source_geometry_id`）/
  `OTHER_SKELETON` / `UNKNOWN`（指纹缺失，须人判）/ `MISSING`。只有 INDEPENDENT 计入五件。
- 实测：card1 `2c880500…` / card2 `79fb8535…`，骨架签名同为 `RIG-geo|52|SKIRT-8x3|sha1:a9f53…`，
  两者 `source_geometry_id` 均 `null`（派生关系未声明）——判为独立，但这是"未声明"下的形式独立，
  要不要算真独立仍需人判。

### P2 采样器：rest 独立、曲线完整、深度与范围分维

- 每件资产一个 `reference_id`（`<asset>_rest_v1`），姿势格只引用它，不重复定义 rest。
- 单元字段：`rest_ref_mm` / `peak_mm` / `peak_frame` / `delta_mm` / `status=MEASURED` /
  `protocol_id` + `protocol`（含 family）/ `peak_point_count` / `max_point_count` +
  `max_point_count_frame` / `absolute_curve` / `delta_curve` / `point_curve`。
- 深度与范围是两个维度：card1 medium 左向峰值 23.52@f30 只有 17 点，但全段最大 106 点出现在 f54；
  card2 medium 右向峰值 38.85@f22 只 1 点，全段最大 43 点@f55。只存峰值帧点数会丢证据。
- 12 格重跑读数与首轮**完全一致**（Δ/峰值/帧号逐项相同），说明协议指纹可复现。

### P3 资格审计与标签（只诊断，不判合格）

- `skirt_calib_audit.assess_readiness` 输出四态：`INSUFFICIENT_EVIDENCE`（当前）→
  `READY_FOR_REVIEW`（覆盖+人工标签齐）→ `CALIBRATED`（阈值有证据）；已标定后出现新分布/协议变化
  → `REVIEW_REQUIRED`。
- 覆盖率按**资产**计，不按帧/格：12 格 ≠ 12 个样本。
- 两级标签：资产级 `quality_label` + 逐格 `{initial_fit, animation_result, review_status, reason}`；
  标签只能人给，`review_status` 非 `human_reviewed` 直接判缺。当前两件资产标签全空 →
  审计明确 `assets=2/5`、标签覆盖 0、状态 `INSUFFICIENT_EVIDENCE`。
- 左右不对称只出 `DIAGNOSTIC_ONLY`（card2 mild 右-左 = 26.423mm，medium 26.926，severe 19.220），
  不进 PenGate、不新增 asymmetry 阈值。

### 本轮仍未解决

1. 五件启动线还差 3 件；候选的莲（未绑定）/丛雨（0 裙骨）/茉子（另一骨架体系）都进不了本矩阵。
2. `source_geometry_id` 全 null：card1/card2 是否同源派生，需人工确认后才能算"真独立"。
3. 标签全空、动作方向只覆盖 `hip_flexion`（`hip_abduction / hip_rotation / combined_step`
   仍是 `unverified`）——标定前必须补齐或明确声明不覆盖。


## 第三轮：来源独立性与证据范围（2026-12-14，`_rigcheck@dc056fc` / `edf8b3e`）

裁决要点：P0 两级指纹、P2 深度/范围分离、P3 资格审计通过；**card1/card2 来源独立暂不确认**；
左右不对称仅诊断；阈值继续 `null`；B 线冻结。

### 几何不同 ≠ 来源独立

- `classify_asset_independence` 拆成 `(几何状态, 来源状态)`：
  `SAME_FILE` / `SAME_GEOMETRY` / `SAME_DERIVATIVE` / `OTHER_SKELETON` /
  `GEOMETRY_DISTINCT` / `PROVENANCE_UNKNOWN` / `INDEPENDENT`。
- 只有 `INDEPENDENT`（几何不同 + `provenance_status=human_verified` + 有 `provenance_evidence`）计入五件。
- `source_geometry_id=null` 直接判 `PROVENANCE_UNKNOWN`；禁止凭顶点/拓扑/时间/文件名推断来源独立。
- 当前 coverage 拆为 `assets_geometry_distinct=2`、`assets_sampled(来源核验)=0`、`assets_provenance_unknown=2`。

**来源核验记录**：`baselines/skirt_pen_provenance.json`

| 证据 | 结果 |
|---|---|
| card1.glb sha256 | `4707b1cc…`（1587248B） |
| card2.glb sha256 | `92cd6912…`（1603872B） |
| card3.glb sha256 | 与 card1 完全相同 → 命名重复不是来源证据 |
| blend 自定义属性 | 无 `source_geometry_id` / 生成任务 id（只有 `source_shell/bone/verts` 绑定中间量） |
| 目录生成记录 | 两件各自的生成任务记录不存在 |

结论 `PROVENANCE_UNKNOWN`；升级条件写进记录：生成任务 id / 原始工程指纹 / 人工来源说明三选一。

### 计数对象必须写进协议

`count_semantics` 进入 family：`n = 每件裙对象中穿深>10mm 的候选裙顶点数，按对象求和；
不跨对象去重，不是射线命中/面数/穿模事件数`。换计数对象/去重口径 = 换 family。
单元增 `max_depth{value_mm,frame,point_count}` 与 `max_extent{point_count,frame}`：
card1 medium 左 23.525@f30/17 点，但 max_extent 106 点@**f27**；card2 medium 右 38.846@f22/1 点，
max_extent 43 点@f55。

### 证据范围（scope）显式声明

`motion_families=[hip_flexion]`、`excluded_motion_families=[hip_abduction, hip_rotation,
combined_motion, walking_cycle]`；`calibration_evidence` 按运动类别独立记状态
（`hip_flexion=INSUFFICIENT_EVIDENCE`，其余 `NOT_SAMPLED`），不许合并统计。
本矩阵结论只适用于 RIG-geo/SKIRT-8x3 × hip_flexion。

### 标签机制

`review_status=pending` 是合法状态（空字段 + pending 不通过完整性校验）；
`human_reviewed` + 空字段判伪造审查；`initial_fit` / `animation_result` 两维分开。

### 资格闸

新增 `eligible_for_calibration(asset, matrix)`：几何证据、来源核验、完整协议（family 每一项 +
骨架 + 测量版本）、reference 有效、姿势覆盖、人工标签六项全真才 eligible。
当前两件全部 `provenance_verified=false`、`quality_review_complete=false`。


### 采样范围实测（2026-12-14，`_rigcheck@6a05c62`）

不能凭猜决定「要不要采外展/内旋」。新建 `skirt/skirt_hip_dof.py`：按 rest 骨架自定三轴
（左右髋连线=侧向、双腿 rest 方向均值=竖直、叉积=前方），把大腿向量相对 rest 的偏转拆成
屈曲/外展/内旋，逐 action 输出。实测三份 Tripo 动作 FBX：

| 片段 | 帧 | 屈曲峰值 | 外展峰值 | 内旋峰值 |
|---|---|---|---|---|
| 芳乃 afraid | 63 | 26.1° | 16.3° | 1.1° |
| 丛雨 angry_01 | 85 | **53.1°** | **27.7°** | 0.1° |
| 茉子 afraid | 63 | 34.3° | 14.9° | 1.3° |

结论（写入 `baselines/skirt_motion_usage.json` + 矩阵 `scope`）：

- `hip_flexion` 已覆盖 20/35/50°，峰值 53.1° 略高于 severe 档；
- `hip_abduction` 峰值 27.7°，与 mild/medium 屈曲同量级 → **必须补采样**，现有矩阵只有单骨铰链，测不到；
- `combined_motion`：同帧屈曲+外展同时出现，单骨铰链不能代替 → 必须补；
- `hip_rotation` ≤1.3°，暂列低优先（不断言永远不需要）；
- `walking_cycle`：手写 walk/idle 未纳入本次探针，仍 `UNASSESSED`。

矩阵 `calibration_evidence` 只多记 `priority` / `observed_max_deg` / `status`，不产生任何阈值。


## 第四轮复查：轴被标错了（2026-12-14，`_rigcheck@6306fef` / `59d30f1`）

### 错在哪

驱动件 `skirt/skirt_pose_frames.py` 的旋转轴一直取世界 `-Y`。角色髋连线是 **X** 轴、朝向 **+Y**，
绕 `-Y` 转 = **侧抬腿（外展）**。实测 20°：大腿向量从 `(0,0,-1)` 转到 `(0.342,0,-0.94)`，
屈曲分量 `0.0`、外展分量 `20.0`。

所以此前所有标成 `hip_flexion` 的 20/35/50 档、以及两份基线的 45° 单腿，**几何上全是外展**。
这不是测量漂移，是标签错；读数本身没错，可按原值保留。

### 修法

- `skirt/skirt_pose_frames.py` 增 `--axis world_y|lat|up`（旧行为=world_y，保持兼容）与
  `--axis2/--angle2`（组合，`q = q2 @ q1`）。轴进 `POSE_KEYS` → 换轴即换 `protocol_id`。
- 矩阵改为按 `motion_families` 采样，三类各自独立存、独立记状态：
  `hip_flexion(lat)`、`hip_abduction(world_y)`、`combined_motion(lat+world_y)`。
- 旧 12 格外展读数逐项复现（20.366 / 10.592 / 23.525 / 19.627 / 21.315 / 19.025），
  证据没被洗；`pose_frames` 默认行为不变。

### 36 格读数里最要紧的三条

| 事实 | 数值 |
|---|---|
| card2 屈曲 severe 右 | **89.067mm@f31 / 70 点**（旧单轴最高只见过 40.06） |
| card2 外展 severe 右 | 38.846mm@f19 / **1 点** |
| card2 组合 severe 右 | 22.634mm@f16 / 101 点 |

1. **单轴采样低估最坏情况一倍以上**：只采外展看到的极值是 40mm，真屈曲到 89mm。
2. **组合非加性**：屈曲 50° 单独 89mm，叠上外展 27° 反而降到 22.6mm。穿过与让开同时发生，
   所以「组合一定更差」「档位越极端越糟」两条都不成立。
3. **深度与范围反向**：card2 屈曲 severe 24 点/89mm，medium 65 点/27.8mm——角度加大是
   「点变深、面变窄」。单一 `max_points` 阈值覆盖不了两种形态。

### 极值定位（`baselines/skirt_pen_localization.json`）

| 情形 | 最深点位置 | 判断 |
|---|---|---|
| 屈曲 severe 右 89.07mm | `cloth_long`，髋下 **291mm** | 裙摆下段被小腿穿过，不是腰部贴合 → 动画驱动新增 |
| 屈曲 medium 右 27.83mm | 髋下 158mm | 同一区域，浅而宽 |
| 外展 severe 右 38.85mm | 髋下 162mm，1 个点 | 侧片被顶出孤立深点，机制不同 |

只写定位，不写 acceptable/unacceptable——标签仍须人给。

### 结论对阈值的影响

阈值仍全部 `null`。这轮把「一个角度阈值」的想法彻底否掉了：
穿透严重度取决于**运动类别 × 角度 **×** 作用部位**，三类运动的机制都不同
（前摆整段穿越 / 侧片孤立深点 / 组合互相让开），不存在单一数字同时管住三者。

---

## 第五轮：为什么这么深（结构原因，2026-12-14）

结论先写：**89mm 不是权重画坏，是裙子根本没跟着腿动。** 这轮只解释原因，不动阈值。

### 1. 裙骨链上没有任何驱动

`SKIRT-ROOT` + 8 列 × 3 层 = 25 根骨，绕裙等距 45°、列尖半径零散差（card1 0.137m / card2 0.159m），
父链 `DEF-pelvis.L → SKIRT-x-0 → -1 → -2`。**constraints 全空、`has_action=false`**；
驱动件只转 `DEF-thigh`，所以裙骨一动不动。

冻结实测（`--mode frozen`，50° 屈曲右腿）：大腿权重 < 0.05 的带 card1 4936 点 / card2 5354 点，
位移中位数 **0.00mm**、p95 **0.38 / 0.22mm**、最大 **3.68 / 1.48mm**。

> 腿摆 50°，88% 的裙摆纹丝不动。现行读数因此是**零跟随工况**的读数。

这套结构与业界同类方案（8 链 × 3 骨、绕裙一周、挂 hips 下）完全一致，其官方描述就是
「腿动裙子动 0mm，转髋才带得走」——「腿动裙不动」是结构的设计结果，不是绑坏。

### 2. 权重是「两成随腿、八成不动」的夹心

`cloth_long`：SKIRT **88.4 / 88.9%**、`DEF-thigh` **11.6 / 11.1%**、`DEF-shin` 0、hips 0，27 个组；
单侧大腿权重峰值只有 **0.151 / 0.152**——没有任何一根骨能主导整片裙子。

超阈点全部落在「21% 吃腿、79% 吃裙骨」的边界带上（card2 89.1mm→0.206；card1 22.3mm→0.215），
邻边拉伸 **0.99–1.01**（没有撕裂、没有爆炸）。**不是撕裂，是整片被腿带走两成、八成留在原地。**

行业侧的对应说法：照抄腿权重不是答案（百褶裙被拉到 62 倍）；独立壳体的衣物拿到与身体
略有差异的权重就会逐渐错位——两条都指向「夹心」而非「没权重」。

### 3. 8 列 × 45° 的列间缝，让腿整段塞得进去

半径 0.137–0.159m、8 列 → 每列覆盖 45°，列与列之间是可穿的缝。
同类物理方案的文档写得很直白：只靠碰撞时腿会从列与列之间钻过去，对策是
`Sync Bone`（把腿骨运动同步到裙骨）+ `Bone Subdivision`（列间插代理点）+ 距离约束。

### 4. 角度扫描：不是「越弯越深」，是「塞进去再扫过去」

card2 右腿固定角扫描（`--mode sweep`）：

| 角 | 20° | 30° | 37° | 40° | 43° | 46° | 50° |
|---|---|---|---|---|---|---|---|
| max mm | 13.89 | 31.08 | 30.43 | **93.74** | 92.29 | 84.29 | 51.85 |
| 点数 | 28 | 58 | 27 | 28 | 27 | 27 | 10 |

37→40° 之间跳 63.31mm，**换了一组顶点**（髋下 138mm → 311mm），并且在 40° 之后回落。
左腿同表是 18–22mm 全平；card1 是 6→20mm 单台阶后走平。

所以「档位角度越大越严重」不成立：深点会在腿扫过时退出，峰值出现在半程。

### 5. 左右差在腿，不在权重

权重两侧几乎镜像（6.0 / 5.6%、峰值 0.151 / 0.152），腿网格不镜像：
card2 右腿前后厚度 **210mm vs 164mm（+46mm）**、顶点 1308 vs 1209。
胖的那侧更容易塞进列间缝 → 右 93.7 / 左 20.7。仍只作 `DIAGNOSTIC_ONLY`，不进 PenGate。

### 6. 对协议的影响（要人裁决的两件事）

现行 36 格全部是 `follow_mode=static` 的读数。若资产最终接物理/腿跟随驱动，读数不可与这批直接比。
所以：

1. 这批裙摆**最终接不接**跟随驱动（PhysBones / KawaiiPhysics / 手 K）；
2. 若接，PenGate 量的是**绑定质量**还是**运行时形态**。

`follow_mode` 应当进协议指纹后再谈读数可比性；在裁决之前，两条阈值继续 `null`，
状态继续 `INSUFFICIENT_EVIDENCE`。证据落在 `baselines/skirt_pen_cause.json`，
算术自洽由 `tests/test_skirt_pen_cause.py`（16 项）钉住。

---

## 第六轮：SKIRT-FOLLOW-GATE-V1（裁决落地：接跟随驱动 + PenGate 双轨 + 协议先升级）

裁决原文三段：裙摆**接入**跟随驱动；PenGate 拆成 **BindingGate / RuntimePenGate**；`follow_mode`
必须先进协议指纹，两条阈值继续 `null`。本轮落地 P0 + P1，P2/P3 留待下一轮。

### P0 协议：工况身份进指纹（已落地）

`skirt_protocol` 升到 schema 2，`POSE_KEYS` 增 `follow_mode / follow_config_id / collision_mode /
driver_revision / baseline_class`：

| 约束 | 规则 | 理由 |
|---|---|---|
| static | `follow_config_id` 必须 `null`，`baseline_class=static_diagnostic` | 没驱动就没有配置，也不许冒充 runtime 基线 |
| 非 static | `follow_config_id` 必须 16 位参数指纹，`baseline_class=runtime` | 两套参数不同的配置不能共享协议身份 |
| v1 证据 | `build(schema=v1)` / `verify()` / `schema_of()` 保留 | 旧 36 格不重算、不升级，身份原样保留 |

`follow_config_id = sha256(canonical(驱动参数))[:16]`，参数里含 `revision`——**改实现也要换指纹**：
第一版驱动（侧向加权）出 id `597298181864b59e`，改成「按腿末端位移方向加权」后升 `bf-2`。

另加 `identity()` 强制身份块（裁决 §6 的 11 个字段 + `identity_id`），新基线一律带。

### P1 驱动：确定性 bone_follow 层（已落地）

`skirt/skirt_follow.py`：转完大腿后，把腿的旋转按下面三条分发到 8 列裙骨——

1. **方向权重** `w = clamp(col_dir · travel_dir, 0, 1)²`：`col_dir` 是该列径向（rest，髋点→该列末层），
   `travel_dir` 是该腿末端相对 rest 的位移方向。屈曲时正前列跟随、外展时侧列跟随，**不需要为不同动作换规则**。
2. **层增益** `(0.20, 0.35, 0.45)`，三层相加 = 1.0：腰头最硬、下摆最软，累计到末端正好等于腿角 × w。
3. **轴空间** 取世界系增量 `R = M_pose·M_rest⁻¹` 再变换回每根裙骨的局部系，不依赖骨朝向对齐。

确定性：无随机、无时间积分、无惯性/阻尼。所以它回答的是「基础跟随能消掉多少相对运动穿透」，
不回答「列间缝和动态接触怎么解」——这两件按裁决必须独立验证。

### 对照实验结果（static vs bone_follow，同 36 格）


| 资产 | 运动 | 档位 | 侧 | static mm | bone_follow mm | 降幅 | 点数 |
|---|---|---|---|---|---|---|---|
| card1 | hip_flexion | mild | left | 19.68 | **12.99** | +34.0% | 12→3 |
| card1 | hip_flexion | mild | right | 21.99 | **14.60** | +33.6% | 6→2 |
| card1 | hip_flexion | medium | left | 22.51 | **20.82** | +7.5% | 51→9 |
| card1 | hip_flexion | medium | right | 23.01 | **14.60** | +36.6% | 9→2 |
| card1 | hip_flexion | severe | left | 21.86 | **21.80** | +0.2% | 47→58 |
| card1 | hip_flexion | severe | right | 22.34 | **21.64** | +3.1% | 5→8 |
| card1 | hip_abduction | mild | left | 20.37 | **17.39** | +14.6% | 99→2 |
| card1 | hip_abduction | mild | right | 10.59 | **4.47** | +57.8% | 1→0 |
| card1 | hip_abduction | medium | left | 23.52 | **18.00** | +23.5% | 17→8 |
| card1 | hip_abduction | medium | right | 19.63 | **9.23** | +53.0% | 3→0 |
| card1 | hip_abduction | severe | left | 21.32 | **19.21** | +9.9% | 10→18 |
| card1 | hip_abduction | severe | right | 19.02 | **18.08** | +4.9% | 3→10 |
| card1 | combined_motion | mild | left | 19.24 | **18.68** | +2.9% | 13→13 |
| card1 | combined_motion | mild | right | 19.22 | **4.68** | +75.6% | 4→0 |
| card1 | combined_motion | medium | left | 21.96 | **23.34** | -6.3% | 43→17 |
| card1 | combined_motion | medium | right | 21.21 | **13.44** | +36.6% | 29→2 |
| card1 | combined_motion | severe | left | 22.61 | **23.83** | -5.4% | 34→33 |
| card1 | combined_motion | severe | right | 21.15 | **18.90** | +10.6% | 33→5 |
| card2 | hip_flexion | mild | left | 27.09 | **27.09** | +0.0% | 1→1 |
| card2 | hip_flexion | mild | right | 21.32 | **22.00** | -3.2% | 4→11 |
| card2 | hip_flexion | medium | left | 22.64 | **20.44** | +9.7% | 60→6 |
| card2 | hip_flexion | medium | right | 27.83 | **22.47** | +19.3% | 65→8 |
| card2 | hip_flexion | severe | left | 22.52 | **20.07** | +10.9% | 49→8 |
| card2 | hip_flexion | severe | right | 89.07 | **22.00** | +75.3% | 24→11 |
| card2 | hip_abduction | mild | left | 13.64 | **13.64** | +0.0% | 3→2 |
| card2 | hip_abduction | mild | right | 40.06 | **13.72** | +65.8% | 6→1 |
| card2 | hip_abduction | medium | left | 11.92 | **11.52** | +3.4% | 1→1 |
| card2 | hip_abduction | medium | right | 38.85 | **28.91** | +25.6% | 1→6 |
| card2 | hip_abduction | severe | left | 19.63 | **12.83** | +34.6% | 14→2 |
| card2 | hip_abduction | severe | right | 38.85 | **34.02** | +12.4% | 1→29 |
| card2 | combined_motion | mild | left | 21.04 | **21.04** | +0.0% | 11→11 |
| card2 | combined_motion | mild | right | 22.38 | **21.80** | +2.6% | 6→8 |
| card2 | combined_motion | medium | left | 22.79 | **21.29** | +6.6% | 43→10 |
| card2 | combined_motion | medium | right | 22.98 | **22.38** | +2.6% | 5→8 |
| card2 | combined_motion | severe | left | 24.61 | **24.61** | +0.0% | 8→8 |
| card2 | combined_motion | severe | right | 22.64 | **22.35** | +1.3% | 5→12 |

### 五条读数，一条要紧的结论

1. **89.07mm 掉到 22.00mm（−75.3%）**：card2 屈曲 severe 右，两个工况同角同侧同驱动。
   说明「腿穿过不动的片子」确实是极端案例的主因，P1 的判断被坐实。
2. **最坏值换家，不是消失**：接跟随之后全表最坏是 **card2 外展 severe 右 38.85→34.02（只降 12.4%）**，
   点数 1→29——深点被摊平成一片。外展是「侧列让开也不够」，属于结构问题。
3. **card1 有跟随推不动的地板**：18 格最坏只降 0.2–4.9%，全格最低仍 4.47mm。
   这部分与「跟不跟」无关，是静态间隙/腿粗——归 P2 与绑定本身，不能靠驱动层解决。
4. **有 3 格反而更深**：card1 组合 medium 左 −6.3%、组合 severe 左 −5.4%、card2 屈曲 mild 右 −3.2%。
   粗跟随会把裙摆推进腿里：驱动需要按运动类别分增益，或配碰撞兜底，不能当单调改善。
5. **中位降幅只有 9.9%**（最大 75.6%）：跟随不是万能钥匙，89mm 是「缺跟随」的极端样本，
   其余格子各有各的原因。

### 列间证据：残余在缝里，且聚到单列

同一角（43°，card2 屈曲右）两工况对照（`baselines/skirt_column_gap.json`）：

| 工况 | 超阈点数 | 落列上 | 中间带 | 落缝里（>16.875°） | 逐列分布 |
|---|---|---|---|---|---|
| static | 27 | 25.9% | 18.5% | **55.6%** | 分散在多列 |
| bone_follow | 32 | 9.4% | **71.9%** | 18.8% | **30/32 集中在 2 号列（正前 90°）** |

读法：static 时穿透是「整片从缝里穿过去」；跟随之后变成「正前一条带浅浅压住」。
**残余不再是全局深度问题，而是单列覆盖不足**——下一步该投列密度/代理点（P2），不是整圈碰撞。

### 这轮不做的（下一轮 P2/P3）

- P2 列间：Sync Bone / 列间代理点 / 逐列增益。依据是本轮的「30/32 集中正前单列 + 缝里占 55.6%」。
- P3 运行时：PhysBones / KawaiiPhysics 参数锁定后要重测；模拟必须固定初始状态、时间步长、
  预热帧与随机性，否则同姿态出不同结果，读数不可比。
- BindingGate 尚未实现：它会用现有 structure/frozen 探针（权重份额、驱动缺失、列几何、
  rest 间隙）出判定，与 RuntimePenGate 分开。**本轮没有把它做成门禁，不许当已交付。**

### 阈值

仍然 `null`。本轮只多了一条纪律：**RuntimePenGate 的边界必须按运动类别分开谈**——
外展残余 34mm 与屈曲残余 22mm 不是同一件事，一个数字管不了。

---

## 第七轮：P2a-1 归属审计 + 外展身份纠错 + BindingGate v1

裁决背景：上一轮把问题定位到「正前 2 号列」，但那条定位来自「离哪根列骨最近」。
按纪律，最近列骨只证明**测量点靠近该列**，不证明**该列覆盖不足**。本轮先做归属审计，
再谈 P2a-2 的单变量实验。

### 1. 归属审计（card2 屈曲 43° / bone_follow / 60 帧）

三套规则并列，结果不收敛：

| 规则 | 判到 2 号列 | 判到 1 号列 | 判到 0 号列 |
|---|---|---|---|
| R1 最近列骨（平面距离） | 30/32 | 1 | 1 |
| R3 方位扇区（45° 等分） | 30/32 | 1 | 1 |
| R2 主导裙骨权重 | 0 | **31/32** | 1 |

三规则一致只有 **2/32**；30 个点的模式是 `2|1|2`——几何与扇区在 2 号列，
权重却被 1 号列主导。这些点的方位集中在 **76.5–78.2°**（2 号列扇区是 67.5–112.5°），
权重拆分约 **0.47 : 0.32**。

结论改写：残余带不是「2 号列骨没覆盖到」，而是**几何扇区与权重场错位约 12–13°**的带：
网格位置上属于 2 号列，形变上主要被 1 号列驱动，于是朝腿的运动方向欠转。
这条比上一轮的说法更硬，也更可修（改权重梯度/列间距，不是加骨数量）。

补充读数：

- 深度分布 max **16.57** / P90 **13.49** / median **11.70** / min 10.02 mm（浅而广）。
- 持续性：f34–f52 连续 19 帧稳定 32 点，不是单帧闪烁；f16 起就有 2→11 点在长。
- 高度带：髋下 52–309mm（裙摆下段）。
- 列间距 **115.5mm** vs 受驱动腿 bbox 宽 **89mm** ⇒ 腿在几何上有条件从两列之间穿过。

### 2. 外展族的动作身份是错的

`world_y` 轴对两侧施加同一个世界旋转，但两侧解剖含义相反：

- 骨 `DEF-thigh.R` 头在 x=−0.031，绕 −Y 正转 → 腿末端 travel **+X** = 朝中线 = **内收**；
- 骨 `DEF-thigh.L` 头在 x=+0.031，同一旋转 → travel +X = 离中线 = **外展**。

所以 36 格表里的「外展 severe 右 34.02mm / 29 点」实际是**内收**工况。
新增 `--axis abduct`（右绕 +Y、左绕 −Y）后同 50° 定点读数：
右 **21.75mm**、左 **12.83mm**。旧 world_y 定点 50°：右 18.68mm / 36 点全在 0 号列、左 0.85mm / 0 点。

### 3. 顺带查出的绑定缺陷（B08 的由来）

摆 `DEF-thigh.R` 20°：`leg_R` 质心位移 (−6.0, +23.6, 0)mm，`leg_L` 位移 0；
摆 `DEF-thigh.L` 反之。而 `leg_R` 质心在 x=+0.048，`DEF-thigh.R` 头在 x=−0.031——
**每根 thigh 骨驱动的是几何另一侧的腿网格**，力臂偏 79mm。

朝向实测 +Y（趾尖 y∈[0.06,0.10]、头部 +Y 更凸）⇒ 解剖左 = −X ⇒ 网格命名与解剖一致，
**骨名侧是反的**。绕 X（屈曲）时偏移落在轴向，几乎无影响——这解释了「屈曲能收敛、
外展异常」为什么同时成立。结论：**侧映射修好之前，任何外展/内收族数字都不可引用。**

### 4. BindingGate v1 上线（四态，不含 mm）

`skirt/skirt_binding_gate.py`：`--probe` 采事实，`--report` 判四态（PASS/FAIL/SKIP/UNVERIFIED，
缺数据一律 UNVERIFIED，FAIL 压过 UNVERIFIED）。card2 判定：

| 规则 | 结果 | 证据 |
|---|---|---|
| B01 对象/骨架 | PASS | 11 个网格 + RIG-geo |
| B02 裙骨链 8×3 | PASS | root 父级 DEF-pelvis.L |
| B03 必需顶点组 | PASS | 裙骨 + 双 thigh 齐 |
| B04 权重有限非负 | PASS | 非有限 0 / 负 0 |
| B05 权重归一 | PASS | 48873 顶点，越界 0（±0.01） |
| B06 影响数 ≤4 | **FAIL** | cloth_long **4878 点**为 5–6 影响，最大 6 |
| B07 跟随身份 | PASS | bone_follow / 7fb0f07055166269 |
| B08 侧映射 | **FAIL** | leg_L、leg_R 均由对侧 thigh 驱动 |

B06 是 glTF/引擎默认 4 骨上限下的真缺陷，与穿透无关却必须先修——这正是双轨的价值。

### 5. P3 只留 schema

`configs/skirt_physics_lock.json` + `skirt/skirt_physics_lock.py`：必需声明块 + 参数指纹
（当前 `bcf0e4870751087c`），18 个 null 显式声明，`can_be_baseline=false`；
出现 `threshold`/`_mm` 字段即判非法。物理读数未采集，不与确定性跟随混族。

### 阈值与状态

两条阈值仍 `null`；总体仍 `INSUFFICIENT_EVIDENCE`。本轮新增两条不可引用项：
外展族全部读数（动作身份+侧映射双重污染）、以及「2 号列覆盖不足」这个措辞（已改写为错位带）。

---

## 第八轮：B08 侧映射修复 + B06 四影响裁剪 + BindingGate 全绿

裁决：先修身份，再谈穿透。修完 card2 从 `FAIL(B06,B08)` 变 `PASS(B01–B08)`。

### 1. 为什么换组而不是改骨名

blend 内 **0 个 action、0 个 constraint、0 个 driver** 引用骨名——技术上改名可行。但：

- 布片 `cloth_long` 的 thigh 权重本来落在**同名骨那一侧**（932.7 / 880.1，空间正确）；
- 四肢网格落在**对侧**（leg_R 的 thigh 权重 326，全部在 +X，而 `DEF-thigh.R` 在 −0.031）；
- 两套口径不同源，缺陷在四肢的组归属，不在骨名。

改骨名会把布片一起推翻，且历史上所有以骨名为键的读数会指向另一根骨。因此**保留骨名与层级，换四肢的组归属**，
并把「骨名侧 = 解剖侧的反面」写成约定（朝向 +Y ⇒ 解剖左 = −X；骨 `DEF-thigh.L` 在 +0.031）。

### 2. 侧映射修复结果

`skirt/skirt_side_fix.py`：数据驱动（对侧质量 > 同侧 × 2 才换），中线骨（|x|<15mm 的 shoulder/pelvis/breast 全在 x=0）与
包裹件显式跳过。

- 交换 **20 处**，覆盖 8 个肢体网格；
- 清除跨侧残留：leg_L 2.83、leg_R 28.65（交换只能改主归属，小权重不会自己消失）；
- 修复后单侧件交叉质量 **全 0**；
- 单骨隔离：摆 `DEF-thigh.R` 20° → leg_L 动 5.36mm、leg_R **0.00mm**；摆 `.L` 反之（6.64 / 0.00）；
- `cloth_long` 交叉质量 657.01 判 **SKIP**：包裹件绕一圈，前后中线被两条腿同时驱动是结构不是缺陷。

### 3. B06 裁剪的代价（关键读数）

两策略都满足 ≤4、主导组 **0 变化**，但形变代价差一倍：

| 策略 | cloth_long 最大位移差 | p99 | 移除权重和 | thigh 质量保留 |
|---|---|---|---|---|
| naive（只按权重取前四） | **9.961mm** | 5.897 | 97.58 | 94.9% |
| protect_thigh（thigh 受保护） | **5.981mm** | 2.507 | 620.54 | 103.2% |

采用 `protect_thigh`。但仍要记住：**裁剪只解决导出/运行时兼容性，穿透读数必须在裁剪后的新身份上重测。**

### 4. 复验

`card2_chain_skirt_sided_trim4_protect_thigh.blend`（sha256 `7fabec75…`）：B01–B08 全 PASS，
最大影响数 4、超限 0、跨侧驱动 0，cloth thigh 质量 962.8 / 908.7（未塌）。

### 5. 身份变更

- 骨架签名 **未变**（骨名未改）；
- 权重身份**已变**（组归属交换 + 交叉清除 + 4 影响裁剪）；
- 后果：36 格旧读数属旧权重身份，只作历史；新读数必须在新身份上重跑。
- 阈值仍 `null`，状态仍 `INSUFFICIENT_EVIDENCE`。

## 2026-12-14 第九轮：把绑定变更做成可审计、可逆、身份可冻结

第八轮的修复只证明了「改完能过门」，没证明「改这件事本身可复现、可回退、指标无语义歧义」。第九轮补的是这三件基础能力，不扩修复策略。

### 1. 侧别四态 + 中线硬隔离

`BoneSide = LEFT / RIGHT / MIDLINE / UNKNOWN`。`MIDLINE` 与 `UNKNOWN` **不得**进入自动交换。
中线骨按 x≈0 判定共 6 根（`DEF-shoulder/.pelvis/.breast` 各 `.L/.R`），全部进 `midline_excluded`。
判侧改为**按网格质心**（旧版逐顶点判侧会把腿内侧顶点误判为跨侧，产生 47.8 的假阳性）。

包裹件 `cloth_long` 质心 x=0.0145（落在中线带），其 thigh 权重两侧都有（合计 962.8 / 908.7）。
这类件不判侧、不交换，显式记 `skip_reason = WRAPPED_GARMENT_MULTI_SIDE_DRIVE` 并附 `sided_mass`。
**SKIP 必须有原因码，不能因为「数值太大」静默跳过。**

### 2. 可逆性审计

快照 → 正向交换 → 逆交换 → 逐顶点逐组比较：48873 条比对、mismatch 0、max_abs_diff 0.0、正向实际改动 43322 条。
这一条同时暴露了两个真 bug：可逆性测试后忘记重新施加交换（等于在验证原样资产）；`drop_cross` 只做一遍会留下残余。现改为**按组侧整组清除 + 两遍执行**。

### 3. thigh 指标拆三份，不再用一个 `retention` 表达两件事

| 指标 | protect_thigh | naive |
|---|---|---|
| `thigh_weight_raw_before` | 1812.83 | 1812.83 |
| `thigh_weight_raw_after` | 1812.83 | 1715.39 |
| `thigh_weight_normalized_after` | 1871.52 | 1720.65 |
| `thigh_mass_retention_raw` | 1.0000 | 0.9463 |
| `delta_normalized` | +58.69 | +5.26 |

第八轮那个 **103.2%** 因此有了确定解释：分母是原始 thigh 权重、分子是归一化后的占比，两者不同集合不可直接相除。`raw_after/raw_before` 才是「保留率」。

统计器本身也有单测（0.4+0.6 必须累计成 1.0，而不是最后一个顶点的 0.6；另覆盖空网格、零权重、前缀互斥、多网格累计）——累计 bug 之前是靠业务断言间接撞出来的，不该这样。

### 4. 三身份分离与 `binding_revision`

| 身份 | 内容 | 本轮 |
|---|---|---|
| skeleton | 52 骨、层级、签名 `4a3ba07337112d04` | 未变 |
| geometry | 11 网格、48873 顶点、`f3616e21144478e5` | 未变 |
| weight | 逐顶点组权重 `b6edf8e68904a00f` → `65960b9435ac2fcc` | **已变** |

合成 `binding_revision`：`2309323c2313f9fc` → **`6e782c6305cca391`**，并进工况身份块，使审计能直接回答「这个读数用的是哪一版绑定」。`skirt_identity_lock_v3.json` 钉住 asset sha256 + 三项身份 + `driver_revision=bf-2` + `follow_config_id`；`--check` 不符即非零退出，禁止静默继续。

**骨架签名未变 ≠ 旧测量协议仍兼容。** 权重变了，姿态响应、bone_follow 输入、裙片局部变形、穿透深度与点数全变；旧 36 格只能当历史证据。

### 5. 第九轮复验

新资产 `card2_v3_trim4_protect_thigh.blend`（sha256 `6640e828…`，与第八轮 PASS 资产字节一致，说明流程确定）：
B01–B08 全 PASS、`max_influences=4`、超限 0、跨侧 0、单骨隔离 `DEF-thigh.R` → `leg_L` 5.33mm / `leg_R` 0.00mm。
裁剪形变差：abduct50 5.981 / flex43 5.157 / flex43_L 4.786mm（naive 9.961 / 8.463 / 7.475）。

### 6. 仍然 `null`

两条裙摆阈值继续 `null`，`calibration_status = INSUFFICIENT_EVIDENCE`。card2 的 B01–B08 全 PASS 只是绑定规则通过，不等于 PenGate 通过，更不等于裙骨系统 VALIDATED。

## 2026-12-14 第十轮 P0–P3：先证明「量的是同一件东西」

核心要求改了口径：不是让裙子更好看，而是先证明每个数字对应正确的骨、正确的腿、正确的运动身份。

### 1. P0 实验身份门禁（`--require-identity`）

`skirt/skirt_experiment_identity.py` 把 11 个字段列成硬前置：`asset_sha256 / skeleton_identity / geometry_identity / weight_identity / binding_revision / driver_revision / follow_config_id / collision_mode / baseline_class / protocol_id / family_id`。
缺字段 → `MISSING_IDENTITY`；为空 → `NULL_IDENTITY`；格式坏 → `BAD_IDENTITY_FORMAT`；值不符 → `IDENTITY_MISMATCH`；static 却带配置指纹 → `INCOHERENT_CASE`；外展族用 `world_y` → `MOTION_IDENTITY_INVALID`。
**不做三件事**：不从旧 baseline 补字段、不用骨架签名替代权重身份、不改旧 lock 去迁就结果。

端到端两次真实拒绝（不是单测造出来的）：

| 场景 | 结果 |
|---|---|
| 拿未修复资产跑 v3 锁 | 18 格全 `IDENTITY_MISMATCH: asset_sha256`（`8d969a65…` ≠ `6640e828…`），实验 `IDENTITY_REJECTED`，退出码 3 |
| 36 格里仍留 `world_y` 外展格 | `MOTION_IDENTITY_INVALID: motion_axis` 直接拒，整轮不产出基线 |

证据：`baselines/skirt_follow_36_card2_v3_identity_rejected.json`。

### 2. P1 代理指标口径（模块落地，接线待定）

`skirt/skirt_proxy_metrics.py` 与既有几何度量 `skirt/skirt_metrics.py` 分开（一个吃 numpy 几何量、一个管采样对比口径，混一起两边语义都会变形）：

- Recall 分母 = 真值点数（TP+FN）；Precision 分母 = TP+FP；空分母返回 `None` 不返回 0；
- 跨角度匹配只用稳定身份 `mesh|topology|v:顶点|r:区域`（面内点用 `f:面|b:重心`，6 位）；
- 匹配不上记 UNMATCHED 不硬配；INVALID 不算 TRUE_MISS；汇总用合并分母不用比率平均。

26 项测试覆盖上述每一条。**尚未接到真实测量上**：现有测量只出逐顶点精确穿深，还没有「代理采样器」这个对象——先有代理才有 TP/FP 之分，凭空算一个 recall=1.00 只会重演上一轮被点名的假绿。

### 3. P2 旧工况逐条退场

`skirt/skirt_motion_validity.py` 只改单条工况、只写带注释副本：36 格中 24 条标 `MOTION_IDENTITY_INVALID`（12 条 `hip_abduction` = `MOTION_AXIS_SEMANTICS_CHANGED`，12 条 `combined_motion` = `INHERITED_AXIS_AND_SIDE_MAPPING_ERRORS`），12 条 `hip_flexion` 保持 VALID。原文件 sha 读前读后比对未变。

### 4. P3 card2 新身份 36 格

输入 `card2_v3_trim4_protect_thigh.blend`（`6640e828…`）、lock v3、外展族改 `abduct`、组合族 `lat + abduct`。18 格 × 2 工况全部 `status=OK`（身份逐格落地），`digest=0d9e5c9478c7bcbf`，**同参重跑 digest 完全一致**。

| 项 | 读数 |
|---|---|
| static 最坏 | `hip_flexion` severe 左 50°：**89.71mm / 26 点** |
| bone_follow 最坏 | `combined_motion` mild 右 20/10°：**48.42mm / 2 点** |
| 降幅 | min **−3.5%**、median **+4.6%**、max **+74.9%** |
| 外展族 | 左 41.75→18.87（−54.8%）等，六格全部下降 |

两条必须写下来的观察：
1. **6 格峰值一字未变**（全在右向）：`combined_motion` mild 右 48.42 点 14→2、`hip_flexion` mild 右 26.65 点 3→3。跟随确实生效（超阈点数变了），但最深处不在被驱动的列上——这正是 P1 要解决的「点身份」问题，不能再用峰值单指标讲效果。
2. 与 v1 的 75.3% / 22.00 不可比：权重身份与轴都变了，v1 只能当历史。

### 5. 状态

两条阈值继续 `null`，`calibration_status = INSUFFICIENT_EVIDENCE`。P4（0/4/8/12/14/16° 扫描）尚未开始；P5 的轴重采已在 36 格内完成，但 `combined_motion` 的分量证据（屈曲/外展/合成）还没单独落盘。

## 2026-12-15 第十一轮：ProxyCoverageEvaluator（几何查询式）

裁决把「代理采样器」定成**几何查询**，不是点集生成：对每个真实穿透点问一句「当前碰撞代理几何能不能检测到它」。
三个对象严格分开，互不生成：`GroundTruthSet` / `ProxyGeometry` / `Coverage`。

### 1. GroundTruthSet 的稳定身份 + 一个差点造就假绿的坑

`sample_id = mesh|topology|v:顶点号|r:区域`；区域按**静置姿态**解剖带固定（waist/hip/thigh/knee，髋=thigh head、膝=thigh tail、踝=shin tail），换姿势不改区域。

第一版脚本直接按目标角度摆骨再量，结果 frame 30 只出 12 点；实际那格是 26 点。原因是驱动曲线 `KEYS=[(1,0),(12,0),(34,A),(52,A),(60,0)]` 在 f30 还在爬坡（40.9° 而非 50°）。**同名姿态 ≠ 同一姿态**——改成按曲线插值后，26 点、峰值 89.709mm 与实验格逐位一致。这类错误不报错、只少点，最容易被当成"读数改善"。

### 2. ProxyGeometry：推导，而不是假装资产里有

本资产对象只有 `leg_L` / `leg_R`（各 7 组）与裙/肢体，**没有 pelvis-glute 碰撞网格**。
胶囊按「该网格上累计权重最大的 thigh/shin 组」反查驱动骨生成，半径取该组（权重>0.5 的顶点）到骨轴距离的 **P90**，provenance 写成 `DERIVED_P90_RADIAL_FROM_MESH:<mesh>:group=<bone>:n=<n>:rest_pose`。
实测：`thigh_leg_L` r=83.1mm（驱动骨 `DEF-thigh.R`）、`thigh_leg_R` r=88.8mm（`DEF-thigh.L`）、`shin_*` ≈51mm。
`pelvis_glute` 记 `GEOMETRY_ABSENT_IN_ASSET`——**不拿肢体胶囊顶替臀部覆盖**。

### 3. 覆盖结果（card2 v3，屈曲 f30，26 个真值点）

| 区域 | 点数 | 对应侧胶囊命中 | 另侧胶囊 | shin 胶囊 | pelvis_glute |
|---|---|---|---|---|---|
| thigh | 20 | `thigh_leg_R` **9/20 = 0.45** | 0/20 | 0/20 | UNQUERYABLE 20 |
| knee | 5 | 0/5 | 0/5 | 0/5 | UNQUERYABLE 5 |
| hip | 1 | 1/1 | 1/1 | 0/1 | UNQUERYABLE 1 |

Precision **None**：没有独立负样本候选集，真值集合只含真穿透位置，FP 无从定义；代理体积/表面点数不是 Precision。

两条必须同时记住：
1. **knee 的 5 个点（最深 89.7mm）没有任何代理覆盖**——thigh 胶囊在膝盖处结束、shin 胶囊半径只有 51mm，这一段目前是覆盖空洞，不是"求解失败"。
2. 覆盖 ≠ 求解：胶囊查得到穿透点，不代表求解器推得出去。

### 4. 新发现的身份坑（未修）

`configs` 的 `directions` 是 `left → DEF-thigh.L`。而 `DEF-thigh.L` 在 x=+0.031，**解剖上是右侧**（B08 已查实骨名与解剖相反）。
也就是说 36 格里所有 `direction=left` 的格，解剖侧都是右；胶囊 id 是按网格命名的（`thigh_leg_L` = leg_L 网格 = 解剖左），所以覆盖表里"对应侧"看起来像跨到了另一边。
本轮**不改名**（改名会让旧证据全部失去对应关系），要求下一轮在协议里加 `anatomical_side` 字段并同时记 `direction_id`，两者都进身份块。

## 2026-12-15 第十二轮：解剖侧身份 + 负样本集合（P0/P1）

第十一轮证明工具能区分「代理没覆盖」和「代理不存在」；这一轮先把**侧别语义**修对，再定义 **Precision 的负样本空间**。
明确不做：不加 shin 半径、不加膝部胶囊、不拿肢体代理顶臀部、不把 hip 双命中当覆盖已验证、不启动阈值标定。

### 1. 解剖侧身份：direction_id ≠ anatomical_side

静置姿态审计（frame 1、无驱动）实测：

| 对象 | x | 结论 |
|---|---|---|
| `DEF-thigh.L` | **+0.0308** | 解剖 **RIGHT** |
| `DEF-thigh.R` | −0.0308 | 解剖 **LEFT** |
| `leg_L` 网格 | −0.0479 | 解剖 LEFT |
| `leg_R` 网格 | +0.0481 | 解剖 RIGHT |
| `cloth_top` | +0.0028 | MIDLINE（不判左右） |

侧别表 revision `2e7df24d62fa022b`。协议规定：`direction_id` 只是实验标签；`anatomical_side` 来自静置几何 x 符号；两者都进身份块；`driver_bone` 与解剖侧交叉校验（不一致 `SIDE_DRIVER_CONFLICT`）；`UNKNOWN` 不得进正式身份块；**交换 anatomical_side 必须被拒**（`SIDE_IDENTITY_MISMATCH`，已有测试）。
历史 36 格不改名、不覆盖。

### 2. 负样本集合与 Precision

规则冻结在 `skirt_negative_set/1` 的 `rules` 段：裙表面顶点、`depth==0`、排除腿表面容差带（<15mm）、排除真值邻域（<20mm）、限定 scope 区域、全量确定性采样、按 `sample_id` 去重；`0<depth≤10mm` 的擦边点记 UNKNOWN 单独计数，**不并入负样本**。
实跑（屈曲 f30 同一姿态）：负样本 **26847**，擦边 UNKNOWN 51，表面容差排除 927，真值邻域排除 130。

Precision 语义按裁决表实现：有独立负样本才 `COMPUTED`；无负样本 `NO_NEGATIVE_SET`；负样本集为空 `EMPTY_NEGATIVE_SET`；schema 不合法 `INVALID_NEGATIVE_SET`；三种情况都返回 `None`，不伪造分母。

### 3. 结果：胶囊精度极低，这是设计问题不是求解失败

| 区域 | 代理 | Recall | Precision |
|---|---|---|---|
| thigh | `thigh_leg_R`（同侧） | 0.45 | **0.0227** |
| thigh | `thigh_leg_L` | 0.00 | 0.0000 |
| knee | 全部胶囊 | 0.00 | 0.00 / None |
| hip | `thigh_leg_R` / `thigh_leg_L` | 1.0 / 1.0 | 0.0044 / 0.0108 |

P90 半径（83–89mm）的胶囊把大片裙面顶点笼进体内，于是「顺带命中真相点」的代价是也命中了上万负样本。**Recall 0.45 不能单独引用**，它的精度只有 2.3%。按裁决本轮不调半径——先把这个结论钉住，下一轮再谈代理形状。

### 4. hip 双代理命中：几何重叠，不是侧别错

同侧/跨侧统计（驱动骨 `DEF-thigh.L` = 解剖 RIGHT）：26 个真值点中同侧命中 10、跨侧命中 **1**、两侧同时命中 **1**——跨侧那一个就是 hip 点 `cloth_long|…|v:14213|r:hip`，且它同时被同侧命中。
结论：这是两个胶囊在髋部空间重叠，不是系统性侧别映射错误。仍按要求单独报，不当覆盖能力。

### 5. 状态

`ProxyCoverageEvaluator` 定义落地并完成真实数据首轮验证；thigh/shin 覆盖有局部证据但存在明确空洞（knee 5 点零覆盖）；`pelvis_glute = UNQUERYABLE`；Precision 本轮首次可算（`COMPUTED`）但极低；PenGate 继续 `INSUFFICIENT_EVIDENCE`，两条阈值 `null`，整体不得越级 `VALIDATED`。

## 第十三轮：ProxyShapeAudit P0（只读）——审计推翻了被审计的对象

用户裁决：侧别修复 PASS、测量一致性 PASS、**代理形状 UNJUDGED**、膝部空洞 OPEN、**不批准任何形状/半径修改**、不批准启动阈值标定；要求先交付只读 `ProxyShapeAudit P0`（miss / radius / negative 三块 + digest 拆分）。

### 1. 交付了什么

三个只读脚本，`readonly: true`、`candidate_radius_mm` 全程 `null`：

- `skirt/skirt_proxy_radius_audit.py`：逐代理用同一批「权重归属顶点」到骨轴重算径向距离分布（P50/P75/P90/P95/max/n），与冻结基线半径并排。
- `skirt/skirt_proxy_audit.py`：合成 miss_audit（未覆盖点到各胶囊轴线/端点/表面距离、最近代理、代理侧别）+ radius 透传 + negative_audit（负样本区域分布、FP 按区域×代理计数）。
- `skirt/skirt_miss_leg_probe.py`：逐腿本体诊断（体内深度 vs 最近表面距离）+ 可选 posed-capsule 对照。

产物落 `baselines/`：`skirt_proxy_radius_audit_card2.json`、`skirt_proxy_shape_audit_card2_flex50L_f30.json`、`skirt_miss_leg_probe_card2_flex50L_f30.json`。

### 2. 三块证据的读数

| 块 | 读数 | 结论 |
| --- | --- | --- |
| radius | `thigh_leg_L` base 83.1 / p50 **43.0** / p90 83.1 / max 98.5（n=291）；`thigh_leg_R` base 88.8 / p50 **46.3** / p90 88.8 / max 99.0（n=251）；`shin_*` base 51.5/50.9，p50 36.1/34.0 | 单峰胶囊拟合不了腿：p50 与 p90 差近 2 倍，P90 由髋部宽顶点决定，不是「腿有多粗」 |
| miss | 26 点未覆盖 16（knee 5 + thigh 11）；knee 点离 shin **表面** 79.65–93.53 mm、离轴线 130.58 mm | 膝部空洞不是「差一点」，是差一整段 |
| negative | waist 18704 / knee 4019 / thigh 2652 / hip 1472；FP 由两枚 thigh 胶囊主导 | 分母 69.7% 落在腰部，Precision 2.3% 主要反映负样本空间，不是形状 |

### 3. 决定性发现：胶囊不随姿态走，Recall/Precision 都是在错误测量身份下算的

逐腿诊断暴露两件事：

1. 所有未覆盖点 `inside_depth_mm == surface_dist_mm`（如 89.71 == 89.71），且全在 `leg_R` 体内、离 `leg_L` 表面 110–158 mm ⇒ 点的归属没有争议，确实在右腿里。
2. 用同一批点对**按当前姿态驱动骨重算端点**的胶囊再查一次：`v:6611`（10.19 mm 在 `leg_R` 内）对静置胶囊 MISS +36 mm，对 posed 胶囊 **HIT −50.27 mm**（`shin_leg_R` 也 −6.78 mm）。

即：`skirt_proxy_spec` 里的胶囊端点是**静置姿态世界坐标**，求解/查询时从未按帧重算。腿弯到 41°，胶囊还站在原地。

所以 `thigh recall 0.45`、`precision 0.0227` 是「静置胶囊 vs 弯曲腿」的读数，**不能作为形状证据**，也不能作为「胶囊太粗/太细」的依据。knee 5 点在 posed 后仍在 43–55 mm 外，这一部分才可能是真实形状缺口——但在测量身份修好之前，两者无法分离。

### 4. 状态

- 侧别身份：`PASS`（`2e7df24d62fa022b`，36 格差 0）
- digest：已拆 `measurement_digest` / `identity_digest`。v3 `327afb5e4e2fd437`/`65acec4eb6b0b849`、v4 `327afb5e4e2fd437`/`c30ad451bc0ad746`——数值不变、身份必变，一个 digest 不再兼证两件事。
- 代理形状：`UNJUDGED`；膝部空洞：`OPEN`；Precision：**口径作废待重算**；`pelvis_glute`：`UNQUERYABLE`；PenGate：`INSUFFICIENT_EVIDENCE`，两条阈值 `null`。
- 禁止：加 shin 半径、加膝部胶囊、肢体代理顶臀部、把 hip 双命中当覆盖已验证、启动阈值标定。

## 第十四轮：姿态身份修复（P0）+ 膝部候选研究（P1，RESEARCH ONLY）

裁决：批准修正胶囊姿态身份、不批准立即补膝部代理；P0 与 P1 严格隔离；旧 0.45 / 2.3% 标 `INVALID_POSE_MISMATCH`。

### 1. P0：胶囊端点改为当前帧求值结果

`skirt/skirt_proxy_pose_capsules.py` 直接读**求值后的** `pose_bone.head/tail`（armature space）经 `matrix_world` 变换，不旋转静置端点、不手叠父级；半径冻结（`RADIUS_CHANGED` 硬拒）。`skirt/skirt_proxy_remeasure.py` 对 truth 与 posed spec 做四字段比对（frame / bone / angle / axis），任一不符抛 `POSE_IDENTITY_MISMATCH`，不做近似匹配。

端点位移证明修复确实改变了比较前提：驱动腿 `thigh_leg_R` tail +132.8 mm、`shin_leg_R` +265.6 mm；未驱动腿 0.0 mm。

### 2. 重算读数（26 真值点、f30、40.909°）

| 项 | 静置胶囊（旧） | posed 胶囊（新） |
| --- | --- | --- |
| thigh / `thigh_leg_R` | 0.45 | **1.00** |
| thigh / `shin_leg_R` | 0.00 | **0.55** |
| knee 全部 | 0.00 | 0.00 |
| hip / `thigh_leg_R` | 1.00 | 1.00 |
| 未覆盖点 | 16（knee 5 + thigh 11） | **5（仅 knee）** |

即：thigh 的 11 个「未覆盖」全部是姿态错位造成的假 MISS，不是形状缺口。旧数字失效，新数字是形状证据的第一版。

### 3. Precision 不再用混合分母

`scoped_precision`：thigh 代理只对 `{hip, thigh}` 负样本算，shin 只对 `{thigh, knee}`；waist 命中单列 `waist_hits_outside_scope`，明确「不属于肢体代理精度」。读数 `thigh_leg_R 0.0169`、`shin_leg_R 0.0692`、`thigh_leg_L 0.0035`、`shin_leg_L None`（scope 内无负样本）。这仍是诊断值，不作为形状质量结论。

### 4. P1：膝部候选盖不住，且代价明确

从当前帧膝带（±60 mm 顶点，n=316）沿**关节角平分线**（不是 PCA——薄片里 PCA 会挑出片内最长方向）构造候选：

| 候选 | 半径 | 膝 recall | 膝外新增 FP | 体积 |
| --- | --- | --- | --- | --- |
| C0 posed thigh/shin | — | 0/5 | — | 基线 18.41e6 mm³ |
| `knee_mesh_capsule_p90` | 99.4 mm | **0/5** | waist 0 / thigh **101** / hip 6 | +42.45% |
| `knee_mesh_capsule_p50`（诊断） | 44.8 mm | 0/5 | 0 / 0 / 0 | +6.12% |
| `knee_mesh_chain2` | 101.7 / 89.0 mm | 0/5 | 0 / **109** / 12 | +58.57% |

要盖住这 5 点需要 **r ≈ 119.95–124.32 mm**，是肢体管径 p50（44.8 mm）的 2.7 倍。P90 膝半径本身也被内侧顶点抬到 99.4 mm（p50 仅 44.8），与 thigh 的 83 vs 43 同型。

### 5. 结论与状态

膝部 5 点的「缺口」不能靠合法代理形状关闭：加了 99 mm 胶囊仍 0 覆盖却新增 101 个 thigh FP。这说明要质疑的是**真值语义**（这 5 点是深埋腿内 79–90 mm 的穿透点，是否应由「表面代理」负责检出），不是代理形状。

- 姿态身份修复：`DONE`；旧 0.45 / 2.3%：`INVALID_POSE_MISMATCH`（原文件不改写，登记在 `baselines/skirt_measurement_validity.json`）
- 代理形状：`UNJUDGED`；膝部候选：`RESEARCH_ONLY`，**不接入**
- `pelvis_glute`：`UNQUERYABLE`；PenGate：`INSUFFICIENT_EVIDENCE`，两条阈值 `null`

## 第十五轮：KneeTruthSemanticsAudit P0（真值语义双标签）

裁决：不能凭「深埋」把点从 Recall 分母剔除，也不能无条件按普通表面穿透点计入；拆成 `SURFACE_CROSSING` 与 `DEEP_INTERIOR` 两个**可同时成立**的独立属性；本轮只审计，不改几何、不改分母。

### 1. 先修的是审计口径，不是被审计对象

第一版审计自写了一套体内判定（原始网格最近面法线 + 6 轴投票），结论与真值冲突：最近面法线判「外」，parity 2/6，而真值 depth = 89.709 mm。原因查清后不辩自明：

- 真值 `core.depth` 用的是**髋平面切开的闭合体**（`core.closed_tree`）+ 三轴奇偶投票（≥2 轴奇数=在体内），返回值取最近距离；
- 审计若换一套实现，量到的就是另一个量——这不是「发现了矛盾」，是**审计自己不在同一测量身份上**。

修复：审计直接复用 `core.closed_tree` / `core.depth`。`depth_consistency.max_abs_delta = 0.001 mm`。并把「depth 恒等于最近距离」注明为**定义性质**，不当作几何证据（第一版差点把它读成「这 5 点其实在体外」）。

### 2. 双标签规则（显式，不依赖代理能不能覆盖）

| 标签 | True 的条件 | None 的条件 |
| --- | --- | --- |
| `surface_crossing` | 点邻域（80 mm）内裙布边跨越人体表面（符号翻转）≥1 条 | 邻域有边界边/非流形，查不到跨越边时不许断言「没有」 |
| `deep_interior` | `inside_depth_mm ≥ DEEP_MM`（声明 30 mm，不按读数分布拟合） | 深度缺失 |

两个标签互不排斥。`UNCLASSIFIED` 不进入任何已确认类别的分母；深埋点即使没有表面穿越证据也不会被删除。

### 3. 5 个膝部点的读数

| sample | 深度 | 跨越边 | 最近跨越 | 分类 |
| --- | --- | --- | --- | --- |
| `v:4881` | 89.71 | 48 | 37.36 mm | SURFACE_CROSSING+DEEP_INTERIOR |
| `v:4884` | 86.55 | 46 | 39.13 mm | 同上 |
| `v:4887` | 83.46 | 48 | 39.32 mm | 同上 |
| `v:4918` | 79.16 | 54 | 42.59 mm | 同上 |
| `v:4921` | 83.30 | 58 | 38.51 mm | 同上 |

侧别全为 RIGHT（与侧别表一致）；最近表面区拓扑 `CLEAN`；`UNCLASSIFIED = 0`。

### 4. 这否掉了「语义假缺口」的假设

上一轮我提出「膝部缺口可能是真值语义问题」。审计结果否掉了这个假设：5 点在**两个语义上都成立**——真实表面穿越事件就在 37–43 mm 内，深度 79–90 mm。所以膝部 0/5 是**真实的表面覆盖缺口**，不是定义假象。

同时保留了正确的能力边界：`recall_deep = UNSUPPORTED_CAPABILITY`（不记 0、不记 1），因为当前代理只声明表面覆盖能力。`recall_surface = 0.0`（分母 5）仍照旧计算，正式 Recall 口径未改。

### 5. 状态

`P0 posed capsule` DONE / 旧 Recall·Precision INVALIDATED / P1 膝部候选 RESEARCH_ONLY / 膝部 5 点语义 = **SURFACE_CROSSING+DEEP_INTERIOR（已分类，待人工冻结）** / 膝部几何 NOT_APPROVED / `pelvis_glute` UNQUERYABLE / PenGate `INSUFFICIENT_EVIDENCE`、阈值 `null` / 总体 `INSUFFICIENT_EVIDENCE`。

下一步的候选方向已从「胶囊形状参数」转向「代理类型」（表面穿越检测 ≠ 深埋检测），但在人工冻结分类前不动几何。

## 第十六轮：真值分类冻结 + ProxyCapabilityStudy P0（RESEARCH ONLY）

裁决：冻结 5 点双标签、确认膝部 0/5 为真实表面覆盖缺口、批准换代理类型研究、不批准生产接入。

### 1. 冻结的可审计性

协议值移入 `configs/skirt_truth_classification.json`（`status: FROZEN`），`skirt_truth_tags` 只从配置读 `DEEP_MM` / `MIN_EDGES`，代码里不再有字面常量——改阈值必须改配置并留下 revision。冻结分类落 `baselines/skirt_truth_classification_frozen_knee_v1.json`，`revision = 114ab84f25354c02`，5 点 `sample_id`、世界坐标、`inside_depth_mm` 与审计逐字一致。

标签互不推导已用测试钉住：`depth=85, edges=None` → `surface_crossing=None`（不因深埋推导穿越）；`depth=None, edges=5` → `deep_interior=None`（不因穿越推导深埋）。

### 2. 两个网格候选

都从当前帧实际人体网格膝带（±60 mm）裁出，独立几何/拓扑身份：

| 候选 | 顶点/面 | geometry_digest | topology_digest | 声明能力 |
| --- | --- | --- | --- | --- |
| `knee_band_patch` | 315 / 422 | `7bf66eeddb9c8129` | `20f03fe8e49191ec` | MESH_SURFACE_PROXIMITY |
| `knee_band_simplified`（8 mm 栅格） | 224 / 362 | `a422092dde530b2b` | `d8160e1723028a9f` | MESH_SURFACE_PROXIMITY |

两者都是**开放补片**，`closed: false`，不声明体积能力。

### 3. 评估读数（冻结真值 + 冻结负样本，tol=10 mm 声明值）

| 候选 | 膝部命中 | 逐点距补片 | 分区域 FP | 查询成本 |
| --- | --- | --- | --- | --- |
| `knee_band_patch` | **0/5** | 104.9 / 108.1 / 109.4 / 112.1 / 108.5 mm | waist 0 / thigh 0 / knee 0 / hip 0 | 0.196 ms/1k |
| `knee_band_simplified` | **0/5** | 107.5 / 109.5 / 107.9 / 108.2 / 108.3 mm | 全 0 | 0.152 ms/1k |

### 4. 这一轮真正学到的：不是「换代理类型」，是「真值采样点选错了层」

三个代理家族在膝部都是 0/5：胶囊（r 80–99 mm）、原始网格补片、简化网格补片。逐点距离还更远（105–112 mm）。能盖住这 5 点的只有「体积等于腿本体」的代理——而那等于把真值生成器本身当代理，属于能力错配，不是新代理类型。

原因不在代理：真值集是**逐顶点深埋点**（79–90 mm），而表面类代理回答的是「这里是否发生了表面穿越事件」。用深埋顶点去评分表面代理，任何表面几何都会被判 0/5；这不是发现，是指标投影错了层。

因此本轮**不**把「胶囊盖不住」升级为「需要新代理类型」。下一步该补的是**事件级真值**（穿越事件的位置/法线/深度），代理类型选择必须建立在事件级 Recall 上。

### 5. 状态

膝部真值分类 `FROZEN`；膝部表面覆盖缺口 `CONFIRMED`；膝部深埋能力 `UNSUPPORTED_CAPABILITY`；现有胶囊半径修改 `NOT_APPROVED`；新代理类型研究 `APPROVED — RESEARCH ONLY`；生产接入 `NOT_APPROVED`；`pelvis_glute` `UNQUERYABLE`；PenGate `INSUFFICIENT_EVIDENCE`、阈值 `null`；总体 `INSUFFICIENT_EVIDENCE`。

## 第十七轮：EventTruthAudit P0（事件级真值，只读）

用户修正的表述已采纳：冻结的五点分类不算被推翻，问题在于**分类结果与代理评估目标的空间锚点错配**——`sample_id` 是深埋顶点身份，代理评估要的是穿越事件的位置。

### 1. 事件提取（P0.1）

`skirt/skirt_event_truth.py`：裙布边两端相对人体闭合体符号相反时，用**边与人体三角面的真实交点**作事件位置（不投影顶点），记录 `body_face_id` / 重心坐标 / 表面法线 / `crossing_depth_mm` / 侧别区域；同处多次交点按 `EVENT_DEDUP_MM = 5` 确定性聚类；身份由 `skirt_event_identity.event_id(mesh, edge, body, face, pos)` 给出，可脱离 Blender 复算。

读数：**136 个真实交点 → 62 个事件**（去重后），`algorithm_revision = b060641e7c546583`，事件到人体表面距离最大 **2.1e-05 mm**。

### 2. 一致性验证（P0.2）抓到了一处真问题

| 检查 | 结果 |
| --- | --- |
| 事件落在人体表面 | 通过（≤2.1e-05 mm） |
| 交点两侧符号变化 | 通过（构造即满足） |
| 可追溯到深埋真值 | **失败**：5 个深埋点 80 mm 内 **0 个真实事件**，最近 132.58–134.06 mm |
| 重复运行同身份 | 通过（revision 由参数决定，`event_id` 纯函数） |
| 改半径不改事件 | 通过（提取不读 spec，有静态扫描测试） |

关键量：全场景 **2799 条符号翻转边只对应 136 个真实交点**（cloth_long 41186 边 / 2799 翻转 / 134 交点；cloth_top 32309 / 1035 / 0）。符号翻转是最近面法线在 medial axis 附近切换造成的，**不是穿越证据**。

v1 冻结件里的 `surface_crossing = true` 依据正是「80 mm 内符号翻转边 ≥1」，因此该标签的证据基础不成立。

### 3. 提案 v2（PROPOSED，未生效）

`baselines/skirt_truth_classification_knee_v2_proposed.json`，`revision = 82048f56f4c8adbd`，`supersedes = 114ab84f25354c02`：

- `surface_crossing`: `True → None`（证据不足，**不改成 False**）；
- `deep_interior`: 保持 `True`，坐标与身份一字未改；
- v1 保持 `FROZEN`，等人工批准后才替换。

### 4. 事件级三家族对照（P0.3，62 事件，tol = 10 mm 声明值）

| 家族 | 事件 recall | 漏检 | 分区 FP（waist/thigh/knee/hip） | precision |
| --- | --- | --- | --- | --- |
| posed 胶囊 | 62/62 = 1.00 | 0 | 1027 / 1224 / 355 / 686 | **0.0185** |
| `knee_band_patch` | 31/62 = 0.50 | 31 | 0 / 0 / 0 / 0 | 1.0 |
| `knee_band_simplified` | 32/62 = 0.516 | 30 | 0 / 0 / 0 / 0 | 1.0 |

容差敏感性（5/10/20 mm 命中数）：胶囊 62/62/62；原始补片 28/31/34；简化补片 29/32/35。原始距离全部保留，不挑最好看的容差当正式值。

解读边界：胶囊 recall 1.00 是靠把腿做成两个大圆柱换来的，代价是 3292 个负样本误命中；两个补片 recall ≈0.5 是**范围限制**（只在膝带存在），不能读成「表面检测能力只有一半」；补片 precision 1.0 也因为其邻域内本来就没有负样本。

### 5. 状态

五点双标签真值 `FROZEN`（v2 提案待批）；原始深埋顶点身份 `FROZEN`；两网格候选 `RESEARCH_ONLY`；对五个深埋顶点覆盖 0/5；**表面事件级 Recall = 已测（62 事件）**；Deep Recall `UNSUPPORTED_CAPABILITY`；Precision 不作代理质量结论；胶囊半径修改 `NOT_APPROVED`；新代理生产接入 `NOT_APPROVED`；`pelvis_glute` `UNQUERYABLE`；PenGate `INSUFFICIENT_EVIDENCE`、两条阈值 `null`。

## 第十八轮：EventTruthAudit P1（v2 冻结 + 事件资格 + 膝部有效事件 Recall）

裁决：批准 v2；事件级 Recall 有条件批准为正式口径（分母限于膝部符合资格的事件）；两项都不构成生产接入或 PenGate 依据。

### 1. v2 冻结（P1.1）

`baselines/skirt_truth_classification_knee_v2_frozen.json`，`status: FROZEN`，`revision = 82048f56f4c8adbd`，`supersedes = 114ab84f25354c02`。

- v1 文件 sha256 `4c8d271fada5c8f5…` 记入 `revision_record`，v1 标 `FROZEN_IMMUTABLE`，未原地改写；
- `change_class = EVIDENCE_SEMANTICS_REVISION`，显式声明「不是几何变化，不是深埋真值撤销」；
- `invalid_rule` 记录旧判据失效原因：medial-axis 法线切换产生符号翻转，不能作穿越证据（2799 翻转 / 136 交点）；
- 三态序列化写进文件：`null / false / true` 各表示「证据不足 / 已确认无穿越 / 已确认有穿越」，`None` 不折算成 `False`。

### 2. 事件资格（P1.2）

规则冻结在 `configs/skirt_event_eligibility.json`：`KNEE_BAND_ALONG_LIMB_AXIS`，膝带轴向偏移 ±60 mm，侧别按最近 posed 腿轴判定；`rule_revision = 9883132a038a4c5e`。规则只吃事件位置与姿态关节——签名里没有 spec/radius/hit，改半径或换代理都不影响分类。

62 事件：**ELIGIBLE 29 / OUT_OF_SCOPE 33 / UNCLASSIFIED 0**。分母与 `eligible_event_ids` 同时输出。

### 3. 膝部有效事件 Recall（P1.3）

| 家族 | 膝部 recall | 5/10/20 mm | 全场景（参考） | 分区 FP |
| --- | --- | --- | --- | --- |
| posed 胶囊 | 29/29 = 1.00 | 29 / 29 / 29 | 1.00 | 3292（1027/1224/355/686） |
| `knee_band_patch` | 29/29 = 1.00 | 28 / 29 / 29 | 0.50 | 0 |
| `knee_band_simplified` | 29/29 = 1.00 | 29 / 29 / 29 | 0.516 | 0 |

关键读法变了：先前「补片 0.5」全部是范围外的 33 个事件；**在膝带资格集合内，三家族都是 29/29**。也就是说膝部事件 Recall 在这个带内已经饱和，不具备区分代理优劣的能力。

真正区分只剩误覆盖：胶囊 3292 个负样本误命中，补片在其邻域 0。但补片邻域本就没有代表性负样本，所以 `precision = NOT_ESTABLISHED` 按裁决固定，不写数字。

### 4. 聚类与身份审计（P1.4）

- 136 真实交点 → 62 事件（`ratio 2.194`），**38 个 cluster 含多成员**，成员映射全量保留在 `member_event_ids`；
- 全部 62 个 `event_id` 用纯函数脱离 Blender 复算，`mismatch = 0`；
- 事件到人体表面最大距离 `2.1e-05 mm`；重心坐标 100% 有值；
- 压缩率不当正确性证明，这一条写进报告字段 `compression_is_not_correctness`。

### 5. 状态

v1 `FROZEN`（不可修改）/ v2 `FROZEN`；五点深埋真值 `FROZEN`；五点表面穿越标签 = `None`；事件提取 `RESEARCH_VALIDATED`；事件级 Recall `APPROVED_AS_METRIC`；**膝部有效事件 Recall 已测但饱和**；两网格候选 `RESEARCH_ONLY`；胶囊半径 `NOT_APPROVED`；Deep Recall `UNSUPPORTED_CAPABILITY`；Precision `NOT_ESTABLISHED`；`pelvis_glute` `UNQUERYABLE`；生产接入 `NOT_APPROVED`；PenGate `INSUFFICIENT_EVIDENCE`、阈值 `null`。

下一道门不再是几何，而是**负样本代表性**：没有可辩护的负样本范围，就没有能区分代理的指标。

## 第十九轮 NegativeSampleScopeAudit P0（2026-12-15）

P1 把膝部代理的正向能力测到了事件集合上限：三个家族在冻结资格集合内均 29/29，没有区分力。
本轮因此不再动 Recall，只回答一件事——**误覆盖的分母值不值得相信**。

### 旧负样本规则为什么作废

第十二轮的 `skirt/skirt_negatives.py` 用「距真值穿透点 < 20mm」排除邻域。这等于把 Recall 的测量容差
反过来定义真值，是循环论证；且它的 waist 分量占 18704/26847，是按区域内顶点密度自然堆积的结果，
不是代表性设计。

### 新规则（FROZEN，`configs/skirt_negative_scope.json`）

命题：在声明的评价空间与姿态下，该位置不属于应被代理命中的真实穿越事件，但仍是代理可能误覆盖的有效查询对象。

| 类别 | 判据 | 进分母 |
| --- | --- | --- |
| `CONFIRMED_POSITIVE` | `depth > 10mm` | 否 |
| `CONFIRMED_NEGATIVE` | `depth == 0` 且到人体表面 ≥ 5mm | 是 |
| `NEAR_SURFACE_UNCERTAIN` | `depth == 0` 且到人体表面 < 5mm | 否，单列 |
| `UNCLASSIFIED` | 距离不可用 | 否，单列 |

判据只用**人体系几何**：`depth` 与到腿闭树最近距离。既不读代理命中，也不读事件邻域，
所以规则与代理类型无关。20mm 栅格去重（每格留最小顶点号）与顶点关联面积两套口径对冲
「顶点密度当独立样本数」；权重方案（micro / macro 等权区域 / area）在跑任何代理之前写进配置。

读数（card2 v3、f30、50° 外展档）：原始 27981 顶点 → 确认负 27773、不确定 182、确认正 26；
20mm 去重后 **确认负 2819**、不确定 61、正 11；未分类率 0.0211。区域（去重级）：waist 1611、
knee 563、thigh 372、hip 273。

### 三家族同分母重放（tol=10mm，DIAGNOSTIC_ONLY）

| 家族 | 误命中 | 微平均 | 宏平均 | 面积加权 | 主要来源区域 |
| --- | --- | --- | --- | --- | --- |
| posed 胶囊 | 566/2819 | 0.2008 | 0.3407 | 0.2407 | hip 0.586、thigh 0.559 |
| `knee_band_patch` | 16/2819 | 0.00568 | 0.0105 | 0.00873 | thigh 0.0403、knee 0.0018 |
| `knee_band_simplified` | 21/2819 | 0.00745 | 0.0132 | 0.0110 | thigh 0.0457、knee 0.0071 |

三种统计口径给的排序一致：两枚 thigh 胶囊在 hip/thigh 区把体外 55%~59% 的点判成命中，这是
r=83.1/88.8mm 的几何后果，不是采样偏差。两补片量级低 25~35 倍，但它们只在膝带 ±60mm 声明覆盖
范围内有资格被这样评价，而且 `knee_band_simplified` 在 knee 区的 0.0071 高于 `patch` 的 0.0018
（8mm 量化把面推得更远，边界处更容易越界）。

结论仍不给代理排序：单资产、单姿态、单帧的负样本集合不能证明代表性，全部结果固定
`DIAGNOSTIC_ONLY`；Precision 维持 `NOT_ESTABLISHED`；PenGate 阈值维持 `null`。

### 已知局限

跨姿态只有 f30 一个 pose；负样本区域是裙面投影，不含腿后侧与膝窝这类裙布永远到不了的空域；
`hip` 区 273 个样本撑起宏平均里最大的一项，说明宏平均也被小样本区域放大。

## 第二十轮 ProxyReachabilityAudit P0（2026-12-15）

负样本规则已经独立于代理，但仍有一个未闭合的循环：如果「可达域」按当前帧裙面实际占据来定义，
代理漏掉的区域就会自动变成不可达，从评价里消失。本轮把两个概念拆开，并先冻结声明可达域。

### P0.1 声明可达域（`configs/skirt_reachability.json`，FROZEN，`42e65e9690ae0304`）

| 概念 | 定义 | 用途 |
| --- | --- | --- |
| `OBSERVED_OCCUPANCY` | 测量姿态（f30）裙面顶点体素 | 一致性自检，不用于定义可达 |
| `DECLARED_REACHABILITY` | 冻结包络（`lat`/`abduct` × `L`/`R` × 25°/50°，f34）扫掠体素并集 | 可达性判定 |
| 边界不确定圈 | 紧邻 concrete 的一圈 25mm 单元 | 标 `REACHABILITY_UNKNOWN`，不并入可达 |

实现要点：体素化必须走 `evaluated_depsgraph_get()`——armature 变形只体现在 evaluated mesh 上，
直接读 `ob.data.vertices` 会得到静置坐标（本轮第一次跑出 0 个单元就是这个错，已修）。

读数：concrete 2264 单元、ring 3562、观测 1832；观测在声明域外 0 个；留出姿态
（`DEF-thigh.R` / `abduct` / 35°/f34，不参与并集）覆盖率 **1.0000 PASS**。
第二个观测姿态（`DEF-thigh.R` / `abduct` / 50°/f30）在域外 **33/1827 = 1.8%**。

这 33 个单元是**帧差**：包络在 f34 采样，观测在 f30。它不是错误，但暴露了 P0.1 的一个缺口——
包络目前只声明角度、没声明帧，跨帧漂移落在了声明域之外。修法（下一 revision 提案，未实施）：
包络把 `frames` 也纳入身份，或把 ring 宽度按帧间位移开到 2 格。

### P0.2 负样本资格重分配

对上一轮 2819 个 `CONFIRMED_NEGATIVE` 逐点落格：

| 新资格 | 数量 | 进主分母 |
| --- | --- | --- |
| `REACHABLE_CONFIRMED_NEGATIVE` | 2817 | 是 |
| `REACHABILITY_UNKNOWN`（边界圈） | 2 | 否 |
| `UNREACHABLE` | 0 | 否 |
| `NEAR_SURFACE_UNCERTAIN`（沿用） | 61 | 否 |
| `CONFIRMED_POSITIVE`（沿用） | 11 | 否 |

分区（可达确认负）：waist 1611 / hip 273 / thigh 372 / knee 561；不可达全区域 0。
未分类率 0.0218。

### 这个结果的意义：瓶颈不在可达域

2817/2819 全部落在声明可达域内，几乎没有任何样本被重分类。原因是结构性的——这些负样本本身
就是**裙面顶点**，裙面顶点当然在裙面扫掠域里。所以可达域这道门虽然建起来了、也自检通过了，
但它并没有缩小分母，它证明的是另一件事：

> 当前负样本集合是**表面锚定的、单帧的**。它无法代表「裙面与人体之间那层体积空间」，
> 也无法代表裙面永远到不了的区域（腿后侧、膝窝）。误覆盖率的不可信来源不是可达性，
> 而是锚定方式与姿态覆盖。

这条结论改变了下一道门的方向：不是继续细化可达域，而是换负样本的空间锚定（体积采样）+ 跨姿态。

### 跨资产：NOT_RUN

card3 与 card1 字节相同（非独立资产）；card1 的驱动/姿态身份未单独冻结。把两者混入汇总会把
资产差异和驱动差异绑在一起，因此本轮显式记录 `NOT_RUN` 及恢复条件（≥2 件几何不同且各自姿态
身份冻结的资产），不做任何跨资产数字。

### 本轮不做的事

不重跑三家族误覆盖率——用户已明确本轮只交付分母定义。因此没有任何新的代理排序，Precision 维持
`NOT_ESTABLISHED`，代理不选、几何不动、生产不接、PenGate 阈值 `null`。
