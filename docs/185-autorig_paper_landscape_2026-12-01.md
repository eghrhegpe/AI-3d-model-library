# 185 · 自动绑定论文调研与分层权重路线 2026-12-01

> 一句话：**自动绑定论文调研**：权威路线拆为骨架适配、语义部件、测地/体积权重、附件显式控制四层；连通件只是第一层。采用 Robust Biharmonic/ASMR/Puppeteer/Auto-Connect/HumanRig 的分层思想，先本地做 bone heat vs 表面测地 A/B，不直接引入大模型
> 服役：现役
> 来源：官方论文页 + 工业文档/专利检索（链接见正文）
> 状态：12-01

## 触发

182 的连通件试验证明：分岛能让 5/5 热权重成功，但主体巨壳仍把裙摆误归脊柱。本轮检索权威论文与工业方案，回答「下一步该换权重算法，还是换语义分类」。

## 一、结论

学界路线不是单一 heat 按钮，而是四层：

1. **骨架与网格适配**：先预测关节位置、骨长和父子链。
2. **语义部件识别**：区分头、臂、腿、裙、袖、发，而非只看欧氏距离。
3. **测地/体积权重**：让权重沿表面或体积传播，避免跨空间邻近误抓。
4. **附件显式控制**：长发、飘带、硬附件用骨链或刚性权重；必要时用物理/碰撞修正。

因此，连通件分类只是第一层。它能把独立壳摘出来，不能把同一主体壳里的躯干、裙摆和袖子自动分开。

## 二、论文与方案

| 方案 | 核心机制 | 对本项目的启发 |
|---|---|---|
| [Robust Biharmonic Skinning Using Geometric Fields](https://arxiv.org/abs/2406.00238) | 免四面体化，用硬件光线追踪优化双调和能量；支持开放面、triangle soup、点云和手工权重约束 | 最适合混元纯三角多壳网格；可把已知部件权重当边界条件 |
| [ASMR](https://arxiv.org/abs/2503.13579) | 2D 生成先验 + Diff3F 语义描述，同时预测骨架和权重 | 语义特征应参与权重，不只看几何距离 |
| [Puppeteer](https://arxiv.org/abs/2508.10898) | 自回归 Transformer 预测骨骼层级；拓扑感知关节注意力预测权重 | 骨骼父子关系和拓扑距离应共同决定顶点归属 |
| [Auto-Connect / Connectivity-Preserving RigFormer](https://arxiv.org/abs/2506.11430) | token 化保持骨架连通性；测地特征做 latent top-k 骨骼选择 | 直接对应本项目的「脊柱抓裙摆」问题 |
| [HumanRig](https://arxiv.org/abs/2412.02317) | 11,434 个人形角色数据集；2D 骨架先验 + 网格—骨架互注意力 | 可作离线参照，但不应指望现成模型直接过自家 gate |
| [NeuroSkinning](https://enriquevelasco.com/blog/character-skinning-evolution) | 深度图网络学习生产角色蒙皮权重 | 证明学习权重成立；需训练数据，不是本地零依赖方案 |
| [US10796480B2](https://patents.google.com/patent/US10796480B2/en) | 头发/服装按层处理；上部贴近头皮走 skinning，下部走物理或独立控制 | 长发不能只靠最近骨，需分层链和下部独立控制 |
| [Maya Bind Skin](https://help.autodesk.com/view/MAYAUL/2026/CHS/?guid=GUID-CF2C698A-44BB-4CA0-BCB9-DB36500DA812) | Closest Distance、Heat Map、Geodesic Voxel 并列 | 工业工具也把测地体素视为复杂绑定通道 |
| [voxel-skinner](https://www.npmjs.com/package/@poqpoq/voxel-skinner) | 体素化内部并计算体积测地距离，解决内部骨权重饥饿 | 可作为本地体素实现的算法参照 |

## 三、采用边界

- **不直接引入大模型**：Puppeteer/HumanRig/ASMR 需要模型、训练或推理环境，不能保证过 0.9% 身高 gate。
- **先做无依赖算法**：表面测地权重可直接在 Blender 网格上实现，能立刻和 bone heat 做 A/B。
- **双调和作为后续候选**：论文方法更契合多壳，但需要外部实现或自行移植，不塞进本轮。
- **身体代理迁移作为第二候选**：若测地仍无法分开躯干/裙摆，则从主体壳摘出身体代理，先把身体绑好，再迁移裙摆权重并平滑接缝。

## 四、本轮决策

下一轮先跑：

```text
bone heat 基线
  vs 表面测地权重
```

判据成对读：

- 标准姿态超线数；
- 最坏 mm；
- 超线边总数；
- 发链姿态；
- 是否出现新的跨件错位。

若测地不能降低脊柱抓裙摆，再进入身体代理迁移，不继续盲调 heat 半径或骨链数量。
