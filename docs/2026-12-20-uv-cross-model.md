> 摘要：雪菜头顶发「15° 转角闸拦下的是历史反向面的纠正」这条结论，拿 4 个角色 6 份 atlas 交叉作证：机制跨模型成立，但 relocate 级联本身在别处没有前置条件，无法异地复现。续：非流形发壳是 Tripo 系统性缺陷，已在选区层修掉，朝武芳乃与丛雨首次出头顶发首选。再续：雪菜那套 crown 重展直接喂琴濑 cap 补丁过不了 p95（方向闸 + 1.32 资产下限两条独立原因），但顺带挖出零面积面毒化面积闸这个异地通用缺陷。
> 服役：证据
> 来源：`_rigcheck/uv/uv_crown_audit.py`、`_rigcheck/uv/uv_auto_plan.py`、`_rigcheck/uv/uv_island_coarsen.py`、`_rigcheck/reports/uv/xmodel_01/`、`_rigcheck/reports/uv/xmodel_02/`、`_rigcheck/reports/uv/ys_auto_plan_01/seed69..81.json`。
> 状态：实验，未替换基准版，未改验收口径，未动兄弟会话产物。

## 为什么要别的模型作证

上一轮雪菜 flex65（377 UV 岛基准版）跑 `--crown-relocate` 级联，seed69→seed81 共 13 组：122 次尝试、0 次接受。解剖到最后一个候选（seed81）：40 个通过局部几何的 tail 候选全部被根梢方向闸拒，其中 12 个的峰值转角面**今天本来就是反向的**。第 87 号候选最大转角 171.25° 落在第 37711 面，该面焊前 −131.98°、焊后 +39.27°，`new_reverse=0`，整 UV 岛反向面 17→14，即「把反向面转回来」被 15° 逐面上限拦死。

单模型单链的证据不够。要么方向闸确实过严（该修），要么雪菜这份 atlas 已经干净到焊接本就有害（不该修）。需要外部样本。

## 新工具 uv/uv_crown_audit.py

`_rigcheck/uv/uv_crown_audit.py`，三种口径，全部只读，不写资产：

| 口径 | 函数 | 量什么 | 是否需要已有 UV 岛内切缝 |
|---|---|---|---|
| `--obj` | `structure()` | 发区每 UV 岛的「 UV 岛内可焊切缝」路径数与三维长度——relocate 的前置条件 | — |
| `--report` | `ledger()` | 一次 `--crown-relocate` 报告的抢救链账本（safe_steps / geometry_detail / tail_trials / cone） | — |
| `--anatomy` | `weld_anatomy()` | 直接把相邻发片 UV 岛对焊上跑 `local_weld(arap=True, growth_uv=…)`，读方向闸看到了什么 | **不需要** |

`--anatomy` 是这次能跨模型的关键：它不依赖输入 atlas 里已经存在 UV 岛内切缝，任何有发区的图集都能跑。每对输出 `max_turn_deg / blocked / peak_reversed / reversed_before / new_reverse / error_before_deg / error_after_deg / rev90_before / rev90_after`。

## 一、前置条件：别的模型根本没有可焊的 UV 岛内切缝

扫 4 个角色共 103 份 OBJ（`scan-murasame.json` / `scan-yoshino.json` / `scan-koto.json` / `scan-ren.json`）：

| 角色 | OBJ | 无 UV 层（白模） | 有 UV 且量到发区 | 发区 ≥300 面 | **有 UV 岛内切缝** |
|---|---|---|---|---|---|
| 千恋万花-丛雨 | 28 | 13 | 15 | 4 | 0 |
| 千恋万花-朝武芳乃 | 31 | 14 | 17 | 9 | 0 |
| 永不枯萎-琴濑 | 29 | 16 | 13 | 3 | 0 |
| 永不枯萎-莲 | 15 | 13 | 2 | 2 | 0 |
| **合计** | **103** | **56** | **47** | **18** | **0** |

对照组是雪菜自己的 flex65（`structure03.json`）：发区 5050 面 / 44 UV 岛，其中 **18 UV 岛有 UV 岛内切缝，30 条路径，602.3 mm**。

所以 seed69→seed81 在其他角色上不是「跑了没赢」，是 `paid_slits()` 直接空转、0 个候选。relocate 级联是雪菜语义展开链的**产物**（ UV 岛内切缝是那一串 `--scope crown` / `--arap-multi` 留下的），不是通用可复现的现象。171° 这一具体读数只能在雪菜上重放。

## 二、不依赖切缝的解剖：60 对相邻发片，60 对被拦

`--anatomy --limit 10`，每份 atlas 取共享边最多的 10 对发片 UV 岛（`anatomy02.json`、`anatomy-ren.json`）：

| atlas | 来源 | 被拦 | 拦下后平均方向误差反而变好 | 反向面积占比下降 | 峰值面焊前已反向 | 中位最大转角 | 焊前反向面数 |
|---|---|---|---|---|---|---|---|
| 雪菜 flex65 | 语义优化后 | 10/10 | **0/10** | 6/10 | 2/10 | 166.6° | 315 |
| 丛雨 crown | 自动 crown 重展 | 10/10 | 2/10 | 6/10 | 2/10 | 149.9° | 467 |
| 丛雨 base | 未打磨整模 | 10/10 | 8/10 | 9/10 | 8/10 | 173.6° | 1,887 |
| 朝武芳乃 base | 未打磨整模 | 10/10 | 9/10 | 9/10 | 9/10 | 179.7° | 4,294 |
| 琴濑 base | 未打磨整模 | 10/10 | 8/10 | 10/10 | 6/10 | 177.3° | 1,743 |
| 莲 三角面T / 2kpbr | 常服成品链 | 10/10 | **10/10** | 10/10 | 5/10 | **91.7°** | 1,706 |

三条能站住的读法：

1. **「闸拦掉了改善平均误差的焊接」跨模型成立**，不是雪菜特例。6 份里 5 份的多数被拦焊接会同时降低平均误差和反向面积，莲达到 10/10（例：154.96°→70.84°、rev90 0.94→0.33）。
2. **主因确实是历史反向面**：未打磨 atlas 上 6–9/10 的峰值转角面焊前就已反向，莲 5/10。这与 seed81 的 12/40 同源——`root_turn_ok()` 的逐面 15° 上限，对「正在被纠正的反向面」和「新引入的错误转动」不加区分。
3. **但雪菜 flex65 是反例，且是好消息**：同一把闸在 flex65 上 0/10 改善误差。说明这份 atlas 已经干净到相邻发片方向本就互相冲突，seed81 的 0/40 不是过严误伤，而是真拒绝。**不该为了救 relocate 去放松方向闸。**

莲的中位转角 91.7° 远低于其他 5 份的 150–180°，是这批样本里最接近「人工可焊」的一份，仍然全部超 15°。这把「相邻发片不能直接焊」从雪菜经验升级成了方向约束的固有结论。

### 口径边界

`--anatomy` 只焊**一对**相邻 UV 岛、只松弛 16 环局部邻域，读的是「这一步会不会被闸拦、被拦的那一面今天是不是已经反向」。它不等价于「整片发区联合重排后仍能保住改善」，也不构成对 `root_turn_ok()` 阈值的判决。跨模型能站住的是**机制**（逐面转角上限优先于平均误差改善），不是「放松阈值就安全」。

样本也不独立：6 份 atlas 来自 4 个角色、2 个 franchise，其中 5 份是 Tripo 生成链产物，只有莲的常服经过人工整理。按 AGENTS.md 的合成实验要求，这属于跨两族（永不枯萎 / 千恋万花）+ 跨来源（AI / 人工整理）的下限验证，不是大样本。

## 三、顺带暴露的泛化缺口（修前读数）

同一批 `uv/uv_auto_plan.py --whole` / `uv/uv_island_coarsen.py --scope crown` 跑出来的上游问题：

| 角色 | 卡在哪 | 读数 |
|---|---|---|
| 琴濑-蛋糕店员-v4 | `--scope cap` 6 个候选全报 `non-manifold edge in strand`，frontier 空、无首选 | 整模 749 UV 岛 / 682 对重叠；crown 重展 9 候选全被 `stretch or overlap` 拒；级联 0 trials |
| 朝武芳乃-居家服-v1 | `--scope cap` 无首选 | 整模 1,130 UV 岛 / 998 对重叠；crown 重展全被拒 |
| 丛雨-和服4 | `--whole` 崩在 `base atlas must match the white mesh and have complete UVs`；刘海区 `not detected` | crown 重展**成功**（首选 33 UV 岛，误差 27.47°，rev90 3.49%）；`--rounds 24` 焊合 2,345→2,328→2,166 UV 岛，缝长 94,236.7→91,921.4→87,000.7 mm |

丛雨证明 crown 语义展开本身是能跨模型的；琴濑和朝武芳乃卡在发壳拓扑（非流形）和重展质量，不在算法选择。下一步的泛化验证应该先补这两件的上游，而不是再给雪菜加参数。

## 四、非流形发壳：根因与修复（同日续）

### 根因不是琴濑专属，是 Tripo 发壳的系统性缺陷

`uv_strand_cut.longitudinal()` 在区域里出现任何 3+ 面共边时直接 `raise`（2026-12-19 `e1b68264` 引入）。量四个角色的发区（`uv_auto_plan.discover` 口径）：

| 白模 | 发区面 | 区内非流形边 | 度分布 | 需剔除面 | 占比 |
|---|---|---|---|---|---|
| 琴濑-蛋糕店员-v4 · cap | 6,274 | **1** | 3 | 8 | 0.13% |
| 朝武芳乃-居家服-v1 · cap | 6,213 | 6 | 3,4×5 | 89 | 1.43% |
| 朝武芳乃-居家服-v1 · tail | 8,227 | 53 | 3×20,4×33 | 461 | 5.60% |
| 丛雨-和服4 · cap | 3,156 | 5 | 3×3,4×2 | 56 | 1.77% |
| 雪菜-休闲裙-v2-腰身带重试 · cap | 5,050 | 3 | 3×3 | 26 | 0.51% |
| 雪菜-休闲裙-v2 · cap | 4,335 | 2 | — | 36 | 0.83% |
| **雪菜-休闲裙-v1 · cap** | 1,542 | **0** | — | 0 | 0 |

雪菜链路的基座网格（26,919 顶点，即 flex65 的来源）本身就有 3 条非流形边。它过去没暴露，是因为雪菜头顶发走的是 `uv_island_coarsen --scope crown`，那条路径早就内置「临时拆分非流形共边」；而 `uv_auto_plan` 的发片规划路径没有。`docs/2026-12-19-uv-auto-plan.md` 里 cap_03 的历史首选出自 v1 白模（1,542 面、0 非流形），所以当时也不报。

### 修在选区层，不动 `longitudinal` 的硬前置

`uv_auto_plan.manifold_core(mesh, ids, floor=.5)`：剔掉贴在 3+ 面共边上的面，保留其余整片发壳。keep 必须 ≥32 面且 ≥50% 区域，否则原样返回，让它继续 loud fail——不做静默降级。`main()` 在 `discover()` 之后统一裁一次，`plan_part` 与 `assemble` 共用同一份 ids，被裁的面保留原 UV，报告新增 `trim` 字段记账。

`longitudinal()` 的 `raise` 保留：它的调用方契约是「给我一个流形片」，放宽它会把缺陷藏进切缝图里。

### 修后实测

| 角色 · 区域 | 修前 | 修后 |
|---|---|---|
| 琴濑 cap（裁 8 面） | 6/6 报非流形，无首选 | 6/6 出候选，重叠/退化/翻面全 0、语义 PASS；仍卡 `p95>1.30`（常规 1.402–1.749，`--explore` 最好 **1.324**） |
| 朝武芳乃 cap（裁 89 面） | 6/6 报非流形，无首选 | **首选 cap_02**：18 UV 岛 / 实际缝 1,924.9 mm / 可见 539.3 mm / p95 1.273 / 误差 37.66° |
| 朝武芳乃 tail（裁 461 面） | 5/5 报非流形 | 5/5 出候选，卡点变成 `invalid, inverted or collapsed UV triangle` |
| 丛雨 cap（裁 56 面） | 6/6 报非流形，无首选 | **首选 cap_04**：30 UV 岛 / 实际缝 1,063.7 mm / 可见 620.6 mm / p95 1.208 / 误差 23.41° / rev90 1.99% |
| 丛雨 `--whole` | 崩在 base atlas 校验 | 跑完并给出判词（见下） |

朝武芳乃首选的方向误差 37.66° 明显高于同批 cap_04 的 23.68°——`select()` 按五目标 Pareto 取的是 UV 岛数最少者，这是既有选择口径的结果，本轮没动。

### 连带的第二个缺陷：同一文件里的两套回读容差

`assemble()` 用 `np.array_equal` 比顶点位置，而同文件 `assess()` 早就按 `atol=5.1e-7` 容忍 OBJ 六位小数回读。丛雨白模 33,183 顶点回读最大偏差 **5.000000000143778e-07**，刚好越线 → `--whole` 直接判死。三处比较统一成模块常量 `ROUND_TRIP`（整数拓扑比较仍走精确相等）。这不是放宽验收，是让内部自洽校验与本文件既有口径一致。

修后丛雨 `--whole` 首次跑通全流程：首选 tail_04 + cap_04，回装候选相对基线 **2,345→2,303 UV 岛、实际缝 94,236.7→79,721.9 mm（−15.4%）、可见缝 12,525.5→11,191.7 mm、重叠 609→77 对、退化 14→11**，p95 1.262→1.265。仍判 `kept baseline`：`FAIL_GEOM`（2,303 片 > 200、77 对硬非法重叠）+ 语义 FAIL + `dist_max` 3.291→50.426。**候选更好但两边都不合格**——基线自己就有 609 对重叠，回装只是止血。

### 复跑

```powershell
$tool = '_rigcheck/uv/uv_auto_plan.py'
$rep = '_rigcheck/reports/uv/xmodel_02'
python -B -X utf8 $tool 'rigcheck-assets/永不枯萎的世界与终焉之花-琴濑/蛋糕店员/生成源（tripo3d-p2）/智能网格/琴濑-蛋糕店员-v4.obj' `
  'rigcheck-assets/永不枯萎的世界与终焉之花-琴濑/.work/xmodel_02/cap' --report "$rep/koto-cap.json" --parts cap
python -B -X utf8 $tool 'rigcheck-assets/千恋万花-朝武芳乃/寝衣装/生成源（tripo3d-p2）/智能网格/朝武芳乃-居家服-v1.obj' `
  'rigcheck-assets/千恋万花-朝武芳乃/.work/xmodel_02/cap' --report "$rep/yoshino-cap.json" --parts cap
python -B -X utf8 $tool 'rigcheck-assets/千恋万花-丛雨/私服/生成源（tripo3d-p2）/智能网格/丛雨-和服4.obj' `
  'rigcheck-assets/千恋万花-丛雨/.work/xmodel_02/whole3' --report "$rep/murasame-whole3.json" --whole
```

回归测试 `_rigcheck/tests/test_uv_auto_plan.py` 新增 7 项（流形核裁剪 4 项 + 回读容差 3 项），合成网格，不读资产。

## 五、路线二：cap 补丁直接喂 crown 重展（同日再续）

把上一节裁好的琴濑 `cap_00.obj`（6,266 面、0 非流形）直接喂 `uv_island_coarsen --scope crown`，复用雪菜那套纵向开缝重展，看能不能过 p95。**结论：过不了，而且是两条互相独立的原因。**

### 四条杠杆的实测

| 杠杆 | 命令口径 | 结果 |
|---|---|---|
| crown 重展（补丁） | `--scope crown` | 9 候选全拒，理由 `direction`：误差 24.69–27.25°、rev90 0.0096–0.0295，**全部劣于输入布局的 22.05° / 0.0078** |
| crown 重展（整图） | `--scope crown` on `plain.obj` | 9 候选全拒，理由 `stretch or overlap`（真超标，每候选 25–54 个孤立面），不再是被零面积面误伤 |
| 发片再细分 | `uv_strand_cut` strength 34→52 | 20→30 UV 岛，p95 最低 **1.325**（strength 42）， UV 岛数与 p95 不再相关 |
| cap 焊接 + 弹性松弛 | `--scope cap`、`--scope cap --elastic-cap` | 各接受 1 次焊接：16→15 UV 岛、实际缝 1,908.1→1,884.5 mm、正面缝 381.6→358.0 mm；**p95 原地 1.482**，弹性 `checked 6 / relaxed 0` |

闸值 `p95 ≤ 1.30` 来自 `uv_verdict.judge`（项目单一真源，未动）。补丁**自带**的 p95 已经是 1.482（`dist_max` 411.6），重展最好也只到 1.325——下限约 1.32 与 UV 岛数无关，是这份发壳的几何属性，不是 UV 算法没搜到。

### 挖出来的缺陷：零面积 3D 面永久毒化面积闸

`uv_semantic_panels.rejection_reason()` 在 `world_area.min() <= 0` 时把**整个区域**报成 `orientation_or_zero_area`。于是任何含零面积 3D 面的区域，无论实际质量好坏，永远过不了 `panels.acceptable()`。琴濑 cap 补丁有 1 个、雪菜 `flex65.obj` 有 9 个——这正好解释了 xmodel_01 里「琴濑 crown 重展 9 候选全被 `stretch or overlap` 拒」。

`uv_island_coarsen.area_check(weights, triangles, limit)` 先剔掉 `weights <= 0` 的面再判，只考核真正能承载纹素的面；全零仍判不可测。理由与既有代码一致：relabel 路径早就用 `labels[ids[weights[ids] > 0]]` 跳过这些面，面积闸不该例外。`replan_cap` 与 `elastic_cap_fit` 两处改用 `area_check`，拒绝标签不变。

### 顺带两处收编

- `cap_scope_regions(regions, count)`：crown/cap 作用域需要发区，独立件补丁整片就是头发。有 `cap` 用 `cap`；`discover()` 什么都没认出就整件当发区；认出了别的区域仍 loud fail 提示改用 `--strand-seed`。修前独立补丁直接 `KeyError: 'cap'`，只能靠 `--strand-seed 0` 绕。
- `NoCandidate(ValueError)`：`replan_cap` 全候选被拒时抛这个子类（消息文本不变，老 catch 点照旧匹配），`main()` 接住后把候选账本写进 `--report`，末行打印 `0 0 NO_CANDIDATE crown [...]` 并返回 1。修前只能拿到一段 traceback，两次异地实验的证据全丢——本轮那两份 `koto-*-crown.json` 就是它产出的。

### 复跑

```powershell
$co = '_rigcheck/uv/uv_island_coarsen.py'
$rep = '_rigcheck/reports/uv/xmodel_02'
$k = 'rigcheck-assets/永不枯萎的世界与终焉之花-琴濑/.work'
python -B $co "$k/xmodel_02/cap/cap_00.obj" "$k/xmodel_02/crown/cap00-patch.obj" --report "$rep/koto-cap00-crown.json" --scope crown   # rc=1, failed=True, rejects=direction
python -B $co "$k/xmodel_01/plain.obj" "$k/xmodel_02/crown/plain-crown.obj" --report "$rep/koto-plain-crown.json" --scope crown         # rc=1, failed=True, rejects=stretch or overlap
python -B $co "$k/xmodel_02/cap/cap_00.obj" "$k/xmodel_02/crown/cap00-scope.obj" --report "$rep/koto-cap00-scope.json" --scope cap      # WARN p95 1.482>1.30
python -B $co "$k/xmodel_02/cap/cap_00.obj" "$k/xmodel_02/crown/cap00-elastic.obj" --report "$rep/koto-cap00-elastic.json" --scope cap --elastic-cap
```

回归测试 `_rigcheck/tests/test_uv_island_coarsen.py` 新增 3 项（区域回退 1 项 + 零面积面 1 项含两条负控 + 失败账本 1 项），合成网格，不读资产。

### 下一步

琴濑头顶发要真过 1.30，得走 **G1 局部重绘**换掉这批发壳的曲率/三角化，UV 阶段已经摸到地板。同一批交叉作证里更值得先攻的是朝武芳乃 tail 那个 `invalid, inverted or collapsed UV triangle`——那是合法性问题，不是质量下限。

## 复跑

```powershell
$audit = '_rigcheck/uv/uv_crown_audit.py'
$x = '_rigcheck/reports/uv/xmodel_01'
$d = 'rigcheck-assets/永不枯萎的世界与终焉之花-雪菜/.work/foot_group_17'
$j = '_rigcheck/reports/uv/ys_auto_plan_01'

# 前置条件（雪菜对照 + 三个角色）
python -B -X utf8 $audit --obj "$d/flex65.obj" --obj 'rigcheck-assets/千恋万花-丛雨/.work/xmodel_01/crown.obj' --json "$x/structure03.json"

# 全量扫描（把 4 个角色的 OBJ 全部喂进去）
Get-ChildItem 'rigcheck-assets/千恋万花-丛雨','rigcheck-assets/千恋万花-朝武芳乃','rigcheck-assets/永不枯萎的世界与终焉之花-琴濑','rigcheck-assets/永不枯萎的世界与终焉之花-莲' -Recurse -Filter *.obj | ForEach-Object { $a += @('--obj', $_.FullName) }
python -B -X utf8 $audit @a --json "$x/structure-scan01.json"

# 方向闸解剖（不依赖 UV 岛内切缝）
python -B -X utf8 $audit --anatomy "$d/flex65.obj" --anatomy 'rigcheck-assets/永不枯萎的世界与终焉之花-莲/常服/生成源（tripo3d-p2）/三角面T-pose/莲-水手服-三角面T-v1.obj' --limit 10 --json "$x/anatomy-ren.json"

# 抢救链账本
python -B -X utf8 $audit --report "$j/seed81.json" --json "$x/yukina-ledger.json"
```

`--json` 必须指向不存在的路径，工具不覆盖已有产物。回归测试 `_rigcheck/tests/test_uv_crown_audit.py`（16 项，合成网格，不读资产）。

分角色扫描（表格数据来源）：把上面对 `Get-ChildItem` 的循环按单个角色目录分别跑，输出 `scan-murasame.json` / `scan-yoshino.json` / `scan-koto.json` / `scan-ren.json`；四个角色合并再跑一次即 `structure-scan01.json`。
