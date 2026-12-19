# 110 · `run.py brief` + `run.py shots` — 资产简报与标准验收三视图

> 摘要：`run.py brief`（资产简报，秒级）+ `run.py shots`（标准验收三视图）+ 渲染三坑
> 服役：证据
> 来源：本机实跑
> 状态：11-28

> 2026-11-28。动机：AI（或人）接手任何资产前都要「先看现状再动手」，此前这靠翻
> 说明.md + asset.json + docs 三处拼凑；观感裁定（贴图 v3 vs v7 之类）靠各资产
> `.work` 临时脚本渲图，口径不一。两个工具各补一格，都是 `run.py` 子命令、秒级、不开 Blender
> （brief）或一次 Blender 批处理（shots）。

## `brief` — 资产简报（纯 JSON 扫描，不开 Blender）

```powershell
python _rigcheck\run.py brief .                      # 全树列表
python _rigcheck\run.py brief . --asset 芦花          # 单资产详情（子串匹配）
```

单资产详情按「接手即用」组织：

- **阶段指针**：说明.md 的「当前 S 几 + 下一步」（阶段指针是 AI 绑完不停机的落点）；
- **版本链**：`绑定成品/` 逐版本一行（rigged/animated/tex/textured 分类），标出 asset.json 指向谁；
- **known_limits 全文**：交付时承诺过的边界（截断 150 字会提醒「重跑 deliver 用 --note 带回」——
  `tools/asset/manifest.py` 的 `known_limits = args.note` 会洗掉旧条目，见 AGENTS 出库路径坑 2）；
- **该读哪些 docs**：按当前阶段分发（004/011/014 → 103/300/201/500/601 → 601§3 → 102 → 104/105/602/405 → 002§十），
  再加该资产百位段全部文档（如芦花 600–603）——分发规则唯一来源在 `run.py` 的 `STAGE_DOCS`，别处别复制；
- **`.work/` 盘点**：已有哪些脚本/报告可复用（防自建平行目录，AGENTS 沙盒纪律）；
- **红黄旗**：交付文件缺失、known_limits 疑被洗、说明.md 悬空指针等，有红旗退出码 1。

实测：芦花 brief 正确暴露「asset.json 指针暂挂 v7 但第三轮校准结论是回退 v3 待用户定」的待决状态。

## `shots` — 标准验收三视图（EEVEE 正交 front/side/back + 三联拼图）

```powershell
python _rigcheck\run.py shots --glb 千恋万花-丛雨\绑定成品\congyu_textured.glb
# → _rigcheck/reports/shots_congyu_textured/{stem}_{front,side,back,grid}.png（1024²，grid 横拼 3072×1024）
# source 三选一：--glb / --obj / --blend；--size 可调边长
```

统一口径：EEVEE 带材质（贴图版出 baseColor）、正交相机按包围盒取景、Standard 变换不调色。
**只渲不判**——观感裁定是看图的事，这里只保证「每次同样的输入」。丛雨底色版的黑色污渍伪影、
芳乃 OBJ 的白模形态，都是渲出来直接可读的。

### 渲染质量三坑（2026-11-28 实测，别再踩）

1. **world 白底 = 光源，会整体冲淡材质**。初版 world 0.92×strength 1.0 + sun 3.0 → 全场景粉白过曝。
   定稿：world (1,1,1) strength **0.6** + sun **0.6**：白布 0.9×(0.6+0.6·cosθ)≈0.96 不削顶
   （实测 clip_frac 2.1%），底色渲出 ≈0.80 灰白。
   **合成器 AlphaOver 钉底色的方案已废弃**：Blender 5.2 的合成器入口变成 `scene.compositing_node_group`
   （`scene.node_tree` 没了、`CompositorNodeComposite` 节点类型整个 undefined，终点是 `NodeGroupOutput`），
   且 headless 下同代码行为不稳定（忽而透明底）——不值得为底色精确 0.92 引入这层版本地雷。
2. **取景别用整体半径**：T-pose 臂展 1.9m 撑大 radius，侧视图会缩成小条。每向单独取景——
   正交框只看与视线垂直两轴的跨度 ×1.15。
3. **取景包围盒只统计 ≥100 顶点的网格**（渲染仍渲全部）：丛雨交付 GLB 里混进一只 42 顶点
   `Icosphere` 流浪助手（见下），把包围盒撑成 ±1 的 2m 立方、中心拽到原点——模型被推到画面上半、
   占 50% 高度。修完 ctr z=0.5、三向满框。front 渲完有 **SELFCHECK** 读回底色像素，异常直接打进输出。

### 副产物发现：congyu_textured.glb 里有孤儿节点

42 顶点 / 80 面的 `Icosphere`（无材质），**不在任何 glTF scene 里**（导入后被 Blender 收进
`glTF_not_exported` 集合）。三路证据互证它引擎不可见：EEVEE 不渲（背景像素纯净）、
three.js GLTFLoader 不实例化（视图工坊 `106` 数出顶点 37,340=纯本体）、glTF 再导出会排除。
**纯文件卫生问题，零视觉影响，不算交付缺陷**；下次因其它原因重导出时可顺手在源 .blend 删掉。
它能污染的只有「按 `bpy.data.objects` 扫全量」的脚本（bbox/统计），≥100 顶点过滤器即为此设。

### 边界 / 未测

- `--obj` 已实测（芳乃 v4，OBJ 的 Y-up 由 `wm.obj_import` 自动转 Z-up，取景正确）；`--blend` 已接线未实测。
- **`--outdir` 必须绝对路径**（run.py 默认 `REPORTS/shots_{stem}` 已是绝对；手工直跑 blender 时传相对路径
  文件会落到 blender 进程 CWD 下）。
- EEVEE 引擎名按 `BLENDER_EEVEE → BLENDER_EEVEE_NEXT → BLENDER_WORKBENCH` 依次回退（5.2 直接认第一个）。
