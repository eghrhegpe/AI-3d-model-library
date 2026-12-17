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


---

> **附卷（原 第二轮–第二十轮）**：标定与实现轮次（约 1,080 行，2026-12-14 起）已原样迁出至
> [`docs/_archive/ADR-014-PenGate-标定轮次附卷.md`](../_archive/ADR-014-PenGate-标定轮次附卷.md)；
> 节号不变；决策正文以本页「背景 / 选项 / 迁移策略 / 验收口径 / 标定启动条件 / 待决」为准。
