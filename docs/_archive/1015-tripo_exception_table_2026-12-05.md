# 例外表搬家：Tripo 两腿先走一步

> 摘要：`docs/1014` 把「写死名字」的闸门立起来了，但那 77 处不是垃圾，是**一张还没搬进数据的资产例外表**。这一步把最大的一块（Tripo 线的 `anim` / `sym` 两腿，17 处）搬进 `configs/tripo_pipeline.json`，并用快照测试把「一个字符都不许变」钉住。
> 服役：证据
> 来源：本机实测（重构前 AST 抽表 + 快照测试 + bpy 桩跑通路径 + 253 脚本 toollint + 221 条回归）
> 状态：已落地（第一块；余下 59 处见 §四）

## 一、为什么先搬这两腿

- 它们占 77 处里的 **17**（`tripo_anim_apply` 11 + `tripo_move_to_sym` 6），是单文件密度最高的两块；
- 内容**全是事实而非自由度**：源件叫 `matsuri_tripo_afraid.blend`、Rig 前缀 `Matsuri`、旧件落 `绑定成品/`、小春的 502 refit 图打包前要重链接。事实住数据里才算数；
- 两张表同构（都是「资产目录名 → 若干字段」），一次搬家能同时受益，且**不改任何判定语义**——只换数据来源。

## 二、做法：数据 + 一个薄 loader

`configs/tripo_pipeline.json`：

```json
{"assets": {"千恋万花-丛雨": {
   "anim": {"src": "congyu_tripo_angry.blend", "base": "congyu_tripo_animated", "prefix": "Congyu"},
   "sym":  {"new": ".work/tripo_redo/stageB_sym.blend",
            "old": ".work/tripo_redo/congyu_tripo_animated.blend",
            "out": "congyu_sym_animated",
            "actions": ["idle", "walk_cycle", "angry_01_retarget"],
            "rig_match": "Congyu_Rig"}}}}
```

`tripo/tripo_pipeline.py` 只做三件事：`load()` / `section(leg)`（只要带这一腿的件）/ `cfg(asset, leg)`（不认识就报错并**列出可用件**）。两条腿各自独立——`anim` 5 件、`sym` 4 件（茉子没跑这一腿），段缺 = 没跑，不是错，所以测试里专门钉了「两腿键集**不相等**」这一条，防止以后有人「顺手对齐」。

脚本侧只剩一行：

```python
cfg = _cfg(a.asset, "anim")     # 不认识的资产在数据层就报错
```

「新资产进线」的动作从此是**在 JSON 里加一行**，不是去两个脚本里各抄一份表。

## 三、怎么证明没搬错：三道锁

1. **快照测试**（`TestTripoPipelineConfig`）：期望值照抄重构前的两张表（用 `ast.literal_eval` 抽出来的原文），逐字段相等。风险不是丢一行，而是**悄悄改一个字符**——源件名/Rig 匹配串错一个字母，脚本跑起来不报错，只是再也找不到对象。
2. **桩跑**（`test_scripts_resolve_paths_from_config`）：测试环境没有 `bpy`，所以造一个假 `bpy`，只挡到 `open_mainfile` 那一步就抛 `SystemExit`，断言脚本**打印出的路径**里有 `congyu_tripo_angry.blend` / `stageB_sym.blend`。这条是防「改了 import、键盘里的路径还是旧的」——只测 loader 是测不出这种错的。
3. **规则 25 归零**：`toollint/hardcoded-asset-name` 对这两个文件必须 0，且不许再出现 `ASSETS = {`。这条同时防回退：谁把表抄回去，测试与 toollint 双红。

反证也做了：真实 `bpy` 下不跑（本机没有 Blender 会话），但桩跑打印的路径与 JSON 逐字一致，说明数据链是通的；真正的等价性靠「零语义改动」——逻辑一行没动，只把 `cfg = ASSETS[a.asset]` 换成 `cfg = _cfg(a.asset, "anim")`。

## 四、余下 59 处：按「改法是否安全」分三档

| 档 | 文件（处数） | 怎么处理 |
|---|---|---|
| **能安全搬**（同一模式：每件一行的表） | `joints_symcheck`(5)、`asset_facing_sheets`(4)、`vtabs_config_check`(5)、`uv_hot_check`(2) | 同 Tripo：抽成 JSON，逐条快照；**但这些是检查件**，改错会让某件资产静默逃出检查，所以每件都要在真数据上跑一次读数对比 |
| **该改成「从 status 派生」** | `dimension_check`(2)、`render_registry_check`(1)、`tab_insights_check`(1)、`v3d_check`(1)、`vmode_check`(1)、`viewer_a11y_check`(1)、`viewer_contract_check`(1)、`variant_redesign_check`(1)、`variant_selection_check`(1)、`parts_tab_check`(1) | 这些是「对某件资产断言某事」的单点检查，硬编码等于**新资产永远不被检查**。正确动作是遍历 `status.json` 的资产，对缺数据的件打 `SKIP` 而不是不出现 |
| **该整体退役或归档** | `batch_shots_backfill`(16，一次性补图作业)、`inspect_koharu`(3)、`hy31_bind_lab`(2)、`graft_summary`(2)、`fix_joints_sym`(1) | 一次性作业跑完就该走，留着只是「历史命令」；名单里那串历史产物名正是证据。退役要在 `docs/016` 记一笔，不是直接删 |

`batch_shots_backfill` 占 16 处、且注释里写明「2026-12-05 补 9 件缺底图」——若那批补完，它整个文件都该退场。这条留给下一次确认（需要看读数里 9 件的底图是否齐全）。

## 五、验收

- `toollint/hardcoded-asset-name：新增 0 / 存量 59`（77 → 59；Tripo 两文件清零）
- `toollint/index：253 个脚本 / 未挂 0`（新增 `tripo/tripo_pipeline.py` 已挂 `016`）
- 回归 215 → **221**（新增 `TestTripoPipelineConfig` 6 条）
- `table --check` 0 块 / `docs_lint` 0 问题
