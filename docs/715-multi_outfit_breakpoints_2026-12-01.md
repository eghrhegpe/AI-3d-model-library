# 715 · 多服饰断点矩阵与首轮修复（同角色第二套服装进门）

> 一句话：**多服饰断点矩阵与首轮修复**：同一角色第二套服装进门时，五条链（参考图/叠加、变体读数、状态/闸门、交付、绑定）各自的单服装假设逐条列清。本轮修：`overlay --outfit` 取服装基准；`refs` 登记补 `sheet` 并明确 `--ref-art` 只写顶层、第二套走 `--ref-view`；资产卡/S0 改「顶层主指针优先、outfits 兜底」（旧逻辑把旁套当主服装）；跨生成源同名件读数/Δ 加源前缀，变体页显示资产相对路径。**纠正**：服装层内 `生成源（…）` 在 `glb_gate` 仍是 `zone=source`，不计交付。交付指针/`known_limits` 分区/版本链键的落地见 `1001`
> 服役：现役
> 来源：本机实跑（`test_ledger_metrics` 全套 + 合成双源夹具）
> 状态：12-01 建

日期：2026-12-01　范围：`_rigcheck/`（`run.py` overlay / `manifest.py` refs / `status_scan.py` / `variant_scan.py` / `viewer_serve.py`）+ 本文档
前置：`138`（refs.outfits 存储 v2）、`148`（生成源命名）、`159`（服装×生成源二维）、`174`/`182`/`186`（多套服装绑定）、`713`（服装层内生成源 B 方案）

## 一、问题：多服饰不是「多一个目录」，是五条链各自假设了单服装

同一角色的第二套服装（如芳乃「私服」）进门时，磁盘上只是多了一个 `私服/` 目录，
但工具链五条链各有一个「只有一个主服装」的隐含前提：

1. **参考图/叠加**：基准立绘取哪套？`--ref-art` 写哪个槽？
2. **变体读数**：两套服装的生成源可能各出同名件（`v1.glb`），读数按文件名落盘会互相覆盖。
3. **状态/闸门**：服装层内的模型目录算「生成源」还是「交付件」？
4. **交付**：`files.blend/glb` 是单指针，第二套 deliver 会覆盖第一套。
5. **绑定**：骨架/权重能不能复用？第二套的形变读数与 `known_limits` 往哪写？

本轮把 1–3 修到可用，4–5 只把边界写清，结构决策留给用户拍板（见 §四）。

## 二、断点矩阵（2026-12-01 复核）

| # | 链 | 单服装假设 | 多服饰后果 | 状态 |
|---|---|---|---|---|
| A1 | overlay 基准 | 只读顶层 `refs.character_art` | 拿校服立绘量私服网格，IoU/对齐全错 | **本轮修**：`overlay --outfit <服装>` 取 `refs.outfits.<服装>.character_art` |
| A2 | refs 登记 | `--ref-art` 写顶层；`--ref-view` 只认固定 view 键 | 第二套服装立绘无处登记；`sheet`（三视图组合图）被拒 | **本轮修**：`--ref-art` 明确只写顶层主服装槽；第二套用 `--ref-view <服装>.character_art=REL`；`_VIEW_KEYS` 补 `sheet` |
| A3 | 资产卡 / S0 基准 | `_art_for`「优先 outfits 第一套」 | 芳乃校服在顶层、私服在 outfits → 卡片/S0 把私服当主服装 | **本轮修**：顶层主指针优先，outfits 首套仅在顶层缺失时兜底（`status_scan` 与 `viewer_serve` 同口径） |
| B1 | 变体逐件读数 | 文件名契约 `<件名>_parts.json`（只取 basename） | 两套生成源都有 `v1.glb` → 后扫覆盖先扫，变体页缺一半 | **本轮修**：跨生成源重名时加 `<源目录 slug>__` 前缀；不重名保持存量文件名 |
| B2 | 变体两两 Δ | `_diff_<A>__<B>.json` 同按 stem | 两套源各 `v1/v2` 同名 → Δ 文件互相覆盖 | **本轮修**：Δ 文件名同样在重名时带源前缀 |
| B3 | 变体页显示/白名单 | 名称=裸件名；只认相对 md 的路径 | 重名件在页面上无法区分，回传 `obj-three/render-variant` 被拒 | **本轮修**：重名件显示 `<资产相对源目录>/<件名>`；`_whitelist_obj` 同时认这种写法 |
| B4 | 同源不同子目录同名件 | 同上 | 仍会覆盖（如 `v1/x.obj` 与 `v2/x.obj` 同源） | **已修**：`duplicate_variant_scope` 分出「跨源重名」与「源内子目录重名」；源内重名读数 stem 带相对子目录（`<源 slug>__<子目录>__<件名>`），读写两端同规则（`1001` §五） |
| C1 | 生成源归属/计数 | 顶层 `生成源（…）` 一棵 | 服装层内的源漏收、同名源串计数 | **已由 `713` 覆盖**：`generations` 带 `outfit` 字段与 `<服装>·<源>` 名，前端双维过滤 |
| C2 | `glb_gate` 分区 | 按目录名判 source/delivery | 服装层内 `生成源（…）` 是否被算成交付 | **无需改**：`is_model_dir_name` 按路径段匹配，任意深度的 `生成源（…）` 都记 `zone=source`、不计判定。**此前的「会计入交付并报红」结论已纠正**；只有直接扔在服装层根的 `.glb` 才是 delivery |
| D1 | 交付指针 | `files.blend/glb` 单指针 | 第二套 `deliver` 覆盖第一套，`asset.json` 只剩最后一套 | **已落地**：`files.outfits` + `primary_outfit`（`1001`） |
| D2 | `known_limits` / `checks` | 单列表、单份形变读数 | 两套服装的超线项混写一张表，无法按服装验收 | **已落地**：每套独立 `checks/known_limits`（`1001`） |
| D3 | 版本链 | 同 stem 视为同一件的版本 | 两套服装的同名交付件被串成一条链 | **已落地**：`(服装, stem)` 归属（`1001`） |
| E1 | 绑定 | 一套骨架一套权重 | 复用权重/迁移 = 已实测死路（`186`：390/438 姿态超线、最坏 473mm）；逐壳重绑可行但第二套交付无落点 | **路线已定**：复用 Rigify 骨架 + 按壳重绑（`182`/`174`/`119`）；绑定策略本身仍是空槽 |

## 三、本轮落地

### 代码

| 文件 | 改动 |
|---|---|
| `run.py` | `_overlay_ref(ad, refs, explicit="", outfit="")` 增加服装分支；`overlay --outfit` 只在单资产/单件模式可用（`--check`/`--all` 直接拒绝）；显式 `--glb` + `--outfit` 也取服装基准；`refs.outfits.<服装>.character_art` 未登记时给明确报错 |
| `manifest.py` | `_VIEW_KEYS` 补 `sheet`；帮助文本明确 `--ref-art` 只写顶层主服装槽、第二套走 `--ref-view <服装>.character_art=REL` |
| `status_scan.py` | S0 设计基准立绘改为「顶层主指针优先、outfits 兜底」 |
| `viewer_serve.py` | `_art_for` 同口径修正；`_partmap` 重名件读数用带源前缀的 stem、显示名用资产相对路径；`_whitelist_obj` 认装饰名；part_color PNG 在跨源重名时跳过（`meta.in` 只有裸文件名，宁缺勿错） |
| `rigcheck_util.py` | 新增共享函数 `duplicate_variant_stems(rec)` / `variant_readout_stem(md_dir, rel, duplicate)`，读写两侧共用一套命名规则 |
| `variant_scan.py` | 逐件读数与 Δ 文件名按共享规则生成；只在跨源重名时加前缀，存量文件名不变 |

### 回归测试（`python _rigcheck\tests\test_ledger_metrics.py -v`）

- `RefMetadataSurgical`：`--ref-view` 一次登记 `tpose` + `sheet`，且不动 `files/bind/geometry/rig/checks`。
- `OverlayOutfitRef`：服装基准解析、顶层回退、未登记服装返回空、显式 `--ref` 永远优先。
- `VariantReadoutNaming`：重名 stem 判定与前缀命名；真跑 `scan_asset` 验证两套源各两版 → 四份 parts + 两份 Δ，互不覆盖。
- `ArtPrecedence`：顶层主服装指针赢过 outfits 里的旁套（`status_scan` 与 `viewer_serve` 双实现）。

### 用法

```powershell
# 第二套服装的叠加：取 outfits.私服.character_art，不碰顶层校服指针
python _rigcheck\run.py overlay --asset 千恋万花-朝武芳乃 --outfit 私服 --glb 私服\绑定成品\x.glb

# 第二套服装的立绘登记（metadata-only，不洗交付段）
python _rigcheck\manifest.py --asset 千恋万花-朝武芳乃 --out "千恋万花-朝武芳乃\asset.json" `
  --ref-view "私服.character_art=私服\参考图\原始立绘\x.png" `
  --ref-view "私服.sheet=私服\参考图\views\三视图.png"
```

> ⚠️ **别写成 `私服.views.sheet`**（本节 12-02 修正前正是这错样子）——views 是 asset.json 里的内部段名，
> 不该进参数；manifest 的 `rsplit('.',1)` 会把 `私服.views` 整个当服装名，静默写出 `refs.outfits["私服.views"]`
> 伪服装键（丛雨校服/居家服中招）。2026-12-02 manifest 已加守卫：服装名含点直接报错并提示正确写法。

## 四、待决策（结构层，本轮不动）

1. **交付归属**：第二套服装的 `.blend/.glb` 怎么进 `asset.json`？
   - 备选一：`files.outfits.<服装>.{blend,glb}` —— 保持「一个角色一份 asset.json」，但要改 `deliver`/`manifest`/`status`/`glb_gate`/冻结指纹/版本链全链，面大。
   - 备选二：每套服装独立 `asset.json` —— 工具面小，但角色身份/骨架/`known_limits` 被拆散，且 `status_scan` 目前只把顶层目录当资产。
   - **建议分两步**：先把私服绑骨与形变读数跑通（产物放 `私服\绑定成品\`，事实写 `说明.md`），
     再按「一份 asset.json + `files.outfits` 子块」落地；在绑定路线未证明前不动交付 schema。
2. **`known_limits` / `checks` 分区**：每套服装一份 `deform_probe`，顶层只留主服装；`status` 取各套最坏值，避免混表。
3. **版本链键**：交付件版本链应改为 `(服装, stem)`，否则两套同名件被串成一版链。
4. **同源同名件**（B4）：要么在 `genintake` 入口强制件名唯一，要么把生成件相对子目录纳入 readout stem；后者会改存量文件名契约，需单轮迁移。

## 五、证据与纠错

- 本轮所有改动均在本机实跑：`test_ledger_metrics.py` 全套通过；`variant_scan` 合成夹具实跑（两源各两版）落盘 4 parts + 2 diffs。
- **纠正**：早前分析认为「服装层内生成源 GLB 会被 `glb_gate` 当成交付件报红」——错。
  `glb_gate` 用 `status_scan.is_model_dir_name` 按路径段判定，`生成源（…）` 在任意深度都是 `zone=source`、`counted=False`。
  真正会变成 delivery 的只有直接放在服装层根、且不在 `生成源（…）` 子树里的 `.glb`。
- 绑定路线证据仍以 `186`（权重复用/迁移死路）与 `182`/`174`（复用骨架 + 逐壳重绑）为准，本轮未重跑绑定。
- **后续事故**：本轮未覆盖「推测层服装归属」——主服装在顶层、`refs.outfits` 只登记旁套时，
  校服整套参考图会以 `outfit=None` 漏进旁套 tab。根因与修法见 `716`。
