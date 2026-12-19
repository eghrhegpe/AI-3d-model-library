# 1165 出图口径先弄懂：仓库其实已经有两层单源，我加的是第三层

> 一句话：更正 1164 的工具盘点——出图口径原本已有 `render_common` 与 `shotlib` 两层单源，第三层是重复建设。
> 服役：证据
> 来源：本机实测 2026-12-08（逐文件读码 + 引用图）
> 状态：12-08 建；结论已被 1167 的点名单采用

## 1 弄懂之前我以为的
1164 里我写「取景 3–4 套、相机创建 2 处」，把 `tools/viewer/shotlib.py` 当成了普通脚本之一
（它的文件名在 65 个里，但我只按 `render/shot/view` 读了 `render_common`，没展开它）。

## 2 实际分层（读代码后）
```
tools/part/pixlib.py          像素基础：bbox / components（连通块唯一实现）
  └ tools/viewer/shotlib.py     Blender 出图底座（自称唯一实现，被 11 个脚本 import）：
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
4. 那 38 处未接的出图点里，`b1probe/render.py`、`eyediag.py`、`diagnostics/probes/limb_probe.py` 是**特写诊断图**，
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

## 8 落地：取景公式已迁到 frame_span（含真机验证）

`shot_util.ortho_scale(lo, hi, margin=1.06, aspect=None)` 不再用「最长轴 × margin」，
改为委托 `shotlib.frame_span`：

```
竖向跨度 = margin × max(高度轴, 最大横向轴 / aspect)
aspect  = scene.render.resolution_x / resolution_y（ortho_setup 自动传入）
```

**真机验证**（宽件 3.0 × 0.3 × 1.0，竖幅 200×250，aspect 0.8）：

| 口径 | ortho_scale | 横向可见 | 结果 |
|---|---|---|---|
| 旧（最长轴 3.0×1.06） | 3.18 | 2.54 < 3.0 | 裁边 |
| 新（max(1.0, 3.0/0.8)=3.75×1.06） | **3.975** | 3.18 ≥ 3.0 | 通过 |

实测外接框 `x 6..193 / 200`、`touch=[]`、fill 23.3%、横向占画面 94%。

## 9 三个未决问题的答案

1. **aspect 从哪来**：`ortho_setup` 里直接读 `scene.render.resolution_x / resolution_y`。
   前提是调用方**先设分辨率、后建相机**——本仓现有脚本都是这个顺序，但这是隐式约定，
   写进 docstring：改分辨率的脚本必须在 ortho_setup 之前设好。
2. **横躺资产**：**不引入 axis 参数**。公式按 `max(高度, 横向/aspect)` 撑开后，任何朝向都不会裁；
   横躺件真正的问题是留白——竖向可见 3.975 而模型只高 1.0（占 1/4）。正解是**换宽画幅**
   （aspect 2.0 时竖向可见 1.59，占 63%），而不是改高度轴。已钉成
   `test_横躺资产靠画幅而不是靠轴参数`。
3. **mult 1.35 vs margin 1.06**：语义不同，不能互相代替。
   - `frame_span` 的 1.35 是**构图余量**：剪影回归不希望主体贴边，IoU 才有判别力；
   - `shot_util` 的 1.06 是**安全边**：交付图希望主体尽量占满，只留 6% 防像素级触边。
   调用 `frame_span` 时显式传 `mult=margin`，两个默认值不得混用。

## 10 测试状态
`tests/test_shot_util.py` 11/11 通过（rc=0）：
旧缺陷测试已**翻转**为 `test_wide_body_no_crop`（横向可见必须 ≥ 1.4），
新增横躺画幅断言。剩下未答的只有 `edge_touch`（1px 剪影）与 `framed`（2px RGB）的口径差，
这个不影响取景，留到接 `shot_base.accept` 时一起定。

## 11 触边两口径的裁决 + 基线守门落地

### 11.1 edge_touch vs framed：不合并，但可换算
| | `shotlib.edge_touch(mask)` | `shot_util.framed(rgb, margin_px)` |
|---|---|---|
| 服务对象 | 剪影 IoU 回归（贴边 1px 就让 IoU 假低，必须严厉） | 交付图体检（要容抗锯齿，默认 2px） |
| 输入 | alpha 二值 mask | RGB 与背景差 |
| 输出 | 贴边像素数 | 外接框 + 四边明细 + fill |

裁定：**保留两套**（输入与用途都不同），但加换算约束并用测试钉住：
`edge_touch(mask) > 0` ⇔ `framed(rgb, margin_px=1)` 报触边。
`test_触边口径与edge_touch可换算` 用「贴顶 / 居中」两例双向验证，12/12 通过。

### 11.2 空图/裁边图不得进基线（accept 守门）
`shot_base.accept` 新增 `guard=True`：冻结前逐帧跑 `frame_health`（PIL 读 RGB → `framed`）。

- 未过 → `{"error": "frame_unhealthy", "bad": [...]}`，**先拒绝、不写半份基线**；
- CLI 新增 `--no-guard`（默认开）；
- 文件名白名单 `detail/close/crop/probe/zoom` 自动跳过（它们是故意裁边的诊断图）。

顺序：`selfcheck（N 视图） → guard（帧健康） → 冻指纹`。

### 11.3 三个真实目录实测（这样才知道会不会误拦）
| 目录 | 帧数 | 结果 |
|---|---|---|
| `reports/shots/bound_c1_1px`（整身绑定对照） | 3 | 全部通过，**不误拦** |
| `reports/shots/limb_私服2`（局部热力图） | 10 | 拦 8 帧（`skirt_..._heat_front/side` 触及 top） |
| `reports/shots/group_color_私服`（拼图/UV pack） | 26 | 拦 7 帧（四边全触） |

这两类诊断/拼图目录**当前都没有基线**，所以不构成污染；但说明：
**文件名白名单不可靠**（`skirt_私服2_heat_front.png` 不含 detail 也照样被拦），
目录级 `--no-guard` 才是主手段，文件名白名单只算顺手便利。

### 11.4 测试
- `tests/test_shot_base_guard.py` 3/3：空图+裁边拒绝冻结、`guard=False` 才放行、特写白名单跳过；
- `tests/test_shot_util.py` 12/12：新增触边换算，旧取景测试仍绿。
