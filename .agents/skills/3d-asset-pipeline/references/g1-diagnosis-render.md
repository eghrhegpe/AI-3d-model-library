# G1 出口体检·诊断：分级判据 + 单一遮罩 + 多通道图

> **读法**：本文的「翻面」指**网格翻面**（法线 / 面朝向反），不是 UV 翻面；诊断图里的「接缝读数」指开放薄面边界。

> 一句话：**数字查错、分级定责、多通道图定位、修复与纹理解耦**。同一个模型只能有一套说法——
> 判据出一个函数（`severity_of`），遮罩只认件号（不认 bbox），图只画缺陷边（不涂整件），
> 闸门只拦 ERROR（WARN 显式采纳）。

> 本卡给出图与判据；对用户怎么讲这些图（先结论、图注、待勾三态）按 [report-layout](report-layout.md) 和 [voice](voice.md)。

## 现状：同一个模型四种说法（2026-12-09 实测，v1/v4 八份读数）

| 输出 | 谁产生 | 实际口径 | 冲突点 |
|---|---|---|---|
| 逐件可疑 | `part_peek.py` | `nm_ratio = 非流形边/顶点 > 2%` 等四条比例判据 | 47 件可疑里 **43 件是「仅非流形」**；`碎` 要 `multi` 且洞占比>50%，各件实际 5%~29%，永远够不着 |
| 逐顶点通道 | `obj_three.py` | `components` + `flags`（0 健康/1 薄壳/2 负体积/3 碎/4 开壳/5 非流形） | 单色 `tSus #ff8c42` 把 5 类压成 1 类；且**未焊**（顶点 33.4k vs part_peek 焊后 26.4k） |
| 体检图 | `suspect_render.py` | 三角形质心落在**可疑件 bbox±4mm** → 涂红 | 过涂 **1.1×~10×**：v1 原件真可疑面占 49.2%，涂了 **71.2%**；v1 R1 45.3%→67.3%；v4 R1 20.9%→32.5% |
| 闸门/表 | `e1_gate.py`、`genintake.py` | 直接数 `suspect` 件数 | 与上面同源，阈值失衡 → 闸门变噪声（「无新增可疑件」永远红） |

结论：**判据失衡 + 遮罩失真 + 配色压扁**，三处都指向同一件事——没有单一实现。

## 一、判据分级（数字查错）

先按用途分流（`--purpose character|prop|print`）：

- `print`：水密优先。边界边>0 / 非流形>0 = ERROR。
- `character|prop`（默认）：**开放薄面（disc/annulus/tube）是合法结构**（宽袖、发片、裙摆、薄纱、花瓣），边界边只作 INFO；只有**闭合件上的边界**才是破洞。

分级表（阈值按本次读数校准，可调）：

| 级 | 判据 | 处置 |
|---|---|---|
| ERROR | 面数=0；闭合件体积<0；闭合件边界环≥1 且洞占比>0.5 | 回生成端/拦截 |
| WARN | 非流形边**绝对条数 ≥5** 且 `nm_verts≥3`；翻转边 ≥8；`multi` 且洞占比>0.5（碎） | 可采纳，记录理由 |
| INFO | 非流形 1~4 条（接缝读数）；`sheet` 薄壳；开放薄面边界 | 只读数，不进候选 |
| OK | 其余 | — |

要点：**比例判据（`S3_NM_RATIO`）降级为读数**，不再单独决定 suspect。20 个顶点的发片有 1 条非流形边就 5%，比例法对小件天然畸形惩罚；改绝对条数 + 法线一致性（翻转边）双条件。

## 二、遮罩（图定位）

1. **bbox 一律不用**（实测过涂 1.1×~10×，宽袖/发束互相穿插时必然全图失效）。
2. 用 `part_peek.analyze(vertex_maps=True)` 的 `vertex_comp`（逐原始顶点件号）→ 三角形的件号 = 三顶点投票；件边界不会渗色。
3. 但**逐件填色仍会糊**：一件可疑就是半个上身（本次新法 51 件里 32 件 INFO，躯干件一 WARN 就涂满）。所以诊断图必须三层：
   - 灰模 body（不填判据色）；
   - **缺陷边线段**（唯一定位层）：焊后重建边分类，非流形（≥3 面）红 `#e5484d`、翻转（2 面且绕向相反）品红 `#ff4fd8`；边界边**不画**（角色资产合法，打印模式才画）；
   - 件号色（仅「这是哪件」时开）：HSV 均匀分布，和 comp 视图同口径。

## 三、图集（多通道，固定四张）

1. front/back 灰模 + 缺陷边（本色卡主图）；
2. 放大带**按 suspect 的 y_band 自适应**（不再永远切头颈肩——本次缺陷多在领口/腰缝/靴口）；
3. 可选法线 AOV（面法线→RGB 叠加），防「暗部破洞看不见」；
4. 判读顺序写死：先看边（在哪）、再看件号（哪件）、最后看数字（多少条）。

**已验证**：边级图在 v1 原件 / v1-R3 / v4-R1 三份上出图，能一眼定位到领口接缝、袖口、腰缝、靴口；同数据的 bbox 图分别是「上身全红」「零星碎斑」「躯干半红」。存证 `.work/tripo_image_mode_2026-12-09/diag/edge2_*.png`，对照 `/suspect/suspect_*.png`。

## 四、修复与纹理解耦

- 已有 UV / 贴图的资产（v2）**不整模重摇、不重拓扑**：局部重试只属于白模阶段（无 UV）。
- 必须改已展 UV 的网格时：锁 **face-corner UV**；补面产生的新三角形按「最近源三角形质心」接管 UV；改完重烘焙 normal/AO。顺序固定：拓扑修复 → UV 保留 → 烘焙。
- 本仓库缺口：本地没有 UV 锁定的补面脚本（v2 的 UV 是网页产物、只导出了 `-uv.obj`）。在诊断图定位出「真拓扑破损」之前，这条流程没有输入，先不动 v2。

## 五、落地顺序（不破坏现前端）

1. `part_peek` 增加 `severity` 字段（新字段，旧 `suspect` 原样保留）——单一实现从这里出。
2. `suspect_render.py` 换成本卡的边级三层图，旧 bbox 法留 `--legacy` 作对照（避免一次性推翻历史读数）。
3. 前端 `sus` 单色模式下线，`flags` 换 `severity` 配色；`tSus` 保留一个版本兼容。
4. `e1_gate` / `genintake` 的「可疑件」拆成 `ERR/WARN` 两列，闸门只拦 ERR。
5. 每步都要先跑现状快照（记下当前计数/涂色面占比）再改，改完同机位出图对比。

## 六、落地验收（2026-12-09，①→④ 已提交）

代码：`_rigcheck` 仓 `94814dd`（severity_of / 边级图 / 闸门 ERR-only / 快照脚本）。

- `part_peek.severity_of(p, purpose)`：character|prop 默认豁免开放薄面与边界边；print 才按水密判。
  - ERR：面数 0、闭合件负体积（|vol| ≥ 1e-3）、print 用途下边界边/非流形
  - WARN：碎（multi 且洞>50%）、非流形 ≥ 5 条且 nm_verts ≥ 3、翻转 ≥ 8 条、极小件负体积
  - INFO：非流形 1~4、薄壳、开放薄面、闭合高亏格
- `suspect_render.py`：边级图（非流形红 `#e5484d`、翻转品红 `#ff4fd8`），print 才叠边界橙；短边 <0.5mm 丢弃；放大带按**缺陷边数**加权选。
- `e1_gate.py`：只拦 ERR，WARN>20 只提示；新增 `--purpose` 直通；空网格（0 面/0 件）硬拦。
- 前端 `SEV_COLOR`（ERR 红/WARN 橙/INFO 紫/OK 深绿）已随 `c97cf62` 入库（非本人提交，内容已在 HEAD）。

**11 份历史资产改后快照**（character 口径，`snapshot_after.json`）：

| 件 | 面 | 件数 | 旧 suspect | ERR/WARN/INFO/OK | 闸门 |
|---|---|---|---|---|---|
| v1 | 27,889 | 51 | 7 | 0/6/35/10 | PASS |
| v1R1 | 27,817 | 67 | 10 | 0/8/46/13 | PASS |
| v1R2 | 28,390 | 51 | 6 | 0/6/35/10 | PASS |
| v1R3 | 27,198 | 100 | 10 | 0/8/75/17 | PASS |
| v2 | 29,121 | 62 | 6 | 0/6/47/9 | PASS |
| v2-uv | 29,121 | 62 | 6 | 0/6/47/9 | PASS |
| v3 | 29,534 | 74 | 2 | 0/2/61/11 | PASS |
| v4 | 31,941 | 72 | 14 | 0/9/52/11 | PASS |
| v4R1 | 25,517 | 59 | 9 | 0/10/45/4 | PASS |
| v4R2 | 27,927 | 59 | 12 | 0/7/42/10 | PASS |
| v4R3 | 27,142 | 73 | 12 | 0/10/52/11 | PASS |

结论：旧口径 11 份全都被 suspect 拦（7~14 件），新口径全部放行、没有一件真 ERR——「永远红」确由判据造成。反向验证（不漏报）：同一份 v1-R3 用 `--purpose print` 出 ERR 90、v4-R1 出 ERR 50，闸门照拦；空白 OBJ 触发「空网格」硬拦。

三条实测修正（本卡原有设计未覆盖）：

1. **极小件负体积不是 ERR**：v4-R1 两只 48 顶点、30mm 的闭合件体积 -2e-5，位置在脸侧成对出现，形态像镜像翻面。改判 WARN 并写「疑镜像翻面→翻法线可修」，避免为 2 个配饰把整件打回。阈值 `S3_SEV_NEGVOL_SMALL=1e-3`。
2. **放大带要按边数选，不能按件数**：v4-R1 的两只小件曾把放大带拽到靴子（0.00~0.19），而真缺陷大头在腰/袖；改按 nm+flip 边数后 v1-R3 落在 0.34~0.58（腰/袖接缝）。
3. **空网格是最高优先硬拦**：网页端「面 0/顶点 0」是加载中（v4-R3 实测等 35 秒），此时点导出/保存会得到 0 面文件。闸门现在直接判 FAIL，不进入逐件判据。

遗留：前端 `SEV_COLOR` 未登记进 toollint 的 viewer 契约（`flag-spec-mirror` 仍是 5 条类别，读的是 flags 而非 severity）；WARN 是否再按部位分层（254 条非流形的大躯干件）仍待拍板；v2 保 UV/贴图不动。

## 七、前端对齐与 WARN 细分（2026-12-09 收口）

**WARN 不降级，只加标签**（用户裁定：254 条非流形在躯干是灾难级拓扑，不能降 INFO）：

- `severity_tag`：`STRUCTURAL`（碎件，或非流形 ≥20 条；大件 ≥3,000 顶点时 ≥10 条也算）/ `TOPOLOGY`（少量脏边、极小件负体积，可翻法线/修边）。闸门对两者一视同仁，只拦 ERR。
- 实测（11 份）：结构破损 1~7 件/份，v1-R3 5 件（连衣裙 33 条、4,107 顶躯干 14 条）、v4 4 件。
- 前端件详情显示「分级：WARN·结构破损 非流形14条/顶点6」，旧 `suspect` 行改名「旧比例判据」，诊断提示给「结构破损 n 件，建议局部修复或重摇，不降级」。

**变体登记打通（viewer 真机验证）**：

- 根因不是登记脚本，是 `status_scan` 的时间比较：账本 `generated` 带 `+08:00`、文件 `mtime` 是 naive，`mt - gen_dt` 直接 TypeError → 整件资产 `SCAN_ERROR` → `variant_scan` 读不到 `model_dirs`（parts=0）→ viewer 永远「0 版登记」。已加 `_local_naive` 统一口径，并用 `tests/test_status_mtime_tz.py` 锁死。
- 修复后 `variant_scan --root rigcheck-assets --asset 千恋万花-鞍马小春 --force`：parts=37（glb=10）/ diffs=24 / uv=38。重试件全部可点选。
- 真机目检（甜品店服 / 全身-v1-局部重试-v3 / 可疑块）：连衣裙（WARN·结构）整件橙，袖 INFO 紫，腿 OK 绿——**连通件之间无串色**；但件内部无法区分领口与裙摆，验证了「件级填色只作总览，边级图才是定位」这一分工。
- 深链修复（已验）：`gasset` 每次重填 options 后回填 `curAsset.dir`（此前顶栏永远显示「— 选择资产 —」而数据已加载）；`openVariant3D` 末尾补一次 120ms 延时 `resize`（首帧 resize 可能早于 `v3d-open` 布局，canvas 停在 300×150 → 空白舞台）。
- 结构破损独立配色：`SEV_COLOR.STRUCT=#e8590c`（比 WARN `#ef9f27` 更深），图例五档；件详情仍写「WARN·结构破损」。
- `4模同框` 已验：四条下身体变体铺满 2×2，各自独立归一化取景；同步转/缩正常（截图见 `.work` 外，未入库）。
- 环境坑（非代码）：Chrome 启动参数被回滚成 `--disable-gpu` 时 WebGL2 不可用 → 3D 页空白 canvas 300×150；需改回 `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader` 并重启。
- 四模 404 已结案：控制台唯一 404 来自 `/favicon.ico`，非 three.json 缺失（四条 `obj-three` 全 200）；`index.html` 加 `<link rel="icon" href="data:,">` 后控制台零错误。全量回归 11 份读数与 `snapshot_after.json` 逐字段一致。

**当前前端通道口径**：素模 / 连通块 / 可疑块（=severity 四档色）/ 判据分色（按 flags 类别）/ 高度带。图例已为 ERR 红、WARN 橙、INFO 紫、OK 绿。

## 八、缺陷边视图（2026-12-09，前端与服务端对齐）

件级色块只能回答「哪一块该修」，不能回答「修在哪」。白模 3D 页此前把 WARN/STRUCT 整件涂橙，大躯干一涂就是半个上身——和服务端边级图（只画缺陷边）两套观感。已把服务端口径搬进 viewer：

- **数据**：`obj_three.build` 新增 `defect_edges={nm:[[a,b]],flip:[[a,b]],min_mm:0.5}`，0-based 原始顶点号；焊 0.1mm 后按边分类（≥3 面=非流形，2 面绕向相反=翻转），短边 <0.5mm 丢弃。与 `suspect_render.edge_classes` 同口径，`tests/test_defect_edges_parity.py` 锁计数一致（v1R3：125/31）。
- **前端**：新增「缺陷边」模式并设为白模默认；灰模 + 红 `#e5484d`（非流形）/品红 `#ff4fd8`（翻转）。边画成三棱柱 tube（直径≈模型高度 0.6%），绕开 WebGL 线宽锁 1px；开深度测试，背面缺陷不透过身体。原「可疑块」改名**「分级总览」**，保留件级 severity 上色（总览用），不再当定位用。
- **四模同框**：同一模式下也铺灰模 + 缺陷边（此前固定 suspect 填色，和单选不一致）。
- **顺带修**：换装/换源时若停留在 3D/四模，重铺舞台（原只 `renderVariant`，canvas 留在旧视口 → 空舞台）；深链 `obj` 按 `rel/name` 归一化匹配，兼容反斜杠。
- **视觉边界**：tube 在 128px 缩略下约 1~2px，全身远景仍偏小；定位靠「放大带/近景」，缩略线不等于缺线。服务端四图仍是提交证据。

## 九、判词分层与 2026-12-09 冻结（S4 白模 QA）

同一条资产会同时挂两种判词，判定对象不同，不能互相当矛盾：

- **拆件 gate「GATE verdict OK」**：对象是 S4 拆件后的九项结构断言（G1 覆盖、G2 死骨、G2b、G3 单骨吞权重、G6 边长拉伸、G7 穿透、G8 真实动作参与）。`G8 SKIP` = 本文件没有能绑到该骨架的自有 clip（不是通过、也不加分），**不计入通过、也不抵扣失败**。`GATE verdict OK` 只说明结构断言这一层没挂。
- **台账 `status/verdict = S4 BLOCKED`**：对象是交付判词。小春当前是 deform_probe 210 姿态中 152 超 gate（worst 114.98mm，gate 10.51mm）＋ walk_cycle 22.85mm（gate 10.5mm）。这和“顶层 BLOCKED 是当前政策的正确输出”同理。
- **文件级共因**：`actions=[]` 与 `G8 SKIP` 来自源文件没有自有 clip（koharu/小春、matsuri/茉子同症状），按文件级记一次，不按资产重复解释；修复归生成端补动作，不归各资产。
- **小春 BLOCKED**：已判定的 `accepted_pending`——不阻塞共享、不回改基线、不降级、不豁免，待下一阶段（重绑或动作降幅）处理。G8 SKIP 不参与加分，不拿它抵消 BLOCKED。

冻结快照（2026-12-09）落 `docs/freeze/2026-12-09-s4-snapshot.{md,json}`：11 份白模读数、commit 归属、判词分层、lint 状态都写进去；读数可追到 commit，不只追到“当时跑过”。

## 十、白模界面可靠性（2026-12-09，深链/刷新/失败态）

目标不是再加视图，而是让「看到的版 = 选中的版 = 读到的数」在刷新、分享、换资产和依赖失效时都成立。本轮只动 `defect_viewer/app.js`（`_rigcheck` 仓 `780bc90`）。

- **深链 `obj` 先消费再回填**：原 `setVariantTab('3d')` 先同步 URL、再 `renderV3dPick().then()` 异步回填，`_vActiveObj` 会抢在深链参数前把第一版铺上；`syncUrl` 又没持久化 `obj`，刷新/分享必回第一版。现改为模块级 `_deepObjPending` + `takeDeepObj()` 一次性消费，`ensureVariant3D(wantArg)` 优先用 want；`syncUrl` 在 3D 直显时写 `obj`。真机：`?obj=…全身-v1-局部重试-v3.obj` 首屏选中 v1R3（存证 `viewer_reliability/deeplink_v1r3_first_load.png`），刷新后仍是 v1R3（`reload_keeps_v1r3.png`）。
- **深链作用域**：pending 记下 URL 带来的 `asset/outfit`，只在当前资产/服装仍匹配时消费；先换资产再进 3D 不会拿上一资产的版名去新资产里碰运气。未登记版回退第一版并 toast（`unknown_obj_fallback_v1.png`）。
- **WebGL 缺失提示进舞台**：原先把 `#noglNotice` 插到 `#viewport` 外，3D 页高度为 0 或被面板遮挡时看不见，表现成「空白画布无解释」。现挂进 `#viewport`，`position:absolute` 落在画布上；Chrome 参数被回滚时已实测黄条可见（`api_fail_and_nogl_notice.png`）。
- **读数失败态**：`loadJson` 取数失败时其实返回 `true` 并写 `D.load_error`（看板可带着错误态继续画），所以 3D 页不能只看 `ok`。原行为是旧网格/旧摘要仍在、只有 chip 高亮换新版，等于「选中 A、画面和读数还是 B」。现在 `openVariant3D` 同时检查 `D.load_error`：失败即隐藏旧网格，摘要写「读数加载失败：<错误>（画面已清空，不代表空模型）」。真机强制 `fetch` 抛错验证：`api_fail_state.png`。
- **同版重试**：`switchData` 原来见 `next === DATA` 就短路，而失败时 `DATA` 已被写成失败 URL，重选同一版永远不再请求。现在短路条件加 `&& !D.load_error`；真机恢复 fetch 后重选同版，正常渲染并恢复摘要（`api_fail_retry_recovered.png`），不用刷新页面。
- **切资产/换装把旧舞台挂在新标题下**（本轮新发现，真机复现）：`setAsset('reload')` 只跑 `TABFN.variant`，而 `renderVariant` 见 `#v3dHost` 可见就认为「3D 已铺」；`ensureVariant3D` 又有 `!$('v3dHost').hidden` 早退。结果切到丛雨后，标题/chip 已是新资产，摘要和模型仍是小春旧版（`asset_switch_stale_before.png`）。修：ready 后切资产/换装先 `exitQuad`、清舞台与摘要，再 `setVariantTab(vTab)` 重铺；`ensureVariant3D` 去掉 visible 早退；3D/四模切换时跳过旧 `DATA` 的 `applyData()`，避免旧模型被画回来。真机 小春→丛雨→小春、甜品店服→私服 均验证，chip/摘要/模型同资产（`asset_switch_fixed.png`、`outfit_switch_fixed.png`）。
- **切生成源时 chip 仍挂旧源**（本轮新发现，真机复现）：`setOutfit`/gen 切换只跑 `TABFN.variant` + `ensureVariant3D`，但 `#v3dPick` 的 chip 由 `renderV3dPick` 单独按 `curGen` 过滤，没人重画。切到「私服·混元3d-3.1」后，舞台/摘要已是混元单版，chip 还列着 5 个 tripo 版（`gen_switch_stale_chips_before.png`）。修：gen change 的 Promise 链里先 `await renderV3dPick()`，再 `ensureVariant3D`/`toggleQuad`；真机切混元→tripo→混元均只剩当前源的 chip（`gen_switch_chips_fixed.png`），刷新后 `gen`+`obj` 保持（`gen_refresh_keep.png`）。
- **分源状态口径（未改，先登记）**：当前只有单个 `curGen`，没有 per-(asset,outfit) 记忆。同一资产「私服·混元」切到「制服·tripo」再切回私服，会回落到私服第一源（tripo），不记上次的混元。URL 显式带 `gen` 时以 URL 为准。是否要做 per-outfit 记忆属于产品口径，不在本轮擅自改；先按「每套服装第一可见源为默认」执行。
- **实现坑**：`setAsset` 在模块初始化阶段就会被调用，早于 `let quadOn`；同步进 `setVariantTab` 会 TDZ 崩页（`Cannot access 'quadOn' before initialization`）。首屏重铺仍交给 vtab 恢复，只有 `window.__viewerReady` 后的用户切换才走新路径；四模判据用 `#viewport` 的 `quad-on` class，不读 `quadOn`。
- **四模切到单版资产被甩回概览**（本轮新发现）：`applyVariantTabGate` 见当前 `vTab='quad'` 且新版数 <2 时，直接 `vTab='overview'` + `setVariantTab('overview')`，用户从 4模切到只有 1 版的资产会突然离开模型页。修：门控失效时若当前是 quad，先落 `3d`（3D 也禁用才 overview）；`setVariantTab` 对禁用 quad 同样先试 3D；`toggleQuad` 失败分支也回 3D，避免留空 2×2。真机：丛雨 4模 → 切小春（仅 1 版），tab 落 3D、摘要为小春-和服-obj8K（`quad_to_3d_fallback.png`）；深链 `vtab=quad` 到单版资产同样落 3D（`deep_quad_single.png`）。
- **仍未系统覆盖的可靠性面**：换装/换源瞬间的双请求竞态（已有 `_previewSeq`，未做压测）、四模同框退出/重进的相机状态、浏览器参数被平台回滚成 `--disable-gpu` 时的启动自检。这些登记为下一轮，不在本轮声称已修。

## 十一、variant 刷新收敛（2026-12-09，`_rigcheck` f6f6503）

第十节把「切资产/换装/切源」的三类串台逐个修了，但四个入口仍各自拼一套刷新顺序：`setAsset`、`setOutfit`、gen change、`setVariantTab` 都负责一部分状态、卡片、chip、门控、舞台和 URL。结果是每修一个入口，就在另两个入口留一条同类缺口。本轮只收敛「scope 变更后的 variant 舞台刷新」这一层，不动 `switchData` / `partmap` 数据层。

- **统一事务 `refreshVariantScope({stage})`**：调用方先冻结上一态（`3d` / `quad` / null），更新 asset/outfit/gen 并清 `_vActiveObj/_vPicked`、退出旧四模；事务内 `await renderVariant()` → 等门控/卡片落定 → `await renderV3dPick()` → 按上一态恢复舞台：`quad` 且门控允许才回四模，否则单版 3D；`3d` 回单版。URL 由 `setVariantTab` 最后落一次。
- **接入范围**：`setOutfit` 和 gen change 先接入（这两条原先连 `renderVariant` 都不 await）；`setAsset` 在 `window.__viewerReady` 后的 3D/四模路径接入，首屏仍走 vtab 恢复（避开 `quadOn` TDZ）。门控函数里的 `quad→3d` 局部兜底保留，作为最后一道保险；门控纯化与删除 `renderVariant` 尾部自动开版留作下一步，不在本轮混入。
- **连点令牌**：`_variantScopeSeq` 每次进入事务自增；await 回来后 token 不一致就丢弃，不把上一套服装/源的门控和舞台结果盖到新选择上。真机 20ms 内私服→制服→寝間着，最终落寝間着、chip/摘要/URL 全是寝間着。
- **回归（真机）**：深链 v1R3 首屏正常；小春→丛雨→小春 3D 一致；丛雨私服→制服→私服 一致；私服 tripo→混元 chip 只剩 1 版、切回 tripo 恢复 5 版；丛雨 4模同框 → 切小春（单版）落 3D 且摘要/chip 是小春；深链 `vtab=quad` 到单版资产落 3D。截图存 `.work/tripo_image_mode_2026-12-09/viewer_reliability/`。
- **未完成**：门控纯化（`applyVariantTabGate` 仍会在当前 tab 失效时改 `vTab`）、`renderVariant` 尾部自动 `openVariant3D` 尚未删除、四模直接切到另一个 ≥2 版资产未单独压测。这些是收敛的剩余步骤，不声称已完成。

## 十二、共享实现收口（2026-12-09，R44）

按「先砍第二套实现、再收敛同一决策」的顺序做了两项，不碰判据与视觉口径：

- **OBJ 解析单源**：`obj_three.load_raw_obj` 已删除，`load_raw_mesh` 改走 `part_peek.load_mesh → rigcheck_util.load_obj_faces`。负索引归一、FBX 显式报错、GLB 世界矩阵都只保留一处；`obj_three` 不再维护第二份 `v/f` 文本循环。提交 `_rigcheck` `4297b25`。
- **边分类单源**：新增 `_rigcheck/edge_diag.py`，`obj_three.defect_edges` 与 `suspect_render.edge_classes` 都调 `edge_diag.classify_tris`；前者负责 1-based 面 → 焊后 0-based 三角面，后者保持 numpy T/V 契约。顺带修正「多边形按环扫 vs 先三角化」在四边形上的边集合分叉。v1R3 实测计数仍 125/31，边集合与 `suspect_render` 完全一致；`obj_three` 重生成与旧 three.json 的 `triangles/edges/defect_edges` 逐字段一致。提交 `51683d8`，回归 `tests/test_defect_edges_parity.py`、`tests/test_obj_parser_shared.py`。
- **变体池单源**：新增 `defect_viewer/js/variant_pool.js`，`variantPool(pm, genDir, {outfit,objOnly})` 返回 `all / genScoped / scoped / healthy / playable / allPlayable`。替换 `openUVDensityPreview`、`openArea3DPreview`、`ensureVariant3D`、`renderV3dPick`、`renderVariant`、`renderPart`、`toggleQuad` 七处各自拼的 `registered && !broken` + gen/outfit 过滤。卡片、chip、3D 首版、四模现在共用同一池，避免再次出现「chip 有、舞台没有」。提交 `_rigcheck` `37d44ae`，回归 `tests/test_variant_pool.mjs`。
- **真机回归**：深链 v1R3 首屏、分件页 101 行、丛雨私服 tripo→混元 chip 单版且切回 5 版、混元 4模被门控拒绝、丛雨 4模→小春单版落 3D，均通过；控制台无未捕获错误。
- **仍未做**：门控函数 `applyVariantTabGate` 仍带 `vTab` 兜底副作用；`renderVariant` 尾部自动 `openVariant3D` 未删；URL `syncUrl` 仍多入口。这三项留到下一步单独收敛，不与本次共享重构混在一起。
