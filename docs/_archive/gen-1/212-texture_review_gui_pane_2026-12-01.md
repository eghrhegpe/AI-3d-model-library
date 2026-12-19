# 212 · 贴图审核 GUI 面板落地（2026-12-01）

> 一句话：**贴图审核 GUI 面板落地**：`glb/glb_texture_peek.py`+`run.py texture`（第一刀）+ 照UV页抄的贴图页（第二刀，两问：槽位/成本）。7文件落点表 + 三条踩坑（生成式静态testid登记错段/deferred漏加/8123旧后端404）全命中210预警清单。真浏览器实测 contract 17项/a11y 全绿，小春页227 testid、点行切换 data-i=1。纯目检项（利用率/接缝/去光照/四视图）仍走 S3.5人工，不自动化
> 服役：证据
> 来源：本机实跑（doctor全绿 + 8125真浏览器）
> 状态：12-01 建

> 缘起：`docs/210` 盘点了贴图审核的判据×脚本缺口，定「先做 `glb/glb_texture_peek.py` + `run.py texture`」为第一刀。
> 本篇记第一刀之后的第二刀——**把贴图审核接进控制台 GUI**，让 PBR 槽位/外链闭合/尺寸这些此前
> 「纯手填」的项变成页面上可点选、可寻址的读数。判据与落点清单见 `210`，本文只记落地与踩坑。

## 一、第一刀（命令行读数，已落地）

`glb/glb_texture_peek.py` + `run.py texture`（工具仓 `bdebd8a`），三件实测印证 `docs/192`§一：
芳乃智能UV = `NO_IMAGE`、小春/芳乃 2Kpbr = baseColor+metalRough 齐但 normal/emissive/occlusion 全缺 → `OK`。
「进 GLB 只剩 3 张」从此是页面上的一行读数，不再靠人眼记。

顺手修：`run.py layout` 把 `S3.5检查.json`（`docs/204` 桥接检查数据件）误判成中间件 → 加同款豁免
（`局部重绘候选.json` 口径），`docs/204` 引入的红由本轮清掉（工具仓 `1357524`）。

## 二、第二刀（GUI 面板，本篇主体）

整页照 UV 页抄（`210`§五 的最省路径）。落点与改动：

| 文件 | 改什么 |
|---|---|
| `js/configs.js` | `STAGE_MIN.texture=3.5` / `STAGE_CMD.texture` / `PANESET` 插 `texture`（uv 后）/ `PAGE_META.texture`；新增 `TEX_Q`（两问：①槽位 ②成本）+ `TEX_DISPOSE` + `TEX_CODE_CLASS` |
| `index.html` | rail 加「贴图材质」按钮 `vw-tab-texture`；`pane-texture` 容器（`texAsset` stamp + `texBody`） |
| `app.js` | `TABFN.texture` + `renderTexturePane()`（缓存→空态→选读数→innerHTML→绑事件）；`applyGating` 加 `texture_reports===0` 置灰分支；`TEX_REV_EXPECT='2026-12-01a'` + `_texSel/_texManual` 状态 |
| `viewer/viewer_serve.py` | `_texreports(adir)`（照 `_uvreports`）+ `do_GET` 加 `if p == "/api/texture":` |
| `infrastructure/registry/status_scan.py` | `rec["texture_reports"]` 计数（读 `reports/texture/<资产>/*.json`），供门禁 |
| `viewer.css` | `.tex-mat` / `.tex-slot`（槽位 chip，on=绿/off=灰）——其余复用 `.uv-q/.uv-verdict/.uv-chip/.uv-tbl` |
| `contract.json` | static 加 `vw-pane-texture/vw-tab-texture/vw-tex-body/vw-tex-asset/vw-tex-q-slots/vw-tex-q-cost`；dynamic 加 `vw-tex-verdict/vw-tex-table/vw-tex-row`；`url_params.tab` 枚举加 `texture` |

## 三、踩坑（全在 `210`§五 预警的清单里，逐条命中）

1. **生成式静态 testid 登记错段**：`vw-tex-q-slots/cost` 由 `TEX_Q` spec 数组生成
   （`data-testid="${q.testid}"`），我起初登记进 `dynamic` → `viewer_ai_contract` 红
   「app.js 里没有生成点」。正确是登记进 `static`（同 `vw-uv-q-*`）——「生成式静态」：
   字面量在 configs.js spec 里恰好一次，运行时由 JS 注入。
2. **`viewer/viewer_contract_check.py` 的 `deferred` 漏加**：贴图两问块进页才渲染，静态清单在
   defect 页查不到 → 必须加进 `deferred` 集合，并照 UV 段补一段 `?tab=texture` 导航校验。
   漏了就是「DOM 缺 2」假红。
3. **环境教训复现（`195`§六）**：8123 上跑的是旧后端，`/api/texture` 返 404。
   新起 8125 立刻通。排查顺序：先看 `/api/status` 的 `viewer.sha`，再怀疑前端。
   另：`curl` 探中文 URL 会因编码假象返 0 份——用 Python `urllib` 探才准。

## 四、验证

- `run.py doctor` 全绿（`viewer_js_syntax` / `viewer_ai_contract` / `viewer_a11y_contract`）。
- `viewer/viewer_contract_check.py --asset 千恋万花-鞍马小春 --serve-port 8125`：**17 项全绿**——
  贴图页两问块与对照表在活 DOM（227 个 testid）、点行切换两问块 `data-i=1`。
- `viewer/viewer_a11y_check.py`：全绿。
- 数据链：小春 `texture_reports=2`（灰模 sym = `NO_IMAGE`、PBR 件 = `OK`），
  页面按指针 GLB 同名优先选件，指针件无贴图时自动退到带读数件并披露。

## 五、边界与余项

- 本页只自动化「GLB 字节里就有」的项（PBR 槽位 / 外链闭合 / 尺寸 / 2的幂 / 材质数）。
  纯目检项（**UV 利用率 / 接缝可见性 / 去光照开关 / 四视图复核**）不做自动化，仍走
  `S3.5检查.json` 人工勾选（`docs/204`）——机器判不了，硬做就是 `602` 那批检查脚本的翻版。
- 读数目前手动出（`run.py texture x.glb --json`）。要像 UV 那样进门自动登记，需在
  `variant/variant_scan.py` / `genintake` 链里挂 `glb_texture_peek`——留下一轮，本页先支持手动出读数后刷新。
- 置灰判据认 `texture_reports===0`，缺字段（旧 status.json）不锁（同 UV 页 `195` 口径）。
- 散图孤儿清点（资产区 426 WEBP + 11 BMP，`image_size` 解不了）未做——独立于 GLB 交付件审核，
  属资产区素材治理，另开一轮。
