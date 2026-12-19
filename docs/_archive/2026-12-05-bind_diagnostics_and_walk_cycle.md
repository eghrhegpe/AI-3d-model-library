# 绑定诊断、权重修护与步态重生成合卷（2026-12-05）

> 主张：12-05 绑定/动作线合卷：权重探针改转骨动态+方位覆盖，角色本件修补把 EXPOSED 12→6；走路假动作根因是 IK_FK=0 吞 FK 键，按世界脚轨迹重生成后四件落脚误差 ≤0.5mm。

> 类型：实测
> 前提：774–791、764–771 原篇与四件 Rigify 件实测（Blender；`.work/animfix/*_walkik.blend`）；原件在 `_archive/` 保号。
> 证据：18 件绑定诊断总览与 7 件步态总览；`tests/test_anim_playback.py` 27、`tests/test_anim_limits.py` 10+4、`tests/test_anim_walkgen.py` 相位 5+约束 3+守卫 8。
> 边界：不借件修补已到本件上限（前臂/躯干无几何可捞）；`walk_cycle_v2` 仍为 `.work/` 验证件，未替换交付动作、无 root motion；只覆盖四件 Rigify 件。
> 服役：证据
> 状态：2026-12-05 落地；2026-12-17 两卷合一，原件入 `_archive/` 保号。

## 一、绑定诊断、权重修护与闸门接线（774–791）

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 774 | 权重探针改动态 | misbind 欧氏距离在 T-pose 结构性放行；改「转骨 20° 看谁真动」：丛雨 hand.L purity 40.8%（1039 点主导骨 thigh.L）、莲 100% |
| 775 | `status.json` schema | 六条可变性轴共同出口此前无 schema；现从产物反推字段契约，未知键即违规 |
| 776 | 闭合壳测量 | 该资产 0 个闭合壳（48 壳全带边界边）；合并体射线奇偶穿 6 层、单壳失效；退距离口径四件 73 根 DEF 骨全在内、最浅 49mm（芳乃 shoulder.R） |
| 777 | 整件生成表情预算 | 单网格+单 atlas 只能口型+假眨眼；真开合眼须准入时要求独立眼部 UV 区，`run.py eyeprobe` 一条命令验 |
| 778 | 缠绕数可加性 | 不必真 hide：w=Σw_piece；GWN 下芦花手骨 0.89（袖里有手），丛雨 −0.03 / 芳乃 −0.34 / 莲 −0.02（手骨在几何外），丛雨脚 0.01 |
| 779 | 手臂扫缠绕数 | 8 条手臂仅芦花左臂包住手（t=+1.35 仍 0.84），其余 7 条 t≈+0.3 掉 0——袖子没盖过手；丛雨袖是开口薄片 |
| 780 | 芳乃局部翻面 | t=+0.8 的 w=−1.03 源于片内局部翻面（整片翻转 0）；`recalc_face_normals` 翻 661/48,512 面压到 −0.30，仍 <0.5——确实没袖子 |
| 781 | 生成块进 CI | 三次 CI 红两次是生成块漂了（README 索引/016 计数/根 README）；文档写 `table --check` 但 argparse 不认 → 修正并进 CI |
| 782 | 方位覆盖判据 | `bone_inside` 误判丛雨 hand.L −231.4mm→OK（半径 50mm 内 0 顶点、26 向射线 19 向打空）；改方位覆盖：丛雨 hand.L 0.42/forearm 0.08，芦花 hand.L 1.00；四件 EXPOSED 12/0/2/4 |
| 783 | 椭圆管补皮 + walk 修正 | 沿骨链扫 72 顶点椭圆管补上：丛雨左臂 cover 0.42/0.08→1.00/0.92/1.00，walk w 0→0.92–0.99；`--walk arm` 原来肘→指尖直线插值，弯臂中段偏 70mm，改后莲 0.6–0.8 才断 |
| 784 | 臂段密度盘点 | 骨轴 85mm 内：丛雨上臂 433(L)/929(R)、前臂 29/52、手 34；方位桶上臂「[##........##]」只建一半（右 0.92 / 左 0.33）——手臂只建到肘 |
| 785 | DEF-hand 骨长根因 | 丛雨 DEF-hand 198.7mm vs 芦花 57.0mm（3.5×）——「手周围没点」与「借来的手变大 3.5 倍」同源；镜像右上臂 0.33→0.92，借芦花前臂+手 cover 全 1.00 但成巨手 |
| 786 | 不借件修补上限 | 仅本件镜像右上臂（upper_arm.L 0.33→0.92）+ 五指质心重摆 DEF-hand（198.7→107.7mm、方向 61.7°、缩放 0.542）：hand.L 0.42→0.67、EXPOSED 12→9；前臂/左小腿本件无几何可捞 |
| 787 | 腿部镜像修补 | 右腿 55mm 内 1,429 顶点/2,355 面镜像到左：shin.L 0.42→1.00、foot.L 0.42→1.00，EXPOSED 9→6（余 4 根前臂+2 根躯干半包可接受） |
| 788 | cover 可见性修正 | `bone_cover` 原不看可见性，裙/发/对侧腿被算进同一圆柱；`COVER_REV=2` 补隐藏跳过与区间隔离 |
| 789 | 拆件规范有闸门无 | `1003` 只许两条正当理由且反对 100+ 件乱拆，但 status_schema/asset.json/glb_gate 无 parts/split 字段，该拆未拆仍 PASS |
| 790 | 拆件闸门接首屏 | `checks.split`/`reports/split/<资产>.json` 缺失→`SPLIT_UNKNOWN`；`MONOLITH`→`SPLIT_BLOCKED`（优先形变）；`PARTIAL` 在形变绿时 `SPLIT_PARTIAL`；丛雨/芳乃/芦花从 PASS_WITH_LIMITS 掉到 SPLIT_BLOCKED |
| 791 | 验收图规范 | 四视 rest 骨架图 + 12 帧侧面连拍为标准件；机位/光照/分辨率/骨管空间/判定项全固定，禁止 rest 骨架叠 pose 网格类假象 |

### 二、诊断与修补主线

1. **判据纠偏**（774/776/778/779/780/782/788）：T-pose 距离放行→转骨 20° 动态验证；无闭合壳→退距离口径+GWN 缠绕数（可加性免 hide）；`bone_inside` 误判→方位覆盖；`bone_cover` 加入隐藏/区间隔离（COVER_REV=2）。
2. **根因与修补**（783–787）：手臂只建到肘且仅半边方位；丛雨 DEF-hand 198.7mm 是芦花 3.5 倍，导致手周围无顶点/借件成巨手；本件镜像右上臂 + 五指质心重摆（107.7mm），再镜像右腿，EXPOSED 12→9→6；本件天花板由前臂/躯干无几何决定，不借件不硬凑。
3. **契约与闸门**（775/781/789–791）：`status.json` schema 未知键违规；生成块进 CI 并纠正 `table --check` 误记；拆件闸门接首屏（SPLIT_BLOCKED 优先于形变）；验收图固定四视 rest+12 帧侧拍规范。

### 三、验证与遗留

- 验证入口：`misbind_audit`、`bone_cover`（COVER_REV=2）、`run.py eyeprobe`、拆件闸门（checks.split / reports/split）、`table --check` CI 守卫。
- 遗留：丛雨前臂/左小腿/躯干无几何可捞，EXPOSED 6 中 4 根前臂+2 根躯干半包；不借件前提下需新几何或重生成；`hand.L` 重摆后 0.67 仍未到 1.00；拆件闸门下三件标 `SPLIT_BLOCKED`，待按 1003 规范真拆或补正当理由。

## 二、走路动画诊断与 walk_cycle_v2 重生成（764–771）

- **`anim_playback`**（764）：按存盘真播，量腿/臂顶点最大位移与脚骨 z 摆幅，四档 `DEAD / ARMS_ONLY / NO_LIFT / PLAYS`。六件按 `IK_FK` 1:1 对半分：`IK_FK=0` 的丛雨/芳乃/芦花脚摆精确 0.0mm（`walk_cycle` 打的是 FK 键，被 IK 链吞掉，只剩 8–30mm 躯干/手臂位移），`=1` 的茉子/小春/莲脚摆 86–131mm。`--fix` 把四个开关置 1 并改 slot 为 `OB<骨架名>`（另存，不覆盖），修后脚摆 83.8/121.7/143.1mm。三坑写进测试：NLA 不静音会让两段 clip 读数逐位相同；`clear_pose` 默认改四元数骨为 XYZ；rest 快照被上一段末帧污染。
- **`anim_limits`**（765）：先幅度后角度，避免 13mm 抖动被算成膝 -5° 反关节。原件 `afraid/agree/angry` 六标记点最大偏离 0.0mm = 定格姿势；`idle` 只有 3–9mm 髋部微晃（`NEAR_STATIC/FROZEN`）；`walk` 三坏三好与 764 分界重合。修好 IK_FK 后膝 0..25、髋 -34..32、相位 -0.68、骨长 0.00%，**不存在角度限定问题**，真问题是动作集太薄（5 段里 3 段是姿势）。另一坑：取 rest 前必须摘掉 action（否则同条 walk 从 0..25° 漂成 -25..25°）。
- **边界**：`NO_LIFT` 对 idle 无意义；工具抓「不可能」不抓「丑/僵硬/滑步」；阈值宽；不替代引擎 humanoid 限位。

### 二、`walkgen` 重生成：从 64.4° 俯冲到可用循环

| 阶段 | 改动 | 结果 |
|---|---|---|
| 初版（766） | 相位→世界脚轨迹，3 自由度 Gauss-Newton IK（膝方向符号探测 + 同侧钳制）；脚掌压平；髋 8/6mm 起伏 | 脚掌俯仰 64.4° → 0.5° 内；膝 0..40°、骨长 0.00%；但 CV 10–38%、左右触地差 9.7–10.8mm |
| 共同地面（768） | 先量 rest：四件左脚比右脚靠后 78–103mm、高 29–75mm（放松站姿），旧版把跛脚写进循环；改 `base=(mean(yL,yR), min(zL,zR))` 共用中线+地面 | CV 全降到 3%；触地高差 ≤0.3mm；四并列坑：腿长取髋→脚实测距离（半长骨 258 vs 实际 502mm）、直腿位用屈膝种子重解、解算期 `ad.action=None` 两段式打键（否则存盘错 18.5mm）、先解腿再压脚并补解一次；`--smooth` 默认 0；落盘不恢复 NLA 静音 |
| 读数纠偏（769） | 支撑窗口环上跨帧 0 要首尾相接（否则右腿行程读成 250 假值）；bob 峰值并入 drop 公式（否则脚悬空 8mm） | 四件 291.7/291.7 完全相等；落盘误差 ≤0.5mm；CV 0.0–1.3%；`glb_export` 后 `glb_anim_peek` 直读 219 通道/61 帧（交付 `bind_koharu_obj8k.glb` 是 0 通道） |
| 手臂（770） | 逐轴 +10° 测轴：上臂 X 摆动、肘屈 = `forearm_fk.X`；rest 肘已 63° 不能拉直，叠 8° 基础 + 6° 随摆 | 四件肘 8..14°，GLB 里 `DEF-forearm.L` 74.1°→77.1° |
| 连拍纠偏（771） | 正交侧面每 2 帧渲 31 帧拼连拍；bind 肘角四件差 60°（63.1/34.6/7.2/1.7），判据改**绝对角** (0,158)；莲 T-pose 手高 762=肩高 758，加 `--arms-down auto` 二分降手；轴探测 `probe_axis(kind)`；加 `--lean 3`/`--chest-twist 5` | 四件行程 291.7/291.7、CV 0.0–1.3、绝对肘 25..31、膝 3..56、判定全 OK |

复现：`run.py playback --blend ... --clip idle,walk_cycle [--fix --write ...]`；`run.py limits --blend ... [--clip walk_cycle --strict]`；`run.py walkgen --blend ... --write ... --stride 300 --lift 60 --elbow 25 --arms-down auto --lean 3 --chest-twist 5`。测试 `tests/test_anim_playback.py`（27）、`tests/test_anim_limits.py`（10+4）、`tests/test_anim_walkgen.py`（相位 5+约束 3+守卫 8）。

### 三、未解决与边界

- 无 root motion：进引擎需按 291.7mm/2s 平移角色；只覆盖四件有 `*_fk` 控制骨的 Rigify 件（茉子 67 骨/小春 222 骨套不上，现有 FK walk 本就 OK）；肩/胸/手指只做了 3°/5° 微动；`walk_cycle_v2` 仅是 `.work/` 验证件，未提升为交付动作。
- 连拍残余：垂手后宽裙片被手穿过（壳权重问题，非动作）；stride 300 需髋压低 34mm 有轻微下蹲感；修不了 GLB（交付 GLB 无 animations 字段，要导出时打 NLA 重导）；mm 数不跨件横比。

## 三、原件索引（`_archive/`，保号留档）

- [`2026-12-05-bind_diagnostics_repair.md`](_archive/2026-12-05-bind_diagnostics_repair.md)
- [`2026-12-05-walk_cycle_regeneration.md`](_archive/2026-12-05-walk_cycle_regeneration.md)
