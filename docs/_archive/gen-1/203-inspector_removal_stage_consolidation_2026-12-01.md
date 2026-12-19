# 203 · 删掉检查器 tab + 阶段进度收敛到顶栏/左栏

> 一句话：检查器 100% 复读别处读数 → 整个删除；阶段进度收敛到顶栏看+左栏导航
> 服役：证据
> 来源：本机实跑
> 状态：—

**2026-12-01 定。** 用户锐评「检查器这一页真的有用吗，检查器好像不应该叫检测器，
S1–S6 这种进度也不应该与概览混一起」。本文记录审计结论（100% 冗余）、删除范围与浏览器证据。

## 一、审计：检查器没有独有信息

按当前页切换，检查器每个分区都能在别处原样读到：

| 检查器分区 | 别处的同一份数据 |
|---|---|
| 当前资产 `S4 · 超标带限制`、指针 GLB / gate | 顶栏资产下拉 + S0–S6 步进器、概览 hero 大字 |
| 3D 读数（最坏形变/超线边/接缝/gate） | 形变页概览四个大字卡 + 概览「读数摘要」表 |
| **数据溯源**（归属/探针名/时间） | **形变页读数表 L3508–3525 更全**：数据/归属/gate/口径差/探针/顶点/连通块/接缝/快照/读数时点；台账「进门分析」也有数据源卡片 |
| 动作摘要 / 动作段 | 动作页自己的曲线与统计 |
| UV 摘要（读数文件数/最多 UV 岛） | 贴图 UV 页的热区与统计 |
| 变体/分件、当前变体 | 变体页完整表格与卡片 |
| 阶段检查（素材/变体/形变/动作/贴图 UV） | 顶栏 S0–S6 + 左栏阶段轴 + 概览路径图 |

结论：检查器是**复读机**，没有一处信息是别处读不到的；名字也名不副实——它既不检查也不判定。
用户「这一页真的有用吗」成立，两个选项里选「整个删掉」。

阶段进度原本四处共存（顶栏步进器、左栏阶段轴、概览路径图、检查器阶段列表），
删检查器后剩三处，再删概览路径图 → **只留顶栏（看进度）+ 左栏（做导航）**，职责分开。

## 二、删除范围

| 文件 | 改动 |
|---|---|
| `index.html` | 删 `.panel-tabs`（资产库/检查器两个按钮）、删 `<aside id="inspector">`（含 head/body），抽屉回归纯资产库，头部直接显示「资产库」 |
| `js/ui.js` | 删 `selectPanel()` 与 `panelTab` 状态、`renderInspector` 依赖；`openPanel/togglePanel` 去 tab 参数；`setDrawer` 的 inert / aria-expanded / 焦点交还全保留 |
| `app.js` | 删 `renderInspector()` 函数（71 行）与 9 处调用、3 个 tab/close 事件绑定；删概览「阶段进度」panel-card（含 S0–S6 路径图）；`createUi` 注入去 `renderInspector` |
| `viewer.css` | 删检查器样式块（`inspector-*` / `metric-grid` / `check-row` / `check-dot`——均只服务检查器）、`panel-tabs` 样式、`stage-road`/`road-step` 样式、死变量 `--inspector-w` |
| `contract.json` | 删 `vw-inspector` / `vw-inspector-body` 静态 testid 与 `vw-inspector` 的 a11y 属性；`vw-drawer-toggle` 描述改「纯资产库」 |

**没有迁移任何内容**：关键的数据溯源在形变页读数表已完整覆盖，无需搬动。

## 三、证据

- `node --check app.js` / `js/ui.js` 通过；`run.py doctor .` 全绿（viewer 契约 / a11y / table / layout）。
- `viewer/viewer_a11y_check.py` 运行时 17 项全通过：inert 收起、Escape 焦点交还 `btnDrawer`、aria-expanded 同步、Tab 圈在抽屉内、阶段轴方向键——删 tab 未破坏无障碍。
- 真浏览器（1600×900，芳乃 S4）：`#inspector` / `#tabInspector` / `.panel-tabs` / `.stage-road` 四个 DOM 探针全 False；
  顶栏 S0–S6 与左栏阶段轴仍在；抽屉打开后只有资产库列表；vlog 无错误、JS 异常 0。
  截图 `_rigcheck/reports/verify_no_inspector_{overview,drawer}.png`。

## 四、边界

- 数据层零改动：`asset.json`、`known_limits`、探针读数均未动，删的是 UI 复读层。
- `docs/199` 的顶栏合并与黄条修复保持不变；`docs/202` 的阶段语义归一（并行任务）保持不变。
- 本轮是 UI 结构删除，涉及契约；后续若要恢复某种侧栏，须重新登记 testid 与 a11y 属性并跑全套回归。
