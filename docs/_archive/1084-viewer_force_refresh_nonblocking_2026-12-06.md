# 1084 · 手动刷新不再被后台 status 锁拖满 120s

> 一句话：**`/api/status?force=1` 遇到后台刷新持 `_STATUS_LOCK` 时，不再阻塞等满 120s；改为立即回旧 `status.json` + `status_refreshing=true`，前端沿用现有轮询等到新文件**。首次没有 `status.json` 时仍走同步生成。
> 服役：证据
> 来源：用户「继续」（接 docs/1059 的 status SWR / docs/1068 的请求代次）
> 状态：2026-12-06 落地；持锁真实 HTTP 5 次 21.3/2.1/1.0/0.8/0.9ms；`TestStatusRefreshSWR` 7/7、定向 21/21、契约 28/28、无 GL 17+3、注释预算 11 通过

日期：2026-12-06
范围：`_rigcheck/viewer/viewer_serve.py`、`_rigcheck/tests/test_regression.py`

## 症状

`/api/status` 的 `force` 分支原先是：

```python
with _STATUS_LOCK:
    if force or not _status_is_fresh(sp):
        ... _run([... "status"], 120) ...
```

后台 `_status_refresh_worker()` 也可能持锁跑 `run.py status` 120s。此时用户点手动 `⟳`（`?force=1`）会排在锁后面，最长等到后台子进程超时；前端 20s 超时先报错，但服务端线程还在等锁。

## 改动

新增两个函数：

- `_status_refresh_locked(sp)`：调用方已持 `_STATUS_LOCK` 的同步刷新，保留原 rc 语义（0/1 成功、≥2 stale）、失败冷却清理和派生缓存失效。
- `_status_force_refresh(sp)`：`_STATUS_LOCK.acquire(blocking=False)`；抢不到立即返回 `None`，抢到才跑 `_status_refresh_locked` 并在 `finally` 释放。

`/api/status` 分支改为：

- `force and has_status`：先 `_status_force_refresh`；返回 `None` 时：
  - `refreshing = True`；
  - `d_stale = not _status_is_fresh(sp)`；
  - 不跑第二个 status 子进程，直接读旧文件返回。
- `force` 但无 `status.json`，或普通首次请求：仍 `with _STATUS_LOCK` 同步生成；没有旧 payload 可安全回。
- 过期但非 force：仍走原后台刷新路径，不变。

返回语义：

- 持锁时 force 响应仍带 `status_refreshing=true`，旧读数原样返回；前端 `refreshStat` 已按 `status_refreshing` 轮询，不需要新分支。
- 如果旧文件本身已过期，同时带 `status_stale=true`；前端仍先认 `status_refreshing`。

## 实测

在测试进程里先 `with _STATUS_LOCK` 占住锁，再起真实 `_ViewerHTTPServer`，连续请求 `?force=1` 5 次：

```json
{"ms":[21.3,2.1,1.0,0.8,0.9],"status_refreshing":true,"generated":"old"}
```

5 次均 HTTP 200，均回旧 `generated` 且带 `status_refreshing`；第一次 21.3ms 是服务线程/连接建立开销，热请求 <2.2ms。改前该路径会等后台锁最多 120s。

## 回归

- `TestStatusRefreshSWR` **7/7**（新增 `test_force_refresh_does_not_wait_for_background_lock`、`test_force_refresh_runs_when_lock_free`、真实 HTTP `test_force_http_returns_stale_while_lock_busy`）
- 定向 `TestViewerPayloadPerf + TestStatusRefreshSWR + TestViewerSwitchRaceGuard`：**21/21**
- `viewer/viewer_contract_check.py --fixture`：**28/28**
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**
- `tests/test_comment_budget.py`：PASS 11 项

## 边界

- 无 `status.json` 的首次请求仍可能等锁；此时没有旧 payload，不能返回“空成功”。若以后要彻底避免，需要把首刷也改成后台任务并让页面显示“首次生成中”。
- force 持锁时返回的是旧读数，不是新读数；前端靠 `status_refreshing` 轮询补齐。若调用方绕过前端直接请求，需要自己重试。
- 后台失败后 `_invalidate_status_derived()` 仍执行；30s 失败冷却、8 次轮询上限仍是固定值，本轮未改。

## 提交

- 代码：`2b07372` `perf(viewer): do not block force status refresh behind background lock`
- 文档：本文件
