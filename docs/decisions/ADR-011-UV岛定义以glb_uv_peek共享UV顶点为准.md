# ADR-011 · UV 岛定义以 `glb_uv_peek` 的共享 UV 顶点并查集为准

| 项 | 值 |
|---|---|
| 状态 | **已定（2026-12-11，用户定调：把 R53-F2 定死）**：viewer 的 200 UV 岛闸门与 UV 检查页只认 `glb_uv_peek.uv_islands`；2D 图必须按同一连通规则着色，截断时只报「可见子集」 |
| 一句话 | UV 岛 = 三角形经**共享 UV 顶点**（世界位置与 UV 都量化到 1e-5 后相同）连通的并查集；整件数只认 `glb_uv_peek.uv_islands`，2D 图不再另立一套 UV 岛定义 |
| 影响 | `_rigcheck/glb/glb_uv_peek.py`（口径真源）、`_rigcheck/defect_viewer/js/uv_islands.js`（前端并查集改为顶点连通）、UV 检查页 2D 注记/截断提示、R53-F2、`docs/1197` 等引用 `uv_islands` 的读数；`uv_peek.uv_islands_welded` 仍只服务 S3/G2 网页 UV 跨版选版，不进入 viewer 闸门 |
| 类别 | 读数口径决策（什么算「一个 UV 岛」），不是生成质量 |
| 出处 | R53-F2 实测：丛雨 `glb_uv_peek` 517 vs 前端边并查集 549，小春截断件 1,322 vs 10,246；`_rigcheck/glb/glb_uv_peek.py:269-394`；`_rigcheck/defect_viewer/js/uv_islands.js`；`docs/192`（焊后口径）、`docs/1197`（517 引用） |

## 一、背景：同一个「UV 岛」在页面上有三个数

| 数 | 来源 | 实际含义 | 问题 |
|---|---|---|---|
| **517** | `glb_uv_peek.uv_islands`（丛雨） | UV 顶点 =（世界位置, UV）量化后相同；三角形经共享 UV 顶点连通 | viewer 的「UV 岛 / 采样上限 200」与 200 UV 岛闸门用的就是这个数 |
| **549** | `defect_viewer/js/uv_islands.js`（旧） | 同一 UV 顶点键，但只并**共享边**的两个三角形；只共享一个顶点的三角形算两岛 | 比闸门数高；页面上和 517 并排，没人知道哪个进判据 |
| **10,246 / 1,322** | 小春 `uvmesh` 截断子集 / 读数 | 120,000 / 179,874 UV 顶点（67%）的 2D 可见子集 vs 整件读数 | 2D 图只画了 67% 顶点，岛数不能当整件 |

这三个数不是「精度差」，是**定义不同**。继续让它们并排，下一次换人看页面仍要重新猜。

## 二、选项

| 选项 | 做法 | 代价 | 收益 |
|---|---|---|---|
| **A（定案）** `glb_uv_peek` 共享 UV 顶点并查集 | 保留后端读数定义；前端 `computeUvIslands` 改成同一顶点连通规则；截断时 2D 只报「可见子集」，整件数只报读数 | 前端与后端仍需各自实现一次；节点带变换/截断时 2D 只能是近似，必须标注 | 丛雨 2D=517=读数；闸门、页面、文档一个数；截断件不再出现 10,246 冒充整件 |
| B 前端边并查集升为真源 | 改 `glb_uv_peek` 去并边 | 要重跑全部 UV 读数、改 200 UV 岛闸门历史判词；只共享一个顶点的「角接」会被拆成两个 UV 岛，与 UV 展开的语义不符 | 前端不用改 |
| C 改用 `uv_peek.uv_islands_welded` | viewer 改读 OBJ/焊接口径 | 两套工具、两种输入（GLB vs OBJ/blend），交付件读数不可直接复现；焊后口径服务的是 S3/G2 网页 UV 跨版选版，不是 GLB 200 UV 岛闸门 | 跨版数更稳 |

选 A：**闸门已经在用 `glb_uv_peek.uv_islands`，改它代价最大、收益最小；前端边并查集才是那个多出来的方言。**

## 三、定死的规则

1. **UV 顶点键**：`(round(world_x,5), round(world_y,5), round(world_z,5), round(u,5), round(v,5))`。世界位置要带节点变换；同一位置+同一 UV 才是同一个 UV 顶点。
2. **连通**：一个三角形的三个 UV 顶点属于同一岛；两个三角形只要共享**任意一个** UV 顶点就并岛（点连通，不是边连通）。
3. **整件 UV 岛数**：只认 `glb_uv_peek.uv_islands`；200 UV 岛闸门、`UV 岛 / 采样上限 200` 读数、`docs/1197` 的 517 都以它为准。
4. **2D 图**：按同一规则着色；若 `uvmesh` 截断或前端只能拿局部顶点，2D 报「2D 可见子集 / 2D 连通块」，并并列整件读数，不把子集数写成整件岛数。
5. **`uv_peek.uv_islands_welded` 不进入 viewer 闸门**：它服务 S3/G2 网页 UV 跨版选版（0.1mm 焊后口径，`docs/192`），与 `glb_uv_peek.uv_islands` 是不同量纲，禁止互比或互相替代。

## 四、验收口径

```bash
# 1) 后端真源：丛雨应为 uv_islands=517
python _rigcheck/glb/glb_uv_peek.py "rigcheck-dist/千恋万花-丛雨/和服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb" --json _rigcheck/reports/uv/千恋万花-丛雨/congyu_sym_animated_uv.json

# 2) 前端并查集单测：5/5 通过（含「只共享一个顶点也并岛」负例）
node _rigcheck/defect_viewer/js/uv_islands.test.mjs

# 3) 页面：丛雨 UV 页 2D 注记应显示「UV 岛 517」，与读数 tile 一致；
#    小春截断件应显示「2D 可见子集 488（截断） · 整件读数 1,322 岛」。
python _rigcheck/run.py serve
```

**通过判据**：不截断且无节点变换时，`#uv2dPairNote` 的岛数 === 读数 `uv_islands`；截断时 2D 数必须带「可见子集/截断」字样，整件数仍等于读数。`python _rigcheck/run.py table --check` 0 红。

## 五、后果与回滚

- 前端 `computeUvIslands` 从边并查集改为顶点并查集，丛雨 2D 549→517；小春截断子集 10,246→488，页面改报「可见子集」。
- 旧文档里出现的 549 / 10,246 若是 **viewer 2D 旧边并查集**的实测记录（R53-F2），**不再作为判据**；需要引用 UV 岛数时改引 `glb_uv_peek.uv_islands`（或明确标注「旧前端边并查集」）。其他探针（如 `texture_structure_probe` 的 islands）是不同量纲，按各自文档读。
- 回滚单位：`_rigcheck/defect_viewer/js/uv_islands.js` 一个文件 + 本 ADR；后端读数不改。
