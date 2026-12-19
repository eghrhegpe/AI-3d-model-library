# 152 — 查看器的「AI 操作契约」：让脚本能寻址、能读数、能落位（2026-11-30）

> 一句话：**查看器 AI 操作契约**：无障碍审计结论（无 ARIA/键盘/focus）+ 第一轮落地（`contract.json` 清单 84/7/5、姿态与图层进 URL、超线边读数表文本出口、`__V.snapshot()` 快照、静态+运行时双闸门）+ 顺带修掉 TDZ 致 `?asset=` 深链必崩的既有缺陷
> 服役：证据
> 来源：本机实跑（headless Edge CDP 8/8 绿 + 深链截图）
> 状态：11-30

> **哈希失效注（2026-12-02 实测）**：本文引用的工具仓提交 `e52d50a` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-11-30 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

> 主问题：**本项目自制的查看器（资产控制台）是否专为「AI 操作浏览器控制」设计？**
> 审计结论：**无障碍设计 = 没有；AI 可控性 = 部分有，且是真实强项，但强在「API + URL + CDP」，
> 不在「选择器契约」。** 本轮做第一轮：把「部分有」补成「有契约」。
> 第二轮（无障碍）**未做**，清单见 §五。

## 一、审计结论（动手前的事实）

前端只有两个文件：`_rigcheck/defect_viewer/index.html`（543 行）+ `app.js`（1860 行，单文件模块）。

### 无障碍：没有

严格 grep（`aria-*` / `role=` / `tabindex` / `:focus-visible` / `prefers-reduced-motion`）：
**前端两个文件全部 0 命中**。仅有的 43 处 `aria` 串是 `font-variant-numeric` 与 `id="variantAsset"` 的假阳性。

| 项 | 状态 |
|---|---|
| ARIA role / label | 无（唯一 `role=` 是 `app.js:261` 的 `data-role` 业务字段） |
| 屏幕阅读器 | 无 live region——toast 是普通 `<div id="toast">`，读屏听不到任何提示 |
| 键盘导航 | 发布的两个文件**零 keydown 处理器**；唯一的 Escape 处理埋在未发布的历史草稿 `variants/C_canvas_dock.html` |
| focus 管理 | 抽屉/检查器纯 class 切换，无 focus 转移、无 trap、无 `inert` |
| focus 环 | 全页只有 2 个元素有（`#gasset`、`#drawerSearch`），其余 26 个 button/select/checkbox 全裸 |
| 动效降级 | 无 `prefers-reduced-motion`，但全篇 `transition:.15s` + Three.js 自动动画 |
| 判读冗余 | 强依赖颜色：「同壳接缝 / 跨件接缝」只靠 `#ff5d5d` vs `#ffa63f` 区分 |

唯一的地基是真的：`<header>/<nav>/<main>/<aside>/<footer>`、26 个 `<button>`、10 个 `<label>`、
`lang="zh"`、`details/summary`——Tab 能走完，读屏能读到标题与按钮文字。**只有地基，没有工程。**

### AI 可控：部分有，且是本仓库的真实强项

已有（做对的）：

1. **API 面完整 + 有机器闸门**——12 个 `/api/*`，`run.py:905` 的 `_run_viewer_contract()` 正则比对
   前端 `fetch('/api/x')` 与后端 `p == "/api/x"`，实测 10/10 对齐。
2. **URL 可寻址**——`?asset=&tab=&data=&jump=`，`syncUrl()` 写、`app.js:1198` 还原；
   302 丢 query 导致深链退空态专门修过（commit `e52d50a`，`docs/150` §三）。
3. **CDP 无头链路已跑通**——`tools/viewer/home_shot.py`（起 serve + headless Edge + `Runtime.evaluate` 轮询 +
   `Page.captureScreenshot`）；`docs/150` 把「Edge `--screenshot` 对 SPA 首页是实测死路（4 连败）」写成制度。
4. **无登录态**——只绑回环，无 auth/cookie/token。
5. **读数是真 DOM 文本**——47 处 `textContent =`，`#stats` / `#variantDiff` 可直接 `innerText` 读。

欠的（本轮补掉的部分）：

- **没有 `data-testid` 契约**——`data-*` 有 20 处但全是 `data-tab`/`data-sec`/`data-promote` 业务字段
  （去 `window.*` 全局 RPC 的重构副产品），脚本只能靠 `id` 和 `.vcard`/`.btn3d`/`.vchk` 这类 class 硬记。
- **姿态不可寻址**——`selPose` 只在内存，姿态列表不进 URL。
- **3D 形变超线边只在 `<canvas>` 里**——像素，脚本读不到；姿态几何同理。
- **console 只有一条重复的调试输出**（`app.js:1535` / `:1830`），不是结构化接口。
- **没有测试框架**——全仓 `playwright|selenium|puppeteer` 零命中，自动化是一次性 CDP 脚本。

## 二、本轮交付：契约三件套 + 两个闸门

### 1. 清单文件（唯一存放处）

`_rigcheck/defect_viewer/contract.json`：**静态 testid 84 个 + 动态 testid 7 个 + URL 参数 5 个**。
> 计数为当时快照；2026-11-30 R160 后已扩至 98/7/7 并新增 `js_api` 段（`window.__V` 契约），见 `docs/160`。
命名约定：`vw-` 前缀 + 语义（`vw-asset-select`、`vw-defect-stats`、`vw-edge-row`）。
静态清单 = index.html 里恒定存在的元素，**或由 app.js 的 spec 数组声明一次、运行时生成的按钮**（后者称「生成式静态」：`testid: 'vw-quad-btn'` 字面量在代码里，DOM 由 `V_TAB_SPECS` 构建，见 `docs/164`；运行时仍按 static 清单逐个查活 DOM，故契约强度不降）；动态清单 = app.js 运行期生成的条目（同一 testid 多次出现，
用各自的 `data-*` 区分：`vw-pose-item` 配 `data-pose-index`、`vw-variant-card` 配 `data-name`、
`vw-asset-card`/`vw-drawer-item` 配 `data-dir`、`vw-source-card` 配 `data-f`、`vw-anim-card` 配 `data-file`）。

### 2. URL 全量可寻址（原先只覆盖 3 个参数）

| 参数 | 含义 | 本轮新增 |
|---|---|---|
| `asset` | 资产目录名 | 原有 |
| `tab` | 阶段轴页（8 个） | 原有 |
| `data` | 读数 json 路径 | 原有 |
| `pose` | 选中姿态在 `D.poses` 的下标 | **新增** |
| `off` | 被取消勾选的图层开关 id **全集快照** | **新增** |

`?off=` 是快照而非增量：`syncUrl()` 每次写「当前全部未勾选的开关」，`restoreUrlState()` 读回时
先全勾再关掉列出的。理由：默认态里 `tHeat/tComp/tSus/tWire/tXray/tPosed` 本来就是关的，
增量语义无法表达「回到默认」。

### 3. 文本读数出口（画布之外的数）

新增 `#edgePanel` / `#edgeTable`（折叠 `<details>`，限高 280px 滚动）：
把同一批 `allRecords` 摊成纯文本表——姿态 / 类型（形变·接缝·同壳·跨件）/ mm / ×gate / 顶点a / 顶点b /
主导骨A / 主导骨B，按 mm 降序列前 400 条并写明总数。**数值一个不重算，只换呈现：探针仍是唯一出处。**

实测（丛雨 `defect_congyu_textured.json`）：超线边 7800 条 = 形变 5200 + 接缝 2600，展开后
`innerText` 29912 字符；折叠态 `textContent` 同样可读（26699 字符）——脚本两条路都通。

### 4. 结构化状态快照

```js
window.__V.snapshot()   // 一份 JSON：asset/tab/data/gate/sel_pose/poses[]/layers{}/visible/edges_total/url/vlog_tail
window.__V.json()       // 同一份的字符串形式
window.__V.setPose(i)   // 程序化选姿态（不用去点 DOM 再回读 class 判断生效没有）
window.__V.testids()    // 页面上现存的全部 testid（运行时自证）
window.__viewerState    // 每次状态变化自动更新的当前快照
window.__viewerReady    // 首屏就绪信号（脚本等它，不 sleep 猜）
```
状态变化时同时打一行结构化日志：`console.info('[viewer-state] ' + JSON.stringify(snapshot))`。

### 5. 两个闸门

| 闸门 | 判什么 | 挂哪 |
|---|---|---|
| `doctor/viewer_ai_contract`（`run.py`） | 静态：清单里的 testid 在 index.html **恰好一次**，或（0 次时）在 app.js 的 spec 数组里以 `testid: 'x'` 字面量声明**恰好一次**（生成式静态，重复声明也红）；动态：在 app.js 有生成点；**漂移**：页面出现但清单外的 testid 判红（`${...}` 模板占位符除外，其具体值由 spec 字面量登记）；URL 参数双向对齐 | `run.py doctor` |
| `viewer/viewer_contract_check.py`（新工具） | 运行时：真浏览器（headless Edge + CDP）里 8 项——静态 testid 全在活 DOM、快照可读、`?pose=` 落位、`?off=` 还原、读数已加载、读数表有文本、折叠态也读得到、表行可寻址、`setPose()` 写回 URL。**R160 加 3 项**：`__V` 成员可调用、快照字段齐全、全局量存在（12 项，见 `docs/160`）；**163 加 1 项**：形变页 tab 声明与 DOM 一致（读 `window.__dTabAudit`，缺按钮 / testid 改名 / `aria-controls` 指错 / 缺 `role=tabpanel` / 多出未登记按钮都红）→ 现 13 项 | 命令行，退出码 1 = 不通过 |

`doctor/viewer_ai_contract` 判红而不是告警：契约的意义就是「脚本敢照着写」，漂了就等于契约失效。

## 三、顺带修掉的既有 bug（比契约本身更要紧）

做契约验证时，**深链打不开**：`?asset=…&tab=defect` 一进去就抛三连 ReferenceError，
整个模块初始化中断 → 3D 视口根本没建起来。

根因是 **TDZ（暂时性死区）**，不是新代码引入：

```
Uncaught ReferenceError: Cannot access 'seamWorst' before initialization
    at renderInspector (app.js:855) ← 由初始化块里的 showPane(startTab) 同步调用
Uncaught ReferenceError: Cannot access 'canvas' before initialization
    at resize (app.js:1896)        ← 同一条链的下游
Uncaught ReferenceError: Cannot access 'gateAsset' before initialization
    at recomputeGate (app.js:1383) ← switchData 的续段
```

模块体从上往下执行：初始化块 `if (apiOK) { … }`（含 `showPane(startTab)` → `renderInspector()`）
**同步**跑在 `let allRecords = [], seamWorst = '—', …` 与 `const gateAsset = …` 的声明语句之前 →
读到还没初始化的 `let/const` → ReferenceError → 模块初始化中断。

**为什么以前没炸**：无深链时 `curAsset` 为空，`renderInspector()` 提前 `return`，正好绕开 `seamWorst`；
**一旦带 `?asset=` 深链**（也就是 `docs/150` 那三条「看图路由」和 `tools/viewer/home_shot.py` 的全部用法）就必崩。
`tools/viewer/home_shot.py` 只回读 `gasset.value` 就报「选中生效=True」，因此这个崩一直没被发现——
**页面看着能截到图，其实 3D 视口是空的**。

HEAD 版本同样有这个顺序（`git show HEAD:defect_viewer/app.js`：初始化块 1091/1095，
`const canvas` 1217，`let allRecords` 1240），**与本轮改动无关，是既有缺陷**。

修法：把两个声明**提到初始化块之前**（不改调用顺序）：

```js
let allRecords = [], seamWorst = '—', radius = 1, center = new THREE.Vector3();
const gateAsset = () => curAsset || _urlAsset;
```

修后实测：深链进页面 → 无异常 → `window.__viewerReady === true` → 3D 视口出模型（截图见 §四）。

> **教训（值得进死路表）**：**SPA 的模块顶层 `let/const` 声明顺序 = 初始化顺序的隐形依赖。**
> 「先声明后用」在模块内部成立，但**跨越一个同步执行的顶层 `if` 块就不成立**。
> 症状是「模块初始化中断」而不是「某个功能坏」——页面半成品、无报错在界面上。

## 四、证据

- 运行时验证（`python _rigcheck/viewer/viewer_contract_check.py`，headless Edge + CDP）**8/8 全绿**：
  静态 84 个 testid 在活 DOM 里一个不少；`?pose=3` → `sel_pose == 3`；`?off=tHeat` → `layers.tHeat == false`
  且 `layers.tDef == true`；读数表 29912 字符可读；`vw-edge-row` 400 行；`__V.setPose(0)` 后 URL 出现 `pose=0`。
  报告落 `_rigcheck/reports/viewer_contract_check.json`（该机读读数按 `docs/219` 已出库、料不进库——可重跑 `python _rigcheck/viewer/viewer_contract_check.py --json out.json` 复核）。
- 静态闸门：`run.py doctor` 的 `viewer_ai_contract` 绿（清单 84/7/5 对齐）。
- 观感：`_rigcheck/reports/home_shot_congyu_defect.png`（已出库，按 docs/219 料不进库；缺陷页，3D 出模型 + 橙色超线边叠加 +
  展开的读数表 + 右侧检查器读数），全幅调试件 `_rigcheck/reports/dbg_defect_panel.png` 已随 `docs/219` 出库、不再在库（它仅由手动 CDP 会话截图产出、无脚本可重跑，「同页全幅」观感以该存活件为参照）。

## 五、下一轮（未做）：无障碍

清单与本轮同源，改动面更大（触及全部 26 个按钮、9 个 section、抽屉/检查器开合）：

1. ARIA：`<canvas>` 加 `role="img"` + `aria-label`；toast 改 live region（`role="status"`）；
   抽屉/检查器加 `aria-expanded` / `aria-hidden`；图层开关组加 `role="group"` + `aria-label`。
2. 键盘：阶段轴 ↑↓ 切换、抽屉/检查器 Escape 关闭并**把焦点交还触发按钮**（现在 Escape 处理只存在于
   未发布的草稿 `variants/C_canvas_dock.html`）；焦点陷阱（抽屉打开时 Tab 不跑到背景）。
3. focus 可见：全页统一 `:focus-visible` 环（现在只有 2 个元素有，且其余 26 个控件无自定义焦点样式）。
4. 动效降级：`@media (prefers-reduced-motion: reduce)` 关掉过渡与 Three.js 自动动画。
5. 判读冗余：颜色之外加形状/文字编码（「同壳/跨件」不能只靠两个相近的暖色）。

## 六、与既有死路的关系

- 本轮**没有**动任何数值口径：gate 仍是身高 × 0.9%，主指标仍是边长绝对增量 mm，
  探针仍是唯一出处（读数表只换呈现，不重算）。
- 深链修复动的是**模块初始化顺序**，不碰读数来源与判定逻辑；`docs/150` 的三条看图路由现在才真正可用。
