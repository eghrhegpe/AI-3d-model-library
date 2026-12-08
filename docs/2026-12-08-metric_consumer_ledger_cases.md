# 2026-12-08 · 读数治理四问：行业机制佐证与一周实验

> 一句话：把「读数有没有人读、方向对不对、测的是不是这一件」拆成四问，各自绑一个有一手出处的外部机制；提案里两条流传的「现成工具」联网查无实据，已替换为等效来源并单列存疑。
> 服役：证据
> 来源：用户提案（2026-12-08）+ 同日联网核实：PyPI / docs.kumiho.io、arXiv 2611.04102、arXiv 2610.16776、Khronos npm、Figma Help、Wiley CGF 2023（10.1111/cgf.14735）、Blender 5.3 Manual、dbt Docs
> 状态：2026-12-08 建；只做佐证与实验设计，不改任何判据；未进 `_archive/INDEX.md`（与 `2026-12-08-external_mesh_qa_checkers.md` 同批待 `table --write`）

## 一、先给结论

1. **四问各有真机制可借，但都不是「拿来即用」的平台**：Kumiho 给「入边 = 消费者」的判据，dbt/Figma 给「未使用 / 被脱钩」的口径词，DRE 与 CGF 给「诊断视图 + 双侧采样」的算法，1GCA 给「证据必须绑定当前构建」的硬规则。
2. **提案中的两条查无实据**：Adobe「DRE」论文是真的（数字全对），但「Tripo 纹理评估脚本沿 UV 边界采样」与「ComfyUI Texture Simple 的 `edge_mae_horizontal`」在公开渠道检索不到。前者替换为 CGF 2023 的接缝不连续检测，后者替换为两个在线瓦片接缝检查器（注意它们测的是**平铺边**，不是资产 UV 岛边界）。
3. **Figma 那套叫法要改**：没有官方「Design System Graph」；对应的是 **Library analytics**（usage / under-used / frequently detached）+ **Check designs**（脱钩件与硬编码值）。
4. **本仓真正的缺口不是算法，是落点**：`S5贴图观感.json` 至今在所有 U2+ 资产上缺位（`S35_CHECK_ABSENT`），64 条黄里主力是 `STALE_FREEZE`——读数测的不是现在这份件。这两条不解决，接多少外部机制都只是加一层展示。

## 二、逐条核实表

| 提案里的机制 | 一手出处 | 可核实的点 | 判定 |
|---|---|---|---|
| Kumiho 图原生 + `DEPENDS_ON` | <https://pypi.org/project/kumiho/0.8.2/>、<https://docs.kumiho.io/dart/concepts.html> | Neo4j 存储；边类型含 `DEPENDS_ON` / `DERIVED_FROM` / `CREATED_FROM`；`get_all_dependents()` 查"谁用我"、`analyze_impact()` 做影响分析 | **已验证** |
| Figma「Design System Graph」usage/unused/detach/override | <https://help.figma.com/hc/en-us/articles/360039238353>、<https://help.figma.com/hc/en-us/articles/39592284074263> | Library analytics 明确提供"最常用组件""**常被脱钩**的组件""**使用不足**的组件"，含插入次数与实例数，每小时更新；Check designs 标记脱钩组件与硬编码值 | **机制真、名字错**（无官方 Design System Graph） |
| dbt lineage 回答"删了会静默打断谁" | <https://docs.getdbt.com/docs/collaborate/explore-projects>、<https://www.getdbt.com/blog/what-is-data-lineage> | 依赖由 `ref()` / `source()` 推断成 DAG；可看 downstream 依赖项目与数量 | **已验证** |
| Adobe DRE：beauty / wireframe / UV-seam+wireframe 三路诊断视图，1,234 件上 86.36% 平衡准确率 | <https://arxiv.org/abs/2611.04102> | 四视图固定机位/光照/背景；1,234 件 TexVerse 人工标注；86.36% balanced accuracy、88.32% bad-asset recall；外部 764 件 88.9% | **已验证（数字全对）** |
| 「Tripo 纹理评估脚本沿 UV 边界采样检接缝」 | Tripo 官方仅见 <https://developers.tripo3d.com/en/models/texture>（纹理生成参数）与 <https://tripo3ds.com/texturing/>（自陈"重复图案在 UV 边界可能漂移或出现可见接缝"），无评估脚本 | — | **查无实据**，替换见下 |
| 「ComfyUI Texture Simple：`edge_mae_horizontal` / 2×2 proof」 | 公开检索无同名节点包 | — | **查无实据**，替换见下 |
| glTF Asset Auditor 的「audit profile」 | <https://www.npmjs.com/package/@khronosgroup/gltf-asset-auditor> | 检查项与通过阈值全部写在 JSON schema；结果是 Pass / Fail / **Not Tested** 三态；含 UV Overlaps、UV Gutter Width、Texel Density、0-1 UV、Inverted UVs；SLOW 项自陈 >1 分钟 | **已验证**（判据结构可直借） |
| 1GCA 的 build digest / epoch 绑定 | <https://arxiv.org/html/2610.16776> | 原文："Every epoch is bound to the current run, build digest, URL, contracts, and verification identity"；"neither accepts evidence from an earlier digest"；"A leftover marker file does not earn credit for the work it was meant to mark, and an output that is well-formed but stale is refused like any other"；确定性检查与模型判断**分开**存放 | **已验证（原句可引）** |
| 接缝不连续的确定性算法 | Maggiordomo et al., *Texture Inpainting for Photogrammetric Models*, CGF 2023, <https://onlinelibrary.wiley.com/doi/10.1111/cgf.14735> | 对每条缝边两侧做**双线性采样**，算 RGB 欧氏距离，沿边平均后与阈值（0–1 强度下取 0.1）比较；超阈标该边及相邻三角 | **已验证**（这正是"沿 UV 边界采样"的真出处） |
| 缝边怎么取 | Blender 5.3 Manual「Is UV Split」<https://docs.blender.org/manual/ko/5.3/modeling/geometry_nodes/mesh/read/is_uv_split.html> | 输出"相邻两面在该边上 UV 不一致"的边选择，可直接当缝边集合 | **已验证**（几何原语） |
| 平铺接缝检查的在线实现 | <https://www.playtex.ai/texture-seam-checker>、<https://labs.xo3d.co.uk/seamless-texture-checker/> | 分别报左右/上下边误差、角点连续性、2×2 或 3×3 重复预览、按 PBR 通道分别比 | **已验证但口径不同**：测平铺边，不测 UV 岛缝 |

## 三、四个动作各借什么、明确不借什么

### 3.1 消费者账：借"入边"，不借图数据库

- **借 Kumiho 的判据**：一条读数没有入边（没人读）＝零消费者。落地成本为零：不需要 Neo4j，先在 `docs` 建三列表（读数名 / 读取阶段 / 读到什么值会改动作）。
- **借 Figma/dbt 的口径词**：`consumed` / `unused` / `detached`（被下游绕过改成手判）；`unused` 不是"待优化"，而是**降级为描述性并从首屏撤掉**。
- **不借**：Kumiho Cloud、dbt 平台、任何图数据库依赖。本仓的图就是 `run.py` 的调用点 + `checks.*` 的消费字段。
- **本仓映射**：`S35_CHECK_ABSENT` 证明贴图观感这一层**根本没有消费者落点**；`RULE_REV_UNKNOWN` 证明读数连"判据版本"这条入边都没记。

### 3.2 方向标定：先取缝边，再双侧采样

- **借 CGF 2023 的算法**（见上表）：这是可复算、可设阈值的确定性读数，不依赖模型。
- **借 DRE 的方法论**：诊断视图独立于 beauty 渲染；三路里"UV 缝 + 线框"一路专门暴露贴图组织问题。**不借**它的 ViT 分类器——86.36% 是在 1,234 件人工标注集上得到的，本仓没有标注集，直接引用等于拿别人的数据集当自己的验收线。
- **借 Blender `Is UV Split`** 取缝边，避免自写第二套 UV 拓扑解析。
- **本仓适配**：丛雨 + 四步扰动（UV 平移 0.5、水平翻转、1.5× 缩放、缝错位），只跑 3 条读数，逐条记方向；方向与肉眼相反的标 `direction_unverified`，不进首屏。

### 3.3 `S5贴图观感.json`：profile 不是全量清单

- **借 Khronos 的 schema 结构**：检查项、阈值、开关全在一个 JSON 里；结果三态 `pass / fail / not_tested`（对应本仓 `verdict_map` 的六档，`not_tested` 不许写成 pass）。
- **借 1GCA 的分层**：确定性项（缝像素差、UV 重叠、岛短边）直接算；感知项（糊不糊、像不像参考）走人判/模型判，**两类同报告、不同字段**，不互相顶替。
- **落地范围**：到 U2+ 的资产必检三项（接缝 / 串色 / 四视图），颜色与糊按资产类型可选；没进 profile 的读数不参与该步决策。
- **本仓映射**：这正是补 `S5贴图观感.json` 的现成格式，不必新造第五套口径。

### 3.4 返工命中率：把「stale」从读数问题里拆出去

- **借 1GCA 的硬规则**：证据必须绑定当前 build 摘要与 epoch；过期但格式完好的报告与其他失败**同等拒绝**；"占位标记文件不能替它本该标记的工作领信用"。
- **本仓映射**：`STALE_FREEZE` 就是这个机制的缺失形态——探针读数绑的是旧指纹。补法不是删读数，而是给每条读数加"交付件指纹 + 工具版本"两列，gate 只认两份都匹配的。
- **三列账**（提案两列的修正版）：声称触发读数 / 实际改动 / 构建摘要是否匹配。一周后：**匹配且 0 命中** → 真该删；**不匹配且 0 命中** → 问题在冻结脱钩，不是读数。

## 四、一周实验（先不写新码）

| 天 | 动作 | 产出 | 停止条件 |
|---|---|---|---|
| D1 | 消费者账三列表，覆盖 `glb_uv_peek` / `glb_uv_overlap_peek` / `uv_area_budget` / `tex_probe` / `seam_slip` / `quad_seam` / `show_island` / `pack_textures` / `b1probe/*`（beta） | 每行三列填满或标 `unused` | 任一行填不出"改什么动作"即停，直接标 unused |
| D2 | 丛雨四步扰动 + 3 条读数 | 12 个方向读数 + 4 张对比图 | 某条读数在两次扰动上方向自相矛盾 → 标未标定 |
| D3 | `S5贴图观感.json` profile 草案 | 一件资产跑通三态 | 出现只能填 warn 的项 → 拆成确定性/感知两栏 |
| D4–D7 | 返工三列账（从最近 10 次返工回溯） | ≥10 条记录 | 指纹列取不到 → 先修 `manifest --note` 再记账 |

**验收判据（可证伪）**

1. 首屏读数条数下降 ≥40%，且 `entrycheck` 的闸数不减；
2. 四步扰动里每条读数方向与肉眼一致 ≥3/4，否则标未标定、不进首屏；
3. `S5贴图观感.json` 在 6 件成品上产出，每项都有可复核证据（数值或图）；
4. 一周后"构建匹配但 0 命中"的读数 ≥3 条 → 删；"构建不匹配"的读数 → 转成冻结修复任务，不计入删除。

## 五、存疑与不借（防止把幻觉写进证据层）

- **不引入** Neo4j、dbt、ComfyUI、ViT 分类器任何运行时依赖；本文只借判据与算法结构。
- **不引用** DRE 的 86.36% 作为本仓目标值（数据集、标注口径、任务定义都不同）；它只证明"诊断视图 > beauty"这条方法论。
- **不混用** 平铺接缝检查器（PLAYTEX/XO3D）与资产 UV 缝：前者测纹理四边能否无缝重复，后者测同一件资产上缝两侧颜色是否连续；同一读数名不许两用。
- **未溯源清单**：Tripo 纹理评估脚本、ComfyUI Texture Simple、Figma Design System Graph——三条均未在公开渠道找到，若后续有内部出处再补；在此之前不作为佐证引用。

## 六、实测回收（2026-12-08 21:05，本机 4 核 / 7 GB，纯 numpy 合成件）

四个机制各自落成一个可重跑的测试脚本，`run.py selftest --only <名字>` 单独跑，全绿（合计约 4s）：

| 脚本 | 测的机制 | 关键读数 | 结论 |
|---|---|---|---|
| `test_seam_sampling_stats.py` | CGF 缝不连续判据的有效域 | τ=0.02、δ=0.10：n=2 检出 0.535 → n=256 检出 0.935；τ=0.10 时零差均值 **0.121 > 阈值 0.10**，FPR 与 TPR **同时为 1.000**，而 AUC 仍 **1.000** | 样本量压的是方差，压不掉校准：闸门"恒红"不是因为分不开，是整段越过阈值；加采样点/加缝长都救不了，只能换判据或按内容差分段校准 |
| `test_uv_gutter_resolution.py` | Khronos UV Gutter/Overlap 的分辨率依赖 | gap_uv=0.002：512 判 fail、2048 判 pass；4px 口径下 1024 仍 fail；栅格耗时 5.8ms(256) → 1682ms(4096) | 判定翻转点 = 所需像素 / gap_uv，可解析算出；"2K 还是 4K"是判据参数不是偏好；成本随 N² 涨，4096 单次 1.7s 本机扛得住 |
| `test_evidence_stamp.py` | 1GCA 证据盖章与覆盖率 | 7 态矩阵：缺证据=wait（不是 pass）、占位标记=refuse、同文旧 epoch=refuse；覆盖 = 新鲜率×消费率（0.5×0.5=0.25） | `STALE_FREEZE` 的正确处置是"拒绝"，不是记一条黄；覆盖率是乘法，两处各掉一半就只剩四分之一 |
| `test_consumer_ledger.py` | Kumiho 式入边 = 消费者 | 合成夹具 3 态分类正确；真树 6 个 `checks.*` 键**全部有读点（0 非消费）**；贴图观感一族**没有键** | 本仓旧键没有死重，"读数没人读"不是现状——缺口是**观感这族连行都没有**（对应 `S35_CHECK_ABSENT`），第一步应"加入口"而不是"删旧键" |

**边界**：四个脚本都用合成件，测的是判据的统计与工程性质，不是真资产的判别力；τ=0.02/0.10 是假设的内容差，本仓真实 τ 要用受控扰动（§四 D2）标定后才能替换。消费者账只扫编排/判据层 107 个脚本（全树 571 个在慢盘上要 3s，且"读读数的人"只可能在这一层）。

## 七、行业先例核实与「归一化」实测（2026-12-08 21:20）

**先说核实**：这一轮提案里四条新引证，只有一条站得住，一条部分可用，两条查不到。

| 说法 | 检索结果 | 判定 |
|---|---|---|
| AMARBARO `texture_check`：边缘差÷内部差，>1.6 fail，实测 2.17 被拦、23 件通过 | 公开渠道只找到同名的个人站点（dev.to/amarbaro）与博客，**没有该工具、也没有这两个数** | 查无实据 |
| canic CI `allow_missing_or_stale_evidence` | `docs.rs/canic-host` 的 `PolicySummaryRulesV1` 确有该字段（`Option<bool>`），语义即"缺失/过期证据是否放行" | 已验证 |
| UV 至少 4 texel padding | Unreal 官方文档：DXT 按 4×4 块压缩，4 texel 是防渗色的下限——**这正是 4px 口径的物理来由** | 已验证 |
| Game-Ready：UV overlap >0.5% warn、>5% fail；texel density px/m 带 p95÷p5 spread | 未检索到该阈值与 spread 口径的出处 | 未证实（可作设计建议，不作佐证） |

**再说实测**：新增 `test_seam_ratio_normalization.py`，把「换分母」这件事证伪了。合成件按真纹理造（ρ=0.8 二维相关、缺陷只在缝首列），三种分母同台：

| 判据 | τ=0.02 零差 | τ=0.06 零差 | τ=0.10 零差 | τ=0.02 δ=0.10 | τ=0.10 δ=0.10 | τ=0.10 δ=0.20 |
|---|---|---|---|---|---|---|
| A 绝对阈值 >0.10 | 0.000 | 0.000 | **0.708** | 0.500 | 0.938 | 1.000 |
| B 内部比值 >1.6 | 0.021 | **0.812** | **0.938** | 1.000 | 0.979 | 1.000 |
| C 零缝自校准 z>3 | 0.042 | 0.000 | **0.000** | 1.000 | **0.104** | 0.896 |

零缝自校准的尺度：μ0/σ0 = 0.031/0.0029（τ=0.02）、0.071/0.0109（τ=0.06）、0.119/0.0171（τ=0.10）。

**三条结论**：

1. **比值判据不是修法，是换一种偏置**。真纹理内部相关（ρ=0.8）会把分母压小，零缝比值本身就接近阈值——τ=0.10 时 FPR **0.938**，比绝对阈值的 0.708 更糟。「1.6 是普适常数」这个说法，在公开渠道没有出处，实测也不支持。
2. **能救的是「同资产零缝自校准」**：用同一件资产、无缺陷缝的样本标出 μ0/σ0，再把缝读数换成 z 分。零差 FPR 压到 0.00–0.04，干净内容上 δ=0.10 的检出仍是 1.000。
3. **但它有物理下限**：τ=0.10 时 δ=0.10（缺陷幅度等于内容起伏）检出只有 **0.104**，硬抓只能靠误报换召回；δ=0.20 时回到 0.896。所以判据参数表里要登记 τ，并规定 **δ/τ<1.5 的缝不交颜色判据**，改走 UV/几何证据（缝两侧拓扑断裂、岛短边、缝走向）。

## 八、认账、两处补强与还差的一件（2026-12-08 21:35）

**溯源更正**：§七 里那两条查无实据的引证，提案人已确认是编造的——AMARBARO 的工具名、1.6 阈值、
2.17/23 件，Game-Ready 的 0.5%/5% 与 spread ×4/×8，都没有出处。这不是「引证不严谨」，是把设计建议
伪装成外部佐证，本页此后不再引用。canic 字段与 4 texel padding 属实；但「DXT 4×4 块防渗色」这段
物理来由是本文补的，提案原文只写了「4px 口径」。

**补强一：零样本取法本身就是偏置源**（`test_seam_null_sampling.py`，被测资产 τ=0.06、ρ=0.8）

| 零样本取法 | μ0 / σ0 | FPR(δ=0) | TPR(δ=.06) | TPR(δ=.10) | TPR(δ=.12) |
|---|---|---|---|---|---|
| N1 连续缝（同块相邻两列） | 0.038 / 0.0039 | **1.000** | 1.000 | 1.000 | 1.000 |
| N2 跨块同 τ（正确） | 0.071 / 0.0092 | 0.000 | 0.125 | 0.792 | 0.979 |
| N3 跨块高 τ（"保守一点"） | 0.230 / 0.0365 | 0.000 | 0.000 | 0.000 | **0.000** |

取法一错，结论就反向：用「看起来肯定没问题的连续缝」标定，σ0 被相关性压到同分布的 42%，正常缝
FPR=1.000；用「更花的资产」标定，σ0 被放大到 4 倍，δ=0.12 的缺陷检出直接归零。**三种取法没有哪种
更安全，只有同分布这一条**。因此取样规则必须写死三条：缝位来自同一资产的跨岛/跨块缝、与待测缝同 τ、
取样数进参数表。三条缺一，z 分就不是判据，是可调旋钮。

**补强二：分流是换通道，不是豁免**（`test_seam_channel_routing.py`）

- 10 态闸门：适用通道缺证 → `wait`；旧构建证据 → `refuse`；拿另一通道的 pass 去救 → `refuse`；
  δ/τ 未知 → `wait`。
- 不适用的通道**连否决权都没有**（颜色判据在 δ/τ<1.5 区间的 fail 不得拦几何 pass）——否则分流
  名存实亡，等于「颜色仍然说了算」。
- 覆盖：δ/τ 全域严格二分（1.49→几何、1.50→颜色），不留灰带。
- 关键不变式：适用通道缺证/过期/失败时，32 种证据组合里 **0 例 pass**——逃逸口与通道顶替同时被挡死。
- 前提：几何侧必须真有一条可执行判据（缝两侧拓扑断裂、岛短边、缝走向）。若没有，`wait` 会永远等下去，
  那时该修的是几何判据，不是把颜色阈值调松。

**还差的一件**：D2 标定时把「零缝样本怎么取」与 τ、分辨率并列，作为第三号判据参数登记
（缝隙来源 / 同 τ / 样本数）。否则 §七 的 z 分只是换了个名字的绝对阈值。

> 姊妹篇：检查器判别力与落地形态见 `2026-12-08-external_mesh_qa_checkers.md`（本文只管"指标治理机制"，不重复逐项对照工具）。
