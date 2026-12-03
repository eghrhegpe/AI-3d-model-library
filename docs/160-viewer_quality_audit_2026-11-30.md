# 160 — 查看器代码质量与架构多子代理审计（2026-11-30）

> 一句话：**查看器代码质量多子代理审计**：前端 P1–P10（TDZ 温床/`__V` 无契约/单文件 2454 行/状态双源/dispose 手工配对）+ 后端 `mode` 零校验/new-asset 吞错/校验重复；R160 已修 3 项（defect mode 白名单、status_refresh 标志、analyze 扩展名白名单）+ 第二轮 js_api 契约（`window.__V` 8 成员/3 全局/16 快照字段，静态+运行时双闸）+ P1 声明集中化 + P6/P7 状态隔离与材质释放
> 服役：证据
> 来源：本机实跑（py_compile + 临时服务 8199 两条 400 + contract_check 12/12 + a11y 13/13）
> 状态：11-30

**范围**：`_rigcheck/defect_viewer/` 前端 + `_rigcheck/viewer_serve.py` 后端 + `contract.json` 防呆机制。
**方法**：4 个只读子代理分片（前端架构 / 后端 API / 契约机制 / 文档演进），主代理复核决定性证据。
**结论**：核心质量不差——契约零漂移、docs/156 假绿灯防线基本落地；风险集中在**单一巨文件的结构性脆弱**与**契约未覆盖的隐式接口**。

## 一、发现（按优先级）

| 级别 | 问题 | 证据 |
|---|---|---|
| P1 | TDZ 结构性温床：声明顺序与执行顺序交错（顶层 await；3D 场景声明在 `apiOK` 块之后） | `app.js:89/97/1649`，修复注释 `app.js:1083-1092`（docs/152 事故） |
| P2 | `window.__V` 运行时 API 面无契约保护，4 条运行时断言靠它，改字段名只静默失效 | `app.js:2367-2459`；contract.json 无此段 |
| P3 | `/api/defect` 的 `mode` 零校验：任意值静默落 deform 且回 ok | `viewer_serve.py` `/api/defect` 分支 |
| P4 | new-asset 的 status 刷新失败被 `except: pass` 吞（docs/156 遗留唯一未收敛点） | `viewer_serve.py` `/api/new-asset` 分支 |
| P5 | `app.js` 2454 行单文件无分层：`renderInspector` ~537 行、`apiOK` 块 ~446 行 | `app.js:1016`、`app.js:1095-1540` |
| P6 | 状态双源：`curOutfit` vs `_riOutfit` 三处手动同步；`_vFocus` 变体页/分件页共享互相污染 | `app.js:103/360`、`app.js:211-212/453-454/1424-1426`、`app.js:497/770-772` |
| P7 | 3D 对象 dispose 手工配对（`dropDataObjects` ↔ `applyData`），新增图层易漏 → GPU 泄漏 | `app.js:1674-1697`、`app.js:2021` |
| P8 | 后端目录名校验黑名单 4 处重复，与 `_path_component_ok` 白名单风格不统一；`/api/analyze` 无扩展名白名单 | `viewer_serve.py:513/572/735/954`、`/api/analyze` |
| P9 | 运行时校验脚本 8 处硬编码裸 DOM id，绕过 testid 契约 | `viewer_a11y_check.py:196/206/240/250/256/275/284`、`viewer_contract_check.py:174` |
| P10 | 高度带逻辑三份拷贝、剪贴板三份实现；animdefect 阻塞 30 分钟无进度心跳 | `app.js:621/674/779`、`app.js:1519/576/811` |

**契约现状**：`static` 96 / `dynamic` 7 / `url_params` 7，与代码双向零漂移；a11y 段全部命中。
**文档漂移**：docs/152:56 仍写「84/7/5」，实际「96/7/7」——计数型描述天生易腐，建议不写死计数。

## 二、R160 已修（第一轮小修，实测通过）

1. **`/api/defect` mode 白名单**：非 `deform/anim` 直接 400。实测 `mode:"Animation"` → `400 {"error":"mode 只支持 deform/anim..."}`。
2. **new-asset status 刷新**：不再 `except/pass`；失败写 `_oplog`，响应带 `status_refresh: false`，前端可见。
3. **`/api/analyze` 扩展名白名单**：只收 `.glb/.obj/.zip/.fbx`（与 intake_watch 能力一致）。实测喂 `.py` → `400 {"error":"analyze 只收..."}`。

验证：`py_compile` 通过；临时服务 8199 实测两条 400 生效；doctor 的 table/toollint 红项为既有（工具计数 117≠118、`dimension_check` 未挂 016），非本轮引入。

## 三、R160 第二轮：js_api 契约补面（P2，已落地）

- `contract.json` 新增 `js_api` 段：8 个 `window.__V` 成员 + 3 个全局量（`__viewerReady`/`__viewerState`/`__vlog`）+ 16 个 `snapshot()` 字段，字段即文档。
- 静态闸门 `run.py` `viewer_ai_contract` 加第五判：成员须在 `window.__V = {...}` 定义（`key:` 与 ES6 简写 `key,` 两种写法都认）、快照字段须在 `snapshot()` 返回、全局量须有写入点；**双向漂移**（清单有代码无 / 代码有清单无）均红。
- 运行时 `viewer_contract_check.py` 加 3 项：`__V` 成员 `typeof === "function"`、快照字段齐全、全局量非 undefined。
- 实测：doctor 静态绿（`__V 成员 8 · 快照字段 16`）；运行时 **12/12 全通过**（新增 3 项全绿）。

## 四、R160 第三轮：声明顺序集中化（P1，已落地）

- `app.js` 把「场景」`const canvas/renderer/scene/camera/controls/...` 与「数据依赖件」`let matClay/mesh/defLines/...` 整块从原 1660 行附近上移到初始化块（`if (apiOK)`）之前，模块级状态现在**全部先声明、后执行**。纯挪位置，不改任何调用顺序。
- 原注释更新为结构说明：新增「被初始化块同步调用」的函数时，不再依赖其引用的 `let` 恰好声明在块前。
- 回归：`node --check` 通过；`viewer_contract_check.py` **12/12**；`viewer_a11y_check.py` **13/13**；doctor 静态契约绿。

## 五、R160 第四轮：状态收敛与对象释放（P6/P7，已落地）

- **P6 状态双源**：审计时提到的 `curOutfit`/`_riOutfit` 已在 docs/159 收敛为单一 `curOutfit`（复核确认 `_riOutfit` 已无引用）。剩余 `_vFocus` 被变体页/分件页共享：拆为 `_pFocus` + `_pAsset`（分件页独立焦点与资产归属），`renderInspector` 按当前页取对应焦点。
- **P7 3D 对象释放**：新增 `disposeObj()` 统一释放几何 + 逐次新建材质（`matClay`/`matHeat` 常驻材质按引用排除，避免销毁复用件），`dropDataObjects` 与 `rebuildOverlay` 改走它——修掉此前只 dispose geometry 的材质泄漏。
- **顺带修 a11y 检查器假警**：`viewer_a11y_check.py` 加 `Emulation.setFocusEmulationEnabled`。根因：headless Edge 的 `document.hasFocus()` 受 OS 前台窗口影响，别的窗口抢焦点时 skip link 的 `:focus` 不生效（实测时真时假，非应用回归；已用 HEAD 版对照确认）。
- 回归：`node --check` 通过；`viewer_contract_check.py` **12/12**；`viewer_a11y_check.py` **13/13**。

## 六、后续路线（一轮一个主问题）

1. 拆文件（P5）成本高、与契约锁行为有交互，单独立项做对照试验。
2. 其余低危项：运行时脚本 8 处裸 DOM id 收敛到 testid、`docs/152` 式计数描述改引用 contract.json。
