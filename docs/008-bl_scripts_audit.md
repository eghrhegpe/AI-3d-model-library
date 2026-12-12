# 丛雨 `bl_*.py` 历史脚本清点：已通 / 断点 / 下一步

> 一句话：`_rigcheck` 脚本盘点：每个探针实际量什么、哪些会骗人
> 服役：现役
> 来源：读码 + 抽查
> 状态：11-27

> **⚠️ 存档件（2026-11-27 清点）**：被清点的 29 个 `bl_*.py` **已不在盘上**
> （`千恋万花-丛雨/` 与其 `.work/` 下均无 `bl_*.py`；现在只有 `anim_congyu.py`、
> `bake_basecolor_congyu.py`、`fix_weights_v2.py`）。
> 本文的价值是**「那条旧自建网格线当时怎么走通的」**这份证据，
> 不是可执行清单——引它之前先确认脚本还在不在。
> 现行管线的入口是 `docs/120` SOP + `docs/116`（Tripo 重做线），本文的「下一步」一节已过时。

清点日期：2026-11-27。对象：`千恋万花-丛雨/` 下 29 个 `bl_*.py`（10-29 的中间件）。
验收口径：`AGENTS.md` 四条闸门；正式工具在 `_rigcheck/`。

## 先说三条元问题

1. **29 个脚本全部硬编码旧路径 `D:\3d建模\...`**（如 `bl_full.py:5-9`、`bl_fixweights.py:6-8`、`bl_anim.py:6`），
   在当前目录**直接重跑会失败**。要复用得先改路径。
2. **它们共用同一个 `blender_prog.txt` 且用 `open(..., "w")` 覆盖**（`bl_rootloc.py:10` 等），
   现存内容只剩最后一次运行（`ROOTLOC_DONE`）。「跑通了没」只能靠产物时间戳和旁证推断，日志已丢失。
3. **当前交付版本的源头是三个脚本**：`bl_full.py`（clean 基线）→ `bl_fixweights.py`（权重）→ `bl_anim.py`（动作）。
   其余 26 个里，6 个是诊断、8 个是试错、5 个是渲染、6 个是被替代方案。

## 一、已通且被采纳（保留结论，不建议复用代码）

| 脚本 | 作用 | 证据 |
|---|---|---|
| `bl_full.py` | 导入 retex → 合并/删游离/法线 → 导出 `congyu_clean.*` | 产物 18:47-18:48 存在 |
| `bl_fixweights.py:41-79` | AUTO 失败后 numpy 逐骨线段最近点，单骨 1.0 写回，产出 `congyu_animated.*` | `headless_info.json:9-17` vg=17；但 `:77` 就是硬分段的源头 |
| `bl_anim.py:30-88` | Idle 正弦通道 → NLA stash → 导出 animated 版本 | 当前 `asset.json` 对应产物 |

**`bl_wave.py` 跑通但属负面遗产**：`:52` 抬臂 2.45 rad ≈ 140°，`asset.json:168-171` 实测 Wave 973.14 mm / gate 9 mm。
它是唯一 BLOCK 理由，也是 `PASS_WITH_LIMITS` 里 `known_limits` 的由来。

## 二、断点在哪

**断在权重判据，不是导出层。** 时间线证据：

| 时间 | 脚本 | 事实 |
|---|---|---|
| 19:34 | `bl_dbgskin.py` | `dbg_skins.json` 三组导出参数全 `[0, 2]`（skins=0） |
| 19:38 | `bl_diag.py` | `export_full.log:5` `Congyu has no skin, skipping adding neutral bone data` |
| 19:44 | `bl_fixweights.py` | 直接写单骨权重，GLB 终于有 skin |
| 20:13-21:15 | `smoothweights` / `gate_weights` | 试了三套平滑/阈值，`200-ch_congyu_refit_trials.md:14-16` 记录峰值降但超线边数反涨 |

转折点是 `bl_fixweights.py`，但它用的是「空间最近骨」判据——`200-ch_congyu_refit_trials.md:20` 实测
**98.9% 顶点主导骨 == 空间最近骨**。这就是 95% 顶点单骨 100% 的来源，后面所有修复脚本都在给这个错误判据打补丁。

## 三、试了没成、被替代的

| 脚本 | 为什么废 |
|---|---|
| `bl_rig.py` | `ARMATURE_AUTO` 产出权重全 0（`README_交付状态.md:7-8`），`congyu_rigged.*` 是废件 |
| `bl_minimal.py` | 立方体 + 单骨，与 715k 网格不可比，通过无意义 |
| `bl_smoothweights.py` / `bl_gate_weights.py` | 退化：`200-ch_congyu_refit_trials.md:14-16` |
| `bl_idlev2.py` | `:19-20` 删光所有 action，导致 Idle → Idle.001 命名漂移（`bonecheck.txt:1`） |
| `bl_dbgskin.py` | 参数无解，瓶颈不在导出 |

## 四、同类 bug 漂移（这次审计的重点）

1. **nearest-bone 算法逐行重复**：`bl_fixweights.py:41-79` 与 `bl_verify_anim.py:21-42`。
2. **行归一化三处重复**：`bl_clean_weights.py:57-58`、`bl_smoothweights.py:61-62`、`bl_gate_weights.py:72-73`。
3. **同一暴力姿态常量复制 4 次**：`head.z=1.2 / upper_arm.L.z=2.6 / upper_arm.R.x=1.8 / thigh.L.x=1.2`
   出现在 `bl_clean_weights.py:83-86`、`bl_gate_weights.py:96-99`、`bl_needle_diag.py:17-20`、`bl_needle2.py:24-27`。
4. **姿态清理不一致（真隐患）**：`bl_anim.py:24-27` 清了 action + pose再量；
   `bl_wave.py`、`bl_needle2.py:23-28`、`bl_needle_diag.py:17-21` 没清就量。
   这正是 `AGENTS.md:42-43` 要求的 `riglib.clear_pose()` —— 历史脚本里只有一条路遵守了。
5. **目视验证冒充验收**：`bl_render_front.py`、`bl_axis_cal.py`、`bl_posecheck.py` 等渲图脚本;
   `AGENTS.md:44-46` 明确 `.blend` 视口 ≠ GLB。

## 五、下一步

**扔掉**：所有「暴力姿态渲图当验证」的脚本（`bl_clean_weights` 姿态段、`bl_smoothweights`、`bl_gate_weights`、
`bl_needle_diag`、`bl_needle2`、`bl_axis_cal`、`bl_render_front`）。

**只回收结论、不复用代码**：

| 旧脚本 |  Formal 替代 |
|---|---|
| `bl_bonecheck.py:14-24` | `anim/anim_probe.py` |
| `bl_domcheck.py:14-30` | `weight/weight_audit.py` / `bone/bone_extent.py` |
| `bl_needle2.py:34-41` | `probe_deform.py` / `frame_worst.py` |
| `bl_dbgskin.py:8-29` | `glb/glb_gate.py` / `glb/glb_probe.py` |
| 各自挑骨架 | 统一走 `riglib.py`（`AGENTS.md:58-59`） |

**必须改**：`bl_wave.py:52` 的 2.45 rad 抬臂 —— 降到 gate 9 mm 内，或维持 `asset.json:177` 的 `known_limits`。

**真解法不在权重层**：`200-ch_congyu_refit_trials.md:58-63` 已定死 —— 17 骨 + 143 万面、面/骨比 8.4 万 : 1，
硬分段必然撕裂。先 `run.py budget .` 量化，减面或补发骨/飘带骨，再谈权重微调。
未试的「边界运动最小」判据见该文件 `:30-48`，但 `:50` 明说整资产仍不过闸。
