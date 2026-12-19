# U2 前置：没有骨架时，从几何建骨

> 适用：`asset.json.files.gen_obj` 已定，但 blend **一个 Armature 都没有**（`run.py views` / `pose_render` 报 `NO_ARMATURE`）。
> U2a 的 `cover / solid / limbprobe` 全都假设「已经有一具骨架」，切件零骨架时没有命令可跑——这条路补那个空档。
> 2026-12-11 之前卡里没有这一行，实测后果：手搓骨链、绕开全部台账。

不适用：已有骨架只是摆错（走 `u2-bind-core`）；搬别人的骨架（走 `u2-bind-ladder`，B0–B9）。

## 现有工具（先查，别新建）

| 工具 | 干什么 | 何时用 |
|---|---|---|
| `rig_stub.py` | 凭空立整副骨：`biped` 19 骨 / `chain` n 段；关节全部由**网格自身**测量派生 | 默认先走这个（莲实测 11.6s 出结果） |
| `rig_build_tpose.py` | 分件基座 → 手臂骨位（按分件横向跨度认件，不靠命名） | 已拆件的基座 |
| `joints_from_skeleton.py` | **真值源**：从同源带骨件（Tripo FBX/GLB）反解关节，Kabsch 拟合 + yaw 探针 | 只要存在带骨件就先走它 |
| `rig_build_lian.py` | **[DEPRECATED 2026-12-11]** 与 `rig_from_obj` 重复，仅留作对照 | 不作入口 |
| `joint_prior.py` | 关节落点口径：肘 0.560 / 膝 0.499（按肢体内部比例，**不按 z 高度**），容差 ±0.10 | 任何要定关节的场合 |

历史教训别重推：[`docs/2026-12-09-uv_skeleton_script_and_weight_zone.md`](../../../../docs/_archive/2026-12-09-uv_skeleton_script_and_weight_zone.md)（五个坑 + PMX 比例先验）、
[`docs/1072`](../../../../docs/_archive/1199-绑定阶段共享脚本清单.md)（`.work` 消失后还能不能跑）；入场台账见
[`bind-studio/README.md`](../../../../bind-studio/README.md)。

## 一条硬前提：必须是真 T-pose

A-pose 下手臂与躯干互相遮挡，「顶点归手臂还是躯干」本身二义。**不是 T-pose 就回生成端重导**，
姿态换算出来的关节位没法验收（`core/pose.py` `TOL_T` = 15°），非 T 件按 U1 退生成端重导。

## 第 0 步：先找同源带骨件（真值优先，别用几何猜）

同一个角色如果还有 Tripo 出的带骨版（glb/fbx），关节就在里面——按 §二十.160 只认 JSON
（`animations[]` / `skins[]`），不看文件名里的 `_带动作` 三个字。

```
# 只读关节读数（纯 python，秒级）——判「网格侧兜底准不准」用这个
run.py raw glb_rig_probe -- <rig.glb>
# 要把骨架搬进 smart_metarig 流程时才用这个（输出 joints.json，带 yaw 探针）
run.py raw joints_from_skeleton -- --obj <mesh.obj> --fbx <rig.glb> --out <joints.json> [--yawprobe]
```

两者读的是同一副骨架、目的不同：`glb_rig_probe` 出**读数**（肩/肘/腕的 d 与占比），
`joints_from_skeleton` 出**可复现的骨架值**（喂 smart_metarig）。别拿后者当前者的替代品。

判据用 `--yawprobe` 看四个候选的读数后人工定 `--yaw` / `--swap`（T-pose 前后近对称，几何分打不开 0/180，自动搜会误伤）。

莲的实测对照（d 按本件 bbox 归一，同一件三种来源）：

| 关节 | 同源带骨件（真值） | `rig_from_obj` 兜底 | `rig_build_lian`（已废） |
|---|---|---|---|
| 肩 | 0.0860 / 0.0696 | 0.155 | 0.100（假设） |
| 肘 | 0.1954 / 0.1790 | 0.2701（注入） | 0.210（等分推定） |
| 腕 | 0.3416 / 0.3178 | 0.370 | 0.319 |

结论：**网格侧兜底会偏 30–70mm，且两侧不对称时只有一个真值**（同件 L/R 腕差 24mm）。
兜底只在没有带骨件时用，产物必须标 `injected` / `measured`。

## 五步

```
# 1 整副基线骨（默认；19 骨，关节实测派生，11 秒
run.py skelbuild --in <T-pose.obj> --out <基座.blend> --builder rig_stub --preset biped --json <关节表.json>
# 2 部位级细建（只在基线骨某段明显不对、且没有带骨件时做）
run.py skelbuild --in <T-pose.obj> --out <基座2.blend> --builder rig_from_obj
# 3 落位验收（两条，缺一不算）
run.py cover --blend <基座.blend> --radius 40 --isolate <部位>
run.py section --a <基座.blend> --part <件名> --z <高度> --out <切面.png>
# 4 出图（截图走 shotlib，不自建相机）
run.py views --blend <基座.blend> --preset arms
```

## 五个坑（都是「读成通了」的实际来源，docs/1073 实测）

1. **飞点污染尺度**：4 个 `(±1000,±1000,±1000)` 角点能把 H=992mm 读成 2000mm。身高取 z 的 **0.2%–99.8% 分位**，飞点剔出并计数。
2. **轴序未判**：0.66–0.82H 带内哪根水平轴更宽，哪根是左右轴；宽度 > 0.45H 记 `ARMS_OUT`，臂改成沿横向分箱，不按 z 层追。
3. **开壳上 bone heat 整件失败，只回一条 warning**：19 组 / 0 个有权重点，摆骨网格位移 0.00mm。口径改成按「实际吃到权重的顶点数」判空骨；auto 覆盖 < 50% 顶点即 `BONE_HEAT_FAILED`，退回距离权重。
4. **裆/膝阈值被裙摆带走**：阈值按整件顶点比例时细腿层只有 ~50 点，一律判「没分开」；膝带被裙摆吸到 0.45H。改为按**本层**比例 + 连续 2–3 层稳定判裆，膝带收到 0.22–0.34H。
5. **旋转轴取错把「绑上了」读成「没绑」**：骨局部 **Y 沿骨长**，转 Y 是拧不是摆（thigh 局部 Y 45° = 60.9mm，局部 X 45° = 331.1mm，差 5.4 倍）。摆姿读数必须报「哪个轴」。

## 判词与下一步

| 判词 | 含义 | 下一步 |
|---|---|---|
| `NO_ARMATURE` | 0 个 Armature | 就是这条路；建完回 U2a |
| `BONE_HEAT_FAILED` | auto 权重覆盖 < 50% 顶点 | 退回距离权重（反比平方、≤4 影响、归一） |
| `ARMS_OUT` | 0.66–0.82H 带横向宽度 > 0.45H | 臂改按横向分箱（按 z 层追会落在身体外） |
| `LEG_ASYM_MIRRORED` | 两侧裆/膝差 > 0.04H | 镜像样本更多的一侧 |
| `EXPOSED` | 该骨方位覆盖 < 0.60 | 先隔离复测，再判骨偏 / 真缺件 |
| `SKEL_OK` | 五步过 | 进 U2a 绑骨——**不等于绑定完成** |

## 已知失败模式

1. **肩位写死 `0.10H`**：不可验的假设，会让「上臂短 33%」这类结论失去依据（肩→腕才是可测量）。
2. **肘位等分**：袖子完全遮住肘时是唯一可行解，但必须标成"推定"，不能当实测引用。
3. **按骨数最多选被测骨架**：501 骨动画件会选到控制层（`core/rigpick.py` 已改成看 Armature 修改器指向）。
4. **自建渲染/自建门禁**：出图走 `run.py views`，门禁走 `bind_gate`；另起一套 = 多版判据并存。
5. **左右侧错配**：骨在 `−X`、部件取 `+X`，距离会算成两臂间距（实测 p50 426mm 的假数）。
6. **`rig_stub` 的 `stub: true` 不能省**：19 骨是直的、无 twist 辅助骨，不宣称 humanoid 合规（docs/1073 §五）。
7. **距离权重会把发束吸到手臂上**：莲 T-pose 基线骨 `upper_arm.L ±90°` 时发束随臂飞（同一机位 8 状态出图，worst 379.0mm @ L_up90，`views --preset arms`）。auto heat 失败退回距离权重后，hair 件按最近骨段归属必然踩这条；隔离/按件排除要在权重之前做。
