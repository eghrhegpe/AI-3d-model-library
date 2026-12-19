# 1055 · 查看器请求超时与启动并行

> 一句话：**所有读数 JSON 走统一 `fetchJson`，超时一定抛错；status/datasources 同时发起**。`/api/status` 被挂住时，控制台从永久停在启动变为 12.5s 内可用。
> 服役：证据
> 来源：用户「继续优化」（接 docs/1054 的请求层）
> 状态：2026-12-06 落地；契约 28/28、启动超时探针通过

日期：2026-12-06
范围：`_rigcheck/defect_viewer/js/fetch_json.js`、`app.js`、`cache.js`、`texture.js`、`uv.js`、`uv3d.js`

## 症状

- 启动期 `await _statP` 没有超时：`/api/status` 的冷启动约 5.3s，一旦服务卡住，模块顶层 `await` 永远不返回，页面没有 `__viewerReady`，也没有可点的重试。
- `_metasP` 原来在 `await _statP` 之后才创建，datasources 实际是串行等待。
- `loadJson()`、`cachedJson()`、`partmap()`、UV/贴图/uvmesh 的 `fetch` 都没有超时；网络半开时永久停在“读数拉取中…”。

## 改法

1. 新增 `js/fetch_json.js`：`fetchJson(url, {timeout, ...init})`
   - 用 `AbortController` 定时中止；
   - 非 2xx 抛 `HTTP <code>`；
   - 中止抛人话 `请求超时（12s）`，不带内部信号量；
   - 调用方现有 `catch`/空态直接显示原因。
2. 启动：
   - `_statP`、`_metasP` 在第 41/43 行同时创建，不再等 status；
   - 两个启动请求各 12s 上限，超时回 `null`，页面仍能进入空态/重试。
3. 读数：
   - `loadJson` 20s；`cachedJson` 15s；`partmap`、`/api/uv`、`/api/texture` 15s；
   - `/api/uvmesh` 20s；
   - `/api/status?force=1` 20s。
4. 长任务 POST 单独给更长的上限：`compare-grid` 30s、`compare-shots` 60s；`render-variant` 这类 Blender 渲染仍不设短超时，避免把正常长任务误杀。

## 证据

- Node 单元探针：100ms 超时在 **118ms** 内抛 `请求超时（100ms）`；HTTP 500 抛 `HTTP 500`；正常 JSON 返回 `{ok:true}`。
- 启动挂死探针：CDP `Fetch` 把 `/api/status` 永久停在 Request 阶段，页面在 **12.5s** 后 `__viewerReady=true`，`#pageTitle=当前资产`、`#gasset` 有选项；旧代码会无限等待。
- 冷/热接口实测：`/api/status` 冷约 **5.3s**、热约 **0.13s**；`/api/datasources` 约 **0.08s**。并行后 datasources 不再追加在 status 的 5s 之后。
- `viewer/viewer_contract_check.py --fixture`：**28/28 通过**。
- `tests/test_viewer_nogl.py`：静态 17 项 + 端到端 3 项通过。
- 定向回归：`TestViewerSwitchRaceGuard`（含启动并行/超时源码守卫）与 `TestViewerPayloadPerf` 共 **10 条**通过。

## 边界

- 本轮是“超时”，不是“取消旧请求”：`switchData` 的旧 A 请求仍会跑完，只是结果被代次丢弃；要省带宽，下一步可把 `AbortController.signal` 贯穿 `switchData`。
- `render-variant`、`new-asset`、`analyze/defect` 等长写操作没有统一限时，避免把 Blender/导出误判成超时。
- 超时后的空态目前多数复用原“接口不可达/加载失败”提示，没有单独的“重试”按钮；重试仍是重新点资产/刷新数据源。
