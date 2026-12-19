# 1052 · 查看器切读数竞态：慢 A 晚到不覆盖快 B

> 一句话：**`switchData/loadJson` 加代次号，慢 A 晚到只被丢弃**；改前 `data=/fake/fast` 但 `verts=111`（A 的读数），改后 `verts=222`。
> 服役：证据
> 来源：用户「试试看」（继续分析 GUI 可靠性）
> 状态：2026-12-06 落地；契约 28/28、定向回归 12 条

日期：2026-12-06
范围：`_rigcheck/defect_viewer/app.js`、`_rigcheck/viewer/viewer_contract_check.py`、`_rigcheck/tests/test_regression.py`

## 症状

数据源/资产切得快时，界面可能显示「资产名是 B、读数是 A」：

- `switchData()` 在 `await` 之前就把全局 `DATA` 写成 A；
- `loadJson()` 拿到 A 的响应后直接写全局 `D`，没有「这次请求还是不是最新」的判断；
- 用户紧接着切到 B，B 先返回并渲染；A 的慢响应晚到，把 A 的 `D` 重新铺到 B 的页面上。

它不会白屏，所以比白屏更难发现。形变/UV/贴图各页只要读 `D`，都可能出现跨资产错配。

## 改法

1. `app.js` 增加 `_switchSeq` 代次号。
2. `loadJson(url, token = null)` 在写 `D` 之前检查 `token === _switchSeq`；缓存命中、`fetch` 成功、异常分支都不例外。过期请求返回 `false`，不写 `D`、不写错误文案。
3. `switchData()` 进入时 `const seq = ++_switchSeq`；**不再在 await 前写 `DATA`**。只有 `loadJson` 成功且 `seq` 仍是最新时，才提交 `DATA`、`recomputeGate()`、`applyData()`、`renderStats()`、`syncUrl()` 和 `emitState()`。
4. `opts.fresh` 的 `metasFresh()` 之后也检查代次，避免旧 fresh 流程继续清缓存/提交；`catch` 同样丢弃过期失败，避免旧请求把新页面切到错误页。

## 证据

契约新增活页检查：页面内把 `fetch` 换成可控延迟，慢 A 延迟 800ms、快 B 立即返回，间隔 50ms 连续调用 `switchData`。期望最终 `data=/fake/fast`、`verts=222`，且快照 `data` 也是 fast。

- 同一探针在 `66056be` 旧 `app.js` 上实测：`data=/fake/fast` 但 `verts=111`、`gate=1.11`，即 B 的资产名下面铺着 A 的读数；修复后为 `verts=222`、`gate=2.22`。
- `viewer/viewer_contract_check.py --fixture`：**28/28 通过**，其中新增项
  `慢 A 晚到不覆盖快 B（switchData 代次）` 为
  `data=/fake/fast verts=222 snap=/fake/fast`。
- `viewer/viewer_contract_check.py --boot-only`：4/4 通过。
- `tests/test_viewer_nogl.py`：静态 17 项、端到端 3 项通过。
- `test_regression` 定向：`TestViewerContractFixture`、`TestViewerSwitchRaceGuard`、`TestViewerPayloadPerf` 共 11 条通过。
- 新增源码守卫 `TestViewerSwitchRaceGuard.test_switch_data_commits_only_after_current_load`，防止退回「先写 DATA 再 await」的旧写法。

## 边界

- 本轮只处理**响应乱序**，没有给 `fetch` 加超时；单请求挂死仍可能让页面停在「正在加载数据…」，这是下一项独立问题。
- `renderRefImg()`、`renderVariant()`、`renderTexturePane()` 仍没有各自的旧响应守卫；它们不在 `switchData` 的 `D`/`DATA` 路径上，但同属「慢响应覆盖新页面」族，后续应逐页加代次号或统一请求封装。
- WebGL context loss 仍未监听；GPU 回收后 3D 可能静默黑掉，和本轮无关。
