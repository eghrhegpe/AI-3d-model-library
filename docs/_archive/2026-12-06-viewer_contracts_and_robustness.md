# 查看器契约、纯计算外提与健壮性合卷（2026-12-06～07）

> 主张：查看器线归为一卷：纯函数外提不碰 DOM 契约、部件/模式/降级口径单源、首屏四刀与请求代次/超时/缓存/status SWR 收口；17 轮修复后接口清单仍见 `1056`。
> 类型：实测
> 前提：1021/1023/1024–1026/1028–1029/1045/1050–1084 原篇与浏览器契约/单测；原件均在 `_archive/` 保号。
> 证据：`viewer_contract_check --fixture` 全通过；`js/part_terms.test.mjs` 9 项、`viewer_stage_modes.test.mjs` 18 条；17 轮前后负载、代次、超时与降级读数见各节表。
> 边界：纯计算外提保持 DOM 契约逐字符不动；接口清单与渲染入口仍分别以 `1056`、`2026-12-08-pipeline_hubs.md` 为准；`app.js` 仍约 3990 行。
> 服役：证据
> 状态：2026-12-06～07 落地；2026-12-17 三卷合一，原 3 篇入 `_archive/` 保号。

## 一、纯计算外提试点（1021、1023、1028–1029）

| 编号 | 模块 | 抽出的判据 | 等价性锁 / 结果 |
|---|---|---|---|
| 1021 | `js/pose_rows.js` | `poseOrder`（max_mm 降序、缺值 0、同值稳定、保原始下标）、`poseBandIndex/Bg`（2/4/8 左闭右开四档 + 四档暗底）、`poseRowView`（ratio/over/seamN/topBone） | 单测 16 条含边界 `1.99→0 / 2→1 / 3.99→1 / 4→2 / 7.99→2 / 8→3`；DOM 九条 `data-*`/onclick 一个字节未动；模板逐字符一致 |
| 1023 | `js/stats_rows.js` | `statsRows`（结构模式后缀、gate 口径差、接缝最坏全量优先 0 也算、清单有却 0 跑成、`posed_positions` 计数）、`statsRowHtml`、`GATE_DIFF_EPS=0.05` | 单测 26 条；顺修 `Math.abs(9-9.05)` IEEE754 假差（先按 0.001mm 归整再比，9 vs 9.05 不报、9 vs 9.06 报，唯一语义变化）；`n_verts` 缺失给 `—` 不再抛；`app.js` 净减 18 行 |
| 1028 | `js/source_picker.js` | 四桶（本资产本服装/本资产别服装/其他资产/不可渲染）、两套排序、三种读数标签、空组不出标题 | 单测 17 条含未选资产/未选服装/`error` 优先 `kind`/`sev_max` 缺失写 `最坏?mm`/`outfit_inferred` 加 `?`；四种尾注原文照搬；`sourceCardMeta` 与 `srcNoteFor` 留在原地 |
| 1029 | `sourceCard()`（`source_picker.js` 扩展） | 每份读数自己的 gate 上色、非 2 的幂黄标、错误截 80 字包 warn、推定服装括注 | 单测累计 28 条；`test_regression` 原 grep `app.js` 字面量改读 `js/source_picker.js` 并加「app.js 必须注入 `sevCss`」（CI 第一轮抓到空注入风险）；`data-f/bad/kind/testid` 原样保留；确认 `renderAssetLevel` 仅 25 行（三次更正，不再拆） |

### 二、边界与余量

- `renderStats` 三个空态分支（`no_source`/`load_error`/无 `positions`）需先把 `curAsset`/`matches`/`DATA` 变成显式入参，留后；`renderAssetLevel` 三块 `util.js` 报告块（`boneAxisHtml`/`seamSlipHtml`/`glbGateBriefHtml`）无单测，优先级低于前端 js 测试。
- 若阈值挪进 `configs.js`，`POSE_BAND_EDGES` 应引用该处；暗色底仍手写属主题变体。
- 方法：每个 tab 按「纯判据进 `js/`、DOM 留 `app.js`、判据单测 + 契约检查」三层走，不再逐篇解释方法论。

## 二、口径、分页模式与降级态（1024–1026、1045）

| 编号 | 主题 | 关键结论 / 改动 |
|---|---|---|
| 1024 | 匿名资产条目 | 仓根未跟踪 `work/` 被 `_is_asset_dir` 兜底判成资产 → 账里多 `{dir:'work', asset_id:'-', status:null}`，弄红 schema 快照两条并把短名 `work` 塞进规则 25 名字表；处置：散件挪 `.work/koharu_split_scratch/`，新增守卫 `asset_id` 为空或 `'-'` 就红；余量：`status_scan` 可把无账本目录单列 `others` 而非入 `assets[]`，临时产物一律进 `.work/` |
| 1025 | 部件口径三分 | 连通块（焊 0.1mm 拓扑连通壳，实测 1/96/105/134）≠ 语义部件（G2 拆分→补全 节点/对象序）≠ 绑定级部件（U1 ≥8 件/材质分家/眼件独立）；`configs.js` 的 `PART_TERMS/partTerm` 单源；3D 摘要改「连通块 N · 语义部件 M（未跑 multipart 显示 —）」，按钮/表头/图例全跟随；语义部件按钮按 `semTargetIndex`「同号+顶点数相等」守卫，不按顶点数全表搜；`part_peek` 的 `n_parts` 数据 schema 不改名；颜色算法未改、`worst_edges` 尚不在 `obj_three` |
| 1026 | 五段查看器矩阵与 vMode | 素材/台账无 3D；白模/UV 密度预览/源选版/形变/动作共用单例 `#viewport`（`borrowViewport/releaseViewport`），仅 UV 判读交付 GLB 用独立 `#uv3dCanvas`；串色根因是全局 `vMode`：改 `V_STAGE_MODES + vModeAllowed`（白模只留 `clay/comp/sus/flags/band`，UV 留 `clay/uvdensity`），`setVMode` 按当前页校验，`_vModeByStage` 每页记住模式，进白模先写回模式再 `/api/obj-three`，深链 `uvdensity` 白模回落 `sus`，删白模「UV 密度」按钮（静态 testid 199→198）；未拆五套 WebGL 上下文 |
| 1045 | UV 页缺图处置文案 | UV 页重做把 `r.uvmap` 为空时的 `pic` 渲染成空串（与「密度读数正常」同形）；PNG 不进库是合法常态，恢复 `vw-uv-map-absent` 可见提示「没有分色图，不是没有密度读数——要目检重跑带 `--uvmap` 命令」；教训：重做 UI 先问「没有数据时长什么样」，契约红先本地复现再归因；`uv.js` 暂无 js 单测靠契约 |

### 二、验证与边界

- 验证：schema 守卫 + 回归 239 条；`viewer_js_tests` 11 件/57 项；`viewer_js_syntax` 21 源 0 失败；`viewer_ai_contract`（静态 198）/`viewer_a11y_contract` 全绿；实机：白模无 `uvdensity` 按钮且深链回落 `sus`、UV 预览切回白模恢复 `sus`、语义部件按钮对齐高亮与错位 toast。
- 遗留：`status_scan` 未把无账本目录分流 `others`；同连通块多判据双色需逐边读数；`semantic` 计数依赖同 stem `*_multipart.json`；未拆每段独立 WebGL 上下文（需重构 renderer 注入）；形变页仍保留 `comp/sus` 着色；`uv.js` 无单测。

## 三、健壮性与首屏性能（1050–1084）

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

### 二、首屏与几何负载

- **参考图页**：权威+推测共 10 张原图 5.93MB → `/api/thumb`（Pillow、`exif_transpose`、480px WebP q82、LRU 128）+ `<img loading="lazy" decoding="async">`，失败 `onerror` 退回原图一次；总计 96KB。
- **`/api/uvmesh`**：按 `(adir, stem, compact)` 做字节缓存（`glb_sig`/`pbr_sig` 失效，上限 24 件，缺失 GLB 只缓存 15s）；冷并发 single-flight `_UV_MESH_INFLIGHT`（键带 GLB 指纹，waiter 18s 上限）；`?compact=1` 用 f32/u32+base64，4.13MB→1.76MB，旧客户端不传仍拿数组。
- **渲染**：主舞台 DPR 封顶 2，四象限 scissor 按 `getPixelRatio()` 换算；UV 3D 隐藏不画、`controls.update()` 无变化且不脏不画（dirty 由换几何/标记/选中/贴图到达/resize 置位）。
- **注释预算**（1053）：`infrastructure/lint/comment_prune.py` 只删/换注释，保留每文件一句开场、每分节一句导读与硬约束；`infrastructure/lint/comment_audit.py` 可复算，`test_comment_budget` 卡总量与形状。后端 `viewer/viewer_serve.py` 的 docstring 压到 9.8%，接口清单搬去 `1056`。

### 三、请求层与页面竞态

- **统一入口 `fetchJson(url,{timeout,signal})`**（1055/1068）：AbortController 超时一定抛人话；支持外部 signal 转发，外部取消报「请求已取消」；启动 status/datasources 并发，各 12s；读数 15–20s，长任务 POST 30/60s。
- **代次表**：`_switchSeq`（switchData/loadJson）、`_refRenderSeq`/`_partRenderSeq`/`_vRenderSeq`/`_vPickSeq`、`_texRenderSeq`、`_previewSeq`、`_statRefreshSeq`、`_metasSeq`、`_intakeSeq`；写 DOM/写全局前均比对代次并绑当前资产 `dir`。
- **取消**：`switchData` 新一轮先 `_dataCtrl.abort()` 上一条；abort 只是省流量，`_switchSeq` 仍是最后提交守卫；`loadJson` 对已 abort 的 signal 不写 `load_error`。
- **缓存**（1061/1062）：`isErrorPayload(v)` 单判据（非空 `error` 字符串或 `ok:false`；`{error:null}` 仍可缓存）；`cachedJson`/`partmap` 晚到或错误不写回；`loadJson`/`uv`/`texture` 手写缓存也接 `cacheEpoch()`。
- **3D 预览提交**（1075）：`switchData` 同一 URL 不 force 返回 `true`，abort/超时/旧代次/失败返回 `false`；UV 密度 / 面积壳 / 动作帧 / 白模直显入口改 `const ok = await switchData(...); if (!ok || !isCurrent()) return;`。

### 四、status 刷新、降级与上下文

- **口径**：`_status_is_fresh()` 60s；只有 `_STATUS_LOCK` 持锁跑 `run.py status`，同一时刻唯一后台刷新线程；`rc=1（有红资产）` 是成功（`_refresh_failed(rc)=rc not in (0,1)`）；失败 30s 冷却；派生缓存仅当 `status.json` 文件签名变化才失效。
- **状态机**：过期 → SWR 旧读数 + refreshing + 1.2s×8 轮询；`force=1` 锁忙/空闲都立即回旧 + 后台 force（不排队第二次）；无 `status.json` → `status_boot=true` 空壳 + 后台生成，启动失败/冷却回 503；前端 `_statusForcePending` 到新 status 才清缓存重拉 intake。
- **无 GL**（1051）：`stage3d` 先建 scene/camera/controls（纯 JS）后建 renderer；renderer 失败只留 null + `unavailable`，`#noglNotice` 放 `#viewport` 兄弟位绝对定位，文案说明「没有 WebGL / 看板读数台账照常 / 换 GPU 浏览器或 Blender」；`.nogl-note` 用告警黄。实测环境真相：`--disable-gpu` 仍可能走 SwiftShader（约 25fps@1280×900），故新增 `CDP_NO_GL=1`（`--disable-gpu --disable-software-rasterizer --disable-webgl`）作真复现；ANGLE 下测帧要 `readPixels(1px)` 强制同步。
- **WebGL 上下文**（1074）：`watchWebGLContext` 处理 `webglcontextlost`（`preventDefault` 防永久丢弃、8s 后提示超时）与 `webglcontextrestored`（提示 1.6s 后隐藏）；初始化即抓 `WEBGL_lose_context` 扩展供重试按钮调用，`uv3d.dispose()` 清理监听与 overlay。

### 五、验证总账

- 定向回归四类：`TestViewerPayloadPerf` 10 条、`TestStatusRefreshSWR` 12 条、`TestViewerSwitchRaceGuard` 4 条、`TestViewerWebGLContextUi` 2 条，合计 **28/28**。
- 活页契约：`viewer/viewer_contract_check.py --fixture` **28/28**，`--boot-only` 4/4；无 GL `tests/test_viewer_nogl.py` 静态 17 + 端到端 3；注释预算 `test_comment_budget` 11 项。
- 关键实测：参考图 96KB、compact 1.76MB、uvmesh single-flight 0.470s、SWR 首包 0.25–0.29s、force 锁空闲 23.8ms / 锁忙 21.3ms、首次 boot 20.6ms、WebGL 丢失→点重试 1.2s 后「3D 已恢复」、无 GL 截图 393,686B 完整页且 `选中生效=True`。

### 六、边界与遗留

- 无 WebGL 时确实看不了 3D，提示条只在形变→3D 定位页出现；无能力预检，仅 try/catch 兜底；提示条未在全库统计「有 GL 且能画」的活体证据（样本无带 `--poses` 的 defect 读数）。
- `renderRefImg` 等只做请求代次，未统一取消全部旧请求；贴图页仍缺真实延迟 A/B 样本，只有源码守卫；预览入口失败路径靠静态断言，未逐个造 900ms 端到端。
- 长写操作（`render-variant`/`new-asset`/`analyze/defect`）不设短超时；超时空态多数复用既有加载失败提示，无独立重试按钮。
- `cacheDel` 全局代次保守，可能多一次 fetch；`refreshStat` 旧手动请求可能提前恢复按钮文案（按钮 disabled，实际点不到）。
- status 侧：后台刷新超过 10s 只提示手动刷新，不无限轮询；已有后台刷新时新 `force=1` 不排队，等当前那次完成；无 `status.json` 首次生成失败/冷却回 503。
- WebGL `restoreContext()` 只对浏览器/测试主动丢失可靠；真实驱动崩溃后以「重新加载页面」兜底，overlay 不谎报恢复；`stage3d` 常驻无 dispose。
- 查看器 `force=1` 绕过前端直调时仍拿到旧读数，需调用方自行重试。

## 四、原件索引（`_archive/`，保号留档）

- [`2026-12-06-viewer_pure_core_pilot.md`](_archive/2026-12-06-viewer_pure_core_pilot.md)
- [`2026-12-06-viewer_terms_modes_and_degraded_states.md`](_archive/2026-12-06-viewer_terms_modes_and_degraded_states.md)
- [`2026-12-06-viewer_robustness_perf.md`](_archive/2026-12-06-viewer_robustness_perf.md)
