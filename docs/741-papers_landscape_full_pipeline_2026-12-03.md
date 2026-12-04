# 741 · 全流程论文 landscape（大检索 2026-12-03）

> 一句话：三路并行检索（生成侧 / 绑定动画 / 质检交付）补齐 `007`/`185`/`727` 未覆盖环节的论文对标，含采用边界
> 服役：现役
> 来源：arXiv API/页面直取（三路子代理，PDF 逐篇验证 HTTP 200）
> 状态：2026-12-03 初版；**数值类对标结论未实测，引用前按硬规矩复核**

## 一、与既有文献资产的分工

| 已有 | 管什么 | 本篇补什么 |
|---|---|---|
| `docs/007` | 绑骨 5 篇 PDF（RigNet/Heat/PhysSkin++/SelfPen/Retargeting）+ 读法 | 不重复 |
| `docs/185` | 自动绑定四层路线 + 采用边界 | 不重复 |
| `docs/727` | UV 生成 survey | 只补 2026 新进展 |
| **本篇** | **生成侧网格+PBR、表情/物理/重定向、质检修复/重拓扑/格式验收** | 全新 |

## 二、生成侧：立绘→3D + UV/PBR（12 篇，全开放 PDF）

痛点对应：多壳碎网格 / 碎 UV 岛 / 贴图串色 / 四变体抽卡。

| 论文 | 年 | 链接 | 机制→痛点 |
|---|---|---|---|
| StdGEN | 2024/25 | [2411.05738](https://arxiv.org/abs/2411.05738) | 语义分解的角色生成 → 多壳碎网格/抽卡 |
| RCM (Rotate Your Character) | 2026 | [2601.05722](https://arxiv.org/abs/2601.05722) | image-to-video 姿势归一重建 → 抽卡（输入侧） |
| Pandora3D | 2025 | [2502.14247](https://arxiv.org/abs/2502.14247) | 多视角像素一致性调度 → 抽卡（输出侧） |
| MeshGen | 2025 | [2505.04656](https://arxiv.org/abs/2505.04656) | 几何+PBR 同源生成 → 多壳+串色 |
| UltraTex | 2026 | [2611.24941](https://arxiv.org/abs/2611.24941) | albedo/着色法线/MR 级联 + VLM 部件材质锚点 → 串色 |
| MIKU | 2026 | [2611.07354](https://arxiv.org/abs/2611.07354) | 统一 PBR 表示 + 两阶段通道分离 → 串色 |
| MaterialMVP | 2025 | [2503.10289](https://arxiv.org/abs/2503.10289) | 光照不变 + 双通道独立生成 → 串色 |
| GOATex | 2025 | [2511.23051](https://arxiv.org/abs/2511.23051) | 遮挡感知软混合 → 多壳内壁串色 |
| PartUV | 2025/26 | [2511.16659](https://arxiv.org/abs/2511.16659) | 语义部件 UV 切 chart（727 已列，此处标 2026 进展锚点） |
| Continuous Neural Reparam. | 2026 | [2606.10050](https://arxiv.org/abs/2606.10050) | 修既有 chart 而非重切 → 碎 UV 岛后处理 |
| FlexPara | 2025 | [2504.19210](https://arxiv.org/abs/2504.19210) | 神经表面参数化 |
| Flatten Anything | 2024 | [2405.14633](https://arxiv.org/abs/2405.14633) | 无监督 chart 划分 |

## 三、绑定/动画/表情/物理（10 篇，全开放 PDF）

| 论文 | 年 | 链接 | 机制→环节 |
|---|---|---|---|
| OmniFaceRig | 2026 | [2606.08043](https://arxiv.org/abs/2606.08043) | 含口腔的 FACS blendshape 自动生成 → VRM 表情（多壳网格直接可用） |
| Blendshape for Disconnected Parts | 2026 | [2610.35076](https://arxiv.org/abs/2610.35076) | 分离部件各自生成变形场+锚点协调 → ARKit/VRM 表情 |
| NFR（奠基） | 2023 | [2305.08296](https://arxiv.org/abs/2305.08296) | 野生人脸网格表情空间 → 面部基线 |
| HuMoT | 2023 | [2305.18897](https://arxiv.org/abs/2305.18897) | 拓扑无关运动表示 → Rigify→VRM 重定向 |
| Semantic-Aware Motion Encoding | 2026 | [2605.27055](https://arxiv.org/abs/2605.27055) | 跨骨架语义流形 → 重定向泛化 |
| Neuroll | 2026 | [2610.04689](https://arxiv.org/abs/2610.04689) | 实时神经发丝仿真 → spring bone 升级候选 |
| FreeForm | 2026 | [2605.29318](https://arxiv.org/abs/2605.29318) | 降阶蒙皮统一蒙皮+物理 → 裙/发实时 |
| TailorRig | 2026 | [2611.02902](https://arxiv.org/abs/2611.02902) | 结构化辅助骨架生成 → 裙摆骨链（对应 173/174/175 手工流程） |
| 3AGameFactory-Motion | 2026 | [2611.30013](https://arxiv.org/abs/2611.30013) | DivDynBench：auto-rigging 数值评测基准 |
| FlowRig | 2026 | [2611.03775](https://arxiv.org/abs/2611.03775) | flow matching 骨架生成（含 4D） |

## 四、质检/修复/重拓扑/交付验收（11 篇 + 1 工具）

| 论文/工具 | 年 | 链接 | 机制→本项目判据 |
|---|---|---|---|
| MeshRepair | 2026 | [2610.14113](https://arxiv.org/abs/2610.14113) | 面级自回归「先删后加」原地修拓扑 → 非流形/孔洞 |
| RemeshingAgent | 2026 | [2611.20533](https://arxiv.org/abs/2611.20533) | 预算分解证明「先修再简化」是必然 → 碎件判据佐证 |
| TopGen | 2026 | [2603.10606](https://arxiv.org/abs/2603.10606) | 非流形鲁棒的 quad 布局生成 → 可重拓扑判据 |
| SQuadGen | 2026 | [2604.27329](https://arxiv.org/abs/2604.27329) | loop-aware「简单度」指标 → 可借鉴为验收度量 |
| SeamFlow (SIGA 2026) | 2026 | [2609.04751](https://arxiv.org/abs/2609.04751) | flow matching 切缝 → 接缝闸门 |
| DreamUV | 2026 | [2606.22445](https://arxiv.org/abs/2606.22445) | 艺术家风格 UV 生成 → 岛数/接缝美学 |
| MeshQuery | 2026 | [2610.02507](https://arxiv.org/abs/2610.02507) | VLM 接缝规划反馈环（727 已列） |
| MODL | 2026 | [2611.25414](https://arxiv.org/abs/2611.25414) | 水密网格联合优化 → 水密性 |
| ArtTet | 2026 | [2611.33382](https://arxiv.org/abs/2611.33382) | 场互斥⇒部件封闭不重叠 → 碎件水密构造判据 |
| QuadMesh（奠基） | 2022 | CVPR 2022 | 神经 quad 开山 |
| glTF-Validator（工具） | — | [KhronosGroup](https://github.com/KhronosGroup/glTF-Validator) | `ACCESSOR_INDEX_TRIANGLE_DEGENERATE` 等可进交付 CI → 格式验收标准化 |

## 五、采用边界（防生搬硬套，范式承 `185`）

1. **不引入大模型推理环境**：StdGEN/RCM/Pandora3D/MeshQuery 等需要训练/推理栈；本项目先取**思想对标判据**（通道分离、姿势归一、简单度指标），不跑模型。
2. **网页链路优先级不变（2026-12-04 订正）**：贴图走 S3.5b/生成端；**UV 单网格走 S3.5a Tripo Studio 网页 Smart UV**（Save 后导出 UV-only GLB/OBJ，本地过闸；拆分件直接贴图不展 UV）——不因论文存在而改。本地神经 UV/贴图路线（FlexPara/Flatten Anything/DreamUV）是**验证用对照**，不是产出路线（`602` 四路全灭否定的是本地采样取色）。
3. **最可直接落地的一件**：glTF-Validator 进交付链（替代/补充自建 JSON 自查），呼应 `docs/733`「JSON 自查 ≠ 引擎验收」——它就是引擎方口径的标准化实现。
4. **表情/物理是最大增益缺口**：OmniFaceRig/分离部件 blendshape 正对「AI 多壳网格 → VRM 表情」，但先过本项目的形变闸门再谈。
5. **学界空白 = 本项目先进处**：「生成网格可绑定性」判据（超线边+岛数闸门）学界无对应物，引用外部结论时注意方向：**多数是他们对标我们，不是我们追他们**。

## 六、检索方法备注

WebSearch 余额耗尽，三路均走 arXiv API/页面直取；PDF 可下载性逐篇验证过（2026-12-03 快照，arXiv 编号多为 26xx 系，**真伪未开 PDF 复读，引用前先验 `%PDF` 头**——同 `docs/007` 的验证惯例）。
