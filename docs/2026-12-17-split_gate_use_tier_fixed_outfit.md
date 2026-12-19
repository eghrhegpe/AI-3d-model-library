> 主张：**拆件形态闸按用途分档**——`use_tier=fixed_outfit` 下 G1/G2/G3/G4/G6 只记录不拦（判词 `SPLIT_NA_TIER`），G5 与 G9–G11 仍硬；默认 `full_swap` 判据不变。
> 类型：判据
> 前提：`use_tier` 两档（`full_swap`/`fixed_outfit`）；固定服装档下 G1/G2/G3/G4/G6 不作为形态阻断。
> 证据：用户 2026-12-17 拍板；莲 v24 `deliver` 实测（1/5 闸被 `SPLIT_FAIL_REGEN` 拒：G1 件数 1<8、单图集 UV 跨件）；`_rigcheck/tests/test_split_tier.py` 负控。
> 边界：G5 逐件带绑定与 G9–G11 拓扑缺陷仍硬；默认档 `full_swap` 判据一字不变。
> 服役：现役
> 状态：2026-12-17 落地（`split_gate` rev3→rev4）。

# 拆件闸用途分档：`use_tier=fixed_outfit`

## 为什么

莲 v24 的绑定侧已全部通过：110 骨、权重和 1.0、未加权 0、660 姿态按现行判据 0 FAIL、六条 clip `ik_fail=0`、VRM 已注入（humanoid 21 骨 / spring 37 链）。但 `run.py deliver` 在 1/5 拆件闸被拒：`SPLIT_FAIL_REGEN`（G1 件数 1<8；拆件卡在单图集 UV 跨件 62,883 格与头发归 head 51%）。

拆件闸防的是「交付后改不动」（局部换皮 / 单侧表情 / 重绑），不是「绑不上」。把「可换装」的形态要求硬挂在「固定服装展示件」上，等于用一种用途的验收口径否掉另一种用途的交付。

## 口径

| `files.use_tier` | 含义 | G1 件数 / G2 大头 / G3 UV 重叠 / G4 眼件 / G6 单件面数 | G5 逐件带绑定 / G9–G11 拓扑缺陷 |
|---|---|---|---|
| `full_swap`（缺省） | 可换装 / 生产档 | **硬判**（与 rev3 完全一致） | 硬判 |
| `fixed_outfit` | 固定服装角色档 | 只记录（`INFO` + `tier_waived: true`） | **仍硬判** |

- `fixed_outfit` 档：确有拆件形态类判据被档位豁免时判词是 `SPLIT_NA_TIER`（rc=0）；真拆好了（无豁免项）仍是 `SPLIT_PASS`；G5/拓扑红仍是 `SPLIT_FAIL`（拓扑缺陷归因不变：`SPLIT_FAIL_REGEN`）。
- 档位只认 `split_gate.USE_TIERS = ("full_swap", "fixed_outfit")`。未知档位：`judge()` 抛 `ValueError`，CLI 返回 2——不许静默退回默认档或静默放行。
- 这是**资产级声明**（写进台账 `files.use_tier`，可审可查），不是单件豁免开关，也没有 `--split-waiver` 之类的逃生口。
- 绑定侧门槛（权重覆盖 / 每点 ≤4 影响 / 归一 / 形变 / 动作 / VRM）不再由拆件闸代言，照旧各自硬判。

## 落点

| 位置 | 改动 |
|---|---|
| `_rigcheck/split/split_gate.py` | `SPLIT_GATE_REV` 3→4；`judge(..., use_tier=)`；`probe_blend/probe_glb(..., use_tier=)`；`--use-tier` CLI；`stats.use_tier / stats.tier_waived` |
| `_rigcheck/tools/asset/manifest.py` | `files.use_tier`（`_FILE_STR` 契约）；`--use-tier` 单键写；随重建写入并保全（`_kept_files`、`_file_block`） |
| `_rigcheck/run.py` | `splitgate --use-tier`；`deliver --use-tier`（缺省沿用台账 `files.use_tier`，再缺省 `full_swap`），透传给 `split_gate` |
| `_rigcheck/infrastructure/registry/status_scan.py` | `_verdict`：`SPLIT_NA_TIER` → `PASS_TIER_NA`（绑定/形变绿但拆件形态本档不适用），不再落 `SPLIT_BLOCKED`；形变红仍优先报 `DEFORM_FAIL_KNOWN` |
| `.agents/skills/*` | 硬闸条目加「档位」一句，指向本文 |

## 负控（`tests/test_split_tier.py`）

1. 默认档 / 显式 `full_swap` 单模仍是 `SPLIT_FAIL_REGEN` + G1 ERROR（口径没被顺手放宽）；
2. 未知档位抛 `ValueError` / CLI rc=2，不静默接受；
3. `fixed_outfit` 单模：`SPLIT_NA_TIER`，G1/G2/G6 为 INFO + `tier_waived`，无 ERROR；
4. `fixed_outfit` 下 G5 掉绑定仍 `SPLIT_FAIL`；成规模破洞仍 `SPLIT_FAIL_REGEN`（G9 ERROR）；
5. `fixed_outfit` 下 UV 重叠 / 眼件错误只记录，`eye_mode` 照旧如实上报；
6. `fixed_outfit` 下真拆好的件仍判 `SPLIT_PASS`（不会把真拆件读丢）；
7. `status_scan._verdict`：`SPLIT_NA_TIER` → `PASS_TIER_NA`，`SPLIT_FAIL` 仍 `SPLIT_BLOCKED`，形变红仍优先；
8. 台账契约接受 `files.use_tier: str`、拒非字符串；`--use-tier` 单键写保 `stage/known_limits` 不动、非法值 rc=2 不落盘。
## 三、`fixed_outfit` 档的部件选择键：GLB `_PART`（2026-12-17 增补）

`fixed_outfit` 不拆件后，交付件上唯一精确的部件选择键是 **`_PART` 自定义属性**（源 mesh 的 `part` POINT 整型分区；莲 v24 为 103 个 Tripo 原碎片 ID，0 跨 part 边、0 混合面）。`riglib.export_glb()` 默认在导出瞬间把选中 mesh 的 `part` 拷成 `_PART` 并开 `export_attributes=True`，导出后移除临时 `_PART`（不污染 blend）；`part_attr=False` 可关。

- 莲 v24 实测：加 `_PART` 后 78,549 点 / 103 值，`POSITION/NORMAL/TEXCOORD_0/JOINTS_0/WEIGHTS_0` 与 indices **字节全同**；`glb_gate`（WARN/EMPTY_CHAIN）、`g1gate`（BLOCKED，readouts/checks 全同）、`glb_probe deform`（除路径/时间/src_sha 外逐字段同）读数零变化；体积 +3.1%（+314 KB，导出器写 FLOAT32）；`vrm_inject` 注入后 `_PART` 保留。
- 不带 `part` 的 mesh 导出与旧版逐字节相同（同件重导 sha 不变）；`part_attr=False` 重导莲 v24 也与旧 `v24.glb` 逐字节一致（`b6ba8da5…`）。
- `_PART` 是**匿名 ID**（`tripo_part_N` 原编号，0–109 跳号）；`part→role` 语义映射仍需固化到台账（top20 覆盖 87.5% 顶点 / top30 覆盖 91.8%），映射绑定网格 sha，未知 ID 须报错。它解决“选哪些现有顶点”，不解决眼件/指骨/头发分离/真换装（仍需几何或权重改造）。
- 负控：`_rigcheck/tests/test_part_export.py`（6 例：临时属性只在导出瞬间存在并清理、无 part 不建属性、已有 `_PART` 不覆盖不删、`part_attr=False` 不拷贝、导出异常也清理、既有 def_bones/animation_mode 参数不丢）。

## 四、`part → role` 映射表与硬校验（2026-12-17 续）

匿名 `_PART` ID 要能安全驱动选择，必须有「ID → 角色」映射且不许静默漂移。落成 **`<glb 同名>.partmap.json` 侧车 + `_rigcheck/part/part_map.py` 校验器**：

- 映射内容（莲 v24，`map_rev=2`，`莲-常服-绑定基线v24.partmap.json`）：`glb_sha256`、`source_blend_sha256`、`declared_ids`（103 个 ID 全量声明）、`roles`（top70/103 个 part 按顶点数 + 正/侧/背三视图高亮渲染人工判读，覆盖 77,661/78,549 = **98.87%** 顶点；每项 `role` + `label` + `side` + `conf`）。代表：`0` 主发 / `3` 脸 / `14·15` 双眼 / `16` 领圈 / `4` 连衣裙身 / `7` 裙摆荷叶边 / `5·6` 泡泡袖 / `1·2` 腿 / `8·9` 鞋 / `12·13` 前臂+手。map_rev=2 补 40 件（5+5 张高亮拼图人工判读）：侧发蝴蝶结/飘带 14 件归 `hair`、后腰蝴蝶结 5 件归 `accessory_waist`、领带+领带结归 `cloth_upper`、连衣裙纽扣归 `cloth_coat`、眼周/虹膜/口部细节归 `skin_head`、泡泡袖系带 6 件归 `accessory_sleeve`。剩下 33 个未映射小件每件 ≤82 顶点、合计 888/78,549 = 1.13%，多为 3–50 顶点碎片（发丝/眼睫/装饰边缘），保留原 ID 用 `--part` 选，不硬猜角色。
- 校验判据（`python3 _rigcheck/part/part_map.py check <glb> <partmap.json>`，纯 stdlib，rc 0/1/2）：
  1. `glb_sha256` 必须等于当前 GLB —— 重导后未复核映射直接 `GLB_SHA_MISMATCH`；
  2. `_PART` 在每个 primitive 都存在、count == POSITION count、值全为整数且 ≥0（`PART_ATTR_MISSING / PART_COUNT_MISMATCH / PART_NON_INTEGER / PART_NEGATIVE`）；
  3. GLB 实际 ID 集 == `declared_ids`（`IDS_UNKNOWN / IDS_MISSING`），不是“查不到就跳过”；
  4. `role` 名只认 `part_roles._ROLE_FAMILIES` 单一真源（测试钉住两表相等），未知 ID / 非法 role / side / conf 均失败（`MAP_ROLE_*`）；
  5. PASS 同时输出 `mapped_parts / mapped_vertices / coverage`；部分映射合法但覆盖率可计数。
- 台账接入：`files.part_map` 指针（`tools/asset/manifest.py` `_FILE_STR` 契约 + `_kept_files` 保全，deliver 重建不洗掉）与 `checks.part_map`（`verdict/tool_rev/map_rev/src_sha256/total_parts/mapped_parts/mapped_vertices/coverage`）。
- 负控：`_rigcheck/tests/test_part_map.py` 10 例（通过+覆盖、sha 漂移、缺属性、非整数/负值、未知/缺失 ID、非法 role/id、side/conf、POSITION 计数不一致、角色表单一真源、CLI 0/1 退出码）；`tests/test_manifest_preserve_fields.py` 追加 `files.part_map` 重建保全断言。
- VRM 派生同步（2026-12-17 实测）：用带 `_PART` 的 `v24.glb` 重建 `v24.vrm.glb`（10,326,844 B，sha `900a1714…`）与 `v24.spring.vrm.glb`（10,338,424 B，sha `80fb0c38…`），节点列表 112 个与旧版逐名相同，`VRMC_vrm.humanoid`（21 骨）/ meta（`莲-常服`）/ `VRMC_springBone`（37 链 88 节 2 碰撞体）原样保留（扩展按节点索引引用，未手改）；两个 VRM 均带 78,549 点 `_PART`（103 值）。台账 `files.vrm_sha / vrm_mb` 与 `outfits.常服.vrm_sha / spring_sha` 已同步，`run.py status` 无 STALE 旗（仅剩既存 `S35_CHECK_ABSENT`、`POINTER_MISSING`）。
- 消费侧：`part/part_map.py select <glb> <partmap.json> [--role a,b] [--part 7,4] [--json out]` 按角色/原始 ID 输出每个 primitive 的选中顶点/三角计数与半开区间 runs（不改 GLB）。莲 v24 实测：`--role cloth_skirt,shoe` → parts `[7,8,9,23,24]`，16,025 顶点 / 19,746 三角；`--role hair` → parts `[0,17,18,19,20,22,27]`，14,414 顶点 / 12,146 三角（GLB 顶点因 UV/法线缝拆分略多于 blend：如 part7 12,443→12,491）。
- 交付硬门禁：`tools/asset/manifest.py` 重建顶层台账时若 `files.part_map` 已声明，现验 `part_map.check(args.glb, map)`；失败（`GLB_SHA_MISMATCH`/ID 集不等/角色非法等）直接 rc=2、不覆盖旧 `asset.json`；PASS 结果写 `checks.part_map`。负控见 `tests/test_manifest_preserve_fields.py::test_stale_part_map_blocks_manifest_write`。
- 顺带修 `part/part_audit.py` 单材质网格读取 `material_index` 的 KeyError（改走 `me.polygons.foreach_get("material_index", mi)`；莲 v24 实测 `part_groups=103`、`mat_groups=1` 正常产出）。
- 状态面新鲜度（2026-12-17 续）：`status_scan` 增 `PART_MAP_MISSING`（`files.part_map` 指针悬空）/ `PART_MAP_STALE`（映射校验不 PASS，msg 带具体 code 如 `GLB_SHA_MISMATCH`）/ `PART_MAP_LEDGER_STALE`（读盘校验 PASS 但台账 `checks.part_map` 的 `map_rev/mapped_parts/coverage` 等与现验不一致，提示重跑 deliver）黄旗；判据版本入 `RULE_SOURCES["part_map"] = ("part/part_map.py", "PART_MAP_REV")`（`PART_MAP_REV = 1` 同时供 `tools/asset/manifest.py` 写 `checks.part_map.tool_rev`，不得再硬编码），旧 `tool_rev` 会被既有 `RULE_REV_OLD` 抓到。负控 `tests/test_part_map_status.py` 6 例（新鲜不报 / sha 漂移 / 缺映射文件 / tool_rev 漂移 / blend sha 漂移 / 台账 map_rev+计数陈旧）；莲 map_rev=2 台账已同步，现状跑 `run.py status` 无 `PART_*` 旗。
## 五、Blender 落点：不拆件把选择写成顶点组（2026-12-17 续）

Q: `select` 只给区间/计数，怎么真的在 Blender 里“选中这些部件继续处理”？新增 `_rigcheck/part/part_select_apply.py`（Blender 无头脚本，读源 `.blend` 的 `part` POINT 属性，不依赖 GLB 顶点序/拆点）：

`blender -b --factory-startup -P _rigcheck/part/part_select_apply.py -- <源.blend> <源.partmap.json> --role cloth_skirt,shoe [--part 7,24] [--out 输出.blend] [--json 报告.json]`

- 选择解析与 `part/part_map.py select` 共用 `resolve_selection()`（纯映射表逻辑，无 bpy）；未知角色（`ROLE_UNKNOWN`）/未声明请求 ID（`PART_REQUEST_UNKNOWN`）/空选择（`SELECT_EMPTY`）在 `select` 与 `part_select_apply` 两侧都直接判 FAIL / rc=1，不静默写空组（`select` 未知角色原先只列 `unknown_roles` 仍返 PASS，已收紧）。
- `source_blend_sha256` 硬校验：映射表带该字段时，`part_select_apply` 打开 blend 前先比源文件 sha，不一致直接 `BLEND_SHA_MISMATCH` rc=1（先复核 part 分区再更新映射表）；`status_scan` 同口径查 `files.blend`，漂移报 `PART_BLEND_STALE` 黄旗。莲 v24 当前 sha `c4aabfda…` 与映射表一致，status 无新旗。
- 在源网格上按顶点 `part` ID 写顶点组：`PSEL_ALL` = 选中并集；按请求角色另建 `PSEL_<role>`（同前缀旧组先清，可重复执行）；不改 bone 权重组（莲 v24 原有 129 组保留，共 132）。
- 校验源 blend 的 part ID 集 == partmap `declared_ids`（全量网格；`BLEND_PART_IDS_MISMATCH` 硬失败，防 blend 与映射表漂移）；`--out` 不能等于源 blend，默认另存 `<源>.partsel.blend`，源 sha 与 partmap 绑定不变。
- 莲 v24 实测：`--role cloth_skirt,shoe` → 15,894 顶点 / 11,009 面（源 blend 77,462 顶点；`PSEL_cloth_skirt`=12,443 顶点/part7，`PSEL_shoe`=3,451 顶点/parts 8,9,23,24，`PSEL_ALL`=15,894），源 blend sha `c4aabfda…` 前后不变；`--role accessory_waist` → GLB `select` 758 顶点 / 649 三角（parts `[43,44,45,74,82]`），blend apply 754 顶点（`PSEL_accessory_waist` 同数）；`--role hair` 扩到 18 件 GLB 16,001 顶点（blend 15,862）。差异均来自 glTF 导出沿 UV/法线缝拆点——所以该出口读源 blend 而不是拿 GLB 区间去套索引。负控：`--role hat` 在 `select` 与 `part_select_apply` 均 rc=1 `ROLE_UNKNOWN`；`--part 999` 在 `select` rc=1 `PART_REQUEST_UNKNOWN`；对已另存 blend（sha 变）跑 apply rc=1 `BLEND_SHA_MISMATCH`。
- 边界：顶点组是“选中 handle”，解决后续按部件加权重/材质/形态键/遮罩时选得准；不自动拆件，不解决 33 个未映射小件（仍用 `--part` 原 ID），也不替代换装/独立发件/指骨/真眼件改造。写入的是 `part` 属性，若资产只有 GLB 无源 blend 则该出口不可用（用 `select` 的 runs 消费）。
- 边界：仍只选“现有顶点大区”；33 个未映射小件（每件 ≤82 顶点、合计 1.13% 顶点，多为发丝/眼睫/装饰边缘碎片）未赋角色，用原 ID 选择；换装/独立发件/指骨/真正眼件仍要几何或权重改造。
