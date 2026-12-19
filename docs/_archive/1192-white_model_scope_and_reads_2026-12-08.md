# 1192 · 白模能回答什么、不能回答什么（2026-12-08）

> 状态：分析 + 原型读数工具 `tools/viewer/clayqa.py`；2026-12-08 落档（头部 2026-12-08 补）
> 一句话：白模是「形体真相锚点」——它把材质、颜色、贴图噪声全部拿掉，只留轮廓、体积转折和受光。它**不撒谎**（同一件白模与贴图版轮廓差 5.8%），但它**回答不了** UV 拉伸、贴图色差、水密、壁厚、内部穿模——这些必须另走几何读数。所以「只让 AI 哦一下」不是白模的问题，是我们只产图、不产数、也没告诉读者这张图能回答哪几个问题。
> 服役：证据
> 来源：用户「白模工具好像也就让 AI 哦一下」+ 联网检索的行业口径（Morphic clay render 词条、Tenjisoft 生产流程、Sarah Clarity 的 pass 体系、Arkenyx 剪影测试、NeurIPS Cue3D 评价协议）

## 一、行业怎么用白模（不是玄学）

- **白模 = 形体的真相锚点**：统一中灰材质、保留灯光，只判「形状读不读得出来、光往哪儿落、构图稳不稳」；颜色和贴图会掩盖问题，所以贴图之前先看白模<RichMediaReference>["https://morphic.com/3d-glossary/clay-render"]</RichMediaReference>。
- **必须用中灰，不要纯白**：纯白在强光下会过曝，把要检查的明暗关系压平<RichMediaReference>["https://morphic.com/3d-glossary/clay-render"]</RichMediaReference>。
- **白模和线框分工**：白模看形体与光影，线框看拓扑与面数，不能互相替代<RichMediaReference>["https://morphic.com/3d-glossary/clay-render"]</RichMediaReference>。
- **标准动作是「贴图前跑一次 clay/greybox，确认剪影可读」**：Tenjisoft 把 clay/greybox 当作贴图前的必经 look test，明确目标是「silhouette readability」，问题在这一步解决，而不是等材质画完<RichMediaReference>["https://tenjisoft.com/Blogs/Blog1TenjisoftWorkflow.html"]</RichMediaReference>。
- **clay pass 只回答形态问题**：「头身比对不对、四肢位置对不对、体块分布对不对、平面转折清不清楚」；它不负责材质，也不该被材质风格化<RichMediaReference>["https://sarahclaritystudios.com/chapter-2-lighting-renders-and-material-id-passes/"]</RichMediaReference>。
- **评测要按玩家距离看剪影**：把角色画成纯黑形状、缩到只剩外轮廓，检查头/躯干/四肢/标志道具/站姿是否仍可辨认<RichMediaReference>["https://arkenyxgames.com/3d-character/"]</RichMediaReference>。

## 二、可量化的部分（学术侧的对应指标）

单图生成/重建的标准评测里，与白模直接相关的是 **多视角剪影 IoU（silhouette IoU）**，它补的正是 Chamfer 距离「不看面片连通性」的短板；此外还有 Normal Consistency 与 F-score<RichMediaReference>["https://arxiv.org/pdf/2208.02676"]</RichMediaReference>。无参考场景下也有专门量「表面破洞/不连续」的指标（ASIS 一类），思路是拿理想形体掩码和实际渲染掩码比，专门抓 density holes<RichMediaReference>["https://www.mdpi.com/1424-8220/26/21/7014"]</RichMediaReference>。

翻成我们的语言：白模图能算的只有「剪影」这一族——占比、长宽比、镜像对称、多视图面积一致、剪影内的洞（连通块数/填充率）。这也是为什么纯看图给不出「这模型好不好」，它只能给「剪影这一层」的读数。

## 三、实测：白模不撒谎，但我们的白模图信息量不足

同一件 `matsuri_tripo_animated`，白模版与贴图版同机位：

| 指标 | 白模（gray_制服） | 贴图（shots_制服） |
|---|---|---|
| 剪影像素面积 | 113,897 | 107,252（−5.8%） |
| 包围盒长宽比 | 0.293 | 0.293（完全一致） |
| 画幅占比 | 10.9% | 10.2% |
| 剪影连通块 | 9 | 21（贴图把碎发/暗部又切碎） |
| 灰度均值 / 过曝像素 | 150 / 0% | 115 / 0% |

结论两条：

1. **白模对「形体」是忠实的**：轮廓面积差 5.8%、长宽比一字不差。白模没有骗人，它只是只答了形体这一题。
2. **我们的白模图太小、太碎**：主体只占画幅 11%，890px 高但只用了中间一条；剪影连通块 9–52 个，说明网格本身碎片化（与 1191 的结论咬合：碎片的轮廓是有洞的）。在这种图上，人和 AI 都只能「哦」——不是读者不行，是图上没有可判的信息。

## 四、白模回答不了、必须走几何读数的

| 问题 | 白模图能看出吗 | 该用谁 |
|---|---|---|
| UV 拉伸、贴图错位 | 不能（贴图版也未必看得出） | UV 交叉检查 / 贴图对照 |
| 水密、非流形、绕向 | 不能（开口壳照样渲得漂亮） | `defect_inv` |
| 壁厚、可打印性 | 不能 | `defect_inv` + 切片器 |
| 内部穿模（不出轮廓） | 不能 | `defect_inv`（同件 ≥2mm 自交） |
| 碎片化 | 部分能（剪影有洞、连通块多） | `defect_inv.fragmentation`（客观） |
| 比例、剪影可读性、受光 | **能，且这是它唯一的强项** | `clayqa`（原型） |

## 五、原型工具 `tools/viewer/clayqa.py`

输入 front/side/back 三视图，输出：画幅占比、包围盒长宽比、贴边裁切、镜像 IoU、连通块数、灰度均值/过曝、细节能量（轮廓内梯度）。已在 `gray_制服` / `shots_制服` 上跑通。

**校准状态（必须写明）**：只有「画幅占比、贴边、过曝」三项是硬判据；镜像 IoU 与连通块数受姿势/碎发/背景阈值影响，当前只能做**同件前后对比**，不能跨件横比（`pose_std_congyu_uniform` 标准件实测镜像 IoU 0.441、连通块 52，说明阈值还没校好）。这条不写清楚，下一轮又会变成「数字看着专业但不可信」。

## 六、下一步

1. 给白模图加**纯黑剪影图**（行业标准做法），它比灰模更能暴露破洞与碎块，也更容易算 IoU。
2. `clayqa` 的镜像/连通块阈值用 3–5 件已知对称的 T-pose 件校准，校好之前不进判词。
3. 取景改成「主体占画幅 ≥40%」，这是当前最便宜的信息量提升——现在 11% 的图，等于让人拿放大镜看形态。
4. 白模读数只回答「剪影层」，判词必须与 `defect_inv`（几何层）并列展示，不能互相替代。
