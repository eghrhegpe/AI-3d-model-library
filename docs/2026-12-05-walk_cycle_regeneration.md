# 走路动画可用性诊断与重生成合卷（764–771，2026-12-05）

> 一句话：六件交付 `.blend` 按存盘真播——三件 `IK_FK=0` 脚摆精确 0（走路只摆臂）；`afraid/agree/angry` 是 0.0mm 定格、`idle` 只有微晃；把 `IK_FK` 置 1 后 `anim_limits` 全 OK，再按世界脚轨迹做 3 自由度 IK 重生成 `walk_cycle_v2`：共同地面 + 环形支撑窗口 + bob 并入 drop + 绝对肘角/自动垂手后，四件支撑行程 291.7/291.7mm、CV 0.0–1.3%、落盘误差 ≤0.5mm、膝肘无一次越限，GLB 直读 219 通道/61 帧。
> 服役：证据
> 来源：764–771 共 7 篇（缺 767，属查看器卷）；原件已入 `_archive/` 保号。
> 状态：2026-12-05 落地于 `.work/animfix/*_walkik.blend`；未替换 `walk_cycle`、未写 `asset.json`、未重导交付 GLB；无 root motion；只覆盖四件 Rigify 件。

## 一、问题与判定

- **`anim_playback`**（764）：按存盘真播，量腿/臂顶点最大位移与脚骨 z 摆幅，四档 `DEAD / ARMS_ONLY / NO_LIFT / PLAYS`。六件按 `IK_FK` 1:1 对半分：`IK_FK=0` 的丛雨/芳乃/芦花脚摆精确 0.0mm（`walk_cycle` 打的是 FK 键，被 IK 链吞掉，只剩 8–30mm 躯干/手臂位移），`=1` 的茉子/小春/莲脚摆 86–131mm。`--fix` 把四个开关置 1 并改 slot 为 `OB<骨架名>`（另存，不覆盖），修后脚摆 83.8/121.7/143.1mm。三坑写进测试：NLA 不静音会让两段 clip 读数逐位相同；`clear_pose` 默认改四元数骨为 XYZ；rest 快照被上一段末帧污染。
- **`anim_limits`**（765）：先幅度后角度，避免 13mm 抖动被算成膝 -5° 反关节。原件 `afraid/agree/angry` 六标记点最大偏离 0.0mm = 定格姿势；`idle` 只有 3–9mm 髋部微晃（`NEAR_STATIC/FROZEN`）；`walk` 三坏三好与 764 分界重合。修好 IK_FK 后膝 0..25、髋 -34..32、相位 -0.68、骨长 0.00%，**不存在角度限定问题**，真问题是动作集太薄（5 段里 3 段是姿势）。另一坑：取 rest 前必须摘掉 action（否则同条 walk 从 0..25° 漂成 -25..25°）。
- **边界**：`NO_LIFT` 对 idle 无意义；工具抓「不可能」不抓「丑/僵硬/滑步」；阈值宽；不替代引擎 humanoid 限位。

## 二、`walkgen` 重生成：从 64.4° 俯冲到可用循环

| 阶段 | 改动 | 结果 |
|---|---|---|
| 初版（766） | 相位→世界脚轨迹，3 自由度 Gauss-Newton IK（膝方向符号探测 + 同侧钳制）；脚掌压平；髋 8/6mm 起伏 | 脚掌俯仰 64.4° → 0.5° 内；膝 0..40°、骨长 0.00%；但 CV 10–38%、左右触地差 9.7–10.8mm |
| 共同地面（768） | 先量 rest：四件左脚比右脚靠后 78–103mm、高 29–75mm（放松站姿），旧版把跛脚写进循环；改 `base=(mean(yL,yR), min(zL,zR))` 共用中线+地面 | CV 全降到 3%；触地高差 ≤0.3mm；四并列坑：腿长取髋→脚实测距离（半长骨 258 vs 实际 502mm）、直腿位用屈膝种子重解、解算期 `ad.action=None` 两段式打键（否则存盘错 18.5mm）、先解腿再压脚并补解一次；`--smooth` 默认 0；落盘不恢复 NLA 静音 |
| 读数纠偏（769） | 支撑窗口环上跨帧 0 要首尾相接（否则右腿行程读成 250 假值）；bob 峰值并入 drop 公式（否则脚悬空 8mm） | 四件 291.7/291.7 完全相等；落盘误差 ≤0.5mm；CV 0.0–1.3%；`glb_export` 后 `glb_anim_peek` 直读 219 通道/61 帧（交付 `bind_koharu_obj8k.glb` 是 0 通道） |
| 手臂（770） | 逐轴 +10° 测轴：上臂 X 摆动、肘屈 = `forearm_fk.X`；rest 肘已 63° 不能拉直，叠 8° 基础 + 6° 随摆 | 四件肘 8..14°，GLB 里 `DEF-forearm.L` 74.1°→77.1° |
| 连拍纠偏（771） | 正交侧面每 2 帧渲 31 帧拼连拍；bind 肘角四件差 60°（63.1/34.6/7.2/1.7），判据改**绝对角** (0,158)；莲 T-pose 手高 762=肩高 758，加 `--arms-down auto` 二分降手；轴探测 `probe_axis(kind)`；加 `--lean 3`/`--chest-twist 5` | 四件行程 291.7/291.7、CV 0.0–1.3、绝对肘 25..31、膝 3..56、判定全 OK |

复现：`run.py playback --blend ... --clip idle,walk_cycle [--fix --write ...]`；`run.py limits --blend ... [--clip walk_cycle --strict]`；`run.py walkgen --blend ... --write ... --stride 300 --lift 60 --elbow 25 --arms-down auto --lean 3 --chest-twist 5`。测试 `test_anim_playback.py`（27）、`test_anim_limits.py`（10+4）、`test_anim_walkgen.py`（相位 5+约束 3+守卫 8）。

## 三、未解决与边界

- 无 root motion：进引擎需按 291.7mm/2s 平移角色；只覆盖四件有 `*_fk` 控制骨的 Rigify 件（茉子 67 骨/小春 222 骨套不上，现有 FK walk 本就 OK）；肩/胸/手指只做了 3°/5° 微动；`walk_cycle_v2` 仅是 `.work/` 验证件，未提升为交付动作。
- 连拍残余：垂手后宽裙片被手穿过（壳权重问题，非动作）；stride 300 需髋压低 34mm 有轻微下蹲感；修不了 GLB（交付 GLB 无 animations 字段，要导出时打 NLA 重导）；mm 数不跨件横比。

## 四、原件索引（`_archive/`，保号留档）

- [764-anim_playback_no_lift_2026-12-05.md](_archive/764-anim_playback_no_lift_2026-12-05.md)
- [765-anim_limits_usability_2026-12-05.md](_archive/765-anim_limits_usability_2026-12-05.md)
- [766-walk_regen_ik_2026-12-05.md](_archive/766-walk_regen_ik_2026-12-05.md)
- [768-walk_common_ground_2026-12-05.md](_archive/768-walk_common_ground_2026-12-05.md)
- [769-walk_metric_circular_2026-12-05.md](_archive/769-walk_metric_circular_2026-12-05.md)
- [770-walk_elbow_2026-12-05.md](_archive/770-walk_elbow_2026-12-05.md)
- [771-walk_arm_bind_and_strip_2026-12-05.md](_archive/771-walk_arm_bind_and_strip_2026-12-05.md)