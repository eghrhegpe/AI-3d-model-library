> 一句话：**拆件闸门接进首屏**：`checks.split` 或 `reports/split/<资产>.json` 读不到就当 `SPLIT_UNKNOWN`，读到 `MONOLITH` 一律 `SPLIT_BLOCKED`（优先于形变），`PARTIAL` 在形变绿时 `SPLIT_PARTIAL`；四件里丛雨/芳乃/芦花从 `PASS_WITH_LIMITS` 直接掉到 `SPLIT_BLOCKED`
> 服役：证据
> 来源：本机 `run.py status` 实测 + `docs/789` 判定
> 状态：12-05 建

# 790 · 拆件闸门接入首屏判定

> **后续更正（2026-12-06，`793`）**：判据已收敛到 `split_gate`，本表口径中的 `MONOLITH/PARTIAL` 不再使用。按 G1–G6 重测后**四件全部 `SPLIT_FAIL`**，莲也降为 `SPLIT_BLOCKED`（G3 材质 2、G4 无眼部件、G5 未绑定件），本文「莲保持 DEFORM_FAIL_KNOWN」一句作废。



日期：2026-12-05
工具：`_rigcheck/infrastructure/registry/status_scan.py`（`_split_summary` / `_verdict`）、`_rigcheck/reports/split/*.json`、`tests/test_status_split.py`（9 项）

## 一、接入方式

1. `run.py split --blend X --out _rigcheck/reports/split/<资产目录名>.json` 落读数；
2. `status_scan._split_summary(d, data)` 先读 `asset.json` 的 `checks.split`，没有再读 `reports/split/<资产名>.json`；**都没有返回 None**；
3. `_verdict` 里按严重度插队：`MONOLITH → SPLIT_BLOCKED` 排在最前（结构错误，权重/形变都是下游）；`PARTIAL` 只压 `PASS`，不压 `DEFORM_FAIL_KNOWN`（形变失败更具体）；无读数且形变绿 → `SPLIT_UNKNOWN`。

## 二、实测（`run.py status`）

| 资产 | 旧 verdict | 新 verdict | split |
|---|---|---|---|
| 千恋万花-丛雨 | PASS_WITH_LIMITS | **SPLIT_BLOCKED** | MONOLITH（1 件 / 1 材质） |
| 千恋万花-朝武芳乃 | PASS_WITH_LIMITS | **SPLIT_BLOCKED** | MONOLITH（1 件 / 1 材质） |
| 千恋万花-马庭芦花 | PASS_WITH_LIMITS | **SPLIT_BLOCKED** | MONOLITH（1 件 / 1 材质） |
| 永不枯萎…-莲 | PASS_WITH_LIMITS | DEFORM_FAIL_KNOWN | PARTIAL（105 个 tripo 碎片） |

莲保持形变优先：它本来就 141/438 失败（32%），拆件只是 PARTIAL，不该把更严重的形变读数盖掉。

## 三、判据来源

不是新拍的口径，是 `docs/1003` 的两条正当理由（材质分区/遮盖、跨关节长壳自建骨链）操作化：

- `materials` 对应「材质分区」——四件全是 1，皮肤/衣料/鞋/发共用一槽；
- `named_parts` 对应「长壳拆出」——裙摆、双马尾、大袖应独立成件并自建骨链，实际全在 Body 里；
- `max_shell_share` 对应「有没有焊死成一体」——三件最大壳 21%–23%，说明主体是一整块。

## 四、限制

- `reports/split` 是快照，改了 blend 要重跑；`STALE_FREEZE` 那条机制没覆盖 split；
- `SPLIT_UNKNOWN` 会挡住 `PASS`，所以新资产必须跑一次 `split` 才能进 PASS；
- `split` 不判断「拆得对不对」（部件是否按语义命名、长壳是否真加了骨链），只判断「拆没拆」。
