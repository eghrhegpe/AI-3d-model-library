# G1 出口体检·跨件 clearance 分档（G2 前最后一道几何账）

## 这张卡解决什么

白模选完版、还没进 UV 时，回答一个问题：**这批穿模能不能靠有限、局部、不破坏拓扑的推离收住，还是要回生成端？**

这张卡的位置是 G1 出口体检与 G2 网页 UV（s4a）之间。**顺序不能倒**：先展 UV 再发现要大范围 clearance，UV 岛与后续贴图一起返工。

> 一句话：`cross` 对数是严重度样本，**壳数才是工作量**。报数必须同时给「原始对 / 空间簇 / 外来壳」三层，缺一层就能把人带沟里。

## 口径（与 ADR-016 一致，改动须走 ADR）

| 量 | 值 | 说明 |
|---|---|---|
| `SI_LAYER` 起修线 | **5 mm** | 用户拍板；13 mm（1% 对角线）只记录，**不是硬门槛** |
| 簇半径 | 10 mm | 聚类合并半径，改它必须重出全部读数并标注 |
| `penetration_depth` | 顶点到对面**三角形所在平面**的有符号距离 | **不是 SDF 真深度**；正文一律写「顶点到平面的有符号距离」 |
| 同件自卷 `same` | 0 容忍 / 回生成端 | 不在这张卡的处理范围内 |
| 结构硬门禁 | H1 身体连通 / H2 脚独立 / H3 裙独立 | 任何 clearance 动作**须保持**它们为 PASS |

## 三层计数（缺一层就误判）

```
原始对 892  →  件对 48  →  空间簇 136  →  外来壳 24
```

- **原始对**：算法命中的 triangle pair 数。一个 20 mm 的口子能贡献几十对，**不能当缺陷数读**。
- **件对**：把「件 A × 件 B」合成一格，回答「责任落在谁身上」。
- **空间簇**：按半径合并相邻命中点，回答「要动几刀」。
- **外来壳**：独立成一个连通件的非身体部分，一个壳 = 一次外推的量——**这才是排期的单位**。

  壳要按**两套口径**各数一遍：
  · **仅身体**（`pairs`/`clusters`）= 该壳与身体主件之间的簇；
  · **全伙伴**（`pairs_all`/`clusters_all`/`partners`）= 该壳与所有件的簇。

  实测教训（特莉波卡 v3）：仅身体口径给出 24 个外来壳，全伙伴口径是 **41 个**——另外 17 个壳压根不碰身体，只在头饰/胸袖之间互穿，在身体口径里整行消失。排批看全伙伴列。

同一批数据可以同时读成两种形态，这正是最容易吵起来的地方：

- 按**簇数**读：136 簇 ≫ 25 → 判「全身分散」；
- 按**壳**读：24 个外来壳、其中 20 个 ≤4 簇、13 个只有 1 簇 → 判「局部集中」。

两者都不算错，但**只有壳口径能指导修模**（一次外推 = 一个壳）。所以裁决写成「按簇计数落在哪一档 + 按壳聚合落在哪一档」两行，由人拍；脚本只出读数。

## 裁决三档

| 档 | 形态 | 动作 |
|---|---|---|
| A | 少数件对 × 少数簇，且不触碰结构门禁 | 局部 clearance，单批收口 |
| B | 多个高度带 / 多个壳，但每壳可整壳处理 | **分批 clearance**（按壳切批，见下） |
| C | 全身分散、同件反复自交、或修复要动拓扑 | 回生成端评估 |

判 B 时**必须**给出：批次清单（每批哪些壳、多少对、最深多少 mm）、每批的结构不变量检查项、批次之间是否互相影响（同一壳出现在两批里就是切错了）。

对用户的说法（例）：「穿模集中在一部分外壳件上，按壳可以分成 3 批局部推离，不用回生成端；每批做完会复查非流形边和翻转面有没有增加，批与批之间互不影响。」（批数、读数按实测替换；措辞按 [voice](voice.md)。）

## 第 0 步：方向筛选（每个壳先试再动）

**「1 簇 = 好修」是错的。** 实测 #18（313 面、仅身体口径 1 簇 44 对、最深 11.3 mm）往外推 2 mm 后：

| 试法 | 5 mm 原始对 | 与身体 | 新生成 |
|---|---|---|---|
| 基线 | 892 | 44 对 1 簇 | — |
| 远离身体 2 mm | 900 | 50 对 2 簇 | 与头发 #11 新增 2 对，最深 **21.5 mm** |
| 径向内缩 1.5 mm | 890 | 41 对 1 簇 | 与 #11 1 对 |

壳被两个件夹住时，外推等于把这一侧压进另一侧。所以每个壳先跑三方向：`away`（远离伙伴）/ `radial+`（外扩）/ `radial−`（内缩），只有「5 mm 原始对下降 **且** 不新增 ≥5 mm 深穿」的方向才算可用方向。

内缩也是合法动作：埋在头发里的发饰，内缩 1.5 mm 就够，视觉零代价。反过来，收益 <1% 的壳直接记 `known_limits` 留原样，比花批次预算更值。

**判据要三条一起看**（只盯对数会被骗）：

| 指标 | 要求 | 实测反例 |
|---|---|---|
| 5 mm 原始对 | 下降 | — |
| 空间簇数 | **不增** | #3（991 面）away 2 mm：99→74 对，但簇 4→5、最深 16.0→17.7 mm——整壳平移把一处接触撕成几处，退到 1 mm 仍 5 簇/16.9 mm |
| 最深 mm | **不升** | 同上 |

出现「对数降、簇碎或更深」就说明这个壳不适合整壳外推，归改件/回生成端。

**量级标定（特莉波卡 v3 实测，可直接用来估批次预算）**：

| 壳规模 | 2 mm 位移换来的对数 | 备注 |
|---|---|---|
| ~1,000 面 | 20–25 对 | #2/#3（头/发饰大件） |
| 300–400 面 | 4–8 对 | #8/#17/#46 |
| 313 面（被夹住） | −2 对（内缩） | #18，建议记 `known_limits` 不动 |

四壳合并实测：892 → 854（−4.3%），同件自卷 248 不动，拓扑全等。**单批收益是个位百分比，想压量必须切到「2–4 簇」那一档。**

## 批次怎么切（按壳，不按高度带）

1. 先按「单簇壳 + 单伙伴壳」切一批：整壳沿法向外推，改动面最小、最容易验；这批往往吃掉最多对、最少风险。
2. 再切「壳内 2–4 簇」：仍是一壳一刀，但位移按前后 / 上下分轴向给，一次只动一个轴向。
3. 「5–11 簇」的壳单独一批，给单独预算与单独复测——它是唯一可能推翻 B 的壳。
4. 「12+ 簇」或「跨 3 个以上高度带」的碎壳（长发、裙摆）**不本地修**：这类壳自身就是薄片群，推离一处会把另一处翻进身体。
5. **深穿禁区**：单簇 max ≥20 mm 且落在头/发饰区（发片与发饰互为穿插）→ 改件或回生成端，不推离。推离 20 mm 等于换发型。

## 验证回路（每批跑一次，四件事都要看）

```
python _rigcheck/si_split.py <x.obj> --lines-mm=5 --json out.json     # 对数是否降、档位是否变
python _rigcheck/si_cluster.py <x.obj> --line-mm=5 --radius-mm=10 --outdir DIR
python _rigcheck/run.py s3gate <资产目录>                              # H1/H2/H3 必须仍 PASS
```

1. `cross` 对下降，且**没有**转成 `same`（推离过头会把衣层翻进自己）；
2. `s3gate` 的 `STRUCT_PARTS_PRESENT` / `STRUCT_HAND_SPLIT` 不变，`BODY_CONNECTED` 须保持 PASS；
3. 面数、顶点数、UV 状态（应仍为 0）不变——clearance 只许动顶点位置；
4. 每批记「改前 / 改后」的 `raw_pair` 与 `cluster` 两列，只报对不报簇 = 无法复核。

## 命令

```
# 1) 试方向：只动顶点坐标，不碰拓扑；单次位移上限 15 mm（≥20 mm 属改件区）
python _rigcheck/clearance_apply.py <in.obj> <out.obj> --part 18 --mode away --from-part 0 --mm 2
python _rigcheck/clearance_apply.py <in.obj> <out.obj> --part 18 --mode radial --mm -1.5
# 2) 复测
python _rigcheck/si_split.py <x.obj> [--min-depth-rel=0.01] [--lines-mm=2,5.2,10.4] [--json out.json]
python _rigcheck/si_cluster.py <x.obj> [--line-mm=5] [--radius-mm=10] [--outdir DIR]
```

`si_cluster` 落六件：`height_band_distribution.csv`、`part_pair_ranking.csv`、`spatial_clusters.csv`、
**`shell_repair_units.csv`（两套口径并排：partner_count / partners / clusters_all / pairs_all / clusters_body / pairs_body）**、
`cluster_evidence.json`、`clearance_cluster_report.md`。

两个脚本都只读，不改模；`--outdir` 落五件（`height_band_distribution.csv`、`part_pair_ranking.csv`、`spatial_clusters.csv`、`cluster_evidence.json`、`clearance_cluster_report.md`）。

### 深穿口径三件套（2026-12-16 升格，`.work/` 探针已退役）

| 工具 | 替代的 `.work/` 探针 | 关键口径 |
|---|---|---|
| `selfint_true_depth.py` | `true_depth.py` / `true_depth_probe.py` / `eval_true_depth_p2.py` | 旧口径 `depth_rel` 是「顶点到对面三角所在**无限平面**的有符号距离」，粗三角平面上可放大出假深穿；真深度=采样点到对方**壳面**的最近距离，乘广义绕数符号判内外（`--inside winding/parity`、`--audit` 给阈值敏感性）。默认 `--candidates all_cross`（全部跨件候选；`old_gt_line` 复现旧过滤口径）。**缺陷数报 `buried_w.gt`（按「顶点×目标壳」去重）**，不报 pair 数——一个深埋顶点会连到对方壳上多个三角，pair 有扇出（v3：>13 mm 280 对 vs 64 个去重埋点）；`shell_audit` 标非水密壳（v3 85 件里 63 件有边界边，绕数/奇偶仅近似）。`--samples vertices` 只采 6 个顶点，大三角穿过小立方体会 0 检出，标称 5 mm 线用 `full`。 |
| `clearance_screen.py` | `clearance_audit/screen.py` / `attr_p15c2.py` / `true_depth_trials.py` | 一次试件出四本账：位移向量账（moved / 幅度 min·p50·max / dx·dy·dz 范围 / 平均单位方向 / 最近伙伴面法线点积 min·p10·p50·max·n_negative）、全量 si 重跑（`resolved_pairs` **与** `new_pairs` 都出）、真深度复测（默认 all_cross 候选 + `buried_gt` / `buried_delta_gt` 去重埋点，与基线逐阈值差）、方向合法性。 |
| `selfint_visibility.py` | `clearance_audit/visibility_check.py` | 簇代表面外露判定：球面 8 方向射线第一命中=自己即可见；R=1.1×bbox 对角线；随机 800 面标定可见率，传 `--calib-ref 0.736 --calib-tol 0.08` 不达标退出码 3。 |

```
python _rigcheck/selfint_true_depth.py <x.obj> --outdir DIR [--samples full] [--audit]
python _rigcheck/selfint_visibility.py <x.obj> --clusters-json DIR/cluster_evidence.json --outdir OUT --calib-ref 0.736
python _rigcheck/clearance_screen.py <base.obj> --outdir OUT --shells 18 --dirs away:2,radial:-1.5 [--samples full]
```

读数纪律：`self_intersect` 证据里的 `pen_depth` 是扎进对方内部的深度，`out_depth` 是反方向外凸，`depth=max(pen,out)`；**报穿透只报 `pen_depth`/`pen_depth_rel`**，横比旧表和旧图须注明新口径（旧 `selfint_chart.png` 已作废）。公共几何算法（OBJ 三角形加载、tri→件归属、最近点、绕数、可视角采样）只在 `core/si_geom.py` 一份。

**性能口径（v3 实测）**：`si_geom.closest_dists` 走三角 AABB 下界剪枝（24k 三角壳 2391 点 19.1s→1.6s）、绕数/奇偶按预算分批、射线用 BVH（`rays_first_hit`）；`selfint_true_depth` 全量 5879 对 39s→18.4s（输出与暴力版逐字节相同），`selfint_visibility` 30 簇+800 面标定 45s→1.7s（`visibility.json` 与旧版逐字节相同）。`clearance_screen` 支持 `--si-json` 复用基线 si、试件真深度复用基线顶点缓存（失效集=位移顶点+位移壳，冷/暖结果逐字段相同，`--no-cache` 可关）：单试件 2m01→56s。改几何原语时先跑 `test_true_depth` 的「pruned vs brute」「BVH vs brute」「warm vs cold」三例。

**候选预过滤会漏深埋点（v3 实测，2026-12-16）**：只量「旧口径 >5 mm」的 892 对 → 去重埋点 >5 mm 145 个 / >13 mm 11 个；改成 all_cross 全量 5879 对 → **301 个 / 64 个**（旧预过滤漏掉 156 个 >5 mm、53 个 >13 mm，即 >13 mm 深埋点 83% 在旧过滤之外）。成因：旧口径是到「相交那一三角平面」的距离，埋点可以离该平面很近、却深入对方壳内 20 mm。所有新报表用 all_cross 的 `buried_w`；历史「892 对 / 409 对 / 24 对」只作旧口径对照，不再作缺陷数。

**升格规则（`.work/` 探针要进 `_rigcheck/` 须五条全满足）**

1. 去掉资产硬编码：资产路径、壳号、分区、`R` 全走参数，`R` 从模型 bbox 导出，不写死 `1.2` / `part 18`；
2. 有 CLI（`main(argv=None)`、`--outdir` 落盘）、模块 docstring 首句，并登记 `rigcheck_tools.TOOLS` 与 `docs/016`；
3. 有合成夹具回归，**必须有负例或盲区用例**（例如「体内薄片不可见」「大三角穿顶点 vertices=0、full 补采 5.0mm」）；
4. 公共算法回 `core/` 单一实现源，工具内不重复 OBJ loader / 绕数 / 最近点；
5. 输出带 `tool` / `rev` / `src_sha16` 与口径字段，只出数据不表 pass/fail；调用别的工具读它的 `--json`，不解析 stdout 文本。

**位移向量账必出字段**（`clearance_screen.py` 的 `screen.json` 行键）：`moved`（实测动了几个顶点，与 `verts_moved_apply` 自报对账）、`mag_p50_mm` / `mag_max_mm`（`ledger.mag_mm` 另有 `min`）、`dx_mm/dy_mm/dz_mm`（各轴位移 `[min,max]` 范围）、`unit_dir_mean`（全部动点位移单位向量的平均方向，漂移方向是否一致）、`dot_normal`（`min/p10/p50/max/n_negative`，位移方向与最近伙伴三角外法线的点积；负值=推向了伙伴的背面）、`topology_equal`（顶点/面/三角序严格相等）。干净推离应表现为 `moved>0`、`mag_max_mm≈请求幅度`、`n_negative=0`、`topology_equal=true`。

## 边界（写进每批的验收条件）

- 报数三层齐全：原始对 / 空间簇 / 外来壳（壳给两套口径：仅身体 + 全伙伴）；
- 深度口径写全称「顶点到对面三角形所在平面的有符号距离」；
- 13 mm 只作记录线（表里标「记录」）；
- 评估阶段只出批次；网格改动等人工批准后再做；
- 降对数的手段限于顶点位移，拆件 / 焊件 / 改连通关系须另立议题——**结构门禁优先于对数**；
- 聚类结论回填该资产的 `说明.md`：`.work/` 是 gitignore，只留那里等于下一个人只看得到「892 对」这个吓人数字。

## 已知坑

- **未归类不算干净**：`NO_DEPTH:CONTACT`（零间隙接触）会占到三成以上，它们不加深但会在推离后变负——推完须复测剩余 `cross` **与**未归类数量的变化。
- **覆盖率读作「最严重几处」的集中度**：前三簇 25% 说明问题集中在头几处，不等于修完这三处就完成。
- **壳编号会变**：重新焊一次 OBJ，`#23` 就不再是同一件。批记录里存壳的**面数与 y 区间**，别只存编号。
- **全埋件不在 all_cross 里**：候选来自 `self_intersect` 的相交三角对；整件完全包在对方壳内、与对方没有任何三角相交的件不会出现（v3 实测件 82/83 整件埋在壳 0 内约 13.8 mm，是眼球类正常内件，不该当缺陷）。要查这类须按「件 bbox 包含对方 + 抽顶点绕数」另扫。
- **深埋点先分层再报**：`selfint_true_depth` 落 `buried_vertices.csv`（vertex / source_part / target_shell / dist_mm / winding / inside_p / inside_n / x_mm,y_mm,z_mm，按深度降序），加 `--classify-visible` 再追加 `visible / n_faces / n_visible_faces / vis_dirs / vis_frac / boundary_mm`（源件邻接面 `--vis-dirs` 向射线外露，默认 **64**；强外露 = `vis_frac ≥ 0.15`；`strong_exposed` 再排除 `boundary_mm ≤ 20 mm` 的开口漏光；水密壳留空）。v3 实测：>5 mm 的 301 个埋点里 64 向任一方向可见 117 / 全隐藏 184、**强外露仅 2**（`strong_exposed` 仅 1）；>13 mm 64 个**全隐藏**（件 17→0 22、件 16→0 22 足踝内衬，件 6→1 16 腰腹内衬，件 4→0 4 头内）——属内侧/内衬深穿，报数时与可见缺陷分列。壳 17/16 `away:2` 试件埋点 301→303 / 300（>13 64→66 / 64）、跨件 +（-10 / +29），**位移推不离这些内衬深埋点**，别指望 clearance 消掉，要修回生成端。
- **64 向「可见」仍要按占比与开壳打折**：v3 的 117 个可见里 46 个离目标壳边界 ≤20 mm（开缝/孔洞漏光）；强外露 2 个为 `0→16`（87,369,-60，d5.3，20/64=0.31，但离边界仅 5.3 mm）与 `0→6`（7,541,-41，d10.1，10/64=0.16，离边界 39 mm，唯一 `strong_exposed`）。8 向口径的 55 个可见全是 5–12.4 mm 浅埋、按源→目标与高度聚成 18 簇（腰腹 y541–596 32 个：0/1/6 互埋，最大簇 (118,572,4) 15 个；臀腿 y735–809 18 个：2/3→0 13、4→12 3、0→8 2；头 y873–944 4；踝 1）。方向少的「可见」是擦边/漏光；报告只把 `strong_exposed`（占比≥0.15 且离边界>20 mm）列为可见缺陷候选。方向数收敛复测（64/128/256）：占比≥0.10 的点三档都是 9 个（0→16 1、0→6 6、4→12 2，稳定）；≥0.15 为 2/1/1，256 向只剩 `0→6`(7,541,-41) 38/256=0.148，`0→16` 78/256=0.305 但靠边界。埋点与真穿深 pair 采样点距离：可见 p50 9.3 mm、隐藏 p50 18.1 mm（可见点更贴着真穿模带）。
- **8 向「可见」是擦边不是暴露**：55 个可见埋点全是 5–12.4 mm 浅埋，32 向复测 30/55 只有 1–2/32 方向可见、2/55 甚至 0；只有 `0→16`（y369 踝，(87,369,-60)）10/32、`0→6`(7,541,-41) 5/32、`4→12`(38,803,-44) 5/32 过半开。按源→目标与高度聚成 **18 簇**：腰腹 y541–596 共 32 个（件 0/1/6 互相浅埋，最大簇 (118,572,4) 15 个）、臀腿 y735–809 共 18 个（2/3→0 共 13，4→12 3，0→8 2）、头 y873–944 4 个（11/26→0、18→0）、踝 1 个。63/85 壳开壳（1/6 边界边 294/266）→ 射线漏光+「夹层浅埋」居多，报告只把 `vis_frac ≥ 0.25` 标成可见缺陷候选。

## 口径边界（机器校验与话术）

- **候选集**：默认 `all_cross`（完整候选）；旧 `old_gt_line` 预过滤只能显式声明，并标 `formal_statistics_eligible=false`，不进正式统计。
- **统计不变量**：`visible + hidden + undetermined = total`、`strong_exposed ≤ strong ≤ visible`、阈值单调 `N(>13) ≤ N(>5)`、明细行数一致；任一失败工具拒绝出报告（`summary.invariants`）。
- **可见性措辞**：`sampled_visible` / `sampled_hidden` 只陈述这组方向（默认 64 向）里的采样结果，不写成绝对可见或不可见；`boundary_ambiguous`（到边界 ≤20 mm）与 `opening_excluded`（近边界且被看到）保留原始行，不从明细里删；`convergence_status=single_density` 表示还没做多密度收敛。
- **水密与自交分开报**：壳水密审计只说明闭合状态，不能当成自交结论；深埋深度也不自动等于必须修复，仍看外露分层与批次路线。
- **单一事实来源**：收口读数以 `analysis_manifest.json` 为准，`python _rigcheck/analysis_manifest.py verify <manifest.json> --report <说明.md>` 反查 CSV 唯一顶点数与可信强外露顶点；输入哈希变化即提示报告过期。
