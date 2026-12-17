# 1182 规则表接通 + 阈值相对化 + 适用范围声明

> 一句话：基线 `10e4ffc` 起三类改动的差异性质——规则表接通、阈值相对化、适用范围声明，逐条写清性质与边界。
> 服役：证据
> 来源：本机实测 2026-12-08（差异逐条分类）
> 状态：12-08 建

> 基线锚点：`10e4ffc`。本轮分三类改动，差异性质逐条声明。

## 1. 差异性质分类

| 改动 | 性质 | 证据 |
|---|---|---|
| `--rules` 接入 `tripo_stageb` / `bind_flow` | **能力接通**，默认路径不变 | `WIRE_OK True`；端到端 `[rules] loaded` |
| 阈值相对化（`rel_tol` × 身高） | **口径变更**，仅显式传 `--rules` 时生效 | 基线 9 条 0 diff；相对口径下 `bad_ratio` 0 → 0.69% |
| 聚合器未知键守卫 | **接口收紧** | 未知键 raise，实测 `caught` |
| `docs/002 §12.1` 声明 | 文档 | — |

## 2. 规则表真正被用上（修死代码）

`tripo_stageb`：`_rules = assetrules.load(kv("--rules"))` → `ra.audit(..., allow=_allow)`、`bc.run(..., tol_mm=resolve_tol(...))`。
`bind_flow`：`assetrules.load(o.get("rules"))` → 同。

验证脚本（模拟入口同一调用路径，`stageB_a3`）：

| 断点 | 结果 |
|---|---|
| `audit` 不传 allow | `foreign=['hair_01','hair_02']` → `FAIL_FOREIGN_BONE` |
| `audit` 传 `rules.allow_bones` | `foreign=[]` → `OK` |
| `run(tol=rules 值)` | 结果里 `tol_mm=2.0`（当时规则为绝对值） |
| 总判定 | `WIRE_OK True` |

端到端（`stageA_headlong.blend` → `tripo_stageb --rules`）：

```
[rules] loaded allow=['hair_01','hair_02'] tol=None rel=0.00118
[rig_audit] OK foreign=[] graft=0 dead=0
[bind_contract] OK samples=7575 mean=0.091mm bad_ratio=0.0273
[export] /tmp/e2e.glb
[stageb] saved /tmp/e2e.blend
```

这是「规则 → 入口 → 判据 → 导出」整条路径第一次跑通，不再是静态接线。

## 3. 阈值相对化：含义变了，判定没翻

`resolve_tol` 优先级：`--tol-mm` > 规则绝对 `tol_mm` > 规则相对 `rel_tol × 场景高` > 兜底 2.0。

| 口径 | tol | `bad_ratio`（head 链） | verdict |
|---|---|---|---|
| 绝对（基线） | 2.0 mm | 0.0000 | `OK` |
| 相对（身高 999.5 mm × 0.118%） | **1.1794 mm** | **0.0069** | `OK`（未翻转） |

结论按用户要求分两栏记录：**阈值含义变了（绝对剔除物理尺度依赖）**，**判定结果没变（`OK` 仍 `OK`）**，但暴露出 0.69% 的顶点在 1.18 mm 口径下超限——旧 2 mm 口径把这部分误差放过了。这不是回归失败，是口径修正的可观测证据。

基线 9 条（不传 `--rules`）**仍逐字 0 diff**，默认路径未变。

## 4. 袖口：按相对口径重新判定 → 降级为已知失效

`STRETCH_CLOTH` 本身是**比值判据**（最坏边长 / 静止边长 = 40.2×），已是尺度无关口径；相对化不改变它。结论：**仍超限**。
按既定决策：不拍板 A/B/C，把袖口 719 面从「仅登记原权」正式改为**已知失效项**，写入 `docs/002 §12.1` 第 4 条。

## 5. 聚合器：未知键直接 raise

`rig_gate.KNOWN_KEYS` 登记各层合法键；未登记键 `raise ValueError`，不猜。
实测：`brand_new_key` 被 `caught`；真实 4 文件聚合仍正常（`contract:no_bind` 归因正确）。
这比 payload 版本字段轻，且堵住了「新增同名字段导致静默误分类」的通道。

## 6. 明确不做

- **不为非 Rigify 骨架泛化判据**。骨名映射属于映射层，不属于判据层；塞进来只会把「不可判」包装成「通过」。
- **不加 payload 版本字段**。用 `KNOWN_KEYS` 守卫替代。

## 7. 剩余风险

- 相对阈值的基准取「场景 z 范围」，若场景含地面/道具（非角色），会抬高身高、放宽阈值。
- `bind_flow` 的 `resolve_tol` 用的是内存网格集合，与 `bind_contract` CLI 的 `--mesh` 过滤可能不同源。
- `head_tip` 的端到端：本轮跑的是 `stageA_headlong.blend`（metarig 已修），`joints → smart_metarig → stageA` 那一段仍未端到端重跑。
