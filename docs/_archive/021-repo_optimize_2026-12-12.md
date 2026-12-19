# 021 · 从摸排到动手：四项收敛，854 → 839

> 摘要：摸排列出的五条候选里，**探针归位、旧快照删除、arg 副本收敛**三条已落地，顶层脚本 854 → 839，完全重复函数 60 组 / 174 个副本，>3 行的只剩 10 组
> 服役：现役
> 来源：本仓实改（2026-12-12，承接 docs/020）
> 状态：12-12 建

图：`opt_batch.png`

## 一、20 个旧批探针归位 `probes/`

顶层 `probe_*.py` 34 个里，`probes/` 目录早在 b30 之后就成了新家（b30–b39 都在里面），但 b15–b29 那批还留在根。按「是否还有外部依赖」筛：

| 类别 | 个数 | 处理 |
|---|---|---|
| 只被 `rigcheck_tools.TOOLS` 登记一次 | 19 | 移 `probes/` |
| 被 `tests/` import | 2（`probe_catalog`、`probe_policy`） | 留根 |
| 活跃工具（`probe_deform` 31 处、`probe_glb` 4 处） | 2 | 留根 |
| 被基线脚本点名（`open_ww_baseline` 等 7 个） | 7 | 留根 |

移走的 20 个只改了 `TOOLS` 的 `file` 字段；`probes/` 未被 `.gitignore` 覆盖，`git mv` 直接生效。

**顺带撞出一个被判据挡住的真问题**：`tests/test_tools_api.py` 原来钉的是「索引总数 ≈ 根目录 py 数，误差 ≤3」。探针搬走后索引仍是 854、根目录 837，这条就红了——但索引没错，是判据把「根目录」当成了「全部目录」。改成两条真判据：

- 索引数 ≥ 根目录数（不再冒充精确等号）
- `TOOLS` 每条 `file` 必须真存在（**幽灵条目才是要防的**，与目录结构无关）

## 二、删 `_b4old_script_snapshot.py`（178 行）

它是 `infrastructure/inventory/script_snapshot.py` 的 v0 备份：docstring 逐字相同，只少一个 `_parse_all`，`readout_snapshot` 40 行是两份完全重复中最大的一组。文件本身在 `.gitignore` 里、从未入库，所以只需从 `open_ww_baseline.FROZEN` 摘掉为它留的训练位。

## 三、`arg()` 副本收敛到 `core.cli.opt`

25 个脚本各带一份同样的 argv 取参器：

```python
def arg(name, default):
    for a in argv:
        if a.startswith(name + "="):
            return type(default)(a.split("=", 1)[1])
    return default
```

`core/cli.opt` 早就有同一逻辑，且 `eq=True` 分支的 docstring 原话就是「skirt 族那批」——**这份副本就是它的前身**。`opt` 还多一条「default 为 None 时不崩」，比副本稳。

改 14 个（5 行 → 1 行），剩 11 个未动，两类原因：

| 未动原因 | 个数 | 文件 |
|---|---|---|
| 无 `sys.path.insert`，不保证能 import core | 10 | `cloth_bake`、`skirt_cloth_ref`、`skirt_phys_probe`、`skirt_pose_shot`、`skirt_push_panel`、`skirt_shape_probe`、`skirt_spring_probe`、`skirt_waist_profile`、`vrt_calib`、`cloth_bake_ssd`（未入库） |
| 混着兄弟会话的在改内容 | 1 | `cloth/cloth_sim.py`（layer2/selfcol 42 行） |

等价性：15 个文件 `py_compile` 全过；`opt(eq=True)` 对 `TAG`/`DEG`/`RL`/缺省键四种输入抽查与旧版一致。

## 四、账面变化

| 指标 | 前（docs/020） | 后 |
|---|---|---|
| 顶层脚本 | 854 | 839 |
| 顶层总行数 | 186108 | 184805 |
| 完全重复函数组 | 60 | 60（口径修正，见 022） |
| toollint `scripts-increment` | 33 | 13 |
| `TOOLS` 条目 | 577 | 581（兄弟会话新增 2 + 本轮不收） |

`TOOLS` 里落在 `probes/` 的登记从 8 条增到 28 条，**幽灵条目 0**。

## 五、还没动的

- **`skirt_*` 46 个 / 7782 行**：兄弟会话正在写 `skirt_route`/`skirt_overlap`/`skirt_vol`，动它会撞车，等他们收口
- **`reports/` 846MB / 5143 文件**：被 ignore、不进库，但占盘；`fixtures/` 280M 是测试夹具不能删，`legacy/` 111M 可压
- **`core/owner.py` 曾被误判为死**：本轮复查发现 `probes/probe_b35…b39` 有 4 处在 `from core.owner import`，只在根目录 grep 会漏——**「0 引用」的结论必须按全仓算，不能只扫一层**
- **测试覆盖 45%**：382/854，仍是最大的一块，但加测试不改代码，优先级低于减总量
