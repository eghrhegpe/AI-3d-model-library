# 1180 迁移第三步：统一输出、判词编码、规则外置、聚合器

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：把「打印 + 落盘 + 判词 + 规则」四件散事各自收到一个地方；9 条快照仍 0 diff。

## 1. 统一输出 `reportlib.emit`

- `emit(tag, payload, out, limit)`：stdout 打摘要（可截断），`--out` 落完整 JSON。
- 动因是实测缺陷：`BIND_CONTRACT` 单行 JSON 到 1.9 KB 就被 stdout 截断。
- 三处接线：`rig_audit`（limit 1200，保持原摘要长度）、`bind_contract`（1600）、`bind_audit --semantic`（不限长，只落盘）。
- 验收：9 条快照 payload **逐字段 0 diff**（emit 只统一通道，不改内容）。

## 2. 判词编码 `层:原因`

`reportlib.REASON` 做显式映射，不改 payload（兼容旧调用方）：

| 旧判词 | 编码 |
|---|---|
| `FAIL_NO_BIND` | `bind:no_bind` |
| `FAIL_CONTRACT` | `contract:drift` |
| `FAIL_DEAD_GROUP` | `provenance:dead_group` |
| `FAIL_FOREIGN_BONE` | `provenance:foreign_bone` |
| `FAIL_UNCOVERED` | `coverage:orphan` |
| `FAIL_SEMANTIC` | `semantic:weight_outside_allow` |
| `FAIL_BAD_RULES` | `*:bad_rules` |

## 3. 规则外置 `assetrules` + `rules/unicorn.json`

规则含 `chains`、`allow_bones`、`semantic`、`regions.cuff`、`thresholds`。三条硬约束：

1. **只有显式 `--rules` 才加载**。默认不读文件——否则 `--allow` 那个负面用例会被规则表静默放行，登记制就失效了。
2. **校验比代码更严**：`chains` 骨缺失 → `FAIL_BAD_RULES` 阻断；`semantic.allow` 骨缺失 → 阻断（防止白名单拼错导致误报）；`allow_bones` 缺失 → 仅放行（允许表可含变体专属骨）。
3. 未知键直接报错，不静默忽略。

验收：

| 场景 | 结果 |
|---|---|
| 不传规则，9 条快照 | 全部 0 diff |
| a3 + 规则（con/cov/sem） | 判词与不传时一致（`OK`） |
| **a2 + 修后规则** | `FAIL_BAD_RULES`（semantic 里 `hair_01/02` 在 a2 不存在）——规则与资产不匹配被拦住 |
| 坏规则（chains 写 `nonexist_bone`） | `FAIL_BAD_RULES` |

## 4. 聚合器 `rig/rig_gate.py`

纯 json、无 bpy：读各层 `--out` → 按 payload 特征识别层 → 输出

```json
{"verdict":"FAIL","layers":[{"layer":"contract","code":"contract:no_bind","verdict":"FAIL","src":"..."}],"fails":[...]}
```

真实 4 文件聚合实测：`contract:no_bind` / `coverage:ok` / `semantic:weight_outside_allow` / `provenance:dead_group`，总判 `FAIL`。单测覆盖层识别与批量 `FAIL` 归因到具体 `no_bind`。

## 5. 刻意保留的过渡态

- payload 未加 `layer` 字段，层信息由聚合器推断；这样旧调用方零改动。
- `rig_gate` 只聚合不执行：各层仍各自 CLI，避免它变成新的 God object。
- `IK_FK` 仍未改用 `fk_mode`（见 1179）。
