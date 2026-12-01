# 197 · 顶栏常驻服装：别让用户猜自己在看哪套衣服

**2026-12-01 定。** 用户实测反馈：「居家服」「校服」不知道什么时候就不能从标题行右侧或顶栏选了，
看芳乃的资产时根本不知道是哪个服饰。本文记录根因、修复与浏览器实测证据。

## 一、根因：入口存在，但存在感几乎为零

`docs/159` 定的「页头全局选择器是唯一服装入口」在实现上有两个致命弱化：

1. **顶栏根本没有服饰信息** — `index.html` 顶栏只有「当前资产」下拉、状态徽标和阶段码，
   资产名（如「千恋万花-朝武芳乃」）不含服装层。用户看顶栏只能知道角色，不知道服饰。
2. **标题行入口又小又被隐藏** — `app.js` 原 `renderDimPicker()` 里 `ow.hidden = outfits.length < 2`，
   单套服装直接消失；`viewer.css` 原 `#dimPick .dim` 是 10px 灰字，藏在页面标题行最右侧。
   朝武芳乃实测 `status.json` 有 3 套服装（校服/私服/居家服），代码判定本应显示，
   但 10px 小字 + 深灰配色在截图里基本看不见——等价于不存在。

这不是「数据假」，是**信息在 DOM 里，就是不往人眼前送**（与 `docs/160/196` 锐评同源）。

## 二、修复：顶栏常驻 + 双入口同源

| 文件 | 改动 |
|---|---|
| `_rigcheck/defect_viewer/index.html` | `assetStatus` 后新增 `<label id="topOutfitWrap">` + `<select id="topOutfitSel">`，顶栏常驻服装徽标 |
| `_rigcheck/defect_viewer/viewer.css` | 顶栏徽标青色高对比样式；标题行 `#dimPick` 从 10px 灰字提到 12px 青色粗体 |
| `_rigcheck/defect_viewer/app.js` | `renderDimPicker()` 同步填充两个 select；新增 `setOutfit(name)` 统一切换路径；`bindDimPicker()` 给两个 select 绑同一 handler |

关键决策：

- **单套服装也不隐藏顶栏徽标**（与 `docs/159` 的「单项自动隐藏」不同）。隐藏会让用户更困惑：
  「我的衣服去哪了？」单套时 select 置 `disabled` 但仍显示服装名，并给出 title 说明。
- **两个入口共用 `setOutfit()`**，不会互相打架；切换只改归属上下文 `curOutfit` 与可见生成源回退，
  不改 `dir`、不改几何读数，不写任何台账。
- **切服装给 toast 明示**「几何读数不变，仅归属上下文切换」——避免用户误以为模型变了。

## 三、实测证据（浏览器，2026-12-01）

起点：`?asset=千恋万花-朝武芳乃&tab=variant&outfit=私服&vtab=overview`。

- 顶栏出现青色高对比「服装 私服 ⌄」，标题行同位置也放大到 12px 青色粗体。
- 在顶栏切到「校服」后，三处同步且无刷新：
  - 顶栏徽标 → 校服；标题行下拉 → 校服；
  - 标题行「生成源」出现并自动回退到 `校服·tripo3d-p2`（私服只有 1 源时该选择器隐藏，符合 `docs/159`）；
  - URL 同步 `outfit=校服&gen=校服·tripo3d-p2`，深链可复现。
- `node --check _rigcheck/defect_viewer/app.js` 通过；静态服务已加载新代码。

## 四、边界与后续

- 顶栏徽标只展示/切换归属，不替代资产库抽屉里换资产；换资产仍走 `setAsset()` → `renderPageHeader()` → `renderDimPicker()`，徽标随之更新。
- 窄屏（≤920px）未单独适配顶栏溢出；桌面 1400px 实测无挤压。
- 同属「信息不往人眼前送」的高危项仍挂着：灰按钮只塞 `dataset.tip`、长任务不能取消、空态靠背命令（见 `docs/196` 销账队列）。
