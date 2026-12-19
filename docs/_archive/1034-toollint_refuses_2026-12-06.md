# toollint 的两条「检查器没跑成」不再算合格（2026-12-06）

> 一句话：`_buckets()` 吞 `import` 失败后把工具全算进「独立/库」，`check_blender_dep()` 吞 `import` 失败后返回空列表——前者打印的计数是错的但看着正常，后者直接打印「分叉 0」= 合格；这两处连同「找不到 016」一起改成 **rc=2 拒绝执行**。
> 服役：证据
> 来源：本机实测（`toollint` 真跑 + `test_regression.TestToollintRefusal` 4 条）
> 状态：已落地

## 一、形态

P4 要收的不是「抛异常」，而是**异常被吞掉之后语义反转**：

| 位置 | 拆前 | 反转成什么 |
|---|---|---|
| `_buckets()` `except Exception: tools = set()` | `rigcheck_tools` 导入失败 | 66 个工具全落进「独立/库」，打印「278 个脚本（工具 0 / 独立 …）」——计数错得离谱，但格式完全正常，没人会怀疑 |
| `check_blender_dep()` `except Exception: return [], [], 0` | 同上 | `TOOLS.runner` 与 `import bpy` 的宿主分叉「0 处」= 合格；实际一条都没比过 |
| `check_index_coverage()` `res["error"] = "找不到 016"` → `rc = 1` | 没有 016 | 1 是「有违规」，但事实是「无从判覆盖」——两种不同的坏混在同一码上 |

## 二、改法

- 新增 `CheckUnavailable(RuntimeError)`：规则所需输入不在盘上 / 导入失败 → 该规则**没有资格**判合格。
- 两处 `except` 改为 `raise CheckUnavailable(...) from e`（原因带类型，进输出）。
- `run()` 逐处 `try/except CheckUnavailable`：打印「× …（拒绝判合格，rc=2）」、`rc = 2`，并且**不再打印那条看似正常的统计行**（打印了就等于告诉人「分叉 0」）。
- `check_index_coverage` 的 `error` 分支 `rc=1 → 2`（缺 016 与「覆盖 0」不是一回事）。

## 三、为什么是 2 而不是 1

仓库铁律：`2 = 拒绝执行`。1 表示「检查跑了，发现违规」；这里是「检查没跑成」，两者对下游的含义不同——`run.py` 的 `check` 分派与 CI 都按 `rc≥2` 拦，1 会被当成普通红项而丢掉「为什么没跑成」的语义。

## 四、验收

- 正常路径不回归：`toollint/index：278 个脚本（工具 66 / 独立 85 / 库 54 / 测试 73）/ 未挂 0 / 临时 0`，与改前同一口径（工具数从 56 变 66 是并行会话新登记的 `fbx_to_obj` 等，不是本改动）。
- `TestToollintRefusal` 4 条：
  1. `_buckets` 在 `rigcheck_tools` 导入失败时**抛** `CheckUnavailable`（不再返回 `set()`）；
  2. `check_blender_dep` 同样抛；
  3. 正常导入时 `_buckets` 把登记工具算进 `tool` 桶（不被拒判误伤）；
  4. `run(tmp_root, HERE)` 在没有 `docs/` 的树上返回 2（端到端：拒判真的传到退出码）。

## 五、索引生成的坑（本轮实测，写进流程）

`table --write` 数的是**工作树**里的脚本，而 CI 数的是**已提交**的树。并行会话留下未跟踪的新脚本（本轮是 `part/part_split.py`）时，本地生成 285 行、CI 算出 283 行 → 生成块必红，且本地 `--check` 是绿的（两边都看工作树）。

**顺序只能是：先把工具仓提交干净（或确认没有未跟踪 `.py`），再 `table --write`，再提交主仓索引。** 本轮已按此重生成并对齐 `ed86291`，重触发 run `47594101715` 绿。

## 六、下一批候选

- `toollint` 其余 `res["error"]` 分支（规则 18 的 `icov["error"]` 已升 2；`scripts-increment` 的 import 失败还没处理）。
- `viewer/viewer_serve.py` 41 处 `except Exception`：多为请求级降级（单请求 500 可接受），但要把「启动期失败」与「请求期失败」分开，前者必须拒绝启动。
- `infrastructure/registry/status_scan.py` 14 处：快照生成的兜底，需逐个判「降级是否改变了判词」。
