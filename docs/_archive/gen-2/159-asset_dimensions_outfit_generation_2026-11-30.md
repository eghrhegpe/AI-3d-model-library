# 159 · 资产次级维度：服装 × 生成源（身份维度错配根治）

> 一句话：**资产次级维度（服装 × 生成源）**：身份三维被压扁成单 dir 的根治——主档仍 12 项，`outfits[]`/`generations[]` 从 refs 与磁盘目录名只读派生；页头两级选择器、角标按服装取图、推测图防串台、变体页按源过滤；生成源扫磁盘（model_dirs 只扫 obj 会漏纯 GLB 源）
> 服役：证据
> 来源：本机实跑（CDP 八项 PASS + 契约闸 + 变体/渲染清单回归）
> 状态：11-30

日期：2026-11-30　范围：`_rigcheck/` 独立仓 + 本文档（主仓）
前置：138（refs.outfits schema）、148（生成源命名）、152（AI 契约）、158（渲染落点单一事实源）

## 一、问题（用户观察）

> 一个模型有多个常服/和服，或多个生成源（tripo3d-p2 / 混元3d-3.1），
> 控制台的素材管理要么失效、要么串显示。

根子不是 UI，是**身份维度被压扁**：真实资产是「角色 × 服装 × 生成源」三维，
控制台身份只有 `dir` 一个键（`status_scan.scan_asset` 的 `rec["dir"]`，前端 `findAsset` 按 `a.dir === dir`）。
三维挤进单键 → 三个必现失效点：

| # | 失效 | 证据（改前） |
|---|---|---|
| 1 | 多服装封面恒显第一套 | `_art_for()` 取 `next(o.character_art for o in outfits.values())`（viewer/viewer_serve.py:212）；infrastructure/registry/status_scan.py:242 同款 |
| 2 | 推测图串进所有服装 tab | `app.js` 过滤 `!it.outfit \|\| it.outfit === active`——归属未判出的图在每套服装页重复出现 |
| 3 | 多源共用素材、无法区分 | 生成源只活在目录名；`asset.json.generation.vendor/model` 全空、`generation.variants` 从未用过；封面兜底还用 `asset_id.split('_')[0]` 模糊匹配截图（`unicorn`/`unicorn_ijn` 串图） |

## 二、裁定：三层归属，不摊平复合键

把「角色×服装×生成源」做成复合主键会让台账从 12 项炸成几十项，每个组合都成独立"资产"。
改为**主档 + 两级归属**：

| 层 | 身份 | 数据源（只读派生） | 消费 |
|---|---|---|---|
| 主档 | `dir`（角色） | status.json 既有 | 台账 12 项、顶栏选择，不变 |
| 次级 1 | `outfits[]` | `refs.outfits` 的 key；单服装存量归「默认」 | 页头服装下拉（唯一入口）、封面设计基准角标、参考图归属过滤 |
| 次级 2 | `generations[]` | 磁盘 `生成源（xxx）` 目录名 | 页头生成源下拉、变体页过滤 |

**关键坑（实测）**：`generations` 不能只用 `rec["model_dirs"]`——后者只扫 `.obj`，
纯 GLB 生成源（tripo3d-p2 带贴图、tripo3d-h3.1 高精度）会被漏掉。
实测小春/百可花/碧蓝独角兽磁盘各有 2 套源，而 model_dirs 只报 1 套。
改为直接 `iterdir()` 扫 `生成源（...）` 目录名，obj_count 用 model_dirs 现成计数按末段名匹配补全。

## 三、实现

**后端**（`infrastructure/registry/status_scan.py`）
- 新增 `_dimensions_for(d, data, rec)`，在 `scan_asset` 的 `return rec` 前挂 `rec["outfits"]` / `rec["generations"]`。
- 每项只带身份 + 现成引用（`{name, art, url, has_art}` / `{name, dir, obj_count}`），不重算探针、不写回 asset.json。
- `outfits.url` 用仓库相对原始路径（与 158 的 `renders.url` 同口径），编码交给前端统一 `encodeURI`。

**前端**（`app.js` + `index.html`）
- 页头加 `#dimPick`（`vw-dim-picker`/`vw-outfit-select`/`vw-gen-select`），选项来自派生清单；
  单项自动隐藏（12 资产里丛雨双服装、小春/百可花/独角兽双源才出现）。
- 新增 `curOutfit`/`curGen` 状态，换资产复位；服装选择**以页头全局下拉为唯一入口**。
- 设计基准角标按选中服装取该套立绘，不再固定第一套。
- 参考图推测图：多服装时无归属图不再灌进别套服装。
- **页内服装 tab 行已删**（原 `app.js` 的 `常服 · 主服装 / 和服 · 主服装` 按钮 + 尾部
  `服装层（refs.outfits，docs/138）` 灰字）：全局下拉与它本来就双向同步、功能完全等价，
  两套 UI 只是重复占位。删后参考图页 `active` 直接读 `curOutfit`（无该套则回退 `primary`），
  `_riOutfit`/`_riLastDir` 两个镜像状态变量一并移除。 Single source = `curOutfit`。
- 变体页按选中生成源过滤（`v.dir === gen.dir`）；纯 GLB 源在旧版提示"无 .obj 变体（产物是 GLB）"，
  不拿别源的件冒充；矩阵同样过滤。**2026-12-01 起 GLB 已进变体登记（`704`），该提示废弃；跨源过滤仍保留。**
- URL 新增 `outfit`/`gen` 参数（深链可复现），登记进 `contract.json`（静态 96 / URL 7）。

## 四、验证

`tools/gate/dimension_check.py`（CDP 端到端）**VERDICT: PASS**，八项断言：
多服装选择器出现且选项匹配 / 单源自动隐藏 / 切服装角标与 URL 联动 /
参考图不串台 / `?outfit=和服` 深链复现 / 台账仍 12 项 / 真实双源资产（小春）选择器与切换 /
变体页按源过滤（混元 1 件、p2 源正确提示无 .obj）/ 页内服装 tab 行已移除且参考图仍随全局选择器切换。
截图 `reports/dimension_{outfit_switch,multi_gen,variant_filtered,refimg_clean}.png`。

回归：前后端契约 0、AI 操作契约 0、`variant/variant_redesign_check.py` PASS、`tools/viewer/render_registry_check.py` PASS、
`node --check` / `py_compile` 通过。a11y 12/13，唯一失败仍是既有 skip link `offscreen` flaky（本轮未碰）。

## 五、红线与边界

- 不改 `asset.json`、不改任何探针数值口径、不新增指标；生成源维度从目录名只读派生。
- 切生成源只改**归属上下文 + 变体过滤**，不改读数/交付件（读数按资产存，不按源分）；UI 有 toast 明示。
- `outfits.url`/`renders.url` 统一不编码、前端 `encodeURI`——修掉了首次实现中 `%25` 双重编码。
- ~~纯 GLB 生成源没有 `.obj` 变体是口径事实：变体登记只认 obj（119 §五），GLB 件走交付/S6。~~ **2026-12-01 推翻：GLB 也可登记并进 3D 诊断（`704`）**；旧段保留作历史。
