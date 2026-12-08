# 1164 视觉工具盘点：丰富，但已经过度；缺的是「看门狗」

## 1 盘面
`_rigcheck` 里渲染/视图相关脚本 **65 个**，分四层：
- 基础设施：`render_common.py`（渲染口径单源：Workbench/EEVEE、`create_ortho_cam`、像素读取）、`shot_base.py`（截图基线 accept/check）
- 出图：`mesh_render` / `pose_render` / `anim_render` / `bind_views` / `preview_*` / `legend_render` / `ref_overlay_render`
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
