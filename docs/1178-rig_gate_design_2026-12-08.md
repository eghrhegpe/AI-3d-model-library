# 1178 判据工具链的设计收敛：一个内核、五种层、一张规则表

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：不优雅的不是命名，是**第二个内核**。`riglib.py` 已经是 17 个脚本共用的事实内核，而 `bind/bind_contract.py` 一处都没引用它，自己写了一套 pose 实现。

## 1. 盘点（实测）

| 项 | 现状 |
|---|---|
| 脚本 | 6 个 / 1,842 行（`rig_audit` 110、`bind_contract` 270、`bind_audit` 533、`smart_metarig` 320、`tripo_stageb` 166、`bind_flow` 433） |
| 共享内核 | `riglib.py` 36 个函数，17 个脚本 `import riglib`（`pick_armature`/`clear_pose`/`fk_mode`/`rest_arrays`/`sample_world`/`edge_lengths`…） |
| 例外 | `bind/bind_contract.py` → `grep riglib` **0**，自建 `_mats/_reset/_mdiff/_eval_co/_rest_co` |
| 输出前缀 | 4 种：`RIG_AUDIT` / `BIND_CONTRACT` / `BIND_AUDIT` / 裸 `AUDIT` |
| 判词 | 12 个 `FAIL_*`，无层次编码 |
| 规则 | 骨链、白名单、袖口区、阈值全部硬编码在 py 里 |

## 2. 三条被实证的代价

1. **双内核会漂移**。两套 rest/求值实现，历史上「rest 用错矩阵导致 27% 假 FAIL」正是这类错误——同一个概念两份代码，修一处忘一处只是时间问题。
2. **stdout 装不下结构化结果**。本次冻结快照时实测：`BIND_CONTRACT` 单行 JSON 1.9 KB 就被截断成 `"affected_bone`，解析直接炸。结论：结构化结果必须 `--out` 落盘，stdout 只做人读摘要。
3. **判词无层次**。`FAIL_NO_BIND`、`FAIL_DEAD_GROUP`、`FAIL_SEMANTIC` 平铺，无法按层聚合，也无法判断「这轮是哪一层的洞」。

## 3. 设计：三层 + 一张表

    L0 riglib（已有，仅补 3 个：pose_delta / deform_bones / nearest_bone）
    L1 stage(ctx) -> Report
         Report = {layer, verdict, findings[{code, subject, metrics}], metrics}
    L2 rig/rig_gate.py --stages provenance,coverage,bind,contract,semantic,behavior \
                   --rules rules/<asset>.json --out report.json

判词改成 `层:原因`：`provenance:dead_group`、`bind:no_bind`、`contract:drift`、`semantic:foreign_weight`、`coverage:orphan`。机器可枚举，人读时再渲染成中文。

规则表内容（与代码分离）：

```json
{
  "chains": ["head","upper_arm_fk.L","forearm_fk.L","thigh_fk.L","spine_fk.002"],
  "allow": {"Body_hair": ["DEF-spine.006","hair_01","hair_02","DEF-spine.005"],
            "HeadShell": ["DEF-spine.006"]},
  "regions": {"cuff": {"z": [0.53,0.66], "abs_x": 0.07, "mode": "face_set"}},
  "thresholds": {"tol_mm": 2.0, "bad_ratio": 0.05, "no_bind_move_mm": 1.0}
}
```

## 4. 迁移三步（每步可回滚）

| 步 | 动作 | 验收 |
|---|---|---|
| 1 | 冻结快照 | 已做：9 条用例 `_rigcheck/.work/gate_snapshots/*.json` |
| 2 | `bind_contract` 并回 `riglib`（删私有 pose 层） | 9 条快照**逐字一致**，尤其 `con_a3` 的 `mean_mm`、`bad_ratio` |
| 3 | 判词加层前缀 + 统一 emit + 规则外置 + `rig_gate` 聚合 | 旧脚本留薄壳，`tripo_stageb`/`bind_flow` 的 import 与 grep 断言不断 |

第 2 步是唯一有真实风险的：`bind_contract` 的 rest 必须保持 `matrix_local` 语义（死骨用名义矩阵参与预测），换成 `riglib` 后要验证预测均值不变，而不是「看起来更干净」。

## 5. 局限与反向

- 规则外置把「漏白名单」的成本从改代码降成改 json——更容易犯，必须配 schema 校验 + 至少一条负样例（例如故意写错骨名要报错，不能静默通过）。
- `rig_gate` 不应成为新的 God object：它只做「读规则 → 派发 stage → 汇总」，stage 内部不许互相调用。
- 快照只覆盖本资产；换体型后阈值仍需重新校准。

## 6. 现状可用性

本设计不改现有入口，六个脚本照常用。第 2、3 步是可选重构，收益是「一套内核 + 可枚举判词 + 可配规则」，代价是一次需要逐字比对的迁移。
