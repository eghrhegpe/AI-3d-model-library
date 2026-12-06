# 708 · T-pose 参考图炼图成功配方（朝武芳乃·居家服，2026-12-01）

> 一句话：**T-pose 参考图炼图成功配方（芳乃私服）**：A-pose/flat colors 是打回配方（docs/502），改用 `precise T-pose` + 原画风 + 1024² 方版；侧视首版出正面偏 3/4（用户指出）→ 联网对照 Tripo 官方写法，`strict 90-degree` + `only one eye` + `feet aligned` + `input_fidelity=medium` 修好；宽袖需显式写 sleeve/torso 分离防粘连。含三条可抄提示词 + 四张验收读数
> 服役：现役
> 来源：本机实跑（ImageGen 4 张 + 像素水印核查 + 联网对照）
> 状态：12-01 建

> **更名注记（2026-12-01）**：本文记录的「居家服」后更名为「私服」。文中路径、文件名与命令为当时事实，未改写；磁盘目录与 `asset.json` 现统一为 `私服/`，检索请用新名（见 `docs/714` §六）。

> **定位（2026-12-06 补）**：本篇是 `710` 策略表的**例外分支**——只在「必须单张炼」时用（三视图某格废了要单独补、侧视要修）。
> 常规路径是 `710` S0-b「一次出三视图」，别拿本篇当全流程读。

**触发**：用户拍板「不用 A-pose，一律 T-pose」，并要求把成功提示词记入文档。
**证据链**：`docs/502`（小春 T 姿补缺件实测）v1/v2 打回、v3 成功 → 本轮照 v3 复现成功。
**本轮产物**：`千恋万花-朝武芳乃/寝衣装/参考图/views/{front,right,back,tpose,sheet}.png`。

## 一、成功提示词（原文，可直接抄）

三条共用 `size=1024x1024`、`quality=high`、`input_fidelity=high`，
全部走 ImageGen 图生图（`image1` = 输入图）；**英文直出**。

### front（`image1` = 原始立绘）

```
Hand-drawn 2D anime illustration in the exact same original art style as the reference image, precise T-pose with arms extended horizontally at shoulder height, entire figure from head to toe with fingertip to fingertip fully inside the frame with generous margins, standing straight, keep original linework, cel-shading, gradient and colors completely unchanged, 2D illustration, not rendered, not sculpted, no text, no watermark
```

### right / side — 修正版（`image1` = front，`input_fidelity=medium`）

**第一版失败**：只写 `side profile view facing left` + `input_fidelity=high` → 出**正面偏 3/4**
（双眼可见、对称荷叶领、领口蝴蝶结在正中、双脚分开），**不是侧视图**。用户当场指出。
联网对照 Tripo 官方案例（`studio.tripo3d.ai`）后修正，要点见 §二。

```
Hand-drawn 2D anime illustration in the exact same original art style as the reference image, strict 90-degree side profile view facing left, only one eye visible, nose pointing to the left, clear silhouette with no perspective distortion, precise T-pose with both arms fully extended horizontally at shoulder height, legs straight and feet aligned, visible thickness of the amber-orange cardigan and purple pleated skirt, entire figure from head to toe with fingertip to fingertip fully inside the frame with generous margins, keep original linework, cel-shading, gradient and colors completely unchanged, no front view, no three-quarter view, no both eyes, 2D illustration, not rendered, not sculpted, no text, no watermark
```

### back（`image1` = front；去五官）

```
Hand-drawn 2D anime illustration in the exact same original art style as the reference image, BACK view, precise T-pose with arms extended horizontally at shoulder height, hair only, no face, no eyes, no front details, wide bell sleeves clearly separated from the torso with a visible gap between sleeve inner edge and body side, sleeve hems fully visible and not fused into the skirt, distinct fabric boundaries at shoulder and armpit, entire figure with fingertip to fingertip fully inside the frame with generous margins, keep original linework, cel-shading, gradient and colors completely unchanged, 2D illustration, not rendered, not sculpted, no text, no watermark
```

### negative（通用 + 拼图防线）

```
lowres, worst quality, bad anatomy, bad hands, bad fingers, extra digits, extra limbs, missing limbs, mutated, cropped, out of frame, text, watermark, signature, blurry, photorealistic, 3d render, sculpted, clay, multiple views, sketch, monochrome
```

## 二、为什么是这套（与失败配方的分界）

| 项 | 失败配方（docs/502 v1/v2，本轮上一稿同款） | 成功配方（v3 + 本轮） |
|---|---|---|
| 姿势 | `A-pose with arms slightly away`（`docs/107` openagi 默认） | **`precise T-pose`** + 双臂水平 + 五指入框 |
| 画风 | `character design reference sheet` + `clean lineart with flat colors` + 浅灰底 | `Hand-drawn 2D anime illustration in the exact same original art style` + `keep original linework, cel-shading, gradient and colors completely unchanged` |
| 反诱 | 无 | `2D illustration, not rendered, not sculpted` |
| 画幅 | 竖版 502×1450 | **1024×1024 方版** + `fingertip to fingertip fully inside the frame with generous margins` |

**口径裁定**：`docs/107` 的 openagi 模板是**读码整理、未在本机实跑**（文件开头自述），
与 `docs/502` 实测 + 用户裁定冲突时，**以实测为准**。
用户原话（记在 `docs/502`）：「虽然裙子小，非 T 姿态会有大问题」。
本项目参考图一律 T-pose，不再使用 A-pose。

**侧视图额外三坑（本轮翻车 + 联网对照修正）**：

| 项 | 失败版 | 修正版 |
|---|---|---|
| Prompt | `side profile view facing left`（太弱，被正面参考压过） | `strict 90-degree side profile` + `only one eye visible` + `no perspective distortion` + `no front view, no three-quarter view, no both eyes` |
| 腿部 | 未提 | `legs straight and feet aligned`（侧面双脚应重叠，不是左右分开） |
| 厚度 | 未提 | `visible thickness of the cardigan and skirt`（`snapto3d.dev` 指南：side 要展示 garment thickness） |
| `input_fidelity` | `high`（死守正面构图） | **`medium`**（敢转视角） |
| `image1` | 原始立绘 | front.png（已 T 姿，减少姿势漂移） |

官方参考来源：`studio.tripo3d.ai` 的 side view 案例（`no perspective distortion, clear silhouette,
visible thickness`）+ `snapto3d.dev/guides/how-to-prepare-an-anime-character-reference-sheet`
（Front=五官/闭合；Side=鼻与发轮廓/衣物厚度/鞋形；Back=发尾/接缝/隐藏配件）。

**宽袖分离坑（用户提出）**：正面图在 T 姿下两侧橙黄宽袖垂成三角片贴住躯干，
袖内缘与开衫前襟/腰封糊成一片——这正是芳乃旧件「大袖孤岛 100% 绑腿」的生成侧成因。
修正写法（已加进 front/back prompt）：`wide bell sleeves clearly separated from the torso with a
visible gap between sleeve inner edge and body side` + `sleeve hems fully visible and not fused into
the skirt` + `distinct fabric boundaries at shoulder and armpit`。

## 三、本轮验收读数

| 图 | T 姿/入框 | 画风 | 视角正确性 | 水印像素核查（右下 30%×10% 区） |
|---|---|---|---|---|
| front | ✅ 双臂水平、五指完整 | ✅ 2D 立绘原样 | 正面（初版） | 0 / 31,724 |
| right（v1 废） | ✅ | ✅ | ❌ **正面偏 3/4**（双眼、对称领结、双脚分开） | 0 / 31,724 |
| right（v2 废） | ✅ | ✅ | ✅ 真侧视，但袖子贴身 | 0 / 31,724 |
| right（v3 现行） | ✅ | ✅ | ⚠️ **3/4 侧视**（单眼鼻朝左但见正面蝴蝶结/双脚分开）；**袖分离清晰**——用户裁定优先保袖分离，接受非精确 90° | 0 / 31,724 |
| back（初版废） | ✅ | ✅ | 背面无五官，但袖贴身 | 0 / 31,724 |
| back（v2 现行） | ✅ | ✅ | ✅ 纯背面无五官、袖分离、荷叶领在后颈、鞋后跟可见 | 1 / 31,724（右下角抗锯齿噪声，非水印） |

**用户裁定记录**：侧视 v2（真 90° 但袖贴身）vs v3（3/4 但袖分离）二选一时，选 **v3**——
理由：袖子粘躯干是本资产旧件的病根（大袖孤岛 100% 绑腿），比「侧视不精确」致命得多；
3/4 视角仍可见衣物厚度与袖子悬空状态，信息量反而更全。
**代价认账**：侧视槽位不是精确 90°，后续若走 `ViewType=right` 多视图接口，
别把它当精确侧视读数证据。

**水印结论**：本轮 ImageGen 六张均未打 `AI生成 WORKBUDDY` 水印，无需克隆背景覆盖。
现行 back 图右下角 1 个非白像素 `(1023,1023)=(244,247,244)` 是抗锯齿噪声，非水印。
但 `docs/502` §26 的坑仍在——**下轮仍须做右下角像素核查**，不可假设永远无水印。

## 四、落盘与登记

- 固定槽位（`docs/138` v2）：`居家服/参考图/views/{front,right,back,tpose}.png`；
  `sheet.png`（3072×1024，三视图拼图）**只作存档比对，禁止喂单图接口**（`docs/004`：拼图=三个小人）。
- `asset.json` 精确 merge `refs.outfits.居家服.views` 五个槽位；
  **当时不能用 `manifest.py --ref-view`** —— 本轮实测它会洗掉 `bind`/`files`/`rig`/`checks`
  （见本资产 `.work/asset.json.bak_before_居家服_ref` 对照）；**2026-12-01 已修**：现在该入口走
  refs-only 分支、只改 refs（修复与 `toollint/manifest-ref-safety` 闸见 `docs/181` §四⑤）。
- 语义 diff 确认只新增 refs 段，交付事实零改动；`run.py layout .` 芳乃 0 硬违规 PASS。

## 五、下一步（未拍板不动）

参考图已就绪，可喂生成端（`gen3d_drive.py --ref front.png`，`--model 3.0 --face-count 60000`，
或加多视图需先发布带 sharecode 的公网直链，见 `docs/004` §2）。
**生成网格会改拓扑 → 后续不能套旧权重，须重走绑骨链**（`docs/603`）。

锐评台账：主题域=生成侧；结论以本件为准。
