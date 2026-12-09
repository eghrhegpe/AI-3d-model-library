# 1195 · 实际情况：帧已有 12/12，钩子挂在 shots 而不是 deliver（2026-12-08）

> 状态：`run.py shots` 渲染完顺手写 `<stem>_clay.json`；已回填 12 份；2026-12-08 落档（头部 2026-12-08 补）
> 一句话：去查了一眼现场——12 件交付 GLB 的**四视图帧全都在**（`reports/shots/<stem>/` 的 front/left/right/back，标准灰模），所以白模读数今天就能全量回填，不用等渲染。真正没有帧的是 deliver 那条链（它只有 GLB），因此钩子挂在 `run.py shots`。
> 服役：现役
> 来源：用户「看看实际情况吧」

## 一、现场：帧覆盖 12/12

一开始按 `shots_<stem>` 猜路径，判定「零覆盖」——错的。实际目录是 `reports/shots/<stem>/`，每件都有：

```
<stem>_front.png / _left.png / _right.png / _back.png / _grid.png
pose_sidecar.json / shot_manifest.json / manifest.json / contact_sheet.png
```

12 个目录与 12 件交付 GLB 一一对应，无一缺帧。都是灰模（正面灰度均值 146.8–155.8，过曝 0%），正是白模读数要的输入。

## 二、回填读数（12 件，正面）

| 资产 | 画高% | 透光洞 | 洞面积% | 连通块 | 灰度 | 细节能量 |
|---|---|---|---|---|---|---|
| congyu_jindoufu_v4 | 86.9 | 34 | 2.05 | 126 | 149.8 | 8.14 |
| congyu_school_v4 | 86.9 | 22 | 1.40 | 52 | 149.4 | 10.26 |
| congyu_sym_animated | 86.8 | 28 | 0.88 | 28 | 146.8 | 10.62 |
| fangnai_sym_animated | 86.9 | 13 | 0.32 | 7 | 150.5 | 9.11 |
| koharu_tripo_refit_final_anim | 86.9 | 13 | 0.87 | 31 | 153.4 | 11.28 |
| lian_tri_atlas_animated | 87.0 | 17 | 0.85 | 12 | 152.3 | 9.56 |
| luhua_sym_animated | 86.9 | 13 | 0.54 | 29 | 151.7 | 9.52 |
| matsuri_casual_tripo | 87.0 | 7 | 0.44 | 4 | 155.8 | 8.04 |
| matsuri_ninja_v4_rigged | 87.0 | 6 | 1.23 | 55 | 148.8 | 8.29 |
| matsuri_tripo_animated | 86.9 | 14 | 0.35 | 9 | 151.3 | 9.65 |
| 芳乃-居家服-v4-4k | 86.9 | 26 | 1.21 | 61 | 150.6 | 8.66 |
| 芳乃-私服-v4-4k | 87.0 | 14 | 0.64 | 19 | 154.5 | 8.10 |

分布：洞 6–34、面积 0.32–2.05%、连通块 4–126、细节能量 8.0–11.3。画高全部 86.8–87.0（再次确认取景口径没漂）。灰度全部落在中灰带、无过曝——白模渲染本身是合格的。

## 三、钩子放哪：shots，不是 deliver

- `run.py shots` 是唯一产出四视图的命令，帧落 `<outdir>/<stem>_*.png`。钩子放在渲染成功、打印文件清单之后：读 `front/left/right/back`，写 `<stem>_clay.json`，打一行 `CLAY 画高 86.9%｜透光洞 14（0.35%）｜连通块 9｜灰度 151.3`；读数失败打 `CLAY_SKIP`，不挡渲染。
- deliver 那条链只有 GLB、没有帧，要接必须在 deliver 内调渲染（~~本机无 Blender~~ 12-09 更正：本机有 5.2.5，见 docs/1196），不划算也不符合「deliver 只记账」的定位。
- ~~**端到端未实测**：本机无 Blender，`run.py shots` 跑不起来~~ → **12-09 已实测**：`shots --fast` 13.1s、四视图 + selfcheck PASS + `CLAY 画高 87.0%｜洞 14（0.64%）｜块 19｜灰度 154.5`，与本文离线回填一致（docs/1196）。

## 四、回填产物

12 份 `<stem>_clay.json` 已写进各自 shots 目录（`reports/` 被 gitignore，属本机读数，不进仓；重跑 shots 会自动重建）。

## 五、阈值策略（有了 12 个样本之后）

- 洞面积 ≥1.5%：4/12（jindoufu 2.05、school 1.40 临界、ninja 1.23、居家服 1.21）——可做**警告线**，不作判负。
- 洞数本身不设阈值：2 个大洞和 34 个小洞的严重性不同，以面积比为准。
- 连通块继续 aux：它与洞数相关（jindoufu 126 块 / 34 洞为最），但不做换算。
