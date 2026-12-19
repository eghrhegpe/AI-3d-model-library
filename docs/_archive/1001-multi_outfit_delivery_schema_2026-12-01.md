# 1001 · 多服饰交付 schema：单 `asset.json` + `files.outfits`

> 摘要：多服饰交付 schema：单 `asset.json` + `files.outfits.<服装>`；顶层 `files` 保留兼容主指针 + `primary_outfit`，每套独立 `checks/known_limits`，状态取最坏。
> 服役：证据
> 来源：本机实跑（58 项台账测试 + deliver 崩溃契约 + status 全树）
> 状态：12-01 建

日期：2026-12-01　范围：`_rigcheck/tools/asset/manifest.py` / `run.py` / `infrastructure/registry/status_scan.py` / `normalize/normalize_asset_paths.py` + 本文档
前置：`715` §四（D1–D3 待决策）、`716`（参考图串台修复）

## 一、定案

同一角色的第二套/第三套服装**不拆 asset.json**，仍由角色根目录一份 `asset.json` 管身份、
骨架、refs 与交付；交付事实按服装分区：

- 顶层 `files.blend/glb` 保留为**兼容主指针**（旧读取链、`brief`/`docgen`/`flowcheck` 不改也能跑）；
- `files.primary_outfit` 声明顶层指针属于哪套服装；
- `files.outfits.<服装>` 存旁套的完整交付块：`blend/glb/mb/指纹 + bind/status/generated + checks/known_limits/geometry/rig/reasons`；
- **阶段指针按服装层**（2026-12-02 补，判据出处 `docs/1005 §七之二`）：`files.stage` = 主服装当前 S 几，
  `files.outfits.<服装>.stage` = 该套自己的 S 几。`说明.md` 的阶段指针段降级为**人读入口**，
  与台账不一致时 `status` 报 `STAGE_LEDGER_CONFLICT`，台账没写时报 `STAGE_LEDGER_MISSING`；
- 顶层 `checks`/`known_limits` 只属于主服装；全资产 `status` 取各服装最坏值（`BLOCKED > PASS_WITH_LIMITS > PASS`）。

服装名与 `refs.outfits.<服装>` 共用一套名字；登记立绘走 `--ref-view`，交付走 `deliver --outfit`，两轴不混。

## 二、schema

```json
"files": {
  "blend": "rigcheck-dist/<资产>/私服/绑定工作区（<生成线>）/<文件名>.blend",
  "glb": "rigcheck-dist/<资产>/私服/绑定工作区（<生成线>）/<文件名>.glb",
  "blend_mb": 2.9, "glb_mb": 4.4,
  "blend_sha": "...", "glb_sha": "...", "sha_src": "freeze",
  "primary_outfit": "私服",
  "stage": "S4",
  "outfits": {
    "校服": {
      "blend": "rigcheck-dist/<资产>/校服/绑定工作区（<生成线>）/<文件名>.blend",
      "glb": "rigcheck-dist/<资产>/校服/绑定工作区（<生成线>）/<文件名>.glb",
      "blend_mb": 2.8, "glb_mb": 4.1,
      "blend_sha": "...", "glb_sha": "...", "sha_src": "freeze",
      "bind": "ok", "status": "PASS_WITH_LIMITS",
      "stage": "S4",
      "generated": "2026-12-01T...",
      "checks": {"glb_gate": {}, "deform_probe": {}, "deform_pose": {}, "anim_probe": {}},
      "known_limits": ["该套自己的超线项"],
      "geometry": {}, "rig": {}, "reasons": []
    }
  }
}
```

**顶层 `files` 与子块同形**，因此 `files_sha`、`--stamp-sha`、新鲜度判据只写一套逻辑；
`files.outfits` 不是 refs，不放 `character_art`（那仍在 `refs.outfits`）。

## 三、写入口

### 1. 交付一套服装

```powershell
python _rigcheck\run.py deliver --asset 角色 --outfit 校服 `
  --blend rigcheck-dist\角色\校服\绑定工作区（tripo-p2.0）\校服_v2.blend `
  --glb rigcheck-dist\角色\校服\绑定工作区（tripo-p2.0）\校服_v2.glb `
  --out rigcheck-dist\角色\asset.json --poses --note "校服自己的超线项"
```

- `run.py` 的 gate/deform/anim 报告文件名自动加 `_<服装>` 后缀，第二套不会覆盖第一套的读数；
- `tools/asset/manifest.py --outfit` **外科式只改 `files.outfits.<服装>` + 顶层 `status`**，顶层 `files.blend/glb`、
  `checks`、`known_limits`、`geometry`、`rig` 一字不动；
- 只补文件、不重跑探针时，旧块的 `checks/status/geometry/rig/known_limits` 会保留（与顶层
  `_kept_checks` 同一保全策略）；`--note` 为空也保留旧 limits；
- 首次写旁套时若 `primary_outfit` 缺失，从 `files.gen_outfit` 或 `refs.character_art` 的服装层目录推断。

### 2. 只声明顶层属于哪套

```powershell
python _rigcheck\tools/asset/manifest.py --asset 角色 --out "角色\asset.json" --primary-outfit 私服
```

metadata-only：只写 `files.primary_outfit`，不动交付段。带 `--outfit` 或任何重建参数会拒绝。

### 3. 补指纹

```powershell
python _rigcheck\tools/asset/manifest.py --asset 角色 --out "角色\asset.json" --stamp-sha --outfit 校服
```

只往 `files.outfits.校服` 的 `blend_sha/glb_sha` 写，标 `sha_src=stamped`；顶层主服装指纹不动。

### 4. 固化阶段指针（按服装层）

```powershell
python _rigcheck\tools/asset/manifest.py --asset 角色 --out "角色\asset.json" --stage S4
python _rigcheck\tools/asset/manifest.py --asset 角色 --out "角色\asset.json" --outfit 校服 --stage G2
```

metadata-only：只写 `files.stage` 或 `files.outfits.<服装>.stage`，形如 `S4`/`G2`（`S` 可省）。
带任何交付/重建参数会拒绝（与 `--primary-outfit` 同纪律）；`--outfit` 指向不存在的块也拒绝——
先 `deliver --outfit` 建块再写阶段，别凭空造一个只有 stage 的服装。
重跑 `deliver` 不会洗掉 `stage`：`_file_block` 的保全键集已含它（与 `gen_*`、冻结指纹同律）。

## 四、读入口

| 位置 | 行为 |
|---|---|
| `status_scan.scan_asset` | `files.outfits.*` 逐块验存在 + 新鲜度（冻结指纹优先）；`outfit_files` 机读；`outfit_limits_n` 记每套限制数；`outfit_stages` 记每套 S 几，顶层 `stage_ledger` 记主服装 S 几，与 `说明.md` 手写指针不符报 `STAGE_LEDGER_CONFLICT`、缺键报 `STAGE_LEDGER_MISSING` |
| 版本链 | `(服装, stem)` 归属：顶层 `files.glb` 归 `primary_outfit`，`files.outfits.<服装>.glb` 归该服装；`referenced` 按同名块判定，不再把两套同名件串成一条 |
| S5 UV 覆盖 | 版本链带 `dir`，贴图件按实际服装目录找读数；缺失提示里的 GLB 路径不再硬编码顶层 |
| `_dimensions_for` | 每套服装带 `delivered`：主服装看顶层 `files.glb`，旁套看 `files.outfits.<服装>.glb` |
| `overlay` | `files.primary_outfit` 优先取对应 `refs.outfits.<服装>.character_art`；主服装在顶层时回退 `refs.character_art` |
| `glb_gate` | 无需改：`生成源（…）` 在任意深度都是 `source`，服装层交付目录（`绑定工作区（…）/`，旧名 `绑定成品/`）是 delivery |

## 五、回归与实跑

- `test_ledger_metrics.MultiOutfitDelivery` 5 项：顶层主指针/读数不被旁套 deliver 洗掉；
  `--primary-outfit` metadata-only；`--stamp-sha --outfit` 外科式；`scan_asset` 子块/版本链/`delivered`；
  `_overlay_ref` 主服装基准优先级。
- `VariantReadoutNaming` 增 B4 两例：源内子目录重名 stem 判定 + `scan_asset` 真跑 v1/x、v2/x 两份读数不覆盖。
- `tests/test_deliver_rc.py` 通过：`--outfit` 报告命名不影响崩溃不固化的既有契约。
- `tests/test_stage_ledger.py` 10 项（12-02 加，阶段指针进台账那一批）：写入口三条护栏（归一化 `s3.5→G2`、
  带交付参数拒、块不存在拒）+ 旁套写不脏顶层 + `_file_block` 保住 `stage` + 读出口四态
  （缺键 / 一致不响 / 不一致 `STAGE_LEDGER_CONFLICT` / **半阶段不误红**：`说明.md` 的「当前 S 几」模板只吃整数，
  台账写 G2 属手写侧表达力缺口，只出行动提示）。
- 全树 `python _rigcheck\run.py status .` 跑通，存量无 `files.outfits` 的资产读数不变。

## 六、边界

- 顶层 `checks`/`known_limits` 只服务主服装；当前控制台资产卡仍显示主服装汇总，旁套读数在 `files.outfits` 里可查，
  按服装切换的详情页是后续 UI 工作（本 schema 先把事实落对）。
- `files.outfits` 的键必须与 `refs.outfits` 同名，否则 overlay/参考图选不到该套；没有 refs 的纯交付块可存，但不可视。
- 存量资产不自动迁移；首次 `deliver --outfit` 或 `--primary-outfit` 时才补 `primary_outfit`。
- `normalize/normalize_asset_paths.py` 已同步递归 `files.outfits.*` 的 `blend/glb`。
- `docs/715` 的 B4（同源不同子目录同名件）已修：`duplicate_variant_scope` 区分跨源重名与源内子目录重名，
  前者继续走 `<源 slug>__<件名>`（存量文件名不变），后者把相对子目录写进 stem（`<源 slug>__<子目录>__<件名>`）；
  `variant_scan` / `viewer_serve` / `variant_select` 三处读写同规则。
- `docs/715` §四的 D1/D2/D3 由本文档落地为：D1 `files.outfits`、D2 每套 `checks/known_limits`、D3 `(服装, stem)`。
