# 709 · 立绘→三视图→单图 生图全过程策略表（2026-12-01）

> 一句话：**立绘→三视图→单图 全过程策略表**：一张表定死 S0-a~f 六步（立绘合规→**一次出三视图**（指令依从性高于逐张炼）→按全白间隙裁图+pad 1024²→**分区核读新规则**（上半身看姿势/袖分离、下半身看裙袜鞋，两段都过才可用）→水印核查→精确 merge 登记）；含可直接抄的三视图提示词 + 三条配套红线（T 姿/侧视/manifest 洗交付）
> 服役：现役
> 来源：本机实跑（芳乃私服全流程 + 与逐张链式 6 张对照）
> 状态：12-01 建

> **更名注记（2026-12-01）**：本文记录的「居家服」后更名为「私服」。文中路径、文件名与命令为当时事实，未改写；磁盘目录与 `asset.json` 现统一为 `私服/`，检索请用新名（见 `docs/714` §六）。

**触发**：用户指出「以往先生成三视图，AI 指令依从性更高」+「缺一条裁图后分上下半身核读规则」，
并要求把已跑通的全过程做成**策略表**（不是流水账）。
**实证**：`千恋万花-朝武芳乃/寝衣装` 全流程实跑；三视图一次出图 = 三格全对，
对比此前逐张链式炼 6 张才凑齐且侧视翻车两次（`docs/708`）。

## 一、全过程策略表（一图流，照表执行）

| 步 | 做什么 | 工具/命令 | 关键策略（本轮实证） | 卡点/判据 |
|---|---|---|---|---|
| **S0-a 立绘合规** | 原图归档到 `原始立绘/`，不直喂 | PIL 转 PNG | 原立绘姿势（双手交叠）不能进生成端 | 源文件留档，502×1450 可；姿势错必炼 |
| **S0-b 一次出三视图** | **一张图里同时画 front/side/back** | ImageGen 图生图，`image1`=立绘，`size=1536x1024`，`input_fidelity=high` | **三视图拼图指令依从性高于逐张炼**：三格同角色/同服装/同大小，视角不会漂移；提示词写 `LEFT third = front, CENTER third = strict 90-degree side profile, RIGHT third = back` | 三格必须同角色同大小、彼此不重叠；见 §二完整提示词 |
| **S0-c 裁单图** | 找全白间隙列 → 三等分裁 → pad 方版 | PIL：列非白像素计数找低谷 → `crop` → pad 1024² 白底；或 `blender -b -P _rigcheck/legacy/crop_turnaround.py -- --sheet ... --split x1,x2` | 本轮切分点 x=591/964（间隙 562–620、930–998）；**别手猜三等分**，按实际间隙切 | 裁完每格仍完整、不切到手指/脚 |
| **S0-d 分区核读** ⭐**新规则** | 每张裁图分**上半身/下半身**两段核 | 人工/ViewImage，按 §三检查表逐项打勾 | 上半身看姿势与部件分离，下半身看裙/袜/鞋完整；**两段都过才算这张图可用** | 任一段 FAIL → 回 S0-b 重出整张拼图（不要只补一张，会丢同源性） |
| **S0-e 水印核查** | 每张右下角像素判定 | PIL：`crop((w*.7,h*.9,w,h))` 数非白像素 | 0 = 干净；个位数边缘像素 = 抗锯齿噪声（`docs/708` 有例） | 有 `AI生成 WORKBUDDY` 文字 = 克隆背景覆盖后再用（`docs/502` §26） |
| **S0-f 落盘登记** | 固定槽位 + refs 登记 | 拷入 `views/{front,right,back,tpose}.png`；`sheet.png` 存原始拼图；**精确 merge** `refs.outfits.<服装>.views` | **不能用 `manifest.py --ref-view`**——实测洗 `bind`/`files`/`rig`/`checks`（§四） | 语义 diff 只多 refs 段；`run.py layout .` 0 硬违规 |

## 二、S0-b 三视图提示词（可直接抄，英文）

```
Hand-drawn 2D anime illustration in the exact same original art style as the reference image, a clean 3-view character turnaround sheet arranged side by side in one horizontal image: LEFT third = precise front view, CENTER third = strict 90-degree side profile view facing left with only one eye visible and nose pointing left, RIGHT third = back view with hair only and no face. All three views show the SAME character in identical precise T-pose with arms extended horizontally at shoulder height, five fingers clearly visible and fully inside frame, feet aligned, wide bell sleeves clearly separated from the torso with a visible gap between sleeve inner edge and body side, sleeve hems fully visible and not fused into the skirt, distinct fabric boundaries at shoulder and armpit. {角色外观：发型/发色/瞳色/服装各部件}. Flat neutral white background, no perspective distortion, all three figures exactly the same size and vertically aligned at head, shoulder, waist, knee and sole, clear empty gap between the three figures, no overlap, keep original linework, cel-shading, gradient and colors completely unchanged, 2D illustration, not rendered, not sculpted, no text, no watermark, no labels
```

要点：`precise T-pose`（非 A-pose，`docs/502`）+ 三格同人同服装 + 袖分离显式约束 + 原画风保留。
**别写** `for 3D modeling` / `reference sheet` / `flat colors`（会把立绘洗成纯色块/3D 质感）。

## 三、S0-d 分区核读检查表（本次新增规则）

| 分区 | 检查项 | 判据 |
|---|---|---|
| **上半身** | 姿势 | T 姿双臂水平、五指清晰入框、无裁切 |
| | 袖分离 | 宽袖内缘与躯干有**可见间隙**、袖摆完整、不与裙/腰封糊在一起、肩腋分界清楚 |
| | 头部/面部 | 正面五官发型正确；侧视单眼鼻朝一侧、无正面元素；背面无五官、发带/马尾镜像一致 |
| | 领口/肩 | 内搭/罩衫/荷叶领层数正确，无缺失 |
| **下半身** | 裙装 | 百褶/腰封/垂布完整，褶皱清晰，左右对称 |
| | 袜/鞋 | 颜色款式正确，双足入框无裁切；侧视双脚重叠/对齐；背面见鞋后跟 |
| | 连贯性 | 上下半身无断裂、无左右不对称、无部件缺失 |

**为什么分两段**：整图一眼扫过容易漏——本轮侧视的「袖贴身」和「正面偏 3/4」就是分区核读才暴露的。
分区后每项独立打勾，漂移无处藏。

## 四、三条已验证的坑（策略表配套红线）

1. **姿势**：A-pose / openagi 默认写法在本仓不成立（`docs/502` v1/v2 打回），一律 T 姿。
2. **侧视**：逐张炼时只写 `side profile view facing left` + `input_fidelity=high` → 出正面偏 3/4；
   三视图拼图一次出图则无此病（本轮实证）。若必须单炼侧视，用 `docs/708` 修正配方 + `input_fidelity=medium`。
3. **登记**：`manifest.py --ref-view` 洗交付事实，改精确 merge（本轮 `.work/asset.json.bak_before_居家服_ref` 有对照）。

## 五、本轮最终状态

`千恋万花-朝武芳乃/寝衣装/参考图/views/{front,right,back,tpose}.png` =
三视图拼图裁出的同源单图（1024²，袖分离，分区核读全过，无水印）；
`sheet.png` = 原始三视图拼图（1536×1024）。
`asset.json.refs.outfits.居家服` 六槽全 EXIST，`bind=ok`，`run.py layout .` PASS。

下一步（未拍板不动）：喂生成端 `gen3d_drive.py --ref front.png`（约 40 credits），
拓扑会变 → 后续必须重走绑骨链（`docs/603`）。
