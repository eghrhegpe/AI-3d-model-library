# S5b · 贴图修补 / UV 岛 / 手办图 / 减面

## 入口（先数岛定路线）

网页版首版：**整模**走 [s4a-smart-uv](s4a-smart-uv.md) → [s5a-texture-first](s5a-texture-first.md)；
**拆分件**走 [s4b-cloud-split](s4b-cloud-split.md) → [s5a-texture-first](s5a-texture-first.md)（直接贴图，不展 UV）。
本阶段接本地精修/图集/减面，不重复网页操作。

```
python _rigcheck\uv_peek.py x.obj          # OBJ 数岛
python _rigcheck\glb_uv_peek.py x.glb --json _rigcheck\reports\uv\<资产>\x_uv.json --uvmap _rigcheck\reports\uv\<资产>\x_uv.png
   # GLB 数岛 + 材质数分档；--json/--uvmap 落 reports/uv/<资产>/，控制台 UV 页直接可见
```

**岛 >200 禁采样型取色**。材质数分档：>50 严重碎片化 / >20 偏高 / 单材质 ✓（PBR 直用）。
白模若 UV=0（如 Tripo P2 私服四版），贴图需走重贴流程，权威对照只对照拓扑不对照贴图（docs/714）。

**闸门只管「采样型取色」，为什么？**（why 层 → [tutorial-texture-routes](tutorial-texture-routes.md) §三 UV 三问）：
采样型取色的前提是「一岛 ≈ 一语义区」，岛数爆炸（芳乃 1,294 / 芦花 3,493 实测）时同一 texel 被多部件共享、
取色互相污染；**结构型逐岛平涂不受岛数限制**（`docs/106`），所以 >200 不是禁贴图，是禁「采样型取色 + 岛选拆件」。

## 路线选择（docs/404 / 405 / 104）

| 路线 | 适用 | 详读 |
|---|---|---|
| 底色烘焙（零 UV） | 无 UV 白模先出底色 | docs/104 |
| 反投 + SP 手绘 | 有基础 UV、要精修 | docs/404 |
| 手办图投影 | 多视图对得齐、要量产感 | docs/405（输入标准 + 四视图对齐） |

`glb_uv_peek` 材质数分档的数字版口径见 docs/119 末节。

## 生成端直出贴图件的坑

拿到「生成端直出贴图」的分件三角面件，先判：拆分是否无损、贴图是否绕过岛数闸门、
开洞/浮空件怎么判、**朝向必须先量**（VAST 件每件朝向不同）——docs/700。
要把 103 碎图 draw call 打包成单图集：docs/702（Blender 5.2 四坑 + 与 v1 逐毫对照）。

## 减面降档

存量网面体素化 / 减面走 docs/109（5 档全 PASS，3cm 档 89KB/2218 面，两个硬前提 + 四个坑）。
**已绑权重的资产禁止焊/减面前先查权重**（硬规矩）。

## 四视图观感复核（精修落盘后必做）

本地精修（手绘质感叠加、重贴、图集）改变的是**观感层**，读数闸门抓不到。精修版落盘后
出带材质四视图，与参考图同框，**AI 不出观感结论、逐项问用户**，清单与判据口径同
[s5a-texture-first](s5a-texture-first.md) §四视图观感复核（**五项 id 与判据只在那一处维护**，
本卡不复制清单，防两处口径漂移；逐项三态记录）：

```powershell
python _rigcheck\run.py shots --glb x.glb --outdir <资产>\.work\shots        # 单版标准三视图（docs/110 只渲不判）
python _rigcheck\run.py viewcompare ^
  --models v4-2k.glb v4-精修.glb --ref-front 参考图\views\front.png ^
  --mode tex --views front,back,side,q34 --outdir <资产>\.work\viewcompare    # 改前/改后+参考图同框
```

**期望产物（给用户看的是这两张并排）**：`<资产>\.work\shots\<glb文件名>_grid.png`（shots 三联拼图；不带 `--outdir` 默认 `_rigcheck\reports\shots_<glb文件名>\`）＋ `<资产>\.work\viewcompare\view_compare_grid.png`（改前/改后+参考图同框总拼图）。出图后 `dir` 两个 outdir 确认落盘。

多版（改前 vs 精修后）同框对照是这里的关键——精修有没有把观感改坏，只有并排看得清。
结论写回 `S5贴图观感.json` 对应 `fv_*` 项，不替代读数闸门。

**如果这轮同时改了 UV 布局 / 图集**：四视图清单仍要问，但它只判观感；另按
[visual-regression-probe](visual-regression-probe.md) 做一次改前 / 改后同帧变更检测
（同一资产、同一机位、同一朝向；先确认前景包围盒差 ≤1px，再报整体差、p95、轮廓 IoU、分区锐度）。
变更检测只回答“变了多少、变在哪”，**AI 不判改善 / 回归 / 可接受**；也不要把两张 atlas 图拿来做像素级对比。
该卡当前是**候选流程，不是闸门**。

## 停止条件

- 岛数过闸 + 贴图落单图集 + 四视图对齐（手办图路线）+ **精修后四视图观感五项问过用户** → 进 S6。
- 贴图一坨（Tripo 直出常见）→ 走重贴，别硬交（docs/403 Tripo 返工账）。

## 详读指针

`docs/119` §三/末节 · `docs/404` 三路实测 · `docs/405` 手办图标准 · `docs/104` 零 UV 烘焙 ·
`docs/700` 三角面件评审 · `docs/702` 图集 · `docs/109` 减面 · `docs/403` Tripo 返工账。
