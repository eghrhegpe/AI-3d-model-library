# 1117 · 多链 + inside collider 最小验证：链间不耦合、collider 会改写静息态（2026-12-07）

> 一句话：在同一 head 下加第二条链，第一条链垂落 **Δ=0.000 mm**（无 collider 时链间不耦合）；inside 球 collider **真生效**（末帧 8/8 关节留在球内，对照件全程在球外），但吸附把静息垂落改写——A 链 3D 垂落 158.26→193.46 mm、Y 向 118.22→68.32 mm，**collider 不是纯防穿开关**。
> 服役：证据
> 来源：本机实跑 `.work/t5_spring_multi_2026-12-07/`（2026-12-07，承接 `docs/1114` 最小件）
> 状态：2026-12-07 收口；实验件与脚本在 `.work`，不入库

## 一、样本与口径

| 样本 | 结构 |
|---|---|
| `single.vrm.glb` | 1 链 4 节（A，沿 +Z），无 collider |
| `dual.vrm.glb` | A + B 两链（同 head、参数相同、建向不同），无 collider |
| `dual_collider.vrm.glb` | 双链 + 1 个球 collider（挂 head，r=0.060 m，`inside=true`）+ 1 个 colliderGroup（两条链共享） |

- 帧数 **180**（静止 60 + 第 61 帧起 hips 绕 Z 阶跃 **20°** 后 120），步长 **dt=1/60 s**，node v22.23.4 / three 0.187.0 / three-vrm 3.6.1。
- 测量量定义：垂落 3D=`|tip@f60−tip@f0|`、Y 向=`(y@f0−y@f60)`；穿透=`r−|tip−center|`，**正值=在球内**。
- 参数：stiffness 0.3 / dragForce 0.5 / gravityPower 1.0 / gravityDir [0,−1,0] / hitRadius 0.01。

## 二、链建向与重力夹角（先验，决定哪条读数成立）

| 链 | 建向 d | 与重力 g=[0,−1,0] 点积 | 夹角 | 垂落读数 |
|---|---|---|---|---|
| A | [0,0,1] | 0.000000 | **90.0°** | **成立**（垂直重力） |
| B | [0,−0.7071,0.7071] | 0.707107 | **45.0°** | 仅参考（沿轴分量被方向归一化吃掉） |

A vs B 夹角 45.0°。这条先验来自 `docs/755 §7.6.8`，本次用点积复核。

## 三、三个读数

**(a) 单链 vs 双链：A 链 tip 垂落**

| 链 A | single | dual | Δ（dual−single） |
|---|---|---|---|
| 3D 垂落 mm | 158.260 | 158.260 | **0.000** |
| Y 向垂落 mm | 118.219 | 118.219 | **0.000** |

（B 链伴生：3D 83.464 mm / Y 34.515 mm，因 45° 部分共线仅作参考。加链不改另一条链＝无 collider 时链间不耦合。）

**(b) collider 开启后穿透深度（`dual_collider`，r=60 mm，center=head）**

| 链 | 最小 mm | 均值 mm | 最大 mm | 首次进入帧 | 稳定帧 | 末帧 mm |
|---|---|---|---|---|---|---|
| A | −101.245 | **+6.663** | +13.820 | f2 | f4 | +7.308 |
| B | −80.692 | **+7.018** | +29.183 | f1 | f63 | +7.329 |

逐关节检查：**末帧 8/8 关节全部在球内**（`anyOutsideFinal=false`）；全程最浅 −101.245 mm 出现在 f0 静止初始位（rest 本就伸在球外），随后被吸附拉回。

**(c) 无 collider 对照（`dual`）同口径**

| 链 | 最小 mm | 均值 mm | 最大 mm | 首次进入帧 | 末帧 mm |
|---|---|---|---|---|---|
| A | −101.245 | −54.048 | −39.591 | 无 | −53.725 |
| B | −80.692 | −51.753 | −39.582 | 无 | −51.833 |

对照件全程在球外，从未进入球内。

## 四、解析层证据（collider 不是「写了没生效」）

| 样本 | JSON 链数 | 引擎 joint 数 | collider | group |
|---|---|---|---|---|
| single | 1 | 3 | 无 | 无 |
| dual | 2 | 6 | 无 | 无 |
| dual_collider | 2 | 6 | **1 个**：node=head，sphere，offset [0,0,0]，**radius 0.060，inside=true** | **1 个** `root_group`，两链均引用 |

（4 节链 → 引擎 3 个 pair 是配对口径，非丢骨；JSON 写死值与本引擎读回值交叉核对一致。）

## 五、判读

1. **链间不耦合**：无 collider 时加第二条链，第一条链垂落 Δ=0.000 mm——多链要靠 collider/自身碰撞才产生耦合。
2. **collider 真参与积分**：同构造对照末帧 tip 在球外（−52～−54 mm），碰撞件末帧 8/8 关节在球内（+7.3～+15.3 mm），反向印证吸附约束生效。
3. **collider 改写静息态（本次最重要的新读数）**：开 collider 后 A 链 3D 垂落 193.455 mm（无 collider 158.260）、Y 向 68.319 mm（无 collider 118.219）；B 链 Y 向垂落变 −16.695 mm（tip 被吸到球心上方）。所以 collider 参数不是「开/关防穿」，而是会移动平衡位置——调参时不能只盯穿模。

## 六、局限

1. 单半径、单参数剖面；未做「半径/刚度/inside 开关」的梯度分离，吸附力大小不可外推。
2. inside 语义是「把骨留在球内」的吸附（`docs/755 §7.6.7`），**不是防穿墙**；本读数不能当「裙摆穿腿修复」证据。
3. 单次 20° 阶跃、180 帧；未测长帧次 / 多链串联 / capsule 与多 collider 叠加。
4. 无头、无渲染：只量骨节点世界坐标，未看观感；未采蒙皮顶点。
5. 穿透定义以「tip 到球心距离」为准；球心在 head，链根到球心距离随骨长变化，读数里已注明 f0 rest 初始位在球外。

## 七、复现命令

```bash
cd /home/user/dev/AI-3d-model-library/.work/t5_spring_multi_2026-12-07
python3 build_glb.py          # 组装 single / dual / dual_collider 三个样本
/opt/nodejs/22/bin/node measure.mjs   # 解析层 + 180 帧读数（summary/readout/series）
```

读数文件：`summary.json`、`readout_{single,dual,dual_collider}.json`、`series_{single,dual,dual_collider}.csv`；两次重跑读数一致。
