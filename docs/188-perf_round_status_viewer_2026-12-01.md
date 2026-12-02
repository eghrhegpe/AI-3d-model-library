# 188 — 性能轮：status 哈希并行、/api/status 双扫、viewer 空转渲染（2026-12-01）

> 一句话：**性能轮：大头换了地方**：上一轮子代理报告 15 条全真但逐条改下去只省几毫秒——先纠正量法（`curl` 墙钟含进程启动 ~60ms，`%{time_total}` 才是服务端；handler 合计 ~3ms，`_META_CACHE` 已在），真正能动的是 force 链与空转渲染。三件做完：① `status_scan` 成品 sha256 提到整树 4 线程超集预哈希（16 文件/174MB 串行 425→172ms，`scan_tree` 810→605ms，**落盘 status.json 深比 0 差异**；不选 post-pass 因为 flag 顺序一变就是读数一变）；② `/api/status` 基准立绘双扫合一（启发式分支不看 aj，多打一次递归 glob；新旧两服务同盘不同码并跑，响应逐字段一致）；③ **viewer 渲染环在 canvas 藏于 `display:none` 的 pane 里仍满帧**——台账页 5s 13,587 次 GL draw/303 帧，改 `offsetParent` 判据后 0 draw/724 帧、切回即恢复（计数补丁要打在 `WebGL2RenderingContext.prototype`，打在 `WebGLRenderer.prototype.render` 会得到假的 0，three 把 render 挂实例上）。两件**故意不做**并登记：`bone_dump` 的 `depth_span` 局部/世界口径（改它动验收读数，需拍板）、deliver 两次 `glb_probe` 合并（权威测量链，要配 deliver 全链复测）。`/api/defect` 每次重跑 Blender 是设计不是缺陷，「按资产并行 defect 锁」建议不采纳
> 服役：证据
> 来源：本机实跑（同进程 A/B 3 轮 + 双端口对照 + WebGL draw 计数器；契约 13/13、a11y 14/14、doctor/viewer_js_syntax 0 失败；test_regression 16/17，1 红是存量 gitignore PNG）
> 状态：12-01

> **为什么写这篇**：上一轮子代理性能报告 15 条事实全真，但**按条改下去只省几毫秒**——
> 我先量错了对象（拿 `curl` 墙钟当服务端开销，那 60–70ms 是 `curl.exe` 自己的进程启动），
> 重测之后大头换了地方。本文只登记**实测过的数**与**据此做完/故意不做的改动**，
> 免得下一轮又去改那些 3ms 的条目。工具仓三个提交：`35219f1`（status_scan）、`6082025`（viewer_serve）、`aa09a3b`（viewer）。

## 一、先纠正口径：延迟到底花在哪

用 `%{time_total}`（不是墙钟）在 127.0.0.1 上实测：

| 路由 | 耗时 | 说明 |
|---|---|---|
| 静态件（app.js） | 1.8 ms | — |
| `/api/status` 缓存命中 | 5–31 ms（噪声大） | 富化段本身只占 3.2 ms |
| `/api/datasources` | 14–26 ms | `_META_CACHE` 已在，全量解析只在冷启动发生 |
| `/api/status?force=1` | **918 ms → ~870 ms** | 大头是 `run.py status` 子进程（解释器启动 + scan_tree） |

**结论**：报告里逐条点的 handler 项合计 ~3ms，属于「顺手改清楚」；真正能感知的只有 force 那条链。
同理 `/api/defect` 的「每次重跑 Blender」是**设计不是缺陷**（`viewer_serve.py:103` 同机 `blender -b` 并发抢 GPU/内存 +
`_clear_stale_out` 故意不做新鲜度短路，docs/151 §一、docs/155），报告建议的「按资产粒度并行 defect 锁」不予采纳。

## 二、做完的三件（都带前后数与「读数不变」证据）

### 1. `status_scan`：成品 sha256 提到整树并发预哈希（35219f1）

- 剖面：`scan_tree` 776 ms 里 `sha256_of` 累计 381 ms，但哈希发生在**每资产内部**（一次只 2 个文件）→ 拿不到并行收益。
- 真实交付件基准：16 文件 / 174 MB，串行 425 ms → 2 线程 225 → **4 线程 172** → 8 线程 154（摘要逐位一致，4 线程够用）。
- 改法：`scan_tree` 开头按「asset.json 指到且存在」的**超集**哈希一次成表，`scan_asset` 的新鲜度判据一字不动、只查表，
  表里没有仍回退现场哈希。指针解析抽成 `_resolve_ptr` 供两处共用（否则预哈希键与现场解析出两种字符串）。
- 为什么不用「延后到 post-pass」：`STALE_FREEZE` 标志插在 blend→glb 循环里，延后会把它甩到 flags 末尾，
  **顺序变了就是读数变了**。
- 验收：`scan_tree` 810 → 605 ms（3 轮交替，同一进程内 A/B），落盘 `status.json` vs 基线**深比 0 差异**。

### 2. `/api/status` 基准立绘只扫一遍（6082025）

- `_art_for` 的三视图启发式分支不看 `aj`，`refs` 为空时它自己就退到启发式 → 原先「先用 `{}` 跑一遍、再带 asset.json 跑一遍」
  对 12 个资产各多打一次递归 glob。合并成一次（asset.json 读不到 = 传空 dict，等价于原来的 `continue`）。
- 验收：富化整轮 3.2 → 2.3 ms；**新旧两个服务同时在线**（8199 旧码 / 8200 新码），`/api/status` 响应逐字段一致。
  这条是「顺手改清楚」，不是性能胜利。

### 3. viewer：视口不可见就停渲染环（aa09a3b）

- 量法：给 `WebGL2RenderingContext.prototype.drawElements/drawArrays` 挂计数器 + 自己的 rAF 帧计数
  （**别挂 `WebGLRenderer.prototype.render`**——three 把 `render` 挂在实例上，prototype 补丁永远计数为 0，
  我第一版就是这么拿到假的「0 draw」的）。
- 基线：台账页（3D canvas 在 `display:none` 的 pane 里）5s **13,587 draw / 303 帧** ≈ 46 draw/帧满帧空转。
- 改后：隐藏时 **0 draw / 724 帧**；点回「3D 定位」恢复出数（624 draw / 157 帧）；带真读数深链同样验证
  （隐藏 0 draw / 724 帧 → 切回可见即恢复）。
- 判据只用 `offsetParent`：可见性由浏览器算，pane 隐藏 / 子 tab 隐藏 / 视口借还三条路径一次覆盖；
  循环里不写 DOM，这次读取不触发强制重排。
- 顺带两条取数收敛：⟳ 刷新与 defect 导出后的 `switchData` 两处「直拉 datasources 写回 metas」抽成 `metasFresh()`
  （**这两处必须绕缓存**，不能换成 `cachedJson`）；UV 视图的贴图 2 的幂检查改查 `metas` 里的 `tex_dims`，
  UV 页数据源请求 2 → 1，读数不变（`贴图 4096×4096（2 的幂 ✓）`）。
- 闸门：`viewer_contract_check` 13/13、`viewer_a11y_check` 14/14、`doctor/viewer_js_syntax` 6 源 0 失败。

## 三、故意没做的两件（留给下轮，别当已完成）

1. **`bone_dump.py:73-75` 的 `depth_span` 用局部坐标、注释写世界坐标**（`wco` 算完没人用）。
   改它 = 物体带变换时 `depth_m` 读数变化，**会动验收数据**，需单独拍板 + 重跑对照，不在性能轮里顺手做。
   > **已收口（`docs/189` §三，工具仓 `cf83765`）**：拍板方式改成先量风险——8 件交付 `matrix_world` 全单位阵，
   > 修正对存量读数逐位无损（复跑 1.0036m 不变、全 JSON deep-equal），于是无需重跑对照即可动。
2. **deliver 链两次 `glb_probe` 合并成一个 Blender 进程**（`run.py:533` 补跑 deform / `:547` anim）。
   省一次解释器启动（十几秒），但要在同进程里连跑两个探针——pose 清理、NLA 静音、`_fresh` 删旧读数、
   `keep=DIGEST` 语义全都要重定，属**权威测量链改动**，得配一次 deliver 全链复测（≥2 件、报告深比）才配进库。
   本轮不动。

## 四、方法论（这轮真正值钱的部分）

- **量之前先确认量的是谁**：`curl` 墙钟含进程启动 ~60ms，`%{time_total}` 才是服务端；
  prototype 补丁要打在**真正被调用的那层**（three 的实例方法 vs WebGL 上下文的 prototype 方法）。
- **基线一律 `git archive` / 另起服务，不就地替换在版文件**：并行会话可能正在改同一个文件，
  窗口期内被覆盖掉的是别人的改动，不是我的现场。本轮的新旧对照靠**两个端口跑同一份磁盘文件的不同代码版本**做到
  （8199 起于改动前、8200 起于改动后），全程没动过一次工作区。
- **性能改动一律配「读数不变」证据**：深比 0 差异 / 响应逐字段一致 / 同一 UI 文案复现，否则「变快了」不算结论。
