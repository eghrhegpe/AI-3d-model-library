# 独角兽 (Unicorn Girl) 绑定质检报告 / Rigging QC Report

资产：D:\3d建模\战舰少女-独角兽\3d模型\unicorn_girl.glb（AI 生成单壳角色，762,487 顶点 / 1,431,104 面 / 1 材质贴图脸 / 原始无骨架无顶点组）
交付：unicorn_girl_rigged.blend (88.2 MB) + unicorn_girl_rigged.glb (66.8 MB)
日期：2026-11-02 ｜ Blender 5.2.3 LTS ｜ 权重版本 **P2**

---

## 1. 骨架（24 骨，21 变形骨 + Root/Socket.L/Socket.R 辅助骨）

| 链 | 骨 |
|---|---|
| 中轴 | Hips → Spine → Chest → Neck → Head |
| 左臂 | Shoulder.L → UpperArm.L → ForeArm.L → Hand.L |
| 右臂 | Shoulder.R → UpperArm.R → ForeArm.R → Hand.R |
| 左腿 | Thigh.L → Shin.L → Foot.L → Toe.L |
| 右腿 | Thigh.R → Shin.R → Foot.R → Toe.R |
| 辅助 | Root, Socket.L, Socket.R（use_deform=False，glb 中非零权重 = 0） |

- 角色朝向实测为 **面朝 +X，左右轴 = Y，Z 向上**（早期误把 X 当左右导致整套骨位错位，已纠正）。
- 身高 1.0 m，rest 姿态，所有骨 roll = 0。
- 关节坐标（armature-local = world）：Hips (0,0.01,-0.09)→(0,0.01,-0.02)；Head →(0.01,0.01,0.40)；Shoulder.L (0,0.06,0.16)→(0,0.105,0.185)；UpperArm.L →(0.02,0.18,0.095)；ForeArm.L →(0.03,0.23,0.06)；Hand.L →(0.035,0.262,0.048)；Thigh.L (0.015,0.05,-0.115)→(0.02,0.058,-0.29)；Shin.L →(0.02,0.048,-0.435)；Foot.L →(0.085,0.048,-0.487)；Toe.L →(0.105,0.048,-0.495)。R 侧 y 取反。

## 2. 蒙皮方案

Blender 自带 **Bone Heat 在该资产上不可用**（报「骨骼热权重: 为一个或多个骨骼解算时出错」，715,344 顶点全部 0 权重；与减面、轴向无关）。改用自写权重管线：

1. 点到骨段欧氏距离矩阵 D (715344 × 21)
2. 最近 4 骨，w ∝ 1/d⁴
3. **表面测地门控**：沿网格边 Dijkstra，离手臂测地距离超阈值的顶点手臂权重按 smoothstep 归零 → 根治「抬臂把裙摆像伞一样掀开」
4. 裙摆区（247,109 顶点）→ Hips/Spine/Chest 按高度渐变；长发区（124,434 顶点）→ Head 按高度渐变
5. 4 轮拉普拉斯平滑（0.30/0.70），平滑后把 skirt/hair 参考权重写回（硬区域不被糊掉）
6. top-4 截断 + 归一化 → 写顶点组（按权重分桶批量 add(...,'REPLACE')，2.0 s）
7. 离群点修复：环均值探测器（D = |W − ring_mean(W)|.sum）找出 12 个野权重顶点，2 轮邻域均值替换 → 即交付版 **P2**

## 3. 数值体检（主指标 = 边长绝对增量 > 5 mm 的边数，总边数 2,146,368）

> 弃用「拉伸比 p99」：本网格边长中位数仅 1.55 mm，短边把比值放大近百倍，误导。
> 评估为**离线 LBS 复算**（_R1.npz 位置/边/权重 + _POSES.npz 168 组 FK 矩阵），与 Blender 求值一致，168 姿态一轮约 100–140 s。

| 指标 | 结果 |
|---|---|
| **168 姿态全量 >5mm 边总数** | **2,901** |
| 168 姿态全局最差边 | **8.99 mm**（C_twist_max）；**无任何边 > 9 mm** |
| 16 姿态基线集 B16 | **5**（headYaw45 2 条 @5.51 mm + twist40 3 条 @5.82 mm） |
| 46 姿态扩展集 FOCUS | 1,453（修复前 1,587） |
| **8 条手臂骨 × 3 轴 × 正负 = 48 个单转姿态** | **>5mm 边数全为 0** |
| **8 条腿骨单转姿态** | **>5mm 边数全为 0**（仅 S_Thigh 中线 1–3 条，见 §6） |
| Shoulder.L/R 六向 | 0 / 0（修复前 13/13/10/9/12/13） |
| knee90 + hip45 | 0（修复前 8） |
| 抬臂 75° + 前臂 25°：**裙摆 (z<0) 位移** | **0.0000 m**（v6 曾达 1,294 顶点 >2 cm） |
| 位移健全性 | arms90 max 32.36 cm / 63,413 顶点；kneeL max 25.38 cm；head25 max 7.18 cm |

有残留的 38 个姿态全部集中在 **脊柱 / 颈 / 头 / 扭转组合**，量级 1–605 条、5–9 mm：
S_Head_Y+50 514 ｜ C_neck_bend 605 ｜ C_headYaw60 317 ｜ S_Head_X-50 176 ｜ C_twist60 159 ｜ S_Head_X+50 133 ｜ C_headUp 135 ｜ S_Chest_X-30 112 ｜ S_Neck_Y+35 90 ｜ C_headroll 79 ｜ S_Head_Z-50 76 ｜ C_twist_max 122 ｜ 其余 ≤58。

## 4. glb 结构校验（纯 python 解析 GLB）

- meshes 1 / nodes 26 / skins 1 / animations 0 / materials 1
- attributes: POSITION, NORMAL, TEXCOORD_0, JOINTS_0 (u8 VEC4), WEIGHTS_0 (f32 VEC4)
- 顶点 762,487 ｜ bbox [-0.1699,-0.5,-0.2653] .. [0.1699,0.5,0.2653]
- **WEIGHTS 每行和恒为 1.000000** ｜ 未绑定顶点 **0** ｜ 最大影响骨数 **4**
- 影响骨数分布：1 骨 3,567 / 2 骨 127,582 / 3 骨 252,443 / 4 骨 378,895
- 24 joints 全部命名；Root/Socket.L/Socket.R 非零权重 = 0（变形骨恰 21）

## 5. 一致性与回导验收

**.blend ↔ 交付权重矩阵逐字节一致**（2026-11-02 复核）：从 unicorn_girl_rigged.blend 读回 715,344 × 21 权重矩阵，与 _V_P2.npy 按骨名重排后比较 —— **rows_diff 0 / max_elem_diff 0.0 / md5 双方均为 e0c158fcd696ddf248223554317b0786**；权重和 [0.99999982, 1.00000012]、未绑定 0、最大影响骨 4、Armature 修改器 show_viewport=True。

**glb 回导验收**（glb → 空场景）

762,487 顶点 / 24 顶点组 / 24 骨 / Armature 修改器存在 / 权重和 1.0 / 未绑定 0 / 最大影响 4；rest 位移 0；arms90 max 32.36 cm、裙摆 0.000 cm、发区 4.81 cm；kneeL 25.38 cm；head25 7.18 cm。

## 6. 残留坏边的分区归因（决定性）

_zone.py 对 8 个代表姿态逐边取中点并按区域分箱：

- **残留 100% 落在 z ∈ [0.045, 0.294] 的「颈 / 领口 / 上胸 / 发根」带；z > 0.30（脸部）0 条。**
- 两端主导骨永远是 **Chest ↔ Head**（少量 Neck / Spine / Hips）：C_neck_bend 605 条 = {Chest 235, Head 370}；S_Head_Y+50 514 条 = {Chest 363, Head 151}；C_headYaw60 317 条 = {Head 216, Chest 80, Neck 21}。
- 机理：本资产是**单壳网格**，长发被焊在躯干上（连通性检查只有 3 个岛：主壳 678,151 + 两条侧发 19,013 / 18,180）。头发该跟头、胸腔不该动，但拓扑上相邻 → 二者之间的边必然被拉开。这是**资产拓扑的固有代价**，不是权重分配错误；Bone Heat 一类工具同样解决不了。
- 量级：这些边全部 5–9 mm（≤0.9% 身高），中位数 5.4 mm，且**没有任何一条 >9 mm** → 属"宽过渡带"，非撕裂。

## 7. 为消灭最后 5 条边所做的四组手术实验（全部劣化，故保留 P2）

| 变体 | 做法 | B16 | 结论 |
|---|---|---|---|
| **P2（交付）** | 12 个离群顶点 2 轮邻域均值 | **5** | 采用 |
| S3 | 只改 3 个最野顶点 | 5 | 与 P2 同分但 Shoulder.L 残留 2 条 |
| S6 | 改 D>0.15 的 6 个顶点 | 3 | **B16 达标，但 Shoulder.L 单转姿态从 0 条回退到 15/16 条** → 指标游戏，非改进 |
| S22 | 改 D>0.10 的 22 个顶点 | 21 | 颈部 6 行过度平滑，弃 |
| SCL / SCL6 | 全量跨侧清零（119,324 行）+ 环均值 | 38 / 51 | headYaw45 2→20/27、neck20head25 0→11/15，全局抖动，弃 |
| **P3** | 跨侧 13 行 + 裆部中线 2,773 行硬清零 | **69** | 最差边 8.99→**18.78 mm**；\|y\|=0.010 处造出 15 mm 断崖，S_Thigh.* 从 0→约 200 条。**硬边界撕裂**教训重演，弃 |
| **N35/N50/N65** | 加宽 Neck 过渡带：以体轴 r<0.062、z∈[0.075,0.285] 的 smoothstep 软坡，把 Chest+Head 质量按比例移给 Neck（振幅 0.35/0.50/0.65，各改 16.7k 行） | 5 | **三档全部逐姿态零变化**（FOCUS 2901→2901、最差边 8.99→8.99）。实测该改动让带内顶点位移最多差 11.4 mm，但径向过渡带宽 32 mm → 单边仅 0.5 mm，跨不过 5 mm 阈值。**否证了"Neck 过渡带不够宽"这一假设** → 残留确为头发↔躯干焊接边界，非颈部配骨问题；无收益，弃 |
| **P3b** | 只跨侧 13 行 | **18** | twist40 反而 3→6；headYaw45 2→8。那 13 行 0.01–0.065 的跨侧残权实际在起**锚固**作用（抑制头转时右侧头发的相对位移），去掉后过渡带变宽，弃 |

**结论：P2 是该拓扑下的真实局部最优。** 五组共 9 个变体（S3/S6/S22/SCL/SCL6/P3/P3b/N35/N50/N65）无一优于 P2。 三条规律被反复验证：
1. 只删不清不算修好（删掉野骨权重后若剩余分布仍错，扭转姿态里会落后邻居）；
2. 任何成批的行操作都会引入抖动，A/B 必须让非目标行 bit-identical；
3. 区域划分只能用**软过渡（smoothstep / 邻域均值）**，硬 mask 边界必然撕裂。

## 8. 权重归属审计与已知限制

主导骨 bbox 审计（_domaudit.py）：Hips z[-0.42,+0.06]（裙）｜Spine[-0.02,+0.08]｜Chest[+0.03,+0.18]｜Neck[+0.13,+0.19]（领口，合理）｜Head[-0.24,+0.50]（含长发垂至 -0.24，正确）｜Shoulder z[+0.21,+0.28]｜UpperArm[+0.10,+0.25]｜ForeArm[+0.05,+0.14]｜Hand[+0.04,+0.09]｜Thigh[-0.30,-0.05]｜Shin[-0.46,-0.28]｜Foot[-0.50,-0.42]。**所有手臂骨在 z<-0.15 处主导数 = 0**（无穿模）；每骨 low-confidence(<0.25) 计数 = 0（无歧义归属）。

已知限制（评估后判定不改）：
- **D1 头发跟手**：抬臂时肩后两缕头发最多 55 mm 位移。rest 与 arms90 背视渲染对比 → 肉眼不可见；v8/v9/P3 三次修复都会造成 8–42 mm 撕裂，代价大于收益。
- **D2 颈/发根过渡带**：见 §6，头颈大幅姿态下 5–9 mm、最多 605 条边（C_neck_bend = Neck30°+Head50° 叠加）。单壳焊接拓扑的固有产物。
- **Toe.L/R 无主导区**：始终与 Foot/Shin 混合（glb 中仍影响 10,059 / 9,346 顶点），符合单壳鞋模实际。
- **脊柱 50° 扭转 5,032 条 >5mm 边**：LBS 固有「糖纸」效应，需 twist bone 或 corrective shape keys 才能改善，超出「单壳 + ≤4 骨」管线范围。
- **B16 硬阈值敏感性**：判据从 >5 mm 放宽到 >6 mm，B16 = **0**；当前 5 条均为 5.5–5.8 mm 贴线值。

## 9. 渲染目检

EEVEE+RT (GPU) 同机位 front/side × rest/arms90 四张（已复制到交付目录 preview/：rest_front.png、rest_side.png、arms90_front.png、arms90_side.png，另有权重热图 weight_heat_dominant_bone_front.png、weight_heat_arm_influence_front.png）：贴图完好，抬臂后裙摆、长发、躯干轮廓与 rest 一致，无撕裂、无穿模、无伞状掀起。另出 C_neck_bend / S_Head_Y+50 头颈姿态图复核，可见范围内无异常。

## 10. 备份链与复现资产

- unicorn_girl_rigged_v7.blend（108.1 MB，v7 原状）｜unicorn_girl_rigged_PRE.bak.blend（写入 P2 前自动备份）｜unicorn_girl_rigged_SAFE.blend（更早）
- 复现缓存（D:\3d建模\）：_R1.npz（715,344×3 位置 / 2,146,368×2 边 / 715,344×21 权重 / 骨名与头尾）、_POSES.npz（168 组 FK 旋转+平移）、_V_P2.npy（**交付权重**，与 .blend 逐元素一致）、_V_S3/_V_P1.npy（落选变体；_V_P3/_V_P3b 已证劣化并删除，可由 _fixH.py / _fixI.py 一键重建）
- 脚本：_zone.py（分区归因）_cand.py（手术候选枚举）_fixH.py / _fixI.py（P3 / P3b 全量对比）_fixG.py（S3/P1/P2/P3）_outl.py（离群探测）_apply2.py（写回 .blend + 导出 glb）_glbcheck.py _jointchk.py _reimp.py（回导验收）_domaudit.py _heat.py（热图）_shot_pose.py（姿态渲染）

## 11. 基础动作库（第 4 轮新增，纯附加，不改权重）

在已定稿的 P2 权重之上，为骨架 UnicornRig 增加了一套可循环的基础动作，作为**独立文件**交付（不覆盖原绑定文件）。

| 动作 | 内容 | 循环 |
|---|---|---|
| IDLE_Breathe | 呼吸：脊柱/胸/头轻微起伏 + 双臂微摆，骨端最大行程 ≤2.1cm | 48 帧 @24fps，闭合差 0.00000m |
| WAVE_Right | 右臂上举（UpperArm.R 绕世界 X −78°）+ 前臂/手绕 Z 摆动 | 48 帧 @24fps，闭合差 0.00000m |
| WALK_InPlace | 原地行走：双腿绕 Y 反相摆动 + 屈膝，双臂反相摆 | 48 帧 @24fps，闭合差 0.00000m |

### 验证结果
- **三条动画全部写入 glb**：IDLE_Breathe / WAVE_Right / WALK_InPlace，各 72 通道。
- **回导验收**（glb → 空场景）：762,487 顶点、24 顶点组、24 joints；权重 sum ∈ [1.000000, 1.000000]、unweighted 0、max_infl 4 —— **与静态交付完全一致，权重零改动**。
- **姿态数值目检**：挥手时右手从 z=0.029 抬到 z=0.281、y=−0.233（真实上举到身体右外侧）；行走时双脚 z 交替从 −0.435 抬到 −0.323，左右差 ±9.5cm（明确的交替抬脚）。
- **周期闭合**：三个动作首尾帧位移差均为 0.00000m（无跳帧）。

### 交付物
- unicorn_girl_animated.glb（66.81MB，含 3 条动画）
- unicorn_girl_animated.blend（88.24MB，含 3 个 Action + NLA track）
- 预览图 preview/anim_wave_side.png、anim_walk_front_f12.png、anim_walk_front_f36.png、anim_idle_front.png

### 踩坑记录（动作库）
1. **动作符号镜像**：右臂上举必须用**负角**（绕世界 X −78°），正号会把右臂往身体中线甩（实测手 y 从 −0.26 跑到 −0.005）。
2. **keyframe 前必须先建 action 并赋给 armature**，否则 frame_range 全为 0、fcurves 落空。
3. **NLA_TRACKS 导出模式要求 NLA track 存在**：验证环节若清空 NLA track 再导出，动画会**静默丢失**（glb 大小退回无动画基线 66,764,012B）——导出前必须重建 NLA track。
4. 本环境 EEVEE 枚举是 BLENDER_EEVEE（非 BLENDER_EEVEE_NEXT）；view_layer / evaluated_depsgraph_get 要用 bpy.context 而非 scene。

## 12. 权重手术第 10–12 组：Shoulder.L 跨侧残权重定位（第 4 轮，全部否证）

针对残留 twist40 3 条坏边（右侧腰部顶点带 Shoulder.L 跨侧权重），尝试把这些质量按解剖学重定位到正确的骨：

| 目标骨 | B16 | FOCUS | 最差边 | 结论 |
|---|---|---|---|---|
| 基线 P2 | **5** | **2901** | **8.99mm** | —— |
| → Shoulder.R | **5** | —— | 5.82 | 逐位中性（该权重未进 top4，不起作用） |
| → Chest | **5** | **2901** | 8.99 | **逐位完全中性** |
| → Spine | 8 | 2942 | 11.24 | 劣化 |
| → Head | 9 | 2949 | 11.45 | 劣化 |
| → UpperArm.R / ForeArm.R | 13 / 20 | —— | 8.07 / 8.44 | 大幅劣化 |
| → Hips | 16 | —— | 9.37 | 大幅劣化 |
| → ShR+Spine 各半 | 6 | —— | 6.54 | 略劣化 |

**结论**：那批跨侧残权要么完全不起作用（未进 top4），要么无论搬到哪个解剖学正确位置都会劣化——**确认它们是单壳拓扑下的「锚固」残权，不可动**。至此权重侧累计 12 组变体（S3 / S6 / S22 / SCL / SCL6 / P3 / P3b / N35 / N50 / N65 / P4×3 / P5 / 重定位×7）全部劣化或中性，**P2 是该拓扑下的确定局部最优**。
