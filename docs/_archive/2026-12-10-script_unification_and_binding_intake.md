# 脚本大统一与绑定区抽入合卷（2026-12-10）

> 主张：工具仓 1048→1129 个脚本、台账 904 未登记、6 种判决方言，先锁 B0 快照再按 B1–B4 收敛；绑定区清空前只抽 22 条方法级脚本，13 条仅 AST 过。
> 类型：裁决
> 前提：`_rigcheck/infrastructure/inventory/script_audit.py` 2026-12-10 实测；`rigcheck-binding/**/绑定过程石山/` 逐条 docstring 盘点；用户拍板「用的上的脚本尽快抽入共享」。
> 证据：`script_unify.json`、`infrastructure/inventory/script_snapshot.py --check`（默认主链 41 文件/277 函数 + 1970 标量读数，正控 ADDED/CHANGED 均 FAIL）；石山抽入 22 条（13 条带源路径 + 9 条我方工具），删除 1 条 `gauge_overlay.py`。
> 边界：13 条只过 `ast.parse` 与 `probe_glb` 空跑，未逐条真跑；B1–B4 未全部开工，范围/目录形态/兼容期待拍板；单件手术不进共享仓。
> 服役：证据
> 状态：2026-12-10 落档；原件已入 `_archive/` 保号；批次执行日志见 `_archive/2026-12-10-脚本大统一方案-批次附卷.md`。

## 一、脚本大统一（1048→1129 现状）

| 维度 | 读数 |
|---|---|
| 规模 | 1129 脚本 / 209,962 行；需 bpy 450 / 纯 python 643 |
| 入口 | 有 main 533、`sys.argv.index("--")` 281、argparse 224，≥8 种；`run.py` 92 个命令只覆盖 31 个文件名 → **入口覆盖率 9%** |
| 重复 | 函数级真副本 10 组（41 组旧口径）；涉及 20 文件 / 3,898 行（2%）；`evald` 曾 9 份、`seg_dist` 曾 12 份 |
| 台账 | `TOOLS` 登记 189 / 盘上 1093 → **904 未登记（83%）**，悬空 0 |
| 判决词 | FAIL 273 / PASS 211 / OK 151 / SKIP 98 / VERDICT 24 / RESULT 7，6 种方言 |

病灶 P1 入口碎片 → P2 核心函数副本 → P3 同域平行脚本（`skirt_` 26、`uv_` 25、`weight_` 23）→ P4 台账失联 → P5 判决方言。

目标结构：`core/ probe/ gate/ pipeline/ + run.py`；所有脚本统一契约 `RESULT {"verdict": "...", "metrics": {...}, "inputs": [...]}`，退出码 `0 PASS / 1 FAIL / 2 UNMEASURABLE / 3 RIG_UNUSABLE`，六档 VERDICT 在 `gate/verdict.py` 一处定义。

批次：B0 快照已完成（默认锁主链 41 文件/277 函数 + 1970 标量；`--all` 才锁全仓）；B1 核心合并（`evald` 13→1、`seg_dist` 2+9→1、`sole_of` 3→1、`skirt_pairs` 2→1）；B2 域内收敛（`skirt_` 26→3、`uv_` 25→4、`weight_` 23→5、`hand_` 16→3，删文件不删 alias）；B3 `TOOLS` 自动生成；B4 判决统一。不做：并单件手术、动 parts 几何、砍 92 子命令、追行数 KPI（测试脚手架另起一轮）。

风险：并发写入会被 `git add -A` 卷走；alias 双入口期须标 deprecated；快照只锁数值型关键件。待拍板：范围只做 `_rigcheck` 内部还是并入用户侧 `tools/rig/unify.py`；四层目录 vs 扁平前缀；alias 保留 90 天还是立即断。

## 二、绑定区抽入清单

- 从 300+ 条石山一次性脚本中抽 **22 条**：13 条文件头带来源（`probe_glb`、`measure_joints`、`measure_arm`、`side_audit`、`isl_report`、`edge_weights`、`anim_probe_nonla`、`shell_render_blender`、`tex_render_blender`、`export_obj_solid`、`fix_obj_yup`、`decimate_mobile`、`bone_liveness`）+ 9 条我方工具（`detach_hand`、`handskirt`、`leg_halo`、`peak_band`、`pose_pair_delta`、`topo_gate`、`topo_probe`、`vis_strain`、`xside_legs`），全部登记 `TOOLS`。
- 删除 `gauge_overlay.py`（被 `body/body_sheet.py` 完全取代）；不收单件手术（结论已进 docs）与已收敛脚本。
- 冒烟诚实口径：13 条只过 `ast.parse` + `probe_glb` 空跑，其余需具体 blend/glb；第一次真用跑不通当场修。

## 三、原件索引（`_archive/`，保号留档）

- [2026-12-10-脚本大统一方案.md](_archive/2026-12-10-脚本大统一方案.md)
- [2026-12-10-绑定区抽入清单.md](_archive/2026-12-10-绑定区抽入清单.md)
- [2026-12-10-脚本大统一方案-批次附卷.md](_archive/2026-12-10-脚本大统一方案-批次附卷.md)（保留原附卷，不收卷内）