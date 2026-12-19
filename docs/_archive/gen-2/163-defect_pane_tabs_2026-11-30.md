# 163 — 形变页三 tab：概览先落地 + 数据源限域（2026-11-30）

> 一句话：**形变页三 tab（概览 / 3D 定位 / 读数表）**：概览先落地（四卡 + 姿态排行点行进 3D 并聚焦）、数据源按「本资产/其他资产/不可渲染」分组、读数归属提示条三 tab 共用；顺手修 `p.bones[0].bone` 恒 undefined 与 `focusWorst` 0.55×radius 怼脸
> 服役：证据
> 来源：本机实跑（CDP 三 tab 截图 + 契约 12/12 + a11y 13/13）
> 状态：11-30

> 主问题：用户对形变页提两条——① 「缺陷定位我看不懂怎么操作」；② 「变体页好歹有个『丛雨-和服4 ⚠12』让你限定选当前资产的产物、tab 按钮切换各主题，形变页无 tab 全显示一大堆」。
> 用户拍板：**概览先落地，①②一起做**（③操作引导随 3D tab 一起实现）。

## 一、病因（不是审美问题，是主路径没露出来）

| # | 病症 | 证据（改前实测） |
|---|---|---|
| 1 | **不限域**：读数源下拉平铺全库 20 份，其中 14 份是 overlay/intake/misc（选了无网格），本资产只有 2 份 | `/api/datasources`：defect 6 份跨 4 个资产混排 + 不可渲染 14 份；`renderSources()` 无分组 |
| 2 | **不分层**：282px 左栏一条滚到底——12 行读数表 + 9 个图层开关 + 图例 + 13 条姿态 + 逐边表 | `index.html` 原 `#panel` 单容器；同尺寸的变体页有 5 个 `.vtabs` |
| 3 | **主操作路径没写**：代码有「点姿态 → `focusWorst` 相机对准最坏边 → 变形形态跟随」，页面只写「点击超线边查看骨归因」——而点 1px 细线几乎不可能命中 | `selectPose()` 与原视口提示；`tPosed` 默认未勾，读数 `0 姿态快照` 时勾了也无用 |
| 4 | **不知道在看谁的数字**：跨资产/非指针件读数只在下拉项后缀一个小徽章 | 丛雨指针件是 `congyu_sym_animated.glb`，现有形变读数是 `congyu_textured.glb` → 一直是「非指针件」 |

## 二、改法

**结构**（`index.html`）：`.defect-pane` 改纵向 flex，内分三 view，tab 栏右侧常驻数据源。

```
[概览][3D 定位][读数表]        [读数源 ▼ · 指针件精确/非指针件]
┌ 读数归属提示条（三 tab 共用，精确匹配时隐藏） ┐
├ 概览：4 张结论卡 + 三步指引 + 姿态排行表（点行进 3D 并聚焦）
├ 3D 定位：姿态列表 | 单例视口（左下常驻「当前姿态/mm/×gate/主骨」）
└ 读数表：#stats 两栏 + 逐边表 + 色阶图例
```

**行为**（`app.js`）：

1. `setDefectTab(tab)`：三 view 的 hidden、aria-selected、roving tabindex；左右方向键漫游（与变体页 tablist 同口径）。初始化早期 `_dReady=false` 时只切壳——`showPane` 会在数据层就绪前被深链恢复调用，早渲染会撞 `gateAsset/seamWorst` 的 TDZ（160 P1 同类）。
2. 首次进 3D tab 自动 `selectPose(最坏)`：一进来就是「病灶居中」而不是 T-pose 等用户顿悟。`_d3dAutoFocused` 在 `applyData` 重置，换读数/换资产后重新对准。
3. `renderSources()` 分三组 `<optgroup>`：本资产 / 其他资产（参照，勿据此判读）/ 不可渲染（体检·轮廓对照）。**只分组不过滤**，跨资产对照与深链调试仍可选。
4. 概览 = 4 张结论卡（最坏形变 · 超线边 · 接缝最坏 · gate）+ 三步指引 + 姿态排行表（排序副本，`data-pose-index` 保留原始下标，不改 `D.poses` 顺序）。
5. `#dWarn` 归属提示条：精确匹配隐藏；`older` 黄条写明「本读数来自 X，不是指针件 Y」；无读数红条给补跑入口。三 tab 共用——读数表页也能看到自己在读哪一版。

**顺手修的两处**：

- **`p.bones[0].bone` 恒 undefined**：探针导出的 `bones` 是**字符串数组**（`["DEF-spine", …]`），旧写法一直渲染「主骨 undefined」（姿态列表小字、inspector 同病）。改为 `p.bones[0]`。
- **`focusWorst` 距离 0.55×radius 会怼脸**：自动聚焦后只剩头肩、病灶反而出画。改 1.75×radius（与 `frameCamera` 全身取景同量级），目标点取「模型中心 ↔ 病灶中点」0.55 混合，避免模型偏出画面右侧。

## 三、验证（本机实跑）

- `node --check app.js` 通过；`run.py` AI 契约闸**当前 6 条红，全部来自 164 并行改动**（5 个变体 tab 的 testid 已改为数组生成、`${s.testid}` 尚未登记进 contract.json），非本轮引入；静态清单 121 项在活 DOM 里缺 0（`viewer_contract_check` 第 1 项），形变页 12 个 testid 全部静态可查。
- 契约口径：静态 121 · 动态 10 · URL 参数 9 · `__V` 8 成员 / 18 快照字段。
- `viewer/viewer_contract_check.py` 12/12；`viewer/viewer_a11y_check.py` 13/13。
- CDP 走查（丛雨，`_rigcheck/.work/`）：概览四卡 + 13 行排行、点行进 3D 后 `poseBar` 与左栏选中态同步、读数表 400 行逐边表；`window.__vlog` 无错误。
- 形变 tablist 键盘实测（`window.__dTabAudit` = `[]`，声明与 DOM 零漂移）：读数表 → `ArrowRight`（回卷概览）→ `End`（读数表）→ `Home`（概览）→ `ArrowLeft`（回卷读数表），每步焦点 / `aria-selected` / 唯一 `tabIndex=0` / 可见 `tabpanel` 四者同指一个 tab，且均只走一格（脚本先来回切两轮概览再测，确认多次重绘后仍只走一格——旧写法会按次数翻倍）。

## 四、tab 声明收敛（只取数组驱动的一半）

164 给变体页做了 `V_TAB_SPECS` → 数组生成 DOM。形变页**没跟这一步**：三个 tab 恒定可用、不门控，生成 DOM 的收益只是少写三行 `<button>`，代价是 testid 从静态变动态（契约要搬段、doctor 的静态闸就查不到它了——164 当前那三条红正是这步没补完）。所以只把**逻辑**收敛成一份声明：

```js
const D_TAB_SPECS = [ { key, id, testid, panel, label }, … ];
```

- `setDefectTab()` 里 `on` / `views` 两张键映射表删掉，直接遍历声明切显隐 + roving tabindex。
- 点击接线 + `←→/Home/End` 漫游合成 `wireDefectTabs()`，顶层只跑一次。原先这段嵌在 `renderDefectOverview` 里，而该函数**每次回到概览都会重绘** → `addEventListener` 累积，方向键按一下走 N 格（N = 回过几次概览）。这是本轮查出来的真泄漏，不是防御性重构。
- 静态 DOM 没法靠「生成」保证一致，补 `auditDefectTabs()` 对账：缺按钮 / testid 不符 / `aria-controls` 指错容器 / 容器缺 `role=tabpanel` / DOM 里多出未登记按钮，任一项只 `console.warn` 不阻断，结果挂 `window.__dTabAudit` 供走查脚本直读。
- 删掉 `D_TABS`（纯 key 数组）——声明化之后无人引用。

## 五、跟着改闸：允许「生成式静态 testid」

164 把变体页 5 个 tab 的 DOM 改成由 `V_TAB_SPECS` 生成后，`doctor` 红 6 条：5 个 testid 在 index.html 出现 0 次 + `${s.testid}` 未登记。红得不对——契约要保的是「脚本照 `[data-testid=vw-quad-btn]` 取元素时，活 DOM 里一定有」，而不是「这个字符串必须写死在 html 里」。所以改闸而不是改数据：

- `run.py` 静态判定加一条出口：index.html 里 0 次时，允许在 app.js 的 spec 数组里以 `testid: 'vw-x'` 字面量声明**恰好一次**（重复声明照样红）；命中则打印「生成式静态 testid（其中 N 个…）」。
- 漂移判定豁免 `${...}` 模板占位符：`data-testid="${s.testid}"` 不是具体 testid，具体值由 spec 数组的字面量逐个登记。
- 强度不靠这条兜：运行时 `viewer/viewer_contract_check.py` 本就按 `static` 清单逐个查活 DOM（121 项缺 0），生成式的一并验，比数字面量更硬。

**负向测试**（临时副本，验闸没被放水）：改 spec 里的 testid 名 → 红「出现 0 次、spec 声明 0 次」；同一 testid 在 spec 里写两遍 → 红「声明了 2 次」；删掉变体页 quad 的 spec 条目 → 红；页面塞一个未登记 testid → 漂移红。

**顺手补运行时第 13 项**：形变页 tab 是静态 DOM，spec 与按钮的一致性没法靠生成保证，`viewer/viewer_contract_check.py` 新增「形变页 tab 声明与 DOM 一致（`__dTabAudit`）」。负向测试：把 `dTabTable` 的 `aria-controls` 改成 `dViewTableTYPO` → 该项红 `#dTabTable aria-controls=dViewTableTYPO，声明是 dViewTable`，且只有该项红（testid 未变，静态项不受影响），改回即绿。

## 六、留档 / 未做

- **`?dtab=` 深链未加**：tab 状态只在内存，刷新回概览。若要脚本直达 3D 定位，再登记 URL 参数（契约需同步 `url_params`）。
- **`viewer/viewer_a11y_check.py` 只验变体页 tablist**：形变 tablist 的 ←→/Home/End 仍是手动 CDP 验证，未进脚本；下一轮可把两处 tablist 检查抽成同一函数（`auditDefectTabs()` 已给出可复用的对账口径）。
- **概览不自动开 Blender**：无读数时只给补跑入口，不触发渲染（155 D5 上荧幕原则）。
