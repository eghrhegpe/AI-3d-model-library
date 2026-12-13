# 1179 迁移第二步：bind_contract 并回 riglib，9 条快照 0 diff

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：删掉第二个内核，几何口径回到唯一实现。行为逐字未变——`ALL_IDENTICAL True`。

## 1. 删掉什么

`bind/bind_contract.py` 自建的五个几何函数，全部改调 `riglib`：

| 旧（私有） | 新（内核） |
|---|---|
| `_mats(rig)` | `riglib.pose_snapshot(rig)` |
| `_mdiff(a,b)` | `riglib.mat_diff(a,b)` |
| `_eval_co(ob)` | `riglib.world_co(ob, dg)` |
| `_rest_co(ob)` | `riglib.xform(ob.matrix_world, riglib.rest_coords(ob))` |
| `_reset(rig)` | `riglib.clear_pose(rig)` + `view_layer.update()` |

`riglib` 为此新增两个函数（都是判据类工具的真正公共需求，不是给单个脚本开后门）：

- `pose_snapshot(arm)` — 整骨架 4×4 世界矩阵快照；
- `mat_diff(a,b)` — 最大绝对元素差。

另外修了一个真实缺陷：`bind_contract` 原先没有把自身目录加进 `sys.path`，在 Blender 里 `import riglib` 直接失败（`riglib=None`）。已补 `sys.path.insert`。

## 2. 验收：9 条快照逐字比对

基准为重构前冻结的 `_rigcheck/.work/gate_snapshots/*.json`，逐字段递归 diff：

| 用例 | diffs | verdict |
|---|---|---|
| `rig_a2` | 0 | `FAIL_DEAD_GROUP` → 同 |
| `rig_a3` | 0 | `OK` → 同 |
| `rig_a3_noallow` | 0 | `FAIL_FOREIGN_BONE` → 同 |
| `con_a2` | 0 | `FAIL` → 同 |
| `con_a3` | 0 | `OK` → 同 |
| `cov_a2` | 0 | `OK` → 同 |
| `cov_a3` | 0 | `OK` → 同 |
| `sem_a2` | 0 | `FAIL_SEMANTIC` → 同 |
| `sem_a3` | 0 | `OK` → 同 |

`mean_mm`、`p95_mm`、`bad_ratio`、`no_bind` 明细（`expected/moved`）全部数字未变。

## 3. 刻意没有统一的一处

`IK_FK` 仍保持手工 `pb['IK_FK']=1.0` + 单次 `view_layer.update()`，**没有**改用 `riglib.fk_mode`。

理由：`fk_mode` 做两次 `update()`（Rigify 的 IK_FK 是性质驱动，第二遍才生效），换上去大概率会改变实测数字——那是**行为改变**，不是等价重构，必须单独验证一轮（改前/改后各跑一遍快照，看差异是「更正确」还是「只是不同」）。这一步留作独立候选，不混进等价性验收。

## 4. 收益与剩余

- 收益：`bind_contract` 从「第二个内核」降为「一个判据」，几何口径全仓唯一（17 个脚本 + 本工具同一套）。
- 剩余：判词仍是平铺 `FAIL_*`、输出仍是各写一行、规则仍硬编码。这三项属于迁移第三步，未动。
