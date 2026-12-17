# 测试/提交门禁、性能与运行环境真相合卷（919、1044、1094、1196、1203、1205，2026-12-06～12-15）

> 一句话：CI 从只跑 1 个测试文件改为 `unittest discover` 全量 673 条；`testrun`/`smoke_start` 两条闸互补（三态分流 + 每文件独立子进程 + `--staged`，修 8 个文件 117 条断言被 `PASS_INLINE` 假绿）；`table --write` 213→107.7s（`--only` 单块 18.5s）、pre-commit 41–49→12.8s（判据一处未改）；「本机没 Blender」是 `which` 错判，真路径 `~/dev/_tools/blender-5.2.5-linux-x64/blender` 并在 `status` 打 `BLENDER` 行；无骨架 GLB 的 shots 假失败两 bug 修掉（`NoArmature`/`measure_dir` 反推 stem）。
> 服役：证据
> 来源：919、1044、1094、1196、1203、1205 共 6 篇；原件已入 `_archive/` 保号。
> 状态：各篇落地时间见下表；pre-commit 剩余三项要动判据的提速选项未获批；`shared_check` 只覆盖绑定核心 20 项。

## 一、六件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1044 | CI 跑全测试 | `ci.yml` 回归原写死 `tests/test_regression.py`（1 文件/290 条），另有 82 文件/383 条从不执行；改 `python -m unittest discover -s . -t . -p "test_*.py"`，本机 673 条 OK/60.4s；加 `TestCIGateRunsAllTests` 守 `ci.yml` 含 `unittest discover`；坑：`unittest discover` 不认裸 `def test_*`，测试文件头注释说「可以 discover」与闸门实际不一致 |
| 1094 | 自检台只认行为 | 三条排版敏感断言改行为判（`test_verdict_audit` 改 `dead_labels`、`test_status_refresh_rc` 改超时分支正则、`test_viewer_nogl` 改邻近正则）；`test_deliver_rc` 补 `split/split_gate.py` 桩与 `SPLIT_FAIL` 专属场景（rc=1、无 asset.json、结构闸未调用）；`skillxref` 补 `STAGE_UNKNOWN` 判词表、删过期「拆件闸未接」节；`selftest` 把缺 bpy 单列「缺依赖未跑」不再计入分母；坑：`pkill -f viewer_serve.py` 杀自身，改 `"[v]iewer_serve"` |
| 1203 | 测试与启动门禁 | `testrun` 管模块内断言（unittest / pytest 裸函数 / 无守卫脚本式子进程三形态，每文件独立子进程+超时；`--fast`/`--known-fails`/`--staged` 约 4s 接 pre-commit）；`PASS_INLINE` 不算真断言；2026-12-15 修 `_judgement_counts` 假绿（造夹具 `V()/png()/case()` 与 `rebind_snapshots` 被当判据入口，8 个文件 117 条断言被绕过 → module 侧 strict 判据入口，全量 534 文件无 NOTEST，成本 +2.4s）；`smoke_start` 只判导入期错误（缺参/SystemExit/业务失败算过，超时记 SLOW）；首跑 py 112（0 错）、修过的 blender 30（0 错）；坑：`.pyc` 复用假红要 `rm -rf __pycache__` 或 `python3 -B`；协作规范：提交前查 `git diff --cached --stat`/`MM`，必要时私有索引 `GIT_INDEX_FILE` 绕开他人暂存 |
| 919 | `table --write` 增量 | 213s→107.7s：`--only BLOCK`（`docs-index` 18.5s）、`_LazyTruth`（省 9.75s）、`--skip-pointer`、指针扫描合并正则（122s→3.1s，1138 名×599 篇旧实现命中 329 处、新实现分歧 0）；口径刻意不动：`docs-index` 仍只读 HEAD blob、`src:` 计数与表格行两套计数未动；`--write` 自查到未提交文档会明示「INDEX 只描述 HEAD，先 commit 再跑」；块级源指纹未做（`tool-index` 56s 仍在） |
| 1205 | 提交闸门性能 | pre-commit 41–49s→12.8s、闸门墙钟 7.6s：根因 `registry.tracked_texts` 用 `git cat-file --batch` 灌 1,150 行 HEAD:path 一次 58.7s；修 HEAD 键磁盘缓存、`gate_cache` 落盘漏传 `paths` 致命中率恒 0、七段并行+原子落盘（`PRECOMMIT_SERIAL=1` 保留串行）、`_ast_facts` 合并 parse/walk（11.5→0.70s）、`_LazyTruth`（7.9→0）、`facts_*` 缓存（toollint 5.1→0.26s）、`ls-files -s` sha 缓存（6.3→0.62s）；坑：`git grep` 必须 `-c core.quotePath=false`（否则中文路径 C-quote 漏 5 篇）；被否想法：单进程编排省不到 2s、`PRINT_RE` 手写不等价（21 文件翻转）已撤、规则路径缓存零收益；smoke 7.6s 是 6s 超时窗口地板；三项改判据提速未获批 |
| 1196 | Blender 环境真相与假失败 | ENV 列表从头只有 `vm` 一台、零次 switch，「设备锁没了」实为 Cloud 端任务只挂云主机；`which blender` 为空但 `~/opt/.../blender` 一直在（`blender_path.py` 自 12-06 已探测），连续五轮文档继承错判；`run.py status` 增 `BLENDER` 行；首次 `shots --fast` 端到端 13.1s、CLAY 读数 87.0/14/0.64/19/154.5 与离线回填一字不差；修两 bug：`measure_dir` 按目录名拼 stem 失败应反推 `*_front.png`、`pose_hash` 用 `SystemExit` 无骨架时整只 Blender 退出 → `NoArmature(RuntimeError)` + sidecar `pose_state`（`hashed/no_armature/unavailable`）；Blender 迁 `~/dev/_tools/` 留软链、探测排 `~/opt` 前、README 自解释、`AGENTS.md` 加路由行 |

## 二、两条主线

1. **闸门不许假绿也不许假红**（1044、1094、1203、1205）：CI 全量 discover、`PASS_INLINE` 判据入口收紧、排版断言改行为、`smoke_start` 只判导入失败并把 SLOW 单列、缺 bpy 单列未跑、`.pyc` 假红与共享索引回退给出固定动作。
2. **变慢与「没有环境」都要查到根因**（919、1205、1196）：`re` 512 模式缓存被 1138 个模式击穿、`gate_cache` 少传参数命中 0、HEAD blob 重复拉取；Blender 用 `run.py status` / `try_find()` 不用 `which`，无骨架件在 shots 链是合法输入。

## 三、验证与遗留

- 验证：`unittest discover` 673 OK（60.4s）；`selftest` 126/126 + 2 缺 bpy 单列；`test_deliver_rc` 8 场景、`test_skillxref` 5 项；`testrun` 全量 534 文件无 NOTEST；`table --write` 指针对照 0 篇分歧；pre-commit 三份输出 diff 为空 + rc 相同；`shots --fast` 13.1s + SELFCHECK PASS + CLAY 可复现。
- 遗留：CI 未查测试用例级重复、`doctor` 不进 CI（设计）；`--known-fails` 基线写在脚本里不随仓库；`table --write` 块级指纹未做、`tool-index` 仍 56s、`docs-index` 不渲染未提交文档；pre-commit 剩余地板 7.6s 与三项需改判据选项未批；`shared_check` 只覆盖 20 项、`_rigcheck` 全目录未收编多；`bind_gate`/`runtime_accept` 的 `/tmp` 默认仅 WARN；并发会话抢 HEAD 只能缩小窗口不能根治。

## 四、原件索引（`_archive/`，保号留档）

- [919-table_write增量与指针扫描_2026-12-15.md](_archive/919-table_write增量与指针扫描_2026-12-15.md)
- [1044-ci_runs_all_tests_2026-12-06.md](_archive/1044-ci_runs_all_tests_2026-12-06.md)
- [1094-自检台只认行为不认排版_2026-12-06.md](_archive/1094-自检台只认行为不认排版_2026-12-06.md)
- [1196-blender_env_truth_and_false_failures_2026-12-09.md](_archive/1196-blender_env_truth_and_false_failures_2026-12-09.md)
- [1203-测试与启动门禁.md](_archive/1203-测试与启动门禁.md)
- [1205-提交闸门性能_2026-12-15.md](_archive/1205-提交闸门性能_2026-12-15.md)