# 208 刷新不统一审计：选择态归属 + 状态快照出口（2026-12-01）

> 一句话：**刷新不统一审计**：`_uvManual` 被自动退档覆盖不是孤例——两族共 8 处。位置语义状态跨上下文续命（`_vPicked`/`_uvHotSrc` 换资产靠索引不越界静默套新件）；状态变更出口多而漏（切页/切服装/⟳ 都不刷 `window.__viewerState`，`clearCaches` 漏 `critData` 内存态使锐评页刷新无效）。加归属守卫 + `emitStateHook` 单点汇聚 + 快照补 outfit/gen
> 服役：证据
> 来源：静态 node --check + 契约语法校验
> 状态：12-01 建

> 缘起：用户「继续分析是否有相似问题，是否为刷新不统一不规范的问题吧」。
> 上一轮（`docs/204`）修了 UV 三问块的 `_uvManual` 手动锁定被自动退档覆盖。
> 本轮把查看器里**所有**「位置/归属语义的状态」和**所有**「状态变更出口」扫了一遍——
> 结论：不是孤例，是两族系统性问题，共 8 处，本轮一并根治。

## 一、共同根因

两族问题长得不一样，根子是同一个：**状态没有绑定它所属的上下文，或者出口不唯一**。

- **族 A · 位置语义的状态跨上下文续命**：用「数组下标」当状态，换资产/换源/换读数后
  数组内容全变了，下标却因「没越界」被当作仍然有效 → 静默套到新组件的另一件上。
  `docs/204` 的 `_uvSel` 是这一族的第一个被发现者，当时给了解法（绑 `{dir,stem}`），
  但同族兄弟没同步改。
- **族 B · 状态变更出口多而漏**：`window.__viewerState`（AI 结构化快照）由 `emitState()`
  产出，但原先只在 4 个地方调用。切页/切服装/切生成源/切台账子页/切锐评视图都改了
  快照里的字段，却没一个调 emit → 脚本读到的是上一次快照。同理 `⟳` 刷新只清
  `clearCaches()`（前端 fetch 缓存表），漏了模块私有的 `critData` 内存态。

## 二、族 A：选择态归属守卫（4 处）

| 状态 | 原问题 | 修复 |
|---|---|---|
| `_vPicked`（变体页射线拾取件下标） | 只在换版/换模式时清。`setAsset` 换资产、`genSel` 换生成源、`setOutfit` 换服装都清了 `_vActiveObj` 却漏了它 → 旧下标指向新资产 `D.parts` 的另一件，指导栏显示错件判据 | 三条路径全部补 `_vPicked = null` |
| `_uvHotSrc`/`_uvHotIdx`（UV 热区来源与选中点） | 只按「索引还在不在 withHot 里」退档。换资产后新件第 0/1 份也常带热区，索引不越界 → 旧索引静默续命，热区面板看的不是三问块选中那份。**最隐蔽的一处** | 加 `_uvHotDir`，`dir` 变化时强制 `_uvHotSrc = -1` 走重选；与 `_uvManual={dir,stem}` 同口径 |

**为什么 `docs/195` 那次没发现热区这条**：195 修的是「同一资产里富余岛被画成最糊岛」——
同页两张图的**判据**冲突；本轮是**跨资产**的状态残留，触发条件必须在两件都有热区、
且目标索引恰好都在范围内时才现形，单元测试式的一件一验覆盖不到。

## 三、族 B：刷新出口统一（4 处）

1. **`emitState` 延迟绑定**：它是模块末尾的 `const`，而 `setAsset` 在初始化段（2668 行）
   就会跑，直呼踩 TDZ。仿照已有 `refreshStatHook`/`renderSourcesHook` 加 `emitStateHook`，
   初值空函数、`emitState` 定义后挂真身。
2. **单点汇聚**：`syncUrl()` 是所有视图状态变更（切页/切 tab/切模式/切姿态/换归属）的
   唯一汇聚点，在它末尾统一 `emitStateHook()`；`showPane`、`ledTab`、`setCView`、
   `setOutfit`、`genSel`、`setAsset` 六个出口也各挂一处（它们有的不写 URL）。
3. **快照补归属维度**：`snapshot()` 此前只有 `asset`，没有 `outfit`/`gen`，而顶栏和
   URL 都有 → 脚本无法回答「现在看的是哪套衣服」，只能去解析查询串。`contract.json`
   的 `js_api.snapshot_fields` 同步登记这两个字段。
4. **`⟳` 刷新漏内存态**：`refreshStat()` 里 `clearCaches()` 只清 `_CACHES` 表，`critData`
   是 app.js 的模块私有 `let`——不清它，`critRender()` 见 `critData` 还在就直接用旧对象，
   **在锐评页点刷新等于没点**。修：`critData = null` 一起失效；补 `TABFN` 里没有的
   `ledger` 分支（锐评子页 `critFetch(true)` 强制重取）；出口末尾 `emitState()`。
   与 `renderUVPane` 的「失败响应不进缓存，下次进页自然重试」同一条纪律。

顺手去掉 `selectPose`、`__V.setPose` 里与 `syncUrl` 重复的显式 emit，避免一次操作打两遍日志。

## 四、改了什么

- `_rigcheck/defect_viewer/app.js`：族 A 四处归属守卫；族 B 的 hook/汇聚/快照字段/⟳ 修复。
- `_rigcheck/defect_viewer/contract.json`：`snapshot_fields` 加 `outfit`/`gen`；
  `a11y.js_patterns` 加「刷新出口统一」「选择态归属守卫」两组静态证据（闸门可 grep）。
- 本文 + `docs/README.md` 索引。

## 五、验证

- `node --check _rigcheck/defect_viewer/app.js` → `SYNTAX_OK`。
- `contract.json` JSON 解析通过，`snapshot_fields` 含 `outfit`/`gen`，js_patterns 含新键。
- 逐状态核对重置路径：`_vPicked`/`_uvHot*`/`_vSel`/`_uvManual`/`_vAsset`/`_d3dAutoFocused`/
  `_vActiveObj` 均有明确的跨上下文失效点；`_vGateState` 由每次渲染重算，无需守卫。

## 六、扩大搜索：同源问题续获（同日第二轮）

用户「继续扩大搜索范围」后，把审计从 `app.js` 扩到整个工具栈，又捞到 4 处。

### 6.1 后端缓存与依赖源不同步（服务端版 `critData`）

`viewer/viewer_serve.py` 的 `_DIRS_CACHE`（60s TTL）与 `_INTAKE_CACHE`（按 txt 的 mtime+size）都是
`status.json` 的**派生缓存**：前者给 `/api/datasources` 判读数归属，后者的 `asset` 字段也靠
目录表。但两处重写 `status.json` 的出口（`/api/status?force=1`、`/api/new-asset`）都只重跑
`run.py status`，没清派生表——新建资产后最多 60 秒归属判成 `None`（前端「归属未知」），
intake 行带着过期归属继续上屏。与前端 `critData` 漏随 `clearCaches` 失效完全同构。

修：加 `_invalidate_status_derived()` 统一清两张表，两个 status 重写出口都调用（刷新失败也清——
留旧表只会继续错判）。

### 6.2 活文档残留旧阶段码

`index.html:293` 的「阶段轴语义」details 还停在 docs/202 **之前**：`素材 S0 → 变体 S1 →
形变 S2–S3 → 动作 S4 → 贴图 UV S5`。而左栏 rail 按钮与 docs/202/204 早已定为
S1/S2/S3.5/S4/S4、UV 前移。用户点开这段说明看到的是过期顺序——正是此前反复纠正的
「顺序不对」问题以另一种形式残留。已按 skill 权威重写，并写明 UV 前移的理由。

### 6.3 面骨比档位判据双源无闸

`app.js renderVariantBudget()` 自己现算 `ratio<=500/2000/10000` 的档位，而
`rigcheck_util._ratio_band()`（run.py budget / rigfit 共用）硬写同一组阈值——两份字面量、
无 toollint 镜像闸，是 UV 阈值修之前那类问题的翻版。

修：阈值提成 `rigcheck_util.RATIO_BAND_{SMOOTH,DOABLE,HARD_SPLIT}` 三常量 →
`_ratio_band()` 改引用 → `toollint --write-viewer-contract` 写进生成件 →
`configs.js` re-export → `app.js` import。原有 `uv-mirror` 闸从 3 项扩到 6 项，
生成件过期或前端再抄一份字面量都会被 `toollint` 抓住。运行期行为不变（阈值数值未改）。

### 6.4 闸门覆盖核对

`viewer/viewer_contract_check.py` 遍历 `snapshot_fields`，新增的 `outfit`/`gen` 自动纳入校验；
`run.py viewer_a11y_contract` 遍历 `a11y.js_patterns`，本轮新增两组静态证据逐条 grep 确认存在。

## 七、边界

- 没有改判据数值：面骨比档位只是把既有 500/2000/10000 提成常量，UV 阈值与 FLAG_SPEC 原样；
  `docs/195`/`204` 的结论不变。
- 没有重排阶段轴编号（skill 权威，见 `docs/202`/`204`）；6.2 只是把活文档追平已定案的 rail。
- `emitState()` 在 `syncUrl` 里会随切页频繁调用，日志量增加；这是可观测性的代价，
  脚本由此拿到实时快照——若后续成为噪声源，可改为 debounce，但不要去掉刷新本身。
- `upstream/` 是只读参考项目，`.work/*_publish` 是静态展示页（无状态管理），均不在本项目审计范围。
