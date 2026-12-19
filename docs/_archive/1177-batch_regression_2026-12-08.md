# 1177 批量回归：六个闸在 a2/a3 上的可靠性

> 一句话：六个闸在 a2/a3 上的批量回归结果——9 条行为用例 + 4 条单测 + 3 处静态接线全部 PASS，两条未覆盖已注明。
> 服役：证据
> 来源：本机实跑 2026-12-08（真跑 Blender + 单测）
> 状态：12-08 建

> 结论：9 条行为用例 + 4 条单测 + 3 处静态接线全部 PASS。两条未覆盖已注明。

## 1. 行为矩阵（真跑 Blender）

| # | 用例 | 样本 | 期望 | 实测 |
|---|---|---|---|---|
| 1 | `rig_audit` | a2 | `FAIL_DEAD_GROUP`（Body/Body_hair/HeadShell 的 `head`） | PASS |
| 2 | `rig_audit --allow hair_01,hair_02` | a3 | `OK` | PASS |
| 3 | `rig_audit` 不带 `--allow` | a3 | `FAIL_FOREIGN_BONE`，`foreign=[hair_01,hair_02]` | PASS |
| 4 | `bind_contract` | a2 | `FAIL_NO_BIND`（默认五骨） | PASS |
| 5 | `bind_contract` | a3 | `OK` | PASS |
| 6 | `bind_contract --coverage` | a2 | `covered_deform=69` | PASS |
| 7 | `bind_contract --coverage` | a3 | `covered_deform=71` | PASS |
| 8 | `bind_audit --semantic` | a2 | `FAIL_SEMANTIC` | PASS |
| 9 | `bind_audit --semantic` | a3 | `OK` | PASS |

第 3 条是登记制的负样本：不加 `--allow` 时人工发骨必须被拦，不能靠默认放行。

第 8/9 条额外核了扫描范围，防「空集通过」：`scan_objects=["Body_hair","HeadShell"]`、`missing_objects=[]`，两件都真被扫到。

## 2. 单测与静态接线

- `tests/test_bind_contract.py`：4/4 OK（`FAIL_NO_BIND` 优先 / 无样本 OK / 0 误差 OK / 5% 边界两侧）。
- `tripo/tripo_stageb.py`：`import rig_audit`（142）、`import bind_contract`（152）、3 处 `raise RuntimeError`。
- `bind/bind_flow.py`：347 `import bind_contract`、355 写 `03_contract.json`。

## 3. 未覆盖（明确标注）

- **`head_tip` 行为回归本批未重跑**：函数、`HEAD_TIP_TOL=0.05`、调用点（80 行）静态在位；行为结论取自 `docs/1172`（原 joints 拒 167 mm、修正 joints 过 44.5 mm）。
- **生成链路未端到端重跑**：`tripo_stageb` 只做静态接线断言，未再跑一次 full stageA→stageB。

## 4. 可靠性边界

这批证明的是「判词在既定样本上稳定、负样本会被拦、扫描范围不空」。它不证明：

- 换资产（不同骨架/不同件名）后判据仍适用；
- 判据阈值对不同体型是否合适（2 mm / 5% 只在本资产的 a2-a3 差距上校准过）；
- `tools/viewer/apply_align_card.py`、`weight/weight_rebind.py` 独立入口仍无审计。
