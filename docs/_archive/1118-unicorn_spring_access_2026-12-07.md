# 1118 · 常服件 spring 接入：能导出、能摆动，但人形驱动传不到链（2026-12-07）

> 一句话：独角兽常服件**骨架在、VRM 1.0 能导出、spring 链能摆**；但导出后 humanoid 链（`hips.001→spine→head.001`）与变形链（`DEF-spine…006→SPR-hair`）**并行不共祖**，转 humanoid head 链位移 **0.000 mm**，直接转 `DEF-spine.006` 才 **13.60 mm**——当前资产不具备「真实发/裙 spring 接入」条件，只完成骨级 demo + 40 顶点权重迁移。
> 服役：证据
> 来源：本机实跑 `.work/t5_unicorn_spring_2026-12-07/`（2026-12-07，源件 `.work/unicorn_bind_4k_2026-12-07/stageB.blend`，只读）
> 状态：2026-12-07 收口；原资产未改（mtime 未变），实验件在 `.work`，不入库

## 一、资产判定（先判能不能接）

| 项 | 读数 |
|---|---|
| 骨架 | 2 个：`Metarig`（158 骨）、`独角兽_Rig`（501 骨，其中 **73 根 DEF**） |
| 网格 | 133 个，**仅 `Body` 为真蒙皮**（27,676 顶点 / 73 顶点组 / 非零权重率 1.0000 / 1 材质）；其余 132 个是 WGT 权重辅助壳 |
| 发/裙/布 | **独立壳 0、次级骨 0**（无 hair / skirt / cloth 骨） |
| 头骨 | `DEF-spine.006`（spine 链末端叶骨，世界头点 z≈0.798 m），拓扑取自 `rig.data.bones` 实测，不是按名字猜 |

结论：能挂链，但挂上去只是「冠部代理链」；**不是**真实发束/裙片。

## 二、做了什么（全部在工作副本上，原资产只读）

1. 建 4 节链 `SPR-hair.01…04`（挂 `DEF-spine.006`，节点落在发梢区上方）。
2. 最小权重迁移：选 40 个冠部顶点，把头部骨权重的 **30%** 转给链根 —
   `.006` 权重和 35.2458 → 24.6720；`SPR-hair.01` 0 → 10.5737（守恒，比值 ≈0.300）。
3. 导出 VRM 1.0：`unicorn_spring.vrm.glb`（15,948,092 B）；另生成去纹理副本 `unicorn_spring.notex.vrm.glb` 供 node 无头读（Node 无纹理解码器，原图保留在交付件里）。
4. 导出后从 GLB JSON 读回核对：humanoid **15/15**、1 链 **4 关节**、参数 stiffness 0.30 / dragForce 0.50 / gravityPower **1.0** / hitRadius 0.010 / gravityDir [0,−1,0]，4 节链骨都在蒙皮关节表里。

## 三、运行时读数（dt=1/60，共 240 帧）

| 段 | 驱动 | 测量 | 结果 |
|---|---|---|---|
| A 静止 60 帧 | 无 | tip 垂落 | **132.41 mm**（Y 向 106.13 mm） |
| B 人形阶跃 | humanoid `head` 绕 Z +20°（f60） | 链祖先位移 / tip 位移 | 祖先 **0.000 mm**；tip **4.36e-11 mm**（≈0） |
| C 直接驱动 | `DEF-spine.006` 绕 Z +20°（f180） | tip 峰值 / 最终 | **13.60 mm @f188**；最终 12.40 mm（Y 2.33 mm），收敛 f185 |

无 NaN、无爆炸；引擎 joint 3 对（4 骨）。

## 四、网格是否真的跟着动

- **Blender 静态蒙皮口径：是。** 转链根骨 20° 后，迁移组 40 顶点里 **39 个位移 >0.5 mm**（均值 **2.22 mm**、最大 **4.94 mm**），未迁移对照组 0.00 mm（读数 `logs/verify5_mesh.json`）。
- **引擎内：未证实。** three-vrm 无头只采了骨节点世界坐标，**没有采蒙皮顶点**；不能把骨头位移当网格形变。

## 五、阻塞点（架构性，不是脚本 bug）

导出件里两套层级并行：

- humanoid 链：`hips.001 → spine → head.001`（引擎驱动这套）
- 变形链：`DEF-spine → … → DEF-spine.006 → SPR-hair.01…04`（网格权重在这套上）

Rigify 的 ORG→DEF 约束/驱动链在 glTF 导出后丢失，所以转 humanoid head 传不到 DEF 骨，链根位移为 0。次要问题：人形骨自动映射有手指/头颈错配（本次靠人工核对 15/15 才过）。

复现命令：

```bash
BL=/home/user/opt/blender-5.2.5-linux-x64/blender
WD=/home/user/dev/AI-3d-model-library/.work/t5_unicorn_spring_2026-12-07
$BL -b --python $WD/scripts/inspect1_asset.py -- <原 stageB.blend> $WD/logs/inspect1_snapshot.json
$BL -b --python $WD/scripts/build2_chain.py
python3 $WD/scripts/readback3_glb.py && python3 $WD/scripts/strip4_notex.py
cd $WD && /opt/nodejs/22/bin/node scripts/measure4.mjs
$BL -b --python $WD/scripts/verify5_mesh.py
```

## 六、换什么条件可能通

1. 链挂到 humanoid 映射骨同一子链下（或在引擎侧把链根重挂到 humanoid head 的 raw 骨），补齐 ORG→DEF 驱动。
2. 拆独立发/裙壳，逐束建多链 + 碰撞体（本件无壳、无次级骨，这是前置工程）。
3. 运行时补蒙皮顶点采样，才能判「视觉上真的动了」。
4. 修人形骨映射表（手指/头颈错配）。

## 七、局限与置信度

1. 单链 4 节、无碰撞体、无多链耦合；只验「导出→读回→骨位移」链路。
2. 权重只迁了 **40 个代理顶点**（占 27,676 的 0.14%），不是发束/裙片。
3. 引擎内未验网格形变（只验 Blender 静态蒙皮）。
4. 去纹理副本只用于 node 读回，不代表 MToon/材质链路已验。

**置信度：高**（阻塞点由两段对照实测确认：humanoid 驱动 0.000 mm vs DEF 驱动 13.60 mm；资产无发/裙骨为盘点读数）。**高置信只覆盖「本机这批资产当前接不上真实发/裙 spring」这一结论**，不代表该资产无法做 spring——补齐第六节的壳与驱动后可重测。
