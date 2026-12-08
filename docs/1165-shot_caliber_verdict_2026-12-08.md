# 1165 出图口径先弄懂：仓库其实已经有两层单源，我加的是第三层

## 1 弄懂之前我以为的
1164 里我写「取景 3–4 套、相机创建 2 处」，把 `shotlib.py` 当成了普通脚本之一
（它的文件名在 65 个里，但我只按 `render/shot/view` 读了 `render_common`，没展开它）。

## 2 实际分层（读代码后）
```
pixlib.py          像素基础：bbox / components（连通块唯一实现）
  └ shotlib.py     Blender 出图底座（自称唯一实现，被 11 个脚本 import）：
                    clear_basis / setup_workbench / ortho / frame_span / fix /
                    place / shot_mask / edge_touch / geom_diff / overlay_diff
  └ render_common  外观与引擎单源：Workbench/EEVEE 预设、世界、材质、create_ortho_cam
shot_util.py       我 12-08 新建的「资产整身出图」——严格说是第三层
```
结论：**不是我原来判断的「3 套取景各自为政」**，而是仓库已经有两套明确的单源，
职责本来就该分开：`render_common` = 长什么样（引擎/材质/光/相机对象），
`shotlib` = 怎么摆怎么框（取景/剪影/差分）。我的 `shot_util` 只有做薄封装才合法。

## 3 两个硬冲突（实测，不是印象）

### 3.1 取景公式：宽件竖幅会裁，差别 15%
同一包围盒（宽 1.4、高 1.0）、竖幅 aspect 0.8、margin 1.06：

| 实现 | ortho_scale | 横向可见宽 | 结论 |
|---|---|---|---|
| `shot_util.ortho_scale`（最长轴 × margin） | 1.484 | 1.187 | **裁掉 0.213 m（15%）** |
| `shotlib.frame_span`（`max(dz, dx/aspect)` × mult） | 1.855 | 1.484 | 不裁 |

这正是 shotlib docstring 的「坑 6（2026-12-07）」：竖幅里按宽度×aspect 算会裁宽，
宽件要 **除** aspect 而不是乘。我用「最长轴」恰好绕过了这条教训的一半——站立体不裁，
宽件必裁。已把它钉成测试 `test_wide_body_crop_pinned`（10/10 通过），
并写明「改公式时这条断言必须翻转，否则等于没修」。

### 3.2 触边判据：两套定义
- `shotlib.edge_touch(mask)`：alpha 剪影，**贴边 1px** 即算，返回像素数，服务于 IoU 回归；
- `shot_util.framed()`：RGB 与背景差，**距边 ≤2px** 算触边，给四边明细，服务于出图守门。
用途不同（剪影回归 vs 交付图体检），但「贴边」这个词在两处含义不一致，必须写明。

## 4 裁决（建议，未全部落地）
| 能力 | 唯一实现 | shot_util 应当 |
|---|---|---|
| 相机对象创建 | `render_common.create_ortho_cam` | 已委托 ✓ |
| 取景尺寸 | `shotlib.frame_span` | **待改**：ortho_scale 改为委托 |
| 触边 | `shotlib.edge_touch`（剪影）/ `framed`（RGB） | 各自注明服务对象，不互相替代 |
| 像素 bbox / 连通块 | `pixlib` | 不碰 ✓ |
| 剪影测试 | `shotlib.frame_span` + frame_span | 不碰 ✓ |

## 5 未决（下一轮之前必须先答）
1. `aspect` 从哪取：`scene.render.resolution_x/y` 在调用点是否稳定（有的脚本先设分辨率后设相机）；
2. `height_axis` 对横躺资产（转台/躺姿）应否仍取最长轴——现在会拿"长度"当身高，整身图会挤成一条；
3. `.frame_span` mult 默认 1.35 与我的 margin 1.06 语义差 27%，是「构图余量」还是「安全边」，需要一次定口径；
4. 那 38 处未接的出图点里，`b1probe/render.py`、`eyediag.py`、`limb_probe.py` 是**特写诊断图**，
   默认守门会误拦——它们应当 `guard=False` 或走另一套「诊断图不判」的标记，不该硬接。

## 6 本轮做了什么
- 读清 `shotlib` 与 `render_common` 的真实分工，纠正 1164「3 套取景」的说法；
- 把宽件裁边这个缺陷**实测 + 钉成测试**，不急着改公式（改它要动 5 处调用与 2 条旧断言）；
- 不在 shot_util 上继续堆能力。

## 7 下一步梯次（建议顺序）
1. `shot_util.ortho_scale` 委托 `shotlib.frame_span`（含 aspect 参数）→ 翻转那条钉住测试；
2. 出图守门接入时按「交付图守、诊断图不守」分白名单，而不是全局一刀切；
3. `shot_base.accept` 前先跑 `assert_framed`——**空图/裁边图绝不能进基线**，
   否则基线本身被污染，后续 check 永远在比"空的漂移"。
