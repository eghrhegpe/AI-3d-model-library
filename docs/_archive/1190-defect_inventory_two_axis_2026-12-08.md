# 1190 · 判词换轴：从「内部百分位」换成「印得出 / 看得见」两轴（2026-12-08）

> 一句话：g1gate 的判词在 14 件交付 GLB 上全是 `PASS_WITH_LIMITS`（触发它的是「有骨架」+「UV 岛 >200」），同一批件里有 1 万对自交、47 条翻转边、0 件水密。判词没有区分力，于是另起 `defect/defect_inv.py`，改用外部可引用的绝对判据，把「印得出」和「看得见」拆成两个独立判词。
> 服役：证据
> 来源：用户「白模工具好像也就让 AI 哦一下」+ 联网检索的外部标准（3MF Core Spec、X3D printability、Autodesk Netfabb、Formlabs/Xometry 壁厚规格）
> 状态：新工具，未接入 deliver 必经路径；2026-12-08 建；10 件交付 GLB 实测全 FAIL 两轴；mm 单位口径未解决（见 §四）

## 结论速览

- **旧判词是常数**：14/14 交付件 `PASS_WITH_LIMITS`，没有任何一件 `BLOCKED`。触发项是 `RIGGED_NOTE`（有骨架即带）和 `UV_GATE`（UV 岛 >200，图集件必撞），与缺陷无关。
- **旧 top-3 指错地方**：自交最狠的件是 0/1/2/3 号（每件几千对），g1gate 按非流形边排序，指到 40/52/39 号碎件；四件全无交集。
- **新轴有方差**：同件内 ≥0.5mm 自交 1,251–5,077 对、翻转边 0–43 条、最深 25.8–268.5（单位见 §四）。判词仍全 FAIL，但**原因可分解、可排序、可指件**，不再是同一个字符串。
- **两轴必须分开**：渲染不要求水密（开口壳照样出图），切片要求水密 + 流形 + 绕向一致 + 无退化面。合在一个 PASS 里必然骗人。

## 一、外部判据怎么定的

| 判据 | 阈值 | 出处 |
|---|---|---|
| 水密 | 任一 boundary edge 即不水密 | X3D printability（"Any boundary edge fails"） |
| 流形 | 边被 >2 面共用即 warn | 同上；3MF 要求每条边恰好 2 面（MUST） |
| 绕向 | 相邻面同向即 warn | 同上；3MF「consistent triangle orientation」MUST |
| 退化面 | 面积 ≤1e-9 或重复顶点 | X3D printability |
| 自交 | 3MF 是 SHOULD（"minimal"），Autodesk 要求无自交 | 3MF Core Spec §mesh；Autodesk Netfabb 工具链要求 |
| 壁厚 | FDM 1.2mm / SLA 0.4mm / Xometry ≥0.6mm（承力 >1mm） | Formlabs、P3DA、Xometry 公开规格 |

自交本身没有行业统一的「多少对算坏」——所以这里不发明百分比，按**穿出深度**分档（0.5mm 起在引擎里可见，2mm 起肉眼级），并且只在**同件内部**算缺陷：跨件相交是衣层/发束叠着，分层资产里是常态。

## 二、实测（10 件交付 GLB）

| 件 | render | print | 翻转边 | 同件 ≥0.5mm | 跨件 ≥0.5mm | 判定驱动 |
|---|---|---|---|---|---|---|
| congyu_jindoufu_v4 | FAIL | FAIL | 29 | 2,078 | 3,686 | 自交+绕向 |
| congyu_school_v4 | FAIL | FAIL | 35 | 3,093 | 2,067 | 自交+绕向 |
| congyu_sym_animated | FAIL | FAIL | 15 | 4,394 | 4,677 | 自交+绕向 |
| matsuri_tripo_animated | FAIL | FAIL | 43 | 5,077 | 2,999 | 自交+绕向 |
| matsuri_ninja_v4_rigged | FAIL | FAIL | 0 | 1,834 | 3,363 | 仅自交 |
| matsuri_casual_tripo | FAIL | FAIL | 1 | 2,502 | 731 | 自交+绕向 |
| fangnai_sym_animated | FAIL | FAIL | 5 | 2,222 | 4,657 | 自交+绕向 |
| 芳乃-居家服-v4-4k | FAIL | FAIL | 0 | 2,117 | 974 | 仅自交 |
| 芳乃-私服-v4-4k | FAIL | FAIL | 0 | 2,192 | 4,712 | 仅自交 |
| bind_koharu_obj8k | FAIL | FAIL | 16 | 1,251 | 3,859 | 自交+绕向 |

全部 `print=FAIL` 的原因只有一条：0/10 水密。这不是新发现（体检报告已记 0/26 水密），但**旧判词把它藏起来了**。

## 三、判词结构

```
verdict.render = (flip_edges == 0) and (same_part 可见自交 == 0)
verdict.print  = watertight and nm==0 and flip==0 and degenerate==0
issues[] = [{issue, severity, detail}]   # critical/major/minor/info，逐条带数字
```

`info` 级（开口壳、薄壁、跨件层叠）只报不判负；`major` 起才进 `render/print`。这样「分层资产的正常重叠」不会被当成缺陷刷屏。

## 四、没解决的：单位

本库 GLB/OBJ 高度都≈1.0（按身高归一），**不是米**。所以 `depth_max_mm` 实际是 `unit×1000`，1 单位≈1.5m 时「92.1mm」是误读。本轮补了 `depth_max_pct_height`（占身高百分比，身高取包围盒最长边），但 `selfint_peek` 里历史字段仍叫 `_mm`——消费端一律按 `pct_height` 读，别按 mm。

## 五、硬线实测：同件 ≥2mm 自交 == 0 能不能满足

render 判词改成这条硬线后，全库 22 件可测网格里 **0 件做到**。按产线拆开看，问题立刻具体了：

| 产线 | 件数 | 同件 ≥2mm 自交（中位量级） |
|---|---|---|
| tripo split（交付件与源件） | 12 | 855 / 1,053 / 1,197 / 1,655 / 2,770 / 12,328 … 全部 ≥800 |
| 混元直出 v1/v2 | 6 | 7 / 22 / 26 / 116 / 145 / 1 … 全部 ≤150 |

结论：**不是资产脏，是 split 产线把件切穿。** 混元直出的几件离硬线很近（最少的只有 1 对），tripo 那一路差两个数量级。所以「硬线不可满足」这句话要写成「split 产线不可满足」，而不是笼统的「这批资产不行」。

2mm 硬线对混元件近似可达，对 tripo 件不可达；下一步二分：把混元件按硬线放行、tripo 件降级为「需修/需重生成」，而不是一刀切 FAIL。

## 六、下一步

1. 把 `defect_inv` 接进 deliver 的 `--defects` 开关（现为独立 CLI，未进必经路径）。
2. 用**同件 ≥2mm 自交 == 0** 当 render 硬线，先跑 12 件重生成看这条线是否可满足；不可满足就说明当前 split 产线做不到，应该判「需要人工修」而不是「通过」。
3. 水密从 `print` 轴拆出独立 `print_readiness` 报告，避免和渲染质量混谈。
4. `--defects` 端到端已实测（ch_congyu，asset.json 走 /tmp 副本）：auto 落 `reports/legacy/ch_congyu_defects.json` 并打判词、不拦；strict 在跑完读数后即拒交付。同轮 split_gate 先报 `SPLIT_FAIL_REGEN`，与缺陷账互不影响。
