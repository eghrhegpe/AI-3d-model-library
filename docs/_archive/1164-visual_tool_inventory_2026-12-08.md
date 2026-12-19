# 1164 视觉工具盘点：丰富，但已经过度；缺的是「看门狗」

> 一句话：`_rigcheck` 渲染/视图类 65 个工具的四层盘点（基础设施/出图/对比审计/布局规范），结论是「丰富过头、缺统一看门狗」。
> 服役：证据
> 来源：本机实测 2026-12-08（`loc_budget` 冻结 + 目录逐件读）
> 状态：12-08 建；口径已被 1165 更正、由 1166 收成一页纸

## 1 盘面
`_rigcheck` 里渲染/视图相关脚本 **65 个**，分四层：
- 基础设施：`tools/viewer/render_common.py`（渲染口径单源：Workbench/EEVEE、`create_ortho_cam`、像素读取）、`shot/shot_base.py`（截图基线 accept/check）
- 出图：`mesh_render` / `pose_render` / `anim_render` / `bind_views` / `preview_*` / `ref_overlay_render`（`legend_render` 已于同日退役）
- 对比与审计：`shot_diff` / `shot_audit` / `shot_track` / `render_registry_check`
- 布局规范：`normalize_views` / `migrate_shots_layout` / `audit_shots_layout`

所以「丰富」是事实，但结论是：**丰富过头了**。

## 2 自评三问
| 问 | 答 |
|---|---|
| 靠谱吗 | 一半。数学（朝向/取景尺寸）有单测，坐得住；但「这张图是不是空的、主体有没有被裁边」没人守，只能靠人眼。1163 那次相机对空出图就是活例：面数账全绿、图是纯背景。 |
| 有用吗 | 有。取景是真的痛点（一个月内两次同一根因：局部坐标当世界坐标）。但不该以「第四套取景」的方式加进来。 |
| 丰富吗 | 65 个脚本，且取景逻辑存在 **3 套**（mesh_render 角点法 ×1.08 按 aspect、shot_turnaround inplane×1.15、shot_util 最长轴×1.06），相机创建有 2 处。这正是 render_common 当初要消灭的分叉。 |

## 3 本轮收敛
1. `shot_util.ortho_setup` 不再自己 new 相机，改为调用 `render_common.create_ortho_cam`，只补 `ortho_scale`——
   新增能力不放新口径，放薄封装。
2. 新增三件守门（真缺的那一环）：
   - `read_png(path)`：Blender 内读 PNG 为 float（Blender 无 PIL）；
   - `coverage(arr, bg=None)`：前景覆盖率，`bg=None` 时取**画面外圈中位色**，不依赖色彩管理，改 view transform 也不会误判；
   - `assert_not_blank(arr, min_cover=0.02)`：低于 2% 直接抛「疑似空图」。
3. 实证（同一资产、同一相机，只改朝向）：
   - 正常取景：覆盖 **28.3%** → 通过；
   - 相机指向 z=6（模型在 0..1，视野完全在模型上方）：覆盖 **0.000%** → 抛错 `疑似空图：前景覆盖 0.000% < 2.0%`。

测试从 5 条加到 7 条（新增空图必拦、前景图必过）。

## 4 还缺的（按优先级）
1. **裁边检测**：主体是否贴边被切（覆盖够但有物体出框）。判据可用「前景像素贴到画面边缘的占比」；
2. **五视图一条命令**：现在批量出图散在各脚本，新资产仍要手写循环；
3. **截图 manifest**：哪张图用什么口径（相机/光照/档位）出的没有统一登记，`shot_base` 只管基线，不管出图口径；
4. **三套取景合并**：用途确实不同（非方形渲染 / 转台三联 / 站立体单图），但可以抽成「view_target」抽象，各脚本传策略而不各自算。

## 5 结论
视觉工具不缺数量，缺的是**出图后的自动判据**。这轮把「空图」这一格补上了，
剩下三格（裁边、批量、manifest）继续按「先加断言、再谈抽象」的顺序补。

## 6 补第二格：裁边检测（assert_framed）

空图守门只答「有没有东西」，不答「东西画全了没有」。加 `foreground_mask / framed / assert_framed`：

- `foreground_mask(arr)`：同一套「外圈中位色」判前景，返回布尔图；
- `framed(arr)`：给外接框 `x0..x1 / y0..y1`、`touch` 列表（距边 ≤2px 即算触边）、`fill`；
- `assert_framed(arr)`：先判空图，再判触边，两条错因分开报。

真机实证（私服合并体、同一相机，只改 `ortho_scale`）：

| 取景 | 外接框 | touch | 结果 |
|---|---|---|---|
| 正常 ×1.06 | x 3..196 / 200，y 9..271 / 280 | `[]` | PASS，fill 27.3% |
| 故意 ×0.72 | x 0..199，y 0..279 | left/right/top/bottom | 抛 `疑似裁边：主体触及 left/right/top/bottom 边` |

证据图 `_rigcheck/.work/trials/fanai_face_fixture/shot_util_crop_guard.png`。

## 7 事故：测试文件从来没有被执行过（假绿）

补测试时顺手核对 runner，发现 `run.py` 对 `test_*.py` 是**直接执行取 rc**，而
`tests/test_shot_util.py` / `tests/test_hair_cut.py` 两个文件都**没有 `__main__` 收集器**——
`python3 test_xxx.py` 导入即退出，rc 恒 0，结果永远是「✓」。

也就是说：1163 里「7 条测试全通过」这条记录，当时并没有真的跑过断言，只是空转 rc=0。
这次补上收集器后重跑，两条文件真绿（`test_shot_util` 9/9、`test_hair_cut` 7/7，rc=0），
所以**结论没错，但过程证据是假的**——必须记下来，因为它和「面集为权威」是同一类问题：
口径写在注释里、执行入口却是空的。

修法（已落地）：两个文件尾部统一加收集器，逐个函数跑、失败打 traceback、`sys.exit(1 if bad)`。
新增断言：空图判空、居中方块无 touch、贴边方块必须报裁边、纯背景必须报空图不误报裁边。

## 8 第三格：把守门接进出图出口（render_common.render_to）

前面 `assert_framed` 只是库函数，出图路径 41 处仍各自 `bpy.ops.render.render(write_still=True)`，
等于判据悬空。本轮加唯一出口：

```python
render_common.render_to(scene, path, guard=None, min_fill=0.02)
```

- 写图后立刻 `read_png → assert_framed`，空图/裁边直接抛；
- **默认守卫条件**：`not scene.render.film_transparent` 且未设 `SKIP_SHOT_GUARD=1`。
  透明背景的分通道渲染（bind_views 的 body/bone 两遍）自动跳过——它对 alpha 图判前景会全中；
- **`guard=False` 是特写的合法逃生口**：局部放大、贴图对照这类故意裁边的图必须显式关掉，
  否则被拦。这不是误报，是「默认可交付图必须是整身构图」的设计取舍。

已接三处（覆盖主要交付出图）：
| 文件 | 位置 | 说明 |
|---|---|---|
| mesh/mesh_render.py | 视图出图 | 三视图/灰模批量 |
| shot/shot_turnaround.py | 每向出图 | 与原 front 自检共存 |
| bind/bind_views.py | 最终合成图 | 透明分通道两遍不动，只守合成后的成品 |

真实回归：`mesh_render --in fanai_all.obj --views front,right` 两图正常写出、未被误拦。

同时修 `read_png` 的内存泄漏：原来每次 `bpy.data.images.load` 都不删，批量守门会在
`bpy.data` 里堆 `.001/.002` 副本；现在读完即 `images.remove`。

剩余 38 处出图点未接，按「先主线、后外围」梯次推进；不建议一次全换——
`b1probe/` 等实验脚本的背景/构图可能本来就特殊，需要逐个看再决定 guard 取值。

## 9 第四步：接两张「成品图」脚本，一次抓到三个旧缺陷

接 `archive/dead_tools/2026-12-08/asset_facing_sheets.py`（朝向四联，进归档）与 `ref/ref_overlay_render.py`（轮廓蒙版，透明背景）到
`render_to`。守门一开，`asset_facing_sheets` 连续三次抛错，每个都是真缺陷：

| # | 报错 | 根因 | 修法 |
|---|---|---|---|
| 1 | `疑似裁边 x 0..103 / 420, y 0..137` | 相机对准**头部顶点均值**（`z > zmin+0.6H`），画幅却按全身取 | 相机中心改整件 bbox 中心 |
| 2 | 仍 `x 0..108 / 420`（略好但没解决） | `mesh.vertices.co` 是**局部坐标**，glTF 导入带旋转缩放，直接当世界用 → 整体错位 | `co @ matrix_world[:3,:3].T + translation` |
| 3 | 不出四联图（只 4 张单图） | 拼图段 `from PIL import Image`，Blender 内无 PIL → **静默失败**（异常在脚本末尾，没人看 rc） | 改 `shot_util.read_png` + numpy 拼接 + `bpy.data.images` 保存 |

修完全绿：四向单帧过守门、`sheet_probe.png` 正常生成（主体完整居中，横向双臂不触边）。
证据 `_rigcheck/.work/trials/fanai_face_fixture/facing_sheet_guarded.png`。

顺带修的两处口径：
- 取景尺寸 `(zmax-zmin)*1.05` → `frame_span(max(dx,dy), h, 1.0, mult=1.05)`，这是第 4 份手写取景，已收口；
- `ref_overlay_render` 的渲染改走 `render_to`——它 `film_transparent=True`，守门自动跳过，
  只统一出口，保留其原有 alpha 覆盖率自检。

**这一轮的教训值得记**：守门不是「锦上添花的断言」，接上它之后暴露的三条全是**静默错**——
构图偏、坐标错系、拼图没生成但 rc 绿。三条都属于「图能出、账能平、就是不对」那一类，
和 1163 相机对空是同一个家族。
