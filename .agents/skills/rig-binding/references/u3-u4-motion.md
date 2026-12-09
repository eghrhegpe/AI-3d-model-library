# U3/U4 动作（局部→全身）：骨骼手术后必须重来

## 一条铁律

**骨长或骨位改过，动作必须重做。** 旋转量不变，但末端的位移 = 骨长 × 角。丛雨 `shin.L` 从 108mm 改到 355mm 后，原有 `walk_cycle_v2` 的落脚点全部错位，播放时脚插地或悬空。

判断方法：`walkgen` 后看落盘误差；>1mm 即说明动作与新骨长不匹配。

## 标准流程

```
python3 _rigcheck/run.py walkgen --blend <blend>    # 生成 walk_cycle_v2
python3 _rigcheck/run.py limits  --blend <blend>    # 膝/肘限位
python3 _rigcheck/run.py playback --blend <blend>   # 能不能播
python3 _rigcheck/run.py shots --blend <blend>      # 12 帧连拍验收
```

## 口径

| 项 | 值 |
|---|---|
| 世界轨迹 | 3 自由度 Gauss-Newton 反解 + 脚掌压平 |
| 共同地面 | `base = (mean(yL,yR), min(zL,zR))` |
| 量法 | 环形找段，`drop = max(...)` |
| 膝 / 肘区间 | **换件必须重跑 `limits` 现场取**，别抄别人的表：这是 rest 基准上的屈曲增量，四件实测区间见 `docs/765`、`766`（读数，不是阈值） |
| 行程 / 落盘误差 | 同上，读 `walkgen` 当次输出；判「动作与新骨长匹配」看落盘误差，判「走得像不像」看连拍 |

## 常见失败

| 现象 | 原因 | 处理 |
|---|---|---|
| 脚插地 / 悬空 | 骨长改了没重做 | 重跑 `walkgen` |
| 手放不到身前 | 骨长 198.7mm 的 `hand` 仍按旧动作 | 先重摆手骨，再重做 |
| 裙片被拖走 | 长壳没拆，权重被腿骨分食 | 回 U1 绑定前检查（拆件形态） |
| 手穿裙 | 手骨方向偏 61.7° | 重摆手骨 |
| 髋起伏 34mm 偏大 | 反解权重 | 调轨迹，非权重问题 |
| **读数说「步幅不等 / 脚悬空」** | 多半是量法：环形支撑窗口、bob 叠加的髋高公式（`docs/769` 两个坑） | 先换量法复核，再动动作 |
| **整段像跛脚** | rest 姿态本身左右不平（左脚靠后 78–103mm），不是走路曲线坏 | 先对 common ground 摆 rest（`docs/768`），再重生成 |
| **手臂像僵尸（肘零度）** | 上臂在摆、肘链没动（`docs/770`） | 补肘曲线，别只调上臂 |

## 限制

- 茉子 / 小春没有 `*_fk` 控制骨，套不上当前 `walkgen`（需要先补控制骨）。
- `walk_cycle_v2` 尚未替换 `walk_cycle`、未写 `asset.json`、未重导 GLB。

## 裙骨要动就得烘 action（2026-12-09 甜品店服）

glTF 不导约束，加完裙骨不烘 action，运行时它就是刚性跟随 pelvis —— 看着像"裙子里塞了块板"。
烘法：逐帧读两条大腿的前摆角（`atan2(v.y,-v.z)`，−Y 为前），`drive=max(0,-L,-R)`，
裙骨 `rotation.x = −min(amp, k*drive)`，再做 3 帧滑动平均压抖动。

幅度由**腰线渐变段的撕裂缝**卡死，不是随便给：
| 峰值 | walk_cycle 最坏 | idle 最坏 | 裙摆实测位移 |
|---|---|---|---|
| 6° | 6.40mm | 1.41mm | — |
| **8°（采用）** | **7.80mm** | 1.60mm | 前摆时摆线沿 Y 走 21mm |
| 10° | 9.79mm | 1.77mm | — |

gate 10.47mm，10° 只剩 6% 余量，再大就要动"腰线补环/加一圈边"才敢上。
注意：`walkgen` 若重跑会重写 action，烘好的裙摆会被冲掉，得重烘。

## DEF-only 骨架不能直接跑 `walkgen`（2026-12-09 制服实测）

`run.py walkgen` 的内部按 **Rigify 控制骨**找驱动源（`thigh_fk.L`），从交付 GLB 嫁接来的 **DEF-only 骨架（35 根 `DEF-*`，无 `*_fk` 控制链）**
会直接 `KeyError: 'thigh_fk.L' not found`，退出 2。两条出路：

1. 先补控制层（Rigify/ARP 生成），再 `walkgen`；
2. **首版验证用手写 action 驱动 DEF 骨**：对 `DEF-thigh.L/R`、`DEF-shin.L/R`、`DEF-upper_arm.L/R`、`DEF-spine.005`
   按正弦相位打 `rotation_euler` 关键帧（24 帧一循环、左右反相、小腿只取正相 отрезок），存成 `walk_cycle`。

实测这条能过闸：`bindgate G8 clip_motion OK｜clips walk_cycle｜DEAD 0｜SUSPECT 0`；
`playback --clip walk_cycle` → `ch=21 slot=… 腿=186.3 臂=81.2 脚摆=31.8 → PLAYS`。

但**数字绿不等于好看**：渲染 7/13/19 帧可见膝、踝、胯处**分件裂开**（袜子/鞋与小腿脱开、裙片与腿之间断缝）——
这是「松件分离 + 各件独立权重」的必然形态问题，解在 `u1d-part-join`（找开口环桥接/补重叠）或在关节处给相邻件留重叠带，
不在动作阶段调。

## walkgen 的骨骼命名前提（2026-12-09 实测）

`_rigcheck/run.py walkgen` 只认 Rigify 派生骨架：`DEF-foot.L/R`、`DEF-hand.*`、`thigh_fk.*`、`shin_fk.*`、`hips`。拿 mixamo 类骨架（`mixamorig:LeftFoot` 等）直接跑会 `KeyError: DEF-foot.L` 退出（exit=2）。

两种兜底：
1. 先做骨名映射层（mixamo → Rigify 语义）再跑 walkgen；
2. 自写 FK cycle：髋/膝/踝三关节正弦 + 抬髋补偿。实测踝/膝在**Z 轴**摆（X 轴是侧向），髋抬走**骨本地 Y**。24 帧 24fps、髋 ±24°、膝 0–38° 时脚底 z 落在 −7 … +33 mm（无 IK 必然有浮空/轻穿）。

## 非 Rigify 骨架的走循环：`fkwalk`（2026-12-09 落地）

```
python _rigcheck/run.py fkwalk --blend <件>.blend --write <件>_walk.blend --out <件>_walk.json
```

它做四件事，全部实测不猜：

1. **骨名族映射**（`_rigcheck/rig_names.py`）：`DEF-thigh` / `thigh_fk` / `mixamorig:{S}UpLeg` / `{S}UpLeg` 依次命中，`limits` 同源共用（此前 `limits` 对 mixamo 件报 `FROZEN` 就是没接这个）；
2. **逐骨摆动轴实测**：转 X/Y/Z 各 20°，看脚（或手）头的位移，取主轴 —— 本件腿/膝是 **Z**、髋抬是**骨本地 Y**、右臂是 **X**（左右骨 roll 不同，不能共用一套轴）；
3. **膝屈曲方向实测**：+10° 后踝向 −x 才算屈，否则取反；
4. 出 24 帧 cycle + 读数：脚底 z 区间、支撑相滑移、逐帧脚 x。

实测（茉子制服 ladder_v2 → fk_v3）：脚底 z **−29.3 … +26.6 mm**、支撑相滑移 **L 286 / R 198 mm**。

**定位**：FK 无 IK，滑移是结构性的 —— 这版只能当「摆动参考 / 姿态库」，做可行走动画要走 `walkgen`（Rigify）或加 IK/根运动。
**铰链符号（2026-12-09 已修）**：`anim_limits._hinge` 原取骨本地 X 列；Rigify 的 DEF 骨本地 X 恰好是铰链轴，混音骨的屈伸落在本地 **Z**，于是同一段动作被算成 `膝 −38..38`（LIMIT_VIOLATION）。改为**按语义给固定世界轴**：腿/脚 = 世界 Y（矢状面），臂 = 世界 Z（水平面），未命中回落本地 X。

修后同一件：`膝 0..38 / 肘 3..4 / 髋 −23..25 / 踝 −10..13 / LR −0.67 / 幅度 173mm / 骨长 0.00% → OK`；把骨名换成 `DEF-*` 族再跑一遍读数完全一致，说明两族等价。

### 支撑相锁定实测（2026-12-09，判"根位移补脚"不够用）

做法按 Kovar《Footskate Cleanup》phase 3/4 的退化形式：关节角不动，只把"支撑脚世界坐标不动"的差量反向写进 hips 位移（等价 Inverse Lock Bone 对无 IK 骨架的做法）。

实测（茉子制服 fk_v3，24 帧，脚底 z 原 −29.3…+26.6 mm、支撑滑移 L286/R198 mm）：

| 判站方式 | 支撑段滑移 | 逐帧修正量 |
|---|---|---|
| 取最低脚 | L258 / R251 mm | −179…+193 mm/帧 |
| 按 cycle 相位 | L190 / R189 mm | −50…+134 mm/帧 |

结论：**能做，但不该这么做**。修正量逐帧最大到 130–190 mm，等于把滑移原样搬到根上变成逐帧顿挫；而且这版走循环两脚都不离地（踝骨 z 26–57 mm 恒定、膝盖抬了脚也没清地），锁脚与摆腿互相打架。正确顺序是先修摆动清地，再走 IK。

### 2 骨解析 IK 的可达性（同一件实测）

大腿 205.7 + 小腿 229.2 mm → 腿长 434.9 mm；支撑段踝 x 跨度 300 mm。把踝钉在支撑段端点后，髋到踝距离最坏 **474 mm（超腿长 39 mm）**，L 侧 23/24 帧不可达、R 侧 4/24。

所以"根平滑 + 脚钉死"必须**先定脚的轨迹、再让根去够**（Kovar phase 3 的原意），不能反过来从 FK 反推根：步幅按腿长约束定（≤0.7 腿长/步），踝轨迹 stance 段恒 x、swing 段圆弧，逐帧解 2 骨 IK（膝盖极向量朝前），超可达就抬骨盆。这条路不需要 constraint、纯烘旋转，导出干净。
