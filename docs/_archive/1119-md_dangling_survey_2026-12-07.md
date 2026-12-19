# 文档悬空路径普查（72 条）：13 条扫描口径、21 条已迁移、8 条近名、30 条真无

> 摘要：`status.json` 的 72 条 `md_dangling` 不是 72 个坏链，按「能不能解析到盘上」拆成四类，**只有 30 条是文件真不在了**。
> 服役：证据
> 来源：`python3 _rigcheck/run.py status` → `status.json.md_dangling`；分类脚本按「三个资产根下 72 个服装目录逐个 stat」实测判定
> 状态：2026-12-07 已执行（能解析的改写法、件已清理的标 `dangling-ok`；`md_dangling` 87 → 0，见末节补记）


## 一、总账

| 类 | 条数 | 含义 | 处置建议 |
|---|---|---|---|
| R 前缀可解 | 13 | 文档写 `私服/生成源（…）/x.obj` 或省略服装段的 `生成源（…）/x.obj`，文件就在盘上，只是扫描器只按仓库根子目录解析 | 改扫描器（+3~4s/次扫描）或改文档写法 |
| M 已迁移 | 21 | 同名文件在盘上，但位置变了（`绑定成品/x.glb` → `绑定工作区（tripo-p2.0）/x.glb`） | 改文档路径（机械替换） |
| V 近名 | 8 | 同名前缀、不同格式/版本（文档写 `.glb`，盘上只有 `.obj/.mtl` 或 `.blend`） | 人工核：是写错格式还是件真没导出 |
| N 真无 | 30 | 三个资产根里连同名都没有 | 证据类标 `dangling-ok`；现役类补件或改叙述 |

服役分布（按条）：现役 16 条 / 证据 54 条 / 未标 2 条。**先修现役那 16 条，证据类只标注**。

## 二、逐文档

| 文档 | 服役 | R | M | V | N | 合计 |
|---|---|---|---|---|---|---|
| `docs/1002-unified_dedup_2026-12-01.md` | 现役 | 0 | 0 | 0 | 1 | 1 |
| `docs/1003-part_split_bind_guide_2026-12-02.md` | 现役 | 3 | 0 | 0 | 0 | 3 |
| `docs/1004-redo_weld_textured_input_2026-12-02.md` | 现役 | 0 | 0 | 0 | 1 | 1 |
| `docs/1005-project_limitations_census_2026-12-02.md` | 证据 | 0 | 1 | 0 | 0 | 1 |
| `docs/106-view_workshop_trial_2026-11-28.md` | 证据 | 0 | 0 | 0 | 2 | 2 |
| `docs/1067-voxelbind_feasibility_2026-12-06.md` | 证据 | 1 | 0 | 0 | 0 | 1 |
| `docs/114-fbx_vs_glb_export_2026-11-29.md` | 现役 | 0 | 0 | 0 | 2 | 2 |
| `docs/121-unicorn_ijn_tripo_redo_2026-11-29.md` | 证据 | 0 | 0 | 0 | 1 | 1 |
| `docs/124-generation_source_naming_2026-11-29.md` | 证据 | 1 | 0 | 0 | 0 | 1 |
| `docs/125-facing_axis_2026-11-29.md` | 现役 | 0 | 0 | 0 | 1 | 1 |
| `docs/134-dead_anim_fix_2026-11-29.md` | 证据 | 0 | 1 | 0 | 0 | 1 |
| `docs/137-dual_vendor_ab_2026-11-29.md` | 证据 | 3 | 0 | 1 | 3 | 7 |
| `docs/168-weight_source_ab_2026-11-30.md` | 证据 | 0 | 3 | 0 | 0 | 3 |
| `docs/172-facing_axis_audit_2026-11-30.md` | 现役 | 0 | 2 | 0 | 0 | 2 |
| `docs/173-arp_kimono_hair_failure_2026-11-30.md` | 证据 | 0 | 0 | 0 | 5 | 5 |
| `docs/174-hair_split_rebind_2026-11-30.md` | 证据 | 0 | 0 | 0 | 2 | 2 |
| `docs/175-skirt_split_rebind_2026-11-30.md` | 证据 | 0 | 0 | 0 | 2 | 2 |
| `docs/176-sleeve_welded_shell_2026-11-30.md` | 证据 | 0 | 0 | 0 | 2 | 2 |
| `docs/177-hy31_same_input_multiview_ab_2026-11-30.md` | 证据 | 0 | 0 | 1 | 1 | 2 |
| `docs/178-arp73_deliver_gate_2026-11-30.md` | ? | 0 | 0 | 0 | 1 | 1 |
| `docs/179-jiangu_animate_trial_2026-11-30.md` | 证据 | 0 | 0 | 0 | 1 | 1 |
| `docs/180-hy31_quad_remesh_split_probe_2026-11-30.md` | 证据 | 1 | 0 | 0 | 0 | 1 |
| `docs/182-hy31_unicorn_component_bind_2026-12-01.md` | 证据 | 1 | 0 | 0 | 0 | 1 |
| `docs/191-perf_round3_viewer_probe_2026-12-01.md` | ? | 0 | 0 | 1 | 0 | 1 |
| `docs/201-congyu_rigify_redo_2026-11-28.md` | 证据 | 0 | 0 | 0 | 1 | 1 |
| `docs/500-koharu_rigify_delivery_2026-11-28.md` | 证据 | 0 | 0 | 0 | 2 | 2 |
| `docs/502-koharu_refit_aposeless_2026-11-28.md` | 证据 | 1 | 0 | 0 | 0 | 1 |
| `docs/503-koharu_frame_mismatch_2026-11-29.md` | 证据 | 0 | 1 | 3 | 0 | 4 |
| `docs/504-fangnai_leg_rig_2026-11-29.md` | 证据 | 0 | 3 | 0 | 0 | 3 |
| `docs/505-fangnai_anim_tear_trials_2026-11-29.md` | 证据 | 0 | 1 | 0 | 0 | 1 |
| `docs/506-anim_defect_viewer_2026-11-29.md` | 证据 | 0 | 1 | 0 | 0 | 1 |
| `docs/601-luhua_rig_2026-11-28.md` | 证据 | 0 | 0 | 0 | 1 | 1 |
| `docs/702-lian_atlas_delivery_2026-11-29.md` | 证据 | 0 | 1 | 0 | 0 | 1 |
| `docs/717-version_selection_statement_spec_2026-12-01.md` | 现役 | 1 | 0 | 0 | 0 | 1 |
| `docs/728-vrm_inject_tool_2026-12-02.md` | 现役 | 0 | 1 | 0 | 0 | 1 |
| `docs/731-vrm_morph_texture_route_blocked_2026-12-02.md` | 证据 | 0 | 0 | 1 | 0 | 1 |
| `docs/738-bloat_and_judgment_audit_2026-12-03.md` | 证据 | 0 | 2 | 1 | 0 | 3 |
| `docs/751-multipart_part_audit_2026-12-04.md` | 现役 | 0 | 2 | 0 | 0 | 2 |
| `docs/755-koharu_tripo_split_bind_capability_2026-12-05.md` | 证据 | 0 | 0 | 0 | 1 | 1 |
| `docs/760-manifest_main_anatomy_2026-12-05.md` | 证据 | 0 | 1 | 0 | 0 | 1 |
| `docs/761-deform_edge_forensics_2026-12-05.md` | 现役 | 0 | 1 | 0 | 0 | 1 |
| `docs/815-unicorn_source_alive_2026-12-06.md` | 现役 | 1 | 0 | 0 | 0 | 1 |

## 三、明细（只列 M / V / N，R 在盘可直接核）


### `docs/1002-unified_dedup_2026-12-01.md`（现役）

- N `绑定成品/unicorn_tripo_basecolor.jpg`（真无）（dangling-ok：普查对象，改前写法）

### `docs/1004-redo_weld_textured_input_2026-12-02.md`（现役）

- N `千恋万花-鞍马小春/生成源（tripo3d-p2）/智能网格/鞍马小春-带贴图.glb`（真无，dangling-ok）

### `docs/1005-project_limitations_census_2026-12-02.md`（证据）

- M `绑定成品/lian_tri_atlas_animated.glb` → 盘上在 `永不枯萎的世界与终焉之花-莲/常服/绑定工作区（tripo-p2.0）/lian_tri_atlas_animated.glb`（dangling-ok：普查对象，改前写法）

### `docs/106-view_workshop_trial_2026-11-28.md`（证据）

- N `千恋万花-丛雨/绑定成品/congyu_textured.glb`（真无）（dangling-ok：普查对象，改前写法）
- N `绑定成品/congyu_textured.glb`（真无）

### `docs/114-fbx_vs_glb_export_2026-11-29.md`（现役）

- N `千恋万花-马庭芦花/绑定成品/luhua_animated.glb`（真无）（dangling-ok：普查对象，改前写法）
- N `千恋万花-鞍马小春/绑定成品/koharu_textured_pbr.glb`（真无）（dangling-ok：普查对象，改前写法）

### `docs/121-unicorn_ijn_tripo_redo_2026-11-29.md`（证据）

- N `绑定成品/unicorn_tripo_animated.blend`（真无）（dangling-ok：普查对象，改前写法）

### `docs/125-facing_axis_2026-11-29.md`（现役）

- N `千恋万花-丛雨/绑定成品/congyu_animated.glb`（真无）（dangling-ok：普查对象，改前写法）

### `docs/134-dead_anim_fix_2026-11-29.md`（证据）

- M `千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.blend` → 盘上在 `千恋万花-朝武芳乃/制服/绑定工作区（tripo-p2.0）/fangnai_sym_animated.blend`（dangling-ok：普查对象，改前写法）

### `docs/137-dual_vendor_ab_2026-11-29.md`（证据）

- N `闪耀星骑士-百可花/生成源（混元3d-3.0）/原始/百可花-混元v1.obj`（真无，dangling-ok）
- V `闪耀星骑士-百可花/生成源（混元3d-3.0）/原始/百可花-混元v2-多视图.glb`（dangling-ok） → 只有近名 `百可花-混元v2-多视图.mtl`
- N `千恋万花-鞍马小春/生成源（tripo3d-p2）/智能网格/鞍马小春-带贴图.glb`（真无，dangling-ok）
- N `生成源（tripo3d-p2）/智能网格/鞍马小春-带贴图.glb`（真无，dangling-ok）

### `docs/168-weight_source_ab_2026-11-30.md`（证据）

- M `千恋万花-丛雨/绑定成品/congyu_sym_animated.blend` → 盘上在 `千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.blend`（dangling-ok：普查对象，改前写法）
- M `千恋万花-丛雨/绑定成品/congyu_sym_animated.blend` → 盘上在 `千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.blend`（dangling-ok：普查对象，改前写法）
- M `千恋万花-丛雨/绑定成品/congyu_sym_animated.glb` → 盘上在 `千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb`（dangling-ok：普查对象，改前写法）

### `docs/172-facing_axis_audit_2026-11-30.md`（现役）

- M `千恋万花-丛雨/绑定成品/congyu_sym_animated.glb` → 盘上在 `千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb`（dangling-ok：普查对象，改前写法）
- M `千恋万花-丛雨/绑定成品/congyu_sym_animated.glb` → 盘上在 `千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb`（dangling-ok：普查对象，改前写法）

### `docs/173-arp_kimono_hair_failure_2026-11-30.md`（证据）

- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）
- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）
- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）
- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）
- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）

### `docs/174-hair_split_rebind_2026-11-30.md`（证据）

- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）
- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）

### `docs/175-skirt_split_rebind_2026-11-30.md`（证据）

- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）
- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）

### `docs/176-sleeve_welded_shell_2026-11-30.md`（证据）

- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）
- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）

### `docs/177-hy31_same_input_multiview_ab_2026-11-30.md`（证据）

- V `千恋万花-丛雨/私服/生成源（混元3d-3.1）/原始/丛雨-和服-混元v1.glb`（dangling-ok） → 只有近名 `丛雨-和服-混元v1.mtl`
- N `千恋万花-丛雨/绑定成品/congyu_tripo_animated.glb`（真无）

### `docs/178-arp73_deliver_gate_2026-11-30.md`（?）

- N `千恋万花-丛雨/绑定成品/ARP绑骨成品.blend`（真无）（dangling-ok：普查对象，改前写法）

### `docs/179-jiangu_animate_trial_2026-11-30.md`（证据）

- N `千恋万花-丛雨/绑定成品/congyu_animated.blend`（真无，dangling-ok）

### `docs/191-perf_round3_viewer_probe_2026-12-01.md`（?）

- V `千恋万花-鞍马小春/绑定成品/koharu_sym_animated.glb` → 只有近名 `koharu_sym_animated.blend`（dangling-ok：普查对象，改前写法）

### `docs/201-congyu_rigify_redo_2026-11-28.md`（证据）

- N `../千恋万花-丛雨/绑定成品/congyu_animated.blend`（真无，dangling-ok）

### `docs/500-koharu_rigify_delivery_2026-11-28.md`（证据）

- N `../千恋万花-鞍马小春/绑定成品/koharu_rigged_v2.blend`（真无，dangling-ok）
- N `绑定成品/koharu_animated.blend`（真无）

### `docs/503-koharu_frame_mismatch_2026-11-29.md`（证据）

- V `千恋万花-鞍马小春/绑定成品/koharu_sym_animated.glb` → 只有近名 `koharu_sym_animated.blend`（dangling-ok：普查对象，改前写法）
- V `千恋万花-鞍马小春/绑定成品/koharu_sym_animated.glb` → 只有近名 `koharu_sym_animated.blend`（dangling-ok：普查对象，改前写法）
- V `千恋万花-鞍马小春/绑定成品/koharu_sym_animated.glb` → 只有近名 `koharu_sym_animated.blend`（dangling-ok：普查对象，改前写法）
- M `绑定成品/koharu_sym_animated.blend` → 盘上在 `千恋万花-鞍马小春/私服/绑定工作区（tripo-p2.0）/koharu_sym_animated.blend`

### `docs/504-fangnai_leg_rig_2026-11-29.md`（证据）

- M `千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.glb` → 盘上在 `千恋万花-朝武芳乃/制服/绑定工作区（tripo-p2.0）/fangnai_sym_animated.glb`（dangling-ok：普查对象，改前写法）
- M `千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.blend` → 盘上在 `千恋万花-朝武芳乃/制服/绑定工作区（tripo-p2.0）/fangnai_sym_animated.blend`（dangling-ok：普查对象，改前写法）
- M `千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.blend` → 盘上在 `千恋万花-朝武芳乃/制服/绑定工作区（tripo-p2.0）/fangnai_sym_animated.blend`（dangling-ok：普查对象，改前写法）

### `docs/505-fangnai_anim_tear_trials_2026-11-29.md`（证据）

- M `千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.glb` → 盘上在 `千恋万花-朝武芳乃/制服/绑定工作区（tripo-p2.0）/fangnai_sym_animated.glb`（dangling-ok：普查对象，改前写法）

### `docs/506-anim_defect_viewer_2026-11-29.md`（证据）

- M `千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.glb` → 盘上在 `千恋万花-朝武芳乃/制服/绑定工作区（tripo-p2.0）/fangnai_sym_animated.glb`（dangling-ok：普查对象，改前写法）

### `docs/601-luhua_rig_2026-11-28.md`（证据）

- N `绑定成品/luhua_rigged_v2.blend`（真无）（dangling-ok：普查对象，改前写法）

### `docs/702-lian_atlas_delivery_2026-11-29.md`（证据）

- M `绑定成品/lian_tri_atlas_animated.blend` → 盘上在 `永不枯萎的世界与终焉之花-莲/常服/绑定工作区（tripo-p2.0）/lian_tri_atlas_animated.blend`（dangling-ok：普查对象，改前写法）

### `docs/728-vrm_inject_tool_2026-12-02.md`（现役）

- M `永不枯萎的世界与终焉之花-莲/绑定成品/lian_tri_atlas_animated.glb` → 盘上在 `永不枯萎的世界与终焉之花-莲/常服/绑定工作区（tripo-p2.0）/lian_tri_atlas_animated.glb`（dangling-ok：普查对象，改前写法）

### `docs/731-vrm_morph_texture_route_blocked_2026-12-02.md`（证据）

- V `永不枯萎的世界与终焉之花-莲/绑定成品/lian_tri_atlas_vrm.glb` → 只有近名 `lian_tri_atlas_animated.blend`（dangling-ok：普查对象，改前写法）

### `docs/738-bloat_and_judgment_audit_2026-12-03.md`（证据）

- M `千恋万花-丛雨/绑定成品/congyu_sym_animated.glb` → 盘上在 `千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb`（dangling-ok：普查对象，改前写法）
- M `千恋万花-丛雨/绑定成品/congyu_sym_animated.glb` → 盘上在 `千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb`（dangling-ok：普查对象，改前写法）
- V `绑定成品/koharu_sym_animated.glb` → 只有近名 `koharu_sym_animated.blend`

### `docs/751-multipart_part_audit_2026-12-04.md`（现役）

- M `rigcheck-assets/永不枯萎的世界与终焉之花-莲/生成源（tripo3d-p2）/原始/莲-水手服三角面_贴图.glb`（dangling-ok） → 盘上在 `永不枯萎的世界与终焉之花-莲/常服/生成源（tripo3d-p2）/原始/莲-水手服三角面_贴图.glb`
- M `rigcheck-assets/永不枯萎的世界与终焉之花-莲/生成源（tripo3d-p2）/贴图生成（2Kpbr）/莲-水手服-v1-2kpbr.obj`（dangling-ok） → 盘上在 `永不枯萎的世界与终焉之花-莲/常服/生成源（tripo3d-p2）/贴图生成（2Kpbr）/莲-水手服-v1-2kpbr.obj`

### `docs/755-koharu_tripo_split_bind_capability_2026-12-05.md`（证据）

- N `生成源（tripo3d-p2）/智能网格/鞍马小春-带贴图.glb`（真无，dangling-ok）

### `docs/760-manifest_main_anatomy_2026-12-05.md`（证据）

- M `千恋万花-常陆茉子/绑定成品/matsuri_ninja_v4_rigged.glb` → 盘上在 `千恋万花-常陆茉子/忍者服/绑定工作区（tripo-p2.0）/matsuri_ninja_v4_rigged.glb`（dangling-ok：普查对象，改前写法）

### `docs/761-deform_edge_forensics_2026-12-05.md`（现役）

- M `../rigcheck-assets/永不枯萎的世界与终焉之花-莲/生成源（tripo3d-p2）/原始/莲-水手服三角面_带动作.glb`（dangling-ok） → 盘上在 `永不枯萎的世界与终焉之花-莲/常服/生成源（tripo3d-p2）/原始/莲-水手服三角面_带动作.glb`

## 四、修法三选一

1. **只改文档（不动扫描器）**：13 条 R 补上资产/服装前缀，21 条 M 换成新位置，8 条 V 核对后改对；30 条 N 里现役的补件、证据的标 `dangling-ok`。不改代码、不拖慢扫描，但要动 20 多份文档，且别人并行编辑的文档会冲突。
2. **只改扫描器（不动文档）**：补「服装/资产相对前缀」解析（实测 19s，改成一次性后缀集索引后 7.4s；基线 3.5s）。13 条 R 自动转绿，M/V/N 照旧报。代价是每次 `status`/`doctor` 多 3~4s，且 `infrastructure/registry/status_scan.py` 正被另一会话改着（SPLIT_FAIL_REGEN 那行）。
3. **现状 + 标注**：把 72 条写进本页当基线，现役 16 条单独立任务，其余保持预警可见。零成本，但 `run.py status` 里那行「文档悬空指针」会一直挂着 72。

我的建议：**1 + 3** 混合——先改现役那 16 条（其中 13 条就是写法问题），证据类 54 条统一标 `dangling-ok` 并在本页留账；扫描器维持现状（3~4s 不该花在这上面）。等 `infrastructure/registry/status_scan.py` 的并行改动落地、确实要动扫描器时再补前缀解析。

## 五、执行补记（2026-12-07）

- 口径先纠正：`status.json` 里的 72 是旧读数；按全量口径（`invar=False`、`scan_md_pointers` 默认，即 `run.py status` 实际用的那套）复扫是 **87 条**，其中 44 条是本页明细把改前路径又当引用读了一遍——这本身就是「普查页会污染预警」的证据。
- 处置：能解析的改成实际位置（主要是 `绑定成品/` → `<服装>/绑定工作区（tripo-p2.0）/`，逐个按盘上同名件认）；件确已清理的（ARP 实验件、`luhua_animated.glb`、`koharu_textured_pbr.glb`、`lian_tri_atlas_vrm.glb` 等）标 `dangling-ok` 并写明原因。现役页 `1004` 另注「复现需按 `502` 重导」。
- 复扫结果：`md_dangling` **87 → 0**。`/api/pathwarn` 只剩 `thumb_ambiguous 2`（芳乃 4 候选、莲 2 候选），属缩略图归属另一口径，本轮未动。
- 本文「三、明细」保留改前原样（每条已标 `dangling-ok`），当**改前快照**读；要看改后的写法，以各文档正文为准。
