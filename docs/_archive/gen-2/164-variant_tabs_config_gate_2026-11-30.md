# 164 变体页五 tab：配置驱动 + 能力门控 + 横滚保护

> 一句话：**变体页五 tab 配置驱动 + 能力门控**：四处硬编码收成 `V_TAB_SPECS` 一份（DOM/显隐/键盘/深链/门控同源）；不足 2 版禁 4模同框、原因条独立成行；窄屏横滚；顺手修切 tab 不写 URL。GLB 登记口径 2026-12-01 反转见 `704`
> 服役：证据
> 来源：本机实跑（CDP 十项 PASS + 八项回归全绿 + 窄屏/门控截图）
> 状态：11-30

日期：2026-11-30
状态：已落地，本机全回归通过

## 缘起

用户看到参照项目 `C:\Users\<user>\ysm-model-manager` 的做法（shadow 隔离 + 全局单例 CSS 穿透 + 顶部预设 tab），问变体页这五个 tab（概览 / 3D / 4模同框 / 数据表 / 分件预期）要不要塞进标题行。

只读调研结论：

- 那边的全局导航其实是**左侧** `<app-nav>`（`frontend/src/views/app-nav/nav-items.ts:24`），页内 tab 由 `renderTabs(TabSpec[])` 配置生成（`frontend/src/views/app-content/tabs-shell.ts:95`），挂在内容页顶部——和我们把 `.vtabs` 放在 `#pane-variant` 里属于同一层级，并非塞进全局壳层。
- shadow 隔离是 `attachShadow`（约 10 个组件根），`frontend/src/utils/dom/shadow-style.ts:68` 用模块级单例 `CSSStyleSheet` + `adoptedStyleSheets` 共享，但源码注释明说**规则不穿透，只有 `var()` 穿透**；真正跨边界的是全局 `frontend/css/variables.css`。
- 本工具只有一个 DOM 树、一份 `<style>`，已经在用 `var(--muted)` 等变量，等于免费拿到那边费劲做的部分；更关键的是单例 `#viewport` 要在 tab 间借位，shadow 边界会让 DOM 查找与射线拾取事件复杂化，收益为零。

**决策：tab 留在变体 pane 内，不进全局页头；不引 shadow。借它一条真正有价值的做法——配置驱动注册。**

## 做了什么

### 1. 一份声明替代四处硬编码

此前同一组 tab 拆在四处：`index.html` 的五个按钮、`app.js` 的 `V_TABS`、`setVariantTab()` 的 `on` 映射、`vtabKeys()` 的 `ids` 数组。加第六个 tab 要改四处，漏一处就出深链不同步（161/162 都栽过这类漂移）。

现在 `V_TAB_SPECS` 一项声明同时供：

- DOM 生成（`buildVariantTabs()`，幂等，不重复生成）
- 面板显影与 `stage` 判定（`setVariantTab()`）
- 方向键漫游（`vtabKeys()`）
- 深链白名单（`startTabFromUrl()`）
- 能力门控（`applyVariantTabGate()`）

`index.html` 里 `#vTabs` 只是空 `role=tablist` 容器；按钮由配置生成，`data-testid` / `role` / `aria-*` 原样保留，契约闸（活 DOM 口径）与 a11y 全通过。

### 2. 能力门控

按当前生成源的已登记 `.obj/.glb` 变体数（过滤 `registered && !broken`；2026-12-01 起 GLB 也登记，见 `704`）决定：

| 条件 | 分件预期 | 4模同框 | 原因条 |
|---|---|---|---|
| ≥2 版（如丛雨 4 版） | 可用 | 可用 | 无 |
| 1 版（如蕾娜） | 可用 | **禁用** | `仅 1 版登记，4模同框至少需 2 版` |
| 0 版源（如未跑 variant_scan 的纯 GLB 源） | **禁用** | **禁用** | 两条都显示，分件预期注明「先跑 variant_scan」 |

> **2026-12-01 口径反转（`704`）**：GLB 变体已进登记；「纯 GLB 源」不再是禁用理由，只有当前源已登记 0 版才禁用。本表其余逻辑不变，`vtabs_config_check` 的 D 用例已改为「GLB 源 4 卡启用」。

- 原因写进按钮 `title`，同时在 tablist **外**放一条常驻 `#vTabsNote`（`role=status`）。塞进 tablist 既不合 a11y，窄屏还会被横滚裁切——截图验证过这个坑。
- 深链 `?vtab=quad` 落在被禁用 tab 时自动回退概览，不留隐藏 tab 挂活上下文。
- `toggleQuad()` 渲染期临时禁用的 `finally` 恢复为门控态，不会把能力禁用抹掉。
- 方向键漫游跳过禁用按钮，不会卡在 focus 不到的 tab 上。

### 3. 横滚保护

`.vtabs` 改 `overflow-x:auto; flex-wrap:nowrap`，按钮 `flex:none; white-space:nowrap`，加细滚动条。窄屏（560px 实测）按钮单行不挤压。

## 顺手抓到的真 bug

切 tab 时 `setVariantTab()` 从不调 `syncUrl()`——此前只在 `openVariant3D()` 里写 URL，导致点概览/分件预期时快照与高亮都对了、URL 却漂在旧 `vtab=overview`。深链复现失败，现已在 `setVariantTab()` 统一写回。

## 验证

新增 `tools/gate/vtabs_config_check.py`（CDP，10 项）：配置生成/aria、4 版全可用、切 tab URL 同步、1 版门控与深链回退、纯 GLB 源双禁用、窄屏横滚、方向键跳过禁用——全 PASS，截图 `vtabs_config_full.png` / `vtabs_gate_one.png` / `vtabs_config_narrow.png`。

回归全绿：契约闸（121 testid / 18 快照字段）、第五 tab、变体重设计、就地 3D、诊断模式、无障碍、次级维度、渲染落点。

三个回归脚本（`parts_tab_check` / `variant_redesign_check` / `v3d_check`）对「视口归还点」的断言从 `pane-defect` 放宽为 `pane-defect | dViewStage`——并行会话的 163 把形变页视口挪进了 `#dViewStage`，属于那边改动引起的脚本漂移，不是本轮引入。

## 边界

- 门控依据是已登记变体数；2026-12-01 起 `.obj/.glb` 都算（`704`），不再是「只认 obj」。跨源仍严格按 `curGen` 过滤，不拿别源结果串显示。
- 没有引入 shadow DOM / adoptedStyleSheets：单页工具没有多组件复用需求，强行隔离只会给单例 canvas 借位制造障碍。
