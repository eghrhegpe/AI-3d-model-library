# 745 · 形变页左栏「显示图层」视觉重组（互斥项 pill 化 + 语义分组）

> 一句话：744 把着色三选一改单选组后，左栏「显示图层」仍是 11 行平铺（4 radio 一排圆点 + 7 checkbox 混排）——**纯视觉重组，语义/契约零改动**：dmode 四 radio 套分段 pill（radio 视觉隐藏但 DOM/键盘/读屏/checked 全保留，外观交 label + `:focus-within` 焦点圈），checkbox 按语义分四组两列（表面着色/基础层/叠加层/修饰），灰态单源 `dmodeOff()`（radio.disabled 与 label.off 同步，灰牌仍聚焦可感知）。
> 服役：现役
> 来源：用户「继续优化互斥项的 ui 交互，当前左栏 ui 挺复杂」；`docs/744`（dmode 单选组前置决定）；变体页 `#vModes` 分段 pill 既有形态（162，同库复用不发明新控件）；`docs/154` 读屏/键盘契约（radio 原生语义是 a11y 地基，不许为美观牺牲）
> 状态：12-04 建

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
