# 判词口径、Δ 表语义与读数新鲜度合卷（1027、1046–1048、1064–1066、1090–1091、1093，2026-12-06）

> 一句话：把「判词/读数」里所有会把不确定说成通过、把差异说成退化的口径统一：形变摘要单源（`defect_summary`）修老读数崩溃与三种措辞；首屏 `_verdict` 补 `STAGE_UNKNOWN`（指针缺失不许冒充已交付）；151/151 Δ 对照全是变体 → 逐对判 `rev/variant`、变体只列差异；判据方向由受控扰动标定并修 `sheet_comps` 厚度口径；Δ 带 `metric_rev`、读数新鲜度拆 `rev_retyped`、换义表由指标表 `since` 派生。
> 服役：证据
> 来源：1027、1046–1048、1064–1066、1090–1091、1093 共 10 篇；原件已入 `_archive/` 保号。
> 状态：2026-12-06 落地；`test_verdict` 12、`test_verdict_audit` 9、`test_diff_metric_rev` 9、`test_diff_mode` 16、`test_freshness_states` 18、`test_criterion_probe` 13、`test_part_table` 7、`defect_summary.test.mjs` 18 等；回归 335 项全过。

## 一、十件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1027 | 形变摘要单源 | 「最坏形变/超线边/接缝最坏」在 loadData、概览四卡、读数面板三处各算一份且三种措辞；收进 `js/defect_summary.js`（`seamSummary/poseSummary/gateSummary`）阈值文案只活一处；顺修老读数缺 `over` 时概览 `TypeError` 整块崩（给 `—` 不装 0） |
| 1046 | 首屏判定出口体检 | `verdict_audit.py` 用真读数 + 320 格形状网格扫 `_verdict` 9 条 return：无死出口，12 件真资产只走 3 条（SPLIT_BLOCKED 4 / DEFORM_FAIL_KNOWN 4 / PASS_NO_DEFORM 4），`PASS` 从未出现；抓出 4 件 `pointer=None` 被 `ptr is not None` 跳过 S3 分支误判 `PASS_NO_DEFORM` |
| 1065 | 阶段未知出口 | 采方案 A：`_verdict` 新增 `STAGE_UNKNOWN`，排在 `PASS_NO_DEFORM` 前；形变已有硬伤仍报 `DEFORM_FAIL_KNOWN`；12 件读数 PASS_NO_DEFORM 4→0、STAGE_UNKNOWN 0→4；`brief` 同时显示「阶段指针空」与「账本 PASS」 |
| 1047 | Δ 表对照类型 | 151 份 `obj_diff` 对照 151/151 是变体间（同源自比 0、跨版本回归 0），「平均 3.87 项恶化」是把设计差异当退化（相对幅度中位 37.9%，非噪声；自比 12 项 delta 全 0）；`cross_rev=0` 说明 `obj_diff` 从未做过真回归门禁；`discrim_power` 加对照类型分类 |
| 1048 | 判据方向标定 | 用合成网格做 7 个已知语义扰动：6/7 方向一致，`boundary_edges` 阶梯单调（挖 1×1/2×2/3×3 → Δ+4/+8/+12）；抓出 `sheet_comps` 两洞（开口薄片 Δ=0、平移改判）——根因是签名体积对世界原点求；12-12 结清：改 PCA 最小主轴厚度 `thin_m()`，与原点/朝向无关，测试翻正向断言 |
| 1064 | Δ 表口径版本 | `obj_diff.METRIC_REV=2`、`CHANGED_KEYS={"sheet_comps":2}`、`mark_stale/usable_worse`：旧 Δ 缺版本按 rev0，换过口径的列标「口径已换，勿比」并剔出恶化清单；前端 `js/diff_rev.js` 平行实现（不共享源，测试各自钉） |
| 1066 | 变体对照不算恶化 | `diff_json(mode="variant")` 输出 `worse=False`、`delta` 照旧，`mode` 随 Δ 落盘、页脚文案跟着换；同日修正过度一刀切（见 1093） |
| 1093 | 对照口径逐对判 | `obj_diff.pair_mode(a,b)` 唯一判据：两侧 stem 去 `-vN/_vN` 后同名且原本不等 → `rev`，否则 `variant`；`variant_scan.diff_mode` 退化为别名，`genintake` 第二个生产者同步接入；端到端合成树验证落盘正确；局限：只看文件名、存量 32 份 Δ 无 `mode` |
| 1091 | 读数新鲜度多一态 | `readout_freshness` 拆 `rev_retyped`（判据换义·不可比）与 `rev_skew`（旧判据可重跑）；顺序 missing→unpinned→stale→版本；前端 `FRESH_MARK` 加「判据换义·不可比」；`missing` 会盖住换义提示，`SEMANTIC_REVS` 当时靠手写 |
| 1090 | 换义表由指标派生 | `part_peek._METRICS` 变六元组 `(键, 全名, 表头短名, 格式, 判向, since)`，`SEMANTIC_REVS` 由 `since` 派生；`uv_peek` 补 `UV_SEMANTIC_REVS`（r3 UV 块数改用焊后口径）；逐件表头与单元格从 `_METRICS` 取（更正：表头「带」是 `y_band` 高度带，不是薄壳）；`test_part_table` 表头逐字快照锁契约 |

## 二、四条主线

1. **「不知道」不许说成「通过/已交付」**（1046、1065、1027）：出口穷举 + `STAGE_UNKNOWN`；空读数给 `—` 不装 0；三处同判据收成一处。
2. **差异不是退化**（1047、1066、1093）：变体间只列 `delta` 不算 `worse`；同母版 `-vN/_vN` 逐对判 `rev`；存量 Δ 无 `mode` 按非 variant。
3. **方向靠受控扰动，不靠人填**（1048）：删面/翻绕向/加鳍/复制顶点/拆块/加 UV 定符号；`sheet_comps` 改 PCA 最小厚度与原点无关，平移不变性进测试。
4. **换义不许跨版本比**（1064、1091、1090）：`metric_rev` + `stale_keys`；读数新鲜度 `rev_retyped`；换义登记由指标表 `since` 派生、UV 也接同一套。

## 三、验证与遗留

- 遗留：`STAGE_UNKNOWN` 当时只在 CLI/`status.json`，前端首屏未对齐；指针空的原因未细分；`obj_diff.worse` 在 `rev` 模式下仍存在，跨版本真回归对照（同输入不同 `tool_rev`）仍为 0；`metric_rev` 只挡换义列不判同源件；`pair_mode` 只看文件名、存量 Δ 未重算；逐件表 `since` 靠人填；`_verdict` 出口审计按行号钉断言较脆；`sheet_comps` 换口径后存量读数缓存作废。

## 四、原件索引（`_archive/`，保号留档）

- [1027-defect_summary_single_source_2026-12-06.md](_archive/1027-defect_summary_single_source_2026-12-06.md)
- [1046-首屏判定出口体检_2026-12-06.md](_archive/1046-首屏判定出口体检_2026-12-06.md)
- [1047-Δ表对照类型_2026-12-06.md](_archive/1047-Δ表对照类型_2026-12-06.md)
- [1048-判据方向标定_2026-12-06.md](_archive/1048-判据方向标定_2026-12-06.md)
- [1064-Δ表口径版本_2026-12-06.md](_archive/1064-Δ表口径版本_2026-12-06.md)
- [1065-阶段未知出口_2026-12-06.md](_archive/1065-阶段未知出口_2026-12-06.md)
- [1066-变体对照不算恶化_2026-12-06.md](_archive/1066-变体对照不算恶化_2026-12-06.md)
- [1090-换义表由指标派生_2026-12-06.md](_archive/1090-换义表由指标派生_2026-12-06.md)
- [1091-读数新鲜度分换义_2026-12-06.md](_archive/1091-读数新鲜度分换义_2026-12-06.md)
- [1093-对照口径逐对判定_2026-12-06.md](_archive/1093-对照口径逐对判定_2026-12-06.md)