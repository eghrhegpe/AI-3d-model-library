# 1111 · DeepSeek 娘配骨盘点：权重到底分给了谁（2026-12-07）

> 一句话：**mixamo 骨架 67 骨、54 根分到权重、13 根零权重；头发 58% 挂头 / 29% 挂 Spine2，裙子 96% 挂 Hips，全件无肢端串扰，但「过归一」与 4 骨截断风险确实存在。**
> 服役：现役
> 来源：`upstream/DeepSeek_Reset_4K_Lite/DeepSeek_Reset_4K_Lite/DeepSeek_Reset_4K_Lite.blend`（Blender 5.2.1 工程，mixamo 命名 `mixamorig:*`）
> 状态：**已完成盘点，未改任何资产**，原始读数为 `weight_deepseek/inventory.json`

## 一、为什么换一套判据

`misbind_audit --limb-only` 的肢端骨名单写死 rigify 命名（`DEF-hand.L` / `f_pinky`），
在 mixamo 的 `mixamorig:LeftHand` 上一根都认不出。所以这次只算通用四件事：
有权率、权重和分位、每顶点影响骨数、逐顶点主导骨分布 + 每根骨总权重。
距离一律用**世界空间**（该工程带缩放，局部坐标会把「远挂」算小 100 倍）。

## 二、总体

| 项 | 读数 |
|---|---|
| 骨架 | 67 骨，全部 `use_deform=True`；54 根分到权重，13 根零权重 |
| 零权重骨 | `mixamorig:HeadTop_End`、双手 `*Index4/Middle4/Pinky4/Ring4/Thumb4`、双 `Toe_End` |
| 权重和 | 多数件 1.000–1.009（过归一 ~0.9%）；Body `mean=1.107`、`min=1.000` |
| 影响骨数 | 多数件 2–3；Body 有 **714 顶点 >4 骨**（GLTF 4 骨上限会截断） |
| 非骨组 | `Mouth transition smooth` 占 Body 总权 **9%**、`mmd_edge_preview` 占长发/裙 **1%**，都不在骨列表里 → 无效权重（Blender 按变形组归一，导出后被丢） |

## 三、每类件的主力骨

| 件 | 顶点 | 主力骨（总权占比） |
|---|---|---|
| Body | 14,913 | Head 33% / Spine1 10% / Mouth transition smooth 9% / RightArm 9% / LeftArm 7% |
| Hair | 4,600 | **Head 58% / Spine2 29% / Spine1 12%** |
| Hair_Front | 528 | Head 100% |
| Skirt_Vellum | 3,694 | **Hips 96%** / Spine 2% / 双 UpLeg 合计 2% |
| SkirtBow_*（4 件） | 75×4 | Hips 99% |
| Teacher_Headdress / HeadBows / EarFins / Ahoge | 472/480/253/130 | Head 99–100% |
| CuffCross_L/R | 64×2 | ForeArm + Hand + Thumb1（4 骨，正常） |
| GoldButton_*/NavyButton_* | 514×11 | Spine / Spine1（按高低位置就近） |
| EyeWhite / Iris / QC_Star | 1.6k/1.6k/11 | Head 或 LeftEye/RightEye |

全局 top 骨（总权重）：Head 18,758（11 件）→ Spine1 5,970（11 件）→ Hips 5,408（16 件）
→ Spine 3,375（15 件）→ RightArm 2,929（3 件）→ LeftArm 2,474（3 件）。

## 四、结论

1. **没有肢端串扰**：Hair / Hair_Front 上对手/臂/腿骨的权重合计 **0**；裙子只有 1% 在双
   UpLeg（属于正常裙摆跟随，不是热扩散焊死）。这点比丛雨制服干净——那边 1,481 顶点
   整片焊在 `DEF-hand.L` 上。
2. **头发是「头 + 上胸」两段**：顶发和刘海挂 Head，后发 41% 挂 Spine2/Spine1。转头时后发
   只跟一部分，视觉上像「半披风」。这不是错绑，是分段策略，但和「整头跟头」的直觉不同。
3. **裙子是刚体**：96% 挂 Hips，双 UpLeg 只有 2%。`Skirt_Vellum` 的布料缓存已被移除，
   所以现在走路时裙摆不会随腿散开。
4. **过归一 + 4 骨截断**是导出侧的隐患：`1.009` 在 Blender 里看不出，进 three/Unity 才归一；
   Body 714 顶点 >4 骨会被截断，权重和 1.107 的顶点截断后误差更大。

## 五、边界

- 远挂统计（>200mm 且 dominant≥0.5）：Hair 821 顶点、Skirt 2,709、SkirtBow 4 件全中。
  长发/长裙离骨远是合法的，这里只作分布参考，不判 FAIL。
- 主导骨按「单顶点最大权重」取，混合权重下的次要骨不进表；要看完整骨占比用
  `weight/weight_inventory.py --json` 的 `bones` 字段。
- 未做形变验证：哪个分布「对不对」仍要靠摆姿势看图，工具只回答「分给谁」。
