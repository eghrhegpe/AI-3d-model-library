# 193 · 形变界面可靠性 / 实用性 / 易上手三维评估与优化（2026-12-01）

> 缘起：三子代理并行审计 defect_viewer 的形变界面——可靠性（静态审查）、契约与上手门槛（验收闸）、
> 实际上手（浏览器实测）。结论：界面读数**可信**（历史静默坏法与 181 低报口径均已修），
> 但审计坐实 1 个真实误读窗口 + 4 条 P2 隐患，本轮全部修掉。
> 台账见 R14-2026-12-01-viewer-deform-reliability（F7~F13，证据与状态在 `_rigcheck/reports/critique/ledger.json`）。

## 一、三维结论

| 维度 | 结论 | 依据 |
|---|---|---|
| 可靠性 | 可信；坐实 1 真缺陷 + 4 P2 | 6 JS 全过 ESM check（历史 TDZ/重绑定两类静默坏法现存代码无）；display 走 `poses[].over` 全量真值 |
| 实用性 | 强 | 概览四卡带「×gate / 真值 vs 导出样本」标注；定位一次问题 3 步（概览→点排行→3D+读数表） |
| 易上手 | 新用户 5 分钟内可定位 | 实测选资产→形变定位→点排行→3D+读数表约 4 步 1–2 分钟；空态有红条+补跑命令，非无报错空白 |

## 二、坐实的问题（全部已修）

| 发现 | 性质 | 修法 |
|---|---|---|
| R14-F8 跨资产误读窗口 | P1 真缺陷 | `dWarn` 改按已加载 DATA 归属判定（`dm.asset≠curAsset.dir` 常亮 + 一键切回本资产） |
| R14-F9 5 处读 `poses[0]` 当最坏 | P2 隐含契约 | `util.worstPose()` 按 `max_mm` reduce，替换 3 处展示侧 |
| R14-F10 `poses[i].over` 缺字段白屏 | P2 | `normalizeD` 补 pose 级 `over=0/seam=[]/bones=[]` |
| R14-F11 `fSeam/fCross` else-if 互斥 | P2 语义误导 | 改显式 AND（跨件是接缝子集） |
| R14-F12 整包 D 灌 console | P3 性能 | 两处只打 `DATA + poses` 数 |

`selectPose` 按下标索引、姿态排行表本地排序的 `poses` 原始下标语义**保留**——排序副本只用于展示，
`data-pose-index` 仍指向 `D.poses` 原始下标，URL/探针口径不破。

## 三、既成设计，别推翻

「换资产不换读数」是 1692/1713 定案的跨资产对照能力（下拉分组、归属徽章、深链调试都依赖它）。
本轮**不收回**该能力，只把它的误读窗口（旧数据表格 + 「本资产无读数」红条并存，实测茉子页仍渲染丛雨
21,292 条超线边）压到最小：跨资产时 `dWarn` 常亮 `dwarn.bad` 写明「下方数字与 3D 都是 X 的，勿据此
判读当前资产」，本资产有读数时给 `vw-defect-warn-own` 一键切回（点击走 `switchData(hit.meta.file)`，
落地后自动转为「非指针件」警告）。

## 四、回归口径

改动全在 `_rigcheck/defect_viewer/`（app.js / js/util.js / contract.json / viewer.css），工具仓单独提交。
回归三条：`run.py doctor` 的 viewer_js_syntax（ESM）+ viewer_ai_contract（testid 清单）全绿；
`viewer_contract_check.py` 13 项、`viewer_a11y_check.py` 14 项运行时全绿；浏览器实测跨资产冲突态
（茉子/丛雨）警告常亮、一键切回生效。
