# 1059 · status 过期先回旧读数、后台刷新

> 一句话：**`status.json` 过期时 `/api/status` 立即返回旧读数，后台只跑一次 `run.py status`；前端轮询到新文件后自动重铺**。真机 8 并发首包从 5.4s 降到约 0.25–0.29s。
> 服役：证据
> 来源：用户「试试修改」（接 docs/1057 的请求层）
> 状态：2026-12-06 落地；回归 4 条（后端 3 + 前端轮询守卫 1）+ 契约 28/28 + 无 GL 17+3 通过

日期：2026-12-06
范围：`_rigcheck/viewer/viewer_serve.py` 的 `/api/status`、`_rigcheck/defect_viewer/app.js`

## 症状

`/api/status` 在 `status.json` 超过 60s 时，会在 `_STATUS_LOCK` 内同步执行 `run.py status`。实测过期文件第一次请求 **5.398s**，第二次 **0.044s**；启动期即使 datasources 已并行，首屏仍要等这个 5s 固定成本。

## 改法

1. 后端：
   - `_status_is_fresh()` 统一 60s 判定；
   - `_UV` 之外新增 `_STATUS_BG_RUNNING`、`_STATUS_BG_FAIL_AT/MSG`、30s 失败冷却；
   - 有旧 `status.json` 且过期：立即返回旧 payload，带 `status_refreshing=true`，由 `_start_status_refresh()` 启动唯一后台线程；
   - 后台线程使用 `_STATUS_LOCK` 串行化 `run.py status`，成功后 `_invalidate_status_derived()`；失败保留旧文件并带 `status_stale=true` + `status_refresh_error`；
   - 后台返回 rc=0 但 `status.json` 没更新也算失败，避免旧文件被误判成已刷新；同步 force 成功会清掉失败冷却；
   - `?force=1` 和首次没有 `status.json` 仍走同步刷新，保证手动刷新/首次启动语义不变。
2. 前端：
   - `refreshStat` 支持 `{force:false, poll:true}`；
   - 初始或轮询响应带 `status_refreshing` 时，1.2s 后再请求 `/api/status`，最多 8 次；超过后停止轮询并提示手动刷新；
   - 刷新完成后走原有重绘路径（资产卡片、下拉、红黄计数、当前页）；
   - `status_refreshing` 显示“后台刷新中”，`status_stale` 仍只表示失败/超时；手动刷新取消轮询。

## 证据

- 真实 `/api/status`，过期文件、8 线程并发：
  - 改前：首请求 **5.398s**
  - 改后：8 个请求 **0.254–0.284s**，总墙钟 **0.292s**，8 个响应都带 `status_refreshing=true`
  - 后台只跑 **1 次** `run.py status`；6s 后再次请求 **0.052s**，新 `generated`，不再带 refreshing
- CDP 真页面（`status.json` 故意改过期）：
  - `__viewerReady=true`；
  - 首屏 `#astatus` 出现“后台刷新中”；
  - 7s 后同页“后台刷新中”消失，资产表已更新。
- 回归：`TestStatusRefreshSWR` **4/4**（过期判定、8 并发只刷一次、失败冷却、前端轮询源码守卫）。
- `viewer/viewer_contract_check.py --fixture`：**28/28**。
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**。

## 边界

- 没有 `status.json` 时没有可返回的 stale 数据，仍同步生成；这是首次启动的少数情况。
- 旧资产表可能暂时缺少刚创建的资产；页面显示“后台刷新中”，轮询完成后再更新。
- 后台失败进入 30s 冷却，避免每个请求都拉一次 5s 子进程；手动 `?force=1` 不受冷却限制。
- `status_refresh_error` 是新增诊断字段，不替代原有 `status_stale`；verdict/读数语义未改。
