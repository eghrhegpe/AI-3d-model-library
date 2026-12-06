# 茉子动作交付 + Rigify IK 吞 FK 键实锤（2026-11-28）

> 一句话：茉子 idle/walk 交付 + Rigify IK 吞 FK 键实锤（打键前 IK_FK=1.0）
> 服役：证据
> 来源：本机实跑
> 状态：11-28（被 `176-sleeve_welded_shell_2026-11-30.md` 取代，176 为现值）
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

<!-- index:topic-wall-pose-channel -->
> **本主题墙后续判据索引**（R34-F3，2026-12-02）：「在约束骨架上乱拿骨摆姿/打键」同族坑——
> 本篇（IK_FK 吞 FK 键）→ `docs/175`（腿要用 `c_thigh_b.l`，`c_thigh_fk` 被 IK 覆盖）→
> `docs/176` §五（`c_shoulder` 是空壳控制骨，摆姿前先跑骨跟随表，全 0 就换通道）。
> 最新口径在最后一篇；AGENTS 死路表只留一行触发器。

结论先行：**Rigify 骨架给 `*_fk` 控制骨打键前，必须把 `thigh_parent.*` / `upper_arm_parent.*`
的自定义属性 `IK_FK` 设成 1.0**。默认 0.0 是 IK 模式，IK 目标把腿/臂钉在原地，
FK 键全部空转——动画轨道照样导出（通道数、键数都对），但每帧值恒定，引擎里是个静帧。
**小春和丛雨的 `*_animated.glb` 都中了这一枪**（本仓库存量动画件当时只有茉子是真的；
小春/丛雨已于同日按本文口径加 `IK_FK=1.0` 重出，见下「对存量的影响」）。

## 怎么发现的

3ea9791 提交信息里记着「Blender 5.2 glTF 动画导出系统性失效（恒 identity）」，
37d0b01 又记着「NLA 推轨道后 ROUNDTRIP_OK」。两条互相矛盾，拿纯 Python 解析 GLB
（`.work/anim_v1/probe_glb.py` / `probe_var.py`，不经 Blender）裁决：

| 件 | 通道 | 命中 skin joints | DEF-thigh.L rotation 轨道 |
|---|---|---|---|
| `koharu_animated.glb` | 219×2 | 73/73 ✓ | 61 键，角度 171.6°→173.0°，**span 1.3°（恒定）** |
| `congyu_animated.glb` | — | — | 61 键，**span 2.1°（恒定）** |
| `matsuri_animated.glb`（修后） | 480×2 | 160/160 ✓ | walk 61 键，**span 35.5°（真动）**；膝 25.0°、臂 27.8° |

所以「导出失效」的真相不是导出器丢轨道——轨道和键都在，**是键驱动的东西根本没动**。
导出器忠实烘出一个恒定值。芳乃当年 Godot 侧手工补 keyframe 才让 walk 动起来，
绕的正是同一个坑（她没意识到根因在 IK_FK）。

## 实锤过程（茉子，`blender -b` 读数）

1. `probe_fk.py`：控制骨名与小春脚本完全一致（chest/hips/head/torso/neck/upper_arm_fk.*/…），
   全部 QUATERNION；`thigh_parent.L/R`、`upper_arm_parent.L/R` 有自定义属性 `IK_FK = 0.0`。
2. `probe_fk2.py`：`thigh_fk.R` 转 +30°，evaluated mesh 最大位移 **0.0 mm**——FK 键死。
3. `probe_fk3.py`：`IK_FK=0.0` → 0.0mm；`IK_FK=1.0` → **276.4mm / 6,822 个顶点动**。
   即 Rigify 默认 IK_FK=0 是 **IK 生效**（与直觉相反，属性名不是「IK 开关」而是「FK 权重」）。

## 交付（matsuri_animated.*）

- 脚本 `.work/anim_v1/anim_matsuri.py`：小春包线原样（idle 120f 呼吸、walk 60f
  大腿±30°/膝 0..50°/臂∓20°/torso (3sin2t,5°,0)）+ **打键前 IK_FK=1.0（不打键，常量）**
  + NLA 每动作一条 track + `export_animations=True, export_def_bones=True, use_selection=True`。
- anim_probe（deliver 第 4 步，`.blend` 侧逐帧）：`idle` worst **9.32mm**/超线边 1、
  `walk_cycle` worst **20.94mm**/超线边 74（gate 9.0mm）。
  读数非整表 0.00（那是 track 静音按对象身份比较的旧 bug，小春实测修过），动作真被驱动。
- 形变 228/960 与 v5 一致，`glb_gate` PASS（160 joints 单 skin），status **PASS_WITH_LIMITS**。
- walk 超线 74 边量级远好于躯干单骨 ±45°（3,038 边），温和包线可用；
  观感验证按芳乃先例走 Godot 渲帧（`docs/402-fangnai_walk_dynamic_2026-11-28.md`），本轮未做。

## 对存量的影响（下次接手要做的）

- **小春 / 丛雨重出动画**（✅ 2026-11-28 已完成）：在各自 anim 脚本里加 `IK_FK=1.0` 那一段重跑即可，
  权重、骨架、形变数字都不受影响（动作不改绑定）。重出后必须用 `probe_var.py` 量 span>5° 才算数。
  实测：小春 walk thigh span 35°（anim_probe 14.46mm/超线边 6，PASS_WITH_LIMITS）、
  丛雨 30.1°（idle 0.89 / walk 8.33mm，gate 下）；两资产 asset.json 的 known_limits 已带重出说明。
- **验收口径加一条**：动画交付不再只看 anim_probe 的 mm——`.blend` 侧 anim_probe 走 NLA
  能驱动，但 GLB 侧恒定轨道它看不见。成对读：anim_probe worst mm **且** GLB 轨道 span。
  （纯 Python 解析器现成：`千恋万花-常陆茉子/.work/anim_v1/probe_{glb,var,var2}.py`。）
- 茉子 idle 里 `DEF-spine` span 4.8°、`DEF-shin` 恒定——**正常**：idle 没给它们打键，
  恒定轨道是 rest 值的忠实导出，不是 bug。判真伪要挑**打了键的骨**（thigh/upper_arm）。
