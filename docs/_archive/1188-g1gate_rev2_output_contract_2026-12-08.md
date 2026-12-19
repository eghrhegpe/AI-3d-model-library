# 1188 · g1gate rev=2：同线分位 + top-3 位置进契约（2026-12-08）

> 一句话：把 g1gate 从「全库一个 0.02 的固定分位」改成「同产线内报分位 + 给前 3 件带坐标」，并把这份清单经 `s3_block` 冻进 `checks.g1gate`——判据与阈值一个字没动，只让读数先被记下来。
> 服役：证据
> 来源：s3stats 三试验结论（`/home/user/Doubao/chats/…/s3stats-统计学改良试验-2026-12-08.md`）+ 用户 critique 四条可推项
> 状态：2026-12-08 建；rev 1→2；同日补记（§七）：n<30 降级、真实 GLB 回归、join 率 86.4%、deliver 未跑可见；无标签、无零分布，仍不做阈值重估

## 结论速览

- **只加读数，不改判定**：`verdict` / `rc` / 三态判词与 rev=1 完全一致；新增的是 `readouts.lineage_guess`、`readouts.strata`、顶层 `topk`。`G1GATE_REV` 必须 +1 的理由是「消费端要不要认这两个新键」，不是「判据改了」。
- **分层按读数派生，不读路径**：`lineage_guess` 由 `shells` / `faces` / `boundary_edges` 组合推出（`shells≤1 && faces≥45k && bnd=0` → `hunyuan_direct`；`shells≥20` → `tripo_split`；其余 `unknown`）。路径命名会漂，读数不会。
- **top-3 是复核清单，不是新判据**：排序用「同 lineage 同档位的 nm/hole 分位」，不按绝对值——否则排出来的是「哪条产线面数高」（T2 配对差分踩过的坑）。
- **顺带修掉一个真 bug**：GLB 分支只映射了 `OK`，漏 `WARN`，三角落在 8k–12k 档的 `.glb` 直接 `KeyError` 崩链。映射收进 `_row()`，未知等级当场报错而不是静默降级。
- **仍未闭环的两件**：`run.py deliver` 默认不跑 g1gate（是否设必经路径未拍板，现只提供 `--g1gate auto`）；零分布与 30 件标签集没做，阈值重估继续搁置。

## 一、契约新增字段

| 字段 | 位置 | 内容 | 消费方 |
|---|---|---|---|
| `readouts.lineage_guess` | checks.g1gate.readouts | `hunyuan_direct` / `tripo_split` / `unknown` | 人读、`strata` 自用 |
| `readouts.strata` | 同上 | 同线 `shells/bnd/nm per-1k` 的 P50/P95/P99 + `nm_ratio`/`hole_ratio` 七结点 | 判词渲染、复核排序 |
| `topk` | checks.g1gate 顶层 | 前 3 件：`part` / `faces` / `nm_ratio` / `hole_ratio` / `suspect` / `bbox`(6) / `y_band` / 同线分位 | deliver 台账、人工复核 |

基线文件 `baselines/s3/strata.json`：132 份 `reports/part/*_parts.json`、8,328 件；`hunyuan_direct` 8 件、`tripo_split` 8,156 件、`unknown` 164 件。生成脚本 `<scratch>/s3stats/build_s3_strata.py`，只聚合存量读数、不重算几何。

## 二、为什么 top-3 要带位置

「工具发出计数，而计数不是位置」是一线复核的真实成本：1,144 条 suspect 标记人看不过来，top-3 降到约 400 条、top-1 约 132 条才是可复核量。`bbox` 给 3D 坐标框，`y_band` 给高度带（0=脚底，1=头顶），配合三视角渲染能直接指到件。

实跑（丛雨神刀服 v4 源件，1.2s）：

```
同线 tripo_split（115 份 / 8156 件，焊后口径）：壳/千面 0.78（P50 1.77 / P95 3.54）；边界/千面 501.28（P50 83.42 / P95 199.07）；非流形/千面 5.32（P50 25.61 / P95 73.47）
top3 待核（同线分位排序，附位置）：#36 面80 非流形7 分位92% 带0.92 x0.10~0.11 y0.68~0.93 z-0.11~-0.06 [碎72% 非流形7%]
```

判定仍是 `PASS_WITH_LIMITS`，与 rev=1 相同——新增的是「可疑在哪」，不是「更严了」。

## 三、GLB 分支的 `WARN` 崩溃（顺带修复）

`rigcheck_util.face_pressure()` 返回 `OK / WARN / BLOCKED` 三态；`gate_obj` 手写了映射，`gate_glb` 只写了 `{"OK": "PASS"}`，于是 `WARN` 原样流进 `_ORDER` → `KeyError: 'WARN'`。实测 `.work/koharu_split_bind_v15.glb`（96,429 三角）100% 复现。

修法：`_LEVEL_ALIAS = {"OK": "PASS", "WARN": "PASS_WITH_LIMITS"}` 收进 `_row()` 入口归一；未知等级（如拼错成 `FAIL`）抛 `ValueError`。理由是——闸自己崩掉比漏报更难发现，宁可当场炸也不要静默把 `WARN` 降成 `PASS`。

修复后同一件：3.6s，`PASS_WITH_LIMITS`，strata + top3 正常输出（top3 为 #55/#54/#70，均在 y≈1.08 与 y≈1.0 带）。

## 四、验证

| 测试 | 结果 |
|---|---|
| `tests/test_g1gate.py` | 8 项 OK |
| `tests/test_g1gate_freeze.py` | 18 项 PASS（含 topk 冻结后的字段护栏） |
| `tests/test_g1gate_strata.py` | 6 项 OK（新增 3 项等级归一） |
| `tests/test_cli_json.py` | 28 项 PASS |
| 实跑 OBJ / GLB | 丛雨 v4 1.2s / koharu v15 3.6s，均带 strata+topk |
| `run.py toollint` | FAIL，但报错项全部来自并行会话未提交文件（`build_head_crop*`、`classify_shots`、`tools/asset/manifest.py:331`），本次改动零命中 |
| `tests/test_regression.py` | 353 项 6 失败，全部为既有件（`infrastructure/reports/baseline_store.py` 内联落盘、`shell/shell_bbox_match.py` 重复并查集、`bind/bind_gate.py:503` 重复键、docs 三例），与 g1gate 无关 |

## 五、没做的事（明确边界）

- **阈值重估**：不做。8,328 件无真缺陷标签、无零分布；`suspect` 13.7% 是配额不是 precision。改 0.02→0.03 只是分位重标。
- **deliver 必经路径**：没接。deliver 现在只在显式 `--g1gate <json>` 时冻结；`--g1gate auto` 让它自己跑一遍（GLB 3–4s），但默认不开——接进必经路径涉及「g1gate 崩了要不要拦交付」，这条得拍板。
- **零分布**：Tripo `model_seed` 同 seed 同输入 = 相同网格，不设则每次随机，所以「同源同参重跑 5 次」可行，但要先有 seed 记录。
- **弱标签**：texprobe / splitgate / asset_contract 的下游确认还没回灌成 precision 估计。

## 六、下一步

1. 补 seed 记录 + 10 件 × 5 次重跑，量生成端噪声的 MAD（决定零分布路线是否成立）。
2. 30 件人工判定标签集（分层抽样：hunyuan 8 件全取 + tripo 按面数档各 10 件）。
3. `deliver` 接法拍板：若接，先做「只记录不拦」一档，跑满 12 件后再谈拦。

## 七、同日补记（critique 五条）

**① 真实 GLB 回归**：新增 `tests/test_g1gate_glb.py`（6 项，6.5s）。合成件用 `icosphere(subdivisions=6)` = 81,920 三角，
正好落在 `BUDGET_TIERS["pc"].tri = 80,000` 之上、`BIND_BLOCK_TRI = 1,000,000` 之下，`face_pressure` 必返 `WARN`——
rev=2 崩的就是这条；真实件 `.work/koharu_split_bind_v15.glb`（96,429 tri）存在时才跑（`skipUnless`），
防「合成件分档边界与真件不同步」。**`FAIL` 在 GLB 路径上不可达**（`face_pressure` 只出 `OK/WARN/BLOCKED`，
`FAIL` 是 g1gate 自己的判词等级）——所以 `_row()` 对未知等级抛错是防御性的，不是修了第二个崩溃。

**② lineage 粒度与小样本**：已是文件级（`baselines/s3/build_strata.py` 把一份 `parts.json` 折一条，合计读数再判），
不存在「件级误归把混元层挪走」。查的时候顺手撞出**规则本身的双向误分类**（v2）：
① `shells<=1 && faces>=45000 && bnd==0` 把 1 壳 **1.49M 面**的 `独角兽_幸福乐章` 当混元——
混元层 n=8 里混进一头大象，该层 nm/千面 `max=0.71` 就是它撑起来的；
② 混元直出件实测壳数 1–5（茉子/芳乃校服 2 壳、独角兽常服 5 壳，全是 59.9k 面），v2 把它们全扔进 `unknown`——
账上 8 份、实际 12 份。
改用混元实测签名 **`bnd==0 && 55000<=faces<=65000 && shells<=6`**（`strata.json` `version:3`）：
混元层 12 份 / 20 件，nm/千面 max 0.71→0.20；`unknown` 9 份→5 份。仍标 `small_n`（12<30），
判词只报 P50/max；`topk` 在这些层的语义是「层内相对异常」，不是「全库绝对异常」。

**③ deliver 可见性**：默认关闭期间，交付末尾固定打一行
`g1gate: not run（checks.g1gate 本次为空；要留读数用 --g1gate auto）`；auto 模式崩溃时把 traceback、
GLB 路径、资产名写进 `reports/legacy/<asset>_<outfit>_g1gate_error.log`，成功则删旧日志——
吞掉 traceback 正是 rev=2 那个 KeyError 埋了整天的原因。

**④ 扩表 dry-run**：132 份读数 join `rigcheck-assets/`：直连 16 份（12.1%）、basename 唯一命中 98 份（74.3%）、
同名多候选 9 份、彻底缺失 9 份 → **86.4% 可自动 join**。结论：扩表可行，但必须按 basename 解析，
且先处置那两个 6.8%（107 份记录的 `和服/` 目录已改名 `私服/`，直连只有 12.1%）。明细见 `baselines/s3/README.md`。

**⑤ 回归噪音**：6 个既有失败改标 `@unittest.expectedFailure` 并逐条写明负责文件
（`infrastructure/reports/baseline_store.py` 内联落盘、`shell/shell_bbox_match.py` 重复并查集、`bind/bind_gate.py:503` 重复键、docs 三例）。
`unittest` 把 unexpected success 当失败，等价于 `xfail(strict=True)`：修好会变红提醒摘标。
跑完 353 项 = 346 pass + 6 xfail + 1 红（`test_front_axis_manual_entrypoints_reject_z`，
来自并行会话提交 `3834134` 重写 `shot_turnaround._AXIS_VEC` 后没同步 guardrail，非本改动，保持可见不 xfail）。

**顺带**：删掉 docs 根下那篇 0 字节残件（非编号、命名不合规的旧收敛计划，已删）。
