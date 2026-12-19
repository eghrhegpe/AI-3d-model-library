# 1166 出图链路一页纸（交给下一位）

> 一句话：出图链路交接一页纸——四模块分工（pixlib/shotlib/render_common/shot_util）、唯一出图出口与接线顺序。
> 服役：证据
> 来源：本机实测 2026-12-08（1164/1165 盘点后收成）
> 状态：12-08 建；12-09 起 shot.py/shot_engine 的 spec 路线见 `1198`

> 适用：任何"用 Blender 渲图 → 看图判活"的资产流程。先读这一页，再动手。
> 背景与实测证据在 `docs/1164`（盘点+空图/裁边守门）、`docs/1165`（口径裁决+公式迁移+基线守门）。

## 1 四个模块，各管一件事（别再造第五份）
```
tools/part/pixlib.py        像素基础：bbox / components / seam_candidates
tools/viewer/shotlib.py       构图与剪影：frame_span / fix / place / edge_touch / geom_diff / overlay_diff
render_common    外观与引擎：引擎预设 / 材质 / 世界 / create_ortho_cam / render_to（唯一出图出口）
shot_util.py     资产整身出图薄封装：ortho_setup（委托上面两家）+ framed/assert_framed
```
规矩：**取景公式只能来自 `shotlib.frame_span`**，相机对象只能来自 `create_ortho_cam`。

## 2 四道闸（从画图到判定）
| 闸 | 位置 | 拦什么 | 怎么用 |
|---|---|---|---|
| ① 出图出口 | `render_common.render_to(scene, path)` | 空图、主体被裁边 | 默认开；特写/局部图显式 `guard=False`；全局关 `SKIP_SHOT_GUARD=1` |
| ② 基线冻结 | `shot/shot_base.py accept` | 空图/裁边图进基线（基线污染） | 默认开；诊断目录加 `--no-guard` |
| ③ 基线指纹 | `shot/shot_base.py check` | 基线副本被手改/丢帧 | 自动，rc=2 |
| ④ 同帧 + N 视图 | `check` + `view_selfcheck` | 漂移、换帧、跨视角不一致 | 默认开；`--no-selfcheck` 显式跳过 |

顺序固定：`selfcheck → 帧体检 → 冻指纹`。**② 必须在 ①之后**——①漏掉的帧，②不该收。

## 3 两套触边口径（不合并，但必须能换算）
- `shotlib.edge_touch(mask)`：剪影口径，**贴 1px 即算**，服务 IoU 回归；
- `shot_util.framed(rgb)`：交付图口径，**距边 ≤2px 算触边**，容抗锯齿，给四边明细。

换算：`edge_touch>0` ⇔ `framed(margin_px=1)` 报触边（`test_触边口径与edge_touch可换算` 钉住）。
不要把 `margin_px` 调成 0 去"对齐剪影"——那会让抗锯齿边缘天天误报。

## 4 三个已知界限（都是设计取舍，不是 bug）
1. **特写不守**：局部放大、贴图对照、UV 检查这类"故意裁边"的图，必须 `guard=False`。
2. **诊断目录 `--no-guard`**：文件名白名单（`detail/close/crop/probe/zoom`）不可靠——
   实测 `skirt_私服2_heat_front.png` 不含关键词照样被拦；目录级开关才是主手段。
3. **横躺资产换画幅**：取景公式已按 `max(高度, 横向/aspect)` 撑开，任何朝向都不裁；
   横躺件的问题是留白（长 3.0 / 高 1.0 在竖幅下只占 1/4），正解是宽画幅，不是改高度轴。

## 5 最小复现（两条命令）
```bash
# 正常出图 + 守门（应通过）
blender -b --python _rigcheck/mesh/mesh_render.py -- --in X.obj --outdir /tmp/mr --views front,right
# 冻结基线（含帧体检；空图/裁边会被拒）
python3 _rigcheck/shot/shot_base.py accept --shots reports/shots/<资产> --name <资产>
```

## 6 已知欠账（别以为是漏了）
- 38 处出图点仍各自 `bpy.ops.render.render`，未接 `render_to`；
  它们多是诊断/实验脚本，硬接只会制造误拦，按需逐个看。
- `frame_span` 默认 `mult=1.35`（构图余量）与 `shot_util` 的 `margin=1.06`（安全边）
  语义不同，**调用时必须显式传**，两个默认值不得互换。
- 头壳是否进导出未定（HANDOFF 标可选件）；背面黑条属源头贴图缺陷，不动几何。
