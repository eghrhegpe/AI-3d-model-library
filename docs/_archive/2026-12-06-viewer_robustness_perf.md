# 查看器健壮性与首屏性能合卷（1050–1084，2026-12-06～07）

> 一句话：查看器 17 轮连续修的合卷——首屏负载四刀 + 几何 single-flight、请求代次/超时/缓存代次、status SWR/force/boot 非阻塞、无 WebGL 降级与上下文恢复；不含接口清单（仍见 `1056`）。
> 服役：证据
> 来源：17 轮「查看器性能 / 继续优化 / 分析其余隐患」；原件 1050/1051/1052/1053/1054/1055/1057/1059/1061/1062/1068/1072/1073/1074/1075/1076/1084 已入 `_archive/`。
> 状态：2026-12-06～07 落地；合卷 2026-12-17；接口清单 `1056` 与渲染入口 `2026-12-08-pipeline_hubs.md` 保持独立。

## 一、17 件总览

| 编号 | 主题 | 关键结果 |
|---|---|---|
| 1050 | 首屏负载四刀 + compact 几何 | 参考图 5.93MB → 96KB(WebP)；uvmesh 二次 0.99s → 0.005s；compact 4.13MB → 1.76MB(-57.4%)；DPR 封顶 2；UV 隐藏/静止 0 draw |
| 1051 | 无 WebGL 降级 + stale 误标 | `stage3d` 先建设施后建 renderer，失败留 `unavailable` + 兄弟位 `.nogl-note`；`rc=1（有红）` 不算刷新失败；新增 `CDP_NO_GL=1` 复现 |
| 1052 | `switchData` 读取代次 | 慢 A 晚到不写 `D/DATA`：改前 `data=/fake/fast, verts=111` → 改后 `verts=222` |
| 1053 | 注释压到十分之一 | 注释 1,545 行/86,623 字 → 285 行/8,664 字(9.6%)；引用编号 183→0；代码未动，17 个前端单测全过 |
| 1054 | 页面级请求代次 | 参考图/变体/分件/贴图/3D 预览各配代次；真机两资产探针由「B 标题 + A 内容」变为全 B |
| 1055 | 统一 `fetchJson` 超时 + 启动并行 | `/api/status` 挂死时首屏由永久等待 → 12.5s 可用；status 与 datasources 并发发起 |
| 1057 | uvmesh 冷缓存 single-flight | 同 GLB 8 线程：8 次解析 3.508s → 1 次 0.470s，8 份 bytes 一致 |
| 1059 | status SWR | 过期先回旧读数 + 后台单次刷新；8 并发首包 5.398s → 0.254–0.284s；前端 1.2s×8 轮询重铺 |
| 1061 | 错误信封不写缓存 | `cachedJson`/`partmap` 仅缓存非 `{error}`/`{ok:false}`；错误后下一次仍会重发 |
| 1062 | 前端缓存代次 | `clearCaches`/`cacheDel` 递增 `_CACHE_EPOCH`，在途旧请求不得写回；删一个 key 用保守策略 |
| 1068 | 请求层第二轮 | `refreshStat`/`metasFresh`/`loadIntake` 加代次；`switchData` 用 `_dataCtrl` abort 旧大 JSON；空 `{}` refimgs 兜底 |
| 1072 | 失败不白清派生缓存 | `run.py status` 失败且 status 文件签名 `(mtime_ns,size,ino)` 未变时，不失效 `_DIRS_CACHE`/`_INTAKE_CACHE` |
| 1073 | 首次 status 非阻塞 | 无 `status.json` 时立即回 `status_boot=true` 空壳（实测 20.6/1.1/0.8/1.1/0.9ms），后台生成后轮询补齐 |
| 1074 | WebGL 上下文丢失恢复 | 新 `webgl_context_ui.js`：收到丢失事件显式提示；重试改调初始化时捕获的 `WEBGL_lose_context.restoreContext()`，1.2s 后显示「3D 已恢复」 |
| 1075 | 3D 预览提交守卫 | `switchData()` 返回是否真正提交；四个 `open*Preview` 入口先判 `ok` 再借视口，防把旧 `D` 画进新预览 |
| 1076 | `force=1` 锁空闲也走后台 | 删除同步 force；立即回旧 payload + `status_refreshing=true`（23.8/2.6/2.2ms）；前端 `_statusForcePending` 等 poll 到新文件再清缓存 |
| 1084 | `force=1` 锁忙非阻塞 | 抢不到 `_STATUS_LOCK` 直接回旧 `status.json` + refreshing（5 次 21.3/2.1/1.0/0.8/0.9ms），不再等满 120s |

## 二、首屏与几何负载

- **参考图页**：权威+推测共 10 张原图 5.93MB → `/api/thumb`（Pillow、`exif_transpose`、480px WebP q82、LRU 128）+ `<img loading="lazy" decoding="async">`，失败 `onerror` 退回原图一次；总计 96KB。
- **`/api/uvmesh`**：按 `(adir, stem, compact)` 做字节缓存（`glb_sig`/`pbr_sig` 失效，上限 24 件，缺失 GLB 只缓存 15s）；冷并发 single-flight `_UV_MESH_INFLIGHT`（键带 GLB 指纹，waiter 18s 上限）；`?compact=1` 用 f32/u32+base64，4.13MB→1.76MB，旧客户端不传仍拿数组。
- **渲染**：主舞台 DPR 封顶 2，四象限 scissor 按 `getPixelRatio()` 换算；UV 3D 隐藏不画、`controls.update()` 无变化且不脏不画（dirty 由换几何/标记/选中/贴图到达/resize 置位）。
- **注释预算**（1053）：`infrastructure/lint/comment_prune.py` 只删/换注释，保留每文件一句开场、每分节一句导读与硬约束；`infrastructure/lint/comment_audit.py` 可复算，`test_comment_budget` 卡总量与形状。后端 `viewer/viewer_serve.py` 的 docstring 压到 9.8%，接口清单搬去 `1056`。

## 三、请求层与页面竞态

- **统一入口 `fetchJson(url,{timeout,signal})`**（1055/1068）：AbortController 超时一定抛人话；支持外部 signal 转发，外部取消报「请求已取消」；启动 status/datasources 并发，各 12s；读数 15–20s，长任务 POST 30/60s。
- **代次表**：`_switchSeq`（switchData/loadJson）、`_refRenderSeq`/`_partRenderSeq`/`_vRenderSeq`/`_vPickSeq`、`_texRenderSeq`、`_previewSeq`、`_statRefreshSeq`、`_metasSeq`、`_intakeSeq`；写 DOM/写全局前均比对代次并绑当前资产 `dir`。
- **取消**：`switchData` 新一轮先 `_dataCtrl.abort()` 上一条；abort 只是省流量，`_switchSeq` 仍是最后提交守卫；`loadJson` 对已 abort 的 signal 不写 `load_error`。
- **缓存**（1061/1062）：`isErrorPayload(v)` 单判据（非空 `error` 字符串或 `ok:false`；`{error:null}` 仍可缓存）；`cachedJson`/`partmap` 晚到或错误不写回；`loadJson`/`uv`/`texture` 手写缓存也接 `cacheEpoch()`。
- **3D 预览提交**（1075）：`switchData` 同一 URL 不 force 返回 `true`，abort/超时/旧代次/失败返回 `false`；UV 密度 / 面积壳 / 动作帧 / 白模直显入口改 `const ok = await switchData(...); if (!ok || !isCurrent()) return;`。

## 四、status 刷新、降级与上下文

- **口径**：`_status_is_fresh()` 60s；只有 `_STATUS_LOCK` 持锁跑 `run.py status`，同一时刻唯一后台刷新线程；`rc=1（有红资产）` 是成功（`_refresh_failed(rc)=rc not in (0,1)`）；失败 30s 冷却；派生缓存仅当 `status.json` 文件签名变化才失效。
- **状态机**：过期 → SWR 旧读数 + refreshing + 1.2s×8 轮询；`force=1` 锁忙/空闲都立即回旧 + 后台 force（不排队第二次）；无 `status.json` → `status_boot=true` 空壳 + 后台生成，启动失败/冷却回 503；前端 `_statusForcePending` 到新 status 才清缓存重拉 intake。
- **无 GL**（1051）：`stage3d` 先建 scene/camera/controls（纯 JS）后建 renderer；renderer 失败只留 null + `unavailable`，`#noglNotice` 放 `#viewport` 兄弟位绝对定位，文案说明「没有 WebGL / 看板读数台账照常 / 换 GPU 浏览器或 Blender」；`.nogl-note` 用告警黄。实测环境真相：`--disable-gpu` 仍可能走 SwiftShader（约 25fps@1280×900），故新增 `CDP_NO_GL=1`（`--disable-gpu --disable-software-rasterizer --disable-webgl`）作真复现；ANGLE 下测帧要 `readPixels(1px)` 强制同步。
- **WebGL 上下文**（1074）：`watchWebGLContext` 处理 `webglcontextlost`（`preventDefault` 防永久丢弃、8s 后提示超时）与 `webglcontextrestored`（提示 1.6s 后隐藏）；初始化即抓 `WEBGL_lose_context` 扩展供重试按钮调用，`uv3d.dispose()` 清理监听与 overlay。

## 五、验证总账

- 定向回归四类：`TestViewerPayloadPerf` 10 条、`TestStatusRefreshSWR` 12 条、`TestViewerSwitchRaceGuard` 4 条、`TestViewerWebGLContextUi` 2 条，合计 **28/28**。
- 活页契约：`viewer/viewer_contract_check.py --fixture` **28/28**，`--boot-only` 4/4；无 GL `tests/test_viewer_nogl.py` 静态 17 + 端到端 3；注释预算 `test_comment_budget` 11 项。
- 关键实测：参考图 96KB、compact 1.76MB、uvmesh single-flight 0.470s、SWR 首包 0.25–0.29s、force 锁空闲 23.8ms / 锁忙 21.3ms、首次 boot 20.6ms、WebGL 丢失→点重试 1.2s 后「3D 已恢复」、无 GL 截图 393,686B 完整页且 `选中生效=True`。

## 六、边界与遗留

- 无 WebGL 时确实看不了 3D，提示条只在形变→3D 定位页出现；无能力预检，仅 try/catch 兜底；提示条未在全库统计「有 GL 且能画」的活体证据（样本无带 `--poses` 的 defect 读数）。
- `renderRefImg` 等只做请求代次，未统一取消全部旧请求；贴图页仍缺真实延迟 A/B 样本，只有源码守卫；预览入口失败路径靠静态断言，未逐个造 900ms 端到端。
- 长写操作（`render-variant`/`new-asset`/`analyze/defect`）不设短超时；超时空态多数复用既有加载失败提示，无独立重试按钮。
- `cacheDel` 全局代次保守，可能多一次 fetch；`refreshStat` 旧手动请求可能提前恢复按钮文案（按钮 disabled，实际点不到）。
- status 侧：后台刷新超过 10s 只提示手动刷新，不无限轮询；已有后台刷新时新 `force=1` 不排队，等当前那次完成；无 `status.json` 首次生成失败/冷却回 503。
- WebGL `restoreContext()` 只对浏览器/测试主动丢失可靠；真实驱动崩溃后以「重新加载页面」兜底，overlay 不谎报恢复；`stage3d` 常驻无 dispose。
- 查看器 `force=1` 绕过前端直调时仍拿到旧读数，需调用方自行重试。

## 七、原件索引（`_archive/`，保号留档）

- [1050-viewer_payload_perf_2026-12-06.md](_archive/1050-viewer_payload_perf_2026-12-06.md)
- [1051-无GL降级与stale误标_2026-12-06.md](_archive/1051-无GL降级与stale误标_2026-12-06.md)
- [1052-viewer_switch_race_2026-12-06.md](_archive/1052-viewer_switch_race_2026-12-06.md)
- [1053-查看器说明文字砍到十分之一_2026-12-06.md](_archive/1053-查看器说明文字砍到十分之一_2026-12-06.md)
- [1054-viewer_page_race_2026-12-06.md](_archive/1054-viewer_page_race_2026-12-06.md)
- [1055-viewer_fetch_timeout_2026-12-06.md](_archive/1055-viewer_fetch_timeout_2026-12-06.md)
- [1057-viewer_uvmesh_singleflight_2026-12-06.md](_archive/1057-viewer_uvmesh_singleflight_2026-12-06.md)
- [1059-viewer_status_swr_2026-12-06.md](_archive/1059-viewer_status_swr_2026-12-06.md)
- [1061-viewer_cache_error_payload_2026-12-06.md](_archive/1061-viewer_cache_error_payload_2026-12-06.md)
- [1062-viewer_cache_epoch_2026-12-06.md](_archive/1062-viewer_cache_epoch_2026-12-06.md)
- [1068-viewer_request_races_abort_2026-12-06.md](_archive/1068-viewer_request_races_abort_2026-12-06.md)
- [1072-viewer_status_cache_flush_2026-12-06.md](_archive/1072-viewer_status_cache_flush_2026-12-06.md)
- [1073-viewer_status_boot_nonblocking_2026-12-06.md](_archive/1073-viewer_status_boot_nonblocking_2026-12-06.md)
- [1074-viewer_webgl_context_retry_2026-12-07.md](_archive/1074-viewer_webgl_context_retry_2026-12-07.md)
- [1075-viewer_preview_commit_guard_2026-12-07.md](_archive/1075-viewer_preview_commit_guard_2026-12-07.md)
- [1076-viewer_force_refresh_background_2026-12-07.md](_archive/1076-viewer_force_refresh_background_2026-12-07.md)
- [1084-viewer_force_refresh_nonblocking_2026-12-06.md](_archive/1084-viewer_force_refresh_nonblocking_2026-12-06.md)