# G2 贴图·本地修补（G2 本地修补）· 贴图修补 / UV 岛 / 手办图 / 减面

## 入口（先数 UV 岛定路线）

网页版首版：**整模**走 [g2-smart-uv](g2-smart-uv.md) → [g2-texture-first](g2-texture-first.md)；
**单文件多部件拆分件**走 [g2-cloud-split](g2-cloud-split.md) → [g2-texture-first](g2-texture-first.md)（直接贴图，不展 UV；逐件独立单网格另按网页 UV）。
本阶段接本地精修/图集/减面，不重复网页操作。

```
python _rigcheck\uv_peek.py x.obj          # OBJ 数岛
# GLB 数 UV 岛 + 材质数分档：命令与落盘路径同 [g2-texture-first](g2-texture-first.md) §7（那一份是唯一维护处）
```

**UV 岛 >200 禁采样型取色**。材质数分档：>50 严重碎片化 / >20 偏高 / 单材质 ✓（PBR 直用）。
> **口径（ADR-011，2026-12-11 定死）**：viewer / UV 检查页的 200 UV 岛闸门读 `glb_uv_peek.uv_islands`
> （共享 UV 顶点并查集，整件 GLB 读数）；`uv_peek.uv_islands_welded` 是 G1 出口体检/网页 UV 跨版选版的 0.1mm 焊后口径，
> 两者不互比、不互相替代。2D 图按同一连通规则着色；`uvmesh` 截断时只报「2D 可见子集」并并列整件读数。
白模若 UV=0（如 Tripo P2 私服四版），贴图需走重贴流程，权威对照只对照拓扑不对照贴图（docs/714）。

**闸门只管「采样型取色」，为什么？**（why 层 → [tutorial-texture-routes](tutorial-texture-routes.md) §三 UV 三问）：
采样型取色的前提是「一 UV 岛 ≈ 一语义区」，UV 岛数爆炸（芳乃 1,294 / 芦花 3,493 实测）时同一 texel 被多部件共享、
取色互相污染；**结构型逐 UV 岛平涂不受 UV 岛数限制**（`docs/106`），所以 >200 不是禁贴图，是禁「采样型取色 + UV 岛选拆件」。

## 路线选择（docs/404 / 405 / 104）

| 路线 | 适用 | 详读 |
|---|---|---|
| 底色烘焙（零 UV） | 无 UV 白模先出底色 | docs/104 |
| 反投 + SP 手绘 | 有基础 UV、要精修 | docs/404 |
| 手办图投影 | 多视图对得齐、要量产感 | docs/405（输入标准 + 四视图对齐） |

`glb_uv_peek` 材质数分档的数字版口径见 docs/119 末节。

## 生成端直出贴图件的坑

拿到「生成端直出贴图」的分件三角面件，先判：拆分是否无损、贴图是否绕过 UV 岛数闸门、
开洞/浮空件怎么判、**朝向必须先量**（VAST 件每件朝向不同）——docs/700。
要把 103 碎图 draw call 打包成单图集：docs/702（Blender 5.2 四坑 + 与 v1 逐毫对照）。

## 减面降档

存量网面体素化 / 减面走 docs/109（5 档全 PASS，3cm 档 89KB/2218 面，两个硬前提 + 四个坑）。
**焊/减面属于权重敏感操作，先查权重再动**（硬规矩）。

## 四视图观感复核（精修落盘后必做）

本地精修（手绘质感叠加、重贴、图集）改变的是**观感层**，读数闸门抓不到。精修版落盘后
出带材质四视图，与参考图同框，**AI 不出观感结论、逐项问用户**，清单与判据口径同
[g2-texture-first](g2-texture-first.md) §四视图观感复核（**五项 id 与判据只在那一处维护**，
本卡不复制清单，防两处口径漂移；逐项三态记录）：

```powershell
python _rigcheck\run.py shots --glb x.glb --outdir <资产>\.work\shots        # 单版标准三视图（docs/110 只渲不判）
```

改前/改后同框用 `viewcompare`，命令与参数见 [viewcompare](viewcompare.md)（`--models v4-2k.glb v4-精修.glb --mode tex`）。

**期望产物（并排给用户看）**：`<资产>\.work\shots\<glb文件名>_grid.png` ＋ `<资产>\.work\viewcompare\view_compare_grid.png`（改前/改后同框）。出图后 `dir` 两个 outdir 确认落盘。

多版（改前 vs 精修后）同框对照是这里的关键——精修有没有把观感改坏，只有并排看得清。
结论写回 `G2贴图观感.json` 对应 `fv_*` 项，不替代读数闸门。

**如果这轮同时改了 UV 布局 / 图集**：四视图清单仍要问，但它只判观感；另按
[visual-regression-probe](visual-regression-probe.md) 做一次改前 / 改后同帧变更检测
（同一资产、同一机位、同一朝向；先确认前景包围盒差 ≤1px，再报整体差、p95、轮廓 IoU、分区锐度）。
变更检测只回答“变了多少、变在哪”，**AI 不判改善 / 回归 / 可接受**；两张 atlas 图的像素级对比不归它。
该卡当前是**候选流程，不是闸门**。

## 停止条件

- UV 岛数过闸 + 贴图落单图集 + 四视图对齐（手办图路线）+ **精修后四视图观感五项问过用户** → 进 G4·交付（g4-delivery）。
- 贴图一坨（Tripo 直出常见）→ 走重贴，别硬交（docs/403 Tripo 返工账）。

## 详读指针

`docs/119` §三/末节 · `docs/404` 三路实测 · `docs/405` 手办图标准 · `docs/104` 零 UV 烘焙 ·
`docs/700` 三角面件评审 · `docs/702` 图集 · `docs/109` 减面 · `docs/403` Tripo 返工账。

## 对用户怎么说（口径句）

- 精修前后一定并排给图，再说「变了多少、变在哪」；改好还是改坏由用户判断。
- 观感结论写进 `G2贴图观感.json`，它不能替代读数闸门。

措辞按 [voice](voice.md)。
