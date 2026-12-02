# 716 · 参考图页「串素材」事故：主服装未登记进 outfits 时，推测图漏进旁套 tab

> 一句话：**参考图页串素材事故**：主服装在顶层、`refs.outfits` 只登记旁套时，推测图归属只认注册表 → 校服整套图 `outfit=None`；前端按 `outfits.length>1` 判多服装 → 单旁套视图把校服图漏进私服 tab。修：`implicit_main_outfit` 把主服装补成隐式 tab（`_refimgs`/`status_scan` 双端），推测图归属改为「注册过 or 含 `参考图/` 的服装目录」，前端防串台判据改 `has_outfits`。真实资产实跑 `UNOWNED=[]`
> 服役：现役
> 来源：本机实跑（合成夹具 + 芳乃实件 `_refimgs`/`scan_asset`）
> 状态：12-01 建

日期：2026-12-01　范围：`_rigcheck/`（`viewer_serve._refimgs` / `status_scan._dimensions_for` / `defect_viewer/app.js`）+ 本文档
前置：`138`（refs.outfits 存储 v2）、`159`（服装×生成源二维）、`715`（多服饰断点矩阵）

## 一、现场

芳乃多服饰资产：`refs.character_art` 指 `校服/参考图/原始立绘/...`（主服装在顶层），
`refs.outfits` 只登记了 `私服`。打开参考图页、当前服装为「私服」时：

- 私服 tab 的「原始立绘」列同时出现私服立绘（权威）和**校服立绘**（带「晋升」按钮）；
- 「上面」列同时出现私服 front 和**校服的立绘姿势图**；
- 「左侧」列只剩校服侧视图；「右侧」列是私服 right。

即：**校服整套参考图以「推测层」身份串进了私服 tab**。

## 二、根因链（三处叠加，缺一不现形）

1. **主服装不在 `refs.outfits` 里**：顶层 `character_art` 是主服装指针（docs/138 §五），
   但主服装目录（校服）没有登记成 outfits 条目，这是合法形状。
2. **推测层归属只认注册表**：`_refimgs` 给推测图打 `outfit` 时判据是
   `_tail[0] in outfits`（outfits = `refs.outfits` 键）。校服不在注册表 → 整套校服图
   `outfit=None`。
3. **前端只在「多 tab」时隐藏无归属图**：`app.js` 旧规则 `multi = outfits.length > 1`。
   `refs.outfits` 只有私服一套 → `multi=false` → 所有 `outfit=None` 的推测图都被当成
   「单服装通用图」显示在当前 tab。

同时 `status_scan._dimensions_for` 也只从 `refs.outfits` 派生服装列表 → 页头全局服装选择器
里只有私服，**没有入口切到校服**，所以校服的图只能以「串台猜测」的形式被看见。

> 为什么上一轮修完才现形：`715` 修的是 overlay 基准、主图优先级、跨源读数命名；
> 这条是**推测层归属**分支，只有在「`refs.outfits` 非空 + 主服装在顶层」同时成立时才触发。
> 单服装存量 `outfits` 为空，永远走「默认」分支，不会暴露。

## 三、修复

| 层 | 改动 |
|---|---|
| `rigcheck_util.py` | 新增 `implicit_main_outfit(refs, asset_dir)`：从顶层 `character_art` 首段取主服装目录名；只认资产下真实存在的目录，且排除 `参考图`/`原始立绘`/`views` 等槽位名 |
| `viewer_serve._refimgs` | 主服装补成**隐式服装 tab**（插在 auth 最前，复用 `top` 槽位）；`primary` 改指主服装；推测图归属改为「注册过的服装 **或** 任何含 `参考图/` 子目录的服装层」，未登记服装（如和服）也不再是 `outfit=None`；stale 去重（主服装进 auth 后 top 与 auth 同源） |
| `status_scan._dimensions_for` | 多服装模式下把顶层主服装补进 `outfits[]`（排第一），页头选择器才有「校服」入口 |
| `defect_viewer/app.js` | 防串台判据从 `outfits.length > 1` 改为 `!!g.has_outfits`：只要进入多服装模式，无归属推测图一律不显示（归属由后端保证） |

前端无需新 tab 组件：服装选择仍是页头全局选择器（docs/159），本次只是把主服装补进它的数据源。

## 四、验证

- 新增回归 `test_ledger_metrics.RefImgOutfitCrosstalk`：
  合成「校服在顶层 + 私服在 outfits + 和服未登记」夹具，断言
  `auth={校服,私服}`、`primary=校服`、所有推测图（含未登记服装）都有 `outfit`、
  `status_scan` 的 outfits 列表为 `[校服,私服]`。
- 真实资产实跑 `viewer_serve._refimgs("千恋万花-朝武芳乃")`：
  `auth=['校服','私服']`、`primary=校服`、推测图 `UNOWNED=[]`（校服图归校服、私服图归私服、
  残留 `居家服/` 目录归居家服但无 tab → 不会漏进任何 tab）。
- `status_scan.scan_asset` 实跑：`outfits=[('校服',True),('私服',True)]`，
  `generations` 的 outfit 归属不变。

## 五、防呆边界

- **未登记服装目录的图**：现在会带 `outfit=<目录名>`，但因为没有 tab，界面不显示——这是
  「宁缺勿串」：要看见就先把它登记成 `refs.outfits` 条目（或点「晋升」补槽）。
- **无归属的根级杂图**：多服装模式下同样不显示；要显示必须落进某个服装层。
- **顶层直接指 `参考图/...` 的单服装存量**：`implicit_main_outfit` 返回空，行为不变。
- **补记（2026-12-01 晚）**：用户确认 `居家服/` **不是旧命名残留，而是真正的第三套服饰**。
  已用 `manifest.py --ref-view` 登记 `refs.outfits.居家服`（`character_art` + `front/right/back/tpose/sheet`）；
  同时把 `校服` 也补登为完整套（`character_art` + `front/right/back/sheet`；校服没有独立 tpose 单图，
  该槽保留缺失，不拿 front 重复充数）。实跑 `/api/refimgs` 得 `auth=['校服','私服','居家服']`、
  `UNOWNED=[]`。因此原先「残留目录不显示」只是**登记前**的临时状态，不是最终处置。
