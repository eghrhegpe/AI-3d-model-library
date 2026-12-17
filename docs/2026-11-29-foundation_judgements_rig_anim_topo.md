# 早期基石判据合卷：形变归因、朝向/相对帧、主骨/动作/边界环（123、125、127、129、132–133、712，2026-11-29～12-01）

> 一句话：六条基石判据各自钉死——形变归因先例普查确认「单骨旋转+边长畸变」是成熟方法、折算只作无动作时的外推；朝向 front 渲染曾全反（Tripo 重绑线面朝 +Y），改 `facing.py` 读脚趾骨自动定 front 并全量重渲，但骨架会自洽地胡说，必须配网格侧 J1–J4 相对帧体检（小春反射错位、手骨离网格 347mm 被抓）；主骨承载进 `glb_gate`（`EMPTY_CHAIN`/`TWIST_FED`，小春前臂/手整族 0 权重）；`ANIM_CONSTANT` 抓出 4 件交付 GLB 里 2 帧常量死动画（四元数键落欧拉骨）；`ref_overlay` 只作辅助尺子不进闸门；边界环 b/欧拉 χ 读数上线，开放薄面不是缺陷。
> 服役：证据
> 来源：123、125、127、129、132–133、712 共 7 篇；原件已入 `_archive/` 保号。
> 状态：各篇 11-29～12-01 落地；125/127/712 的读数/落地附卷已在 `_archive/` 另存。

## 一、七件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 123 | 形变归因先例普查 | 学术界已有同族方法：Rest-Post Deformation Error（θ=30°）、SkinTokens Motion reward（边长比）、DeePSD（mm 边长差+弯角）；「rest 形变按动作幅度折算」查无同名工作，更可能是没必要——有动作序列时逐帧最坏增量就是真值；折算的产出改为 θ_crit = gate/(rest_err/45)、动作峰值角、比值三列（教材 60° 经验律，中继骨链有出处）；现成工具（Deform Doctor/Auto Weight Pro/UE ART ROM）都只到「人眼看」，headless 出数+身高归一 gate+写 asset.json 的交付链没有现成件 |
| 125 | 朝向判据与 front 修正 | `shot_turnaround` 硬编码 front 在 −Y，而 Tripo 重绑/ARP 线交付件面朝 +Y → 旧 `shots_*` 对 8 件当前交付件 front/back 全反（看到后脑勺）；新 `facing.py`：正面轴=脚踝→脚趾水平分量，左右骨标注看 `.L` 是否落 +L 侧；两义拆开：`l_side`（左右标注）与 `facing_spec_ok`（朝向轴）。15 件朝向表：旧自建线 −Y、Tripo/ARP +Y、小春 sym 是唯一左右标注规范；L1 脚本层、L2 骨架层、L3a 帧层（小春差反射）、L3b 镜像层分开：相对原始立绘 7/8 未镜像、碧蓝独角兽底模镜像但交付件正确。镜像判据不能靠轮廓 IoU（近对称站姿无判别力），改手性读数；芳乃 `.L` 链内部不一致已修（421.9→139.3mm）。教训：别在任何渲染/比对脚本硬编码朝向 |
| 127 | 设定图叠模型（ref_overlay） | 定位：辅助尺子，不是第五道闸门（量纲不共享、答的是第五个问题、姿势差淹没信号）。基准立绘登记进 `asset.json.refs.character_art`；`--asset` 优先认当前交付件；只渲 alpha 轮廓蒙版；读数：`iou`、`bands[10]`、`torso_width_err`、`aspect_ratio`、`delta_iou_mirror`（近对称无判别力）、`delta_iou_squeeze`、`model_clipped`、手性读数；只有横向比较、没有绝对合格线 |
| 129 | 骨架-网格相对帧体检 | 现有四条闸门看不见「骨在不在肢体里」（脚趾骨可乱指、躯干骨最差淹没四肢、权重可挂错位）。四判据 J1 臂轴一致、J2 手/指骨到网格距离同量级（20–62mm）、J3 转上臂 45° 驱动顶点落在对应臂、J4 朝向双源一致；实测小春 J2 347.2mm、J4 差 90° 并已修复（修后 112mm、全树当前交付件 J1–J4 全过）；坑：肩骨 `mean_dist` 天然大、A-pose 臂轴启发式失灵、同轴仍可能是反射 |
| 132 | 主骨承载进 glb_gate | 不新起脚本，复用 `glb_gate` 逐顶点遍历；口径抽 `rig_families.py` 双端共用。四次假阳性：①Rigify 没 head/neck 骨，spine 链末骨=head、倒二=neck（七骨链差一档刻意接受）；②CORE 只留四肢主骨 FAIL、其余 WARN；③`EMPTY_CHAIN` 旧逻辑把真 0/0 跳过反报有子骨权重的；④`MAIN_EMPTY` 设后撤。判词：`TWIST_FED`（主骨<1% 且有 twist 代偿）FAIL、`EMPTY_CHAIN` 四肢 FAIL、`TOO_DOMINANT`（单骨>40%）WARN。全树 62 GLB：36 PASS/18 WARN/8 FAIL（5 Tripo 原生、2 实验、1 自家小春）；小春 `forearm 0.00%/hand 0.00%` 与相对帧证据互证。顺修 flowcheck「GLB joints>0」恒 0 与闸门看非交付件两旧病 |
| 133 | 常量动作闸门 `ANIM_CONSTANT` | 试装 agree/angry 成功（afraid 19.44、agree 19.79、angry 20.72mm）却对账发现交付 GLB 的 `afraid_retarget` 只有 2 帧=常量；根因 501 根 pose bone 中 88 根是欧拉骨收不到 `rotation_quaternion` 键，全设 QUATERNION 后 2→63 帧、0.00→19.44mm。8 件里 4 件交付了死动画（芳乃/丛雨/小春/芦花走 `animlib_apply`，活的是另一条链）。新增 `glb_gate` 逐段统计通道最大关键帧数，全段 ≤2 → `ANIM_CONSTANT` FAIL；教训：`anim_probe` 量 `.blend`、交付是 `.glb`，闸门空隙里躺了 4 件已交付件；当时指针未改、三件未重导 |
| 712 | 边界环 b 与欧拉 χ | 拆开 `boundary_edges` 条数与「独立开口个数」b（边界边按顶点连通分块）及 χ=V−E+F；合成 6 案例含 `two_loops`（b=2/χ=0）；存量 933 件：b=1 占开口件 69%（433/629）；`hole_ratio>0.5` 的 139 件里 129 件 b=1，几何上是发丝/裙褶边细长片，边界是轮廓不是破口 → 开放薄面不是缺陷（碎裂 74→2、健康 677→809）；χ 能抓闭合但高亏格的混元件（静羽混元v1 χ=−1226 亏格 614）；135 件 χ 与 b 不自洽（非流形边合并导致），不能推亏格只报拓扑不自洽；b 只对 933/3524 件可算（29 份源丢失） |

## 二、三条主线

1. **朝向与骨架不能自证**（125、129、132）：朝向 front 曾对所有 Tripo 交付件渲染反；`facing.py` 只读骨架，必须配 J1–J4 网格侧交叉；主骨承载又从权重侧独立抓到小春同处伤。
2. **`.blend` 读数 ≠ 交付 GLB**（132、133）：主骨检查与动画常量检查都进 `glb_gate` 逐段读 GLB；闸门要看 `asset.json` 当前交付件，不看目录第一个 glb。
3. **读数先于判据、辅助不进闸门**（123、127、712）：折算 mm 不可信改 θ_crit；ref_overlay 只做辅助尺子；b/χ 先加读数等待阈值证据，开放薄片改判非缺陷。

## 三、验证与遗留

- 验证：`e1_synthetic_test.py` 合成 6 案例（含 two_loops）；933 件重跑 + 4 件渲图；`asset_rig_frame.py` 五件当前交付件 J1–J4；`glb_gate` 全树 62 GLB（36/18/8）；`anim_probe` 与 GLB 帧数对账 8 件；`facing.py` 八件复跑无漂移。
- 遗留：七骨链头颈映射差一档；`MAIN_EMPTY` 撤掉后无更细判据；全树 18 条 WARN 未清算；小春前臂/手空链由重绑/重投影解决；133 的 4 件死动画当时未改指针未重导；χ 在非流形件上不满足 2−b−χ 偶性、`disc` 401 件仍可能混真缺陷；`ref_overlay` 无跨资产绝对合格线；J3 复现脚本与部分旧 `.work` 已随工作区清理，命令仅存历史。

## 四、原件索引（`_archive/`，保号留档）

- [123-deform_attribution_prior_art_2026-11-29.md](_archive/123-deform_attribution_prior_art_2026-11-29.md)
- [125-facing_axis_2026-11-29.md](_archive/125-facing_axis_2026-11-29.md)
- [127-ref_overlay_2026-11-29.md](_archive/127-ref_overlay_2026-11-29.md)
- [129-rig_mesh_frame_check_2026-11-29.md](_archive/129-rig_mesh_frame_check_2026-11-29.md)
- [132-rig_weight_gate_2026-11-29.md](_archive/132-rig_weight_gate_2026-11-29.md)
- [133-dead_anim_gate_2026-11-29.md](_archive/133-dead_anim_gate_2026-11-29.md)
- [712-topology_b_chi_readouts_2026-12-01.md](_archive/712-topology_b_chi_readouts_2026-12-01.md)