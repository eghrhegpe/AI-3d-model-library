# 1184 · 清单闭环与 UV 提交账（2026-12-08）

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：`breadth_manifest/1` 在 6 资产上 `problems=0`（23 行、pending 4、suspect 0），
> 够格切 `klass_for` 但按指示先不切；近 30 天 371 条提交里 UV 关键词 **23 条 = 6.2%**，
> 其中 **21 条是 docs、1 条是工具层、0 条改生成上游**——这就是「UV 提交根除不了问题」的量化形态。

## 1. 清单实况（6 资产，逐资产重跑）

| 资产 | blend | rows | narrow | broad | legacy | pending | suspect |
|---|---|---|---|---|---|---|---|
| koharu | `koharu_split_ikfk.blend` | 16 | 2 | 5 | 4 | 5 | 0 |
| unicorn | `flow2/02x_lidblink.blend` | 3 | 0 | 1 | 0 | 2 | 0 |
| card1 | `card1_geo_parts_gap.blend` | 2 | 1 | 0 | 0 | 1 | 0 |
| card2 | `card2_geo_parts_gap.blend` | 2 | 1 | 0 | 0 | 1 | 0 |
| matsuri | `matsuri_rigged_v7.blend` | 0 | — | — | — | — | — |
| c2 | `c2_variants/pose_std_base.blend` | 0 | — | — | — | — | — |

`python3 _rigcheck/tools/asset/manifest_check.py .work/tripo_h35_miko_2026-12-08/breadth_*.json`
→ `TOTAL rows=23 narrow=2 broad=8 legacy=4 pending=9 suspect=0 problems=0`。

（首跑 19:41 的旧 koharu 产物仍是 `narrow=7/pending=4`：5 个单侧件被判成 narrow 且无读数。补上 `breadth_without_reading` 检查后重跑 koharu，才归到 `narrow=2/pending=9`。`manifest_check` 原版只校验「已列候选」的字段齐全，漏了「有结论却一个读数都没有」，这条已补。）

- matsuri / c2 的 0 行是**真实结果**：两者是单壳/无服装 token 资产，`w._meshes()` 里没有 `CLOTH_ROLES` 件，不是 armature 选取失败。
- pending 4 条全部是**结构性单侧件**（`wl2 == wl`，件无对侧骨可给），`single_side: true`，`why` 写明「宽度不参与 A/B，走角色表基底」——按 §十八.5.2 规则 1 只能是 pending。
- **当前清单不存在 7 条 suspect_rigid**（全仓 `grep "suspect_rigid": true` 零命中）。旧的 `p99.9=1.0` 那批件确实存在，但没有被标成 `suspect_rigid`，而是被更准的 `w_var<0.01` 判成**候选无效**：koharu 的 5 个 `sleeve_trim`（L_03/L_04/L_05/R_02/R_04）共 10 个候选带 `[无效:w_var<0.01]`，全部未当选。`suspect_rigid` 与「候选无效」是两回事：前者是「整件真刚性」，后者是「这一档权重是刚体平移的伪赢家」，当前一批全属后者。

## 2. 为什么现在还不切

`problems=0` 满足形式前置，但两件事未做：

1. **整链重跑 + 缓存漂移检测**未做——按 §十八.6 的规则，已覆盖件要在整链上复算，`G6t p99.9` 差 0.1× 或 `spike_rate` 差 0.1% 即回退 `fallback` 并标 `cache_drift`。A/B 与整链平滑口径不同（card1/card2 `0.05:2`、koharu 关），跨资产比较前必须先对齐 `smooth` 字段，否则漂移检测会全线误报。
2. **指纹跨资产匹配未验**——§十八.5.1 的容差（尺寸 ≤ max(5%,1mm)、顶点 ≤10%）已写进 ADR，但 `tools/asset/manifest_check.py` 目前只做行内校验，没做「同名件跨资产指纹是否落在同一键」的比对。

## 3. UV 提交账（近 30 天，2026-11-08 → 2026-12-08）

- 总提交 **371**；subject 命中 UV/贴图/图集/unwrap/xatlas/vt 的 **23 条 = 6.2%**。
- 按类型：**docs 21 / feat 1 / 判据 1**。唯一代码提交是 `feat(rigcheck): 分件贴图CLI+快照测试`——工具层，不是上游。
- 结案后修复线：`1078`（12-07 结案，76.3% 覆盖、岛数 1,814 vs 382）之后，**没有一条 UV 入库/生成侧提交**；`1079` 的 `export_uv=True` 是入库默认值止血，subject 不含 UV，未计入 23 条。
- 存量账：`1079 §P0-4`「存量 UV 件回填」至今**无执行痕迹**——仓库里没有回填脚本、报告或 `vt` 计数记录；只有文档待办。

## 4. 结论

- 清单：**可切、按指示不切**；切换的前置从「problems=0」变成「problems=0 + 整链漂移检测 + 指纹跨资产比对」。
- UV：**提交分布在读数/展示/判据层，上游（Tripo 单图集 + P2 智能网格形态）零改动**；近一个月 6.2% 的占比里没有一条能改变岛数或图集形态，所以缺陷只会「看得更清」，不会消失。
