# 形变口径的外部对照与盲区实测（2026-12-02）

> 一句话：**形变口径的盲区实测**：我们只有「边长绝对 mm」一条腿，文献（DeePSD）量边长+弯折+穿模。`bend_probe.py` 跑两件交付件 138 姿态：闸门判「通过」的姿态里 **4/26（芳乃）出现 >90° 硬折、16/26 三角面积塌到 <50%**（最狠一条 max_mm 仅 3.79 而折角 124.5°、塌到 16.4%）；莲 66 个通过姿态里 33 个软塌。**结论：边长仍是主指标，bend 作报告项、本轮不定阈值**（文献只给量不给阈值）；真·第三缺口是 rest 自交，下轮纯 Python 补
> 服役：现役
> 来源：本机实跑（Blender 无头 ×2 件 + `height_m/gate_mm` 与 `asset.json` 冻结值逐位自检）
> 状态：12-02 建

**一句话**：我们的形变闸门只有「边长绝对增量 mm」一条腿。文献用的是**边长 + 弯折 + 穿模**三件套。
在两件已交付资产上实测：**闸门判「通过」的姿态里 100% 仍有折角突变、一半仍有三角压扁**——
绝对 mm 的代价是「小三角整片塌掉」看不见，这不是阈值松紧问题。

> `docs/709` 已定过调：阈值类（0.9% gate、面骨比、`nm_ratio`）**没有论文可对，别找背书**。
> 本文件不动那条结论，只补「**量的种类少了一类**」——这是另一件事，且可以补。

## 一、外部口径对照

| 来源 | 它量什么 | 我们 |
|---|---|---|
| DeePSD（arXiv 2009.02715，衣物蒙皮） | **Edge Length**（posed vs rest，单位 mm）、**Bend Angle**（相邻顶点法线余弦距离）、**Collision**（穿入体内的顶点比） | 只有第一个 |
| ASMR（arXiv 2503.13579） | CD / ADE / MDE + ELS（Edge Length Score，对**GT 网格**比） | **结构性用不了**：AI 生成件没有配对的模拟参考，不是漏做 |
| SkinTokens（arXiv 2602.04805） | motion reward 取**最大边长比**（拉伸倍数） | 我们**有意不用**：短边把比值放大几十倍（独角兽实测坑），所以走绝对 mm |
| 网格有效性四条件（arXiv 2301.13656 综述线 / CGAL PMP） | edge-manifold、vertex-manifold、**intersection-free**、orientable | 前两个 + 绕向已对齐（`709`/`712`）；**自交一条没查过** |

DeePSD 原文两句要抄下来，它决定了「阈值能不能从论文抄」：
「零边长误差不现实也不理想（布本来要伸缩），异常高才说明畸变」「弯角不可能为 0，否则面就是平的」——
**文献给量、给分布口径，不给绝对阈值**。所以补指标是补「读数」，不是去外面抄一条新闸门线。

## 二、实测：`bend_probe.py` 跑两件交付件

- 输入认 `asset.json` 的 `files.glb` 指针（不按文件名猜）：`fangnai_sym_animated.glb`、`lian_tri_animated.glb`
- 138 姿态 = CORE 关键词命中的 23 根形变骨 × X/Y/Z × ±45°（`--quick`）
- **口径自检**：本次复算 `height_m`/`gate_mm` = 芳乃 1.001 / 9.01、莲 1.000 / 9.00，
  与 `asset.json` 里 `checks.deform_probe` 的冻结值 **9.01 / 9.00 逐位相同** → 采样与 riglib 同一条路，没另起口径

| 资产 | 边长口径通过的姿态 | 其中折角 >90° | 其中三角面积塌到 <50% | corr(`over_gate`, 「折角>30° 的边数」) |
|---|---|---|---|---|
| 朝武芳乃 | 26 / 138 | **4** | **16** | 0.28 |
| 莲 | 66 / 138 | 0 | **33** | 0.51 |

**最狠的一条（芳乃 `DEF-foot.L` Y+45°）**：`over_gate = 0`、`max_mm = 3.79`（线 9.01）→ 闸门判通过；
同一姿态里**一条内边折到 124.5°**、有三角面积塌到 rest 的 **16.4%**。
脚部小三角边长本来只有几毫米，**压扁 80% 也够不到 9 mm 线**。这就是绝对 mm 的盲区。

莲是对照组的另一半：通过姿态里没有 >90° 硬折，但 66 个里有 33 个出现三角塌陷（面积最小 0.4 量级）——
同一类盲区的**软塌**表现。全场折角最大值分布也分得开：芳乃 p50 = 113°、莲 p50 = 54°（p90 都在 165° 上下）。

不通过的姿态那边同样有信息：芳乃 `DEF-spine` X−45° 面积最小 0.008（塌到不足 1%）、`<25%` 的三角 158 个——
这类「整片压没」在台账里只体现为 526 条超线边，**没人知道它塌成了什么形状**。

## 三、结论与边界

1. **边长口径保留为主指标**（它对「撕裂」仍是最好的单一量，且我们有 8 件存量台账可比）。
   `bend_probe` 定位是**报告项**，与 `seam_slip` 同级（AGENTS「报告项：不进 pass/fail，但必须跑/看」）。
2. **本轮不定阈值、不进闸门**。两个理由：① 文献只给量不给阈值（见上）；
   ② 单骨摆 45° 本来就必须让布面弯，「折角变了」≠「坏了」——要分的是**均匀弯**与**集中对折**，
   那需要先看清折角读数的分布形状（`crease_max` / p99 / 超 30° 边数占比），走 `712` 的 b/χ 那条「读数先行」老路。
3. **第三个缺口是自交/穿模**（四条件里的 intersection-free + DeePSD 的 Collision）：
   我们连 **rest 姿态**的面-面自交都没查过，而 `712` §落地五 刚证明「同壳布面贴布面」是常态（99.0%）。
   这条纯 Python 可跑（三角-三角 + BVH），不用 Blender，**下一轮做它**。
4. 不做 GT 型指标（CD/ADE/MDE/ELS）——没有配对模拟数据。

## 复现

```powershell
blender -b --python _rigcheck\bend_probe.py -- --glb <asset.json 的 files.glb> --out r.json --quick
```

脚本 `_rigcheck/bend_probe.py`（已挂进 `docs/016`）。注意它在**世界坐标**下量，
GLB 导入后的 Z-up 与 `.blend` 一致，不需要额外判朝向（`facing.py` 那条规矩在此不适用）。

读数已按资产分目录落盘（AGENTS 的 defect 归口，别平铺到 `reports/` 根）：
`_rigcheck/reports/defect/千恋万花-朝武芳乃/fangnai_sym_bend.json`（已出库，按 docs/219 料不进库）、
`_rigcheck/reports/defect/永不枯萎的世界与终焉之花-莲/lian_tri_bend.json`（已出库，按 docs/219 料不进库）。
两件都是 `--quick`（23 根 CORE 骨 × 6 = 138 姿态）；`asset.json` 台账里的 438 姿态是全量骨口径，**别把 138 当全量比**。

## 来源

- DeePSD: Automatic Deep Skinning and Pose Space Deformation for 3D Garment Animation — https://ar5iv.labs.arxiv.org/html/2009.02715
- ASMR: Adaptive Skeleton-Mesh Rigging and Skinning via 2D Guidance — https://arxiv.org/html/2503.13579v1
- SkinTokens（motion reward = 最大边长比）— 见 `docs/123` §一.2
- A Survey and Benchmark of Automatic Surface Reconstruction from Point Clouds（manifold 条件线）— https://arxiv.org/abs/2301.13656
- 仓库内对照：`docs/709`（判据 vs 文献）、`docs/123`（形变指标先例）、`docs/017-GLOSSARY.md`（四个形变数别互相冒充）
