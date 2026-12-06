# 745 · 形变页左栏「显示图层」视觉重组（互斥项 pill 化 + 语义分组）

> 一句话：744 把着色三选一改单选组后，左栏「显示图层」仍是 11 行平铺（4 radio 一排圆点 + 7 checkbox 混排）——**纯视觉重组，语义/契约零改动**：dmode 四 radio 套分段 pill（radio 视觉隐藏但 DOM/键盘/读屏/checked 全保留，外观交 label + `:focus-within` 焦点圈），checkbox 按语义分四组两列（表面着色/基础层/叠加层/修饰），灰态单源 `dmodeOff()`（radio.disabled 与 label.off 同步，灰牌仍聚焦可感知）。746 同日续记见 §六。
> 服役：证据
> 来源：用户「继续优化互斥项的 ui 交互，当前左栏 ui 挺复杂」；`docs/744`（dmode 单选组前置决定）；变体页 `#vModes` 分段 pill 既有形态（162，同库复用不发明新控件）；`docs/154` 读屏/键盘契约（radio 原生语义是 a11y 地基，不许为美观牺牲）；用户「不太想建新文档，完善旧文档即可」（746 续记本篇，不另开文档）
> 状态：12-04 建；746 同日续记

## 一、复杂度从哪来

744 落地后「显示图层」块的构成：4 个原生 radio（一排圆点，与 pill 化分段按钮的观感脱节）+ 7 个 checkbox 无分组平铺。用户的认知负担在两点：
1. **哪些是一伙的看不出**——「形变超线/接缝/变形形态」都是加法叠加层、「网格/线框」是基础几何、「全部姿态/X 光」是视图修饰，平铺 11 行全等权重；
2. **radio 圆点 vs pill 按钮观感分裂**——变体页 `#vModes` 早已 pill 化（162），形变页还是原生控件，同库两套「单选」长相。

## 二、决定：视觉重组，不动语义

| 面 | 做法 | 契约影响 |
|---|---|---|
| dmode 四 radio | 套 `<span>` 进 `.dmode` 双列 pill 网格；`input` 视觉隐藏（`position:absolute;opacity:0`，**不出 DOM**），`label` 画 pill，选中态 `.on`（`setDMode` 同步 label 类，与 vMode 同形）、灰态 `.off`；焦点圈走 `label:focus-within` | **零**——`input[name="dmode"]` 的 checked/disabled/键盘方向键/读屏 radiogroup 全部保留；testid `vw-dmode-*` 一个没动 |
| 7 checkbox | 按语义分「基础层/叠加层/修饰」三组，组标签 `.tg-group` 跨双列；`#toggles` 既有 2 列 grid 不变 | 零（label 文案微调：「可疑件（白模）」→「可疑件」、「顶点热力」→「热力」，testid 不变） |
| 灰态单源 | 新增 `dmodeOff(value, off)`：`radio.disabled` 与 `label.off` 一处同步；两处旧直写 `.disabled`（无网格快照 / 无 comp/sus 数据）改走它 | 零 |
| 首帧 | checked 的 clay label 在 HTML 直接给 `.on`，不等首次 `setDMode` | — |

**没做的事**：`#toggles` 的 7 个 checkbox 没改任何绑定/事件；contract.json、a11y 清单、URL 参数、快照字段全部原样（doctor `viewer_ai_contract`/`viewer_a11y_contract` 改后重跑全绿是佐证）。

## 三、改动清单（`_rigcheck/defect_viewer/`）

| 文件 | 改动 |
|---|---|
| `index.html` | 「显示图层」块重组：`tg-group` 组标签 ×4 + dmode pill 化（radio 外包 span）+ checkbox 归组；`clay` label 静态 `.on` |
| `viewer.css` | `.tg-group`（跨列小灰字）；`.dmode` 双列 pill 网格 + `label.on/.off` 外观 + `input` 视觉隐藏 + `:focus-within` 焦点圈（避开创库的 `:has()` 兼容面） |
| `app.js` | `setDMode` 同步 label `.on`；新增 `dmodeOff()` 灰态单源；两处 `radio.disabled` 直写改走它 |

## 四、验证

- `node --check app.js` 过；
- `run.py doctor .`：`viewer_js_syntax`（10 源 0 失败）/ `viewer_ai_contract`（testid 集合、URL 参数、`__V` API 全对齐）/ `viewer_a11y_contract`（ARIA/键盘/CSS 底座对齐）三查全绿；
- 残留红：`toollint`（`glb_export` 未挂工具索引 + `status_scan.py` 死兜底，均为并行 glb-export 会话欠账，`docs/742` 云开）与 `status`（跨机交付缺盘），与本改动无关。

## 五、边界

- **radio 不出 DOM 是红线**——隐藏用 `position:absolute;opacity:0` 而非 `display:none`：后者会出 tab 序、读屏失去 radiogroup，744/154 的键盘无障碍直接回退；
- **`.off` 不禁焦**：灰态 radio 仍可 Tab/方向键到达（`disabled` 属性仍生效但保留焦点可感知），与 `docs/743` 灰牌「别把 disabled 从 tab 序消失」同族教训；
- 若后续要「预设一键组合」（744 §六 没做的事），入口应建在 pill 组上方，别再往 checkbox 堆开关。

## 六、后续减负（746，同族续记，不另开文档）

> 12-04 同一天接着治「臃肿的表现方式」。范围从本篇的「形变页左栏显示图层」扩到整个控制台视图层；判据仍是 §二那条——**只动表现，不动语义/契约**。唯一例外是删死对象时对象与契约条目一起下架（不是「删了不管契约」）。

### 6.1 组序按「新手视线漏斗」重排（本篇 §二续）

745 落地后四组按**功能类型**排（着色→基础层→叠加层→修饰），新手第一行看到的是最不该先理解的「表面着色（互斥）」。746 改按**新手注意力**排：

| 位置 | 原（功能类型序） | 新（视线漏斗序） |
|---|---|---|
| 1 | 表面着色（互斥） | 基础显示（网格/线框） |
| 2 | 基础层 | 着色（互斥四选一） |
| 3 | 叠加层 | 缺陷叠加（超线/接缝/变形形态） |
| 4 | 修饰 | 高级修饰（罕用） |

着色组内 pill 顺序不动（素模→热力→连通块→可疑件）；高级修饰组内按「X 光/全部姿态」调序。只动顺序与组标签，`testid`/`checked`/绑定全不动。判据：CSS 是纯 grid 顺序流、无 `:nth-child` 依赖，重排不破样式。

### 6.2 图例归位 3D 页（744 后续修正）

`#legend`/`#defLegend`/`#bar` 原在「读数表」tab（`index.html`），但 `renderDefLegend()`（744 新增）画的是「当前着色 + 激活叠层」——服务 3D 视图。结果：看 3D 着色时读不到颜色含义，要切到读数表才知道。746 把图例 details 挪进 `#dViewStage` 的 `#panel`（紧跟显示图层），id/testid 原样。744 §二把图例改成动态本就是为 3D 着色，放错 tab 是 163 三 tab 拆分时的遗留。

### 6.3 三类死界面清理

判据是**不可达**，不是「不好看」——可点、可键盘到达、可深链的对象即使难看也只改表现（§二做法），不删。

| 对象 | 死因 | 清理 |
|---|---|---|
| 4 个 `legacy-pill` | `viewer.css` 早已 `display:none`（155），JS 每轮仍写统计 | 删 span + 写入逻辑 |
| 页头 `pageAction` | 155 起 `display:none !important` | 删按钮 + 契约 `vw-page-action` |
| 锐评 `结论·事实`/`覆盖与轮次` 两个 tab + panel | 原生 `disabled` 点击被吞、键盘漫游排除、深链只认 `live`（`app.js:1787`）→ 连内置的「本轮未开放」理由条都渲染不到 | 删 4 个 testid、6 条 ARIA 断言、spec 两条、理由条循环、`.crit-disabled-view` CSS；理由移回 `docs/196` |

**契约对称性**：静态 testid 173→168、a11y 属性 39→33，减量正好对上删掉的 5 个 testid / 6 条属性；`doctor` 的 `viewer_ai_contract`/`viewer_a11y_contract` 改后全绿是佐证。`C_TAB_SPECS` 的 `live` 字段保留（当前虽只有一个视图），将来加视图时复用。

### 6.4 姿态排序统一

概览榜单按 `max_mm` 降序（排序副本，`data-pose-index` 保留原始下标），3D 姿态列表却按 `D.poses` 原始顺序——概览点第一行（最坏）进 3D 后，最坏落在列表中间。746 让 3D 列表同口径降序；**显示顺序不影响口径**：`onclick`/URL 仍用原始下标，`markSel()` 从「按 children 下标」改「按 `data-pose-index`」，否则选中态会错位。

### 6.5 变体页与对照标签

- 变体页「诊断模式」一个 details 混着着色（5 个 vmode）、基础显示（网格/线框）、视角（正/侧/背）三个维度——补 `.tg-group` 组标签，CSS 选择器从 `#toggles .tg-group` 扩到 `.layer-section .tg-group` 复用同款样式；DOM/testid 不动。
- 两个「对照」入口撞名：现跑单版三视角（`🖼 对照视图`）与既有 `.work` 多版拼图（`📐 选版对照总拼图`）数据源不同（`app.js:528-530` 已写明），是不同功能不是重复。标签改「单版实渲对照」/「多版横评拼图（.work，非交付判据）」。注意折叠回按钮文案在 JS 里重写（`app.js:525`），两处必须同步改。

### 6.6 落地与验证

提交 `a90d82b`（漏斗重排）、`bd666b2`（P1 三项）、`bfb3fee`（P2/P3），均在 `_rigcheck` 仓（本篇 745 在 `c4d3587`）。`node --check` 过；`run.py doctor .` 的 `viewer_js_syntax`/`viewer_ai_contract`/`viewer_a11y_contract` 三查全绿。残留红 `status`（跨机交付缺盘）与 `toollint`（并行会话 `glb_export` 台账 entry）均与本次无关。

**并行纪律**：三次提交同期工作树有他人 `new_asset.py`/`run.py`/`rigcheck_tools.py`/`glb_export.py` 改动，均按白名单只 add 自己的文件，提交后核对剩余未暂存列表，确认没带走别人的东西。
