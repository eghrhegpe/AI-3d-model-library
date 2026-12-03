# 193 · 形变界面可靠性 / 实用性 / 易上手三维评估与优化（2026-12-01）

> 一句话：**形变界面（defect_viewer）可靠性/实用性/易上手三维评估 + 优化**：三子代理（静态审查/契约与上手门槛/浏览器实测）+ 主代理补测。结论：读数**可信**（历史 TDZ/ESM 重绑定两类静默坏法现状代码无、6 JS 全过 ESM check、display 走 `poses[].over` 全量真值，docs/181 低报口径已修），但坐实 1 个 P1 误读窗口 + 4 条 P2。修掉：①跨资产读数「旧数据表格 + 本资产无读数红条并存」（`dWarn` 原先只按本资产最好匹配判、不按已加载 DATA 归属判，跨资产且本资产有 exact 时警告静默隐藏）→ 改按 `dm.asset≠curAsset.dir` 常亮 + 一键切回本资产（`vw-defect-warn-own`）；②5 处读 `poses[0]` 当最坏依赖导出器降序的隐含契约 → `util.worstPose()` 按 `max_mm` reduce；③`normalizeD` 补 pose 级 `over/seam/bones` 缺省（旧/坏读数缺字段不再 `toLocaleString` 白屏）；④`fSeam/fCross` else-if 互斥改显式 AND；⑤两处整包 `console.log` 只打计数。「换资产不换读数」是 1692/1713 既成设计（跨资产对照），本轮不收回只压误读窗口。台账 R14-2026-12-01-viewer-deform-reliability（F7~F13）
> 服役：证据
> 来源：`_rigcheck/defect_viewer/{app.js,js/util.js,contract.json,viewer.css}`；doctor viewer_js_syntax + contract 13 项 + a11y 14 项全绿、浏览器实测茉子/丛雨冲突态常亮与一键切回生效
> 状态：12-01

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

## 三点五、复审（092e0df 上再派两子代理）落地两条回归修正

第二轮复审坐实 092e0df 自身引入的两条回归，已补修：

| 发现 | 性质 | 修法 |
|---|---|---|
| R14-F14 白模路径 dWarn 误判 | 092e0df 引入的回归 | `openVariant3D` 走 `/api/obj-three`（`obj_three.build` 返回体**无 `asset` 字段**）→ `dm.asset` undefined → 落「归属未知」黄条。白模恒属当前资产、本就没 defect 读数，黄条不对口。修：`dWarn` 加 `D.generated_kind==='obj_three'` 分支直接隐藏（复用 2603/3194 现成判据）；浏览器实测白模路径 `warnHidden=true` |
| R14-F15 一键切回进损坏文件 | 092e0df 引入的回归 | `matchAssetDefect` 的 `own` 列表不过滤 `m.error`（后端「⚠ 数据损坏」项），一键切回与 `setAsset` 自动跳转可能切进损坏文件 → `load_error` 红屏。修：`own` 过滤 `!m.error`；全损坏时退 `how='none'` 走红条补跑指引（损坏读数的恢复路径） |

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
第二轮（F14/F15）再补：白模路径（`?tab=variant&vtab=3d` 深链直达 obj-three）`warnHidden=true`、
无「归属未知」黄条；doctor viewer 三项契约复查全绿。

## 五、落地（R14-F16~F18：实用程度复审三条挂起项）

第三轮从「实用程度」多方向复审（含截图实测页面现状）坐实三条 P2 实用缺口，本轮全部落地，
台账 R14-F16/F17/F18 已转「采纳」（`_rigcheck/reports/critique/ledger.json`，`run.py critique .` 0 问题）。

| 发现 | 缺口 | 落地修法 |
|---|---|---|
| R14-F16 诊断/验收口径缺口 | 形变页数字是 `defect_export` 对 GLB 重跑姿态的**诊断读数**，交付判词认 `asset.json` 的 `known_limits`/`over_total` 与 `glb_probe`，两者可分叉（`docs/176` 4 骨裁剪/纯 FK 复核）；页面无措辞说明，新用户可能把 3D 红线 / 读数表的 mm 直接当交付结论 | 概览加**第 4 步警示行**（`dstep-note`，黄边，testid `vw-defect-caliber`）+ 读数表 `enote` 尾部补「本表是诊断读数，交付判词认 `known_limits`/`over_total` 与 `glb_probe`——两者可分叉」 |
| R14-F17 机读缺主骨字段 | `snapshot().poses[]` 只带 `{i,label,max_mm,over}`，脚本/AI 答「哪根骨撕裂」得再去解析 `#edgeTable` 文本，机读与人工口径不一致 | `snapshot()` 的 `poses[]` 补 `bone`（`boneName(p.bones[0])`，`app.js:3366`），`contract.json` 的 `js_api.snapshot_fields.poses` 描述同步；实测 `snapshot().poses[0].bone='DEF-spine'` |
| R14-F18 老读数缺 `mode` 字段 | 存量 `defect_congyu_textured.json` 无 `mode`（None），数据源页该行显「—」；与同目录 `defect_congyu_quad`（`mode=structure`）并排缺「结构/形变」区分 | 前后端**两侧同口径兜底**：`util.js` `normalizeD`（`d.mode==null` 时按 `poses.length` 判 `deform/structure`）+ `viewer_serve.py` `defect_meta`（`"mode": d.get("mode") or ("deform" if poses else "structure")`，重启实测 `congyu_textured` `None→deform`） |

**回归**：`run.py doctor` viewer 三项契约（js_syntax / ai_contract / a11y）全绿；`run.py critique .` 0 问题；
浏览器实测——概览第 4 步警示行渲染、数据源页 `congyu_textured` mode 由「—」变「deform」、
`snapshot().poses[0].bone` 出数。改动落在 `app.js`/`js/util.js`/`viewer.css`/`contract.json`（前端）+
`viewer_serve.py`（后端），工具仓单独提交；AGENTS.md 已加一行触发器（「形变页数字是诊断读数」）指回本文件 §五。
