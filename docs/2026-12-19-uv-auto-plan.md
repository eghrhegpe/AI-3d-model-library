> 摘要：雪菜两版零 UV 白模复现三份历史发片，自动首选两份，整模均未过闸。G1 后 UV 研究，独立发壳，米制 Y 向上、+X 正面。
> 服役：证据
> 来源：`_rigcheck/uv/uv_auto_plan.py` 与 `_rigcheck/reports/uv/ys_auto_plan_01/`。
> 状态：实验，未替换基准版。

手选待测角色部位，自动按连通壳和比例找面、提根区、纵切、精修、锁方向打包。每类最多一个壳。读回成品核对几何，要求几何 OK 或 SEAM_CLEAN 且语义 PASS。取实际断缝、正面可见断缝、畸变 p95、方向误差、UV 岛数的 Pareto 前沿，按各项偏离最优值除以前沿最大值的平均数取最小。方向统一用顶部 12% 评估，不能与旧的自选根场分数直接比。

常规搜索含历史参数，16 选 10 合格。comparison.json 记录三份 OBJ 字节复现。另用 --explore 避开原参数组合，18 选 8 合格，沿用同一算法和部位假设，尚无跨角色验证。

|部位|历史复现候选|常规首选 UV 岛/实际mm/可见mm/p95|探索首选 UV 岛/实际mm/可见mm/p95|
|---|---|---|---|
|腰身带重试马尾|tail_00|tail_04 12/4989.9/1386/1.250|16/4814.6/1482.6/1.253|
|原版后发|cap_03|cap_03 36/3741.4/1028.4/1.286|53/4420.6/1265.8/1.277|
|原版刘海 A|fringe_01|fringe_01 1/108.1/0/1.087|1/108.1/0/1.087|

马尾历史版 18/4958.9/1431.6/1.211 仍在前沿。两版分别从零展开 16 轮带袖子基线，再用 assemble 回装常规首选。原版实际断缝 81623.9→79252.5 mm，重叠 808→671 对。重试版 62168.3→54029.7 mm，618→461 对。回装后跨 UV 岛重叠均为零，UV 岛内仍有重叠，两版均 FAIL_GEOM 且语义 FAIL。回退只保留实验对照，基线也不合格。先定位剩余自交 UV 岛再试局部重展，底模确有缺陷则回 G1 局部重绘。

## 问题 UV 岛复查

在两份 assembled.obj 上分步运行 uv/uv_island_retry.py。按共享顶点和 UV 索引分组，原版 71 个问题 UV 岛、重试版 59 个，各有 2 个通过整 UV 岛重展初筛。其余用精确拆分。--preserve-long 先记录正面积重叠面之间的冲突，按 3D 边长降序合并连续、绕序相容且无冲突的面，再走同一精确修复与锁方向打包，最终仍使用原网格。两种模式均以 12 位小数写 UV 并回读检查。

|版本|常规修复 UV 岛/实际缝 mm|优先保长边 UV 岛/实际缝 mm|优先保长边 正面缝 mm|
|---|---|---|---|
|v2|1649 / 88800.4|1277 / 79736.0|10224.9|
|腰身带重试|1103 / 55787.4|1012 / 54291.8|8332.1|

四次重叠、退化、原始翻面均为零，语义 PASS。全网格 canonical_flipped_faces 仍为 315 / 199，与输入相同，不能宣称全局绕序已修复。几何判据均因超过 200 片失败。仅作实验。报告 original-repair1、retry-repair1 为常规模式，后缀 2 为优先保长边。用下方变量及上轮实验文件复跑，去掉 --preserve-long 可跑常规模式，需更换输出路径。

```powershell
foreach ($name in 'original','retry') {
  $folder="$trial/auto_plan_01/$name"
  python -B -X utf8 _rigcheck/uv/uv_island_retry.py "$folder/assembled.obj" "$folder/repro.obj" --report "$rep/$name-repro.json" --preserve-long --blender $blender
}
```

## 腰身带重试版合 UV 岛

以 retry/repair2.obj 为输入。沿用区域、可见性和折角加权的相邻 UV 岛配对，排除识别出的发壳和袖子所在 UV 岛。优先合并全部共享顶点，失败时只焊接最高分边的两个端点。临时网格重展，按合并前总 UV 面积缩放，再整图锁方向打包。局部面积比例筛选参数 --limit 不改变最终验收。

最初两轮试验 retry-merge1 / 2 分别为 788 / 782 UV 岛，均有 2 个绕序异常 UV 岛。事后精确拆分得到 retry-mergefix1 / 2 的 858 / 852 UV 岛。现行工具在每次合并前用原面序精确审计。retry-merge3 在 16 轮内尝试 1048 对，接受 226 次，其中 79 次走单边方案，精确检查拒绝 5 个候选。最终 UV 岛数按落盘重测，单次局部接受不保证净少一个 UV 岛。

1012→788 UV 岛，实际断缝 54291.8→49345.0 mm，正面断缝 8332.1→7305.4 mm，畸变 p95/p99 从 1.381/1.700 升至 1.421/1.783。硬重叠、退化、原始翻面均为零，全网格 canonical_flipped_faces 仍为 199。语义 PASS，几何 FAIL_GEOM（788>200）。仍为研究候选。下方复跑段定义变量后运行：

```powershell
$folder="$trial/auto_plan_01/retry"
python -B -X utf8 _rigcheck/uv/uv_island_coarsen.py "$folder/repair2.obj" "$folder/repro-merge.obj" --report "$rep/repro-merge.json" --rounds 16 --limit 2 --blender $blender
```

## 复跑
从主仓执行，使用新目录及新报告名。--whole 将分步实验串联，回退返回 1。另跑探索时换路径并用 --explore 替换 --whole。

```powershell
$root='rigcheck-assets/永不枯萎的世界与终焉之花-雪菜/休闲裙'
$dir="$root/生成源（tripo3d-p2）/智能网格"
$trial="$root/.work/uv_trial"
$rep='_rigcheck/reports/uv/ys_auto_plan_01'
$blender='C:/Program Files/Blender Foundation/Blender 5.2/blender.exe'
python -B -X utf8 _rigcheck/uv/uv_auto_plan.py "$dir/局部重试实验/v2-腰身带-01/永不枯萎的世界-雪菜-休闲裙-v2-腰身带重试-v1.obj" "$trial/repro_retry" --report "$rep/repro_retry.json" --parts tail --whole --blender $blender
python -B -X utf8 _rigcheck/uv/uv_auto_plan.py "$dir/永不枯萎的世界-雪菜-休闲裙-v2.obj" "$trial/repro_original" --report "$rep/repro_original.json" --parts fringe cap --whole --blender $blender
```

## 腰身带重试版局部换缝

从 merge3 同起点对照。共享工具新增可选 --recut，按共享边评分取前四处，在端点邻域优先连长边，重建面角连通关系，局部切边总长下降才送重展。保持发区和袖子保护。候选按顺序取首个通过者。最终实际断缝按打包回读后 1e-4 阈值统计。

|方案|UV 岛|实际断缝 mm|可见断缝 mm|p95 / p99|
|---|---:|---:|---:|---|
|merge3|788|49345.0|7305.4|1.421 / 1.783|
|control16 普通 16 轮|763|48976.8|7246.2|1.422 / 1.780|
|recut1 换缝 16 轮|669|47220.5|6869.8|1.464 / 1.837|
|recut2 再跑 45 轮|648|46986.6|6848.7|1.473 / 1.872|

recut2 对 merge3 封闭 387 条断边，新增 7 条共 12.18 mm。顶点和面序一致，重叠、退化、原始翻面为零，全局绕序归一翻面（canonical_flipped_faces）仍为 199。语义 PASS，几何 FAIL_GEOM（648>200）。Tripo 520 UV 岛未确认同网格。报告位于上文 $rep 下的 retry-control16、retry-recut1、retry-recut2 JSON。

```powershell
$d="$trial/auto_plan_01/retry"
$tool='_rigcheck/uv/uv_island_coarsen.py'
python -B $tool "$d/merge3.obj" "$d/repro-control.obj" --report "$rep/repro-control.json" --rounds 16 --blender $blender
python -B $tool "$d/merge3.obj" "$d/repro-r1.obj" --report "$rep/repro-r1.json" --rounds 16 --recut --blender $blender
python -B $tool "$d/repro-r1.obj" "$d/repro-r2.obj" --report "$rep/repro-r2.json" --rounds 48 --recut --blender $blender
```

## 多 UV 岛联合重展

以 recut2 为输入，保护区与面积阈值不变。每个起点每层保留最多六个相邻组合，按边评分选取互不相交的组。每组在多个交界处同时换缝。五轮内三、四、五个 UV 岛组合分别试了 160、90、68 组，均未接受。三组（UV 岛）首轮重放 231 个候选，2 个不连续，229 个未通过面积、正向、重叠等局部检查。当前保护下有 342 个孤立 UV 岛，邻接图共 403 个连通分量，该下界不保证实际可达。

--small-first 在同一搜索池中按总面数优先排小组。三组（UV 岛）五轮 205 组接受 2 组，648→644，封闭 15 条断边，无新增，实际缝长 46986.6→46935.3 mm，可见 6848.7 mm，p95/p99 1.473/1.872。顶点面序一致，UV 重叠、原始翻面、退化均为零，全局绕序归一翻面（canonical_flipped_faces）199。语义 PASS，几何 FAIL_GEOM（644>200）。报告 retry-joint3/4/5 和 retry-small3。

```powershell
foreach ($n in 3,4,5) {
    python -B $tool "$d/recut2.obj" "$d/repro-joint$n.obj" --report "$rep/repro-joint$n.json" --rounds 5 --recut --group-size $n --blender $blender
}
python -B $tool "$d/recut2.obj" "$d/repro-small3.obj" --report "$rep/repro-small3.json" --rounds 5 --recut --group-size 3 --small-first --blender $blender
```

## 保护区内部重展

--scope hair 只允许同一自动识别发区内的纯 UV 岛合并，按 uv_semantic_hair.field 的顶部 12% 生长场旋转，对当前输入局部的面积加权平均角误差、超过 90° 与 120° 比例均不放宽。末轮对独立 UV 岛也尝试旋转。--scope sleeve 区分左右，实验限制为统一旋转后每条三角边相对原 UV 方向偏差最多 5°，未改变项目判据。默认 body 仍保护两个区域。

small3→hair1 接受 26 组，发帽 99→74、马尾 12→12、刘海 2→1。644→618 个 UV 岛，实际断缝 46935.3→46433.0 mm，可见 6848.7→6672.9 mm，p95/p99 1.477/1.872。63 条旧断边消失，新增 3 条共 5.48 mm。袖子仍 6 个 UV 岛，边方向最大变化 0.0066°。顶点面序一致，UV 重叠、原始翻面、退化均零，全局 canonical_flipped_faces 199，语义 PASS，几何 FAIL_GEOM（618>200）。sleeve1 没有通过合并，重打包导致的 3.1 mm 阈值差异不计收益。

按发帽、马尾、刘海顺序，平均角误差从 60.78° / 21.52° / 97.67° 降到 26.79° / 21.52° / 10.84°。只旋转的 align1 达到 26.17° / 21.52° / 5.51°。这些角度取决于几何估计的生长场，未做人工发根标注。

```powershell
python -B $tool "$d/small3.obj" "$d/repro-align1.obj" --report "$rep/repro-align1.json" --scope hair --recut --rounds 0 --blender $blender
python -B $tool "$d/small3.obj" "$d/repro-hair1.obj" --report "$rep/repro-hair1.json" --scope hair --recut --rounds 16 --blender $blender
python -B $tool "$d/repro-align1.obj" "$d/repro-hair2.obj" --report "$rep/repro-hair2.json" --scope hair --recut --rounds 24 --blender $blender
python -B $tool "$d/small3.obj" "$d/repro-sleeve1.obj" --report "$rep/repro-sleeve1.json" --scope sleeve --recut --rounds 8 --blender $blender
```

方向优先对照 align1→hair2 接受 7 组，637 个 UV 岛，实际断缝 46726.2 mm，可见 6786.2 mm，p95/p99 1.473/1.872。发帽、马尾、刘海平均角误差 25.80° / 21.52° / 5.51°，语义 PASS，几何 FAIL_GEOM（637>200）。

## other 分区试验

hair1 排除受保护发区后，other 共 459 个 UV 岛，按双面共边连通分 281 壳。--scope details 依据 Y 向上 T 姿势归一化壳边界框分组，仅试同组相邻纯 UV 岛。位置为几何推断，腿袜连壳，装饰区域可能包含其他小件。分区图 details2-map.png 与完整图 details2-atlas.png 在 $d 下。

|区域|流形边连通壳|hair1|details1|details2|
|---|---:|---:|---:|---:|
|鞋部|140|178|175|169|
|腿袜|1|26|18|14|
|双手|2|30|30|24|
|胸前装饰区|52|71|69|69|
|裙部装饰区|33|43|42|42|

先用 Blender CONFORMAL 局部换缝，少于 250 面尝试前 12 条边，接受 15 组，618→603 个 UV 岛。再用 --edge-only 调用 uv_chart_merge 的相似变换，拟合共享边，试验缩放范围 0.8–1.25，接受 16 组，落盘净减 15 个 UV 岛。最终 588 个 UV 岛，实际断缝 46433.0→46070.0 mm，可见 6672.9→6519.3 mm，p95 1.477→1.485，p99 1.872。顶点和面序相同，袖子 6 个 UV 岛最大方向偏差 0.0085°，三处发区平均角误差变化均小于 0.001°。UV 重叠、退化、原始翻面均零，全局 canonical_flipped_faces 199，语义 PASS，几何 FAIL_GEOM（588>200）。报告 retry-details1 / retry-details2。

```powershell
python -B $tool "$d/hair1.obj" "$d/repro-details1.obj" --report "$rep/repro-details1.json" --scope details --recut --rounds 14 --blender $blender
python -B $tool "$d/repro-details1.obj" "$d/repro-details2.obj" --report "$rep/repro-details2.json" --scope details --edge-only --rounds 24 --blender $blender
```

### 雪菜休闲裙 · 共边配对与长缝重展

同一 details2.obj 输入。uv_island_coarsen 默认行为不变。--pair-nonmanifold 在细节区的 3–6 面共边上枚举互斥配对，先看通过局部检查的对数，再看法线相似性。仅打包临时网格分点。uv_peek 按共边两端 UV 连续性合并 UV 岛，uv_seam_metrics.chart_id 跳过非双面边，实际跳变长度也仅统计双面边。配对实验 group18 单独把 588 个 UV 岛降至 509 个，实际断缝仅减少 1 mm。

--long-first 按共边总长调度，先尝试整段边界换缝，再尝试单边种子。UV 岛按面首次出现排序，避免并查集根编号影响候选顺序。long21 六轮接受 6、4、2、0、0、2 组，再配对鞋区 71、胸前 7、裙部 1 组。回读 495 个 UV 岛，实际断缝 44356.4 mm，可见 6309.8 mm，p95/p99/max 1.487/1.878/5.442。顶点与面序逐项相同，袖向最大变化 0.00371°，三个发区平均角误差变化均低于 0.00002°。重叠、退化、原始翻面均零，绕序归一翻面（canonical_flipped_faces）199，语义 PASS，几何 FAIL_GEOM（495>200）。报告 foot_pair17.json.long21.json。若白模鞋带共边需消除，回 G1 对鞋区局部重绘并复核全身。

```powershell
python -B $tool "$d/details2.obj" "$d/repro-long21.obj" --report "$rep/repro-long21.json" --long-first --rounds 6 --pair-nonmanifold --blender $blender
```

### 雪菜休闲裙 · 跨 UV 岛与马尾缩缝

在雪菜 .work/foot_group_17 下从 long21 分阶段复跑，报告目录为 _rigcheck/reports/uv/ys_auto_plan_01，原报告名为 foot_pair17.json.{slit22,join23,tail24}.json。复跑须使用空闲输出路径。

```powershell
$d = 'rigcheck-assets/永不枯萎的世界与终焉之花-雪菜/.work/foot_group_17'
$rep = '_rigcheck/reports/uv/ys_auto_plan_01'
$tool = '_rigcheck/uv/uv_island_coarsen.py'
python -B $tool "$d/long21.obj" "$d/repro-slit22.obj" --report "$rep/repro-slit22.json" --rounds 0 --slit-rounds 4 --blender $blender
python -B $tool "$d/repro-slit22.obj" "$d/repro-join23.obj" --report "$rep/repro-join23.json" --rounds 5 --boundary-weld --stretch-delta 0.05 --blender $blender
python -B $tool "$d/repro-join23.obj" "$d/repro-tail24.obj" --report "$rep/repro-tail24.json" --rounds 0 --tail-slits --slit-rounds 4 --stretch-delta 0.05 --blender $blender
```

slit22 → join23 → tail24 为 495 → 488 → 488 个 UV 岛，实际缝长 41247.3 → 41161.3 → 41149.0 mm，可见 6185.4 → 6174.2 → 6161.9 mm。跨 UV 岛同时搜索保留环的完整共边焊合和原换缝候选，7 次接受为两者合计。0.05 为每步局部 p95、p99 的绝对增量上限，各旧 UV 岛独立归一后合并样本。整图 p95/p99 均为 1.591/2.066，最大值 5.441 → 5.447。

马尾 45 个整 UV 岛角度展开候选仅 3 个通过基础检查，均超增量。用 SciPy 稀疏求解传播切口两侧非对称位移，保留方向误差、反向面积约束，通过一处三边缩缝。马尾平均误差 21.51695° → 21.47793°。顶点面序一致，语义 PASS，原始翻面、重叠、退化均零，绕序归一翻面 199。各阶段均因 UV 岛数 >200 返回 FAIL_GEOM，未签收。若继续修白模拓扑，回 G1 局部重绘鞋带共边。

### 雪菜休闲裙 · 同位置逐边对照

```powershell
$r='rigcheck-assets/永不枯萎的世界与终焉之花-雪菜'
$d="$r/.work/foot_group_17"
$t="$r/休闲裙/.work/uv_trial"
python -B _rigcheck/uv/uv_seam_metrics.py "$d/tail24.obj" --compare-regions "$t/ys-tripo-uv.obj" --json _rigcheck/reports/uv/ys_auto_plan_01/paired26.json --png "$d/paired26.png"
```

面向 Y 上、+X 正面的同原点 T 姿 OBJ。按身高等比对齐，唯一位置须双射且误差不超过身高 2e-6。忽略三角形角序，以唯一面键配对，重复、缺失和非双面邻接不参与。独立全模读数保留各自尺度。common_mm 统一用本地几何、自动分区、正面 512 深度缓冲和折角。正面可见要求两侧面都可见，图中左橙为本地、右青为参考，白为共有。back 为平均法线背向，vertical 为与 Y 轴夹角不超过 30°（无向）。区域边界单列 interface。

26919 位置一致，52217/52267 面唯一匹配，双方各排除 50 面。76177 共同边实际缝长本地 41071.4、参考 23672.4 mm。下肢、躯干、头顶发占净差约 63%。参考下肢 1211 mm 中背向 1060 mm、纵向 1091 mm，正面可见 0。优先试下肢背侧纵缝，保留本地马尾和裙子作为可见缝对照。仅分析，未改验收或基准版。

## 后续与跨模型作证

下肢、躯干、头顶发、双手、鞋部逐区重展后整模降到 377 个 UV 岛的基准版（flex65），实际缝密度 26 上下。`--crown-relocate` 抢救链 seed69→seed81 全部 0 接受，方向闸解剖见 [`2026-12-20-uv-cross-model.md`](2026-12-20-uv-cross-model.md)。
