# 读数面板的行模型：P3 试点第二步（2026-12-06）

> 一句话：`renderStats` 的 12 行里有 5 个判据（结构模式后缀 / gate 口径差 0.05 / 接缝最坏「全量 vs 仅样本」/ 清单有却 0 跑成 / `posed_positions` 计数）夹在 innerHTML 模板里，只能开浏览器比对；行表外移到 `js/stats_rows.js` 后由 node 单测钉住，DOM 片段仍由同一个模板函数拼。
> 服役：证据
> 来源：本机实测（`stats_rows.test.mjs` 26 条 + `viewer/viewer_contract_check.py --fixture` 全通过）
> 状态：已落地

## 一、抽了什么

`js/stats_rows.js`（新，纯函数）：

- `statsRows({D, dm, curAssetDir, ga, gate, gateSrc, sevCss})` → `{rows, posesCount, posedCount}`；每行是 `{key, label, value, unit?, raw?}`，`value` 里需要内联样式的（归属的绿/黄、最坏滑移的色阶）在模块内拼好，`esc` 也在这里做。
- `statsRowHtml(row)` → `<div class="row"><span>…</span><b[ style="font-weight:400"]>值<i> 单位</i></b></div>`，与拆前 `renderStats` 里的 `row()` 逐字符一致。
- `GATE_DIFF_EPS = 0.05`：导出成常量，`spec` 能读、文档不必再手抄。

留在 `app.js` 的：`#stats.innerHTML` 的赋值、`#poseCount`、`syncStatsLive()`、空态三分支（`no_source` / `load_error` / 无 `positions`）——这些读全局状态，本轮不动。

## 二、五条判据现在可执行了

| 判据 | 拆前 | 拆后 |
|---|---|---|
| 结构模式后缀 | `D.mode === 'structure'` 埋在模板三元里 | 单测断言 `deform.json（结构模式）` |
| gate 口径差 | `Math.abs(a-b) > 0.05` | 先按 0.001mm 归整再比（见下） |
| 接缝最坏 | `seam_worst_mm != null` 分叉 | 断言「0 也算全量」；无全量字段才退样本最大并写明 |
| 清单有却 0 跑成 | `poses_selected` 分支 | 断言出现「空读数≠无超线」 |
| 变形快照 | `filter(p => p.posed_positions)` | 断言 3 条姿态里只数 2 条 |

## 三、顺带修掉一个潜伏的真差边界 bug

`Math.abs(9 - 9.05)` 在 IEEE754 里是 `0.05000000000000071`，所以**恰好差 0.05mm** 时 `> 0.05` 为真——与代码注释「等于不算」相反，也与「口径差」这行想表达的意思相反。现在先 `Math.round(gap*1000)/1000` 再比：9 与 9.05 归整后正好 0.05，不报；9 与 9.06 报。这是本轮唯一的语义变化，写在这里备案。

另一个顺带：`n_verts` 缺失时原实现 `D.n_verts.toLocaleString()` 会抛（整块读数渲染炸掉），新版给 `—`。属兜底加固，不影响正常读数。

## 四、等价性锁

1. **单测 26 条**：五条判据逐条断言 + 一行 HTML 逐字符等价 + 每行恰好一个 `.row`。
2. **真浏览器契约**：`viewer/viewer_contract_check.py --fixture` 全通过（含 24 项页面断言与 412 行锐评）。
3. **模板同源**：行片段只由 `statsRowHtml` 产出，`app.js` 不再有第二份 `<div class="row">` 模板。

## 五、下一步与余量

- 同法下一个候选：`renderDefectOverview`（1874 起）——它把 `#stats` 的同一批读数再算一遍成卡片，是「两处各算一份」的高风险点；抽完可以让两者共用 `statsRows` 的结果。
- `renderAssetLevel`（约 1000 行）仍放最后：它同时绑 3D 视口、URL 与写回接口。
- 局限：`app.js` 仍 3990 行（本轮净减 18 行：模板行搬走，接线与空态留着）；本轮只切「读数面板行模型」，`#stats` 的三个空态分支没动（它们读 `curAsset`/`matches`，属状态层）。
