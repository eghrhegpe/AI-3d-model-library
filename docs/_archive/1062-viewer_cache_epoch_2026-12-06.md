# 1062 · 前端缓存代次：清/删后旧请求不得写回

> 一句话：**`clearCaches()` / `cacheDel()` 现在会让缓存代次递增，并清掉在途 pending；旧请求晚到只能把结果交给调用方，不能重新写回缓存**。修的是“手动刷新后旧参考图/分件又回来”的那类问题。
> 服役：证据
> 来源：用户「试试看」（接 docs/1061 的缓存错误信封）
> 状态：2026-12-06 落地；`TestViewerPayloadPerf` 10/10、定向 17/17、契约 28/28、无 GL 17+3、注释预算 11 通过

日期：2026-12-06
范围：`_rigcheck/defect_viewer/js/cache.js`、`app.js`、`js/uv.js`、`js/texture.js`

## 症状

旧 `cachedJson()` 在 `fetch` 结束后无条件 `cacheSet`；`clearCaches()` 只清 `_CACHES`，`cacheDel()` 只删 key，都不处理在途请求。

已用两个独立探针复现：

- 慢请求在途时 `clearCaches()`，请求返回后缓存里仍是旧值：
  `{"cacheAfterClearAndResolve":{"stale":true}}`
- 慢请求在途时 `cacheDel()`，再请求同一个 key：
  `{"calls":1,...}` —— 第二次直接 join 了旧 Promise，没有重新发。

实际影响：

- 手动 `⟳` 清缓存，在途 `refimgs/partmap/partjson` 可以重新写回旧值；
- 晋升参考图后 `cacheDel('refimgs')`，下一次渲染可能仍显示旧图；
- 变体扫描后 `cacheDel('partmap')`，可能继续拿旧 partmap；
- `loadJson` 的 `defect` 缓存、UV/贴图页的 `uv/texture` 缓存也都有同类窗口。

## 改法

1. `cache.js` 增加 `_CACHE_EPOCH` / `cacheEpoch()`：
   - `clearCaches()`：代次 +1，清空 `_CACHES` 和所有 `_PENDING`；
   - `cacheDel(n,k)`：代次 +1，删 key，并删对应 pending；
   - `cachedJson()`：请求开始时捕获代次，返回时同时检查代次和 pending 引用，只有都匹配才 `cacheSet`。
2. 所有手写缓存也接入同一判据：
   - `loadJson()` 捕获 `cacheEpoch()`，await 后代次变了就不写 `defect`；失败也不把旧错误铺回页面；
   - `partmap()` 捕获代次，旧响应不写 `partmap`；
   - `uv.js` / `texture.js` 的 promise 缓存同样检查代次。
3. `cacheDel()` 采用保守策略：只要删一个 key 就递增全局代次，阻止其他在途请求写回。代价是可能多一次重取，不会拿到旧数据。

## 证据

- 修复后重跑 `clearCaches` 在途探针：旧请求返回后 `cacheGet` 为 `undefined`，不再复活。
- `TestViewerPayloadPerf` 新增 `test_cache_invalidation_blocks_inflight_writes`，用真实 `cache.js` + 可控 fetch：
  - `clearCaches` 后旧 payload 不写缓存；
  - `cacheDel` 后下一次请求发起**新** fetch（`releases.length=2`），不是 join 旧 pending。
- `python3 -m unittest test_regression.TestViewerPayloadPerf test_regression.TestStatusRefreshSWR test_regression.TestViewerSwitchRaceGuard`：**17/17**。
- `viewer/viewer_contract_check.py --fixture`：**28/28**。
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**。
- `tests/test_comment_budget.py`：PASS 11 项。

## 边界

- 当前 `cacheDel` 递增全局代次，属于保守做法：删一个 key 会让其他在途请求不写缓存，可能多一次 fetch；换来的是不会复活旧数据。
- 只处理前端内存缓存；服务端缓存（`_UV_MESH_CACHE`、`_THUMB_CACHE` 等）各有自己的 mtime/size 判据，不在本文范围。
- 没有改 verdict/读数语义，也没有删除任何检查项。
