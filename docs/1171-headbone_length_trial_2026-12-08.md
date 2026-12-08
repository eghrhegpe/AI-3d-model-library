# 1171 头骨长度试改：单骨变更，72 根零漂移

> 一句话：把 metarig 的 `spine.006` tail 从 z 0.833 延到 0.900（骨长 34.9 mm → 101.8 mm），重新 `rigify_generate` 后，73 根 DEF 骨的 **head 位置最大偏差 0.00 mm**，tail 只有 `DEF-spine.006` 变了 67.16 mm，其余 72 根全零。

## 1. 为什么要改

`head`（控骨）与 `DEF-spine.006` 完全同位同长（z 0.798–0.833），而头壳到 0.965。头骨只覆盖颈到下颌，头顶 13 cm 没有骨，自动权重只能按最近骨摊。这是"头转上半段跟、下半段不跟"的几何根源。

## 2. 试改结果（stageA 的 metarig，未覆盖源件）

| 指标 | 结果 |
|---|---|
| metarig `spine.006` 骨长 | 0.0349 → 0.1018（+67 mm） |
| DEF 骨 head 最大偏差 | **0.00 mm**，>0.5 mm 的 0 根 |
| DEF 骨 tail 偏差 | 只 `DEF-spine.006` = 67.16 mm，其余 72 根 0.00 |

结论：**头骨长度是单骨可控变更**，不会牵动其余骨架。

## 3. 但对现有 a3 的边际收益有限

a3 已经把 4,455 个头发顶点手工指到 `DEF-spine.006`，头顶不再依赖 heat。延头骨的价值主要在**后续新资产**：heat 重算时头顶顶点会正确落到头骨，而不是被摊给颈/肩。

## 4. 产物

- `stageA_headlong.blend`（`.work/unicorn_bind_4k_2026-12-07/`）：metarig 已延头骨，供将来重出用；**源件 `stageA.blend` 未改**。
- 建议（待拍板）：`_rigcheck/smart_metarig.py` 里把 `spine.006` 的 tail 默认取到头心（`neck + (head_tip-neck)*0.92`），而不是当前的 0.45。
  - 现算法：`spine.006 = neck + (head_tip-neck)*0.45 → head_tip`，所以骨长天生偏短。
- 未做：用新 metarig 重出 501 骨 rig 并重算全量 heat 权重（工程量大，需单独一轮）。
