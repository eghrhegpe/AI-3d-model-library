# 764 · 抬脚动画为什么感人：三件交付件存盘在 IK 模式，走路只动手不动腿（2026-12-05）

> 一句话：新增 `anim_playback.py`，**按存盘状态把 idle/walk 真播一遍**再量腿/臂/脚摆。六件交付件恰好对半分：`IK_FK=1.0` 的茉子/小春/莲，`walk_cycle` 脚摆 **86~131mm**（脚真抬了）；`IK_FK=0.0` 的丛雨/芳乃/芦花，脚摆 **0.0mm、腿 8.5~21.7mm、臂 24~30mm**——即「走路时手在摆、腿在原地」。修法是把 IK_FK 四个开关置 1.0 并改 slot 名，三件复测脚摆升到 **83.8 / 121.7 / 143.1mm**。
> 服役：现役
> 来源：本机实跑（Blender 5.2.5）+ 6 件交付 `.blend`
> 状态：12-05 建

## 一、问题：没人验「播出来是什么样」

`asset.json` 记着 5 段动作名，`docs/102` 也写着「打键前先设 `IK_FK=1.0`，否则 Rigify IK 吞 FK 键 → 假动画」，但链路里**没有任何一步读播出来的结果**。`probe_deform` / `controls` 量的是「摆一根骨、网格撕多少」，不是「这段动作播到第 40 帧时脚在哪」。

于是「部分模型抬脚感人」一直只能靠眼睛吵。`anim_playback.py` 把这件事变成三个数：**腿顶点最大位移 / 臂顶点最大位移 / 脚骨 z 摆幅**，再给判定。

判定四档（`verdict()`，测试钉住）：

- `DEAD`：腿臂都 <1mm —— 完全没动（slot 绑不上、或整段被别的层盖住）；
- `ARMS_ONLY`：臂动、腿 <1mm —— 上下半身脱节；
- `NO_LIFT`：腿在动但**脚不离地 <5mm** —— 走路的头号「感人」形态；
- `PLAYS`：真动了。

## 二、读数：六件恰好按 IK_FK 对半分

| 资产 | 骨架 | IK_FK 存盘 | walk 腿 | walk 臂 | **脚摆** | 判定 |
|---|---|---|---|---|---|---|
| 千恋万花-丛雨 | Congyu_Rig | **0.0** | 21.7 | 30.0 | **0.0** | NO_LIFT |
| 千恋万花-朝武芳乃 | RIG-Fangnai_Sym_Rig | **0.0** | 11.3 | 19.8 | **0.0** | NO_LIFT |
| 千恋万花-马庭芦花 | Luhua_Rig | **0.0** | 8.5 | 24.1 | **0.0** | NO_LIFT |
| 千恋万花-常陆茉子 | RIG-Matsuri_Tripo_Rig | 1.0 | 321.2 | 137.3 | 131.0 | PLAYS |
| 千恋万花-鞍马小春 | Koharu_Tripo_Refit_Rig | 1.0 | 381.3 | 159.4 | 86.0 | PLAYS |
| 永不枯萎…-莲 | Lian_Rig | 1.0 | 358.1 | 137.6 | 115.2 | PLAYS |

`IK_FK` 与「脚摆」是 1:1 的：**存盘 0.0 的三件脚摆精确 0.0mm**。这就是「部分模型」的来源——不是权重差异，是那三件存盘时停在 IK 模式，而 `walk_cycle`/`idle` 打的全是 `thigh_fk/shin_fk` 这类 FK 键，被 IK 链整段吞掉；剩下的 8~30mm 位移来自躯干和手臂（`torso`、`upper_arm_fk`），所以看上去「上半身在走、下半身站桩」。

顺带一条：三件的 action slot 标识符是 `OBMatsuri_Rig`（茉子的骨架名），`target_id` 已悬空。`riglib.bind_action` 的单 slot 兜底能绑上，但这是靠兜底活着——一旦文件里多一个 slot（相机、道具），兜底失效就整段播不动。

## 三、修完的读数（`--fix`，另存 `.work/animfix/*.ikfk1.blend`）

| 资产 | 改前脚摆 | 改后脚摆 | 改后腿 | 改后判定 |
|---|---|---|---|---|
| 丛雨 | 0.0 | **83.8** | 343.6 | PLAYS |
| 芳乃 | 0.0 | **121.7** | 357.4 | PLAYS |
| 芦花 | 0.0 | **143.1** | 376.3 | PLAYS |
| 茉子 / 小春 / 莲 | 131.0 / 86.0 / 115.2 | 不变 | — | 只改名 slot（`OB<骨架名>`），读数逐位不变 |

`--fix` 只做两件可逆的事：`IK_FK` 四个开关置 1.0（属性随文件保存）、slot 标识符改成 `OB<骨架名>`；**必须显式给 `--write`**，绝不原地覆盖交付件。

## 四、踩过的三个坑（都写进测试守卫）

1. **NLA 不静音 ⇒ 两段 clip 量出同一组数**。交付 blend 里还叠着 `afraid/agree/angry_retarget` 的 NLA 轨，静音前 idle 与 walk 的腿/臂读数**逐位相同**（375.9 / 89.2），全是 NLA 在盖。
2. **`clear_pose` 默认把四元数骨改成 XYZ** ⇒ `rotation_quaternion` 通道当场失效，全 0 假读数。`riglib` 文档里明写着这条（2026-11-28 小春踩过），今天又踩一次；播动画必须 `keep_mode=True`。
3. **rest 快照被上一段 clip 的末帧污染** ⇒ 腿读数虚高 375mm。清姿态要在取 rest **之前**，且清完要重新 `bind_action`（slot 对象会失效）。

## 五、边界（别把这张表当结论用过头）

- **修不了 GLB**：`bind_koharu_obj8k.glb` 里 `animations` 字段根本不存在（75 节点、0 通道）。交付 GLB 是静态模型，动作只在 `.blend` 里。要出会动的 GLB，得在导出时把 NLA 打上并重导。
- **不解释权重撕裂**：丛雨抬腿 60° 时两端都是 foot/toe 的边最大拉伸 35.35mm（芦花同条件 0.00mm），脚不是刚体——那是权重渗漏，与本篇的 IK 模式问题正交。
- **不作跨件横比**：各件骨架轴向不同源，mm 数只能自己跟自己比（`762` 同款边界）。
- **`NO_LIFT` 不等于动作错**：idle 本来就不该抬脚；判据只对「有腿通道」的 clip 生效（`idle` 20 条通道全是上身骨，走 `PLAYS`）。

## 六、复现

```bash
BL=/home/user/opt/blender-5.2.5-linux-x64/blender
python _rigcheck/run.py playback --blend "<件>.blend" --clip idle,walk_cycle
# 修（另存，不覆盖）
python _rigcheck/run.py playback --blend "<件>.blend" --fix \
    --write "<件目录>/.work/animfix/<name>.ikfk1.blend"
python _rigcheck/tests/test_anim_playback.py     # 27 项纯函数/源码守卫
```
