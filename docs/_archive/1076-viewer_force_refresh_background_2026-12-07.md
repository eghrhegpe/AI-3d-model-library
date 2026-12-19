# 1076 · `force=1` 锁空闲时也走后台，不再同步跑满 20s

> 一句话：**`/api/status?force=1` 不再在锁空闲时同步跑 `run.py status`；它启动唯一后台刷新，本次立即回旧 payload + `status_refreshing=true`。前端用一个 `_statusForcePending` 把“这次是手动 force”带到后续 poll，等新 status 真到再清缓存、重拉进门报告。**
> 服役：证据
> 来源：用户「继续分析其余隐患」（接 docs/1084 的锁忙非阻塞 / docs/1073 的首刷 boot）
> 状态：2026-12-07 落地；锁空闲 force 真实 HTTP 23.8/2.6/2.2ms；`TestStatusRefreshSWR` 12/12、定向 28/28、契约 28/28、无 GL 17+3、注释预算 11 通过

日期：2026-12-07
范围：`_rigcheck/viewer/viewer_serve.py`、`_rigcheck/defect_viewer/app.js`、`_rigcheck/tests/test_regression.py`

## 症状

docs/1084 只解决了「后台刷新持 `_STATUS_LOCK` 时，`force=1` 不要等 120s」：

- 锁被占：立即回旧 payload + `status_refreshing`；
- **锁空闲：仍然同步 `run.py status`**，最长 120s。

前端手动刷新 `refreshStat()` 的超时是 20s。status 跑超过 20s 时，浏览器先报“刷新失败”，但后台其实还在写；用户再点一次又可能叠加一次请求，状态不可见。

## 改动

### 服务端

- 删除同步的 `_status_force_refresh()`。
- `_start_status_refresh(force=False)`：
  - `force=True` 跳过「status 已新鲜」和失败冷却，允许手动强制重跑；
  - 仍然只允许一个后台刷新线程（`_STATUS_BG_RUNNING`）。
- `_status_refresh_worker(force=False)`：
  - 普通过期刷新等锁后如果文件已新鲜，仍可提前返回；
  - `force=True` 等锁后即使文件新鲜也跑一次。
- `/api/status?force=1`：
  - 启动后台 force；
  - 立即回旧 `status.json` + `status_refreshing=true`；
  - 启动失败才回 `status_refresh_error`，不伪装成成功。

### 前端

- 新增 `_statusForcePending`：
  - 手动 force 的首个响应只负责把旧读数铺回去并启动轮询，**不立刻清缓存**；
  - 后续 `{force:false,poll:true}` 继承这个标记；
  - 等 poll 到没有 `status_refreshing` 的新 status，再 `clearCaches()`、`loadIntake()`、必要时刷新 crit 面板。
- 这样不会出现「后台还没写完，前端先把旧缓存清空又按旧文件重拉」的空窗。

## 实测

锁空闲、mock `run.py status` 睡 0.5s 的真实 HTTP：

```json
{"ms":[23.8,2.6,2.2],"status_refreshing":true}
```

第一次 23.8ms 是连接/线程开销，热请求 2–3ms；改前这条路径会等满整个 status。响应拿到的是旧 payload（行为测试断言 `generated=old`），后台写完后下一次普通 `/api/status` 读到 `generated=new`。

## 回归

- `TestStatusRefreshSWR` **12/12**
  - 新增锁空闲 force 真实 HTTP：<1s 返回旧 payload + refreshing；后台写新后下一次请求看到 new；
  - 保留锁忙 force 真实 HTTP、并发只启动一次、失败冷却、失败不白清缓存等。
- 定向 `TestViewerPayloadPerf + TestStatusRefreshSWR + TestViewerSwitchRaceGuard + TestViewerWebGLContextUi`：**28/28**
- `viewer/viewer_contract_check.py --fixture`：**28/28**
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**
- `tests/test_comment_budget.py`：PASS 11 项（注释 313 行 / 9686 字 / 编号 0）

## 边界

- 如果已有后台刷新在跑，新的 `force=1` 不会排队第二次 force；本次回 `status_refreshing`，等当前那次完成后前端 poll 收尾。手动连续点刷新不会叠加子进程，但也不会保证每次都再跑一遍。
- 手动 force 的 20s 超时仍保留：它现在只等“启动后台”的毫秒级响应，不再等 status 本身；超时只可能发生在启动/连接异常。
- 首刷无 `status.json` 仍走 docs/1073 的 boot 路径，不经过这条 force 分支。

## 提交

- 代码：`70c040e` `perf(viewer): run force status refresh in background`
- 文档：本文件
