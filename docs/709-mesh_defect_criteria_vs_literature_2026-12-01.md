# 709 — 缺陷判据的文献口径对照与对齐评估（2026-12-01）

> 一句话：**缺陷判据的文献口径对照**：非流形/边界/连通块/绕向/体积都有标准定义，但「负体积」漏了闭合前提——存量 637 个负体积件里 632 个（99.2%）是开壳/薄壳，体积符号无意义；`hole_ratio` 是比例代理非拓扑量（标准量是 \( s/b/g \) 与 \( \chi \)）；面骨比/形变 gate 无论文可对。对齐优先级：负体积加闭合前提（**已落地**：3,524 件里负体积 185→2，同时给开壳件加 `vol_na`「体积不适用」中性灰，不伪装健康）> 补边界环数（30 行）> 非流形顶点（暂缓）
> 服役：现役
> 来源：本机实测（存量 41 份 parts.json 普查 + 6 篇文献/手册）
> 状态：12-01 建

## 一句话

`part_peek` 的拓扑判据（非流形/边界/连通块/绕向/体积）在文献里有标准定义，**但「负体积」漏了闭合前提**：
存量 637 个「负体积」件里 **632 个（99.2%）是开壳或薄壳件**，体积符号对它们没有意义；
阈值类（`hole_ratio > 0.5`、`nm_ratio > 2%`、面骨比、形变 gate）没有论文可对，是自定工程尺。

## 对照表

| 我们的判据 | 文献术语 | 依据 | 口径是否等价 |
|---|---|---|---|
| `nonmanifold_edges`（>2 面共用边） | singular / non-manifold edge | CGAL PMP 修复手册；JCST 综述列为独立缺陷类 | ✅ 等价 |
| `boundary_edges`（1 面共用边） | boundary edge | 边界边数 ≠ 洞数；洞数 = **边界环数 b** | ⚠ 只测了边数，没数环 |
| 焊 0.1 mm 连通块 = 「件」 | shell / connected component，\( s \) | Euler–Poincaré \( \chi = V - E + F = 2(s-g)-b \) | ✅ 等价（焊容差自定） |
| `neg_vol`（有符号体积 < 0） | signed volume，负 = 整体外翻 | Mirtich 1996（散度定理）；**仅对闭合 2-manifold 有定义** | ❌ 缺闭合前提 |
| `flip_edges`（绕向冲突边） | inconsistent orientation | 相邻面沿共享边应反向 | ✅ 等价 |
| `sheet`（`|vol| < 1e-8`） | zero volume part / sheet | WSCG 网格错误综述 | ✅ 语义等价，阈值自定 |
| `hole_ratio > 0.5` → 碎/开壳 | 无对应量 | — | ❌ 比例代理，非拓扑量 |
| `nm_ratio > 2%` | 无对应量 | — | ❌ 自定阈值 |
| 面骨比 2,000 / 10,000 | 无 | — | ❌ 工程经验（VRoid 173 是参考值） |
| 形变 gate = 身高 × 0.9% | 无 | — | ❌ 自定尺（商用模型同口径也有 22–49% 单骨超线） |

来源：JCST《Fixing Geometric Errors on Polygonal Models: A Survey》；WSCG《Survey of Errors in Surface
Representation and their Detection and Correction》；CGAL Polygon Mesh Repair 手册；arXiv 2301.13656
（manifold 四条件：edge-manifold / vertex-manifold / intersection-free / orientable）；
arXiv 2511.11618（shells \( s \) / boundary curves \( b \) / genus \( g \) 与 \( \chi \) 的关系）；
Mirtich, *Fast and Accurate Computation of Polyhedral Mass Properties*, JGT 1996。
链接清单见本节末。

## 三处不一致（按严重度）

**① 负体积缺闭合前提（真 bug 级）**

散度定理算体积要求曲面闭合；开壳件的「体积」取决于你把开口怎么补，符号无意义。
实测存量 41 份 `*_parts.json` / 637 个 `neg_vol=1` 的件：

- 开壳或薄壳（`boundary_edges > 0` 或 `sheet=1`）：**632 件（99.2%）**
- 真闭合（`boundary_edges == 0` 且 `sheet == 0`）：**5 件**（其中 3 件 ≥30 顶点）
- 同时带「碎/开壳」标签的：351 件（55%）

也就是说，现在 GUI 里「负体积 → 本地翻法线（286 件）」这条处置建议，绝大部分指向的是开壳件——
那些件真正该做的是补面，不是翻法线。与 `docs/707` 的口径统一叠加后，这个噪声会直接进处置排序第一位。

**② 「碎/开壳」用边界边比例代理，不是拓扑量**

标准做法是数三个量：\( s \)（连通块）、\( b \)（边界环）、\( g \)（亏格），由
\( \chi = V - E + F = 2(s-g) - b \) 联立。`hole_ratio = 边界边 / max(边界+非流形+面数, 1)` 把
「一条长破口」与「碎成几十片」压成同一个数：前者边界边长，后者件数多。
另外文献里「hole」有两种意思（genus 孔 vs 边界环），我们「碎 / 开壳」的命名正踩在这个混用上。

**③ 只测非流形边，没测非流形顶点**

顶点一环不是单一扇面（两片只在一个点相接）在 CGAL 有专门判定 `is_non_manifold_vertex`；
我们只数边。生成件「两片针尖相接」这类缺陷目前算健康。

## 对齐决策

| 项 | 收益 | 成本 | 风险 | 建议 |
|---|---|---|---|---|
| ① 负体积加闭合前提 | 消 99.2% 伪标签；处置列「翻法线」从 286 回到个位数，排序与任务卡才可信 | 1 行条件 + 重跑 `part_peek` 读数（存量 41 份可批量重生成） | 真闭合的 5 件仍会报，符合预期；不需改前端 | **对齐，优先做** |
| ② 补 \( b \)/\( g \)，用拓扑量替代 `hole_ratio` | 「碎 vs 一条破口」能分开；与文献口径一致，换生成端不用重标 | ~30 行边界环追踪 + 改一个 flag 的判词；**阈值仍是自定**（文献只给量，不给阈值） | 会改变存量「碎/开壳」分布，需重新标一次阈值 | 下一轮，先出「b 分布」读数再定阈值 |
| ③ 非流形顶点 | 补一类现在看不见的缺陷 | 半 edge 一环遍历，中等 | 无下游判据依赖，短期只是多一个 flag | 暂不做，等有实例驱动 |

### ① 加闭合前提的预演（存量 2,381 件，按现有读数模拟移除负体积 token）

| 主类别 | 对齐前 | 对齐后 |
|---|---|---|
| 负体积 | 286 | **5** |
| 健康 | 0 | 208 |
| 非流形 | 495 | 564 |
| 碎裂 / 开壳 / 薄壳 | 910 / 660 / 30 | 910 / 660 / 34 |

- 主类别变化 281 件，其中 **208 件变成「无任何标签」**、69 件转非流形、4 件转薄壳。
- 那 208 件是「开壳但 `hole_ratio ≤ 0.5`」的正常裙片/发片件——本来就只是体积符号在报警。
- **注意别把「不适用」说成「健康」**：开壳件不能判体积，正确显示是「体积判据不适用（开壳）」，
  不是绿色 ✓。与 `docs/707`「未识别别伪装健康」是同一条原则；实现时要么留一个信息位，要么在 UI 说明里写死。

**不对齐的**：面骨比、形变 gate、权重覆盖率、`nm_ratio` 阈值——这些没有论文可对，是项目自定尺；
对照文献不会让它们变「权威」，只会变成「有文献术语装饰的自定尺」。别为它们找背书。

## 复算口径

本轮数字是 **2026-12-01 对存量 41 份 `*_parts.json` 的一次性普查**（不是生成块，未挂 `auto:` 记号）：

- 母集：`parts[]` 里 `suspect` 非空的件（2,381 件）
- `neg_vol=1` 的件：637；其中「开壳/薄壳」= `boundary_edges > 0` 或 `sheet == 1`
- 「真闭合」= `boundary_edges == 0` 且 `sheet == 0`
- 判据字段全部来自 `part_peek.analyze()` 已写出的 `parts[]`，不需要开 Blender；
  重跑时用 `python _rigcheck\part_peek.py <源> --json <读数>`（CLI 只认 `--json`），口径不变读数即可复现。

## 对齐①落地（2026-12-01 执行，commit 见工具仓）

**改了三处代码 + 一次存量重算**：

| 位置 | 改法 |
|---|---|
| `part_peek.py` 写 `parts[]` | `neg_vol = 1 if (volume < 0 and boundary_edges == 0) else 0`；新增 `vol_na = 1 if (boundary_edges > 0 or \|volume\| < 1e-8) else 0` |
| `part_peek.py` 拼 `suspect` | `负体积` 只在 `neg_vol` 时追加（已带闭合前提）；`vol_na` **不进 `suspect`**，只作独立字段，免得被 `flag_of` 当成新类别串 |
| `part_peek.py` `print_report` | 件表「标记」列对 vol_na 件显示「体积不适用」，并单列一行「体积判据不适用 N 件」 |
| `configs.js` / `app.js` | 新增 `VOL_NA = {code: 7, name: '体积不适用', color: '#8b93a1'}`；3D 判据分色对「无其它判据且 `vol_na`」的件涂**中性灰**而非健康绿；图例 8 项；逐件表标记列、点选引导、两版件级 Δ 表同口径 |
| 存量 41 份 `*_parts.json` | 12 份源在 → 直接重跑；29 份源已丢失 → 从 git HEAD 重建后按同一规则重算派生字段（`volume`/`boundary_edges` 是纯函数，等价重跑，不回源） |

**先加合成案例再改代码**（`e1_synthetic_test.py` 新增 `case_negvol_open`：无盖壳 5 面全翻）：

- 改前：`#20 8顶 边界4 … 负体积 开壳80%`——体积符号无定义却报负体积，正是要修的那类。
- 改后：`开壳80%` + 「体积判据不适用 1 件」；闭合翻面件 `case_negvol` 仍报「负体积」（防回归）。
- `hollow`/`sheet`/`baseline` 三个既有案例读数不变。

**存量 41 份 / 3,524 件，按 `rigcheck_util.flag_of` 主类别**：

| 主类别 | 改前 | 改后 |
|---|---|---|
| 健康 | 1643 | **1774** |
| 薄壳 | 24 | 27 |
| **负体积** | **185** | **2** |
| 碎裂 | 793 | 793 |
| 开壳 | 537 | 537 |
| 非流形 | 342 | 391 |

- `neg_vol=1` 的件 446 → 2；`vol_na=1` 2,903 件（开壳/薄壳全集，含本来有其他标签的）。
- 迁移守恒：负体积 −183 = 健康 +131 + 非流形 +49 + 薄壳 +3。
- 那 2 件真负体积：一件在百可花 v1 线上、一件常陆茉子-校服1（边界 0 / vol −1e-6，定义成立但量级极小，值不值得处置另说）。

**局限与遗留**：

- `vol_na` 只作显示标记，**不进「可疑件」计数、不进处置排序、不列进绑骨任务卡**——它不是待办，是「这条判据对这件没话说」。要不要改这个取舍待拍板。
- 29 份源已丢失，重算依赖旧读数里的 `volume`（当年已 `round(v, 6)`）。对闭合件无影响（体积远大于 1e-6）；对薄片件本就不判体积。
- 前端已在 `applyData` 里按 `parts[].vol_na` 现算铺色，存量 `*_three.json` 不必重跑；但若之后重跑 `obj_three`，它的逐顶点 `flags` 仍是 `flag_of(suspect)`（无 vol_na 信息），前端现算优先逻辑会盖住它。

## 来源

- JCST, *Fixing Geometric Errors on Polygonal Models: A Survey* — https://jcst.ict.ac.cn/en/article/pdf/preview/1508.pdf
- WSCG, *Survey of Errors in Surface Representation and their Detection and Correction* — http://wscg.zcu.cz/WSCG2007/Papers_2007/short/B79-full.pdf
- CGAL, *Polygon Mesh Repair (User Manual)* — https://cgal.github.io/9717/v0/PMP_Mesh_repair/index.html
- arXiv 2301.13656, *A Survey and Benchmark of Automatic Surface Reconstruction from Point Clouds*（manifold 四条件）— https://arxiv.org/html/2301.13656
- arXiv 2511.11618, *On The Topology of Polygonal Meshes*（\( s/b/g \) 与 \( \chi \)）— https://arxiv.org/pdf/2511.11618v2
- Mirtich, *Fast and Accurate Computation of Polyhedral Mass Properties*, JGT 1(2), 1996 — https://dl.acm.org/doi/10.1080/10867651.1996.10487458
- CCCG 1996, *Correcting Topological Defects of Tessellations*（edge degree 判据）— http://www.cccg.ca/proceedings/1996/cccg1996_0009.pdf
