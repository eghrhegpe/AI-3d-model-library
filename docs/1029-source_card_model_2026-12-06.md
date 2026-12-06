# 数据源卡片的摘要行：把「一屏两口径」钉成判据（2026-12-06）

> 一句话：`renderSources()` 的卡片区里，色阶取谁家的 gate、贴图非 2 的幂怎么标、错误堆栈截多长、推定服装加不加括注——四条判据都藏在模板字符串里；收进 `sourceCard()` 后由单测钉住，模板逐字符不变。
> 服役：证据
> 来源：本机实测（`source_picker.test.mjs` 28 条 + `viewer_contract_check --fixture` 全通过）
> 状态：已落地

## 一、抽出去的四条判据

| 判据 | 拆前 | 风险 |
|---|---|---|
| 色阶 gate | `sevCss(m.sev_max, m.gate_mm \|\| gate)` 埋在模板里 | 拿当前资产的 gate 给别人的读数上色 = 同屏两种口径（R38-F32 的老病，面最大） |
| 非 2 的幂 | `texInfo` 三元 | 贴图尺寸缺失时容易编造 `×`，或漏黄标 |
| 错误截断 | `String(m.error).slice(0,80)` | 截断长度与包裹（`span.warn`）是隐性约定 |
| 推定服装 | `outfit_inferred` → `（推定）` | 缺服装时不能留空括注 |

## 二、签名与注入

```js
sourceCard(m, { gate, curAssetDir, sevCss, esc, when, fmt })
// → { kindTag, metaHtml, whoHtml, bad, kind, isMine }
```

`esc` / `when` / `fmt` / `sevCss` 全部由调用方注入：模块不引 `app.js` 的全局状态，`node` 里可直接跑。`app.js` 只剩 `<div class="irep">` 外壳与 `data-*` 属性（`data-f`/`data-bad`/`data-kind`/`data-testid` 原样保留，点击与损坏卡的交互不变）。

## 三、等价性锁

- 单测 28 条（累计）：新增 8 条覆盖「每份读数自己的 gate」「非 2 的幂黄标」「错误截 80 字且包 warn」「推定服装括注」「缺服装不留空括注」「不可渲染卡带 `[类别]` 标签」。
- 真浏览器 `viewer_contract_check --fixture` 全通过（24 项页面断言 + 数据源页选择切换 + 锐评 412 行）。
- `test_regression.TestViewerJsShape.test_datasource_card_color_uses_each_reading_gate` 原先是 grep `app.js` 的字面量，随迁改读 `js/source_picker.js`，并加一条「app.js 必须注入 `sevCss`」——模块拿空注入会静默无色，那等于口径又丢了（CI 第一轮就抓到这个，改完 243 条全过）。
- 模板逐字符对齐：`<span style="color:var(--dim)">` 的包裹位置、`<br>` 分隔、`·本资产` 绿标都在 `app.js` 外壳里保持原样。

## 四、`renderAssetLevel` 的最终结论

它只有 25 行（三个报告块在 `util.js`），**不需要再拆**。此前「约 1000 行」的估计已两次更正（`docs/1027 §六`、`docs/1028 §五`），本文件再确认一次，避免下一轮又去翻它。

## 五、余量（P3 剩下的）

- `renderStats` 的三个空态分支（`no_source` / `load_error` / 无 `positions`）：文案与判据混在全局状态读取里，抽它得先把 `curAsset`、`matches`、`DATA` 变成显式入参，成本比前四个高；建议等 `metas`/`curAsset` 收敛后再做。
- `renderAssetLevel` 的三个 `util.js` 报告块（`boneAxisHtml`/`seamSlipHtml`/`glbGateBriefHtml`）已有各自实现，但**没有单测**——按 P5「测试覆盖补位」的排序，它们属于「被 `run.py` 子命令暴露的判据」之外，优先级低于前端 js 测试。
