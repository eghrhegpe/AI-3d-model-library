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
