# 空态三支收成单源：把被抹掉的失败原因捡回来（2026-12-06）

> 一句话：`#stats` 的三条空态（无源 / 加载失败 / 非缺陷导出）原来在 `loadJson()` 和 `renderStats()` 各写一套，而前者必然被后者覆盖——于是「加载失败」的真实原因（HTTP  status、JSON 解析错）在用户看见之前就被抹掉了；收进 `js/empty_stats.js` 后文案只有一份，原因保留并截断。
> 服役：证据
> 来源：本机实测（`empty_stats.test.mjs` 23 条 + `viewer_contract_check --fixture` 全通过，含新增两个真浏览器空态项）
> 状态：已落地

## 一、拆前是什么样

`loadJson()` 里：

```js
if (!url) { D = {...no_source}; $('stats').textContent = '未选数据源：到「数据源」页挑一件 defect 读数…'; return; }
catch (e) { D = {...load_error: String(e)}; $('stats').textContent = `⚠ 数据加载失败：${url}（${e}）。…`; }
```

`renderStats()` 里同一状态又写一遍，且**必然后执行**（调用点 `3316→3320`、`3997→4000` 都是 `await loadJson(DATA); renderStats();`）：

```js
} else if (D.load_error) { $('stats').textContent = `⚠ 数据加载失败：${DATA}。请到「数据源」选可用项。`; }
```

结果是两条实病：

1. **失败原因被吞**：用户只看到「失败了」，分不清 404、JSON 坏、还是服务没起。这恰恰是排查时最需要的信息。
2. **`no_source` 两套措辞**：`loadJson` 那句只闪一帧，实际看到的是 `renderStats` 的版本——两段文案长期并存，改一处另一处不会跟。

## 二、收敛后的形状

```js
statsEmpty({ D, DATA, curAsset, metas, esc }) → null | { kind, text? , html? }
// kind: 'no_source' | 'load_error' | 'not_defect'
```

- 判据顺序固定：`no_source` > `load_error` > `not_defect` > `null`（与拆前 if-else 链一致）。
- `metas` **显式入参且不给默认值**——与 `js/match.js` 同一约定：漏传直接抛 `metas 必须是数组`，不静默降级成「本资产无读数」那条看着正常的空态。
- `no_source` 三态：无资产 / 有资产无指针件（带补跑命令）/ 有匹配件（点名 + 引导点开）。`matchNote`、`glbStemOf` 直接从 `configs.js` 取，措辞不另造。
- `load_error` 的原因截 120 字后过 `esc`：既不撑爆一行，也不注入 HTML。
- `not_defect` 走 `html` 支（与其它两支的 `textContent` 不同，外壳 `<div class="row">` 原样保留）。

`app.js` 侧两处都只调它：`loadJson` 写即时反馈、`renderStats` 写最终态，**同一函数、同一句**；`renderStats` 里 `_dm`（本读数归属）只在非空态才算。

## 三、验收

- `empty_stats.test.mjs` 23 条：三支判据优先级、`no_source` 三态逐字符、补跑命令的单反斜杠（`python _rigcheck\run.py deliver … --out <dir>\asset.json --poses`）、原因截 120 字 + `esc`、`not_defect` 老 shell 结构、空 `D` 落 `not_defect` 而非 `null`（否则会落进行表打空白）、漏传 `metas` 必抛。
- `viewer_contract_check --fixture` 新增三项真浏览器验收：
  - `?tab=defect`（无 `data=`）→ `#stats` 恰为「未选资产、未选数据源：3D 保持空白。」；
  - 同一页 `#statsLive` 同步播报（空态不能只有视觉区）；
  - `?data=/__no_such__/…` → 文案含「（Error: HTTP 404）」——这一条就是本次修的 bug，拆前这里只剩「失败了」。
- 全量回归 245 条 OK，`table 0 过期`、`docs_lint 0 问题`。

## 四、P3 剩余

`renderStats` 正常分支（12 行行表）已在 `docs/1023`；本次之后 `renderStats` 本体约 20 行，只剩 `statsRows` 调用与 `poseCount` 回写，不再有可抽的判据。`renderAssetLevel` 25 行、三个报告块在 `util.js`（`docs/1027 §六`、`docs/1029 §四` 已两次更正），**不需要再拆**。P3 的结构性拆分到此为止，剩下的量在 P4（异常与退出码收敛）与 P5（测试补位）。
