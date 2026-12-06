# S6 交付验收：数字 + 图，两样都过才算过

## 两段验收

1. **机器**：`status` 的 verdict 不是 `PASS` 就不算过；`PASS` 也分三种（见下）。
2. **人眼**：`shots` 出图，按 [docs/791](../../../../docs/791-shot_spec_2026-12-05.md) 六项逐条看。

## verdict 对照

| verdict | 含义 | 能不能交 |
|---|---|---|
| `PASS` | 拆件过 + 形变全绿 | 可以 |
| `PASS_WITH_LIMITS` | 有已登记限制 | 要逐条念限制 |
| `PASS_NO_DEFORM` | 没测形变 | 不许当绿，先测 |
| `DEFORM_FAIL_KNOWN` | 单骨姿态超线 | 不许直接交 |
| `SPLIT_BLOCKED` | 拆件未过 | 不许交 |
| `SPLIT_UNKNOWN` | 拆件没测 | 不许当绿 |
| `SPLIT_PARTIAL` | 旧 `split_audit` 口径的 PARTIAL | 不许交，重拆或登记限制 |
| `S3_PASS` / `S3_PASS_WITH_LIMITS` | 指针 <U2：只过白模闸，没绑 | 不算交付 |
| `NOT_DELIVERED` | 没 `asset.json`（素材件） | 不算资产 |

**素材件也会显示 `PASS_NO_DEFORM`**：`bind="-"` 的件有 `asset.json` 和 `status` 字段，
`_verdict` 走不到 `NOT_DELIVERED` 分支，于是没进绑定线的件被标成「已交付但没测形变」。
读首屏时先看 `bind` 列，`-` 的 `PASS_NO_DEFORM` 不是缺陷，是分类问题（docs/818 §三）。

## 拆件闸没接在交付链上（2026-12-06 实况）

`deliver` 的链是 `gate → deform → anim`，**不含 split**。所以：

- `splitgate` 跑出 `SPLIT_FAIL` 只在终端打一行，不落报告、不进 `asset.json`、不拦 `deliver`。
- 首屏的 `SPLIT_BLOCKED` 读的是 `_rigcheck/reports/split/<资产>.json`（`checks.split` 的备用源）。
  现存 4 份是 12-05 23:55 的旧读数（`tool_rev=2`），**没有任何命令会更新它们**。
- 实测：莲今天复跑 `splitgate` 仍是 `SPLIT_FAIL`（105 件 / 材质 2 / G3 G4 G5 三个 ERROR），
  但账上 `verdict` 写的是 `PASS_WITH_LIMITS` —— 闸门与账本两套结论。

自查：`python3 _rigcheck/run.py skillxref`。

## 识图六项（缺一不可）

1. 肢体数对（不许第三条腿、第二条手臂）
2. 没有脱体（镜像件、补件在运动时不浮出）
3. 没有穿模（手穿裙、腿穿裙、袖口穿臂）
4. 手形还像手（骨长没失控）
5. 脚掌压在同一平面
6. 长壳没被别处骨头拖走（双马尾、裙摆）

## 出图标准（摘要，全文见 791）

- rest 四视：正面 −Y / 侧面 +X / 45° / 背面 +Y，正交，`ortho_scale = 身高×1.15`，深灰底。
- 连拍：12 帧等距，侧面，260×430，拼 6×2。
- 骨管空间：rest 用 `data.bones`，pose 必须按 `pose_bone` 重建，禁止混用。

## 交付前检查表

- [ ] `splitgate` 通过（不是 `split` 读数）
- [ ] `cover --isolate` 各区间无 `n=0`
- [ ] `weights` LEAK <10%
- [ ] `deform_probe` 失败归零或已登记
- [ ] `walkgen` 落盘误差 ≤1mm
- [ ] 连拍六项全过
- [ ] `asset.json` 的 `known_limits` 与现状一致
- [ ] `status` 的 verdict 可解释

## 交付动作

- 重导 GLB / 出 VRM：见 `3d-asset-pipeline/references/s6-delivery.md` §重导与导出（`run.py glb_export` / `run.py vrm`）。
- 数字绿了但看不对 / 想知道哪根骨在拖：见 [troubleshoot](troubleshoot.md)。

## 不许做的事

- 不许用 `PASS_WITH_LIMITS` 当「通过」念，它只表示「缺陷已登记」。
- 不许只看数字不看图：本轮两次「数值全绿、图上三条腿/巨手」。
- 不许把「没有测」写成「通过」：`SPLIT_UNKNOWN`、`PASS_NO_DEFORM` 都是未测。
