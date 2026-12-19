> 摘要：雪菜马尾白模从零规划纵缝，二次展开基准版真实 UV 跳缝 4958.9 mm，单件 OK，整模 FAIL_GEOM。
> 服役：证据
> 来源：G2 实验，Y 向上、+X 为正面、米制 T 姿势正索引 OBJ，独立长发壳；_rigcheck/uv/uv_strand_cut.py，_rigcheck/reports/uv/pmx_reference_ys/ys_long*.json、ys_hair_score.json、ys_hair_tripo_join_score.json
> 状态：雪菜休闲裙 v2 腰身带重试 v1 单样本调参，未替换资产或修改验收

## 复跑

项目根运行，Python + NumPy、Blender 5.2。输出须使用新文件名，单件模式不需要既有图集。

```powershell
$asset = 'rigcheck-assets/永不枯萎的世界与终焉之花-雪菜/休闲裙'
$source = "$asset/生成源（tripo3d-p2）/智能网格/局部重试实验/v2-腰身带-01/永不枯萎的世界-雪菜-休闲裙-v2-腰身带重试-v1.obj"
$trial = "$asset/.work/uv_trial"
$reports = '_rigcheck/reports/uv/pmx_reference_ys'
New-Item -ItemType Directory -Force -Path $trial,$reports | Out-Null
python _rigcheck/uv/uv_strand_cut.py $source "$trial/repro_hair.obj" --report "$reports/repro_hair.json" --bias 2 --crease 1.5 --strength 16 --refine
python _rigcheck/uv/uv_verdict.py --part "hair=$trial/repro_hair.obj"
```

接回整模时另取新输出，追加 `--atlas "$trial/ys_panel_sem16.obj"`。该件从[白模语义展开](2026-12-19-semantic-panels.md)生成。要求面序坐标一致，替换马尾后整图锁方向重排，既有纹理需重烘焙。选壳有歧义时用 --seed-face 指定从 0 起算的扇形三角化后面号。非流形共边拒绝，在 G1 定位粘连后局部重绘，不自动删面。

## 为什么有效

[上一轮](2026-12-19-hair-root-tip.md)合并只消掉少量短边。此次不读取马尾的旧 UV。取顶部 12% 高度带计算根梢测地距离，从远端极大值逐条连向已有路径，顺着方向与折弯走，允许多束共用切口。用面邻接图的生成树处理环路，剪掉不通往端点的支路。最小拉伸展开后，按每单位省缝带来的方向损失聚合相邻面，禁止重叠面共 UV 岛。--refine 再沿分区边界重展一次。旋转到根朝上，禁转打包，回读核对面序并审计。

## 对照

以 uv_seam_metrics 的 uv_gap_len_mm 为准，包括同一 UV 岛内 UV 不连续的边，端点差阈值 1e-4。基准版的 UV 岛间缝仅 1570.9 mm，不能用作总缝长。可见缝是只看马尾、从 +X 观察的读数。各组 3417 三角面，角度按 3415 个有效面的 3D 面积加权。

|马尾|UV 岛|实际 mm|可见 mm|P95|根梢误差|重叠对|
|---|---:|---:|---:|---:|---:|---:|
|旧本地对齐|38|13205.3|2303.0|1.281|14.93°|158|
|Tripo 原版|31|5222.4|1423.4|1.625|76.41°|39|
|Tripo 对齐并合并|24|5073.7|1405.9|1.603|20.07°|39|
|默认单次展开|7|4551.0|1246.5|1.612|26.92°|0|
|二次展开基准版|18|4958.9|1431.6|1.211|19.99°|0|
|Tripo 导出几何去 UV 同参数|18|5067.5|1475.5|1.203|20.99°|0|

默认单次展开 WARN。二次展开和去 UV 复跑均为 OK。去 UV 对照按 XYZ 精确去重，保留 Tripo 的面序与三角化；比 Tripo 合并版只短 6.2 mm，不能据此断言泛化优势。原白模接回整图仍为 4958.9 mm，整模 958 UV 岛，真实缝 53907.7 mm，461 对重叠，11 个退化 UV 三角，未过闸。详见 ys_long_refine_full.json、ys_long_final_verdict.json。
