# 115 · Tripo FBX 库存动画重定向到自家骨架：芦花试点成功（2026-11-29）

> 一句话：Tripo FBX 库存动画重定向（试点→五资产批量），泛化 `rtt_tripo.py`
> 服役：证据
> 来源：本机实跑（Blender 5.2.3 无头）
> 状态：11-29
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

**触发**：会员过期抢救批留下 6 个 `*动作.zip`（`tripo_convert_*.fbx`，41 骨 UE twist 命名 + 1 条库存动画）。
按 `113` 路径「绑定剥掉、读轨道重定向」，本文是第一次实跑。

## 预检三行（动手前）

1. 工具前提：FBX 动作是真四元数轨道（afraid 62 帧）；Blender 5.2 分 slot 动作，keyframe_insert 前必须先把 action 挂上骨架。
2. 资产差：源 41 骨 UE 命名 vs 目标 189 骨 `DEF-*`，须建名字映射；twist/手指/发裙链映射外不动。
3. 验证口径：`anim_probe` 同表读数（NLA 静音 + 双重形变中和），对照已交付 idle/walk。

## 方法（本地增量转移，同 T-pose rest 前提）

```
D(f) = L_src(f) @ R_src⁻¹     源骨 parent 相对空间的旋转增量
L_tgt(f) = D(f) @ R_tgt       写进目标骨 parent 相对空间（纯旋转，location 不动）
```

映射表 22 对：Waist/Spine01/Spine02/Pelvis→DEF-spine.000–003，NeckTwist01/Head→DEF-spine.004/005，
Clavicle→DEF-shoulder、Upperarm/Forearm/Hand、Thigh/Calf/Foot/ToeBase→对应 DEF（芦花 5.2 human metarig
无独立 neck/head 骨，`spine.004/005` 是颈/头）。22/22 全中，零 MISS。脚本：芦花 `.work/retarget_tripo/rtt_afraid.py`。

## 读数（`anim_probe`，gate 9.0 mm，1.0 m 身高）

| 动作 | 最坏 | 超线边 | 判词 |
|---|---|---|---|
| **afraid_retarget**（本轮产物） | frame57 **52.06 mm** | **32 条** | **落 `113` Seed-san 权威基线（85 mm/310 条）以内，优于 idle 之外的已有水平，可用** |
| Armature\|afraid.001（源动作直绑） | 0.00 | 0 | 对目标骨架无 slot，对照=0，证明无串扰 |
| idle（交付对照） | 10.52 mm | 1 | 与交付读数一致 |
| walk_cycle（交付对照） | 337.75 mm | 2,348 | 与 known_limits「抬腿裙摆拉拽 318mm」对账，是已记录的裙摆边界极限，非新问题 |

## 两个必踩坑（5.2 分 slot 动作）

1. **`data.actions.new()` 后必须先把 action 挂到 `animation_data.action` 再 `keyframe_insert`**——
   先插键后挂架 = 键全丢，动作变空壳（frame_range 0..0、零 slot），探针上还骗出个 72mm 假读数。
2. **`anim_probe` 只对 NLA 内的动作静音其他 track，非 NLA 动作不静音**——试混合文件（交付 NLA + 试验 action）
   时 idle/walk 持续驱动污染读数，afraid_retarget 被 walk 顶成 337.70mm 假数。
   本轮副本补丁 `.work/retarget_tripo/anim_probe_nonla.py`：非 NLA 分支先全部静音 NLA（riglib 路径需硬编码插入）。
   **正式修建议进 `_rigcheck/anim/anim_probe.py`**（待办）。

## 结论与推广（2026-11-29 补：五资产批量实跑）

脚本已泛化为 `_rigcheck/rtt_tripo.py`（映射表 JSON 参数化，骨架按「映射目标命中最多」自动挑，
避开 blend 里的 metarig 与导入的 FBX 骨架——第一版把排除条件写反，一次撞上）。两份映射表：
**rig7**（7 段脊柱 Rigify，丛雨/芳乃/茉子/芦花）与 **u24**（独角兽 Hips/Spine/Chest/Neck/Head，21 对）。

| 资产 | 动作 | 重定向最坏 | 超线边 | 对照：自家 idle / walk | 判词 |
|---|---|---|---|---|---|
| 芦花 | afraid 62f | 52.06 mm | 32 | 10.52 / 337.75(裙摆已知) | ✅ 落 Seed-san 基线内 |
| **茉子** | afraid 63f | **42.35 mm** | **96** | 9.32 / 20.94 | ✅ 五件里最好 |
| **丛雨** | angry_01 85f | **92.15 mm** | 165 | 0.89 / 8.33 | ✅ 贴着 Seed-san 基线（85/310） |
| 芳乃 | afraid 63f | 203.17 mm | 63 | 13.11 / 285.69 | ⚠️ 峰值偏大但与自家 walk 同量级，超线边少；可交付挂 known_limits |
| 独角兽(24骨) | angry_01 85f | 29.63 mm | **3,025** | 0.52 / 2.91 | ⚠️ 峰值最小但 143 万面/24 骨刚度不足，小转角全网拉扯，超线边数远超商用基线；仅静态展示可用 |

- 附带数据点：探针误选 FBX 骨架时顺手量了 **Tripo 网格×Tripo 绑定放 angry_01 = 488.87 mm / 723 条**
  ——`113` 的判词在第四个资产上再次复现。
- **挑骨架坑**：`anim_probe.pick_armature` 按「形变骨最多」选骨架，混文件时会选中导入的 41 骨 FBX
  而非自家 24 骨（独角兽实撞）。重定向试验 blend 交付探针前，先删 FBX 侧网格（骨架可以留着变空）。
- 试 blend 全部落在各资产 `.work/rtt/`（废版位），正式入库需走 deliver 链（`--poses` 必带）。

## 峰值归因分析（2026-11-29 三轮追查，两个方法论教训）

**假设**：rig7 把 Head 直挂 `spine.006`、`spine.005`（颈段）不驱动，跨静止关节拉出形变——芦花只有 6 段（Head→.005 相邻）恰好躲过。
**证伪**：rig7b（补 `NeckTwist02→spine.005`）三资产重跑读数几乎不动（芳乃 203.17→203.31），假设不成立。

**定位**（最坏边两端顶点权重组直接读答案）：芳乃 63 条超线边集中在 **`DEF-spine.006`（头）↔ `DEF-shoulder.R`（肩）** 的权重边界——脸部/发型片顶点绑头骨、邻接顶点绑肩骨，头部相对肩转动时边界边拉长。这是**资产自身的权重接缝**，与重定向算法无关；量级 203mm 远在芳乃已知形变包络内（known_limits torso_twist 1094mm/3805 条）。茉子/丛雨/芦花同法可查，读数都在包络内，不逐个追。

**方法论教训（都实测撞上）**：
1. **「逐骨静默」隔离法两版都失效**：属性赋值被 action 曲线当场覆盖（Rigify COPY_TRANSFORMS 同机理）；改静音 fcurve，停用后姿态保留当前值不清零，逐骨读数全是同一残余值——**单骨归因要用「重定向重烘-减该骨」或 defect_export 定位，别在驱动着的 pose 上做静默**。
2. **`evaluated_get().data.vertices.foreach_get` 在该 mesh 上不可信**：评估网格顶点数 5,783→17,350（3×，多层拆分），位移读数组错位全废（frame4 假读 0.2mm）；**边长增量口径在探针与独立复算两个实现里一致（203.3mm/63 条），以边长为准**。
3. **`anim_probe --step 4` 会漏奇数帧**：芳乃试件 frame43 在 step4 扫描下测到 337mm 假读（NLA 残留），全帧扫描后真实最坏是 frame4 的 203mm。**混合文件验证动作请 `--step 1`**。

## 结论与推广（首轮试点）

- **6 个 zip 的动画全部可救**：同一套 41 骨 Tripo 骨架（命名逐骨一致），映射表通用，只换 fbx 路径与目标资产；
  每件批量出 afraid/angry_01 到自家骨架，挂进 NLA 与 idle/walk 并列。
- 目标资产的 rest 必须是 T/A-pose（满足「同 rest」前提）；芦花/小春等已绑资产均满足。
- 源 FBX 的 `Armature|afraid.001` 直绑目标骨架读数 0 ——再次验证「轨道跟骨架走」，别指望导入即用。
