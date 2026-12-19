# 1068 · 请求层第二轮：status/metas/intake 代次、旧大 JSON 取消、空参考图兜底

> 一句话：**`refreshStat`、`metasFresh`、`loadIntake` 都加了请求代次；`switchData` 现在会 abort 上一条大 defect JSON；`/api/refimgs` 返回 `{}` 时不再读 `g.auth` 抛 TypeError**。这轮补的是“旧请求晚到仍能覆盖新页面”和“空响应没有兜底”两类边角。
> 服役：证据
> 来源：用户「继续」（接 docs/1062 的缓存代次）
> 状态：2026-12-06 落地；`TestViewerPayloadPerf` 10/10、`TestStatusRefreshSWR` 4/4、`TestViewerSwitchRaceGuard` 4/4，定向 18/18；契约 28/28、无 GL 17+3、注释预算 11 通过

日期：2026-12-06
范围：`_rigcheck/defect_viewer/app.js`、`_rigcheck/defect_viewer/js/fetch_json.js`、`_rigcheck/tests/test_regression.py`

## 症状

上一轮只守住了缓存写回，页面层的请求仍各自为政：

- `refreshStat` 没有请求代次。手动 `⟳` 只清轮询定时器，不取消在途 poll；旧 poll 晚到仍会覆盖 `stat`，并再次 `scheduleStatusPoll()`。
- `metasFresh` 直接写全局 `metas`。`refreshStat` 和 `switchData({fresh:true})` 并发时，后返回的旧资产表可以盖掉先返回的新资产表。
- `switchData` 只靠 `_switchSeq` 丢结果，不 abort 旧请求；`fetchJson` 又会用自己的 `AbortController` 覆盖外部 `signal`，旧的大 defect JSON 仍会完整下载并解析。
- `loadIntake()` 是裸 `fetch('/api/intake')`，没有超时、没有代次；手动刷新时旧响应可以覆盖新 `intakeGrid`。
- `/api/refimgs` 对“合法但已不存在的资产目录”返回 `{}`；`renderRefImg` 只挡了 `!g` 和 `g.error`，随后 `g.auth['默认']` 会抛 TypeError。

## 改动

### 1. status / metas / intake 代次

- `app.js` 新增 `_statRefreshSeq`、`_metasSeq`；`refreshStat` / `metasFresh` 每次进入先 `++`。
- `refreshStat` 在 `/api/status` 返回后、`metasFresh()` 返回后都检查 `seq !== _statRefreshSeq`；旧 poll 不再写 `stat`、不重铺、不再排下一次轮询。
- `metasFresh` 在请求返回后检查 `seq !== _metasSeq`；只有最后一次发起的请求能写 `metas`。
- `loadIntake` 改用 `fetchJson('/api/intake', { timeout: 12000 })`，并加 `_intakeSeq`；旧响应在失败和成功两个分支都不写 DOM。

### 2. `switchData` 取消旧大 JSON

- `fetchJson` 支持外部 `signal`：内部仍保留自己的超时 controller，外部 abort 时转发到内部；外部取消报 `请求已取消`，不再误报 `请求超时`。
- `loadJson(url, token, signal)` 把 signal 传给 `fetchJson`；如果 signal 已 abort，catch 不写 `D.load_error`，避免把“用户切走了”显示成加载失败。
- `switchData` 维护 `_dataCtrl`：新切换（非同 URL，或 `force`）先 `abort()` 上一条，再创建新 controller；旧请求不再空跑大 JSON。
- `_switchSeq` 仍保留为最后的提交守卫；abort 只是省流量/CPU，不替代代次。

### 3. 空参考图兜底

- `renderRefImg` 增加 `if (!g.auth)`：显示“参考图接口返回空数据；检查资产目录是否还在”，不再进入 `Object.keys(g.auth)`。

## 验证

### 外部取消探针

Node mock 一个永不 resolve 的 `fetch`，30ms 后 abort 外部 signal：

```json
{"ms":31,"error":"Error: 请求已取消"}
```

说明 `fetchJson` 能立即退出，且错误语义是“取消”不是“超时”。

### 静态/回归

新增/更新的断言覆盖：

- `const seq = ++_statRefreshSeq`，以及 status 返回后的 `if (seq !== _statRefreshSeq) return;`
- `const seq = ++_metasSeq`，旧资产表不得覆盖新资产表
- `fetchJson('/api/intake', { timeout: 12000 })`，不再裸 fetch
- `_intakeSeq` 旧响应不得写 DOM
- `if (!g.auth)` 空参考图兜底
- `let _dataCtrl = null;`、`_dataCtrl?.abort()`、`loadJson(..., same ? null : _dataCtrl?.signal)`
- Node 外部 abort 探针 `test_fetch_json_honors_external_abort`

结果：

- `TestViewerPayloadPerf` **10/10**
- `TestStatusRefreshSWR` **4/4**
- `TestViewerSwitchRaceGuard` **4/4**（含新增 abort 探针）
- 定向合计 **18/18**
- `viewer/viewer_contract_check.py --fixture` **28/28**
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**
- `tests/test_comment_budget.py`：PASS 11 项

## 边界

- `refreshStat` 的 `finally` 仍会在手动请求结束时恢复 `⟳` 按钮；旧手动请求不会改 `stat`，但按钮文案可能被旧请求提前恢复。当前按钮在请求期间 disabled，实际点击路径不受影响。
- `metasFresh` 采用“最后发起者赢”；如果调用方需要严格按业务优先级，仍需上层决定是否发起。
- `cacheDel` 的全局代次保守策略未改：删一个 key 可能让其他在途请求多 fetch 一次。
- 这轮没有改 status SWR 的 `?force=1` 锁等待、后台失败后的 `_invalidate_status_derived()`、WebGL 上下文丢失提示，也未补真实贴图页的延迟 A/B 样本。

## 提交

- 代码：`c4c46bc` `fix(viewer): guard status/metas/intake races and abort stale data loads`
- 文档：本文件
