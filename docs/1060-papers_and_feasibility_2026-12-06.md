# 1060 · 拆件/绑定的论文落地与可行性验证 2026-12-06

> 一句话：**论文拉下来存本地、并逐篇给「能不能在本机跑」的判词**——6 篇存成 HTML 全文（PDF 在 18 KB/s 的网速下拉不动，52 MB 要 48 分钟）；本机 0 篇可跑（无 GPU / 4 GB / 2 核），唯一可本地实做的是体素测地，于是写了个最小探针真跑了一次：**体素测地比表面测地短 1.45–2.48×**，说明它会**桥接 ≤2 cm 的缝**，对我们的「布料贴身体」是副作用不是解药。
> 服役：证据
> 来源：arXiv HTML 全文 + GitHub API 实地查仓 + 本机 Blender 5.2.5 真跑（`/tmp/gvb_probe.py`）
> 状态：12-06 建；PDF 缺 2 篇（GVB 闭源、ACM 拒绝），HTML 6 篇齐全

## 一、拉了什么、存在哪

PDF 在 `_rigcheck/papers/`，而 `.gitignore` 里有 `papers/*.pdf`——**PDF 不进仓**（既有约定，`docs/007` 已写）。所以云端这份只能放**HTML 全文**（arXiv 的 LaTeXML 版，可 grep、可全文读）。

| 文件（`_rigcheck/papers/`） | 论文 | 体积 | 来源 |
|---|---|---|---|
| `PartField_2025.html` | PartField: Learning 3D Feature Fields for Part Segmentation | 270 KB | arXiv 2504.11451 |
| `RobustBiharmonic_2025.html` | Robust Biharmonic Skinning Using Geometric Fields | 351 KB | arXiv 2406.00238 |
| `RigAnything_2025.html` | RigAnything: Template-Free Autoregressive Rigging | 216 KB | arXiv 2502.09615 |
| `UniRig_2025.html` | One Model to Rig Them All (UniRig) | 374 KB | arXiv 2504.12451 |
| `ASMR_2025.html` | ASMR: Adaptive Skeleton-Mesh Rigging via 2D Generative Prior | 294 KB | arXiv 2503.13579 |
| `SkinTokens_2026.html` | SkinTokens / TokenRig: 紧凑 token 统一自回归绑定 | 354 KB | arXiv 2602.04805 |

**没拉到的（诚实记账）**

| 论文 | 原因 | 可替代 |
|---|---|---|
| Geodesic Voxel Binding（Dionne & de Lasa, SCA 2013） | Semantic Scholar 标 `CLOSED`，ACM 返回 HTML 墙；同作者 TVCG 升级版预印本域名 `magdalenakrol.net` **DNS 解析失败** | `docs/185` 里有 Maya Bind Skin 三通道的工业口径；方法本身可自实现 |
| RigNet / PhysSkin++ / heat method 等 5 篇 | 在用户 Windows 机上（`papers/` 已有真 PDF），云端这份没有；本次未重复拉 | 网速 18 KB/s，重拉无意义 |

网速实测：`30s 下载 557 KB ≈ 18 KB/s`。PartField PDF 52 MB ≈ 48 分钟，三篇合计约 2 小时——所以这轮只存 HTML，PDF 留给用户本机拉。

## 二、可行性判词（能不能跑、在哪跑、跑完给什么）

代码仓实地查过（GitHub API），不是抄论文里的链接。

| 论文 | 开源 | 算力门槛（论文自报） | 输入要求 | 本机（2 核 / 4 GB / 无 GPU） | 跑完能给我什么 |
|---|---|---|---|---|---|
| **PartField**<br>`nv-tlabs/PartField` 480★ | ✓（NVIDIA 许可，非商用） | 训练 8×A100×2 周；**推理**要 CUDA 12.4 + `torch-scatter` | 单网格，输出逐顶点部件特征 | **✗** 无 GPU、依赖全 CUDA 编译包 | 语义部件标签（**不是断开的拓扑**） |
| **Robust Biharmonic** | ✓ 依赖 `NVIDIA/cuBQL`（GPU BVH） | RTX 4090 + 32 GB | triangle soup / 开放面 / 点云都行 | **✗** 显存与内存都不够 | 免四面体化的双调和权重，能接受已有权重当边界 |
| **UniRig**<br>`VAST-AI-Research/UniRig` 2.5k★ MIT | ✓ | 训练 8×A100×3 天；推理按 A10 起 | 单网格 | **✗** | 骨架 + 权重；骨名不在 73 DEF 家族 |
| **SkinTokens**<br>`VAST-AI-Research/SkinTokens` 753★ MIT | ✓ | **≥14 GB 显存**，CUDA ≥12.1，`flash-attn` | 单网格 | **✗** | 同上，精度更高、权重 1.6 GB |
| **ASMR** | 论文未给官方仓 | 单卡 RTX A5000 24 GB | 2D 先验 + Diff3F 语义 | **✗** | 语义参与权重，不是纯几何距离 |
| **GVB（2013）** | ✗ 闭源 | CPU 可做的体素法 | 任意三角网格 | **✓ 方法可自实现**（下面就是） | 对退化/非流形的鲁棒权重 |

结论很干脆：**本机 0 篇论文能跑**，能跑的只有「把方法抄成自己的脚本」。这也解释了 `docs/1013` 为什么把 UniRig/SkinTokens 判成"只取骨架、要 GPU 机"。

## 三、真跑的最小可行性探针：体素测地 vs 表面测地

既然只有体素这条路能在本机做，就先花 1 小时验证它到底改什么。`/tmp/gvb_probe.py`（Blender 内跑）：

- 取 `verU2/02_reheat.blend` 里最大的壳 `hair_long_L_01`（13,346 顶点，就是"头发+上衣+双臂同壳"那个）；
- 种子 = 离 `DEF-upper_arm.L` head 最近的 1% 顶点（133 个）；
- A 面：网格边图多源 Dijkstra（欧氏边长）= 表面测地；
- B 面：体素壳带（到表面 ≤1.2 格，1 cm 格）上的 6 邻 BFS = 体素测地；
- 三个探针：发尖、胸口、最低点。

| 探针 | 表面测地 | 体素测地 | 比值 |
|---|---|---|---|
| 发尖 | 507.0 mm | 350.0 mm | **1.45×** |
| 胸口 | 720.6 mm | 290.0 mm | **2.48×** |
| 最低点 | 1016.7 mm | 560.0 mm | **1.82×** |

体素网格 (66, 37, 72)、壳带占用 10.7%、体素化 0.1 s——**算力完全不是问题**，4 GB 机器富余。

**怎么读这三个数**：体素测地一致更短，且胸口缩得最狠（2.48×）。原因是壳带把「贴着表面绕」变成了「穿过体素带抄近路」：
- 好处正是 GVB 的卖点——不会顺着薄片绕远，对**非流形/自交/碎面**更稳（我们 heat 整模 0 覆盖那个坑）；
- 坏处也在这里：**布料与身体之间 ≤2.4 cm（1.2 格 ×2）的缝会被桥接**。丛雨的衣料、袖壳与皮肤本来就是贴着的，体素测地会把它们并成一坨——和我们要的「跨关节不串」正好相反。

所以对「拆件」这个主题，体素测地**不是解药**：它修的是"权重求解器崩"，不是"该不该属于这根骨"。原判断不变——**同壳的分件问题只能靠切开（割缝/断边），任何距离度量都改不了"几何上连着"这件事**。

## 四、下一步（按能不能验证排序）

1. **可本机验证**：把探针升级成权重——在体素带里做「骨段种子 + 多源 BFS + 归一化」，在 `verU2` 上跑 `pose_sweep`，和现有逐岛 heat 比 skin/cloth/hair 三条线。预期：hair 会变差（桥接），若确实变差，就把它写成「体素测地不适用本资产」的负向结论，省掉后面所有人的试错。
2. **需 GPU 机（≥14 GB）**：SkinTokens 跑一次，只取骨架关节坐标喂 `smart_metarig.py`（`docs/1013` 已定这个用法），权重仍走 Rigify + 逐岛 heat。
3. **不建议**：PartField 的语义标签。它给的是"这块像不像手"，给不了"把这块切下来"；我们 52.5% 同壳的墙在拓扑，不在语义。

## 五、边界

- 我读的是 HTML 全文（可 grep），没有逐行精读；算力数字来自论文自述，不是实测。
- 体素探针是**距离玩具**，不是 GVB 复现（GVB 是实体内体素 + 骨段最近面 + 权重传播，我这里用壳带 BFS 近似），结论只对"体素度量会不会桥接薄缝"这一条成立。
- 网速限制：6 篇 HTML 是用 `arxiv.org/html` 逐篇拉的，PDF 未存；要 PDF 得换网络或在用户本机拉。
