# 1057 · 查看器 UV 几何冷缓存 single-flight

> 一句话：**同一 GLB 的 `/api/uvmesh` 冷并发只解析一次，其他请求等同一份 bytes**；同件 8 线程实测从 8 次解析、3.5s 降到 1 次解析、0.47s。
> 服役：证据
> 来源：用户「尝试优化」（接 docs/1055 的请求层）
> 状态：2026-12-06 落地；`TestViewerPayloadPerf` 8/8、契约 28/28、无 GL 17+3 通过

日期：2026-12-06
范围：`_rigcheck/viewer/viewer_serve.py` 的 `_uv_mesh_body`、`_UV_MESH_INFLIGHT`

## 症状

`/api/uvmesh` 原来只在**写缓存**时加锁：

1. 锁内查 `_UV_MESH_CACHE`；
2. 未命中就在锁外 `_uv_mesh()` 解析 GLB；
3. 解析完再进锁写缓存。

因此同一 GLB 的 N 个冷请求会各解析一遍，只是最后写回同一份 body。实测同一件 8 线程各解析一次，墙钟约 **3.5s**；单次约 **0.25–0.5s**。这不是“重复写缓存”，而是重复吃 CPU 和 GLB I/O。

## 改法

1. 新增 `_UV_MESH_INFLIGHT`：`{(key, glb, sig): Future(bytes)}`。
2. 第一个请求做 owner，在锁外解析；其余请求 `Future.result(timeout=18)` 等同一份结果。
3. inflight 键带 `glb` 和 `sig`（mtime/size/ino），换件或重导不会 join 旧任务。
4. owner 在解析前再查一次缓存，避免“等待锁期间别人已经填好”白解析。
5. owner 成功才写 `_UV_MESH_CACHE`；错误件仍不缓存。owner 异常会 `set_exception`，`finally` 清 inflight，等待线程不会悬死。
6. waiter 等超过 18s 返回人话错误 JSON；前端 `/api/uvmesh` 超时是 20s，保证服务端先认输。

## 证据

- 改前单测：8 线程 -> `_uv_mesh` 调用 **8 次**，测试红（`8 != 1`）。
- 改后同一单测：8 线程 -> `_uv_mesh` 调用 **1 次**，8 个 body 完全相同。
- 真实 GLB（`千恋万花-丛雨/私服/…/丛雨-和服-混元v1.glb`，31MB）：
  - 8 线程不合并：**8 次解析、3.508s**；
  - 合并后：**1 次解析、0.470s**，body 2,156,861 bytes，8 个结果一致。
- `TestViewerPayloadPerf`：**8/8**。
- `viewer/viewer_contract_check.py --fixture`：**28/28**。
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**。

## 边界

- 只合并**同一 key + 同一 GLB 指纹**的请求；`compact=0` 与原数组形状仍各自缓存，不改变响应结构。
- 不改变 `verdict`/读数语义，也不删除任何检查项。
- 解析失败仍由 owner 的 HTTP 处理器走原错误路径；waiter 会收到错误 JSON，不再静默挂住。
