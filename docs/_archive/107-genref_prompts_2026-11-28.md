# 生成侧参考图提示词（沙盒 openagi 代码实证）

> 摘要：生成侧参考图提示词模板（两口径分治：手办图 vs clean lineart）
> 服役：证据
> 来源：读码（未实跑生成）
> 状态：11-28

日期：2026-11-28　来源：读码 `D:\GameDev\sandbox\openagi\openagi-main`（**未在本机实跑生成**，只做模板整理与口径比对）

## 定位

管 S0 入口前「立绘 → 能喂 3D 的参考图」这一步的**提示词模板**，以及**两条口径的分治**。
与 `405` 的关系：`405` 的手办图口径只对**投影贴图**成立；本文补上「喂 Tripo/WorkBuddy 生成网格」该用什么，两者不要互相照抄。
与 `004` 的关系：`004` 管接口硬约束（拼图=三个小人、ViewType 白名单）；本文管「拼图里每一格该长什么样」。

## 一、两处可直接抄的模板（路径 + 行号）

### 1. `apps/chara/app.js:25-42` —— 部位图 8 张 + 全身图 3 张

代码注释原文：「部位图的目标是**喂给 Tripo 的干净参考**，不是插画再创作。」

- 部位 8 张：`head.front / head.threeq / head.side / head.back` + `body.front / body.threeq / body.side / body.back`；
  body 全部带 `cut at the neck, no head, no face`，head.back 单独限定 `hair only, no face, no body`。
- 全身 3 张：`character turnaround reference sheet` + front / side / back。
- 每条模板的公共后缀：`keep the exact hairstyle, face and colors of the reference illustration, clean lineart with flat colors, no text, no watermark`。
- 底色：`plain light gray background`（**不是纯白**）；姿势：`A-pose with arms slightly away`。

### 2. `tools/char3d-exp/generate.js:35-62` —— 正向/负向常量 + 部位词 + 视角换词

- `POS`（:35-38）：`masterpiece, best quality, anime illustration, official art, 1girl, solo, full body, standing, arms outstretched, white background, … , cel shading, clean lineart, detailed eyes`
- `NEG`（:39-41）：`lowres, worst quality, bad anatomy, bad hands, bad fingers, extra digits, extra limbs, missing limbs, mutated, cropped, out of frame, text, watermark, signature, blurry, photorealistic, 3d render, dark background, **multiple views**, sketch, monochrome`
  —— `multiple views` 这一条与 `004` 的「拼图=三个小人」互为防线。
- 5 个高度带各有部位词（:1052-1056：head / torso / hip / legs / feet），用 `ConditioningSetMask` 限定到各自掩膜再 `ConditioningCombine` 合到全局（`comfy.js:152-153`）——同一步采样里，头区只听头部的词。
- 视角必须换词（:55-59）：背面用 `back view … no face`，侧面用 `in profile, side view`；配 `NEG_FACE = NEG + ', face, eyes, nose, mouth, lips, portrait'`（:62）。

### 3. `tools/char3d-exp/complete.js:38-53` —— 补洞专用

注释原文：「洞在头发里，提示词就不要再写 portrait / face —— 那会把后脑勺或发缝**画成一张脸**。」
hair 的负向额外追加五官词，skirt 正/背各一条正词。

## 二、三条硬规则（代码注释里写着实测）

1. **CLIP 只懂英文**（`tools/comfy-image.js:486-490`）：中文提示词在 SD1.5 上等于噪声，实测「猫在窗边」→ 一张燃烧的街景。中文稿必须先译英再进 ComfyUI/SD。本文所有模板一律英文直出。
2. **负向词不得混进正向**（`tools/comfy-image.js` §9f）。
3. **图生图不改写提示词**（`tools/chat-image.js:545`）：「改写会把参考图的构图换掉」——保构图优先于润色措辞。

## 三、两条口径分治（本文最重要的一条）

| 下游用途 | 参考图标准 | 依据 |
|---|---|---|
| **投影/反投贴图（S5）** | 手办图：**去描边**、部件单色、无阴影、无杂底 | `405` 步骤 1；教程 `011` §2.2、`014` §4.2 |
| **喂 Tripo / WorkBuddy 生成网格（S0）** | **保留 `clean lineart`** + `flat colors`、浅灰底 | `apps/chara/app.js:28` 模板与注释；`generate.js:35-41` |

理由：去描边是为了投影时不让线稿被烘成纹理；生成网格反而希望边界线在（帮模型认部件分界），只需要把渐变、阴影、杂底压掉。
**所以「必须先炼手办图」不是通用口径**——按 S0/S5 分着用。反向用错的两个代价：手办图喂网格等于白送一层部件边界（**未校准**，本机没跑对照）；线稿图走投影会把描边烘成纹理（`405` 实测翻车）。

### 补：Tripo「回传生成纹理」回路传的是图，不是模型（2026-11-28 字幕+代码核对）

教程 `BV1vqyRzrEMs.md:59-75` 的自研建模软件闭环：部位**分成一个组**（网格没拆）→ 渲该部位轮廓/结构图 → 生图 →「自动生图之后自动上传 tripo 生成纹理」(:72) → 自动下载 → **按该部位 UV 生成遮罩**叠加到纹理图层系统。

- **传的是图**：纹理生成走 `apps/tripostudio/app.js:1216-1264` 的 `doGenTexture` → `js/blueprint-runtime.js:997-1026` 的 `wfTripoWebImage`，POST `/generate` 的 body 只有 `prompt` + `images`（≤3 张）+ `ratio`/`mode`，**没有模型字段**；连「以当前模型为参考」(`S.tex.fromModel`) 也是 `viewport3d.screenshot()` 截图 (:1226-1229)，不是传网格。生成结果是 `kind:'texture'` 的一张图 (:1239)，再 `applyTextureToModel` 贴回本地模型 (:1197-1214)。注意区别：`plugins/tripo/tripo-web.js:1501-1507` 那个上传入口是**生成几何**用的（收多视图/参考图，报「网页生成模型需要至少一张参考图」），不是 texture 节点。
- **四边面在这一步不适用**：四边面只在「生成几何」那步有意义（P2 才有循环边可摘，`011` §2.3）；回传纹理这步的输入是 `.png`，不是网格。所以「回传 Tripo 时是四边面吗」是个不成立的问题——没有网格上传。
- **拆件也不发生在模型上**：模型不拆，靠 UV 组 + 遮罩在**纹理空间**分部位（教程自称「不拆件实现拆件效果」）；被拆的是**输入图**——逐部位渲图 → 逐部位生图 → 逐部位上传。纹理混合落地的实现见 `js/md-texmix.js:1-20` + `tools/model-tex-blend.js:5-14`（canvas 烘成一张图挂 `mat.map`，导出 GLB 才带得上）。
- 与 `403` §1「Tripo 贴图像一坨，别让它生成贴图」**不矛盾**：那条是「整模参考图 → Tripo 整模贴图」的实战结论；这条是「逐部位生图 → Tripo 生成纹理 → UV 遮罩叠加」，两条并存，别合并成一句。
- **我们的卡点在回投，不在 Tripo**：这条回路的前提是像素对齐的逐部位图（视图工坊渲深度+轮廓，`106` 实测可用），而我们的碎 UV 岛回投 52% 塌（`106`/`404`，UV 岛数闸门见 `002` §3.1）。
- **回路的"落地"那一环（`BV1vqyRzrEMs.md:84-91`，旧稿漏记）**：「那边的 TV go（Tripo web？ASR 存疑）生成完结后，这个**纹理图就会被拉扯下来，同步到我的这个建模软件上**」——即 Tripo 出的 `kind:'texture'` 图不是终点，还要**回流到本地建模器**才闭合；头发和身体共用一张 2K 贴图，靠当前选中对象的 UV 分布自动遮罩防串。这条补上才算完整闭环：渲部位图 → 生图 → Tripo texture → **拉回建模器** → UV 遮罩叠加。
- **另有一条被 `014` 漏记的 UV 路径**：UE 拆件篇字幕 `BV1pY9oBvEyt.md:35-36,87-99` 明确「你已经有了一套 AI 生成的拓扑好的模型，可以使用**混元自动展一下 UV**」，且「拆分出这些部件之后，接下来就可以将模型**再次丢给浑元进行 UV 展开**」——即 UV 是拆件后用混元补的。这回应了 `AGENTS.md`「quad 路线零 UV 是生成管线缺环节」：教程把 UV 当成下游工具的一步，不是生成端必须自带。混元展 UV 是否与我们的 quad-remesh OBJ 兼容，未校准。

## 四、可复用模板（英文填空，直接抄）

部位图（把 `{头部}` 换成角色发型/眼睛描述，body 换成服装描述）：

```
character design reference sheet: the character's HEAD ONLY (face and hair, cut at the neck, no body), {视角: front view | three-quarter view | side profile view}, centered on plain light gray background, keep the exact hairstyle, face and colors of the reference illustration, clean lineart with flat colors, no text, no watermark
```

```
character design reference sheet: the character's BODY ONLY from the neck down (no head, no face), {视角}, {姿势: A-pose with arms slightly away}, plain light gray background, keep the exact outfit, colors and proportions of the reference illustration, clean lineart with flat colors, no text, no watermark
```

背面（必须有，且去五官）：

```
character design reference sheet: the back of the character's HEAD ONLY (hair only, no face, no body), back view, centered on plain light gray background, keep the exact hairstyle and colors of the reference illustration, clean lineart with flat colors, no text, no watermark
```

负向（通用，含拼图与照片风防线）：

```
lowres, worst quality, bad anatomy, bad hands, bad fingers, extra digits, extra limbs, missing limbs, mutated, cropped, out of frame, text, watermark, signature, blurry, photorealistic, 3d render, dark background, multiple views, sketch, monochrome
```

## 五、未校准 / 下一步

- **A-pose vs T-pose 没有对照读数**：`A-pose with arms slightly away` 只是 openagi 的默认写法。待做同机位对照：同一张立绘出 T 姿 / A 姿两张单图 → 各跑 60,000 面素模 → 比 `diagnostics/probes/obj_peek.py` 的连通块数与腋下粘连（目检 + 渲染）。预期 A 姿粘连少，但这句现在是假设，不是结论。
- **部位拆分 vs 整体单图**：chara 模块把角色拆成 8 张部位图，本项目现有资产全走「单张全身图」。拆件能否降低 `603` 台账里的发丝/手指缺件，需实跑一次才知道。
- 浅灰底（chara）与纯白底（`generate.js` POS）两种写法并存，未做同条件对比，暂按「部位图用浅灰、全身图用白」照抄。

## 六、复现命令

```powershell
# 模板原文
Select-String -Path 'D:\GameDev\sandbox\openagi\openagi-main\apps\chara\app.js' -Pattern 'PARTS|VIEWS' -Context 0,18
Select-String -Path 'D:\GameDev\sandbox\openagi\openagi-main\tools\char3d-exp\generate.js' -Pattern 'const (POS|NEG|HEAD_PROMPT|BACK_HEAD_PROMPT)' -Context 0,3
# 硬规则出处
Select-String -Path 'D:\GameDev\sandbox\openagi\openagi-main\tools\comfy-image.js' -Pattern 'CLIP 只懂英文' -Context 0,4
```
