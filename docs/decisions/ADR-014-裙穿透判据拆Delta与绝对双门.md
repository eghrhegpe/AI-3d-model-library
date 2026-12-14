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
