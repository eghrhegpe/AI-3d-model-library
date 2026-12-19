# 形变摘要判据单源：一处判，三处显示（2026-12-06）

> 一句话：同一张页面上，「最坏形变 / 超线边 / 接缝最坏」在 loadData、概览四卡、读数面板三处各算一份，连「仅样本」的措辞都有三种写法；收进 `js/defect_summary.js` 后阈值与文案只活一处，顺带修掉老读数缺 `over` 时概览整块崩溃。
> 服役：证据
> 来源：本机实测（`defect_summary.test.mjs` 18 条 + `stats_rows.test.mjs` 26 条 + `viewer_contract_check --fixture` 全通过）
> 状态：已落地

## 一、三份拷贝长什么样

| 判据 | ① loadData（驱动 #stats 与概览） | ② 概览四卡 `metric()` | ③ `stats_rows.statsRows()` |
|---|---|---|---|
| 最坏姿态 | `worstPose(D.poses)` | `worstPose(poses)` 再算一遍 | `worstPose(poses)` 第三次 |
| 超线边 | — | `worst.over.toLocaleString()` | `${wp?.over ?? '—'}` |
| 接缝最坏 | `seamFull` 分叉 + 措辞 A（带「合批」） | 兜底措辞 B（`导出样本内最坏 · 同壳+跨连通块合批`） | 措辞 C（我上一轮写的「老读数」版） |
| gate 说明 | — | `身高 … × 0.9% · 读数归属 …` | `mm（… · 身高 … × 0.9%）` |

`docs/795` 的原则是「判据的数值只住脚本常量，含义只住一份文档」，这页正好反过来：**同一判据三个实现，各自演化**。上一轮我抽 `stats_rows` 时又加了第三份措辞，等于亲手复制了这个病。

## 二、收口后的形状

`js/defect_summary.js`（新，纯函数）：

- `seamSummary(D)` → `{full, text, note}`：全量真值优先（`seam_worst_mm != null`，**0 也算**），否则退导出样本最大并明写「需重出 defect」；一句措辞到底。
- `poseSummary(D, gate)` → `{poses, count, worst, maxMmText, ratioText, overText, overKnown, overTotalText, posedCount}`。
- `gateSummary(D, ga, gate, gateSrc, owner)` → `{value, note, owner}`。

接线：`loadData` 的接缝块退化为「调 `seamSummary` 后挂全局」；概览四卡与 `statsRows` 都改成读这三个函数。`app.js` 里不再出现 `仅导出样本最大` 这类字面量（现在只出现在 `defect_summary.js` 一处）。

## 三、顺手抓到两个真 bug

1. **概览在老读数上整块崩**：`worst.over.toLocaleString()` 没有兜底，`over` 缺失（早期导出器不写这个字段）→ `TypeError`，四卡与后续渲染全部中断。现在 `overText` 给 `—`，并在注里写明「该读数无 over 字段」——空读数不能装成真值 0。
2. **接缝措辞三种写法**：同一个判据在三个位置各说各话（带/不带「合批」、写「老读数」），读者无法判断哪句是权威。现在只剩一句，且由 `seamSummary` 产出。

## 四、等价性锁

- 单测 18 条（新）：全量/零值/样本/无样本四种分叉、`over` 缺失不抛、计数口径、身高回落顺序（本读数 → 指针件 → `?`）。
- `stats_rows.test.mjs` 26 条继续全过（它现在透过 `defect_summary` 取值，断言没改）。
- 真浏览器 `viewer/viewer_contract_check.py --fixture` 全通过（24 项页面断言 + 412 行锐评）。

## 五、一处说明：vMode 重构随本提交落地

并行会话在途的「白模页不染 UV 密度、每页记住自己的 vMode」改动正好压在同一批文件上（`app.js`/`configs.js`/`index.html`）。本轮接线必须动 `app.js`，两者无法分开提交——所以本提交同时包含那份重构，**已用契约检查验证两件事同时成立**（`vModeAllowed` 按页放行 + 四卡读单源）。这不是替对方背书，而是工作区只有一份文件时唯一能保证 `HEAD` 自洽的做法。

## 六、下一步

- `renderAssetLevel` 是最后一个大块（约 1000 行），它同时绑 3D 视口、URL 与写回接口，边界不在这一层——真要做，先拆「读 status 的三块（骨位/接缝错位/结构闸门）→ HTML」，写回与视口留原地。
- `docs/1021`/`1023` 的写法可以退休了：后续每个 tab 的试点都按「纯判据进 `js/`、DOM 留 `app.js`、判据单测 + 契约检查」三层来，不必每篇再解释一遍方法论——只写「这个 tab 的判据是哪几条、怎么钉住的」。
