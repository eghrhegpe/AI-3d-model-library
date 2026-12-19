# 1073 · 首次 status 生成改为 boot 轻响应，不再阻塞首屏 120s

> 一句话：**没有 `status.json` 时，`/api/status` 立即返回 `status_boot=true` + `status_refreshing=true` 的空壳，后台唯一线程去跑 `run.py status`；前端沿用现有轮询，文件生成后自动重铺资产表**。只有后台启动失败/冷却期才回 503。
> 服役：证据
> 来源：用户「持续推进」（接 docs/1084 的 force 非阻塞 / docs/1072 的失败不白清缓存）
> 状态：2026-12-06 落地；无 status 真实 HTTP 5 次 20.6/1.1/0.8/1.1/0.9ms；`TestStatusRefreshSWR` 11/11、定向 25/25、契约 28/28、无 GL 17+3、注释预算 11 通过

日期：2026-12-06
范围：`_rigcheck/viewer/viewer_serve.py`、`_rigcheck/defect_viewer/app.js`、`_rigcheck/tests/test_regression.py`

## 症状

`/api/status` 原先对“没有 `status.json`”和“显式 force”共用一个同步分支：

```python
with _STATUS_LOCK:
    ... _run([... "status"], 120) ...
```

首次启动没有 status 时，首屏请求会一直占到 `run.py status` 结束；前端 `fetchJson('/api/status', { timeout: 12000 })` 12s 后先超时，页面只剩“status 数据不可用”，而后台进程还在跑。慢机器或资产多时，这段时间最长 120s。

## 改动

### 服务端

- `/api/status` 先判断 `has_status`：
  - **没有 status.json**：
    - `_start_status_refresh()` 启动唯一后台刷新；
    - `_status_refresh_state()` 确认 running；
    - 立即回 200：
      ```json
      {"generated":"（首次生成中）","assets":[],"status_boot":true,"status_refreshing":true}
      ```
    - 启动失败或失败冷却中：回 503 `status 首次生成失败: …`。
  - **有旧 status.json + force**：保留 docs/1084 的非阻塞锁路径。
  - **有旧 status.json + 过期**：保留原后台刷新路径。
- 这份 boot payload 仍走公共字段补齐（`shots_dirs`、`viewer`、`env`、`dirs_error`），前端结构不缺项。
- 后台线程沿用 `_status_refresh_worker`；成功写文件后下一次普通 `/api/status` 就是正常 assets 列表。

### 前端

- `renderOverview` 对 `stat.status_boot`：
  - 状态条显示“status 首次生成中”；
  - 不再误显示“status 已过期，先显示旧读数”。
- 页面底部原有：
  ```js
  if (stat?.status_refreshing) scheduleStatusPoll();
  ```
  已覆盖 boot 响应；轮询到新 status 后走正常重铺，不需要新增一套启动状态机。

## 实测

无 `status.json` 的真实 HTTP 服务，连续请求 5 次：

```json
{"ms":[20.6,1.1,0.8,1.1,0.9],"status_boot":true}
```

均为 200、`assets=[]`、`status_boot/status_refreshing=true`；第一次 20.6ms 是连接/线程开销，热请求约 1ms。改前该路径要等 `run.py status`，最长 120s。

后台补文件的行为测试：mock `run.py status` 写 `assets=[{"dir":"probe-asset"}]`；首个请求回 boot，等后台结束后第二个普通请求读到 `probe-asset` 且不再带 `status_boot`。

## 回归

- `TestStatusRefreshSWR` **11/11**（新增无 status 立即回 boot、后台补文件后下一次可见）
- 定向 `TestViewerPayloadPerf + TestStatusRefreshSWR + TestViewerSwitchRaceGuard`：**25/25**
- `viewer/viewer_contract_check.py --fixture`：**28/28**
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**
- `tests/test_comment_budget.py`：PASS 11 项

## 边界

- 首屏会先看到 0 资产 + “首次生成中”，随后自动更新；不再有“等 120s 白屏”。
- 前端轮询仍是 1.2s × 8 次；status 生成超过 10s 会显示手动刷新提示，不自动无限轮询。
- 后台启动失败/30s 冷却期回 503；此时没有旧 payload，不能伪装成成功。
- `force=1` 在无 status 时也走 boot，不再同步跑；如果调用方需要“这一次必须拿到新 status”，要自己轮询或直接跑 CLI。

## 提交

- 代码：`e603967` `perf(viewer): serve initializing status instead of blocking first boot`
- 文档：本文件
