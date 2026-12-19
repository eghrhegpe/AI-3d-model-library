# 1072 · status 刷新失败不再白清 dirs/intake 派生缓存

> 一句话：**`run.py status` 失败且 `status.json` 没变时，不再调用 `_invalidate_status_derived()`；只有文件签名（mtime_ns/size/inode）真的变了才清 `_DIRS_CACHE` 和 `_INTAKE_CACHE`**。成功刷新、`rc=1` 写出新文件仍照常失效。
> 服役：证据
> 来源：用户「端口交互还有优化吗」（接 docs/1084 的 force 非阻塞）
> 状态：2026-12-06 落地；失败保留 sentinel、成功清空 sentinel 两条行为测试；`TestStatusRefreshSWR` 9/9、定向 23/23、契约 28/28、无 GL 17+3、注释预算 11 通过

日期：2026-12-06
范围：`_rigcheck/viewer/viewer_serve.py`、`_rigcheck/tests/test_regression.py`

## 症状

`_status_refresh_worker()` 和 `_status_refresh_locked()` 原来都在 `run.py status` 之后无条件：

```python
_invalidate_status_derived()   # _DIRS_CACHE[:] = []; _INTAKE_CACHE.clear()
```

但失败路径（rc≥2、超时、异常）通常没有改写 `status.json`。这时清派生缓存没有收益，却会让下一次：

- `/api/datasources` 重新算资产目录表；
- `/api/intake` 重新读/解析最多 80 份进门报告。

在后台刷新失败、30s 冷却期内反复请求时，这些重算会跟着反复发生。

## 改动

- 新增 `_status_sig(sp)`：返回 `(st_mtime_ns, st_size, st_ino)`，读不到返回 `None`。
- `_status_refresh_locked(sp)`：
  - 进入时记 `before = _status_sig(sp)`；
  - 跑完只在 `_status_sig(sp) != before` 时调 `_invalidate_status_derived()`。
- `_status_refresh_worker()`：
  - 在持 `_STATUS_LOCK`、确认需要刷新后记 `before`；
  - 成功/失败都只在文件签名变化时失效派生缓存。
- 文件即使内容相同，原子替换也会改 inode/mtime，因此仍会失效；这里宁可贵一点，不留下旧派生数据。

## 验证

行为测试用 sentinel 锁住缓存：

- 失败：mock `_run` 抛 `RuntimeError("boom")`，`_DIRS_CACHE == ["sentinel"]`、`_INTAKE_CACHE` 仍含 sentinel；
- 成功：mock `_run` 写新 `status.json`，两者都清空。

回归：

- `TestStatusRefreshSWR` **9/9**
- 定向 `TestViewerPayloadPerf + TestStatusRefreshSWR + TestViewerSwitchRaceGuard`：**23/23**
- `viewer/viewer_contract_check.py --fixture`：**28/28**
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**
- `tests/test_comment_budget.py`：PASS 11 项

## 边界

- 用文件签名判断“是否变化”，不是内容 diff；只要 mtime/inode 变了就清派生缓存，可能多清一次，但不会漏清。
- 外部进程在 worker 等待锁期间写 `status.json`，`before` 在拿到锁后记录；此时若文件已新，worker 会走 `_status_is_fresh` 提前返回，不额外失效。原有行为如此。
- 后台失败 30s 冷却、8 次轮询上限仍未改；本轮只去掉失败路径的无谓清缓存。

## 提交

- 代码：`3074aa0` `perf(viewer): invalidate derived status caches only when status changes`
- 文档：本文件
