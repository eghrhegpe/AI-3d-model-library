# 105 · defect_export + defect_viewer — 把探针读数变成「哪里有问题」

> 2026-11-28。动机：探针 JSON 只落计数与最坏值（多少条超线），视觉工作要的是
> 「哪几条、在模型哪个位置、两端绑的什么骨」。只统计不指出问题，修就没法下手。

## 组成（两个件，分工明确）

- **`_rigcheck/defect_export.py`**（blender -b）——不新算指标：姿态清单直接抄现成
  probe 报告的最坏条目（`gt_edge, max_mm` 排序取 top-N 单骨 + top 复合），
  逐姿态重跑后导出：超线边（端点索引 + mm + **两端主导骨**）+ 接缝对
  （复用 `seam_slip` 的配对逻辑 import 进来，在同一个姿态循环里顺带量滑移，不另起 Blender）。
  输出 defect.json **自带快照网格**（positions/triangles/edges，`space=gltf_yup_world`）。
- **`_rigcheck/defect_viewer/`**——three r161 单页（vendor 本地化，不依赖 CDN），
  读 defect.json 渲染：快照网格 + 形变超线（对数色带 mm/gate：1×黄 2×橙 4×红 8×紫）+
  接缝（同壳红 / 跨件橙）+ 顶点热力 + X 光 + 姿态列表（成对读：峰值 mm + 超线边数）+
  屏幕空间拾取 tooltip（含两端主导骨 = 错绑嫌疑对）。

## 跑法（三条命令）

```powershell
# 形变模式（GLB 交付件）：
blender -b --python _rigcheck/defect_export.py -- --glb <交付.glb> --probe _rigcheck/reports/<asset>_probe.json --out _rigcheck/reports/defect_<asset>.json
# 结构模式（.blend / OBJ：真拓扑线框 + 连通块，无姿态）：
blender -b --python _rigcheck/defect_export.py -- --blend <资产.blend> --out _rigcheck/reports/defect_<asset>_quad.json
blender -b --python _rigcheck/defect_export.py -- --obj <生成.obj> --out _rigcheck/reports/defect_<asset>_obj.json
# 仓库根：
python -m http.server 8123
# 浏览器：
# http://127.0.0.1:8123/_rigcheck/defect_viewer/?data=/_rigcheck/reports/defect_<asset>.json
```

无 probe 报告时用 `--bones DEF-spine,DEF-thigh` 手动点名（每根跑 X/Y/Z ±45）。

## 兼容性（2026-11-28 实测口径）

- **浏览器**：three r161 + WebGL2，现代 Chrome/Edge/Firefox 均可（ZCode 应用内浏览器实测通过）。
  唯一硬要求：必须走 http——`file://` 下 fetch defect.json 被 CORS 拦，所以才有 http.server 这步。
- **资产**：defect.json 与资产无关——任何交付 GLB 出形变模式（姿态抄 probe 报告或 `--bones` 手动点名），
  任何 .blend/OBJ 出结构模式；多网格拼接按偏移处理。旧 JSON 没有 components 字段也能开（连通块开关自动禁用）。
- **边界**：`.blend` 结构模式**不量形变**——Rigify 约束挡摆位是已知墙（`100` §二），形变数字永远走 GLB 探针路径；
  OBJ 无骨架 → poses/seam 为空，viewer 显示「结构模式」提示。蒙皮动画件只渲静息 T-pose。

## 四边面能不能看（2026-11-28 加，能——但只在 blend/obj 源上）

- **glTF 格式不装四边面**：GLB 导出即三角化，所以 GLB 形变模式的源头就没有四边拓扑，这不是 viewer 的锅。
- 四边真身在 `.blend`/OBJ 里 → `--blend`/`--obj` 结构模式读原始拓扑；**`me.edges` 对四边面不含对角线**，
  viewer「线框」开关显示的就是真四边布线（丛雨裙摆/袖口实测全四边形）。
- **连通块着色**（`components`，并查集算）直接把碎块诊断画出来：
  丛雨 `congyu_textured.blend` = 39 块（身体/发束/蝴蝶结各成壳）；芳乃 v4 OBJ = **1,040 块**，
  落在 obj_peek 台账 929–1,073 区间（独立复算互证）；画面上大片青色=少数大连壳，彩色斑点=未焊碎屑——
  「不是碎成千片，是输出端没焊」直接可见。
- 坑：.blend 里混着 Rigify 的 WGT 骨骼小物件（丛雨 133 个网格对象里 132 个是 WGT、0 面），
  结构模式按「有面才收」过滤。

## 丛雨实测（defect_congyu_textured.json，2026-11-28）

- 13 姿态（10 单骨 + 3 复合）；**复算 mm 与交付 probe 报告逐位一致**
  （DEF-spine Z−45 = 129.93mm/1706 边，两边独立跑出的同一个数）。
- 最坏 = 复合姿态 torso_twist Z−45：**242.07mm / 3431 边**；接缝对（静息）30,225，最坏滑移 651.4mm。
- **画面结论**：超线集中在领圈 / 右肩 / 蝴蝶结这些**刚性环带**——静止 2.6cm 的缝合边
  扭腰时被拉开 242mm，硬分件壳病理的直观版；拾取领圈返回「两端主导骨 DEF-spine.005」
  （Rigify 5.2 的 neck 骨，领圈权重挂在脖子上，扭腰硬拉的元凶）。顶点热力一眼读出
  裙腰 / 腋下 / 领口严重度分布，腿 / 脸绿（安全）。

## 三个工程坑（都有截图证据，别再踩）

1. **贴面线必输深度**：叠层线恰好在表面上，实体模式只露剪影。near 平面 0.01→0.05 +
   网格 `polygonOffset 2/2` 只救回一部分；真正解锁靠 **X 光模式**——领子是双层壳，
   缝合边夹在两壳之间，不透看根本不存在。**缺陷审查默认开 X 光**。
2. **坐标空间**：导出在 blender Z-up world 完成，出 JSON 前转 glTF Y-up
   （(x, y, z) → (x, z, −y)），viewer 与 GLTFLoader 同系；快照网格方案让 viewer
   **完全不需要解析 GLB**。
3. **顶点序错位免疫**：Blender 导入 GLB 的顶点序 ≠ glTF 顶点序，所以高亮元素全部按
   **顶点索引指向快照网格**（导出时同一个 rest 快照拼出来的），不按名字或位置猜。

## 边界 / 未做

- 数值只认 blender -b：viewer 是纯渲染器，JS 里一个指标都不算。
- `severity`（顶点热力）只覆盖被导出的 top-N 姿态，不是全姿态包络。
- 下轮可加：GLB 实时摆姿重放（three 直接转 bone，无约束层反而比 Blender 干净）、
  UV/贴图缺陷层（岛框 + 马赛克纹理对照双栏）、OBJ 侧缺陷（obj_peek 的块/边界边叠加）。
