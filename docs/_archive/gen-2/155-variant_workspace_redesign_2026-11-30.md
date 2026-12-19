# 155 — 变体工作区重做：四版同看 / 全版矩阵 / 白模专用查看器（2026-11-30）

> 一句话：**变体工作区重做（C→A→B）**：白模专用面板（不借形变页 10 开关）、四版同看（单 renderer + scissor 四象限 + 共享相机同步转/缩）、全版矩阵（y_band 五档 × 变体，suspect 占比三色，勾选制废除）；打分=分色可视化不新增指标
> 服役：证据
> 来源：本机实跑（CDP 三截图 + 契约闸 + a11y 13/13）
> 状态：11-30

> 主问题：用户对变体页提三条质疑——① 四变体应该同时看到、同步转/缩，现状只有单张 PNG 或单版 3D；
> ② 「选入 Δ 对比」要勾选才能比两版，为什么不全部显示、按部位用颜色标识好坏；
> ③ 弹出的 3D 查看器借了形变页整套 10 开关，不像人看的。
> 本轮按 C→A→B 顺序全做，**打分按分色可视化理解，不新增指标**。

## 一、三条设计原则

1. **一页一职**：形变页只回答「绑定后哪里会撕」；白模页只回答「哪版更值得留」。
   `docs/141` F4/F6 的阶段轴不变，本轮只治页面内部职责混杂。
2. **viewer 只画不判**：绿/橙/红是 `part_peek.suspect` 占比的**展示映射**，不是新指标
   （继承 `141` 红线①、`153` 红线①）。判据仍在探针，黑盒复算不算数。
3. **单例渲染器**：不新建 canvas / WebGL 上下文；四版同看用 scissor 四象限共享一个相机
   （`app.js:1518` 单例 `WebGLRenderer` 不动）。

## 二、实现（按依赖顺序）

| 步 | 做法 | 文件 |
|---|---|---|
| **C 白模专用面板** | 不再借形变页 `#panel`。新建 `#vPanel`：摘要（变体名/件数/可疑数/顶点）+ 4 开关（网格/连通块/可疑件/线框）+ 图例；只把 `#viewport`（含 canvas）借进 `#v3dHost`。4 开关是 `t*` 的镜像，**状态单一源仍是 `t*`**（`VMIRROR`），避免两套 checkbox 打架 | `index.html` `.vpanel/#vtoggles/#vlegend`；`app.js` `borrow3DToVariant`/`setStageLayers` |
| **A 四版同看** | 每版 obj-three JSON 建一个**独立 scene**（归一化到中心原点、单位半径），单 renderer + `setViewport`/`setScissor`/`setScissorTest` 四象限各渲一次，共用一个相机 + OrbitControls → 拖/缩天然同步。变体页顶部「⊞ 四版同看」按钮切换，四角标签显示件/可疑/顶点数；切页自动退出 | `app.js` `makeQuadScene`/`toggleQuad`/`exitQuad` + 渲染循环；`index.html` `#quadBtn/#quadLabels` |
| **B 全版矩阵** | 去掉「选入 Δ 对比」勾选。所有已登记变体并排：行 = `y_band` 五档（脚/腿臀/胸腰/颈肩/头顶，同 `part_peek.band_label`），列 = 变体，格 = 该带可疑件占比：`0→绿 · <50%→橙 · ≥50%→红 · 无件/无读数→灰`。悬浮 title 给具体标记。现成 objdiff Δ 降级为折叠区（全部列出，不要求勾选）；`renderVariantAdvice` 改为对全部变体出建议 | `app.js` `MX_BANDS`/`renderVariantDiff`；`index.html` `table.mx/.mx-cell` |

**数据边界**：格颜色只读 `parts.json` 的 `suspect`（`part/part_peek.py:155-176`）与 `y_band`（`:178-184`），
字段类型见 `153` §三；跨版按部位带对齐（不是逐顶点——Tripo 各版顶点序不齐，逐顶点差是噪声，
`153` §三）。`nm_ratio` 仍未上矩阵（只在 advice 文本里出现），留下一轮。

## 三、验证（本机实跑）

- `python _rigcheck/variant/variant_redesign_check.py`（CDP + headless Edge，资产=丛雨）：
  - B：勾选框 0 个、矩阵 5 行 × 4 变体 = 20 格且有分色、建议面板在；
  - C：面板 4 开关、摘要「件 42 · 可疑 16」、形变页 `#panel` 仍在 `pane-defect`；
  - A：四象限 4 个标签（和服1–4 件/可疑/顶点逐版列出）、退出后 `quad-on` 移除；
  - `window.__vlog` 无新增错误。截图 `reports/variant_redesign_{matrix,single_panel,quad}.png`。
- 契约闸：`run._run_viewer_contract()` 0（端点对齐）；`viewer/viewer_a11y_check.py` 13/13 全绿（末轮）。
- `node --check app.js` 通过。旧验证脚本 `tools/gate/v3d_check.py` 保留（C 前的单版就地 3D 回归）。

### 追加：S1 顶部行高收紧（同日 18:44）

用户反馈「顶部占用行高过多、挤压下方内容区」。CDP 实测（窗口 858px）：改前页头 121px +
卡片网格 329px + 铭牌/工具条 ~80px → **3D 视口起点 626px**，视口高 608px 只剩 188px 可见。

**方案**：3D 打开时顶部让位，退出即还原（两个 class 作用域，其他页零影响）：
- `borrow3DToVariant()` 给 `#stageArea` 加 `head-compact`（页头压成一行：eyebrow/title/desc 同行，
  padding 24/18→10/9，title 24→18px），给 `#pane-variant` 加 `v3d-open` 并改内联 `display:flex`
  （`showPane` 的 inline block 优先级高于 class，必须同步改内联）；
- `v3d-open` 下 `#variantGrid` 改横向 flex 小条（隐藏 PNG / 「渲这版」占位，保留 3D 按钮），
  `#v3dHost` 改 `flex:1` + `min-height:clamp(340px, calc(100vh - 400px), 820px)`；
- `return3DToDefect()` 全部撤销；`showPane()` 进入变体页时按 `v3dHost.hidden` 决定 flex/block。

**实测**（同窗口）：页头 121→51px、网格 329→55px、视口起点 **626→262px**、
视口高 458px 完整可见（262+458=720 < 814 可用底）；矩阵下移到视口下方，滚动即看。
截图见 `reports/variant_redesign_quad.png`（回归脚本已按新布局刷新；该机读截图已随 `docs/219` 出库、不再在库——同轮存活件为 `reports/variant_redesign_matrix.png`、`reports/variant_redesign_single_panel.png`，可重跑 `python _rigcheck/variant/variant_redesign_check.py` 复核）。
回归：`variant/variant_redesign_check.py` `VERDICT: PASS`（B/C/A 三项全绿，`__vlog` 无错误）、
契约闸 0、`node --check` 通过。

### 追加 2：全局页头瘦身 + 砍掉冗余页动作按钮（同日 18:56）

用户反馈：顶栏已有「资产库」抽屉与 ⟳ 刷新，左栏已是 S0–S6 阶段轴，但页头仍显示
「S0 · 素材」eyebrow + 24px 大标题 + 长描述 + 每页一个 `pageAction` 大按钮（"打开资产库"
实为顶栏重复；"选择数据源/查看动作缺陷"是奇葩跳转，台账页左侧可直达）。

**方案**（两文件，不动路由与后端）：
- `index.html`：`#pageHeader` padding `24/18 → 10/9`、标题 24→17px、描述 11px 单行省略；
  `.eyebrow` 与 `#pageAction` **全局 `display:none`**（DOM/testid 保留，`_run_viewer_ai_contract`
  校验静态 testid 恰好一次，删节点会红）。`#pageAction { display:none !important }` 防内联覆盖。
- `app.js`：`PAGE_META` eyebrow 位置改 `null`、描述精简为「这页看什么」短句（不再附 `curAsset.dir`）；
  `renderPageHeader()` 不再写 eyebrow/action 文案；删掉整段 `pageAction.onclick`（其中 ledger 的
  `btnRailRefresh.click()` 与顶栏 ⟳ 重复）；上一轮变体页的 `head-compact` class 与 5 条 CSS 一并退休，
  只留 `v3d-open`（卡片横条 + 视口 flex）。

**实测**（CDP 八页逐一）：页头 121→**60px**（八页一致），`actionDisplay/eyebrowDisplay` 均 `none`，
标题/短描述正确；变体页回归 `VERDICT: PASS`、前后端契约 0、AI 操作契约 0（静态 93 + 动态 7）、
`node --check` 通过。a11y 12/13（仅既有 skip link flaky，见下）。

## 四、留档 / 未做

- **skip link 检查 flaky**（`vis: offscreen`）：曾两次失败、一轮全绿，追加布局改动后回归又复现（12/13）。
  与变体页 CSS/JS 改动无关（skip link 在 `index.html:28-30,391` 未碰），留单独一轮查。
- 矩阵格的「打分」是绿/橙/红三档展示，不是质量分公式；若要公式化评分需先改 `part/part_peek.py` 落盘新读数。
- 四版同看取前 4 个已登记变体（119 §五：多变体全保留，超过 4 个需翻页/分组，未做）。
- 服务端口：本轮新服务在 9000（`8123` 有上一轮遗留进程未动）；验证脚本用临时端口 8205/9226。
