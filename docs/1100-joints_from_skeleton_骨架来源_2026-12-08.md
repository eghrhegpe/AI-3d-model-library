# 1100 · 用现成骨架顶掉 ARP AI exe：joints_from_skeleton 与三资产对拍

> 一句话：把 `smart_metarig` 的关节来源从「调 ARP AI 推理 exe」换成「读现成 Tripo 骨架」，三件资产实测管线全通、与 ARP-exe 逐骨差 45–62mm（最坏在脚踝/指尖）；但这只覆盖「有骨架 FBX 的件」（树上仅 3 件），无骨架件这条路救不了。
> 服役：现役
> 来源：本机实跑（朝武芳乃/丛雨/常陆茉子 三件，Blender 5.2.3 + ARP AI 1.22）
> 状态：12-08 建；仅换关节来源、权重/动作未动

## 一、为什么做、做到哪

绑定链首选摆位路线是 `smart_render → smart_joints → smart_metarig`，其中**只有 `smart_joints` 会启动
`AutoRigPro\AI\inference\*.exe`**——这是绑定侧唯一一处硬依赖付费 ARP 软件的地方（`u2-bind-core` §两条摆位路线）。
`smart_metarig` 只吃一个 `joints.json`（ARP 帧 + 17 个固定 key），所以只要把「关节从哪来」换掉，
ARP 就能从交付路径退出。新工具 `joints_from_skeleton.py` 干的就是这件事：读一个现成骨架（Tripo FBX 的
41 骨），按「子骨 head = 关节」映射成 `joints.json`，不再起 ARP exe。

跑法（换掉 `smart_joints` 那一步，其余不变）：

```
blender -b --factory-startup -P _rigcheck\joints_from_skeleton.py -- ^
    --obj <mesh.obj> --fbx <rig.fbx> --out joints.json [--diag diag.json]
blender -b --factory-startup -P _rigcheck\smart_metarig.py -- ^
    --in <mesh.obj> --joints joints.json --out stageA.blend --drop-face
```

## 二、实测（3 件，同走 smart_metarig，骨架来源 vs ARP-exe AI 关节）

| 资产 | 关节到网格 中位/最大 | 管线（metarig 无缺骨/报错） | A/B 最大骨位差 | 最大差落在 |
|---|---|---|---|---|
| 朝武芳乃-校服 | 13.8 / 37.0 mm | ✅ | 45.5 mm | foot.L |
| 丛雨-和服 | 4.7 / 26.7 mm | ✅ | 61.5 mm | foot.L |
| 常陆茉子-校服 | 11.2 / 38.0 mm | ✅ | 58.7 mm | foot.R |

关节到网格 >20mm 的只有 pelvis/neck/thigh（本就埋在体内）与 head_tip（贴网格顶），属正常。
**与 ARP-exe 的质量差集中在四肢末端（脚踝、指尖），躯干/肩肘腕多在 15–40mm**——同 `docs/103` 说的
ARP 对 GT 30–45mm 一个量级，Tripo 骨架略糙一档。

## 三、三个踩过、踩错很贵的坑（新工具已内建处理）

1. **别猜 euler 顺序对齐帧**。`rotation_euler=(90,0,90)` 的实际矩阵不是手推的 `Rz@Rx`。正解：把 OBJ 按
   `smart_metarig` 同款流程导入，用同一批顶点「旋转前/后」世界坐标做 **Kabsch 刚体拟合**（拟合残差实测
   0.000mm），再套到关节上。跨资产稳（本次 3 件拟合残差均 0.000mm）。
2. **Tripo 的 `Head` 骨很短**，其 tail（z≈0.81）不是头顶，直接用会让脖/头链短一截（实测差 169mm）。
   改用**网格顶 z2 + 颈 xy** 当 head_tip，差值降到 ~56mm。
3. **左右不能自作主张翻**。Tripo `L_*` 在 stageA 帧落 −X，恰是 GT 的 `.R`（和 ARP 的 "left" 同一个坑）。
   所以 Tripo-left 要直接放 json `left_*`，让 `smart_metarig` 内部那次 swap 去落到 `.R` 骨——
   多翻一次会整条肢体镜像（实测差 510mm）。

## 四、硬边界：只覆盖「有骨架的件」

树上 12 个资产里**只有 3 个带骨架 FBX**（上面这 3 件）。其余 9 件（混元件等）**没有骨架可读**，
这条路不适用——要脱 ARP exe 只能上**骨架预测模型**（SkinTokens，需 ≥14GB 显存，`docs/1013`/`docs/1060`），
或用 `smart_metarig` 的手写摆位回退（`stageA_place.py` 那路）。这与 `docs/1013 §十` 定调一致：
模板法（ARP/Rigify）是单件人形的正解，神经法解决的是「没有骨架」。

## 五、复现

- 纯逻辑单测：`python _rigcheck\test_joints_from_skeleton.py`（20 项，系统 python，无 bpy）。
- 三件对拍脚本与读数本次留在会话 scratch（`_tmp_jointslice/`，`gitignore` 忽略）；复现按上面跑法逐件跑，
  再 `smart_render + smart_joints` 出 ARP 基线，用 `compare_two` 逐骨比。
- 关节到网格距离：`joints_from_skeleton.py --diag` 直接给每个关节的 `closest_mm`。
