# 1167 出图点名单：该接、不该接、以及一个杠杆

> 一句话：34 处 `bpy.ops.render.render(write_still=True)` 的接线判定——只有 5 处该接守门（已接完），其余 26 个文件不判。
> 服役：证据
> 来源：本机实测 2026-12-08（逐处读码 + 三类判据）
> 状态：12-08 建

> 用途：决定剩下 34 处 `bpy.ops.render.render(write_still=True)` 要不要接守门。
> 结论先行：**只有 5 处该接（已接完），另加 1 个杠杆点覆盖剪影链，其余 26 个文件不判**。

## 1 判定标准（三条，按顺序问）
1. **进不进归档？** 出图是给人看/归档的成品，还是现场诊断用的临时图？
2. **单帧还是序列？** 序列（动画/转台）逐帧读图不现实，只能抽样。
3. **透明还是实底？** 透明（剪影/蒙版/ARP 三视图）不能判「裁边」，只能判「空帧」。

## 2 该接的（已接完）
| 文件 | 为什么 |
|---|---|
| `mesh/mesh_render.py` | 灰模批量三视图，进归档 |
| `shot/shot_turnaround.py` | 转台单帧三视图，进归档 |
| `bind/bind_views.py`（成品合成帧） | 绑定联审主图；透明两遍分通道不动 |
| `archive/dead_tools/2026-12-08/asset_facing_sheets.py` | 朝向四联，进归档（本轮改完三处缺陷） |
| `ref/ref_overlay_render.py` | 轮廓蒙版，透明 → 自动跳过，只统一出口 |

## 3 杠杆点（本轮新增）：`shotlib.render()` 空帧自检
`shotlib.render(scene, fp)` 是 `bind_views / papers/part_sweep / pose_shot / papers/silhouette_regress`
等 **10+ 脚本**的公共出口。加一条：**alpha 全 0 就抛「空白出图」**。

- 只判「有没有东西」，不判构图——剪影链主体贴边是合法的；
- 实测：透明场景有相机无物体 → 抛；加入一个 cube → 不抛；
- 代价：每帧多读一次 PNG（~20ms），可接受。

这一条的覆盖面远大于逐个改脚本，而且对「藏件藏过头导致空白」这类历史坑直接有效。

## 4 不该接的（26 个文件，按理由分组）
**诊断/特写（构图故意局部，接了必误拦）**
`b1probe/render.py`、`eyediag.py`、`diagnostics/probes/limb_probe.py`、`leak_preview.py`、`head/head_hair_fit.py`、
`weight/weight_probe.py`、`tools/geometry/obj_facing.py`、`tools/viewer/inspect_koharu.py`（写死资产的一次性体检）

**分组/并排/拼图（单帧不是最终构图）**
`group_color.py`、`part/part_color.py`、`papers/part_sweep.py`、`papers/pose_proof.py`、
`pose/pose_shot.py`、`pose/pose_sweep.py`、`preview/preview_parts.py`、`view/view_compare.py`

**透明（自动跳过，无需改）**
`tools/viewer/apply_align_card.py`、`bone/bone_inside.py`、`smart_fingers.py`、`tools/viewer/smart_render.py`（ARP 三视图，透明是给 Tripo 的刚需）

**序列（逐帧不可判，建议首/中/尾抽样，本轮不做）**
`anim/anim_render.py`、`tools/viewer/turntable_render.py`、`legacy/expr_render.py`（古董，本资产不适用）

**公共件（无独立出图语义）**
`tools/viewer/render_common.py`、`shot_util.py`、`tools/viewer/shotlib.py`（其内部出图已带自检）、`riglib.py`、`_bpy_piece.py`

## 5 为什么停在这里
不是懒。判据的适用域是「整身、单帧、实底、进归档」这一个交集；
超出交集硬接，只会制造「模型没问题但图被判红」的噪声，久了所有人都会加 `SKIP_SHOT_GUARD=1`，
守门等于废掉。**宁可不接，也不要接出一个大家都想关的闸。**

## 6 账
- 出图点总数 41 处 / 31 个文件；
- 已接完整守门 5 处（4 个成品脚本 + 1 处合成帧）；
- 透明自动跳过 3 处（bind_views 分通道 ×2、ref_overlay ×1 语义重叠）；
- 新增杠杆 1 处（`shotlib.render`），覆盖 10+ 脚本的空帧风险；
- 剩余 26 文件不判，理由见 §4。

## 7 补充落地：序列抽帧守门（§4「序列组」从「不做」变「已做」）

`shot_util.assert_sequence_samples(paths, min_cover=0.005, reader=None)`：
- 自适应判空：有明显透明区 → 看 alpha 覆盖；实底 → 看与背景差（`blank_cover`）；
- 只判「有没有东西」，**不判构图**——绕圈、摆姿、侧身贴边都合法；
- `reader` 可注入，测试用 PIL，Blender 内默认 `read_png`。

接入：
- `tools/viewer/turntable_render.py`：绕圈渲染后抽 `f0001 / f(n/2) / f(n)`；
- `anim/anim_render.py`：PNG 分支（指定帧集或 `animation=True`）渲染后抽首/中/尾。

实测（stageB_a2 转台 6 帧、770×770、EEVEE）：
`f0001` 覆盖 7.3%、`f0003` 6.6%、`f0006` 13.8% → 全部通过。
证据 `_rigcheck/.work/trials/fanai_face_fixture/unicorn_turntable_guarded.png`（同时是 A′ 最终形态的整身验收图）。

测试：`tests/test_shot_util.py` 14/14（新增「透明空帧必拦」「实底空帧也拦」两条）。

注意：单帧渲染 45s/帧，8 帧就会超 4 分钟——序列守门只看首/中/尾，**不要**改成逐帧，
否则守门本身把渲染时间翻倍。
