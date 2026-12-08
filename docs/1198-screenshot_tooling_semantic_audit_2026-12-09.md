# 1198 · 截图链语义审计与 status 口径收口（2026-12-09）

> 一句话：**`status` 只量证据信封，不量 QA**。本轮给 `shot_manifest/v2` 加 `status_scope="evidence"` 与 `evidence_status` 镜像，`shot_audit` 并列汇总并检测漂移；同时更正上一稿「grid 判据已过期」的错误结论——判据早已换成 sidecar，BLOCKED 只是 e3 段还没有新行。
> 服役：现役
> 来源：用户「看看项目位置，你能不能继承上述对话」→「试试看」
> 状态：2026-12-09 收口；`status_scope` 字段与本文同批落地，实测数据为当日重跑

工程：`~/dev/AI-3d-model-library/_rigcheck`（独立仓库，master）。
本文替代上一轮留在会话目录里的同名草稿（`38458855970923010/screenshot_tooling_semantic_audit_2026-12-09.md`）。

## 结论

`grid` 退役后 `shot.py hits` 的判据**已经修好**，不是过期判据：`covered`/`full` 已改为看 `pose_sidecar.json`，`CURRENT_EPOCH=e3`，旧的 `grid_emitted` 只作历史字段。

当前 `shot.py hits` 仍报 BLOCKED，原因是 **e3 段还没有新行**（`ev=e3:0/0`），下一次带 sidecar 的渲染才开始填。旧草稿把这条写成「判据本身已过期」，与 §1 自相矛盾，此处更正。

## 本轮改动：status 只代表证据信封

`shot_manifest/v2` 新增两个加法字段（不升版本，加法字段不升）：

| 字段 | 含义 |
|---|---|
| `status_scope` | 恒为 `"evidence"`，声明 `status` 的度量范围 |
| `evidence_status` | `status` 的规范名镜像，两者应恒等 |

口径：

- `status = verified` 只表示「四视图齐 + selfcheck 在」，**不表示 QA 通过**。
- 验收结论只看 `qa_verdict`。生产 12 件当前是 `verified + pass`，所以过去不炸；但 fixture 里确实存在 `verified + fail`，说明混读会误导。
- `shot_audit --root` 现在同时输出 `status`（原始字段）与 `evidence_status`（规范口径）与 `qa_verdict`，并新增 `status_scope_drift`：两者不等或 `status_scope` 非 `evidence` 时进 warnings，不再静默。

改前已备份 12 件原清单到 `reports/archive/status_scope_2026-12-09/`（`reports/shots` 不在 git 跟踪内，没有版本回退）。

## 当前实测（本次重跑，非引用）

| 项 | 实测 |
|---|---|
| 生产资产 | 12 件，12 contact，12 sidecar，12 manifest |
| `_grid.png` | 0 |
| manifest 合计 | 67,672 B（加字段前 66,940 B，+732 B / +1.1%） |
| contact_index 合计 | 124,688 B |
| `shot_audit --root` | errors=0，warnings=2 |
| `layout.status` / `evidence_status` / `qa` | `{verified:12}` / `{verified:12}` / `{pass:12}`，drift=[] |
| `dual_evidence_audit`（12 件） | 12/12 PASS |
| `test_regression.py` | 353 OK（expected failures=6） |
| `shot.py hits` | BLOCKED，`ev=e3:0/0(0%)`、`covered 2/20` |
| koharu 朝向 | `front_dir=[0,-1,0]`、`front_source=manual_override` |

剩余 2 条 warning 未变：顶层 `reports/vrt` 14 个历史 fixture 目录、5 个测试仍引用 `visual_proof` 路径（删链前必须先清这两处）。

## 剩余语义债（更新后）

1. ~~`shot.py` grid 判据~~：已换 sidecar/evidence 口径（`ed838c9`）。
2. ~~`status` 语义~~：本轮加 `status_scope` + `evidence_status`，审计并列汇总并检测漂移。
3. **`contact_index` 升 v2**（中低）：12/12 已用 `info.selfcheck` 引用、`info.views` 已移除；schema 仍是 v1，`info.selfcheck` 仍可选。可把「有 selfcheck 时不得再写 views」变成硬约束。
4. **20 个无 `view_signature` baseline entry**（低）：基线 68 entry，48 有签名，20 无签名，集中在 `fangnai`/`congyu_sym`/`lian`/`luhua`/`matsuri_tripo` 的旧 env。最新一轮重渲会自然淘汰，不建议回填。
5. **结构层**：`run.py` 5,507 行、两套渲染入口。「砍半」未批准为执行项，Tier 1 只做不丢能力的收口。

## 不建议现在做

- 继续削 `check_meta` 的 `cause/summary`：约 5 KB，收益小。
- 回填 20 个旧 env 签名：风险大于收益。
- 直接删 `visual_proof` 旧 grid 兜底：`reports/vrt` 与 5 个测试还引用。

## 工作树提醒

`_rigcheck` 当前有 8 个未提交改动（`asset_contract.py`、`part_split.py`、`postbind_suite.py`、`split_contract.py`、`split_head_body.py`、`test_part_split_unrig.py`、`test_xatlas_pack.py`、`tests/make_clean_fixture.py`、`xatlas_pack.py`）与未跟踪 `b1probe/`，属于「白模×UV」线，不属于截图链，提交时不要混进来。
