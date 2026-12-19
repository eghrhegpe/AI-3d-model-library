> 摘要：雪菜休闲裙 v2 零 UV 展开，16 轮加袖底试展得 978 UV 岛，正面可见缝 9.08 m，未胜 Tripo。
> 服役：证据
> 来源：G2 本地实验，Y 向上、+X 正面、Z 横臂的米制 T 姿势 OBJ；_rigcheck/uv/uv_semantic_panels.py、_rigcheck/reports/uv/pmx_reference_ys/ys_panel_*16.json 和 ys_zero_verdict.json
> 状态：实验基准版 ys_panel_sem16，FAIL_GEOM，未更改验收规则、正式资产或台账

## 复跑

使用有 NumPy 的项目 Python 和 Blender 5.2。输出位置须不存在。白模 OBJ 使用正索引，按 uv_regen.read_obj 扇形三角化，旧 UV 不参与计算。

```powershell
$asset = 'rigcheck-assets/永不枯萎的世界与终焉之花-雪菜/休闲裙'
$source = "$asset/生成源（tripo3d-p2）/智能网格/局部重试实验/v2-腰身带-01/永不枯萎的世界-雪菜-休闲裙-v2-腰身带重试-v1.obj"
$trial = "$asset/.work/uv_trial"
$reports = '_rigcheck/reports/uv/pmx_reference_ys'
New-Item -ItemType Directory -Force -Path $trial,$reports | Out-Null
python _rigcheck/uv/uv_semantic_panels.py $source "$trial/repro.obj" --rounds 16 --sleeves --report "$reports/repro.json"
python _rigcheck/uv/uv_verdict.py --part "semantic=$trial/repro.obj" --json "$reports/repro_verdict.json"
```

## 经验和边界

莲说明中 12 月 17 日复核指出 v29 依赖父片谱系和旧图集，不能直接接白模。沿用莲 v22/v23 的袖底寻路、雪菜的相邻裁片批量重展和接回边界检查。用壳包围盒及相对位置猜测裙层、躯干、袖段，不依赖固定壳号或面号。头发、脸、手、装饰尚未做专用分区。

先 Smart UV 起图，再按共边长度、法向、正面遮挡、袖底和裙侧偏好选互不冲突的邻片，批量 ANGLE_BASED 重展。拒绝内部断开、翻转、退化、重叠及面积畸变越界的合并。局部质量检查不会修复所有种子缺陷。袖段另走 tube_seam，连同两端边界比较真实缝长及正面可见缝，最后全图重排、回读与独立审计。早期未拦断缝的 ys_zero_r16 得 1983 UV 岛，不能仅累加合并次数推断终值。

|白模参数|UV 岛数|正面可见跳缝 mm|面积畸变 P95|P99|
|---|---:|---:|---:|---:|
|--rounds 0|4254|17250.7|1.246|1.358|
|--rounds 16 --geometry-only|996|9937.5|1.378|1.696|
|--rounds 16|992|9948.4|1.379|1.703|
|--rounds 16 --sleeves|978|9077.5|1.382|1.694|
|Tripo 导出参考|520|2037.4|2.163|3.997|

每行使用不同输出名。前三个 16 轮报告对应 geo16、guard16、sem16。部位偏好单独收益有限，主要收益来自相邻片合并和袖底专用展开。袖区涉及 UV 岛数从 30 到 6，跨部位 UV 岛会重复计入。正面值取 uv_seam_metrics 的 +X 转正、512 像素全身遮挡、UV 端点差超过 1e-4 的内部边。uv_verdict 的默认方向与契约缝另计。Tripo 取 whole_uv_equal4.json，属于同款导出参考，同为 52267 面但坐标量化和三角化存在差异。此前 3875 UV 岛的 Smart UV 用的是导出几何，不能替代本次原白模基线。

两者均未过 uv_verdict。语义版有 618 对重叠、11 个 UV 退化三角形，原始翻面 0，按绕序校正后 199。不能据此开贴图交付。若定位到几何穿插或非流形结构导致无法连续展开，回 G1 做局部重绘，在新版本上重跑，不在 UV 阶段删面。
