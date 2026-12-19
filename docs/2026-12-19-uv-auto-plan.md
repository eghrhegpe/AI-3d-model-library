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
