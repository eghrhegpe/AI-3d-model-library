# 1061 · 前端缓存跳过 HTTP 200 错误信封

> 一句话：**`cachedJson` 和 `partmap` 只在 payload 不是 `{error: 文案}` / `{ok:false}` 时写缓存；错误只给页面显示，下一次仍会重新请求**，不再把一次抖动钉死到手动刷新。
> 服役：证据
> 来源：用户「试试看」（接 docs/1059 的请求层）
> 状态：2026-12-06 落地；`TestViewerPayloadPerf` 新增 1 条、定向 16/16、契约 28/28、无 GL 17+3 通过

日期：2026-12-06
范围：`_rigcheck/defect_viewer/js/cache.js`、`_rigcheck/defect_viewer/app.js`

## 症状

`fetchJson` 只把 HTTP 非 2xx 当错误；后端不少 200 响应会用 `{"error": "..."}` 表示业务失败。旧 `cachedJson` 的条件是 `if (v) cacheSet(...)`，所以错误信封也会进 `_CACHES`：

- 第一次 `/api/refimgs` 抖出 `{error}`，之后每次打开参考图页都命中这个错误对象；
- `partmap` 自己维护 Promise 缓存，同样把 `{variants:[], error:"..."}` 写回，后续不再重试；
- 页面可能读到 `g.auth === undefined` 而抛异常，或把“没有变体”误当成真空表。

## 改法

1. `cache.js` 新增单一判据 `isErrorPayload(v)`：
   - 对象、非数组；
   - `typeof v.error === 'string' && v.error.length > 0`，或 `v.ok === false`。
   - 正常返回里的 `{error: null}`（如 `/api/partmap`）仍可缓存，不会被误杀。
2. `cachedJson` 只在 `v && !isErrorPayload(v)` 时 `cacheSet`；错误对象仍返回给调用方显示，但 `_PENDING` 会清场，下一次请求重新发。
3. `partmap` 复用同一判据：错误时 `cacheDel`，不再把 Promise 解析出的错误信封留在 `partmap` 表。
4. 调用方兜底：
   - `renderRefImg()` 遇到 `g.error` 先显示“参考图接口失败”，不再继续读 `g.auth`；
   - `renderPart()` 遇到 parts JSON 的 `error` 显示失败，不再铺一张空表。

## 证据

- Node 行为探针（mock `fetch`，直接 import 真实 `cache.js`）：
  - 第 1 次返回 `{error:'boom'}`：`cacheGet` 为 `undefined`；
  - 第 2 次同 key 返回好数据：结果 `{value:2}` 并写入缓存；
  - 第 3 次同 key：不再 fetch（`calls` 仍为 2）；
  - 另一 key 先错后好：`calls` 到 4，说明错误后 `_PENDING` 已释放、可以重试。
- 真实后端 `/api/partmap?dir=不存在的资产`（HTTP 200，payload `{error:"status.json 无此资产…"}`）：
  - 连续两次 `cachedJson` 都真的发请求（`calls=2`），第二次没有命中错误缓存；
  - `cacheGet('probe','real')` 仍为 `undefined`。
- `python3 -m unittest test_regression.TestViewerPayloadPerf test_regression.TestStatusRefreshSWR test_regression.TestViewerSwitchRaceGuard`：**16/16**。
- `CDP_GL=1 python3 viewer/viewer_contract_check.py --fixture --serve-port 8099 --cdp-port 9223`：**28/28**，页面启动无未捕获 JS 错误。
- `RIGCHECK_LIVE=1 python3 tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**。

## 边界

- 这里只改“是否写缓存”，不把错误信封改写成成功；页面仍能看到后端原文。
- 判据只看 `error` 文本和 `ok:false`；如果某个接口用别的错误字段（例如只有 `message`），需要在那个接口的调用方另加判据。
- `partmap` 的网络不可达仍返回 `{error: String(e)}` 给上层，和原来一致；区别是下一次会重试。
- verdict/读数语义未改，没有删除任何检查项。
