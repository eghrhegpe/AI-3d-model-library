# 727 · UV 生成论文扫描与设计取舍（2026-12-02）

> 一句话：UV 生成的主线是「chart/seam → parameterization → packing」；AI 生成网格的专用路线正从纯几何启发式转向 **part-based（PartUV）** 与 **agent seam planning（MeshQuery）**，PartUV 在 Trellis 类 AI 网格上把平均 chart 数从 Blender 3,352.9 / xatlas 1,541.6 降到 568.7——这和本项目「先按连通域/部件再展 UV」的试验方向一致，但纯连通域只是 part-based 的简化版
> 服役：现役
> 来源：联网检索 arXiv / ACM / 项目页（2026-12-02）；具体链接见文末
> 状态：12-02 建，待 A/B 实测回填

## 一、三条路线

| 路线 | 代表 | 核心设计 | 适合场景 |
|---|---|---|---|
| ① 经典几何 charting | Blender Smart UV、xatlas、LSCM、ABF++、OptCuts | 按法线/曲率/角度选缝 → 将每个 chart 展平（LSCM/ABF++）→ 打包；OptCuts 联合优化「切缝 + 参数化」并约束畸变 | 干净、手工建模网格；AI 网格上容易过碎 |
| ② 部件/语义感知 | PartUV、MeshQuery、UVSegNet、语义+可见性 UV | 先做部件分解或语义分区，再让缝落在部件边界/低可见区域；PartUV 用 PartField 语义部件 + 法线/合并启发式 + ABF++ + 畸变上限 + 打包 | AI 生成网格、角色/硬表面；本项目的「按连通域」最接近这一类 |
| ③ 神经/生成式 | Nuvo、SF3D、TRELLIS | 用神经场表示连续 UV，或生成模型直接输出带 UV/PBR 的网格；SF3D 用逐面投影映射做快速 UV | 重建/生成管线内部；与「已有 OBJ 本地重展 UV」不是同一层 |

## 二、关键论文

### PartUV（SIGGRAPH Asia 2025，最相关）

- **问题**：Blender/xatlas 等经典工具在 AI 生成网格（噪声、凹凸、非流形、Marching Cubes 产物）上会产生大量小 chart，典型「一两个三角形一个 chart」。
- **设计**：PartField 语义部件树 → 每个部件用法线聚类 / 有向包围盒 + 邻接合并两种几何启发式细分 → ABF++ 展平 → 以「最大 chart 畸变 ≤ τ（实验 1.25）」为约束、自顶向下递归最小化 chart 数 → UVPackmaster 打包；非流形边通过复制顶点/拆边处理，不要求水密。
- **结果**：Trellis（AI 生成）数据集平均 **568.7 charts**，Blender 3,352.9、xatlas 1,541.6；Common Shapes 48.6 vs 1,360.3/974.8；成功率 100% vs Open3D 39.5%；畸变与基线相当，p95 更稳定。
- **边界**：自交网格会导致递归过深/碎裂；**超过 1,000 个连通组件**也会明显碎片化，可能需要 remesh——这正好解释为什么本项目 v3 要先把 1,568 个索引碎块焊成 42 个壳，再谈 UV。
- 代码/项目页：论文指向 `github.com/EricWang12/PartUV`（搜索结果；本机未安装验证）。

### MeshQuery（arXiv 2026）

- 训练-free 的 VLM agent：把 UV 展开当作「边选择程序」，用 DSL 表达缝计划，按 UV 质量反馈迭代。
- Adobe Substance 3D / Toys4K 上比最强基线少 **2.9×/4.29× charts**、短 **1.63×/1.7× seams**，专业美术 80.9% 偏好其输出。
- 思路价值：**缝要按「美术意图/语义」规划，而不是单看局部几何**；但依赖 VLM 后端，暂无公开代码。

### 经典基线

- **LSCM**（Lévy et al. 2002）：最小二乘近似 Cauchy–Riemann，单次线性求解、低畸变，是 chart 展平的基础方法。
- **ABF++**（Sheffer et al. 2005）：角度基展平，PartUV 也用它做 chart 内参数化。
- **OptCuts**（Li et al. 2018）：联合优化切缝和参数化，在畸变上限下最小化缝长；质量高但计算重。
- **xatlas**：工业常用 charting + parameterization + packing 库；PartUV 论文把它作为强基线，Trellis 上仍 1,541.6 charts。
- **Sheffer et al. 2006**：mesh parameterization 综述，适合补理论基础。

### 神经/生成式

- **Nuvo**（ECCV 2024）：神经场表示连续 UV，只在可见点上优化，专门处理 NeRF/生成网格的「不听话」几何；比经典方法碎片少，但更慢（论文/PartUV 对比里 Nuvo 在 Common Shapes 约 2,909 秒），且不是本地 OBJ 贴图工作流。
- **SF3D**（2024）：单图 → 带 UV 的 textured mesh，UV 用快速投影映射（每个面独立选投影），适合生成端内部；不解决已有网格的 chart 质量问题。
- **TRELLIS**（CVPR 2025）：结构化 latent 生成带 UV 的 textured mesh；生成模型直接给 UV，但 seam/atlas 质量取决于训练分布，不提供可编辑的部件级 UV 规划。

## 三、对本项目的直接结论

1. **「按连通域生成」是可行的简化版 part-based**：PartUV 证明「先分解、再展 UV」方向正确；但 PartUV 的分解是**语义部件**，不是原始索引连通块。纯连通域缺少语义，遇到衣服/身体连成一个大壳时仍会把不同语义部位展在同一 chart。
2. **预处理顺序不能反**：先焊同坐标重复顶点 → 修非流形/退化面 → 再谈 chart。PartUV 自己也要处理非流形；本项目 v3 的 105 条非流形边、6 个可疑件就是展 UV 前应先看的输入前提。
3. **不要拿「岛数少」当唯一目标**：PartUV 也约束每 chart 畸变；OptCuts 同样在畸变上限下最小化缝长。只压岛数会把 UV 拉花。
4. **AI 网格的通用基线很差**：PartUV 的 Trellis 数字（Blender 3,352.9 / xatlas 1,541.6 charts）与我们在 Tripo 件上看到的 1,568 原始岛同量级——说明「碎」是行业共性问题，不是本项目操作失误。
5. **可落地的下一步**：
   - 先跑 v3 的 A/B 对照（同几何，A=42 壳干净索引，B=1,568 原始索引），验证 Tripo Smart UV 是否按索引连通性工作；
     **已跑完（12-02 18:37）：差异不明显 → Tripo 导入时已焊接，转攻选缝策略/部件语义**，读数见 §五；
   - 若 A/B 差异明显，后续再考虑 PartUV 式「语义部件 + 连通壳」分解；若差异不明显，说明 Tripo 导入时已焊接，应转攻选缝策略/部件语义；
   - 本地若要复现 PartUV，需要 PyTorch/CUDA + PartField checkpoint，属于独立实验轮，不在当前 S3.5 网页 UV 链路内。

**2026-12-02 补（拆分件路线）**：Tripo 网页版的「部件分解」入口是 **S3.6 拆分**，不是 UV 模块；
模型拆成多部件后 Smart UV 入口不可用/易灰，拆分件直接贴图。因此 PartUV 的「先分解、再展 UV」
在本项目网页链路里对应的是「拆分 → 直接贴图」，不是「拆分 → Smart UV」。证据与流程见 `docs/730`。

## 四、来源

- PartUV: [arXiv 2511.16659](https://arxiv.org/abs/2511.16659) · [项目页](https://www.zhaoningwang.com/PartUV/) · [ACM DOI](https://dl.acm.org/doi/10.1145/3757377.3763843)
- MeshQuery: [arXiv 2610.02507](https://arxiv.org/abs/2610.02507)
- Nuvo: [arXiv 2312.05283](https://arxiv.org/abs/2312.05283) · [项目页](https://pratulsrinivasan.github.io/nuvo)
- SF3D: [arXiv 2408.00653](https://arxiv.org/abs/2408.00653) · [项目页](https://stable-fast-3d.github.io/)
- TRELLIS: [arXiv 2412.01506](https://arxiv.org/abs/2412.01506) · [项目页](https://trellis3d.github.io/)
- LSCM: [DOI 10.1145/566654.566590](https://doi.org/10.1145/566654.566590)
- OptCuts: [DOI 10.1145/3272127.3275042](https://doi.org/10.1145/3272127.3275042)
- Sheffer et al. survey: [DOI 10.1561/0600000011](https://doi.org/10.1561/0600000011)
- xatlas: [github.com/jpcy/xatlas](https://github.com/jpcy/xatlas)
- Tripo Smart UV（产品文档）: [tripo3d.ai/features/smart-uv](https://www.tripo3d.ai/features/smart-uv)
- texel density 口径与英雄资产档位（8–10 px/cm @4K，行业常用起点而非标准）: [Creatune PBR texturing guide](https://www.creatuneagency.com/en/blog/what-is-pbr-texturing) · [texel density 概念](https://twirl.tools/blog/what-is-texel-density)
- 脸/眼要单独像素预算（裁头单独生成、眼睛单独材质）: [Tripo · Fix AI Character Face Textures](https://www.tripo3d.ai/help/features/how-to-fix-ai-character-face-textures-with-tripo-ai)
- 语义 + 可见性驱动的 UV 参数化（缝往低可见区走）: [Semantic-Visibility UV Param (ICLR 2026)](https://github.com/AHHHZ975/Semantic-Visibility-UV-Param) · [UVSegNet](https://dx.doi.org/10.3390/jimaging12030092)

## 五、待回填

A/B 对照的网页版产物回来后，把 `uv_peek` / `glb_uv_peek` 读数、Utilization 截图与 retry 次数写回本篇 §三 的下一步，并决定是否进入 PartUV 本地实验。

**实操记录（2026-12-02，用户网页版反馈）**：A/B 文件本身 `vt=0`，但 Tripo 导入后界面显示 UV（A 布局利用率 34.0%）——
说明 Tripo 在导入/进入 Smart UV 时会自动生成或显示 UV，不能把界面「有 UV」当成文件自带 UV。
因此 A/B 的比较口径改为「同平台自动 UV 结果对比」，以最终导出的 OBJ/GLB 读数为准，不看导入标签。

**UV layout 观察（2026-12-02 17:50，下载夹五张 PNG）**：去重后四个布局分两类——低利用率 L 形
（`uv-layout.png`/`(3).png`，32px 网格约 42% 完全空白，右上象限全空）与高利用率满版
（`(1)=(2)`/`(4).png`，空白块 <0.5%，有效覆盖约 1.7×）。两类都保留大块服饰岛；选版先保服饰连贯性、
再比利用率。低利用率版若只能用，贴图至少 4K 补 texel density。真实 UV 面积/岛数待导出 OBJ/GLB 后
用 `uv_peek` 复核（`uv_bbox_area` 只量 bbox，量不出 L 形空洞）。

**未 Save 导出的陷阱（2026-12-02 18:03，A 停在 UV 选板时导出）**：OBJ/GLB 都带 UV（`vt=49,175` / `49,191`），
但 `uv_islands_welded=3,920`（原始 5,467）、`weld_shells=42`；GLB `degenerate_tri=11`、`uv_area_sum=22.59`。
把导出的 OBJ UV 画出来是满屏密集细条，和四张去重预览布局的大块岛完全不同——说明未 Save 时导出拿到的
不是当前预览（应是上次已保存/导入默认 UV），`vt>0` 不能证明布局已保存。Skill 已补：先 Save 再导，导出件岛数量级
与预览对不上就回网页 Save 重导。读数在 `千恋万花-常陆茉子/.work/uv_conncomp_20261202/exports_20261202_1804/`。

**Save 后导出（2026-12-02 18:16，A）**：同一件 Save 后重导，OBJ `vt=30,344`、`uv_islands=1,551`、
`uv_islands_welded=415`、`weld_shells=42`、`dup_vert=29.2%`、`degenerate_vt=0`；GLB `vt=30,407`、
`uv_islands=415`、`uv_area_sum=31.23`、`degenerate_tri=10`。把 OBJ UV 画出来与下载夹的高利用率满版布局同型
（大块服饰岛），1024/2048 栅格唯一覆盖 **82.1%/81.1%**；早导出件 3,920 岛 / 38.4% 覆盖。说明 Save 后导出
才切到当前预览；A 的焊后岛数 **415** 已回到 PMX 中位 421 量级。`uv_overlap≈1`/`uv_area_sum=31.23` 仍提示
大量镜像/叠放，贴图阶段要目检非对称串色（Tripo 常态，不直接判死）。**B 尚未导出。**

**18:27 第二批预览（文件名未标 A/B）**：四张分三高（非黑覆盖 81.8–82.2%，32px 空块 0.2–1.0%）
一低（46.7%，空块 42.1%，仍是 L 形）。高组与 A Save 后的 **82.1%** 同档，像素层面没有「更高」；
PNG 无 UV 坐标，不能判 B 的岛数，需 Save 后导出对应件再比 `uv_islands_welded`。

**A/B 对照结论（2026-12-02 18:37，B 导出到）——假设被证伪**：

| | A 干净连通（42 原始块） | B 原始索引（1,568 原始块） |
|---|---:|---:|
| `vt` | 30,344 | 29,352 |
| `uv_islands`（原始口径） | 1,551 | 24,373（dup 73.8% 造成，不可横比） |
| `uv_islands_welded` | 415 | **283** |
| UV 空间连通岛 | 407 | 274 |
| 唯一覆盖率（2048 栅格） | 80.5% | 79.5% |
| Top-20 大岛覆盖 | 82.9% | 85.2% |
| ≥2% 图集的大岛数 | 9 | 9 |
| 最大岛占图集 | 19.5% | 19.4% |
| `degenerate_vt` | 0 | 0 |

**结论：Tripo Smart UV 不按输入索引连通性工作**——输入索引连通块相差 37×，输出却在同一档（焊后岛 415 vs 283，
B 反而更少；覆盖率、大岛数、最大岛占比全同）。B 的原始岛数 24,373 是导出件保留同坐标重复顶点所致，
横比必须用焊后口径。推测 Tripo 在导入侧按位置焊接了重复顶点。
**边界**：本实验测的是 Tripo 的行为，不能推广成「连通性对 UV 质量无影响」；本地 PartUV 式试验另算。
**下一步**：本项目不再指望「先焊顶点」能改善 Tripo UV；剩余可动的是**选缝策略/语义部件**（PartUV 式，需另立实验轮），
或接受当前布局（415/283 岛、大岛成块、覆盖 ~80%）直接进贴图段。读数：`_rigcheck/reports/uv/千恋万花-常陆茉子/uv_ab_tripo_2026-12-02.json`。

**选版口径（主观层 + 数值层，2026-12-02 定，已进 skill）**：主观层只有人能判——对称件（左右花纹相同）默认分开成岛、
非对称件（单侧披风/斜挎包/前襟扣）必须独立成岛、花纹跨件连续则接缝挪到隐藏处、"中间夹着的短裤"按**花纹连续性**判拆不拆、
主体服饰成整块优先；数值层（`uv_island_stats.py` 的 Top-20 大岛覆盖 / 唯一覆盖率 / 焊后岛数）只用来破平手，**利用率排最后**。

**面积预算读数（2026-12-02 18:45，新工具 `uv_area_budget.py`）——回答"哪个部位贴图更清楚"**：

- **Tripo Smart UV 是"面积等比"布局**：A/B 两件 42 个壳的 texel density 相对全件中位**全部 0.98–1.00**，
  即**没有按重要度加权**——换 Retry 布局也不会给脸多像素；
- **脸是碎壳，UV 救不了**：上部碎壳 22（面积 0.46%，切成 **43** 岛）、21（0.40%，**17** 岛）、4（0.16%，1 岛），
  脸合计 ≈0.86% 表面积、拆成 61+ 岛；4K、覆盖率 80% 时脸拿到 ≈11.5 万像素摊到 61 片 ≈ 每片 43×43 px，**眼睛必糊**；
- 头发壳（21.9% 面积）被切成 **235** 岛（发丝一根一岛）；
- **结论**：「选面积大的版本」在 Tripo 自动布局上**没有可选项**；能改的只有换路线——把脸/头单独拆成整网格件、
  单独出图或单独材质（Tripo 官方：裁头单独生成、眼睛单独材质与分辨率预算），或本地重展时按重要度分配像素；
  碎壳是**几何属性**，别指望 UV 阶段修（同族死路 `docs/721`）。
- 读数：`_rigcheck/reports/uv/千恋万花-常陆茉子/area_budget_{A,B}_20261202.json` + `.png`（连通件渲染图）。
- 判据与流程已进 skill 新卡 [s3.5-uv-area-budget](../.agents/skills/3d-asset-pipeline/references/s3.5-uv-area-budget.md)。

## 贴图版实测（2026-12-02 19:18 导出，A/B 各一张 2048 basecolor）——**"脸小就糊"被证伪**

用户在 Tripo 上把 A、B 两版各出了一次贴图，导出包 = OBJ + MTL + **单张 2048×2048 basecolor.jpg**
（**无 normal / roughness / metallic**，不是 PBR 套）。读数与目视结论：

**读数（`uv_peek` / 一次性探针 `face_crop.py`）**

| | A 干净连通 | B 原始索引 |
|---|---:|---:|
| `vt` | 30,344 | 29,352 |
| `uv_islands_welded` | 415 | 283 |
| `weld_shells` / `dup_vert` | 42 / 29.2% | 42 / 73.8% |
| `uv_overlap` | 1.000 | 0.997 |
| `textures_found` | 1 | 1 |
| 上部碎壳（脸候选）数 | 30 | 30 |
| 脸候选 3D 面积份额 | 2.09% | 2.09% |
| **脸在 2048 图集里占的像素** | **70,305 px（1.68%）** | **69,367 px（1.65%）** |
| 同比例放到 4K | ≈281 K px | ≈277 K px |

→ **Texture 步骤没有动 UV**：两件的 `vt` / 焊后岛数 / 壳数与 UV-only 导出件完全一致，只是多了贴图。

**目视（Blender 正交渲染，Cycles CPU；A/B 同流程）**

- **脸是清楚的**：绿色虹膜 + 瞳孔 + 眉毛 + 腮红都可辨，不是"糊成一片"；
- **A 与 B 肉眼等价**：B 的马甲上可见轻微 texel 条带，A 更柔；没有决定性差距；
- **真正的缺陷是串白**：两侧肩膀上有一片**白色羽毛状碎片**——发丝碎壳的岛压在白衬衫的图集区上
  （与 `uv_overlap≈1.0` 一致）。这是当前最该修的点，**不是脸**。

**为什么"脸小=糊"不成立**：Tripo 的 Texture 是**生成式重绘**，不是参考图投影采样——
证据：图集里同时出现**好几个不同的画出来的脸**（投影不可能凭空画出第二张脸），
且脸虽然被拆成 30 个散壳，重绘后仍然连贯。细节来自重绘，不来自"按 UV 分辨率采样原画"。
UV 面积决定的只是**画出来的脸有多少像素**（≈260×260 的方形），足够在 1100px 的头部特写里清晰。

**因此要改的两处说法**（已同步进 skill）：

1. 「脸 ≈0.86% 面积 → 每片 43×43 px → 眼睛必糊」——**算错了**：脸像素实测 ≈7 万 px（在少数几个大壳上），
   不在 61 片上摊平；糊不糊与 UV 面积**没有**这个因果；
2. 「拆头单独出图 = 像素预算 ×50～150 → 脸就清楚了」——**预期收益要下调**：
   像素预算确实会涨，但本件的脸在 2048 下已经不糊；
   拆头真正的收益变成**减少碎壳岛重叠（串白/串色）**与**给眼睛单独做材质**，
   而不是"救一张糊的脸"。见 [docs/732](732-head_part_texture_pilot_2026-12-02.md) 的修订。

**顺带的重磅对照——新导出的 2048 版 vs 项目已交付的 4K PBR 版**（同件、同模型，只换贴图）：

| | 已交付 4K PBR（`贴图生成（4Kpbr）` 与 `贴图修复（沟槽padding）` 两版渲染几乎一致） | 新导出 2048 basecolor（A/B） |
|---|---|---|
| 脸 | **左右两半明暗/色相不一致**，眼球发灰、虹膜只剩一点绿 | 整脸连贯，眼睛清晰 |
| 头发 | 大块**深色斑块**（串色） | 基本干净 |
| 刘海 | 掺**肤色条纹**（串色） | 干净 |
| 发饰 | 红白糊成一团 | 粉色花纹清晰 |
| 肩部 | （同样有白色羽片） | 同样有白色羽片 |

→ **已交付 4K 版的问题出在 Tripo 出图本身，不是本项目的 padding 修复**（两版渲染基本一样）。
**新导出的 2048 版明显更好**；代价是**只有 basecolor，没有 normal/roughness/metallic**。

> **⚠ 同日晚，用户复测：重出 v3 贴图没能复现好的那次**（用户口述"就这次发挥比较出色"）。
> ⇒ **"重出贴图"不是一条可依赖的路线**：出图质量是**抽卡**，只能当"手气好时留一份参考"的运气事件，
> **不能写进交付策略**。本轮不擅自改动已交付件。
>
> 与之相容的机制假设（**待验**）：整件出图时脸只占图集 **1.7%**，生成器对脸的关注权重极低 →
> **重抽整件抽不到好脸，是因为脸压根没被认真画**；若把脸/头单独成件、单独出图，
> 脸在头件图集里占比升到 ~20%，**才可能稳定出好脸**——这是拆头唯一**可复现**的收益机制
> （[docs/732](732-head_part_texture_pilot_2026-12-02.md) §七 H3）。
>
> **两条未隔离的混淆项**（别急着把结论定成"运气"或"模式"）：
> **模式差异**（好的一次 = 2048 basecolor 单图，交付 = 4K PBR 套）、
> **UV 布局版本**（好的一次 415 岛 / 交付 432 岛）。要分离只能各跑一次单变量对照。

**读数落位**：`_rigcheck/reports/uv/千恋万花-常陆茉子/`（`uv_peek_A_tex.json` / `uv_peek_B_tex.json` /
`face_budget_{A,B}_tex.json`）；渲染图与一次性探针留在
`千恋万花-常陆茉子/.work/uv_conncomp_20261202/`（`tex_render_blender.py`、`face_crop.py`、各 `blender_*/`）。
