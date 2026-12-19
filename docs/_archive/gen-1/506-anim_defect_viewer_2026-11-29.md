# 506 — 动作撕裂在查看器里看得见：anim_defect_export + 资产控制台接线

> 一句话：动作撕裂在资产控制台里看得见（`anim/anim_defect_export.py` + viewer 接线）
> 服役：证据
> 来源：本机实跑（无头 + 浏览器）
> 状态：11-29

日期：2026-11-29　资产：`千恋万花-朝武芳乃`（指针件 `fangnai_sym_animated.glb`，本轮**未改动**）
起因：用户问「这一轮的数据在本项目的查看器里能看到吗」。
答：**之前只能看到一半**（资产卡里有数字，看不到「哪条边、哪根骨」），本轮补上。

---

## 一、之前查看器里能看到什么 / 看不到什么（审计结论）

| 本轮数据 | 之前在查看器里 | 现在 |
|---|---|---|
| `asset.json` 的 6 条 `known_limits` 全文 | ✅ 资产卡直接展开 | ✅ |
| 单骨形变最坏 mm / 超线姿态数 / 最坏骨名 | ✅ 资产卡 `deform_summary` | ✅ |
| 每段动作最坏 mm + 最坏帧（afraid 19.4 / agree 19.8 / angry 20.7） | ✅ 资产卡 `anim_summary` 柱状图 | ✅ |
| 交付件状态 / 版本链 / 文件 stale 标记 | ✅ `/api/status` | ✅ |
| **单骨 ±45° 的超线边在模型上的位置** | ✅ defect 模式（`defect/defect_export.py`） | ✅ |
| **动作逐帧的超线边（哪条边在哪）** | ❌ | ✅ **本轮新增** |
| **超线边的骨归因（哪根骨拖出来的）** | ❌ | ✅ **本轮新增** |
| overlay IoU / 分带读数（docs/127） | ❌ 只在 `docs/` 与 `ref_overlay_*.json` | ❌ 仍未接（下一轮） |

即：**数字一直能看到，「位置与归因」看不到**——而 docs/505 的结论恰恰是位置与归因
（后颈发尾接缝、腋下袖根、两个大袖孤岛绑在腿上）。

## 二、新工具 `_rigcheck/anim/anim_defect_export.py`

把「动作逐帧超线边」导出成 `defect/defect_export.py` **同 schema** 的 JSON，
所以 defect_viewer 一行都不用改就能渲染（位置/线框/热力/拾取全部复用）。

```
blender -b --python _rigcheck/anim/anim_defect_export.py -- \
    --glb 千恋万花-朝武芳乃/制服/绑定工作区（tripo-p2.0）/fangnai_sym_animated.glb \
    --out _rigcheck/reports/defect/千恋万花-朝武芳乃/animdefect_fangnai.json --step 2 --top-frames 30 --top-edges 120
```

> 落点现状（2026-11-30）：animdefect 与 defect 读数一律按资产分目录 `reports/defect/<资产目录名>/`（锐评 R13-F2 收尾）。
> 11-29 当天这条命令写的是平铺 `reports/animdefect_fangnai.json`（该平铺位置按 `docs/219` 已清理，文件已搬迁进 `reports/defect/千恋万花-朝武芳乃/animdefect_fangnai.json`，sha256 一致，见 `146` §六；同目录另存 `animdefect_fangnai_seamverify.json`）——本节按该现存件读。

口径（与 `anim_probe` / `glb_probe` 一致，不新造指标）：
- 边长增量 **绝对增量**（拉伸与压缩都计正），gate = 身高 × 0.9%（芳乃 9.01 mm）；
  2026-12-04 订正：本节原写「拉伸为正」，与 `AGENTS` 主指标「边长绝对增量(mm)」相悖，
  也让压缩型撕裂（裙摆夹腿/握拳/发丝）整类漏报（`R38-F15`，`739` §4.8）；
- 在**导出的 GLB** 上量（`export_influence_nb=4` 裁过的权重才是交付权重）；
- 双重形变中和（`parent_type='ARMATURE'` 会把顶点搬两次）；
- 逐 action：NLA 静音 + `riglib.bind_action` 挑对 slot。

输出增量：`poses[i]` = **一个动作的一帧** = `{label:"动作名 · 帧53", action, frame, max_mm, over,
edges:[[顶点A,顶点B,mm,骨A,骨B]], bones:[{bone,acc_mm,edges,bbox}]}`；
另加 `action_summary`（每段动作的骨排行）。

### 一个真踩到的坑（务必记住）

**rest 基线必须是「真静息」**。GLB 导入后动画在 frame 1 就可能驱动骨架，
若直接 `evaluate_positions()` 取基线，拿到的「静息」其实是**已摆好的第一帧**，
读数变成「帧与帧的差」而不是「相对静息的形变」：

| 动作 | 基线取错（第一帧当静息） | 取对（真静息） | 官方 anim_probe |
|---|---|---|---|
| idle | 16.63 mm（97 帧超线） | **1.40 mm（0 帧）** | 1.40 mm |
| walk_cycle | 15.92 mm | **3.46 mm（0 帧）** | 3.46 mm |
| afraid_retarget | 3.92 mm | **19.35 mm** | 19.35 mm |
| angry_01_retarget | 24.82 mm | **20.74 mm** | 20.74 mm |

错误基线会同时**制造假超线**（idle/walk）和**抹掉真超线**（afraid），
两边都骗人。修法：先静音全部 NLA + `clear_pose` + `frame_set(1)` 再取基线。

## 三、查看器接线（`viewer/viewer_serve.py` + `defect_viewer/`）

1. `POST /api/defect` 增加 `{"mode":"anim"}` → 跑 `anim/anim_defect_export.py`，
   出 `reports/defect/<资产目录名>/animdefect_<名>.json`（超时上限 1800 s，动作比形变慢；
   分目录自 2026-11-30 起生效，原先写平铺——见 `146` §六）；
2. `/api/datasources` 的匹配式加上 `animdefect_*.json` → 数据源下拉里能直接选；
3. 前端 `defect_viewer/index.html` 加按钮「出动作 defect 数据（逐帧超线边）」；
4. 前端 `defect_viewer/app.js`：
   - `poseLabel` 优先用后端给的 `label`（动作模式没有 ±45° 姿态那套 `bone/axis/deg`）；
   - 姿态列表行加「主骨 XX」（该帧超线边的骨归因第一名）；
   - 悬停提示加「本帧骨归因」四行（acc_mm / 边数 / bbox）。

## 四、本轮结论在查看器里的落点（芳乃，angry 帧 53）

- 最坏边 **20.74 mm（2.3× gate，104 条超线边）**，两端主导骨
  **`DEF-spine.005`(颈) ↔ `DEF-spine.002`(胸)** → 与 docs/505 §二 的
  「后颈发尾接缝（发尾跨颈关节）」**完全对上**；
- 该帧骨归因 Top：DEF-breast.R`(343 mm/49 边) ≈ `DEF-upper_arm.R`(343 mm/50 边) →
  对应 docs/505 §二 第 2 条的「腋下/袖根」；
- 逐帧列表按最坏排序：`angry_01_retarget · 帧53 / 帧51 / 帧55 …`，
  idle / walk 两段**不出现**（0 帧超线）——与交付读数一致。

> 也就是说：**docs/505 的结论现在可以自己在查看器里复核**，不必重跑 blender。

> **2026-11-30 R13 契约更新**：动作读数现在同样带 `asset/src_name/probe_name/probe_ref/poses_selected/skips`。
> 页面先按源路径段判资产，再在同资产内按完整指针 GLB stem 匹配；无精确件会退同资产最新读数并标「非指针件」，
> 不会跨资产补位。`skips>0` 表示探针姿态被跳过，不能把空结果解释成「动作无超线」。

## 五、没做的部分

- 动作的**接缝滑移**（`seam_slip`）没有进动作模式（那需要每帧重配接缝对，成本高）；
  当前动作模式 `seam_pairs_total=0`、姿态行不显示接缝数。
- overlay（docs/127 的 IoU / 分带）仍未接入查看器——它是**另一个量纲**（无量纲 vs mm），
  仓库规矩是 overlay 只做同资产横向比较、不进闸门，接进查看器要另设一个 pane，不能混在缺陷页里。
- 动作模式**不改交付件**，只是把读数可视化；docs/505 的四组修法仍全部否决、未提升。
