# 工程缺陷登记：闸门自己没跑成，是最贵的一类红（2026-12-11）

> 一句话：**这个仓不缺判据，缺的是「判据有没有真的跑成」这一层**——两条闸门在 HEAD 上一个直接崩、一个红 16 条，而三处对外数字（README / 016 自动计数 / 实测）互相对不上。
> 服役：证据
> 来源：2026-12-11 16:20–17:10 全仓实测（主仓 `595b62e` / 工具仓 `73421e8`），不是文档转述
> 状态：D-01~D-03 已修（工作树，未提交）；D-04 起按序待办

## 一、快照与口径（17:06 快照，主仓 `595b62e` / 工具仓 `73421e8`）

先钉锚。同一棵树在 70 分钟里被我数到四次不同值：**1124（16:22）→ 1127（16:44）→ 1129（17:06）→ 1133（17:29）**。
所以下面每个数字都带取法；**不带 HEAD 的「脚本 N 个」第二天就是错的**，本文各节因此各自标时刻，不做互相引用。

| 量 | 值 | 取法 |
|---|---|---|
| 顶层 `.py` | **1129 个 / 216,101 行** | `ls _rigcheck/*.py`；行数逐文件 `splitlines()` |
| 编排台账 | **397 条** | `rigcheck_tools.TOOLS` |
| 未收编 | **434 个（38.4%）** | `toollint/tools-registry` |
| 坏 entry | **36 个**（其中 32 个统一填 `main`） | 同上 |
| 疑似重复 | **36 个** | 同上 |
| 测试件 | **319 件 / 1,706 个 `test_` 方法** | 根级 `test_*.py` |
| `core/` 包 | 27 文件 / 2,655 行 = **1.2%** | `find core -name "*.py"` |
| `run.py` | 6,447 行 / 97 子命令 / `main()` 单函数 1,055 行 | `add_parser(` 计数 + AST |
| docs | 431 篇 / 41 MB | `ls docs`；`du -sh` |
| git 仓 | **6 个** + 3 个 upstream 克隆 | `find -maxdepth 4 -name .git` |
| 命令行约定 | 446 处摸 `sys.argv`，只 231 个用 `argparse` | 行首匹配 |

## 二、P0：本次已修

### D-01 台账一条 `runner: "data"` 让 toollint 崩在最后一步

- **症状**：`toollint` 打印完全部检查行后抛 `ValueError: 未知 runner 'data'`，退出码是 traceback，读起来像「有违规」，实际是「没跑成」。
- **根因**：`pose_golden` 指向 `fixtures/pose/golden_lian.json`（纯数据基准，只有 `digest` 有用），但 `rigcheck_tools.ALIASES` 没有 `data` 键；`runner_kind()` 按设计 raise，而 `check_blender_dep()` 没接。
- **修法**：`ALIASES` 增加 `"data": "none"`（语义=run.py 不直接调用），与既有 `blender+python` 别名同一处理路径。
- **验证**：`python3 _rigcheck/toollint.py; echo $?` → `rc=1`，末行 `toollint：FAIL`（判词），`toollint/blender-dep：台账宿主声明分叉 0`。

### D-02 「未知 runner」应当 rc=2 拒判，不是 traceback

- **判据来源**：`CheckUnavailable` 的既有注释——「检查器自己没跑成必须 rc=2，不能是 0」。
- **修法**：`check_blender_dep()` 内捕获 `ValueError` → 抛 `CheckUnavailable`（点名是哪条台账），`run()` 已有分支把它翻成 `rc=2 + 拒绝判合格`。
- **验证**（注入式，不改文件）：临时往 `TOOLS` 塞一条 `runner="zzz"`，`check_blender_dep` 抛 `CheckUnavailable`，消息含台账名与合法词表。
- **回归**：`tests/test_tool_registry.py` / `tests/test_tools_api.py` / `tests/test_toollint_test_exit.py` 均 rc=0。

### D-03 docs_lint 16 条 → 0 条

| 组 | 条数 | 处置 |
|---|---|---|
| 编号 `1071` 撞号 | 1 | 无资产依赖的 `1071-viewer_force_refresh_nonblocking_2026-12-06.md` 改号 `1084`，H1 + INDEX + 5 处裸引用同步 |
| 裸编号 `1071` 歧义 | 4 | 全部落在 `2026-12-08-viewer_hub.md`，改 `1084` |
| `.work` 临时读数死指针 | 10 | 逐行自陈（`读数已转述；.work 是临时区，按 docs/219 料不进库`）——原文读数已随 `.work` 清理，无法改指活件 |
| `reports/mouth_chart_diag.json` | 1 | 该行另有一枚 reports 指针，改用**点名式集合自陈**（两枚都点名） |

- **验证**：`python3 _rigcheck/infrastructure/docs/docs_lint.py .` → `docs-lint：0 个问题 / 3 条提醒`，`rc=0`。

> 改号不是「改个数字」：`docs/1072`、`1073`、`1076` 里 5 处 `docs/1071` 指的是 **viewer** 那篇，不同步就会静默指到骨骼那篇——**撞号的红，靠是把引用一起改掉才消，光改名会把它变成不报错的错**。

### D-04 台账 `entry` 只能填真子命令：词表收成一个实现 + 单测兜写入端

**症状**：36 条 entry 不是子命令（30 个 `main`、2 个 `-`、2 个 `none`、1 个 `inside-parity`、1 个 `run`）。下游（`code_index` / `script_inventory` / `refgraph`）据此判断「这个脚本有没有入口」，于是它们读到一个**看起来有、实际不存在**的子命令。

**根因不是数据，是两份判据**：
- `toollint` 用 `re.findall(r'add_parser\(\s*"([A-Za-z0-9_]+)"')` —— **不认连字符**
- `run.py` 的 skillxref 用 `re.findall(r'sub\.add_parser\("([a-z][a-z0-9_-]*)"')` —— **不认 `add_parser` 前不是 `sub.` 的写法**

两份都错得不一样。实测代价：`rebuild-lian`、`coverage-lian` 是**真子命令**，前者被 toollint 当成不存在，后者连名字都查不到。

**修法（三层）**：
1. 新 `infrastructure/registry/subcommands.py`：读 `run.py` 的 **AST**（不是文本正则）建表——`x = *.add_parser("名")` 绑变量、`x.set_defaults(func=cmd_y)` 绑处理函数，逐函数按 `(lineno, col_offset)` 走（第一版用全局表，`g`/`s`/`b` 这些变量名复用把 98 个子命令撞成 86 个）。手写分派的 `raw` 显式补进 `SPAWN`。
2. 两个消费方改同一实现：`toollint.check_tools_registry()` 与 `run.py` skillxref 都调 `subcommands.names()` / `check()`。`check()` 只认三种值：**专用子命令名 / `raw` / `None`**（`raw` = 无专用子命令但 `run.py raw <键>` 能直跑；`None` = run.py 不直接调）。
3. **写入端**：`tests/test_subcommands.py` 把「台账 400 条 entry 全部通过 `check()`」和「`raw` 只挂在 python/blender_* 的 runner 上」写成断言。手改 `rigcheck_tools.py` 写个 `"main"`，跑一次 `selftest --only subcommands` 就红，不用等 toollint 那 40 秒。

**数据校正（36 条）**：能唯一派生到专用子命令的写子命令名（`part_retarget → retarget`、`coverage_lian → coverage-lian`）；其余可直跑的 32 条写 `raw`；4 条 lib/none（`pose_golden` / `weight_ops` / `joint_prior` / `hair_arc`）写 `None`。

**验证**：`toollint/tools-registry：坏entry 0`；`tests/test_subcommands.py` 18/18；`test_tool_registry` / `test_tools_api` / `test_code_index` / `test_refgraph_liveness` 全 rc=0。

> 这条修的时候正在被验证：改到一半，另一个会话又新加了 `axis_guard` / `test_axis_guard` / `coverage_lian` 三条 `main`。**同一个错误在 20 分钟里复现了 3 次**——所以修的不是那 36 条数据，是那条允许写 `main` 的路。


## 三、P1：待办（每条给复现）

| ID | 现象 | 复现 | 现在退出码 |
|---|---|---|---|
| D-05 | 422 个脚本未收编，其中 33 个疑似重复 | `toollint/tools-registry` 行 | 1 |
| D-06 | README 写 `120+ 脚本`，016 自动计数 1124，实测 1129 | `head -1 _rigcheck/README.md`；`grep auto:tool-count docs/016-*.md` | — |
| D-07 | `_rigcheck/tests/` 8 个 `test_*.py` 无人执行（含 12 KB `tests/test_gate_regression.py`）——**已修**：`selftest` 收进来，接进当天就红了一条真缺陷（D-15） | `grep -rn '"tests"' _rigcheck/run.py`（原无命中） | 0 |
| D-08 | `run.py` 97 子命令里 86 个不在 `docs/001`；`main()` 1,055 行 | 子命令名与 001 全文求差 | — |
| D-09 | 1129 个文件平铺，唯一包 `core/` 占 1.2%；446 处手摸 `sys.argv` | 见上表取法 | — |
| D-14 | ~~`coverage-lian` 宿主声明分叉~~ → **误判，已撤销**（详见 D-14′） | 见下 |

### D-14′：一次「读一遍 import 就下结论」的自我否证（2026-12-11 17:5x）

我先前记的 D-14 是：`cmd_coverage_lian` 用 `sys.executable` 起一个 `import bpy` 的脚本，所以「当下必
`ModuleNotFoundError`」。**这个判断是错的**，错在我只 grep 到 `import bpy` 就推行为。

真实现场：`tools/geometry/coverage_lian.py` 是**双模**——
- 外层（普通 python）：读 `asset.json`、起子进程、出表；
- 内层（`blender -b --factory-startup -P <本文件> -- <blend> --facts`）：`main()` 在 argparse **之前**
  拦 `--facts`，只有这条分支才 `import bpy`。

所以 `runner="py"` 是对的，`sys.executable` 也是对的。错的只有判据：`toollint` 拿「文件碰不碰 bpy」
和「runner 是不是 blender_*」硬比，**双模脚本在这条判据下必然被误报**。

修法（不是加白名单）：`toollint._self_spawns_blender()`，AST 找一处 func 链以 `subprocess.` 起头、
实参里同时有 `-P` 常量与 `__file__` 引用的调用。三件齐才算双模，缺一件照样报分叉。
`tests/test_toollint_dual_host.py` 6 项：三件齐 / 无 spawn / 无 `-P` / `-P` 传别人文件 / 真件 / 整树名单，
其中「无 spawn 仍判分叉」是防止这条例外退化成豁免名单的负向用例。

| 闸门 | 结果 |
|---|---|
| `toollint` 宿主分叉 | **1 → 0**（`import bpy 未进台账 227` 只报数，原样） |
| `test_toollint_dual_host` | 6/6 |
| 全闸红项 | 13 → 12 |

**这条比它原本要抓的 bug 更值钱**：`import bpy` 只证明「某条分支会用到 bpy」，不证明「入口就要 bpy」。
把静态可观测的东西（有一行 import）当成行为结论（跑起来会炸），和 README 写「120+ 脚本」是同一类错——
**都是拿旧快照当现状**。


### D-15：21 个 Blender 调用点会让「脚本炸了」变成「退出码 0」（**结局见 §八：20 分钟内被并发会话扫完，44 点 0 缺**）

`test_gate_regression.t_all_callers_flag`（12 KB，此前从未被执行过）断言的是一条真纪律：
每个 `subprocess` 起 Blender 的调用都**必须**带 `--python-exit-code <n>`，且排在 `-P` **之前**。
不带它，Blender 里那段脚本抛异常，进程照样 `rc=0`——**闸门把「炸了」读成「全绿」**。

接进 `selftest` 后当场红，实测 **14 个文件 / 21 个调用点**：

| 文件 | 点数 | 文件 | 点数 |
|---|---|---|---|
| `tests/test_pose_negative.py` | 4 | `run.py`（引擎自己） | 2 |
| `arm_sweep.py` | 2 | `tools/geometry/coverage_lian.py` | 2 |
| `pmx/pmx_band_run.py` | 2 | `asset/asset_perf.py` / `tools/gate/postbuild_gate.py` / `probes/probe_batch10_equiv.py` / `seam/seam_relax.py` / `infrastructure/ci/smoke_start.py` / `tests/test_pose_canonical.py` / `uv/uv_regen.py` / `uv/uv_swap.py` | 各 1 |

**为什么没有当场扫掉**：补这个 flag 会让一批**现在报绿的产物开始报红**（这正说明它们一直是红的）。
它改的是全仓退出码语义，而这两个文件（`run.py` / `uv_*.py`）此刻有另一个进程在写。
21 处是机械改动，但「谁在什么时候承受这批新红」不是机械决定。

已知口径缺陷：该断言是对**源码文本**跑正则，会数进字符串/注释里的调用写法
（本轮我自己的测试夹具就被数了 2 处，已在夹具里补 flag 消除噪音）。



| ID | 现象 | 证据 |
|---|---|---|
| D-10 | 主仓根躺着 0 字节的 `0` 和 1,007 字节的 `--mm`（`> --mm` 手滑产物），白名单 `.gitignore` 让它们连 `git status` 都不出现 | `ls -la 0 --mm` |
| D-11 | pre-commit 默认是提示器：`TEST_GATE`/`INVENTORY_GATE` 默认 0，放行只需 `SKIP_PRECOMMIT=1`；已有 3 条绕过记录 | `_rigcheck/hooks/pre-commit`；`precommit_skips.log` |
| D-12 | 6 个 git 仓三层嵌套（主仓 > `_rigcheck` > `reports`），另有 3 个 upstream 克隆无 `.gitmodules` 无版本锁定 | `find -maxdepth 4 -name .git` |
| D-13 | `ACTIVE.md`（37 KB）当活性状态文件放在仓库根 | `ls -l ACTIVE.md` |

## 五、复现总表

```sh
python3 _rigcheck/toollint.py; echo $?          # 期望：判词 rc=1（有红）或 rc=2（拒判），不许 traceback
python3 _rigcheck/infrastructure/docs/docs_lint.py .; echo $?       # 期望：0 个问题 rc=0
python3 _rigcheck/run.py selftest --only toollint   # 台账相关定向回归
```

## 六、已知边界（不修的理由）

- **存量未收编 31 个不动**：docs/218 定的是「只罚增量不罚存量，冻结即止损」，一次清完会把当轮的判据网一起动掉。
- **1129 → 目标 ~300 的收敛是独立工程**：要按 6 个域（gate / probe / anim / uv / bind / viewer）搬包并留兼容壳，不能混在修闸门这一轮里做。
- **本登记只覆盖「能机器复现」的缺陷**：判据本身对不对（阈值、分档、容差）不在本表范围。

## 七、本次收口（2026-12-11 17:51，主仓 `a1f6437` / 工具仓 `7b7a69f`）

| 闸门 | 命令 | 结果 |
|---|---|---|
| toollint | `python3 _rigcheck/toollint.py` | **rc=1，末行 `toollint：FAIL`，12 条红，无 traceback**（D-01/D-02/D-04/D-14′ 消除：`坏entry 0`、`宿主声明分叉 0`） |
| 台账/盘上 | 同上 `tools-registry` 段 | 台账 **403** / 盘上 **1141** / 缺文件 0 / 未收编 **427**（约 37%）/ 疑似重复 33 |
| docs_lint | `python3 _rigcheck/infrastructure/docs/docs_lint.py .` | **rc=0，`0 个问题 / 3 条提醒`** |
| 生成块 | `python3 _rigcheck/run.py table --check --no-cache` | **0 个过期** |
| 建立新表 | `python3 _rigcheck/infrastructure/registry/subcommands.py` | **100 条子命令 + `raw`**（16:22 是 97，17:29 是 98，现在满 100），`bad_entry` 36 → 0 |
| 定向回归 | `test_subcommands`(18) / `test_toollint_dual_host`(6) / `test_tool_registry` / `test_tools_api`(8) / `test_code_index` / `test_refgraph_liveness` / `test_toollint_*` / `test_docs_lint_*` | 全部 rc=0 |
| 新入口（D-07） | `python3 _rigcheck/run.py selftest --only gate_regression` | **接进来即红**：`4/5 PASS（1 SKIP：缺 fixture 源，已按 docs/219 清理）+ 1 FAIL = D-15** |

**闸门修好的标志不是变绿，是红项开始说人话**——但「人话」也得复核。这一轮 `坏 entry` 归零后跳出来的
第一条红（宿主分叉）看着像真缺陷，追下去是**判据自己太粗**（详见 D-14′），于是下一轮修的是判据。
**红项从「假数据」到「真缺陷」到「判据误报」，三级都走一遍，才算把一条闸门调通。**

**提交本身也撞了三次。** 两仓 pre-commit 各拦一次（工具仓：`infrastructure/registry/subcommands.py` 直跑打印缺
`ensure_utf8_stdio`，自测 18/18 通过也照拦，因为那是「跑起来对不对」、这是「Windows 控制台会不会炸」；
主仓：生成块计数随工具仓 HEAD 变，必须先 `table --write` 再 `add`），
另有两次 `cannot lock ref 'HEAD'` —— 另一个进程在同一秒提交。**这就是并发仓库里「改完」和「入库」是两件事。**



> **并发现场**：这两小时里工具仓 HEAD 走了 `73421e8 → 242b981 → 269f07a → 9f5f180`，主仓 `595b62e → 10f8dad → 5f11ff1`；根级脚本 1124 → 1133。改号那一笔只被提交了一半——文件名进了 HEAD，H1 还是 `# 1071`，因为另一个进程在 `git mv` 与改 H1 之间提交。同一时间里，`main` 这个假 entry 又在新加的 3 个脚本上复现了一遍。**这两个现象都指向同一条纪律：状态类结论必须带 HEAD 与时刻，否则它只是某一秒的截图。**

## 八、D-15 的结局：20 分钟内被别人修完了

我登记 D-15 时数到 **21 个调用点缺 `--python-exit-code`**，并停下来说「扫不扫由你定」。
二十分钟后再数：**44 个调用点，0 个缺**。另一个会话按同一张清单扫完了，而且顺手把调用点从 21 增到 44。

这不能证明"不用管"——**恰恰相反**：如果那条测试没被接进 `selftest`，这次收敛不会留下任何证据，
下一个人只看得到"今天很绿"。**能看见 = 能被修；看不见 = 只能靠运气碰上一次人来修。**

同时清了本轮自身新增的欠账（`36143db`）：

| 项 | 处数 | 危害 |
|---|---|---|
| 直跑件缺 `ensure_utf8_stdio` | 4 | `✓⚠→` 撞 cp936，工具当场中断（docs/143 #6） |
| 测试 `__main__` 不传失败码 | 2 | 判据漂移时 selftest 判别力为零 |
| `raise SystemExit(字符串)` | 5 | 退出码是 **1**，而 `run.py` 只拦 rc≥2 → **deliver 假绿** |

## 八之二、D-16：同一个模块里把同名函数定义了两次（最贵的一条）

修 D-10 里那个「1 处 `clear_pose` 没传 `keep_mode`」时，顺手看了一眼 `riglib.clear_pose` 的定义，发现：

```
riglib.py:120   def clear_pose(arm, keep_mode=False):
riglib.py:854   def clear_pose(arm, flush=None):     ← 后来的这份赢
riglib.py:358   def render_still(outdir, tag, vname, scene=None):
riglib.py:1077  def render_still(scene, path):       ← 后来的这份赢
```

Python **不报错也不警告**，模块级同名函数后者覆盖前者。于是：

| 事实 | 数字 |
|---|---|
| `clear_pose(arm, keep_mode=True)` 调用点 | **46 处 / 25 个文件** → 全部 `TypeError: unexpected keyword argument` |
| `render_still(outdir, tag, vname)` 调用点 | **3 个涂色脚本** → `TypeError: takes 2 positional arguments` |
| 谁会看见 | 没人。当年 Blender 侧缺 `--python-exit-code`（D-15），异常退出码是 0 |

**这是本次审计里唯一一条「一大片功能整体失效且没有任何信号」的缺陷。**
anim 家族（anim_probe / anim_limits / anim_walkgen / anim_defect_export / anim_playback /
anim_rot_probe / add_island_bones / edge_weights / fix_weights…）全在这条上，
而它们此前每一个都显示「跑过了」。

修法：`clear_pose` 合成一份 `(arm, keep_mode=False, flush=None)`，参数取并集；
`render_still` 保留 `test_regression` 认定的 3 参规范形，窄接口改名 `render_and_save` 并同步 2 处调用。
新增 `tests/test_riglib_single_def.py`（6 例）：签名取并集、keep_mode 不碰模式、默认仍设 XYZ、
两个渲染接口分家、**全仓无「同名不同签名」的顶层 def**、以及负向用例
「`hair_bind.find` 那种同签名顺序重定义不算」——判据必须能区分这两种。

同期把 toollint 的双模判据升到第二版：`cmd = [..., "-P", os.path.abspath(__file__)]` 再
`subprocess.run(cmd)` 是更常见的写法，第一版只认「字面量直接当实参」，于是把
`hair/hair_wind_test.py` 这种真双模又判成了分叉（7 例全过）。

## 九、剩下 9 条红（19:0x 快照，工具仓 `dc99e89`）

这不是"没修"，是**待收敛台账**：每一条都有明确判据与计数，谁接谁往下走。

| 红项 | 计数 | 性质 |
|---|---|---|
| 新增未收编的根级脚本 | 113 | 登记债（本会话新增件为主） |
| `reports/` 根级新增散件 | 96 | 卫生（应进 `defect/part/<资产>/`） |
| Blender 路径旁路（唯一实现 `infrastructure/registry/blender_path.py`） | 10 | 复制口径 |
| 代码字面量写死资产名/服装名 | 10 | 改名即静默失效 |
| 读数含仓内绝对路径 | 17 | 换机即废 |
| ~~脚本读到从未绑定的名字~~ **已修 `b068e58`**：批23 重构把 `mm`/`MIN_EDGE` 搬进 `core.metrics`、`SWEEP_REV` 直接丢了，而 8 处仍在读旧名 → 这条工具「存在且不可用」 | 8 → 0 | **跑到即 NameError** |
| 静默吞未知异常 | 7 | 假绿 |
| 死兜底 `.get(k, {}).get(x)` / `seq[0] or cand[0]` | 35+ | 值为 None 时崩 |
| ~~`clear_pose` 未 `keep_mode=True`~~ **已修 `dc99e89`**（顺手挖出 D-16：同名双定义） | 1 → 0 | 四元数骨被改成欧拉 |
| 原子写临时名定值 | 1 | 并发互踩 |
| 未挂进 016 / 016 未覆盖 | 各 1 | 索引漏件 |




## 十、结构性分析：这里的问题不是 bug，是缺陷生产速率

### 10.1 一天的产量（工具仓 `2026-12-11 00:00` 起）

| 指标 | 值 |
|---|---|
| 提交 | **277 次**（约 14.6 次/小时） |
| 新增 `.py` | **243 个** |
| 新增/删除行 | **+42,148 / −8,061**（净 +34k） |
| 被改 ≥3 次的文件（返工热点） | `rigcheck_tools.py` **50** / `run.py` 19 / `infrastructure/ci/testrun.py` 18 / `riglib.py` 16 |
| 提交者身份 | 4 个（`doubao-agent` 208 / `x` 50 / `eghrhegpe` 10 / `rig` 9），无 `.mailmap` |

### 10.2 现在的存量

| 指标 | 值 | 折算 |
|---|---|---|
| 根级脚本 | **1,146**（217k 行） | — |
| toollint 判据 | **26 条** | **1 条判据管 44 个脚本** |
| 台账收编 | 404 | **65% 未收编** |
| 测试件 | 329 | **29% 有测试** |
| 顶层定义 ≤3 的文件 | 586 | **51% 是「一次性脚本」** |
| 有 `__main__` 的 | 755 | 66% |
| 命名族 | test 329 / skirt 35 / probe 33 / uv 26 / rig 25 | 无包边界，唯一 `core/` 占 1.2% |

### 10.3 五条失效通道（都用今天的证据填）

| 通道 | 机制 | 今日证据 |
|---|---|---|
| **A 判据写错** | 拿正则/文本扫描代替语义 | `toollint` 与 `run.py` 两份正则各错一半（不认连字符 / 不认 `add_parser` 前不是 `sub.`）；`import bpy` 被当成「入口要 bpy」；`t_all_callers_flag` 把测试夹具字符串里的调用也数进去 |
| **B 静默覆盖** | 同名定义、`except: pass`、缺退出码 | `clear_pose`/`render_still` 各两定义 → 46+3 处 TypeError；5 处 `SystemExit(字符串)` 退 1；7 处 `except Exception: pass` |
| **C 登记落后** | 实现比文档快，人补登记追不上 | README 自称 120+ vs 实测 1,146；113 个新脚本未收编；子命令一天内 97→100 |
| **D 结论无锚点** | 状态数字不带 HEAD/时刻 | 同一棵树 70 分钟内数到 1124/1127/1129/1133；`git mv` 与改 H1 之间被提交 → 文件名 1084 而标题还是 1071 |
| **E 并发无协议** | 多会话同改同提交 | 一小时 3 次 `cannot lock ref 'HEAD'`；`rigcheck_tools.py` 日改 50 次 = 单点冲突源；4 个 author 名指向同一批会话 |

### 10.4 容量判断：纪律没问题，判据的作用面不够

反证纪律很强：**0 个中大型函数完全重复**；`rigcheck_util` 52 个公开常量只有 1 个被重定义。
说明写代码的人是按规范走的。

真正的问题是：**1,146 个文件平铺、无包边界 → 没有「同一件事只有一个地方」的物理约束**，
于是命名族（`skirt_*` 35 个、`probe_*` 33 个）成了替代方案。命名族能表达分类，**不能强制唯一性**——
同名双定义、口径分叉、46 处调用撞签名，全发生在命名族的缝里，而 26 条判据管不到这些缝。

### 10.5 三条可证伪的预测

1. **未收编率不会低于 35%**：每新增 1 个文件就欠 1 条台账，而台账靠人手补；今天 243 个新件对应 113 条欠账（47%）。
2. **下一次并发事故会落在 `rigcheck_tools.py`**：它日改 50 次、是 404 条登记数据的唯一载体。冲突不会报错，
   会以「某条 entry 的 runner 变成另一个工具的值」这种**数据错乱**形式出现。
3. **未来的修复工时 70% 会花在「静默」类**（B 通道），而非「明显崩」类：因为明显崩的已经被 26 条判据筛掉了，
   剩下的都是退出码 0 的。

### 10.6 所以该改的不是规则数量，是三处结构

1. **拆 `rigcheck_tools.py`**：按域（gate / probe / anim / uv / bind / viewer）分片，每片一个文件，
   由一个索引模块聚合。消掉日改 50 次的单点，也消掉「数据错乱」型并发事故的面。
2. **收编自动化**：用 AST 取每个脚本 docstring 首句生成 `purpose` 草稿，人只审不改。
   现在 65% 的欠账不是「不想登记」，是「登记成本 > 写脚本成本」。
3. **静默统一入口**：所有失败路径强制走同一个 `emit_rc`/`fail_closed`，rc≥2；
   再加一条硬判据「模块内同名不同签」（今天已由 `test_riglib_single_def` 覆盖，应升进 `toollint`）。

**判据 26 条不是瓶颈，判据的作用面才是。** 一条判据管 44 个脚本，等于每个脚本有 2.3% 的表面积被机器看着。

## 十一、§10.6 第 2 条落地：登记成本降到「扫一眼就能贴」

| | 之前 | 之后 |
|---|---|---|
| `rigcheck_tools.TOOLS` 台账 | 404 | **552** |
| 新增未收编（scripts-increment） | 113 | **0** |
| 台账指向的文件缺失 | 0 | 0（测试件搬 `tests/` 后一度 8，已按新路径修正） |
| 全闸红项 | 13 | 剩 9~10（其余为卫生与口径类存量） |

做法：`run.py tools --draft` 生成可直接贴的条目——

- `purpose` ← docstring 首句；没有 docstring 的退到文件头中文注释（`chain_cov` / `shell_scan` 这类把用途写在 `#` 里）；
- `runner` ← 「碰不碰 bpy + 有没有 `__main__`」；
- `entry` ← 「run.py 哪个 `cmd_*` 提到这个文件」，**且子命令名要与文件名对得上**，
  对不上退回 `raw`（`rebuild-lian` 只是顺带调 `mesh_hygiene`，把它当入口等于说「跑 mesh_hygiene 就 rebuild 一遍」）；
- 推不出来的不猜：4 件既无 docstring 也无头部注释的，留空等一句人话（后来按代码补上了）。

**过程中自己踩了两次，都记在案**：

1. 先用 `lines.index("}")` 找字典收尾 → 插进了 `ALIASES`（第 68 行），把 4 条脚本条目塞进了 runner 词表。
   Python 不报错，`TOOLS` 长度不变，从 552 → 仍 548。改回 AST 的 `end_lineno` 才准。
   **「按文本找边界」这次是我自己的 A 通道错误。**
2. `toollint.run_fast` 用 3 元组解包命中项，而 `asset-name` 的命中是 4 元组 `(文件, 行, 名字, 字面量)` ——
   这条判据**一有命中就整条 lint 崩溃**，而崩溃的 rc=1 读起来像「有违规」，实际是「没判完」。
   与 D-01 同族：检查器自己没跑成，必须 rc=2 或至少别伪装成结论。已改成变长解包。

另：本轮期间另一个会话把 330+ 个 `test_*.py` 全部搬进了 `_rigcheck/tests/`（正是 D-07 那条的方向）。
我的三个测试原先用 `__file__` 的父目录当 `_rigcheck` 根，搬走后会静默退化成「只扫 tests/ 自己」——
**判据看着绿，实际什么都没看**。已改成「有 `rigcheck_tools.py` 的那一层」。

### 十一之后：D-18（本轮现场发现，未修）

`docs/_archive/INDEX.md` 的「全量清单」块**每几分钟被另一个进程重写一次，每次少 46 行**（423 → 378）。
不是 `run.py table --write` 干的：实测该命令打印「重写 0 个文档」，而 INDEX 同时掉了 45 行。
掉行直接让 `docs_lint` 从 0 变 45（每条都是「未收录进 INDEX 全量清单」）。
`git checkout -- docs/_archive/INDEX.md` 能立刻恢复到 0 问题，但几分钟后又会被冲掉。

**这条只登记不修**：重写方是并发会话的文档生成流程，改它的取数范围要动别人正在改的代码；
而且它现在**以「静默删行」的形式出现**——没有任何报错，`docs_lint` 只是变红，人会以为是自己的锅。
这正是 §10.5 预测 2 的形态：并发事故不报错，以**数据错乱**出现。

---

## 十二、§10.6 第 1 条落地：把「追加区」从 `rigcheck_tools.py` 里切出去

工具仓 `fd093dc` / `663795d` / `e98e5a4` / `64583bf`（2026-12-11 20:4x~21:0x，台账 552 → **554**）。

| | 之前 | 之后 |
|---|---|---|
| `rigcheck_tools.py` | 1,818 行 | **1,193 行** |
| 追加区（`TOOLS["x"] = {...}`） | 混在同一文件末尾 578 行 | `infrastructure/registry/ledger_appended.py` 的 `apply(T)` |
| 台账条数 | 552 | 554（等价搬迁 + 收编 `deform_ledger`） |
| 缺 `purpose` 的条目 | 44 | **0** |
| 能直跑却登记成「纯库」 | 4 | **0** |
| `toollint/index` 读数 | 「821 个脚本 … 测试 0」 | 「821 个**根级**脚本 … 根级测试 0 / **tests/ 338**」 |
| 新增未收编 | 0 | 0（新件入账后仍是 0） |

为什么只切追加区、不动字面量区：**新脚本的登记永远落在文件末尾**，那 578 行才是每天被改的地方；
字面量 327 条是沉底的历史，切它收益小、风险大（且并发会话正在改同一棵树）。

等价校验：切前把 `TOOLS` 序列化成 `/tmp/tools_pre_split.json` + 键序，切后**逐条比对内容与顺序都一致**。

### 十二之一、D-19：我给这个仓加了一个同名遮蔽（自己造的，当场抓到）

第一版把追加区放进 `ledger/` 包。可本仓早就有 `infrastructure/reports/ledger.py`——**包目录会把同名模块整个盖住**，
`import ledger` 拿到的是包，`ledger.scan()` 当场 `AttributeError`，`test_ledger` / `test_ledger_growth` 变红。

- 报红的位置**不在我改的代码上**，读起来像「那两个测试坏了」——这就是遮蔽类缺陷的典型脸；
- 我的等价校验只比了 `TOOLS`，没比模块级导出，所以第一次搬还把 `DELIVER_CHAIN` 埋进了函数，
  `run.py` 的 `from rigcheck_tools import DELIVER_CHAIN` 直接 `ImportError`（自测第一条就炸）。

修法：改成**单模块 `infrastructure/registry/ledger_appended.py`**（不与任何现有模块重名），模块级保留
`DELIVER_CHAIN` / `_BUCKET_CLI_12_05` / `_B_PROBES`，`apply(T)` 只做写入。
**教训写进判据**：`tests/test_ledger_split.py` 里有两条结构护栏——

1. 「`rigcheck_tools.py` 超过 1,350 行就红」→ 防止有人把追加区又搬回去（改法回到改同一个文件）；
2. 「有 `__main__` 的脚本不许写 `runner=None`」→ 防止「能跑的登记成跑不了」。

### 十二之二、D-20：pre-commit 把 `GIT_*` 导给了测试，提交报出一个「不存在的文件」

现象：一次正常 `git commit` 被拦，报

```
fatal: unable to read 9e26dfeeb6e6...
error: invalid object 100644 9e26dfe… for 'fx/0.json'
error: Error building trees
```

`fx/0.json` 在**任何一个仓的索引和 HEAD 树里都不存在**（六个仓全查过），`git fsck` 也没有它。
真因：钩子把 `GIT_INDEX_FILE` 等变量导出给了它跑的测试；`tests/test_ledger_growth.py` 会建临时仓、
在里面 `git add/commit` 造样例（样例目录正是 `fx/`），于是那句 `git -C <临时仓> commit`
**拿的是外层仓的索引建树** → 报一个只在临时仓里存在过的路径。

- 已有 `tests/test_precommit_paths.py` / `tests/test_bypass_log.py` 做过同样的 `GIT_*` 剥离，`tests/test_ledger_growth.py` 漏了；
- 已补同样的剥离（六个变量），并在 `GIT_INDEX_FILE` 被污染的环境里复跑验证（8 例 OK）；
- 这条的正确读法：**报错文案把「环境变量泄漏」说成「仓库损坏」**，人会去 `fsck`、去删 `.git/index`，
  越修越远。`--no-verify` 能绕过，但那是把门禁关掉换一次提交。

### 十二之三、两处「把当天欠账当永久事实」的断言

- `test_stock_buckets_add_up` 断言「本仓应有存量未收编（基线非空）」——收编到 0 之后它必红。
  已改成只校验一致性（存量 ⊆ 桶、两处同集），存量多少由数据决定。
- `tests/test_ledger_growth.py` 搬进 `tests/` 后 `import ledger` 直接 `ModuleNotFoundError`（缺路径引导），
  已按同批测试的写法补 `HERE` 回退。

### 十二之四、还红的（都不是本轮引入）

| 项 | 数 | 性质 |
|---|---|---|
| Blender 路径旁路 | 15 | 存量，唯一实现是 `infrastructure/registry/blender_path.py`，要逐处换调用 |
| 读数里含仓内绝对路径 | 17 份 | 存量，写侧已收口，读侧要 `tools/rig/relocate_paths.py --write` |
| `reports/` 根级散件 | 96 | 根级冻结中，新件进 `defect/part/<资产>/` |
| `test_shell_key` | 1 例 | 依赖 `.work/trials/.../b1_v2_features.obj`（未入库的临时件） |
| `test_shot_contract` | 1 例 | 依赖 `configs/shot_cluster.json`（仓里没有） |
| `test_regression` 的 5 例 | — | 依赖 `reports/` 历史读数与 critique 台账锚点，属并发会话的数据面 |

---

## 十三、§10.6 第 3 条落地：让「静默」和「判不了」各自出声

工具仓 `beee498`（2026-12-11 21:2x）。

### 13.1 规则 27：同模块「同名不同签名」→ rc=1

原来是测试（`tests/test_riglib_single_def.py`），**只保 `riglib.py` 一个文件**——`riglib` 那次事故修完，
同样的写法换到别的文件就没人管。现在升进 `toollint`：

| 判据 | 射程 | 结果 |
|---|---|---|
| 顶层 `def`/`class` 同名、签名不同 | 根级 + `core/` + `probes/` | **0 处**（扫过，干净） |
| 同名、同签名顺序重定义 | 同上 | 不报（`hair_bind.find(x)` 那种合法覆盖） |
| 写进 `if/else`、`try/except` 的分流重定义 | 同上 | 不报（有意为之，不误报） |
| 文件语法错误 | 同上 | 进 `unparsed` → **rc=2**，不许读成合格 |

为什么"不误报"这条要专门写：`def` 写进分支里是平台分流与可选依赖的常规写法，
判据一旦把这种也算红，人就会给它加白名单，然后真事故也顺着白名单过去。

### 13.2 `main_rc`：全闸唯一出口，rc 语义钉死

| rc | 含义 | 人该做什么 |
|---|---|---|
| 0 | 判完了，无违规 | 不管 |
| 1 | **判完了，有违规** | 去改被检查的代码 |
| 2 | **没判成**（依赖缺、内部异常、文件解析不了） | 去修检查器/补依赖，**别改被检查的代码** |

改动点：`toollint` 内部异常过去是 traceback + `rc=1`——**读起来像"有违规"**，
于是人去改的正是被检查的代码（`run_fast` 用 3 元组解包 4 元组命中，一有命中整条 lint 崩，
rc=1，正是这个脸）。现在 `CheckUnavailable` 与任何未捕获异常一律 → 2，并打印
「rc=2 —— 这是『没判』，不是『有违规』」。`--fast` 的收尾从 `OK/FAIL` 两档改成 `OK/FAIL/拒判` 三档。

测试：`tests/test_def_drift.py` 5 例（异签名报 / 同签名不报 / 分支内不报 / def 撞 class 报 / 语法错误进 unparsed）、
`tests/test_gate_rc.py` 3 例（拒判→2 / 内部异常→2 / 有违规仍→1）。

### 13.3 还没覆盖到的（下一刀）

`main_rc` 只包住了 `toollint`。其余入口仍是"内部异常 = rc 1"：

- `infrastructure/docs/docs_lint.py`、`infrastructure/inventory/script_inventory.py`、`run.py` 各子命令：异常即 traceback 退出；
- `run.py selftest`：单文件 subprocess 汇总，靠 `--known-fails` 兜，缺依赖与真红混在同一栏。

统一到同一个 `0/1/2` 表的做法是先把 `main_rc` 抽成 `tools/gate/gate_rc.py` 的公共函数，再逐个入口换掉。
现在没做，是因为**要先确认每个入口的调用方怎么读 rc**（hook 里 `-ne 0` 的写法会把 2 当红，
换完得同步改 hook，否则"拒判"会被读成"提交被拒"）。

---

## 十四、§10.6 第 3 条的收尾：rc 只有一张表，`gate_rc` 是它唯一的位置

工具仓 `9619533`（2026-12-11 21:5x）。§13 里我只做了 `toollint` 一个入口，这一轮把它铺到调用链上。

### 14.1 先纠一个我自己的判断：不该新建 `gate_rc`

动笔时我准备新建一个 `tools/gate/gate_rc.py` 放常量表——**本仓早就有 `tools/gate/gate_rc.py`**，而且它就是「rc → 标签」
的唯一事实源（0 ok / 1 asset_fail / 2 usage、infra / 97、124、137…）。再建一份就是我在 §12 里
刚记过的 D 类缺陷（同一个判据两处实现）。最终改法：**往既有的 `gate_rc` 里补"门禁工具"这一层**，
不新增模块。

| 层 | 谁在用 | 语义 |
|---|---|---|
| 资产运行（既有） | `bind_flow` / `postbind_suite` / `core/verdict` | 0 ok / 1 asset_fail / 2 usage、infra / 97、124、137… |
| 门禁工具（新增） | `toollint` / `docs_lint` / `script_inventory` / `run._run_check` | 0 合格 / **1 有违规** / **2 没判成** |
| 被 run.py 调起的脚本体 | `fbx_to_obj` / `glb_export` / `repose` … | 0 成 / **1 会被当"软"放过** / ≥2 硬失败 |

三层数字一样、语义不是一回事。硬合成一张表的改法会静默改变 `run.py` 的失败判定——那不是统一。

### 14.2 「体检自己崩了」过去记成「有违规」

`run.py:_run_check` 原样：`except SystemExit: return 1`、`except Exception: return 1`。
于是任一体检脚本崩掉，doctor 汇总里它和"真的不合格"长得一样，人去改的是被体检的东西。
现在两处都 → 2，并打印「体检拒判（rc=2 —— 不是『有违规』）」。`script_inventory` 的
「新增未收编」也从 2 挪到 1（它是**违规**，不是"没判成"），`hooks/pre-commit` 的
`INVENTORY_GATE` 同步分成两条提示语——过去「工具崩了」和「你有新脚本没登记」说同一句话。

> 顺带记一笔仓库结构：hook 的版本化源是 `_rigcheck/hooks/pre-commit`，`.git/hooks/` 下是安装副本。
> 我第一版直接改了安装副本——**等于改了个会被 `install.sh` 覆盖掉的影子文件**，现已改源并重装两仓。

### 14.3 新判据 `toollint/rc-wording`（告警，不清零）

扫根级 + `core/` 的帮助文本，找「`rc=2` + 违规词（残留/不一致/未收编…）」同时出现的行。
存量 **2 处**：`run.py --strict`（"有残留时 rc=2"）、`run.py --check`（"不一致 rc=2"）。

**只挂账不判红**，因为改它们要同步改调用方（hook / CI 里读 `rc==2` 的地方），
是一次跨仓协同改动；判红只会逼出 `SKIP_PRECOMMIT`。判据本身的"对照句"也要排除——
「不是『有违规』」这类说明不能算命中，否则判据先把写清楚的文档打红（第一版就误报了 4 条）。

### 14.4 现在的读数

| | 值 |
|---|---|
| `toollint` 红项 | 7（全部为累积存量：路径旁路 15 / 绝对路径 17 / reports 散件 96 / 四条卫生类） |
| `toollint/def-drift` | 0 |
| `toollint/rc-wording` | 2（挂账） |
| 台账 / 未收编 / 坏 entry / 未挂 | 554 / 0 / 0 / 0 |
| `docs_lint` | 0 问题 |
| `tests/test_gate_rc.py` | 11 例全过（含 `run._run_check` 三条映射） |

---

## 十五、"没跑成"不再进分母：`selftest` / `testrun` 的读数

工具仓 `8542acf`（2026-12-11 22:2x）。

### 15.1 旧读数的形状

`run.py selftest` 原来：

```python
ran = len(files) - len(envmiss)      # 缺依赖的从分母里减掉
print(f"selftest：{ran - len(bad)}/{ran} 通过")
```

**9 个测试一行没执行，汇总印的是「324/330 通过」**——分母里没有它们，读数看不出缺口。
（`infrastructure/ci/testrun.py` 的 SKIP(needs bpy) 同理：只要没有 FAIL 就 `return 0`。）

改成三桶：`判了 328/330，通过 328/328`，分母永远是全部测试件；`rc` 按缺的东西分两种：

| 缺的模块 | rc | 理由 |
|---|---|---|
| `numpy` / `PIL` …（本机可装） | **2（没判成）** | 装一下就能判，不装就是没判 |
| `bpy` / `mathutils` / `bmesh` …（只有 Blender 有） | 0，但覆盖数照实印 | 本机永远跑不了，另有 Blender 容器；钉成 2 只会逼人加豁免，豁免一多就等于没有闸 |

这条区分是刻意的：**"永久不可能"与"现在没做"不是一回事**。前者要写进覆盖口径，后者要堵。

### 15.2 `testrun` 同步

`SKIP` 原因非 `bpy`、且非预算耗尽 → `rc=2` 并点名是哪几个没打判据（"这些 test_*.py 一条判据都没有"）。

### 15.3 顺带抓到两条新件欠账（不是本轮代码引入）

| 件 | 问题 | 怎么发现的 |
|---|---|---|
| `anim_freq`（新脚本） | 台账 `entry="main"`——非法值 | `tests/test_subcommands.py`：D-04 那条「台账 entry 必须合法」的断言，**第一次真的派上用场** |
| `anim/anim_freq.py` | 自检输出裸 `SELFTEST`，缺 digest 前缀 | `tests/test_toollint_banner.py` 的「冻结名单与盘上一致」 |

两条都不是我改出来的，但**都是我这一轮建的判据报出来的**——判据的价值就在这儿：
上午写它的时候它们还零命中，晚上有新人加脚本就立刻红。

### 15.4 当前读数

| 项 | 值 |
|---|---|
| `testrun --fast`（20s 超时） | 334 文件：PASS 286+27 / SKIP 9（全 bpy）/ TIMEOUT 8 / FAIL 3 |
| `selftest` | 三桶读数，缺依赖单列且不进分母 |
| `toollint` | 台账 555 / 盘上 824 / 未收编 0 / banner 新增 0 存量 0 / rc-wording 2（挂账） |
| 我建的五条判据测试 | `test_subcommands` 18 / `test_toollint_banner` 5 / `test_selftest_verdict` 5 / `test_gate_rc` 11 / `test_ledger_split` 5，全过 |

TIMEOUT 8 个是 20s 预算给的（`test_view_selfcheck` 单跑 43s），不是回归；
FAIL 3 里 `test_shot_contract` 缺 `configs/shot_cluster.json`（仓里没有），
`test_subcommands` 与 `test_toollint_banner` 已随本条修掉。

## 十六、长工程模式：按类别清存量红（2026-12-11 22:0x–23:1x）

前面的收口都是「按条」——一条红一次修。这一轮换口径：**同一类判据的存量一次清完，每类都以「规则归零 + 编译/冒烟 + 相关测试通过 + 提交」收口**，不留"大部分修了"的状态。

| 类别 | 判据原读数 | 现在 | 做法 |
|---|---|---|---|
| Blender 路径旁路 | 15 | **0** | 5 个双模脚本（`hair_seam` / `hair_weight_field` / `hair_wind_test` / `mesh_hygiene` / `seam_budget`）各自 `os.environ.get("BLENDER") or "<本机安装位>"` → 统一 `blender_path.try_find()` + `_blender()`（取不到打 stderr + `SystemExit(2)`）；规则样本 10 处按既有机制打 `# noqa: B2` |
| `SystemExit(字符串)` | 21 | **0** | 14 个文件改成 `print(原因, file=sys.stderr)` + `raise SystemExit(2)`；AST 只认「参数是字符串字面量 / f-string / % 格式」的 Raise，不碰 `SystemExit(main())` |
| 死兜底 `d.get(k, {}).get(x)` | 35 | **0** | 9 个文件统一成 `(d.get(k) or {}).get(x)`——本仓读数里 `null` 是常态，`get(k, {})` 在值为 `None` 时必 `AttributeError` |
| 原子写 | 1 | **0** | `run.py` 的 `dst + ".tmp"` 改成带 `pid` + `time_ns`，并 `try/finally` 清残件 |
| 静默吞未知异常 | 8 | **0** | 类型已知的窄化（无 `spring_bone1` / 老版本 EEVEE 无属性 / 插件已注册）；数据会消失的保留宽捕获但**打 stderr 点名**；`leg_halo.py` 那个裸 `except` 连 `KeyboardInterrupt` 都吞 |
| 读数含仓内绝对路径 | 17 | **0**（豁免 1） | 见 16.1 |
| 根级「临时脚本」 | 1 | **0** | 见 16.3 |
| 生成器养着根级 docs 副本 | 1 | **0** | 见 16.4 |

### 16.1 判据的口径取决于「调用方怎么传 root」

清「读数含仓内绝对路径」时，同一个函数两种调用给出两个答案：

```python
check_readout_abs_paths(Path(".."))   # → 88 份
check_readout_abs_paths(<绝对仓根>)    # → 3 份    （lint 走这条）
```

差的 85 份全是 `"../.work/c2_variants/x.blend"` 这种**合法的仓内相对路径**。
根因在 `_repo_prefixes(root)`：它把 `root.as_posix()` 原样当前缀，传相对根就得到 `"../"`。
一条为"可移植性"而设的闸门，自己会随调用方式把结论翻 29 倍。

改：前缀表**只收绝对形态**（POSIX `/…` 或 `C:/…`），相对形态一律丢弃。
`tests/test_repo_prefixes.py` 钉住「相对调用与绝对调用前缀表相同」。

### 16.2 改了判据，缓存不失效（闸门自己的假绿）

同一轮里还发现：逐件缓存（键 = 路径 + size + mtime）的签名只含**前缀**，不含**判据口径**。
于是我改了匹配方式、文件没动 ⇒ 旧结论继续命中缓存 ⇒ lint 依旧报 3 份，而绕过缓存实为 88 份。
**判据一改，缓存必须整体失效**：签名补版本位（`v2`）。

顺带记一条**没做成**的尝试：本以为可以把判据收窄成「只认以仓根开头的 JSON 值」（`"<prefix>`），
结果发现这写法把**空前缀**变成了"任意一个引号"⇒ 全仓 JSON 全体命中。已回退。
最后改成显式名单 `readout_abs_baseline.FROZEN`，只收两类**不可相对化**的路径，且必须写清理由：

| 件 | 为什么不改 |
|---|---|
| `reports/anim_check.json` | Blender 报错原文整句落盘（`Cannot read file "…"`）：路径是**证据**，改掉即篡改日志 |
| `reports/critique/ledger.json`（后经复核已不再命中，条目已删） | 审阅台账 `claim` **正文**里引用触发路径：属叙述不属字段 |

判据现为 **新增 0 / 存量豁免 1**。`tests/test_readout_abs_baseline.py` 锁名单形状：
只收 `reports/` 下的文件、文件必须存在、理由必须说清为什么不相对化。

### 16.3 「临时脚本」判的是名字，不是文件

`_bpy_piece.py` 被规则当一次性补丁点名，但它其实是 **`tools/part/piece_texture.py` 依赖的 Blender 侧内核**
（`probe` / `pack` / `render` 三子命令）——临时的是名字不是文件。
改名 `tools/part/bpy_piece.py` + 补台账（`blender_script` / `entry None` / `digest BPYPIECE`）+ 同步两处测试路径。
现在「临时 0」。

这条的教训值得单列：**一条按命名约定判的规则，会在"名字起错了但东西是真的"时逼人去删真件**。
规则本身没错（它只是告警），但要有人对着告警做"改名"而不是"删除"。

### 16.4 生成器替一份没人读的副本续命

仓库根有一份 `016-tool_index_2026-11-29.md`，与 `docs/` 下同名件**逐字相同**、从未入库。
`docgen._targets` 的兜底 `_md_walk` 会扫到根级 md ⇒ 每跑一次 `run.py table --write`，
这份副本就被跟着重写 ⇒ 两份永远"一样新"，出问题时看不出该信哪份（实测：根级副本 mtime 随每次生成器运行跳）。

改：`_is_root_dup` 只认**内容逐字相同**才拒写（`README.md` 例外——它是 GitHub 首页的有意镜像，两份都进 git）。
两次踩坑都写进 docstring：按「有没有同名文件」判会把根 README 挡掉；只按文件名排除 README 又放过真副本。
副本已隔离到 `.work/quarantine/docs_root_dups_2026-12-11/`（内容原样 + 来源说明）。
`tests/test_docgen_root_dup.py` 钉五种形态。

### 16.5 写侧单源在 passthrough 处断了一次

`tools/asset/manifest.py` 固化探针结果时，`deform_probe.armature` / `.blend` 是**原样透传**，没过 `_norm`
⇒ `asset.json` 里只有这一段锁死本机绝对路径（全仓唯一命中件：`千恋万花-鞍马小春`）。
改 `_norm(probe.get("blend"))`；既有读数同步归一（JSON 往返除该字段外逐字不变）。

模式：**"写侧已统一走 `_norm`" 这句话只对显式调用的字段成立**，透传字段是漏网区。

### 16.6 本轮读数（工具仓 `9bb203d` / `4ecccd7`，主仓 `e10fa78`，资产仓 `6e7466c`）

| 项 | 值 |
|---|---|
| `toollint/index` | 826 个根级脚本（工具 539 / 独立 158 / 库 129 / 根级测试 0 / tests/ 344）/ 未挂 0 / 临时 0 |
| `tools-registry` | 台账 557 / 盘上 826 / 缺文件 0 / 坏 entry 0 / 未收编 0 |
| `readout-abs-path` | **新增 0 / 存量豁免 1** |
| `blender-path` / `exit-code` / `atomic-tmp` / `def-drift` | 全 0 |
| `dead-fallback` / `silent-broad-except` | 新增 0 / 存量 19、41（规则"只罚新增"，存量按类清） |
| 仍红 | `reports/` 根级新增散件 96（另一会话在写，未动）；`rc-wording` 2（改要同步调用方，挂账） |

> **并发事实**：另一会话在本轮期间提交了 `0039ea0`（把我 9 个死兜底文件 + `run.py` 原子写一并吞进他的 commit）、
> `461f661`（`anim_cycle_test`），并在我提交前后新增 `pmx/pmx_skirt_probe.py` / `torso_densify.py`。
> 本轮所有结论都带 HEAD + 时刻；提交一律按显式路径。

## 十七、外部校准：这些做法站得住吗（2026-12-11 23:4x 联网核对）

把本轮的决定逐条拿去和公开文档对，**分三档而不是一律"权威"**：

| 本轮做法 | 外部对照 | 档 |
|---|---|---|
| `selftest` 分母恒为全部、跳过单列 | pytest 六档退出码里 `5 = no tests collected`（空跑不算通过）；pytest 在**全部跳过时也返回 0**，所以"看 rc=0 就当过了"本身不成立 | **A** |
| 只罚新增 / 存量冻结名单 | golangci-lint FAQ 原话：「不修存量，只禁新增」；SonarQube Clean as You Code 的 quality gate 只看新代码 | **A** |
| 冻结名单里已消失的条目要点名删除 | ESLint bulk suppressions：残留抑制会报错并要 `--prune-suppressions`；`reportUnusedDisableDirectives` 同旨 | **A** |
| 读数里不留仓内绝对路径 | LLVM：「build outputs **must not** contain absolute paths」；reproducible-builds 的 `BUILD_PATH_PREFIX_MAP`；ESP-IDF 用 `-fprefix-map` 统一替换 | **A** |
| 缓存键必须含"判据版本" | Bazel action key 由 command / flags / **toolchain** 一起算；工具链不进 key ⇒ 同一源码 key 分裂 | **A** |
| git hook 里剥 `GIT_*` | `githooks(5)`：hook 里要操作别的仓就得清这些变量；实用写法 `unset $(git rev-parse --local-env-vars)` | **A** |
| 裸 `except` 一律不放过 | PEP 8 原话：裸 `except` 会吞 `SystemExit` / `KeyboardInterrupt`；flake8-bugbear `B036` 专盯「吞了 BaseException 又不 re-raise」 | **A** |
| `SystemExit("原因")` 改成 stderr + `SystemExit(2)` | Python 文档：非 int 参数「打印对象值，退出码为 1」——**字符串退出码必然塌成 1**，正是本轮要拆开的那条 | **A** |
| 原子写（同目录 + 唯一临时名 + replace） | `atomicwrites`：临时文件放**同目录**以保证同一文件系统，再原子改名；`os.replace` 自 3.3 起是跨平台原子替换件 | **B**（做法一致，但见下「要补的边界」） |
| `(d.get(k) or {})` 代替 `get(k, {})` | 无外部标准，纯 `dict.get` 语义推论（默认值只在键**缺失**时生效，键在值为 `None` 时照样返回 `None`） | 推论 |
| `2 = 没判成` | **没有权威能背书这个具体含义**。业界对 2 是分裂的：pytest `2 = 被中断`、`3 = 内部错误`；ruff/ESLint `2 = 工具自身异常`；grep `2 = 出错`；bash `2 = 用法错`。能被外部支持的只有「1 之外的失败要单独分档」这一层 | **B** |
| 不用 `sysexits.h` 的 64/70 | 有据：Python 文档称这类约定「generally underdeveloped」；OpenBSD 的 man 直接写「Do not use them」 | **A**（"不用"是对的） |
| 语义判据走 AST（`def-drift` 只认 `Module.body` 直接子节点） | flake8 / pyflakes / pylint 都建在 AST 上；「正则能匹配字面、不能判断结构」 | **A** |
| 横幅 digest 前缀、台账 `runner`/`entry` 词表、"临时脚本"按命名判 | **无外部对照**——纯本项目治理约定。能自证的只有「同一条约定在全仓一致 + 有测试钉住」 | **C** |

### 17.1 三处需要收敛的地方（结论不变，但说法要改）

1. **"原子写"要说边界**：同目录临时文件 + `os.replace` 保证的是「读者不会看到半截文件」，**不保证掉电后仍在**——那要 `flush` + `fsync` 目录。§十六 里的表述按这个改口，别让人以为断电也安全。
2. **`2 = 没判成` 只能算「本项目口径」**：写进 `gate_rc` 时明确说「与 pytest 的 2 不是一回事」，否则谁拿项目脚本当 pytest 会误读。`rc-wording` 那 2 处挂账正是这条的遗留。
3. **正则 vs AST 别一刀切**：`banner-visible`（找行内词）、`blender-path`（找路径字面量）属**词汇级**判据，正则是对的；只有 `def-drift`、`SystemExit(字符串)` 这种要判"结构"的才必须 AST。本轮两类都做了，但要写清边界，避免后人把词汇级也改成 AST 白忙一场。

### 17.2 自证的极限

A 档能说明「做法与业界一致」，不能说明「本项目落地正确」——后者只有本仓的测试与读数能答：
`test_selftest_verdict`（三桶）、`test_repo_prefixes`（前缀表）、`test_readout_abs_baseline`（豁免形状）、
`test_docgen_root_dup`（副本闸）、`test_gate_rc`（rc 单源）。五个文件加起来 34 项断言。

## 十八、第二轮按类清：rc 归位 / 原子写边界 / 死兜底 19 / 基线自剪（2026-12-11 23:5x–00:2x）

接着 §十七 点出的两处「要收敛」，一次做完四类，每类都是「规则归零 + 测试 + 提交」。

| 类别 | 原读数 | 现在 | 做法 |
|---|---|---|---|
| `rc-wording`（把 2 说成「有违规」） | 2 处 | **0** | `skillnum --strict` / `stages --check` 从 `return 2` 改 `return 1`，帮助文本同步；`docs/816` 的示例同步 |
| 原子写边界 | 只保证「看不到半截」 | 补齐 fsync | `write_json` / `atomic_write_text` 写后 `flush + fsync(文件)`，`replace` 后再 `fsync(目录)`（POSIX 尽力） |
| `dead-fallback`（`get(k, {}).get(x)`） | 19 | **0** | 5 个文件（`cdp_harness` 1 / `home_shot` 1 / `manifest` 1 / `v3d_check` 4 / `vmode_check` 12）统一 `(d.get(k) or {})` |
| 三份基线里的失效条目 | 名单缺项 25 + 可收紧 6 + 名单值偏高 4 | **0** | 新增 `toollint.py --prune [--write]`（对标 `eslint --prune-suppressions`） |
| 横幅前缀不在 digest | 2 处 | **0** | `anim_cycle_test` 补 `RESTPUSH`、`pmx_skirt_probe` 补 `PARSE_FAIL` |

### 18.1 rc 归位为什么不能只改字符串

`skillnum --strict` 与 `stages --check` 是**真的**在「有残留 / 不一致」时 `return 2`。
只改帮助文本等于文档说谎；只改返回值不改文本，读帮助的人还会以为 2 是有违规。
两处一起改，并且把「1 = 有违规 / 2 = 没判成」写进帮助文本本身——**判据要长在会被读到的地方**。
`tests/test_rc_wording.py` 双向钉住：全仓零命中 + 合成违规必须被检出 + 合规写法放行。

### 18.2 原子写：把「原子」和「持久」拆开说

原来只做「唯一临时名 + `os.replace`」。它保证的是**命名原子性**，分三种情形：

| 情形 | 原来 | 现在 |
|---|---|---|
| 并发读者看到半截文件 | 不会 | 不会 |
| 进程被杀留下半截目标件 | 不会（临时件在 `finally` 清） | 不会 |
| **掉电后仍是新内容** | **没人管** | `flush` + `fsync(文件)` + `fsync(目录)`（POSIX 尽力） |

三条性质都进了 `tests/test_atomic_write.py`（并发读只见完整 JSON / 临时件清干净 / `newline=""` 保 CRLF / fsync 真被调用）。
成本实测：200 次 `write_json` 0.17s、200 次 `atomic_write_text` 0.15s（≈0.8ms/次），够便宜，不必开开关。

### 18.3 基线自剪：第一次跑就抓到自己「静默 no-op」

`--prune` 第一版按「一行一条」扫基线，而 `name_lint_baseline` 里既有
`"diagnostics/probes/repack_scale_probe.py": {"莲·常服": 1},` 这种**单行内联块**，也有「块里只剩一项、前后都没逗号」的形态。
结果：**计划剪 6 条、实际一条没落地**，人眼看 lint 读数才发现。

修复不是"多写个分支"就完事，而是把「没剪到」变成可观测的失败：
`_prune_text` 返回 `hit`，调用方收集 `missed` 并 `rc=2` 打印「计划了但没剪到」。
现在三种形态（后逗号 / 前逗号 / 独条）都认，`tests/test_baseline_prune.py` 六例钉住。

> 这就是本项目最顽固的一类缺陷：**工具说做了、其实没做**。凡是"批量改写"的入口，
> 都要有一个「计划数 vs 落地数」的对照，否则它比不写更坏——它把欠账标成已还。

### 18.4 当前读数（工具仓 `efa3154`，主仓 `393f473`）

| 项 | 值 |
|---|---|
| `toollint` 唯一红项 | `reports/` 根级新增散件 **96**（另一会话正在写，未动） |
| `rc-wording` / `dead-fallback` / `atomic-tmp` / `banner-visible` / `blender-path` / `def-drift` | 全 **0** |
| `scripts-increment` | 名单缺项 **0**（25→0） |
| `hardcoded-asset-name` | 冻结 62（68→62，全是「字面量已 0 次」） |
| `silent-broad-except` | 新增 0 / 存量 41（STOCK 已按实测下调：viewer_serve 14→11，3 个测试件 1→0） |
| `index / coverage` | 829 个根级脚本 / 未挂 0 / 016 覆盖 829/829 |

## 十九、`reports/` 根级 96 件的收口：分诊，而不是一刀切（2026-12-12）

规则 14 是上一轮剩下的唯一红项（`新增 96 / 名单缺项 8`）。它的口径是「**根级只减不增**」，
但"增"这个词在这里被两种完全不同的东西共享了：**读数**（该归档）和**契约**（动不得）。
一刀切会切出两种事故：挪走代码按路径读的文件 ⇒ 工具静默找不到读数；挪走文档引用的证据 ⇒ 引用失效。

于是先把 96 件分诊，而不是直接搬或直接拉黑：

| 分类 | 件数 | 判据 | 处置 |
|---|---|---|---|
| 代码引用（路径即契约） | **19** | `.py` 原文出现该名或 stem（`anim_check.json` ← `anim/anim_check.py`、`hand_snapshot_baseline_*` ← `tests/test_snapshot.py` …） | 写入 `FROZEN`，逐条注明消费者 |
| 文档引用（证据件） | **6** | `.md` 原文出现（`g6_arm_L_upper_arm.L_-60.png` ← ADR-009、`seam_band_k030.json` ← 脚本大统一方案 …） | 同上（改文档风险 > 留件） |
| 无引用 | **71** | `.py` / `.md` 双扫零命中 | `git mv` 进 `reports/legacy/root_dump_2026-12-12/`（同目录 `INDEX.md` 列全清单） |

做完复核：`新增 0 / 名单缺项 0`。**搬迁后用第二遍扫描反向证伪**（把 `.json/.jsonl/.yaml/.txt/.sha256`
也纳入「谁提到这个名字」），除 `.gate_cache/doctor-*` 这些一次性缓存日志外零命中——
即没有台账 `evidence` 字段指向被搬走的件（那是分诊只看 `.py/.md` 时最大的盲区）。

### 19.1 `名单缺项 8` 不是欠账，是判据把「时序」当成了「事实」

剩下 8 条缺项是 `v3d_check.png` / `vmode_flags.png` / `vtabs_config_check.json` 这类
**检查脚本跑过才落、跑完又被覆盖或清掉**的产物。旧口径把「名单里有、盘上没有」一律算缺项，
于是名单随"上次跑没跑"抖动：跑一次翻红怪名单，删了条目下次一跑又算新增。两头都不是事实。

修法是把两类缺席分开：新增 `RUNTIME_OUT`（8 条，逐条注明是哪个脚本的 `--out`）——
**仍冻结**（出现即允许），但**不参与缺项**。`tests/test_reports_runtime_out.py` 四例双向钉住：
运行时件缺席不计、普通件缺席照计、名单外新增照计、`RUNTIME_OUT ⊆ FROZEN`。

### 19.2 分诊工具自己踩的两个坑

1. **性能**：第一版对 96 个名字逐个 `rglob` 全树（每个名字 walk 一遍 + `read_text`），在虚拟机盘上
   **2 分 49 秒**才出结果。改成 `os.walk` 单遍建索引 + 早剪 `dist/.git/.work/legacy`，**14 秒**（12×）。
   同一个功能，写法不同差一个数量级——这也是"工具慢到没人跑"的常见成因。
2. **裸拼路径**：分诊里写了 `root / "_rigcheck" / "reports"`，当场被 `test_reports_root` 抓住
   （"非 util 模块不许裸拼 reports"）。改走 `reports_root(effective_tool_root(root))` 单源。
   **判据存在的意义就是这个**：我自己写的工具也是它要管的范围。

### 19.3 当前读数

| 项 | 值 |
|---|---|
| `reports-root-frozen` | 新增 **0** / 名单缺项 **0**（96→0，8→0） |
| `toollint` | **OK（rc=0）—— 全绿**。收口时还顺手清了另一会话提交留下的 2 条 in-flight 红：`hair/hair_seam.py` 的 import 排在 docstring 前；`skirt/skirt_verdict.py:165` 的 `VERDICT_NO_SPRING` 未进台账 digest（`run.py` 的 keep 摘要会整行吞掉） |
| 回归 | `test_reports_runtime_out` 4/4、`test_reports_root` 13/13（曾抓出我自己裸拼 `reports`）、`selftest --only toollint` 4/4 |
| 提交 | 工具仓 `a46161c` + `4437666` + `fac8cc8`；账仓 `b89047f`（71 件归档）；主仓 `515ea4b`（本节） |

### 19.4 这一轮的通用教训

- **「只减不增」的前提是先分清"谁在用"**。同一个"根级文件"可能同时是噪声和契约，
  判据只数个数就必然在两者之间二选一，一定错一边。分诊比收紧阈值便宜得多。
- **缺席有两种**：被删（欠账）和没跑到（时序）。把两者混在一个计数里，名单就会随运行历史抖动，
  而抖动的红一定会被当成噪声忽略——**假红会培养出真盲**。
- **工具的性能属于正确性**：169s 的分诊没人会跑第二遍，14s 才会被收进习惯。
- **自己的新工具也要过自己的判据**（`test_reports_root` 当场抓住裸拼）：规则的价值在于它不认作者。

## 二十、判据的尺子：绿得可不可证伪，以及"改规则"到底改了多少（2026-12-12 07:4x）

用户的问题很直接：**"怎么抓你们都修不好，然后又改规则，有尺子吗？"**
诚实回答：**之前没有。** 28 条 lint 规则里，只有 6 条被任何测试提过名字；其余 22 条即使
判据写错、永远不再命中，读数照样是绿的——**绿得没有可证伪性**。这类绿比红更贵：
它把"没测"记成了"测过"。

于是做了两把尺子（`infrastructure/ci/rulebench.py`，工具仓 `f817d56`）：

### 20.1 覆盖尺：28 条规则里 7 条有负控，21 条登记为"无尺"

| 项 | 值 |
|---|---|
| 规则总数 | **28** |
| 声明了负控（造违规必须报红） | **7**（blender-path / index / rc-wording / reports-root-frozen / scripts-increment / stdio-guard / unbound-name） |
| 存量无尺（逐条写明为什么还没有） | **21**（其中 13 条"负控可造、待补"，8 条要真资产/真 .blend/独立 git 仓） |

机制是**棘轮**：新规则若既没声明负控、也没进 `NO_CONTROL`，`rulebench --strict` 直接 rc=1；
存量 21 条冻结（只许减）。尺子自己也有负控（`tests/test_rulebench.py` 五例），
其中一条专钉"漏声明必须被点出"——否则它退化成一张好看的报表。

### 20.2 负债尺：豁免合计 329 条，首版 299，净增 +30

| baseline | 现 | 首版 | 净 | 说明 |
|---|---|---|---|---|
| `readout_fp_baseline.FROZEN_FILES` | 73 | 2 | **+71** | 最大一笔：读数指纹豁免从 2 长到 73 |
| `reports_root_baseline.RUNTIME_OUT` | 8 | — | **+8** | 本轮新增（缺席正常的运行时产物） |
| `name_lint_baseline.FROZEN` | 20 | 13 | +7 | 写死名字允许次数 |
| `toollint_rules_baseline.STOCK` | 3 | 1 | +2 | 规则存量豁免 |
| `scripts_root_baseline.FROZEN` | 170 | 175 | −5 | 还了 5 条 |
| `reports_root_baseline.FROZEN` | 54 | 107 | **−53** | 本轮还的最大一笔（96 件散件分类处置） |

**这张表就是"改规则"的账。** 它让下面这句话第一次可数：
> 规则变绿有两种来源——**修好了**，和**把尺子放松了**。两者都进 git，但只有第一种减少欠账。

本轮我自己的动作也在账上：`reports_root` 还了 53 条（搬走 71 件），**同时**新增 `RUNTIME_OUT` 8 条
（放宽）——净还 45。不写这张表，这三件事在提交信息里看起来都是"修好了"。

### 20.3 这把尺子测不到什么（别把它当全绿证明）

- 负控只证明"**规则能报红**"，**不证明阈值对**（造一个 3mm 违规能红，不代表 0.5mm 的界线合理）。
- 债务只**数条目**，不称重量级：`readout_fp` 一条豁免可能等于 20 份读数，`STOCK` 一条只等于 1 次告警。
- 下一步（若继续）：给每条豁免加"金额"字段（对应件数/读数量），把 329 条换成"欠了多少件"的加权数。

> 一句话：**尺子不是让红变绿，是让"绿"必须能被推翻。**

## 二十一、拿尺子量第一笔欠账：`readout_fp` 73 条豁免里 0 条风险（2026-12-12 08:0x）

§二十 给了尺子，但没量过东西。挑最大一笔欠账开工：`readout_fp_baseline.FROZEN_FILES` 73 条。

### 21.1 逐条对账：73 = 4 真读数 + 46 判词卡 + 23 幽灵

| 类 | 条数 | 盘上事实 | 旧规则为什么放过 |
|---|---|---|---|
| 真·测量读数 | **4** | `island_stats_A/B_20261202.json`、两份 `*_parts.json`（mb/verts/faces） | 合理豁免：重算要 Blender / 点云 |
| 判词卡 | **46** | `uv/*_uv.json` 全文只有 `vt` 一个数（"有没有 UV"） | 规则按目录全收，布尔判断也算"读数" |
| 幽灵豁免 | **23** | `defect/*` 文件早被删，名单还留着 | `gone` 判据写的是 `- {f for f in frozen if not exists}`，**不存在即静默排除** |

幽灵那条最刺眼：名单越陈旧，"名单缺项"越漂亮。**一个只对"存在的文件"对账的检查，
天然会对"消失的文件"失明**——这正是用户说的"抓不住，然后改规则"的机制之一。

### 21.2 三处改动（每处都有会红的负控）

1. **规则 16 收窄范围**：JSON 里除 `vt` 外没有任何数值字段 → 不进指纹契约。46 条由此合法出名单。
2. **`gone` 不再排除不存在件**：幽灵进"名单缺项"报出来，逼人删。
3. **`_entry_kind` 缺件返回 `missing`**：此前一个"台账有名、盘上无件"的条目（并发会话的
   `phantom_calib`）让 `toollint` 直接 `KeyError`/`FileNotFoundError` 崩成 rc=2——**"没判"冒充"有违规"**。
   现在进 `kinds["missing"]` 桶，`tools-registry` 的「缺文件 N」第一次能印出来。

负控：`_rigcheck/tests/test_readout_fp_scope.py` 三例——判词卡不报、真测量缺指纹必红、幽灵必现。
`rulebench` 声明负控 7 → **8**，`readout-fp` 从"存量无尺"移出。

### 21.3 尺子读数（同一把，前后对比）

| 指标 | §二十（08:0x 前） | 现在 | 变化 |
|---|---|---|---|
| 声明负控 | 7 / 28 | **8 / 28** | +1（readout-fp 有了尺） |
| 存量无尺 | 21 | **20** | −1 |
| 豁免合计 | 329（首版 299，+30） | **260**（首版 299，**−39**） | −69 |
| `readout_fp` 一条 | 73 | **4** | −69 |

**净减 69 条豁免，等于"改规则记账"第一次是负数。** 之前所有轮次这张表都在涨。

### 21.4 剩下 4 条怎么办（不做，先记账）

要补指纹得重算：`island_stats` 需要 UV 岛统计（`uv/uv_island_stats.py` 可离线跑），`parts` 只需
读 OBJ 数面数（`obj` 解析，**不需要 Blender**）。也就是说这 4 条里有 2 条其实当下就能补——
只是优先级低于主线，登记在此，不假装解决。

## 二十二、37 条规则的分组能力，以及"再引入一个参考项目"会打掉哪几条（2026-12-12 09:0x）

### 22.1 先把量程补全：账上原来漏了钩子

`rulebench` 此前从 `toollint(full)` 的打印里取规则名，得 28 条。但 pre-commit 跑的是
`run_fast` 的 10 条，其中 **9 条不在账上**（`exit-code / test-exit / dead-fallback /
polygon-fan / atomic-tmp / import-order / silent-broad-except / asset-name / banner-visible`）。

> 也就是说：**每次提交都会用的那道门，90% 无法被负控证伪**。尺子一直在量一条没人走的门。

补全方式：从 `rules = [...]` 那张表里取名字（钩子走循环打印，字面量正则抓不到——这本身
就是"读数依赖打印文案"的脆弱处）。现读数：**规则 37 / 声明负控 8 / 存量无尺 29 / 未声明 0**。
37 里有 1 组同规则双名（`asset-name` ≡ `hardcoded-asset-name`），实体规则 **36** 条。

### 22.2 分组能力表

| 组 | 条数 | 有负控 | 组内规则 | 引入新项目后 |
|---|---|---|---|---|
| G1 入口/台账/索引 | 8 | **2** | tools-registry、scripts-increment、index、index-coverage、entry-conv、shim-copies、accounts-missing、banner-visible | 3 条直接不适用（见 22.3-2） |
| G2 代码卫生（静态） | 9 | **1** | unbound-name、exit-code、test-exit、dead-fallback、polygon-fan、atomic-tmp、import-order、silent-broad-except、def-drift | 只看根级文件 → 子目录全瞎 |
| G3 判词/输出纪律 | 2 | **2** | rc-wording、stdio-guard | 绑定本仓 0/1/2 语义 |
| G4 口径镜像 | 6 | **0** | uv-mirror、flag-spec-mirror、render-common-mirror、uv-code-tables、outfit-source、tripo-config | 只比自家脚本之间，新项目永不进来 |
| G5 读数契约 | 4 | **2** | readout-fp、readout-abs-path、reports-root-frozen、three-cache-fresh | 键名/落点写死，且会拿本仓名单跨项目假红 |
| G6 Blender/资产 | 6 | **1** | blender-path、blender-dep、pose-mode、manifest-ref-safety、hardcoded-asset-name、asset-name | 名字表来自本仓 status.json |
| G7 文档 | 2 | **0** | docs-refs、docs-work-refs | 绑定 `docs/NNNN-` 与 016 五层 |

能证伪的只有 G3（2/2）与 G5（2/4）。**G4 六条一条尺都没有，却是最容易被"新参考项目"撬动的
那一组**——它们判的全是"我们自己的几个脚本说法一致"。

### 22.3 六类失效（都做了实测，不是推测）

造一个"新参考项目"的迷你树（`pipeline/` 3 个违规文件 + 根级 `main.py` + 自己的 `reports/`），
四个违规文件分别踩 unbound-name / dead-fallback / exit-code / 写死资产名：

1. **子目录失明**。`_scan()` 是 `here.glob("*.py")`，扁平。实测：`unbound-name` 0 命中、
   `exit-code` 0、`dead-fallback` 只报根级那 2 处、`asset-name` 0 —— 子目录里 3 个违规文件
   **一条都没抓到**。全仓现状：全树 1,337 个 `.py`，根级 847，子目录 **490（37%）** 在静态规则视野外
   （其中 `core/` 27、`parts/` 11、`papers/` 24、`import bpy` 103 个）。
2. **入口不是 `run.py` 就崩**。`check_tools_registry` 对没有 `run.py` 的树直接
   `FileNotFoundError` → rc=2「没判」。新项目用 `main.py` / pytest 口径时，台账整条不适用，
   而读数呈现的是"拒判"，不是"不适用"。
3. **读数契约不可移植**。`SCOPES` 写死 `part/uv/defect/texture/g1gate` 六个落点、键名写死
   `src_sha* + *rev*`。实测新项目自带的 topology 读数（键为 `edge_len_p95`、`flipped`，落在它自己的 reports 下）
   **完全不在判据范围**（0 判）；反过来，它还会拿**本仓**的 `FROZEN_FILES` 去比，报出
   "名单缺项 4"——跨项目假红。
4. **资产名规则静默跳过**。`asset_names()` 从本仓 `reports/status.json` 派生；没有该文件就
   `return set()`，规则 25 直接空转（注释写的是"不误红"，代价是新项目的角色名写死永远不报）。
5. **口径镜像只对内**。`uv-mirror` / `flag-spec-mirror` / `render-common-mirror` 判的是
   **我们自己 3~11 个脚本之间**的常量是否一致。新项目自带一套 UV/TEX 码表时，两条码表
   永远不会被放在一起比。
6. **结构假设**。`accounts-missing` 见不到 `reports/.git` 就 `return None`（账仓没分家时的
   兼容分支）；第五个仓并进来、或账仓不再独立时，这条静默跳过而不是报"我不适用"。

反方向也实测过：按我们的规矩把新件铺到**根级**，一个文件就是 4 条红
（`scripts-increment` + `index-coverage` + `tools-registry` 未收编 + 016 缺行，`phantom_calib.py`
当天的实况）。两条路都不通：**放子目录 → 全瞎；放根级 → 四条红修不动，只能 `SKIP_PRECOMMIT=1`。**

### 22.4 该改的三处（按性价比排序）

1. `_scan()` 加 `scope`：默认根级，显式白名单可递归；并把"这次扫了多少文件"打进读数——
   **失明要可数**，否则 490 个文件永远是隐形的。
2. 读数契约外置成每项目一份 `readout_contract.json`（键名 + 落点 + 名单文件），
   `readout_fp_baseline` 按项目分文件，禁止跨项目共用一张 FROZEN。
3. `tools-registry` / `entry-conv` 对"没有 run.py 的树"返回 **skipped**（并计入读数），
   不再 `FileNotFoundError` 冒充"拒判"。

## 二十三、与 hello-3dneko 同尺对照：9 条通用判据递归扫过去（2026-12-12 10:0x）

### 23.1 方法：给尺子加一个「量别人」的入口

`python _rigcheck/toollint.py --tree <目录>`：只跑 9 条**与项目约定无关**的判据
（未绑定名 / 退码 / test 退码 / 死兜底 / 多边形扇 / 原子写 / import 顺序 / 静默吞异常 / 重定义），
强制递归，逐条打印命中数与前 5 条位置。对方仓只读，不改一个字节。

### 23.2 同尺结果

| 判据 | hello-3dneko | 本仓 `_rigcheck`（活代码） |
|---|---|---|
| 文件 / 行 | 168 / 52,735 | 1,310 / 241,077 |
| unbound-name | **21** | 1 |
| dead-fallback | **57** | 8 |
| silent-broad-except | 13 | **45** |
| import-order | 0 | 4 |
| def-drift | 2 | 2 |
| exit-code / test-exit / polygon-fan / atomic-tmp | 0 | 0 |
| 合计 | **93** | 60 |
| 密度（处 / kLOC） | **1.76** | **0.25** |

**同尺下我们低 7 倍**，但这不是"我们代码更好"的单方面结论：我们的 45 条静默吞异常是
**多年被这条闸压着**的存量（增量 0），他们的是新鲜分布。两边的 dead-fallback 都高
（57 vs 8，折密度 1.08 vs 0.03）——说明这是行业级写法习惯，不是谁的个性缺陷。

### 23.3 抓到他们一个真 bug（可执行级）

`blender_scripts/uv_hd_retex_uv.py:314`：

```python
"region_method": "…semantic areas" if corset else "normal orientation",
```

全文件搜不到 `corset` 的定义，所在函数 `prepare_uv(obj, root, front, size, margin, profile)`
的参数表里也没有 → **执行到这行必然 NameError**。他们 162 个 pytest 没覆盖（Blender 专用路径）。

另外 20 条未绑定名的分档（人工看上下文）：

| 名字 | 条数 | 性质 |
|---|---|---|
| `phase` / `log` / `args` / `agent` | 19 | 编排器 `exec` 注入的全局 → 脚本不能独立运行，属"可移植性"缺陷，不是崩溃 |
| `WORKSPACES` | 1 | 被 `globals().get("WORKSPACES")` 守住，**误报** |
| `corset` | 1 | **真 bug** |

⇒ 规则 12 在外部代码上的精度：**21 条里 1 条真 bug、19 条可解释、1 条误报**（真阳性 5%，
但每条约 0.4 秒的成本，比人读快三个数量级）。

### 23.4 今天为了让这把尺子能横向量，改了什么

| 改动 | 前 | 后 |
|---|---|---|
| 三态（pass / fail / **skip**） | 无 run.py → `FileNotFoundError` rc=2；其余空列表读成绿 | 5 条明确「不适用」，0 崩溃 |
| 视野可数 | 每个判据只扫根级，492 个子目录文件隐形且不报 | 每次 lint 首行报「根级 850 / 全树 1,342 / 492 视野外」 |
| `TOOLLINT_SCOPE=all` | 无递归开关 | 显式递归（`--tree` 自动打开） |
| 命中归属 | 报 basename，递归下同名互相冒名 | 报相对路径 |
| 规则 16 / `_entry_kind` 三处 | 被并发提交覆盖回旧版（幽灵豁免复活、缺件崩溃） | 已复活并加注释说明为何不能回退 |

### 23.5 下一步（按顺序，一个个来）

1. **45 条静默吞异常分档**：先分 tests / 活代码，活代码里的逐个加日志或收窄 `except`——
   这是本仓当前最大的一笔可量化欠账（45 > 我们任何一条规则的命中数）。
2. **把 `corset` 这类错误变成负控**：现有规则 12 的负控只钉「删了赋值还读」（`fr` 那个形状），
   不钉「分支里用了从未存在的名字」。补一个 fixture，防止判据退化成只认赋值删除。
3. **生成侧**：先抄 `lid_geometry` 五个系数不动，做贴图帧眨眼（1–2 天）验证管线，
   再谈重拓扑/烘焙的闭环（§七 的三条路线）。

## 二十四、摸牌第一轮：六种通用气味，以及「断言当校验」的 47 条（2026-12-12 10:5x）

上一节只用 9 条静态判据。这一轮换了六种与语言习惯有关的形状（`_rigcheck/probes/probe_catalog.py`，
自检 4 例：每种形状必中一次、测试件豁免 assert、干净文件 silent、语法错文件不崩）：

| 气味 | hello-3dneko（168 件 / 52.7k 行） | 本仓 `_rigcheck`（1,348 件 / ~25 万行） |
|---|---|---|
| mutable-default `def f(x=[])` | 0 | 0 |
| bare-except `except:` | 0 | 0 |
| **assert 当运行时校验** | **48** | 60 |
| shell=True | 0 | 0 |
| eval / exec | 0 | 20（全在等价性探针，有意 exec 老实现） |
| 字典字面量重复键 | 0 | 1（我自己的 `infrastructure/ci/rulebench.py`，已删） |

零的那几行不是"他们更干净"，是**这批形状在他们那套写法里不出现**（他们不用 shell=True、
不手写 eval）。分布不同，尺子就得换。

### 24.1 他们的校验层是 assert 搭的

47 条 assert 落在 8 个 `verify*/check*` 函数内部，最大一处
`tests/verify_gre_p5.py::verify()` 一个函数 23 条：

```python
def verify(uv_layers=0, manifold=False):
    assert uv_layers >= 1, "no uv"
    assert manifold, "non-manifold"
    print("PASS")
```

实测：

| 跑法 | 结果 |
|---|---|
| `python demo_assert.py` | `AssertionError: no uv`，rc=1 |
| `python -O demo_assert.py` | **打印 PASS，rc=0** |

也就是说：任何人用 `-O` 或 `PYTHONOPTIMIZE=1` 跑一次他们的验收，**6 柱 validator 全部空转，
输出仍然是 PASS**。这不是风格问题，是"验收结论可被优化器删除"。

同口径我们 **0 条**：闸一律走 `rc`（0 合格 / 1 违规 / 2 没判成）+ 打印判词，`-O` 不影响行为。

### 24.2 摸牌摸到自己

- 45 条静默吞异常 = **42 条活代码 + 3 个测试件**；最大单件 `viewer/viewer_serve.py` 11 条（HTTP 请求边界，
  属"边界合法但应当留日志"那一档，不是 bug）。
- `dup-dict-key` 唯一命中是 `infrastructure/ci/rulebench.py` 自己：`hardcoded-asset-name` 写了两遍，后值静默覆盖前值。
  已删。这条恰好证明该形状在本仓真实存在——不是教科书例子。
- 20 条 `exec` 全在 `probe_*_equiv.py` 一类"拿老实现对新实现"的对拍夹具里（`exec(老源码, ns)`），
  2 条已带 `noqa: S102`，属有意用法，不修。

### 24.3 下一步

1. **42 条静默吞异常分三档**：边界合法（加一行日志）／该收窄（列出具体异常）／该删（永远不该发生）。
2. **assert 面进"外来树体检"清单**：我们不欠这条（0），但它是衡量别人验收强度的好指标——
   47 条 vs 0 条，一比就知道谁的验收能被 `-O` 抹掉。
3. **第二轮摸牌换运行时形状**：`open()` 不关、类属性可变、TOCTOU（先查后写）、
   `except` 里 `return None` 掩盖失败——这批需要执行期证据，不能只靠 AST。

### 24.4 第二轮摸牌（运行时形状）：四新形状 + 一次「尺子自己错了」

| 气味 | hello-3dneko（168 件 / 52.7k） | 本仓 `_rigcheck`（1,348 件 / 246.4k） | 密度（处/kLOC） |
|---|---|---|---|
| `open()` 不在 `with` 里 | **0** | **407** | 0 vs 1.65 |
| 绝对路径字面量 | 0 | 58 | 0 vs 0.24 |
| `except → return None` | 13 | 63 | 0.25 vs 0.26 |
| 未定种随机 | 0（第一版误报 11） | 0（第一版误报 2） | — |

**这轮结论是双向的，必须并排写：**

- 他们**资源管理零缺陷**：168 个文件没有一处 `open()` 裸用。我们 407 处
  （`open(p).read()` 一行流，CPython 靠引用计数关掉，PyPy / `-W error::ResourceWarning` 下就是泄漏）。
- 我们**验收不可被优化器删除**（0 vs 47）、**绝对路径**也有账可查（58 条，34 条在根级）。
- `except → return None` 两边同密度（0.25 vs 0.26）——这不是谁的个性，是 Python 的通用诱因：
  "出错就当没数据"，下游把失败读成"没有"。

### 24.5 这一段最该记的不是数字，是尺子自己错了两次

「未定种随机」第一版判据只认 `seed(`：

- 参考仓 11 条命中，**全部是误报**——他们写的是 `np.random.default_rng(2026)`；
- 本仓 2 条命中，也是误报——`RandomState(0)` 与调用方注入的 `rng`。

补了 `default_rng(常量)` / `Random(常量)` / `RandomState(常量)` / 注入型 `rng=None` 四种已定种写法
之后，两边都归零。**一个全哑的判据比没有更贵**：它给出"两边都干净"的安慰，实际什么都没测。
所以这条探针现在标为「精度不足，结论不可用」，留在目录里但不出结论。

### 24.6 下一步

1. **407 处 `open()` 裸用**：不值得 407 次手改，值得一条新规则 + 冻结基线（只拦增量），
   和 `scripts_root_baseline` 同型。这是本轮挖到的本仓最大一笔可量化欠账。
2. `except → return None` 126 条（两边合计）里，先分"边界合法"与"掩盖失败"两档，
   只修后者；参考仓的 `studio_mcp.py` 三处值得单独看。
3. 第三轮换**跨文件形状**：同名函数多实现、口径常量散落、`sys.path` 操纵——这些需要图而不是单文件 AST。

### 24.7 第三轮：跨文件同源分叉（需要图，不是单文件 AST）

判据：同名函数在 ≥2 个文件里、且源码相似度落在 0.55–0.995（完全一样 = 无害重复；
差异大 = 本来就不同）。`main/__init__/run/setUp` 排除。

| | hello-3dneko | 本仓 `_rigcheck` |
|---|---|---|
| 跨文件同名函数组 | 43 | 355 |
| 疑似同源分叉对数 | 12 | 22 |
| 最像的一对 | `download` 4 份，0.78–0.90（都在 `pipeline/modeling_providers.py`） | `rot_w` 0.986、`eval_world` 0.975（`skirt/skirt_cascade_probe.py` ⟷ `skirt/skirt_stress_pose.py`） |

两边都有真问题，形状相同、位置不同：

- **他们**：`modeling_providers.py` 里 4 个 `download()`（第 446/613/760/867 行）两两相似 0.78–0.90——
  四个下载后端各抄一份，改超时/重试规则时要改四处，漏一处就是"某个后端永远不重试"。
- **我们**：`rot_w` / `eval_world` 这两个几何小工具在 `skirt/skirt_cascade_probe.py` 与
  `skirt/skirt_stress_pose.py` 里各有一份，相似度 0.986 / 0.975；`wverts`（权重求和）在三处
  （`skirt_ray_pen` / `skirt_clearance_probe` / `skirt_vol`）相似 0.879。
  **裙摆类检查共用同一套几何判据却各抄一份**——这比"代码丑"严重：两份一旦分叉，
  同一条裙在两个检查里会得出不同结论。

### 24.8 本轮的净产出与下一步

产出：`_rigcheck/probes/probe_catalog.py`（10 种形状，7 例自检）、`toollint.py --tree`（9 条通用判据递归）、
判据三态（pass/fail/skip）、视野读数、`SCOPE` 开关。全部有负控/自检。

下一步按欠账大小排：

1. **407 处 `open()` 裸用** → 新规则 + 冻结基线（只拦增量），同 `scripts_root_baseline` 形状。
2. **裙摆几何三份 `wverts` / 两份 `eval_world`** → 收口成一个 `skirtgeom` 共用件，
   用「同一裙、三个检查、同一读数」做验收（差异必须为 0）。
3. `except → return None` 126 条（两边合计）分档，只修掩盖失败那档。

## 二十五、规则 26 落地：`open()` 裸用从「407 条欠账」变成「只拦增量」（2026-12-12 11:4x）

### 25.1 判据与三读数

`open()` 的 Call 沿父链 6 层内找不到 `With/AsyncWith` ⇒ 命中。
对账不是「总数 = 0 才绿」，而是三个数（同 `name_lint` 范式）：

| 读数 | 含义 |
|---|---|
| `new` | 超出冻结计数、或新文件里的调用点 → **红** |
| `debt` | 冻结存量（318 处 / 200 个文件，根级口径） |
| `shrunk` | 清单可收紧的文件（存量降了却不改清单 → 提示，避免"白条越攒越多"） |

为什么不在钩子里硬红：407 条一次改不完，硬红只会让所有人学会 `SKIP_PRECOMMIT=1`
（docs/738 的教训）。冻结 + 只拦增量，才能让"新写的代码不再增加"这句话成立。

### 25.2 首建读数

```
toollint/open-ww：新增 0 / 存量 318（200 个文件）/ 待收紧 0
```

全树（含 `archive/`、`.work/`）407 处；根级口径 318 处，落在 200 个文件里——
最多的单件是 `viewer/viewer_serve.py` 与若干一次性探针。

### 25.3 挂载点

- **全量 lint**：每次打印三读数，`new > 0` 才 `rc=1`；
- **pre-commit**（`run_fast`）：只判**本次改动的文件**，同样只拦超出冻结计数的；
- **尺子账**（`rulebench`）：`open_ww_baseline.FROZEN` 进债务表，防止有人悄悄把 318 调成 400。

### 25.4 这一节顺带修掉的两个自身缺陷

1. **门禁自己就有一处裸 `open()`**：`toollint.py:495` 的 `open(p).read()`。规则先抓到的是
   写规则的人——已改成 `Path(p).read_text()`。
2. **尺子的首版大小算错**：`rulebench` 对「按文件计数」的清单用 `len(dict)` 报首版，
   318 处被说成 200 个文件，账面凭空 **+118**。改成"值全是整数就求和"后：
   `open_ww 318 / 318 / 0`，合计豁免 **578 条（首版 617，净 −39）**，与上一轮同向。

### 25.5 下一步

1. 把 318 处按文件切出"最值得先改的 20 件"（写文件的、`"w"` 模式的优先——异常路径可能留半截）；
2. `except → return None` 63 条分档（边界合法 / 掩盖失败），只修后者；
3. 裙摆几何三份 `wverts` 收口——验收判据是"同一条裙三个检查读数差 = 0"，不是"代码变短"。

### §二十五.6 规则 27：`json.dump(obj, open(p,"w"))`（122 处 / 105 文件）

**形状**：`ast` 找 `json.dump` 的第二参是**裸 `open()` 调用**（不是变量）。全仓 122 处，105 个文件；根级 118。

**为什么算缺陷**：仓里早就有 `rigcheck_util.write_json(path, obj, atomic=True)`（:912，tmp + fsync + rename）和 `atomic_write_text`（:1044）。手搓的代价不是慢，是**半截**：进程崩在中途、断电、被 `kill -9`，目标文件就是坏 JSON。而 §二十一把规则 16 改成"解析失败=红"之后，这只能让你**发现**读数坏了，救不回被覆盖的那份。

**落地**：
- `toollint_rules.inline_json_dump / check_inline_json_dump`（按文件冻结，只拦增量）；
- `_rigcheck/infrastructure/lint/json_atomic_baseline.py` 冻结 105 文件 / 122 处；`tests/test_json_inline_dump.py` 4 例；
- 挂全量 + `run_fast` 钩子一行；`rulebench` 负控 + 债务表；
- 读数：`toollint/json-atomic：新增 0 / 存量 122（105 个文件）`。

**上线即生效的证据**：同一跑次里 `open-ww` 报 `cloth/cloth_bake_ssd.py:415` 新增 1——并发会话刚加的件，第一条规则就咬住了。规则是活的。

**顺带说清楚`write_json` 该怎么用**：`rigcheck_util.write_json(p, obj)` 默认 `atomic=True`；读回时 `json.load` 半截会炸——这正是期望行为，比拿到半份读数继续算账要好。

### §二十五.7 `_cliop` 全仓无定义：15 个脚本的 arg() 一调必炸

**发现路径**：不是专门找的。规则 27 落地后想把 7 处 `open(p,"w")` 改原子写，`bind/bind_flow.py` 改错了引用名（`ru` 未绑定）被 `unbound-name` 当场抓住——顺着看同一份报错列表，15 条长得一模一样的 `_cliop` 冒出来。

**病根**：15 个 skirt/cloth 脚本（`skirt_vol` / `skirt_vis` / `skirt_hit_audit` / `cloth_sim` …）都写着

```python
def arg(name, default):
    return _cliop(argv, name, default, eq=True)
```

而 `_cliop` **全仓无定义**：`grep -rn "def _cliop"` 命中 0 次。不是漏 import，是那个函数从来没被写出来过。后果：任何脚本只要调用 `arg()` 就 `NameError`——`skirt/skirt_vol.py:122` 第一行就调 `arg("angles", ...)`，也就是说这些脚本**一步都跑不动**。

为什么长期没被发现：全部是 `blender -P` 专跑路径，pytest 摸不到；语法检查看不见（未绑定名是运行时错误）；它们上次真跑大概是几个月前，之后参数被硬编码改了默认值，谁也没再走命令行分支。

**修法**：`rigcheck_util.cliop(argv, name, default=None, eq=True)` 做唯一实现——先认 `--k=v` / `k=v`（`eq=True` 的来历），再认 `--k v`；都没有给 default，且 default 原样返回（不转类型，调用方自己 `float()` / `split()`）。15 个脚本统一 `return ru.cliop(...)`，import 放到 `sys.path` 自举**之后**（放前面会被规则 26 的姊妹判据抓：import 早于路径自举，Blender 下起不来）。

**读数**：`unbound-name 16 → 0`；`tests/test_cli_opt.py` 5 例（等号双横线 / 裸等号 / 空格形 / 缺省原样 / 带 flag 无值不吞下一个 flag）。

**教训**：这次的价值不在"修了 15 个文件"，而在**判据串联**——一条规则抓到一个小错（`ru` 未绑定），同一张报错表里另一类名字（`_cliop`，出现 15 次）就现形了。判据真正的作用是**让人看见同一类错误的规模**，单点修复只是附带。

### §二十五.8 并发事故：另一会话正在做同一件事，而且做坏了一半

改完复跑，`import-order` 从 0 跳到 **24**。看 `git status`：104 个文件被改，`anim/anim_check.py` 的 diff 是

```
+from rigcheck_util import write_json  # noqa: E402  （读数落盘唯一写法：…）
-json.dump(list(old.values()), open(p, "w"), ...)
+write_json(p, list(old.values()), indent=1)
```

即另一会话正在做**和我同一天同一件事**（json → write_json 原子写），批量 104 个文件。方向对，细节错：24 个 Blender 脚本在文件头直接 `from rigcheck_util import write_json`，而这些脚本**没有 `sys.path` 自举**——`blender -b -P anim/anim_check.py` 下 `rigcheck_util` 根本不在 `sys.path` 上，脚本立刻 `ModuleNotFoundError` 起不来。

正确写法只有两种：①`sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))` 之后 import；②在用到的地方局部 import（`def _w(p,o): from rigcheck_util import write_json; ...`）。批量替换脚本不会自己想到这一层——**这正是"新规则上线即咬住并发新件"的第二次实证**：`import-order` 判据存在的意义就是替这种批量改造兜底。

处置：这 24 个文件是别人在飞的工作面，**不动**（改了会撞车）。已把明细与修法留在本节，等他们提交后再统一收。

### §二十五.9 json 原子写清零：122 → 0（一天之内）

两边并行做同一件事，加起来把这一类关死：

| 谁 | 改了什么 | 处数 |
|---|---|---|
| 另一会话 | 批量 104 文件 json → write_json | ~95 |
| 本会话 | 关键读数/合同 7 处（首日） | 7 |
| 本会话 | 剩余 27 处（AST 逐点重写，含多行调用） | 27 |
| 合计 | | **122 → 0** |

**基线归零但表留着**：`json_atomic_baseline.FROZEN = {}`。空表不是摆设——下次谁再手搓一行 `json.dump(x, open(p,"w"))`，读数立刻从 `新增 0 / 存量 0` 变成 `新增 1 / 存量 0` 并判红，不需要重新建表。**冻结清单的价值在"闸门形状"，不在"数字大不大"。**

**顺带收益**：`open-ww` 318 → **196**（同一批裸 open 随 json.dump 一起消失），豁免合计 739 → **456**。

**转换口径（给后来者）**：`json.dump(OBJ, open(P,"w"), indent=1)` → `write_json(P, OBJ, indent=1)`。两处语义变化要知道：①没写 `indent` 的从「默认分隔符」变「紧凑分隔符」（`{"a": 1}` → `{"a":1}`），JSON 语义不变、字节变了；②`ensure_ascii` 统一成 False，中文不再转 `\uXXXX`。这两点对读侧无影响（都是 `json.load`），但**别拿字节哈希当指纹**——`readout_fp` 用的是内容归一化后的指纹，不受影响。

### §二十五.10 25 个 Blender 脚本：批量改造的代价与自举写法

§二十五.8 里说的 24 处，收尾时是 **25** 处。分两种：

**A. 全文件没有自举（16 个）**：`anim_check` / `chain_gap` / `part_join` / `rig_structure` / `skirt_lod` … 文件头直接 `from rigcheck_util import write_json`。`blender -b -P anim/anim_check.py` 下 `sys.path[0]` 是 Blender 二进制目录，脚本目录**不在**——`ModuleNotFoundError`，脚本起不来。

**B. import 排在自举之前（9 个）**：`fit_probe` / `island_pick` / `shell_map` / `split_atlas` / `weight_influence_audit` … 文件里确实有 `sys.path.insert`，但在 import 之后。同一句话：`sys.path` 还没改就 import，等于没改。

**统一修法**（写死在脚本头部，两行）：

```python
import os as _os, sys as _sys  # noqa: E402  （Blender -P 下脚本目录不在 sys.path）
_sys.path.insert(0, _os.path.dirname(_os.path.abspath(__file__)))
```

已用 `tests/test_blender_bootstrap.py` 把这个条件**复现成测试**：`python -c "exec(compile(...), {'__file__': p})"` 从另一个 cwd 跑，此时 `sys.path[0]` 是 cwd 不是脚本目录——和 Blender 同构。不自举 → `ModuleNotFoundError`；自举 → `pong`。这条测试比"我记得 Blender 是这样"可靠，也是以后任何人改批量脚本时的护栏。

**为什么这类错只有判据能兜**：批量替换脚本看的是"这行长得对不对"，看不见"这行在目标运行时能不能 import"。`import-order` 判据看的是**位置关系**（import 相对自举的先后），恰好是批量替换最容易破坏、单测最难覆盖的那一层（全部 bpy 依赖，pytest 起不来）。

### §二十五.11 读回侧收口：`json.load(open(p))` → `read_json(p)`（132 处）

写侧（规则 27）清零之后，读侧还剩同一类毛病：`json.load(open(p))`。

**两个毛病**：①文件句柄靠引用计数回收，CPython 之外不保证；②`open()` 用 locale 默认编码，换台非 UTF-8 locale 的机器读中文读数就炸。仓里已有 `write_json` 唯一写入口，却没有对应读入口——于是 132 处各写一遍。

**实现**：`rigcheck_util.read_json(path, default=_UNSET)`——显式 UTF-8 + `with`；文件不存在时**默认抛**，传了 `default` 才回退；坏 JSON 照旧抛 `JSONDecodeError`（半截读数该炸，不该静默当空）。

**批改口径**（AST，不是正则）：
- 只改 `json.load(open(X))` 与 `json.loads(open(X).read())`；
- `open` 的模式只接受 `r`/`rt`（或省略），`encoding` 只接受 `utf-8`——其余一律跳过，不动二进制与 GBK 读；
- 实测改 65 文件 / 78 处；剩余 54 处是带 `encoding='gbk'` 或写模式的，故意不动。

**读数**：`open-ww 196 → 118`（79 文件）；`json-atomic 0`；`unbound-name 0`；`import-order 0`；豁免合计 739 → **378**。

**批改过程中踩的坑（都已修，记录以备后来者）**：
1. 三处把 import 插进了多行 `from rigcheck_util import (...)` 的括号中间 → `IndentationError` / 语法错；多行 import 只能追加在最后一个 name 后。
2. 三处把 `read_json` 追加在行尾注释**之后**（`# noqa: E402, read_json`）→ 名字根本没导入，`unbound-name` 当场抓到 13 条。**判据替批改兜了底，这就是为什么批改必须跑闸门再说完成。**
3. 两处 import 插在 `sys.path.insert` 之前。

### §二十五.12 规则自身的一个误判：`import-order` 的基准错了

批改后 `import-order` 报了 2 条，看着像我又改错了，查下来是**规则基准选错**：

- `pose/pose_canonical.py`：第 36 行 `sys.path.insert(0, HERE)`、第 38 行 `sys.path.insert(0, dirname(HERE))`、import 在第 37 行——**完全正确**（36 行已经自举了），但规则偏好"带 dirname 的那条"，基准落到 38 行 → 判 import 早于自举。
- `rig/rig_stub.py`：模块级第 31 行已自举，函数体内第 103 行又插一次——规则取了 103 行当基准 → 第 32 行的 import 被误判。

**修法**：基准 = **第一处模块级 `sys.path.insert`**（顶格，或顶格 `if …:` 的下一层缩进），不再要求 dirname，不再把函数体内的插入当基准。

这是"改规则"，但性质是**修尺子**不是**纵容违例**：旧基准与"模块级 import 能不能解析"没有因果关系；新基准与之一一对应。判断标准只有一条——改完之后，规则还能不能抓住真正起不来的文件？能：`tests/test_blender_bootstrap.py` 里"不自举必 ModuleNotFoundError"的例子仍然红。

## §二十六 第四轮摸牌：语法层「跑到就炸」的十类

前几轮摸的是资源/并发/编码（§二十四），这一轮换口味：专找**静态可判定、运行时必炸**的形状。新增 `_rigcheck/probes/probe_syntax.py`，10 个探针，同一把尺子跑两个仓。

| 探针 | 查什么 | 本仓 `_rigcheck`（1,371 件 / 24.6 万行） | 参考仓 hello-3dneko（168 件 / 5.3 万行） |
|---|---|---|---|
| fmt-arity | `"%s %d" % (a,)` 占位符 ≠ 实参 | **0** | 0 |
| dup-def | 同作用域重名 def，后者覆盖前者 | **3**（根级 1） | 0 |
| unreach | `return/raise` 之后的代码 | **1** | 0 |
| join-abs | `os.path.join(a, "/abs")` 前缀被丢 | **0** | 0 |
| ret-finally | `finally` 里 return/break | **0** | 0 |
| bare-raise | except 外的裸 `raise` | **0** | 0 |
| float-eq | 与浮点常量 `==` | 97（48 文件） | 5（3 文件） |
| dict-mut-iter | 遍历中 pop/del 同一容器 | **0**（首版 6 条全是假阳性） | 0 |
| max-empty | `max(xs)` 无 default | 1,981（515 文件） | 263（36 文件） |
| except-pass | `except X: pass` | **115**（70 文件；根级 97/56） | 30（13 文件） |

**结论分三档**（沿用 §二十四 的规矩：精度不足的不出结论、能咬住增量的做成规则、规模太大只做画像）：

**① 做成规则（存量冻结，只拦增量）**
- **规则 28 `except-pass`**：`except (AttributeError, TypeError): pass` 这类，把"崩掉的分支"变成"看起来跑完了"。与既有 `silent-broad-except` 的区别：那条抓「宽 except + 返回空」，这条抓「窄类型 + 完全不动」。基线 `except_pass_baseline.FROZEN` = **97 处 / 56 文件**，测试 4 例。
- **规则 29 `dead-defs`**：重复 def + 不可达代码，基线 0（挖到的 4 处**当场修完**）：
  - `hair/hair_bind.py` 两份并查集都叫 `find`：第 35 行那份用 `parent`、第 229 行那份用 `par`，后者静默覆盖前者 → 第二份改名 `_find_par`，两套索引空间各归各；
  - `tests/test_docs_lint_evidence.py` 两个同名测试（138 / 440 行）：**前一个从未被 pytest 收集**，且断言与后者逐字相同 → 删前一份；第三处同名（148 行）同理删前一份；
  - `tests/test_bind_na.py:86`：`raise SystemExit(...)` 之后的 `print("PASS")` 永远不执行 → 改成 `if rc == 0: print(...)` 再 `raise SystemExit(rc)`。**这条最讽刺：一个"PASS 提示"从来没打印过，谁也没发现，因为测试退出码是对的。**

**② 只做画像，不做判据**
- `max-empty` 1,981 处：空序列 `max([])` 确实会 ValueError，但绝大多数序列在构造处就不可能为空（`[o for o in bpy.data.objects if ...]` 之后紧跟 `[0]` 才是真风险）。这个数当**风险画像**用——本仓 8.0 处/kLOC、参考仓 5.0 处/kLOC，同一量级，不值得为它加闸。
- `float-eq` 97 处：抽样 12 条，**大半是有意的**——`worst == 0.0` 是等价性对拍（同一串运算比字节）、`hf == 1.0` 是缩放因子恒等。按 §二十四 的教训，精度不足的探针不升级成规则，否则就是"抓不住就改规则"的反面教材。

**③ 两边都是 0**
`fmt-arity` / `join-abs` / `ret-finally` / `bare-raise` / `dict-mut-iter` 全 0。**0 不是"没查"，是"查了没有"**——五个探针都各有 2-3 个负向用例守着（`tests/test_probe_syntax.py`），改坏了会先红。

**探针自己错了两次（同 §二十四 的教训，再记一笔）**：
1. `fmt-arity` 首版报 60 处，全是 `"%s %s" % pair`（右边是元组变量，数量运行时才知道）→ 只认**元组字面量/常量**，剩 1 处又是 `%-*s`（`*` 吃两个实参）的漏算，补上后归 0。
2. `dict-mut-iter` 首版报 6 处，全是 `for nm in w: w[nm] = …`——**只换值不动键不改大小，Python 允许**。收窄到 pop/del/clear 后归 0。

两次都是「尺子先错」，跟 §二十四 的 `unseeded-random` 一模一样：**探针必须先在已知正确的代码上跑出 0，再去量别人的仓**。

## §二十七 第五轮：文本编码清零 + 两处「判据失明」（冒烟替判据先抓到）

### 27.1 规则 30：文本 `open()` 无 `encoding`

全仓 130 处 / 91 文件（根级 69 / 54）。Linux 上 locale 是 UTF-8，侥幸全通；换 Windows（默认 GBK）读 UTF-8 读数直接 `UnicodeDecodeError`。这类错**只在换机器时现形**，本机永远测不出来。

当日清零：AST 批改只给**文本模式**补 `encoding="utf-8"`，二进制（`rb`/`wb`）不动。69 → 0，`FROZEN = {}` 留空当哨兵。

### 27.2 规则 31：同函数裸 `return` 与返回值混用

21 处 / 19 文件。样例 `anim_walkgen.press_foot()`：一个分支 `return`（None）、一个分支 `return degrees(...)`（float）。调用方拿去减一个 float 就是 `TypeError: unsupported operand type(s) for -: 'NoneType' and 'float'`。这条不批改（语义需要人判断该返回什么），冻结后只拦增量。

### 27.3 判据失明点一：`LOCAL_MODS` 是硬编码的

`import-order` 判据只认 `{"riglib","rigcheck_util","testkit","core","pose_sweep","pose_util"}` 六个名字。仓里**真有** `infrastructure/registry/limits.py`，十几个 Blender 脚本 `import limits`——规则对它们完全失明。

怎么发现的：pre-commit 冒烟跑 `mesh/mesh_health.py` / `part/part_join.py`，报 `ModuleNotFoundError: No module named 'limits'`。**是冒烟先抓到，规则后知后觉。**

修法：`local_mods(here)` = 硬编码名单 ∪ 根目录实际 `*.py` 文件名。**名单必须从盘上取，不能靠人记**——规则写的时候漏一个名字，就等于给整类文件开了永久白名单。

补完又冒出 7 条真命中（`bind_gate` / `hand_accept` / `hand_follow` / `hand_web_cut` / `mesh_health` / `part_join` 六处 import 早于自举），已全部补自举。

### 27.4 判据失明点二：「含 `import bpy`」用的是子串判断

`rigcheck_util.py` 的模块 docstring 里写着「本文件不 import bpy，任何脚本都能用」，规则遂把这个纯 Python 库当成 Blender 入口脚本，拿它第 1458 行的自举当基准，把第 9 行 `import slots` 判红。

修法：AST 找 `Import/ImportFrom`，且**只认模块级**——函数内的 `import bpy`（`rigcheck_util.py:1493` 那种局部用）不改变文件性质。

### 27.5 规则 28 抓到我自己

改 `local_mods` 时写了 `try: … except OSError: pass`，下一个跑次 `toollint/except-pass：新增 1`，指向 `infrastructure/lint/toollint_rules.py:760`——**上午刚立的规则，下午抓住了写规则的我自己**。改成 `is_dir()` 先判，不需要 try。

这是本轮最有说服力的一条：判据不看作者是谁。规则若只对别人生效、对写规则的人无效，那它就是个装饰品。

### 27.6 读数

| 项 | 值 |
|---|---|
| 规则 | 43 |
| 声明负控 | 14 |
| 无尺（带理由） | 29 |
| 未声明 | 0 |
| open-encoding | 130 → **0** |
| mixed-return | 21 冻结 |
| import-order | 7 → **0**（补 6 处自举 + 修 2 个失明点） |
| 全量 `toollint` | **OK**（本会话第一次全绿） |

## §二十八 第七轮：四类新形状，三类是 0；一条旧结论被实测推翻

### 28.1 规则 32：被 import 的模块里 `sys.exit` / `input`（12 处 / 3 文件）

首版探针不看「这个文件有没有被别人 import」，根级报 **150 处 / 110 文件**——几乎全是脚本顶格 `sys.exit(2)` 报用法错误，那是正当的退出码契约。加上「被别的文件 import 过」这个条件后剩 **12 处 / 3 文件**：

| 文件 | 处数 |
|---|---|
| `tools/viewer/cdp_harness.py` | 7 |
| `tools/asset/new_asset.py` | 3 |
| `rig/rig_build_tpose.py` | 2 |

性质：同一句 `sys.exit(2)`，当脚本跑是契约；被 import 成库之后，一次参数错误就把调用方进程杀掉；`input()` 更直接——无人值守管线永远挂在那儿。修法是抛异常，由入口统一转退出码。

**这条再次说明「判据的分母是语义」**：同一个语法形状，脚本里是正确写法、库里是缺陷。判据必须带上「这个文件扮演什么角色」才不是噪声。

### 28.2 三类新形状，两边都是 0

| 探针 | 查什么 | 本仓 | 参考仓 |
|---|---|---|---|
| glob-first | `glob(p)[0]` / `listdir(d)[0]` 选中哪个不确定 | 0 | 0 |
| eq-none | `x == None`（应为 `is None`） | 0 | 0 |
| listdir-unsorted | `listdir` 未排序直接写盘 | 0 | 0 |
| format-arity | `"{} {}".format(a)` 字段数不符 | 0 | 0 |

`glob-first` 为 0 是**真没想到**——这个仓到处是「找最新一版 blend」的需求，按我的预期至少该有几处。实测它们都先 `sorted(...)` 再取，或者按 mtime 排。0 是查了没有，不是没查。

### 28.3 实测推翻我上午的推断：规则 31 不是崩溃源

§二十七 我写「调用方拿去减一个 float 就是 `TypeError: 'NoneType' - float'`」。这句话**是推断，没量过**。这轮量了：

- 混合 return 的函数：15 个；
- 这些函数的调用点：**1,526 个**；
- 其中落在算术 / 比较 / 下标 / `float()/int()/round()/abs()` 里的：**0 个**（唯一命中是 `_seen.add(x)`，集合方法被同名匹配，假阳性）。

也就是说这个仓的调用方普遍是 `rc = f()` 然后判真假，不直接拿结果做算术。**规则 31 保留，但降级为「一致性标记」**，不再声称它是崩溃源。

记录这条的原因不是自我批评，而是方法：**推断必须降级为待验证项，量完再升级成结论**。上午我说得太肯定了。

### 28.4 一次提交纪律事故（记下来）

这轮收尾用 `git add -u` 想少打点路径，结果把并发会话正在改的 4 个文件（`infrastructure/reports/dead_evidence_report.py` / `infrastructure/docs/docs_lint.py` / `rigcheck_tools.py` / `run.py`）一起带进了我的提交 `5930673`。没丢东西（都在历史里），但**这违反了自己定的「只按显式路径提交」**。

不打算改写历史（并发会话还在提交，rebase 风险远大于收益）。规矩补一条：**`git add -u` 在这个仓等于放弃边界**，只用显式路径列表。

### 28.5 读数

| 项 | 值 |
|---|---|
| 规则 | 44 |
| 声明负控 | 15 |
| 无尺（带理由） | 29 |
| 未声明 | 0 |
| exit-in-library | 12 冻结（首版 150 → 过滤后 12） |
| open-encoding | 0 |
| json-atomic | 0 |

## §二十九 第九轮：读数可复现性——静态有气味，实测无影响

这轮换主题：不找「跑到就炸」，找「不炸，但同一份资产跑两次 diff 不空」。四类探针：`ts-in-readout`（读数有时间戳）、`id-hash-in-readout`（写 id()/hash()）、`abs-path-in-readout`（写绝对路径）、`set-order-out`（迭代集合后落盘）。

### 29.1 结果

| 探针 | 本仓 | 说明 |
|---|---|---|
| ts-in-readout | **8 处 / 3 文件** | `tools/viewer/vrt_report.py` 5 处、`add_island_bones.py`、`infrastructure/registry/tool_registry.py` |
| id-hash-in-readout | 0 | — |
| abs-path-in-readout | 2 处 / 1 文件 | 仅 `tests/test_deliver_rc.py`（测试里可接受） |
| set-order-out | 3 处 / 3 文件 | `infrastructure/registry/archive.py` / `infrastructure/docs/entry_check.py` / `infrastructure/inventory/script_inventory.py` |

### 29.2 实测：`set-order-out` 三处全是**良性**

静态判据看到的是「`for sym in set(re.findall(...))` 之后 append 落盘」，按 Python 的字符串哈希随机化，元素顺序确实每次进程都不同。但**顺序不一定进输出**——这三处下游都排序或只当集合用。

实测办法：同一脚本、三种哈希种子，比输出字节。

```
PYTHONHASHSEED=1 → infrastructure/inventory/script_inventory.py --json /tmp/si_1.json
PYTHONHASHSEED=2 → /tmp/si_2.json
PYTHONHASHSEED=3 → /tmp/si_3.json

md5 = 7d76508e643042b583f4b1998c1e207f  （三份完全相同）
```

**结论：形状存在，可复现性未受影响。** 探针保留为「需要人看一眼」的清单，不升级成规则——否则就是第三条「抓不住就改规则」的反面教材（前两条：`unseeded-random`、`float-eq`）。

### 29.3 `ts-in-readout` 是真噪声，但性质取决于读侧

`tools/viewer/vrt_report.py:265` 往 `contact_index.json` 写 `"generated": datetime.now()`。这个文件是接触表索引，**每次重生成都字节不同**——如果谁拿它做「这次和上次一样吗」的比较，永远不等。

但时间戳本身是**溯源信息**，不是缺陷。正确处置有两条路，都得人决定：
1. 比较时剥掉 `generated` 字段（读侧归一化）；
2. 时间戳另存 `*.meta.json`，读数本体保持纯净。

暂不批改：这是**格式决策**，不是错误。规则化会把「有意的 provenance」判成缺陷。

### 29.4 这轮的结论

四类里三类为 0 或良性，一类是格式决策。**可复现性问题在这个仓的密度远低于预期**——这一点本身有价值：说明「读数一律走 `write_json` + 显式 UTF-8 + 排序输出」的既有纪律是有效的，不需要再上一批闸门。

| 项 | 值 |
|---|---|
| 探针总数 | 18 |
| 本轮新规则 | 0（有意不加） |
| 规则总数 | 44 |

## §三十 动态攻击：四件套，两个真缺陷

前面九轮都是**静态看代码**。这轮换法：构造测试和畸形参数，把仓当黑盒打。

### 30.1 原子写：文档说「读者看不到半截」，实测一遍

规则 27 的 `write_json` 声称 tmp + fsync + rename。三种攻击：

| 攻击 | 做法 | 结果 |
|---|---|---|
| 并发写 + 并发读 | 8 进程 × 120 次写同一路径，另一循环持续 `json.loads` | 读取 > 50 次，**0 次半截** |
| SIGKILL 中途 | 子进程写 8MB payload 时被杀 | 目标文件仍是**上一次完整内容**（generation=1），无残留 tmp |
| 多线程唯一 tmp | 8 线程 × 60 次并发写同进程 | 无异常、最终合法、**0 个残留 `.tmp`** |

这是 `write_json` 的「原子」第一次被实测而不是被相信。三项全绿——**这条不用改，但要留测试**，因为它今天被两个会话同时依赖。

### 30.2 真缺陷一：`write_json` 写出非法 JSON（NaN）

```python
write_json(p, {"gap": float("nan")})     # 写出：{"gap":NaN}
```

`NaN` / `Infinity` **不是合法 JSON**（RFC 8259）。Python 的 `json` 默认放行，本仓读侧也是 Python，所以永远看不见；但浏览器、`jq`、Go、Rust 的解析器一律失败。**换任何一门语言读账仓，整个文件就废了。**

当前账仓里 0 个文件含 NaN（跑前扫过），所以是**潜在**缺陷——但 `0/0`、`np.mean([])`、除零后静默 `inf` 落进读数只需要一次。

修法：`write_json(..., allow_nan=False)` 设为默认。要写 NaN 必须显式 `allow_nan=True`，等于写的人签字。

### 30.3 真缺陷二：判据自己会被一个非 UTF-8 文件打死

给每条规则喂：二进制垃圾、空文件、语法错误、GBK 编码、1MB 超大、400 层嵌套：

```
check_dead_fallback: UnicodeDecodeError: 'utf-8' codec can't decode byte 0x80 in position 128
```

`toollint` 读到这种文件直接抛，进程 rc=2。而**rc=2 在钩子语义里是「没判」**，不是「有违规」——比判红更危险：闸门看起来跑了，实际什么都没判。

修法：`infrastructure/lint/toollint_rules.py` 里 5 处 `read_text(encoding="utf-8")` 补 `errors="replace"`。同时确认：1MB 文件里埋的违规**仍能被看见**（不能因为大就跳过）。

### 30.4 真缺陷三（量化）：22/167 个 CLI 在坏参数下抛 traceback

`diagnostics/probes/fuzz_census.py` 给 167 个「非 bpy + argparse」脚本喂一个不存在的路径 `@@@`：

```
fuzz：扫 167 个脚本，带 traceback/超时/坏退出码 22 个   →  13.1%
```

典型输出：`FileNotFoundError: [Errno 2] No such file or directory: '@@@'` 加一整屏栈。正确行为是 `× 输入不存在：@@@` + rc=2。

冻结进 `fuzz_baseline.FROZEN`（22 个），`diagnostics/probes/fuzz_census.py --check` 只拦新增。**这是本仓第一条动态判据**——它不看代码，只看行为。

| 项 | 值 |
|---|---|
| 新增测试文件 | 4（atomic / hostile readout / rules-under-garbage / cli fuzz） |
| 抓到真缺陷 | 3 类（NaN 序列化、判据崩溃、22 个 CLI 栈） |
| 已修 | 2 类（NaN、判据 errors=replace）；第 3 类冻结追踪 |
| 新增动态判据 | 1（`fuzz_census --check`） |

### 30.5 只测「路径不存在」漏了三分之二的崩法

轴 1 修完（22 → 0）之后补两轴，同一批 167 个脚本：

| 轴 | 崩法 | 数量 | 退出码 |
|---|---|---|---|
| missing（`@@@`） | `FileNotFoundError` | 22 | 多为 1 |
| dir（目录当文件） | `IsADirectoryError` / 卡死 | 2 | 1 |
| empty（空文件） | `JSONDecodeError` / `ValueError: file too small` / `UnidentifiedImageError`… | 14 | **全部 1** |

关键不是"又打了栈"，是 **rc=1**。本仓 rc=1 的语义是「有违规」——**崩溃冒充判词**：闸门看起来跑过、结论看起来是"这批资产有问题"，实际检查器一个字都没判。轴 1 我只修了"路径不存在"，等于只堵了三分之一。

### 30.6 改成一条不变量，不逐脚本打补丁

逐脚本加 `if not p.exists()` 只治 missing 轴。真正的不变量只有一句：

> **没正常返回，退出码就是 2（拒判）。**

`proc_io.exit_cli` 因此改成：除 `SystemExit` / `KeyboardInterrupt` 外的任何异常 → 一行

```
× 跑不完（ValueError）：file too small
  （这是「拒判 rc=2」，不是「有违规 rc=1」。要全栈：RK_TRACE=1）
```

记：**默认不打栈**（用户要的是"输入有问题"，不是 traceback），但异常类型必须在——否则排不了错；要全栈 `RK_TRACE=1`。

这条不变量顺手抓到我自己的一个 bug：`critique_log` 里 `os` 没 import，`NameError` 被 exit_cli 变成干净的 rc=2 而不是一整屏栈。

### 30.7 一个空目录卡 21 秒：两处成本模型错

`infrastructure/reports/critique_log.py <空目录>` 原本 >25s 不退出。两处独立错误：

1. **每个缺失 token 各 `rglob` 一次**：成本 = 缺失数 × 全仓文件数（实测 318 次调用里 13,642 次 `rglob`）。改成 `_name_index`：一个根只 `os.walk` 一遍、边遍历边剪掉 `.git/.work/upstream/legacy`，`lru_cache` 缓存，之后是集合查表。
2. **根不像仓库时回落到本仓**：`effective_tool_root` 找不到 `_rigcheck/reports` 就返回 `REPO_ROOT`——用户指一个空目录，脚本沉默地去扫**我自己的仓**（4,104 个目录、10s 纯 CPU）。这不是慢，是答非所问。改成：根下没有 `_rigcheck/` 就只在根里找。

改完：空目录 21s → **0.3s**；本仓自身 20s → 5.1s。

### 30.8 三轴判据与负控

`diagnostics/probes/fuzz_census.py --axis {all,missing,dir,empty}`，基线键从 `file` 改成 `file:axis`（一条脚本可能只坏一个轴）。

| 项 | 值 |
|---|---|
| 扫描规模 | 166 脚本 × 3 轴 = **498 次** |
| 崩溃 | **0** |
| 判据成本 | 约 2 分钟（8 worker） |
| 负控 | 临时丢一个裸脚本 → 抓 `zz_neg:missing` + `zz_neg:dir`，rc=1 |
| 登记 | `rulebench.CONTROLS["cli-fuzz"] = tests/test_cli_guarded.py` |

## §三十一 优雅度普查：同尺量两仓，先把"丑"变成数字

前三十节量的都是"会不会错"。这节量"读起来、改起来有多贵"——同一个变化要改几处、一个文件里塞了多少不相干的东西。

尺子：`_rigcheck/infrastructure/lint/style_census.py`（只读，`--tree` 可量外来仓；已登记 TOOLS）。它**故意不进钩子**：这些指标全都能刷分（把函数拆碎、把注释灌满），一进门禁就会有人为了绿去刷。

### 31.1 两仓对照

| 指标 | 本仓（838 文件 / 181,676 行） | 参考仓（165 / 52,792） | 判读 |
|---|---|---|---|
| 文件行数 中位 / p90 | 146 / 383 | 186 / 761 | 本仓更"碎"，单文件更小 |
| 最大文件 | **7,026**（run.py） | 2,493 | 本仓 2.8 倍 |
| 函数 中位 / p90 / p99 | 12 / 51 / 176 | 14 / 73 / 242 | 本仓函数更短 |
| 参数 ≥6 占比 | 3.7% | 7.0% | 本仓一半 |
| 嵌套 ≥4 占比 | 10.2% | 10.7% | 持平 |
| main() > 80 行 | **131 / 449（29%）** | 10 / 54（19%） | 本仓更差 |
| 近重复函数体（≥12 行逐字同） | 4 组 / 8 个 | 2 组 / 4 个 | 同量级 |
| 同名 + 结构 ≥0.75 相似 | **89 份** | 22 份 | 本仓 4 倍（但本仓文件数 5 倍） |
| 公开函数 docstring >30 字 | 39.0% | 13.7% | 本仓好得多 |
| 行宽 >120 | 0.26% | 0.93% | 本仓好 |
| import 期真 I/O | 1（有意） | 0 | 持平 |
| 最常重复的数值字面量 | `4`×1415、`1000`×1239 | `4`×493、`5`×187 | 本仓密度接近 |

一句话：**函数级更干净，文件级更臃肿。** 差异几乎全在"一个文件装多少东西"上。

### 31.2 象在哪：run.py 一个文件 = 104 个命令

| 组成 | 数量 | 行数 |
|---|---|---|
| `cmd_*` 子命令实现 | 104 | 3,285（中位 17，最大 `cmd_deliver` 313） |
| 非 `cmd_*` 辅助 | 89 | 3,181（最大 `_parse_gate` 304） |
| 分派本身（`build_parser`） | 1 | 23 —— 早就是表驱动，**问题不是 if 链** |

也就是说 run.py 大不是因为写法笨，是因为**所有子命令都长在同一块地上**。代价不在阅读，在改动：今天两会话并行时，"cannot lock ref 'HEAD'"、"整文件被覆盖"、"我的改动被并进别人 commit" 全发生在这一批高频文件上。拆成 `cmds/<域>.py` 的收益是可测的（每次冲突都在为它投票），但那是大手术，得单独立项。

### 31.3 修了：`parse_argv` 18 份 → 一张表

普查里最大的一簇：`parse_argv` 18 份定义，其中 16 份结构相似度 ≥0.92。抄了 16 遍的不只是 while 循环，是**同一个 bug 抄了 16 遍**：

```python
python3 glb/glb_ruler.py -- --out          # → IndexError（16 份全中）
```

做法是"先录再改"：
1. 改之前把每份 `parse_argv` 在 16 组 argv 下的输出录进 `tests/fixtures/parse_argv_golden.json`（含 16 条崩溃样本）；
2. 每份压成 `core.cli.spec(defaults, options, flags, casts)` 的 3 行；
3. 逐条比对：非崩溃样本**逐字等价**，崩溃样本改后**必须不崩且保留默认值**。

`spec` 刻意保留旧版的严格度：`--bbone_off` 仍是"不认识的 token"（旧版只认 `--bbone-off`），不能因为 key 存在就吃下去——第一版实现放宽了这点，被等价测试当场抓住。

结果：16 个文件 **2,472 → 2,242 行（-230）**，语义不变。

### 31.4 修了：库里混着脚本体

`part/part_features.py` 里 `features_for()` 是库函数，但模块级还挂着"读场景 → 算特征 → 写 json"。`breadth_ab` / `weight_rebind` 只要 `import part_features` 就当场跑一遍导出（写文件、吃宿主脚本的 argv）。

拆出 `main()` 后 import 无副作用。顺手把这条做成判据（`tests/test_no_import_side_effect.py`，带负控）：

| 口径 | 首测 | 现在 |
|---|---|---|
| 天真的"模块级有执行语句" | 121 / 238 文件（50.8%） | —— 噪声太大，`sys.path.insert` 也算 |
| 收窄到真 I/O / 子进程 | 2 文件 | 1（`viewer_serve` 读自身算 sha，确认有意，写进白名单） |

参考仓：0 / 34。

这也是本轮第三次"尺子先自证"：宽口径 50.8% 会让人去改 121 个文件的 `sys.path.insert`，那是纯破坏。

### 31.5 第二批：手写 `--` 扫描器 13 → 3

上批收 `parse_argv` 一簇。剩下三簇（`parse_args` / `_args` / `parse`）里还手写的 8 份一起收：

| 文件 | 原行数 | 现 | 口径 |
|---|---|---|---|
| `texture_transfer.py` | 29 | 4 | 严格 + 缺参 stderr + rc=2 |
| `mesh/mesh_render.py` | 28 | 4 | 严格 + `need --in and --outdir` |
| `part/part_color.py` | 28 | 4 | 同上 |
| `group_color.py` | 26 | 4 | 严格但 `stderr + rc=2`（文案不同） |
| `sleeve_isolate.py` | 13 | 4 | 宽松，返回元组 |
| `tools/rig/arm_mirror_fix.py` | 11 | 4 | 宽松，`--dry-run` 开关 |
| `bone/bone_align_audit.py` | 9 | 4 | 宽松 |
| `bone/bone_geom_audit.py` | 9 | 4 | 宽松 |

1295 → 1183 行（-112），70 条 golden 样本逐条等价。手写 `--` 扫描器从 13 个降到 **3 个**：`rig_stub`(136 行) / `zone_split`(122) / `tex_link`(102)——这三份的解析嵌在 `main()` 里、和业务交缠，另立项。

`spec` 为此多了四个开关，每个都有旧调用点作依据（不是为了"通用"而通用）：
`strict` / `unknown_stderr` / `unknown_code` / `require_code`。三种报错口径**逐字保留**：
`SystemExit("文案")`、`stderr + SystemExit(2)`、`stderr 打一句 + SystemExit(2)`。

### 31.6 同一件事的两份实现：不一致的不是算法，是"判不出时怎么办"

`anchors()` 在 `head/head_align_apply.py` 与 `head/head_align_viz.py` 各一份（49 / 38 行，结构相似 0.87）。
120 张确定性合成掩膜（种子 20261212）对拍，结论分两层：

| 情形 | 数量 | 结果 |
|---|---|---|
| 两份都判得出 | 173 | **逐字段 100% 一致** —— 算法本身没漂 |
| 一份判得出、一份判不出 | 27 | apply 有 `P3_EMPTY`/`P1_EDGE` 守卫与 0.62/0.72 退化梯子；viz 两样都没有，照样给数 |
| 两份都判不出 | 0 | —— |

也就是说：**两份的差异不在"算得准不准"，在"不知道该不该算"**。viz 拿着"头顶贴边、头可能被裁"的图，
依然吐出一组 `y_chin / cx / h`，再照着画对齐框——错的东西被画得很像对的。

改法：`head/head_anchor_core.py` 做唯一实现，阈值全部具名（`ROW_MIN_PX` / `FACE_MIN_PX` / `EDGE_ROWS` /
`CHIN_RATIO` / `CHIN_RATIO_LADDER` / `SHOULDER_RATIO`），成功给读数、失败给码。两个脚本变薄壳，
各自保留原来的报错口径（apply 的 `fail()` 记账、viz 的错误 dict）。

`P1_EDGE` 这条有个坑：贴边时旧版**先记一条 fail、再继续给读数**（"能算但不可信"）。
第一版 core 把这条丢了，`fail 码序列`断言当场报 `['P1_EDGE','P1_SKIN'] != ['P1_SKIN']`——
于是把"贴边"从错误态改成独立事实（`edge_warn`），失败时也随结果带出。

验收 4 条：apply 读数与 fail 码序列跟 120 条 golden 完全一致；viz 在 apply 拒判的图上必须拒判；
viz 在两边都判得出的图上读数不变；两份脚本里不许再出现阈值字面量。

行数：apply 291→254、viz 201→173；算法本体 87 行 → 120 行 core（多出来的是具名常量与文档）。
**这轮赚的不是行数，是"一张判不出的图从此只有一种说法"。**

### 31.7 第一次量"算得准不准"：下巴判据的误差由头型决定

前几节一直在量"两份实现一不一致"，从没量过"算得对不对"。给 `anchors` 造带真值的合成图后，
旧判据（`CHIN_RATIO=0.5`：肤色行宽掉到峰值一半即认为脸结束）暴露出一个结构性问题：

| 头型 | 中位偏差 | 相对头下半高 | 判出率 |
|---|---|---|---|
| 方下巴 | **0.0 px** | 0% | 100% |
| 椭圆 | **−5.0 px** | 10.7% | 100% |
| 尖下巴 | **−11.0 px** | 30.4% | **60%**（其余 `P1_CHIN`） |

原因是它找的是"宽度掉到 50%"这条等值线：方下巴恰好在底边、椭圆在 60° 纬线、尖下巴在半高。
**判据本身与"下巴"这个几何概念无关，换头型就换个数。** 而且尖下巴那 60% "判出"的，
误差 11px——不是弃权，是自信地错。

#### 新判据：宽度剖面的谷底 + 平台确认

`chin_valley()` 找的是"脸收窄到底"这件事本身，四步：

1. 从最宽行往下扫，记宽度最小值；
2. 遇到**重新变宽 > 0.65×峰值** → 判定是刘海/发饰的洞，重置继续（`HOLE_RISE`）；
3. 遇到**5 行平台**，且平台宽度 < 0.6×峰值、且平台后 40 行内不再回宽、且离头顶 ≥ 0.45 脸宽
   → 锁定谷底为下巴（`PLATEAU_RUN` / `PLATEAU_MAX_FRAC` / `HOLE_LOOKAHEAD` / `TOP_ZONE_FACE`）；
4. 锁定位置仍落在顶部禁区 → 拒判，不给数。

用"平台"而不是"回涨幅度"是关键：world A（脖子与脸同肤色）里脖子只比谷底宽 9px，
按比例回涨永远触发不了；而"脸结束之后必然是平台"对脖子和背景都成立。

#### 八组对照（4 头型族 × 2 肤色世界，各 40 张，族与 world 正交）

| 头型 | 世界 | 旧判据 | 新判据 | 判据来源 |
|---|---|---|---|---|
| 椭圆 | A/B | 5.0px | **0.5 / 0.0px** | 谷底 |
| 长脸 | A/B | 7.0px | **1.0px** | 谷底 |
| 尖下巴 | A/B | 11–12px / 60% | **0.0–1.0px / 100%** | 谷底 |
| 方+窄颈 | A | 0.0px | **弃权 → 回落 0.0px** | 阈值 |
| 方+肤色颈 | A | 0.0px | 0.0px | 谷底 |

合计 **327/327 判出，|dy| 中位 0.0、p95 1.0、max 4.0**（Clopper-Pearson 95% 区间各组 ≥91%）。

#### golden 重录：69/98 变化，全部同向

旧 120 条 golden 里 98 条两边都判出，其中 **69 条读数变化，全部向下（y 增大）**，
中位 +6px、范围 0~+15。方向单一是关键——这是系统性修正，不是随机抖动，
且与合成真值测出的"旧值偏上"互相印证。测试新增真值断言：`|y_chin − 肤色末行| ≤ 3px`，98/98 通过。

#### 三个坑（都是尺子先错，不是代码先错）

- **语料真值取错**：`_corpus` 里椭圆半径写的是 `head_h/2`（以 `y_top` 为中心），
  所以实际头底是 `y_top+head_h/2`，而变量 `y_chin=y_top+head_h` 是直径末端。拿它当真值，
  得出"全错 41px"的假结论。改成"肤色末行"作真值后，anchors 实际只差 1px。
- **顶部禁区尺度用错**：先用"全身高"的 1/4，竖构图上把正常方下巴拒了 3/40；改用脸宽。
- **平台判定要看后面**：洞也会形成 5 行平台，只有"平台后不再回宽"才是下巴（`HOLE_LOOKAHEAD`）。

#### 并发事故：我的改动被别人提交吞了

`head/head_anchor_core.py` 与 `tests/test_head_anchor_core.py` 的改动，被另一会话的
`ad77fa6 分层: part 族 14 件入 part/` 一起带进了仓库（对方用了 `-a`）。代码内容无误
（HEAD 里是谷底版、5 处关键符号都在），但归属错了、审计链断了。这正是 `AGENTS.md` 第 10 条
要防的情况，只是这次方向相反——我成了被吞的一方。**已提交的改动不要为了"重写归属"去回滚**，
那会破坏对方那次提交的其余文件；记录事实即可。

### 31.8 对抗攻击：11 条打进来，4 个真漏洞（都不是崩溃）

前面所有测试都在问"已知场景对不对"。这一节反过来：**主动构造让判据出错的输入**。
排序按破坏力 × 命中概率，新代码优先，每条只改一个变量。

| 优先级 | 攻击 | 初始结果 | 归因 |
|---|---|---|---|
| P0 | T-pose 手臂与脸同肤色、宽于脸 | **偏 45px** | 手臂被当成"刘海洞的回宽" |
| P0 | 宽发饰 + 手臂（发饰宽 280 / 脸 80） | **偏 55px** | fmax 被发饰抬高 3.5 倍 |
| P0 | 只有头、无身体（人头特写） | **漏判** | 搜索窗 0.75 全身高把脸底截掉 |
| P0 | 躯干极长（腿占 70%） | 绿（−1px） | —— |
| P1 | (H,W,3) RGB 掩膜 | **崩溃** | numpy ambiguous truth |
| P1 | list 输入 | **崩溃** | `'list' has no 'sum'` |
| P1 | NaN/Inf 像素 | 绿（拒判） | 有 `invalid cast` 警告刷屏 |
| P1 | 肤色在身体之外 | 绿（拒判） | —— |
| P2 | 1 行 / 满屏全 True / 6px 微脸 | 绿（拒判） | 拒判是正确行为 |

#### 四个真漏洞的机理

**1. 手臂被当成"洞的回宽"（偏 45px）**
脸宽 90、手臂宽 380。谷底判据扫到手臂时看到"宽度重新变大"，按 `HOLE_RISE`（>0.65×峰值）
判成"刚才是刘海洞"，重置后继续往下，最终锁在手臂下缘 205（真值 160）。
修正：**洞的回宽不会超过脸本身**。`HOLE_MAX_RISE=1.15`，超过就不是洞，是别的东西，就地停。

**2. 宽发饰把 fmax 抬高 3.5 倍（偏 55px）**
发饰在 `y_top` 附近就宽 280，而脸只有 80。全图肤色最大宽度 = 发饰，
于是 `0.65×fmax / 0.25×fmax / 0.45×fmax` 三条阈值一起放大，谷底（15）永远够不着 `0.25×280=70`。
修正：`_face_peak()` 用"中位非零宽 ×1.5"把异常宽行挡在峰值之外，`profile` 与 `chin_valley` 共用。

**3. 人头特写直接漏判**
谷底搜索窗是 `0.75 × 全身高`：头底 115，上限只有 92，脸底根本扫不进窗口。
修正：没检出身体（`head_end` 顶到 `span`）时，允许扫到画布底。

**4. 形状错误让 numpy 抛异常**
`(H,W,3)` 上 `sum(1)` 得到 `(H,3)`，比较时抛 `ambiguous truth`；list 输入抛 `AttributeError`。
修正：`_as_mask` 规范成 2D，不合法返回 `P0_SHAPE` 码——**不崩、不静默、有码可查**。
NaN/Inf 按"不是身体"处理，不再刷 `invalid cast`。

#### 上游漏洞：shoulder 被发饰骗成 399

`profile` 的肩线用"头顶 6% 的行宽"作基准。发饰让基准 = 280，`1.5×280=420` 永远追不上，
肩线判成画布底 399（真实 145），`face_max` 因此取到手臂宽度，连顶部守卫也误拒。
换成"头部到目前为止的稳健脸宽"（`_face_peak`）作基准。

#### 两次"修 A 引入 B"，都被回归当场抓住

- 峰值先"固定跳过头部 25%" → 在"小头长身"上把取样区推到脖子以下，**−8px**。改成检测异常宽行。
- shoulder 先换"滑动 20 行窗口" → 在"头与身体之间有 40 行空隙"的图上 `ref` 取到 0，永远不触发，**+52px**。改成稳健脸宽基准。

#### 回归口径

| 项 | 结果 |
|---|---|
| `y_chin` vs 上一版 | **0/96 变化** |
| 真值误差 >3px | **0 例** |
| `shoulder` vs 最初 golden | 9/96 变化（全部是 edge/noskin/刘海变体），中位 0 |
| 合成 8 组 | 327/327 判出、0~1px 未退化 |
| 攻击矩阵 | **0/11 红** |
| 门禁 | 提交时被 toollint 抓了两次自己的问题（缺 stdio 兜底、`except: pass`），都当场修掉 |

#### 方法论：攻击用例必须单变量

第一版把"NaN"和"只有头"放在同一个 case 里，红了分不清是 NaN 的锅还是特写的锅——
拆成两条后才定位到"特写漏判"是个独立漏洞。**多变量攻击用例等于没有归因。**

---

### 三十一.9 PART 侧语义量对拍：我的"真值"错了一半（2026-12-12）

`part/part_features.py` 85 行，输出两类量：A 类（bbox / zspan / xspan）从坐标直接算、
算术自证；B 类**语义量**（`crosses_mid` / `side`）靠阈值和均值猜，而它们正是
`part/part_roles.py` 做语义判定的输入——从没验过。

本机无 Blender，用 `sys.modules['bpy']=ModuleType` + 替身对象（`_Mat.__matmul__`、
`_Vert.co/.groups`、`_Mesh.data.vertices/matrix_world/vertex_groups`）让其可 import，
再用合成件对拍。真值：`exp_cross = x.min()<0<x.max()`（纯几何，算术真值）。

#### 首轮 10/11 红，其中 5 条是我错了

我给 `side` 定的真值是"跨中线 → `M`（居中件不该有左右）"。红报 `torso/head/skirt`
全都 `crosses_mid=True` 却给 `side=R`。

查 `part/part_roles.py` 135–157 行才发现它**早就有补偿**：`crosses_mid` 且权重里无左右信号时
强制 `side="L"`，注释写明「实测两侧全给更差：2.72× vs 1.72×」。也就是说 `side` 的契约
不是"居中给 M"，`part_features` 给 L/R 是原始信号、`part_roles` 负责归一。

**教训（已写进 AGENTS.md 第 11 条的补充）：给语义量定"真值"前，必须先查该字段在下游的
契约。否则是在拿自己的语义直觉当尺子——比没有尺子更糟，因为它会伪造出 5 条假缺陷。**

修正真值后剩 6/11 红，归为 2 条真缺陷 + 1 条加固：

| 缺陷 | 表现 | 后果 |
|---|---|---|
| `crosses_mid` 绝对阈值 | 同一件躯干 0.001m 尺度判 `False`、100m 判 `True` | `part_roles` 误以为不跨中线 → 按质心把躯干分到单侧，进单侧骨族白名单 |
| `H=0` 除零 | `zspan` 直接 `ZeroDivisionError` | 一条坏数据中断整批特征导出 |
| `side` 用顶点均值（加固） | 单侧件 95% 顶点挤在中线内侧时反侧 | bbox 中心只反映外形，改之 |

修法：
- `eps = 0.02 × x_span`，跨中线判 `min < -eps and max > eps`——2% 跨度约等于"两侧各有一个可见成分"，且对缩放自洽。
- `zspan/xspan/zhalf` 全部 `if H > 0 else 0.0`。
- `side = "L" if (xmin+xmax)/2 > 0 else "R"`。

#### 结果

| 项 | 结果 |
|---|---|
| 攻击矩阵 | 10/11 → 6/11 → **0/11 红** |
| 尺度不变性 | 0.001 / 1 / 100 三尺度 `crosses_mid` 一致为 True |
| `H=0` | 不崩，`zspan=0.0` |
| 退化输入（单点 / 全重合 / 零权重 / 负权重） | 不崩，语义可接受 |
| 回归 | `tests/test_part_features_semantics.py` 5 例全绿 |

提交：工具仓 `c288acc`。

#### 另记：`run.py table --write` 会让 016 倒退

跑 regen 想把新件登记进 016，结果 016 从 1296 行缩到 785 行，index-coverage 从
`缺 1` 恶化到 `缺 78`——生成器只扫根级，`part/` 等子目录 14 件全丢。
已 `git checkout` 回滚，改为在表格末尾插入两行（顺带去掉了 `part/part_features.py` 的重复行）。
**生成块过期是既有状态，不是这次引入的；regen 前必须先确认它不会吃掉子目录件。**

--

### 三十一.10 a63c3ec 埋下的肩线回归：修对判据反而毁了尖下巴（2026-12-12）

跑 `test_head_valley` 时发现尖下巴族 **54/85 张 `P1_SKIN`**——上一节提交时没跑这组，
以为是新问题，实际是 `a63c3ec` 那次"肩线基准改成稳健脸宽"带进来的。

#### 故障链

`shoulder` 用 `_face_peak(wb, y_top, y)[1]` 做基准，而这个函数返回的是**区间最大值**。
尖下巴的头顶本身就陡：`wb` 从 3 到 34 只用了 11 行。短窗口里最大值只有 13，
1.5×13=19.5，第 36 行 `wb=34` 就触发 → `shoulder=36`（真值 128）。

于是 `face_max = _face_peak(ws, y_top, shoulder)` 只扫 10 行 → 24 < `FACE_MIN_PX=30`
→ 直接 `P1_SKIN`，连下巴都没机会判。

#### 修法：只加下限，不改结构

```python
ref = max(ref, float(np.median(ws[ws > 0])))
```

- 尖下巴：短窗口取到 13 → 兜底 40 → 阈值 60，34 不触发；253 触发，`shoulder≈127`。
- 宽发饰：`_face_peak` 返回 280 > 兜底 50 → **行为逐字节不变**，hostile 仍 0/11。

净改动 7 行。

#### 三次试错都栽在"窗口尺度"

| 试探 | 结果 | 原因 |
|---|---|---|
| `_face_peak` 中位→75 分位 | 否 | 发饰若是肤色，75 分位被抬高，肩线永不判 |
| 肩线基准换成 `median(ws)` | 否 | 发饰行 `wb=280 > 1.5×80`，肩线判在发饰里 |
| 肩线搜索起点挪到脸最宽行之后 | 否 | 脸最宽行的计算本身要 `_face_peak`，循环 |

**同一个函数返回"区间最大值"，对平滑增长（尖下巴）和孤立尖峰（发饰）是两种完全相反的需求**；
用中位、分位、挪起点去分别迎合，每次都在另一种形状上翻车。最后还是回到"最大值 + 一个
与形状无关的下限"，代价最小。

#### 复验

| 项 | 结果 |
|---|---|
| `test_head_valley` | 54 红 → **0** |
| `test_head_anchor_core` / `_hostile` / `test_part_features_semantics` | **OK** |
| `head_anchor_hostile` | **0/11** |
| `head_anchor_probe -n 480` | **327/327 判出**，中位 0~1px，max 4px |

提交：工具仓 `a8fa9d4`。

---

### 三十一.11 大规模摸排：411 个测试 + 全仓引用扫描（2026-12-12）

方法三条腿：全量 `run.py selftest`（411 个测试件）、全仓"引用已搬迁脚本"扫描、语义量对拍。

#### 一、测试面：9 红 → 0，全是同一个根因

首轮 **9 个红**，逐个归因后发现**没有一个是算法错**，全部是族目录化（part/ anim/ uv/ core/ hair/ pose/）之后路径没同步：

| 红 | 根因 |
|---|---|
| `test_no_import_side_effect` / `test_outfit_scope` | 读源码用 `ROOT / "x.py"`，脚本已进族目录 |
| `test_argv_scanners_spec` / `test_parse_argv_spec` | 同上（`part_color` / `weight_format_check`） |
| `test_anim_readout` / `test_anim_verdict` | `anim/anim_render.py`、`criteria/anim_clip.json` 都在根 |
| `test_pose_canonical` / `test_pose_negative` | 调 `pose/pose_canonical.py`、`fixtures/pose/` 仍用根路径 |
| `test_refgraph_liveness` | 台账 `file` 已带族目录（`pose/pose_shot.py`），比对仍用全名 → **在用脚本查不到 entry，会被判可退役** |

#### 二、引用面：94 处点名旧脚本，其中 4 处会真执行

扫描 744 根级脚本 + 94 子目录脚本，`"x.py"` 字面量命中"已搬走"的 94 处；按 `subprocess/os.system/sys.executable` 上下文筛，**4 处会真跑挂**：

- `run.py:936` 发件权重场（`hair/hair_weight_field.py`）——**子命令直接崩**
- `tools/gate/e1_gate.py` / `tools/rig/e1_synthetic_test.py`（`part/part_peek.py`）
- `tests/test_part_sheet.py`（`part/part_sheet.py`）

修法不是逐个硬编码 `part/`，而是新增 `registry.find_script(here, name)`：根 → legacy → 各族目录，一处口径。**12 处全部改用它**，新增 5 例测试钉住。

#### 三、语义量：两个从没量过的量都有问题

| 量 | 实测 | 状态 |
|---|---|---|
| `cx`（面中线） | 单侧大发 `hair_left_big`：偏 **−32.5px = 98.5% 脸宽** | **未修** |
| `cx` | 单侧刘海 `bang_left` / 侧发饰 `side_prop`：直接 `P1_CHIN` **拒判** | **未修** |
| `bone_side`（侧别） | 634 个真实骨名里 **6 个判不出**（`DEF-hair_long_L_01_01` 这类下划线中段） | 已修（委托 `core/side.py`） |

`cx = (x0+x1)/2` 是头区最左/最右列的中点——**任何单侧头发都会把它拉过去**，而 `align_workbench` 用它算左右对齐偏移 `dx`。ACG 资产几乎都有单侧刘海，这条量级最大。

#### 四、肩线基准：三次局部补丁全部翻车，放弃

想修上一节留下的"尖下巴 54 张 P1_SKIN"，试了三条路，每条都在另一种形状上崩：

| 试探 | 结果 |
|---|---|
| `_face_peak` 中位 → 75 分位 | 发饰若也是肤色，分位被抬高，肩线永不判 |
| 肩线基准换成 `median(肤色宽)` | 窄肩图（躯干 100 vs 脸 80）1.5 倍永不触发，`shoulder=y_bot` |
| 只加下限 `max(ref, median)` | 纯对称基线图 `shoulder` 从 45 变 **399**，比原缺陷更糟 |

结论写在这里：**同一个"区间最大值"既要对平滑增长（尖下巴）不敏感、又要对孤立尖峰（发饰）敏感，是矛盾需求**。再叠补丁只会在形状之间来回翻。要修必须重设计基准（例如按"宽度是否被下方延续"分段），留给下一轮，**本轮已回退到干净状态**。

复验：`test_head_valley` / `test_head_anchor_core` / `test_head_anchor_hostile` / `test_part_features_semantics` 全 OK，hostile 0/11。

#### 五、提交

工具仓：`5dd523b`（registry.find_script + bone_side + 4 处断链）、`a0afb14`（再 8 处断链）。

---

### 三十一.12 搬迁进行中的摸排：把断链扫描做成工具（2026-12-12 晚）

并发会话正在做第二轮大分层（13 个族目录：`anim bone glb hair hand head part pmx pose seam shot uv weight`），
工作区一度有 60 个 rename 未提交。这轮不碰承重墙，只做两件不会撞的事：把扫描器固化成工具、把 `cx` 的修复验证到可落盘。

#### 一、`tools/gate/link_check.py`：三次假阳教出来的判据

三轮手工扫描（4 + 8 + 6 处）后固化成工具。判据演进本身就是记录：

| 版本 | 判据 | 假阳 |
|---|---|---|
| v1 | 字面量 `"x.py"` + 上下文有 `subprocess/os.system/sys.executable` | 把**已走 `find_script`** 的点报成没修（14 处里 6 处） |
| v2 | 排除 `find_script/_find(/src_path(` | 测试夹具字符串（`test_toollint_dual_host` 里写的 `pose/pose_canonical.py`）、同目录 `join(__file__, "x.py")` |
| v3 | + 排除夹具/同目录/`__init__.py` | **只认"执行"**，漏了"读源码"——`test_anim_limits` 等 7 个测试 `read_text` 拼根路径，报 `FileNotFoundError: .../anim_limits.py` |
| v4 | `_CALL` 加 `read_text/read_bytes/open(` | 只剩自指（工具自己的测试必须含示例断链） |

当前 `--strict` 可用于门禁。**这三轮共 18 处真断链全部由它或它的前身发现**。

#### 二、`cx` 的修复已验证到"可落盘"，但没落

`head/head_cx_probe.py` 六例：

| case | body 偏差 | skin 偏差 |
|---|---|---|
| symmetric / face_off20 | 0.0 | 0.0 |
| **hair_left_big** | **−32.5px** | 0.0 |
| **hair_right_big** | **+32.0px** | 0.0 |
| twintail_sym / bang_left | 拒判 P1_SKIN / P1_CHIN | — |

改法只有一行（`cx` 的列范围从 `body` 换成 `skin`）。在 120 张 golden 上重算：**cx 零变化**——
因为合成语料里根本没有"单侧发"形状。这条同时说明两件事：改动零回归；**现有尺子盖不到这条**。

没落盘的原因：`head/head_anchor_core.py` 此刻是 `AM`（并发会话已 stage 了搬迁，工作区另有修改）。
此时 `git commit --only` 会让新旧路径并存，只能等搬迁提交后应用。

#### 三、`family()` 覆盖是健康的

634 个真实名字里 555 归 `other`（87.5%），但那是件名/`MCH-*` 控制骨/组名。
只看 `DEF-` 骨：82 根里 **79 根有族**（96.3%），漏的 3 根是 `DEF-shell01_01/02`、`DEF-skirt`。
`DEF-skirt` 在全库只出现 1 次（作为某根骨的子骨），不值得为它改族表。

#### 四、提交

`b2fac36`（cx 探针）、`6f91ab9`（link_check + 5 例测试）、`46338e6`（4 处读源码型断链 + 判据补 read_text）。

余 8 处断链位于并发会话正在修改的文件里（`probe_b17_dead`、`test_anim_*`、`test_bone_*`、`test_hair_cut`），
搬迁提交后 `python3 _rigcheck/tools/gate/link_check.py` 一键可见。

---

### 三十一.13 三个新方向的摸排：模块遮蔽 / 资源路径 / 台账（2026-12-12 深夜）

问的是"其他脚本还需不需要处理"。把断链和跨族 import 之外的三个面各扫一遍，结论是**两个负结果 + 一个地雷 + 一份可执行清单**。

#### 一、同名模块遮蔽：16 组，14 组是 glb 旧副本，2 组真问题

| 名字 | 位置 | 行数 | 性质 |
|---|---|---|---|
| `metrics` | 根 / `core/` / `b1probe/` | 306 / 153 / 113 | **三份不同语义**：根=图像&调色板（`deltae2000`/`palette_profile`）、core=应变内核（`spike_rate`/`rank_score`）、b1probe=IRIS 掩膜 |
| `skirt` | `core/` / `parts/` | 103 / 60 | `core.skirt` 有 18 处引用；**`parts/skirt.py` 0 引用（孤儿）** |

`metrics` 当前**侥幸安全**：4 个裸 import（`baseline_store`/`edge_diff`/`view_selfcheck`/`test_metrics_pure`）都只插仓库根，拿到的确实是图像那份。
但这是地雷：谁哪天插了 `core/` 再 `import metrics`，就会拿到应变内核，报 `AttributeError: module 'metrics' has no attribute 'deltae2000'`。
同一进程里 `from core import metrics` 之后再 `import metrics` 更阴——`sys.modules` 已被占用，直接返回 core 那份。

#### 二、资源路径：干净

第一版判据"字面量 + 文件不存在"报 422 个，全是测试虚拟名（`a.glb`/`x.png`）和 CLI 占位（`asset.json`）——**尺子太宽**。
收窄到"带目录 + 首段是仓库资源目录"后：15 处字面量，11 处不存在，逐条看**全是测试自建临时路径**（`reports/bindgate/…json` 之类（示例，非指针）），真资源 4 处全部存在。
**搬迁没有破坏任何资源引用**。

#### 三、台账：`file` 字段 0 缺失，但 590 个脚本未登记

`apply()` + `_normalize_files()` 之后 316 条台账的 `file` **全部在盘上**——这一轮分层的归一化是有效的。
反向：磁盘 316+590 个脚本没进台账。这不算新缺陷（台账定位是 CLI 入口，不是全量库），但意味着**这 590 个脚本不在门禁视野内**，`toollint/tools-registry` 也管不到。

#### 四、14 对遗留副本：纯引导重构，13 个可直接删

逐对 diff 加 `-I` 实测后确认：**族份 = 根份 + 顶部三行引导，逻辑零改动**（`glb_gate` 看似多删两行，实际是旧的 `__main__` 里那条 `-I` 补丁被顶部引导取代，`python3 -I` 实测照样跑到 argparse）。
裸 import 依赖扫描：**13 个根份无人 import，可直接删**；唯一例外 `glb_uv_peek` 被根份 `glb/glb_texture_peek.py:33` 依赖——而它自己也是遗留副本，**删序**：先 `glb/glb_texture_peek.py`，再 `glb/glb_uv_peek.py`。

`link_check` 的 `stale_copies()` 现在输出 `droppable` / `root_imported_by`，把这份清单变成每次报告自带的一行。

#### 提交

`78c60a6`（跨族 import 两处 + stale_copies + test_cross_family_import）、本次（stale 可删判定）。

### 三十一.14 同名遮蔽根治：`b1probe/metrics.py` → `tools/gate/image_metrics.py`

#### 改哪一侧：选引用少且不在并发里的那侧

| | 根 `b1probe/metrics.py` | `core/metrics.py` |
|---|---|---|
| 语义 | 图像&调色板：`deltae2000`/`palette_profile`/`view_stats` | 应变内核：`edge_lengths`/`spike_rate`/`rank_score` |
| 行数 | 306 | 153 |
| 引用 | 4 处裸 import | 5 处 `core.metrics` + 3 处文档 |
| 并发 | 干净 | **`pose/pose_sweep.py` 正在被改** |

两边的引用数相当，但 `core.metrics` 是"边长/尖峰唯一实现"的语义锚点（`topo`/`riglib`/`measure_metrics`/`probe_b21` 四处注释都写着这句），
改名会拆掉这条链；加上 `pose_sweep` 在并发里，改性 core 那侧要么撞车要么留半截。
所以改根那份，新名字取实际语义：`image_metrics`。

#### 为什么改名比加护栏更彻底

改名后误用是 `ModuleNotFoundError: No module named 'metrics'`——**显式、指向根因**。
不改名的话，误用表现为 `module 'metrics' has no attribute 'deltae2000'`——指向调用点，人会去查 `deltae2000` 怎么没了，而不是查 sys.path 顺序。

#### 改动与验证

- 4 个 importer：`baseline_store`、`edge_diff`、`view_selfcheck`、`tests/test_metrics_pure`（含测试内 `_imports(HERE/"b1probe/metrics.py")` 源码路径与文案）
- `view_selfcheck` 的 25 个 re-export 名字**全部命中**新模块（`V.x is image_metrics.x` 仍成立）
- `test_metrics_pure` 新增 `test_name_collision_gone`：根级再出现 `b1probe/metrics.py` 即红。**反证做了**——`touch b1probe/metrics.py` 后 4/5，删掉后 5/5
- 复验：`test_metrics_pure` 5/5、`test_view_selfcheck` 77/77、`test_edge_diff` 8/8、`test_baseline_store` 6/6

#### 提交

工具仓 `16a6de1`；主仓 `70ca661`（016 表格一行）。

### 三十一.15 `cx` 落盘：单侧发饰偏差 32px → 0（含一次被 golden 抓住的过度修改）

并发会话把 head 族提交（`b7000af`）后，`head/head_anchor_core.py` 恢复干净，这条修复得以落盘。

#### 一、改法只有一行，但第一版改多了

`cx` 原实现：`cols = np.where(body[y_top:y_chin+1].any(0))` → 中点。
body 含头发，单侧大发饰把范围撑宽，中点被拽走。

**第一版**把 `cols` 整体换成 skin，结果 120 张 golden 里 **14 张的 `x0/x1` 从 24/94 变 25/93**——立刻红。
原因：`x0/x1` 是头部外框（含头发），`cx` 是脸中线，两者本就该用不同来源。
拆开后：`x0/x1` 回 body、`cx` 用 skin、skin 在头部行段为空时退回 body。

#### 二、读数

| case | 真值 | body 口径 | skin 口径 | face_max | tol |
|---|---|---|---|---|---|
| symmetric | 200 | +0.0 | +0.0 | 81 | 4.1 |
| **hair_left_big** | 200 | **−32.5** | **0.0** | 33 | 1.7 |
| **hair_right_big** | 200 | **+32.0** | **0.0** | 33 | 1.7 |
| face_off20 | 210 | +0.0 | +0.0 | 81 | 4.1 |

`face_max` 被压到 33（≈1 个脸宽）说明发饰那条长条被当成了"脸"——同一张图里 `face_max` 和 `cx` 一起被污染，这是原来那 2 例红的一体两面。

#### 三、进门禁 + 反证

`test_head_anchor_core.test_cx_uses_skin_not_body`：所有判得出的 case `|cx − truth| ≤ 5% face_max`。
反证段断言 `hair_left_big` 的 body 口径必须偏 >20px——否则用例本身失效。
实测退回 body：红两例（`−32.5` / `+32.0`，tol 1.7）。

#### 四、复验

`test_head_anchor_core` 6/6、`test_head_valley` OK、`head_anchor_hostile` 0/11、`head_cx_probe` 4/6
（余 2 是 `twintail_sym` P1_SKIN / `bang_left` P1_CHIN，与肩线同源的"头部额外宽度"那条线，未修）。

#### 提交

`6820c0d`。

### 三十一.16 肩线：先推翻自己的前提，再补语料，三次尝试后才修对

#### 一、先纠正一条记录

前文写过"肩线三次补丁全翻车、54/85 张 P1_SKIN"。这次用 `head_synth` 自带的 `shoulder` 真值重算 120 张：

```
判出 103/113，|误差| 中位 0.0，p95 1.0，max 1 —— 八族（4 头型 × 2 世界）全部 max ≤1
```

**当前实现是准的**。54/85 是 `a63c3ec` **那时**的回归数据，回退后已经好了。
如果不先量这一刀，就会在一个不漏的判据上继续打补丁。

#### 二、真正缺的是语料，不是算法

120 张 golden 只覆盖「4 头型 × 2 世界」，**没有一张带发饰**。后果实测两条：

1. cx 从 body 口径换成皮肤口径，golden "零变化"——不是没风险，是盖不到；
2. `head_cx_probe` 里 twintail_sym / bang_left 拒判，golden 里找不到同类形状。

新增 `head/head_hair_shape_probe.py`：4 头型 × 2 世界 × 6 发饰（none / twintail_sym / bang_left / bang_right / prop_left / prop_right），三向正交，192 张。

跑出来的分布很干净：

| 发饰 | n | cx 超差 | 下巴 >3px | 肩 >8px | cxMax | chinMax | shMax |
|---|---|---|---|---|---|---|---|
| none / bang_* / twintail | 96 | 0 | 0 | 0 | 0.5 | 1 | 1 |
| **prop_left** | 30 | 0 | 0 | **1** | 0.5 | 1 | **117** |
| **prop_right** | 30 | 0 | 0 | **2** | 0.5 | 1 | **113** |

cx 与下巴全绿（cx 换口径在多族上成立），**肩线在侧位大披发上崩 95–117px**，连 `face_max` 一起被截到 41–52（正常 ≈80）。

#### 三、三次尝试，每次被另一族抓住

根因：`face_med`（ref 的兜底下限）用"全图 skin 行宽中位"。WA（脖子涂肤色）下脖子窄，把中位拉低 → 阈值低 → 披发行的自然增宽被当成肩线。

| 版本 | 改法 | 结果 |
|---|---|---|
| v1 | median → p75 | prop 修好（192/192），**hostile 从 0/11 变 1 红**：宽发饰+横伸手臂那张漏判 P1_CHIN（发饰 280 且是肤色，p75 被抬到 280） |
| v2 | 改「头区(上 40%) median of **ws**」 | arm 修好（0/11），**prop 回 −117px**：ref=63 而脸+单侧披发实际 115，椭圆顶部 14→95 只用 6 行，阈值 94 被自然张开击穿 |
| v3 | 改「头区 median of **wb**（含头发）」 | **四方全绿** |

v3 为什么对：肩线的参照系是"**头有多宽**"，头发是头的一部分。用皮肤宽等于拿脸的宽度去量一个含发的头。
而"头区"（上 40% 行）限定避开两个方向的污染——脖子窄拉低（v1 前的问题）、手臂宽抬高（v1 的问题）。

#### 四、复验（四方，不是单族）

- `test_head_anchor_core` 6/6：120 张 golden 逐字段一致（apply vs viz）
- `test_head_hair_shape` 5/5：192 张发饰语料，判出 192/192，cx max 0.5px / 下巴 max 1px / 肩线 max 1px
- `head_anchor_hostile` 0/11
- `head_anchor_probe`：8 个 (头型, 世界) 组合判出率全 100%

中间态（v1 的 p75 版）**已被 hostile 抓住，没有进主干**——这是对抗矩阵第一次拦住一次真实回归。

#### 五、族目录静默失格（我自己踩的）

新脚本命名 `head/hair_shape_probe.py` 放进 `head/`（15 个合规 + 1 个不合规）→ `head/` 整体掉出 `family_dirs` → `find_script` 静默回退根路径 → 断链与测试批量崩，报错只说"文件读不到"。
改名 `head_hair_shape_probe` 后恢复。已加两条护栏：

- 多数文件带族前缀却未被评为族目录 → 红（反证：`touch head/zz_bad.py` → `'head' not found in {...}`）
- 11 个长期族目录必须在列表里

#### 六、断链 13 → 11

并发会话新建 `rig/`、`mesh/` 族后又多了 5 处。修了 `arm_sweep.py` 两处（`registry.find_script`），
余 11 处里 3 处会真崩：`run.py:926`（mesh_hygiene）、`tools/geometry/coverage_lian.py:550`、`tests/test_regression.py:2040`——都在并发会话正在改的文件里。

#### 提交

`1ac3b24`（语料 + 护栏 + p75 中间态）、`cf14c30`（v3 终版）、`7553ffb`（arm_sweep）。

---

### §三十一.17 断链 18 → 0：一轮清完，但它是活水

#### 一、五条红同源

全量 selftest 11 条红里，`test_anim_limits` / `test_bone_cover` / `test_raw` / `test_deliver_rc` / `test_repair_router` 五条同一个根因：并发会话把 `glb_*`、`mesh_*`、`weight_*`、`bind_*`、`split_*` 批量搬进族目录，调用点没跟。表现为三种：文件读不到（FileNotFoundError）、假执行器没收到预期 label（AssertionError）、断言整段路径不匹配。

#### 二、修法：拿扫描器的结论当替换源

不手改。直接 `link_check --json` 取 `moved_to`，逐行把 `"<裸名>"` 换成 `"<族/裸名>"`，覆盖三种写法：双引号、单引号（`tools/gate/flowcheck.py` 那处）、条件表达式（`tools/gate/e1_gate.py` 的 `"glb/glb_uv_peek.py" if ext == ".glb" else "uv/uv_peek.py"`，只改 else 支）。18 处一轮清完 → 0。

#### 三、三个不是纯路径的缺陷

- **路由表 11 条 tool 裸名**：`criteria/repair_routes.json` 里 `weight/weight_smooth.py` / `weight/weight_fix_apply.py` / `weight/weight_slot_fix.py` 三个文件已进 `weight/`，路由表还指向根。`test_repair_router` 的"动作工具必须在盘上"判据直接抓住。
- **`test_deliver_rc` 的假执行器按 label 分发**：族目录化后 label 变成 `glb/glb_probe.py`，只认 `glb/glb_probe.py` → 未预期 label。注意 `run_blender` 会把**整段脚本路径当 label 传回**（`run(cmd, label or script)`），所以归一必须在 stub 入口 `rsplit("/", 1)[-1]`，不能只改调用点。
- **`test_raw` 断言整段路径**：`'bone/bone_extent.py' != 'bone/bone_extent.py'`。改为比 `Path(...).name`，并补一条"这个相对路径在仓里确实存在"——否则名字对了、路径错了也过。

#### 四、关键观察：断链是活水

提交 `cf8507a`（断链清零）后 30 秒内，并发会话提交 `7677982`「收尾：rig/mesh 迁移的族外引用改写落库（30 文件）」，断链立刻从 0 回到 5（全是测试）。再按同一方法修一轮 → 0（提交 `a29f14a`）。

结论：断链数不是一次性指标。只要有人在搬文件，它就会持续新增。能做的只有两件——提交前跑一遍、红了就修；以及把它接进门禁，让"搬文件不跟调用点"在提交时就红。后者暂缓：并发会话高频提交期间接进去，会把它们全部挡住。

#### 五、验证

受影响的 9 个测试：`test_bind_audit` 12 项、`test_bind_gate` 104 项、`test_split_audit` 12 项、`test_verdict_map` 47/47、`test_view_contract` 5/5、`test_anim_limits` 10+4、`test_bone_cover` 30 项、`test_hair_cut` 8/8、`test_glb_export` OK；`test_regression` 355 tests / 327s OK（skipped=1, expected failures=5）。

#### 六、提交

`1ee5c7c`（路由表 11 条 + deliver_rc label）→ `2ed34cc`（test_raw 断言）→ `8f0a330`（stub 入口归一）→ `6d11c00`（run.py 三处子命令路径，含主入口 `unpack` 双处）→ `cf8507a`（12 文件）→ `a29f14a`（5 文件）。

遗留待办：`link_check --strict` 接 pre-commit（等并发会话停手）。

---

### §三十一.18 包遮蔽同名模块：`chain.py` 与 `shot.py` 被空包吞掉

#### 一、怎么发现的

`tests/test_chain.py` 报 `ImportError: cannot import name 'resolve' from 'chain' (_rigcheck/chain/__init__.py)`。根目录明明有 `chain.py`、`resolve` 就在第 15 行。原因是并发会话把 `chain_*.py` 搬进 `chain/` 并建了 `__init__.py`——**包优先于同名模块**，`import chain` 拿到的是只有一行注释的包。

顺手做了普查：根目录同时有 `X.py` 和 `X/` 的共 3 组。但只有 `__init__.py` 存在的才是真包，命名空间包（无 `__init__.py`）优先级低于模块：

| 名字 | 有 __init__.py | 实际 import 到 | 后果 |
|---|---|---|---|
| `archive` | 否 | `infrastructure/registry/archive.py` | 无 |
| `criteria` | 否 | `infrastructure/registry/criteria.py` | 无 |
| `chain` | 是 | `chain/__init__.py` | `CH.resolve` AttributeError |
| `shot` | 是 | `shot/__init__.py` | `_S.record_hit` 等 26 个函数全丢 |

#### 二、shot 的爆炸半径比 chain 大得多

`shot.py` 745 行、26 个公开函数，是截图栈的 CLI 本体。**5 处 `import shot as _S`**：

- `run.py:2185/2200` → `cmd_shots` 的 `resolve_outdir` / `primary_spec` / `record_hit`
- `deliver/deliver_shots.py:43`
- `batch_shots_backfill.py:103` → 被 `except Exception` 吞掉，只打 `SPEC_HIT_SKIP`，**记账静默失效**
- `tools/gate/hits_audit.py:136`
- `tests/test_shot_contract.py`（13/186/332）→ 37 errors

还有一条独立的断链被这次翻出来：`shot_root.ENGINE = HERE / "shot/shot_engine.py"` 而引擎早在 `shot/` 里——**render 路径本来就走不通**，只是没有测试跑到。

#### 三、修法

- `chain.py` → `chain/chain_resolve.py`，`__init__.py` 显式再导出 7 个名字。`import chain as CH; CH.resolve` 语义不变。
- `shot.py` → `tools/viewer/shot_root.py`（不改 `HERE = _rigcheck` 的语义，20 处路径用法一行不动），`shot/__init__.py` 用 `__all__` 整套再导出；私有名与常量（`CURRENT_EPOCH`、`_spec_outdir`、`ROOT`、`HERE`）单独显式导出供契约测试用。
- `ENGINE` 改 `HERE / "shot" / "shot/shot_engine.py"`。
- `tests/test_shot_contract.py` 的 3 处 `import shot` 改 `import shot_root`：monkey-patch `S.CURRENT_EPOCH = "e2"` 必须打在**实现模块**上，打在包上不会传播（模块级 `__setattr__` 不存在，无法代理）。
- `tools/gate/hits_audit.py` 的 `shot_py` 与 `_ALLOW_HIT_FILE`、`infrastructure/ci/except_pass_baseline.py` 的条目同步改名。

#### 四、验证

`test_chain` 6 PASS；`test_shot_contract` 39 tests OK（原 1 failure + 37 errors）；`import shot` 导出 26+ 名齐全；`tools/viewer/shot_root.py --help` rc=0；`link_check` 0 处断链。

#### 五、教训

**"建族目录"这个动作自带一个隐性风险：新建 `X/` 且带 `__init__.py` 时，会静默遮蔽根目录的 `X.py`。** 这一类不该靠碰运气——应该在 `registry.family_dirs` 或 `tool_registry` 里加一条硬检查：族目录名若与根级 `<name>.py` 同名，直接报错，要求先改名。这条属于下一步。

#### 六、提交

工具仓 `3b2a794`（chain + shot + hits_audit + baseline + 测试）。

---

### §三十一.19 本轮收口：断链 18 → 0，真红 11 → 4

#### 一、账

| 指标 | 起点 | 终点 |
|---|---|---|
| `link_check` 断链 | 18 | **0** |
| selftest 红 | 11 | 11 条里 **3 条是假红**（单独跑绿：cross_family_import / glb_export / shot_contract，selftest 子进程环境与并发改文件所致），**真红 4** |
| 包遮蔽同名模块 | 2 例未发现 | chain + shot 全修，并加护栏 |
| 新增护栏 | — | `test_family_dir_does_not_shadow_root_module` |

本轮修掉的测试（12）：`test_deliver_rc`、`test_repair_router`、`test_tool_draft`、`test_raw`、`test_anim_limits`、`test_bone_cover`、`test_shot_contract`（37 errors → 39 OK）、`test_gate_regression`、`test_glb_tex_dump`、`test_skirt_eval`（18 errors）、`test_skirt_gt`（6 errors）、`test_cross_family_import`。

#### 二、剩余 4 条真红（都有明确归属）

1. **`test_ledger_split`**：`rigcheck_tools.py` 1360 行 > 1350 上限。是并发会话新加条目顶破的守卫。**不调阈值**——按它自己写的提示，新条目应进 `ledger/appended.py`。归属并发会话。
2. **`test_parser_snapshot`**：`参数表与基线逐条一致` 失败。某脚本改了 argparse 参数、基线没跟。需要先看差异再决定"改基线"还是"参数改错了"——不能盲目重生成。
3. **`test_salvage_triage`**：分类期望 `ONESHOT` 与实际不符（`('ONESHOT', '短探针（2 行 / defs=0 / 无 CLI）')`）。
4. **`test_toollint_banner`**：banner-visible 判据 5 项 2 项不过。

这 4 条都不是这轮改动引入的，是并发迁移/新条目带来的漂移，留给下一轮逐条定性。

#### 三、扫描器空白（本轮新发现）

`link_check` 只认两种写法：`HERE / "x.py"`、`"x.py"` 裸字面量。**`os.path.join(ROOT, "_rigcheck" + "/<脚本>.py")` 这种「从仓库根拼 _rigcheck」的写法它看不见**——`test_gate_regression` 里 4 处（bind_flow / split_contract ×3 / split_risk）就是这么断了却没被报，靠测试自己 FileNotFoundError 才暴露。

下一轮给 `link_check` 加第三条判据：`_rigcheck/<name>.py` 形式的字面量，去 `_rigcheck/<脚本>.py` 与 `_rigcheck/<族>/<脚本>.py` 两处找。

#### 四、提交

`1ee5c7c` → `2ed34cc` → `8f0a330` → `6d11c00` → `cf8507a` → `a29f14a` → `3b2a794`（chain+shot）→ `d01e60c`（护栏）→ `880d212`（hair_attr shell 路径）→ `8f02bef`（skirt+gate_regression）→ `ab9cc0b`（glb_tex_dump）。

---

### §三十一.20 判据工程收口：先证尺子，再动代码

#### 一、先核查方法论本身

用户要求先确认"这套工程学方式是否可靠"。核查结果：

| 我们的做法 | 业界依据 | 判定 |
|---|---|---|
| 包遮蔽同名模块 | PEP 420 查找顺序（`foo/__init__.py` 命中即返回，否则 `foo.py`，再否则命名空间候选）+ CPython issue 30503（Nick Coghlan：候选映射命中一个就忽略其余） | 与规范一致 |
| 跨族 import 静态断言 | import-linter 的 forbidden / independence 契约 | 同类工具存在，方向正确 |
| pre-commit 门禁 | pre-commit（Yelp，多语言、隔离环境、staged） | 标准形态 |
| 手工正交合成数据 | hypothesis 的 property-based testing | 方向对，缺 shrinking |
| 孤儿脚本判死 | vulture 官方："动态语言会漏、隐式调用会误报" | 不判死是对的 |
| `sys.path.insert` 引导 | 业界推荐包化 + 相对导入（ruff TID252） | 断链总根源，但 Blender `-P` 单脚本执行逼出来的 |

结论：判据方向站得住；短板在"我们绕过了 import 系统"这个前提，只能靠静态检查兜底。

#### 二、`link_check` 第三条判据（`_rigcheck/<名>.py`）

前两条只认 `HERE / "x.py"` 与裸字面量，`os.path.join(ROOT, "_rigcheck/<脚本>.py")` 看不见——`test_gate_regression` 的 4 处（bind_flow / split_contract×3 / split_risk）就是这么断了没被报。

判据只靠存在性，不设豁免名单：`_rigcheck/<名>.py` 存在 → 正常；不存在但 `<名>` 在某族目录 → 真断链；哪里都不存在 → 夹具假名。

上线过程本身就是自证：

- 第一版报 **19 处**，15 处假阳（中文说明、HTML 产物、docs 指针夹具），同时暴露我自己的 bug——`root` 语义是 `_rigcheck` 自身，却算成了 `root/"_rigcheck"`，`exists()` 全部失效。
- 修 bug + 边界约束（前界 `^ / 引号 空格`、后界 `空白 引号 括号`）+ 排除产物文本与 `test_docs_*` 后，剩 **4 处全真**：`foot_roll_probe.py` 硬编码本机绝对路径指向已搬走的 `anim/anim_clip_suite.py`；`toollint.py` 生成的 contract 头部、`tripo/tripo_stageb.py` 的报错提示、`tests/test_anim_side.py` 的提示命令都指向旧路径。全修，断链 0。
- 反证：`cf8507a^` 版 `tests/test_gate_regression.py` 喂进去，精确命中 40/47/189/228——正是当年靠 `FileNotFoundError` 才暴露的四处。
- 自指假阳：`tests/test_link_check.py` 必须含示例断链，`scan()` 早有豁免，新函数漏了，补上。

#### 三、`parser_snapshot`

差异是 `+命令 topofl`。核实是 `run.py:149 _print_topofl_summary` 配套的真命令（2026-12-12 首版）。用 `RIGCHECK_UPDATE_PARSER_SNAPSHOT=1` 显式更新，**基线 diff 只有 +43 行**（685 条参数表里该命令那一段），无其他漂移。104 命令 / 685 参数，3 项全过。

#### 四、`ledger_split`

- `PUBLIC_LAYER`（规则 36 的 18 条登记）搬进 `infrastructure/registry/ledger_appended.py`，主文件只留再导出（-30 行）。
- `skirt_panel_split` / `skirt_texshot`（`7969d3c` 时塞进字面量区）送回 `apply()`（-12 行）。
- 判据改量 **`TOOLS = {}` 这一段**，不量整文件：1350 是给字面量区定的，整文件现在含头部逻辑 + 再导出 97 行（每增一条台账再导出就占一行），量整文件会把再导出误算成追加。阈值仍是 1350。
- 实测字面量区 1266（余 84）/ 整文件 1363。反证：塞 90 条假条目 → 1356 > 1350 红。
- 下游 `TestPublicLayerGate` 3/3、toollint 规则 36 OK。

#### 五、`salvage_triage`

`shared_names` 原来只 `glob(台账目录/"*.py")`。族目录化后 250 个脚本搬进 `anim/ body/ …`，归档区里与族内工具同名的件被判 ONESHOT/CANDIDATE，而实际"已上图"。新增 `shared_stems(root)`：根级 + `registry.family_dirs` 各族，与 `find_script` 同一事实源；main 与测试都改用它（此前测试自己另算一遍，双重实现）。

#### 六、`toollint_banner`

`TOOLS['bind_gate'].file` 已是 `bind/bind_gate.py`，测试夹具却写扁平 `bind/bind_gate.py` → `is_file()` 为假、整条静默跳过 → 两项假绿。补第 6 条判据：**台账 648 条 file 必须都在盘上**（实测 0 缺失）——规则 25 对不存在的 file 是静默 skip，漏改一条就整条不查。

#### 七、提交

工具仓：`3879aaa`（第三条判据）→ `03386d9`（自指豁免）→ `ffa33ea`（parser 基线）→ `505428f`（ledger）→ `23c8d57`（salvage）→ `9229199`（banner）。

---

### 三十一.21 口径对齐：staged 闸到底查不查死证据（2026-12-13）

`test_docs_lint_staged::test_staged_bad_ref_blocks` 长期红：BAD 文档里的死指针未被报。追到底不是 bug，是**两条口径没对齐**：

| 位置 | 说什么 | 谁对 |
|---|---|---|
| `lint_staged` docstring | "只跑文件局部判据（头部四行、引用存在性、裸编号歧义、**死证据**）" | 旧口径 |
| `_DEAD_EVIDENCE` 注释 | "存量债（**体检，不判红**）" | 新口径 |
| 提交 `430c577` | "死证据指针回体检口径（不判红）" | **裁决依据** |
| `test_staged_bad_ref_blocks` | 断言 `nope.json` 必须被拦 | 过时 |

结论：**刻意的降级**（存量太多，判红等于拦所有人），不是误删。处置两条：

1. `lint_staged` docstring 注明"死证据归 `infrastructure/reports/dead_evidence_report.py`，430c577 回收"；
2. 测试改 `assertNotIn("nope.json")` 并写依据——把这个决定**锁住**，防止后人"顺手加回判红"。

复验 `tests/test_docs_lint_staged.py`：OK。

**附带教训（并发仓）**：`git commit` 连续 `fatal: unable to read 9fa0d46…`，`git fsck` 却不报 missing——是并发会话 index 里存着一个已丢失 blob，`--amend` 要读完整 index 被它卡住。解法：备份 `cp .git/index /tmp/idx.bak` → `rm .git/index && git reset --mixed HEAD` 重建（工作区不动）→ add 目标文件 → amend。**先备份再动 index**，否则并发会话的 staged 一起没。

提交：`56ee80d`（并覆盖了一次误提交的 `test`，未 push，历史干净）。

---

### 三十一.22 性能债：`toollint.run` 90s → 50s，`test_regression` 撞 600s 上限（2026-12-13）

**表象**：`run.py selftest` 里 `tests/test_regression.py rc=124 超时 >600s`。单跑计时 >900s，不是并发假红。

**追法（三步，每步都留读数）**：

1. **栈采样**（`signal.ITIMER_REAL` + `traceback.extract_stack`，1.5s 一次）：20 次采样里 10 次在 `toollint.scan_stats`。
2. **单点计时**：`scan_stats('.')` = **21.9s**。原因 `rglob("*.py")` 走全树——`.git` 的 18 万对象、`reports/` 上万 json 全 stat 一遍才按 parts 过滤。
3. **改 `os.walk` 剪 `.git`/`__pycache__`/`node_modules`** → **0.64s（34×）**，计数一字不差（541 / 1503 / 962）。

第二轮采样又抓到两处：

| 热点 | 机理 | 修法 |
|---|---|---|
| `registry.family_dirs` | 648 条台账每条问一次，每次 iterdir+逐目录 glob | 进程内缓存 + `invalidate()` |
| `registry.script_file` | 每条 ×20 个族目录各一次 `exists()` | `family_stems()` 缓存 stem 集合，纯内存查 |
| `toollint._walk` 默认 skip 空 | `_json_files` 把 `.git` 全 stat | 默认剪 `.git`/`__pycache__`/`node_modules` |

**踩坑**：`family_dirs` 第一版用「子目录 mtime」做缓存 key——结果 **648×20 次 stat 成了新热点**，137s 只降到 105s。改成纯路径 key 才有效（一个进程内族目录集合不会变，需要时 `invalidate()`）。

**读数**：`TestToollintRefusal` 4 case **137s → 100s**；单次 `toollint.run` **90s+ → ~50s**。

**遗留（需拍板）**：单次 `run` 仍 ~50s（610 项检查 × 全树读文件），`test_regression` 361 case 单跑 >900s，仍撞 selftest 600s。下一步只能**逐检查打点**（`RIGCHECK_PROFILE=1` 在 `run` 里每项前后计时）再决定：哪些能并、哪些能缓存、哪些该拆出 selftest 单独定时跑。

提交：`d407af7`。

---

### 三十一.23 `RIGCHECK_PROFILE=1` 落地：50s 到底花在哪（2026-12-13）

上节说"下一步只能逐检查打点"，本节兑现。做法：`run()` 首行按环境变量给**所有** `check_*` 包一层计时（运行时，不逐处改写——15 个点手改容易漏，新增的还自动覆盖）；末尾在总判词**之前**打账单（guard 只读末行做摘要，别被带偏）。默认关，零开销（一个 `getenv`），实测关闭时输出 0 行。

**账单**（本机，`RIGCHECK_PROFILE=1 python3 _rigcheck/toollint.py .`）：

| 项 | 秒 | 备注 |
|---|---|---|
| `check_three_cache_freshness` | 5.25 | 12 个资产 × `vs._partmap` 0.4s/个；覆盖它要动 viewer 服务（生产进程），暂不动 |
| `check_readout_abs_paths` | 4.92 | 走 `_json_files` 全树（`reports/` 上万 json） |
| `check_shim_copies` | 4.52 | |
| `check_blender_dep` | 4.44 | |
| `check_family_health` | 3.85 | |
| `check_blender_bypass` | 3.28 | |
| `check_docs_work_refs` | 3.13 | |
| `check_tools_registry` | 2.59 | 已从 7.6s 降到这（family_dirs/script_file 缓存） |
| 合计 | **43.3s / 30 项** | 其余时间在 run 的非 check 逻辑 |

**结论与分界**：单项最高 5.25s，**没有单点是 50s 的元凶**——是 30 项 × 平均 1.4s 的加总。继续抠单项是线性收益（抠到 0 也只有 ~43s），且每项都绑着判据语义，风险不低。

真正的杠杆在**结构**：`tests/test_regression.py` 361 个 case 串行单跑，摊下来每 case 2.5s。要进 600s 只有两条路，都需要拍板：

1. **拆分**：按 `Test*` 类切成 3–4 个文件（如 `test_regression_cli.py` / `_docs.py` / `_ledger.py`），selftest 并行跑；改动大但一劳永逸。
2. **拆出** selftest：把 `test_regression` 从 `run.py selftest` 移出，交 CI 定时跑（本地门禁只跑快集）。

提交：`3e16a85`。

#### 更正（同日晚，实测）：`test_regression` 已回到 184s

上表的"361 case 单跑 >900s"是**修复前**的读数。三处剪枝（`scan_stats` 34×、`family_dirs`/`family_stems` 缓存、`_walk` 默认剪 `.git`）叠加后：

```
$ python3 tests/test_regression.py
Ran 361 tests in 178.920s
OK (skipped=1, expected failures=5)
```

**184s 总耗时、361 项全绿**。600s 上限不再是问题，**拆分方案不必做**——两条出路作废，留档备查。

数字纪律：本节先写"需要拍板拆分"，实测后必须回来更正，不能让旧读数继续被引用。

---

### 三十一.24 `_TREES` 缺 mtime 校验：同进程"先扫后改再扫"会读到旧 AST（2026-12-13）

`test_except_pass` / `test_json_inline_dump` 的 `test_baseline_only_blocks_increase` 变红：改完文件再扫，`new` 仍是 0。

**最小复现**（不依赖测试框架）：

```python
p.write_text("...1 处 except pass...")   ; T.except_pass(d)  # 1
p.write_text("...2 处 except pass...")   ; T.except_pass(d)  # 仍是 1  ← 应该是 2
T._TREES.clear()                          ; T.except_pass(d)  # 2
```

根因：`toollint_rules._tree_of` 的记忆缓存 key 只用 `str(p)`，**不看 mtime/size**。

**影响面**：生产上 `toollint` 单进程只读一次文件，无影响；但**任何"先扫后改再扫"的测试都可能假绿**——这两条恰好断言"应该变红"，才把它暴露出来。属于"尺子自己会撒谎"那一类，比判据错更危险。

**处置**：`infrastructure/lint/toollint_rules.py` 当时是并发会话的未提交半成品（`M`，10:07），不在别人的工作区上动刀。修法写在这里：`key = (str(p), p.stat().st_mtime_ns, p.stat().st_size)`，或在测试里显式 `T._TREES.clear()`（后者只治测试，不治根）。

**当前 selftest 读数**：232 ✓ / 2 ✗，两条红均来自此项。

---

### 三十一.25 `_TREES` stale + `_tree_of` 返回 None：一并修掉（2026-12-13）

上节记的两条红（`test_except_pass` / `test_json_inline_dump`）与另两条（`test_rules_hostile_input` / `test_probe_catalog`）同源，在 `toollint_rules`：

| 缺陷 | 现象 | 修法 |
|---|---|---|
| `_TREES` 只按路径做 key | 同进程"先扫→改文件→再扫"拿回旧 AST，`new` 恒 0 | `key=(path, st_mtime_ns, st_size)` |
| `_tree_of` 语法错返回 `None` | 14 个调用点只有 10 个 `except SyntaxError`，4 个直接 `tree.body` → `AttributeError`，8 条规则一起崩 | 14 处统一 `if tree is None: continue` |

第二条的严重性：`_tree_of` 的 docstring 说"与 `fastast.parse` 一致（记 None）"，但调用点按"抛 `SyntaxError`"写的——**契约两边不一致，谁也没发现**，直到垃圾树用例把 8 条规则一次性打崩。真仓无语法错文件，`continue` 分支 0 命中，无回归。

复验：4 个文件全绿（`test_except_pass` / `test_json_inline_dump` / `test_rules_hostile_input` 3/3 / `test_probe_catalog` 7/7）；`test_def_drift`、`test_tool_registry` 不受影响。

提交：`2af97f6`。

---

### 三十一.26 `test_shot_contract` 从主仓根跑会静默空转（2026-12-13）

selftest 用 `cwd=主仓根`，本文件因此红：`FileNotFoundError: configs/shot_cluster.json`（读的是相对 cwd 的路径）。

**比崩更糟的是后半段**：紧接着 `p = Path(n); if not p.exists(): continue`——从主仓根跑时**全部为假**，循环整个跳过，测试变成"什么都没查"的假绿。崩至少看得见，空转看不见。

修：`root = Path(__file__).resolve().parents[1]`，`configs/` 与冻结清单里的文件名都挂到 `root` 下。双 cwd 复验 39/39 OK（`_rigcheck` 内 / 主仓根）。

**普遍性**：这套"测试文件里写相对路径"的写法只要有第二处，就同样会在 selftest 的 cwd 下静默空转。判据给的是"通过"，实际一个文件都没看——和 §31.24 的 `_TREES` 同属"尺子自己撒谎"。要不要全仓扫一遍 `Path("...")`/`open("...")` 的相对路径字面量，列入下一轮。

提交：`e67549c`。最终 selftest：**415 ✓ / 1 ✗**（该条即是本项，修后双 cwd 全绿）。

---

### 三十一.27 "尺子撒谎"两类病，全仓清一遍（2026-12-13）

§31.24 / §31.26 是同一类病：**判据看起来在查，实际没查**。本节把它当模式来扫，而不是当个案来修。

**一、靠 cwd 找文件（测试侧）**

静态扫 `tests/*.py` 里的 `Path("相对")` / `open("相对")`，排除绝对路径/盘符/URL/纯文件名，共 8 处命中：

| 位置 | 判定 | 处置 |
|---|---|---|
| `tests/test_shot_contract.py:316` | 故意做被测输入（验证 `resolve_outdir` 把相对写法统一） | 加 `# noqa: cwd-relative` 自证 |
| `tests/test_ik_dual_side.py:30` | `.work/...` 靠 cwd；且 `print+return` 在报告里算"通过" | `parents[1]` + 改 `skipTest` |
| `tests/test_vrm_humanoid.py:25` | `rigcheck-binding/...` 靠 cwd（该目录在主仓根） | `parents[2]` |
| `tests/test_regression.py:1397/1988` | 假路径（`C:/`、`X:/`） | 无害 |
| `seam/seam_relax.py` / `animlib_extract.py` / `infrastructure/docs/entry_check.py` | CLI 默认输出目录，相对 cwd 合理 | 无害 |

**关键区分**：`print + return` ≠ `skipTest`。前者在 unittest 报告里是"通过"——一个永远绿的装饰；后者显形为 skip。`test_ik_dual_side` 就是前者，资产清掉后一年没人发现它没跑。

**二、路径做 key 的缓存（生产侧）**

全仓清点 `_CACHE` 类，5 处纯路径 key：`anim_verdict` / `skirt_gt` / `skirt_eval` / `limits` / `repair_router`，全是"读判据 json 并缓存"。统一改成 `(路径, st_mtime_ns, st_size)`，文件不存在时不缓存（照常抛原错）。生产单次进程无影响，但尺子必须一致。

**三、落成判据（不止这次修完）**

新增 `tests/test_cwd_independent.py`：扫 `tests/*.py` 的相对字面量，带两条**自证用例**（造坏例必被抓 / noqa 必放行）——防止判据自己是空转。上线即抓到 1 处，说明它不是空跑。

提交：`65368ab`（判据 + 死测试）、`fb1e7fc`（5 处缓存）。

---

### 三十一.28 P0 缓存契约 + P1 测试生命周期（2026-12-13）

#### P0：`_BPY_CACHE` / `_BPY_TOP_CACHE` 漏掉了

用户核对 GitHub master 时点出：上一轮清点的 5 处缓存清单里**没有** `toollint._BPY_CACHE` 与 `_BPY_TOP_CACHE`。核实无误——两处都是纯路径 key，且**读不到时写 False 负缓存**（文件后来出现也永远 False）。

修：新增 `_file_sig(path) = (路径, st_mtime_ns, st_size)`，`None` 表示拿不到 stat、**不许缓存**；两处读失败一律 `return False` 不落缓存；写回前判 `key is not None`。

新增 `tests/test_file_cache_contract.py`（7 例）覆盖每一类缓存：

| 缓存 | 用例 |
|---|---|
| `_BPY_CACHE` | missing→created（治负缓存）/ 内容变必失效 |
| `_BPY_TOP_CACHE` | 函数内延迟 import 不算顶层 / 顶层变了要刷新 |
| 负缓存条目 | 读不到的文件不得进 `_BPY_CACHE` |
| `_TREES` | 先扫、改、再扫 |
| `limits.crit` / `repair_router.table` | 改判据/路由表必重载 |

**反证**：把 `_file_sig` 退回 `(路径,)` → 本用例 2 红；恢复 7/7 OK。

#### P1：skip 不是通过，永久 skip 是债

`tools/gate/skip_audit.py` 把 51 处 skip 归四类：

| 类 | 数量 | 处置 |
|---|---|---|
| environmental | 19 | 放行（无 bpy/Node/Pillow/trimesh/单仓 checkout/数据形态缺字段） |
| temporary | 30 | 必须 `# skip-until: YYYY-MM-DD`；无期限 ERROR、超期 WARNING |
| obsolete | 2 | ERROR（已清/已迁走/永久消失 → 删/迁/重写） |
| 伪 skip（print+return） | 0 | 原 1 处（`test_vrm_humanoid`）已改 `skipTest` |

**不只看次数**：temporary 反复出现 ≠ obsolete；是否死亡要看依赖还在不在、业务契约还有没有。判据只把"声称缺件 + 期限"摆出来，删除决定留给人——这一条明确写在模块 docstring 里。

**基线冻结**：存量 28 条进 `baselines/skip_audit_baseline.json`，只拦新增（同 `scripts_root_baseline` 先例）。

**验收 11 例**，含两条防绕过：

- `test_rewording_does_not_clear_alert`：把"交付件不在盘"改成"交付件暂时不在盘"→ 仍报（基线 key 含原因文本，改说法洗不掉债）；
- `test_baseline_suppresses_existing_only`：同一文件多塞一条同文案 → 只报新增那条。

**反证**：删掉 `classify` 的 obsolete 分支 → 2 红；恢复 11/11 OK。

#### 关于 P2（并行化）

按用户意见暂缓。依据不变：43.3s 是 30 项 × 平均 1.4s 的加总，单项最高 5.25s；先做共享上下文（AST / 全树遍历 / bpy 探测 / registry）与依赖图，再谈线程池，且串行与并行结果必须逐项一致（rc / 警告 / 拒跑状态）。`RIGCHECK_PROFILE=1` 账单保留。

提交：`40f9468`（P0）、`3c1269f`（P1）。

### §三十一.29 判据变异探针：通过率不是有效率

上一节收口时留了个尾巴：`RIGCHECK_PROFILE=1` 报 `计到 45.1s / wall 60.3s / 未归因 15.2s`。本轮先把它查清，再决定要不要继续查。

#### 15.2s 归因：查到的和查不到的

三处优化生效，但未归因没降：

| 改动 | 前 | 后 | 说明 |
|---|---|---|---|
| `scan_stats` 剪 `reports`/`.work` | 4.12s | 0.59s | `reports/` 5240 文件只有 2 个 py，且都不是判据对象；排除不缩小任何判据视野 |
| `registry.tracked_rels` 进程内缓存 | 0.633s/次 × 4+ | 0.00013s | 一次 run 里 `_scripts()` 被调 4+ 次，每次整遍 `git ls-tree -r HEAD` |
| GC 实测 | — | 6.3s / 2452 次 | 最长单次 1.34s |

排除的可能：输出只有 133 行（不是 print 刷屏）；`>/dev/null` 64s vs `|pipe` 63s 无差；cProfile 里 `run` 自身 tottime 仅 0.005s，说明剩下的不是 CPU 而是**等待**（`posix.stat` 51705 次、`select.poll` 57 次 subprocess）。

**判断：值不得再查。** 理由不是"查不动"，而是它**不再是阻塞项**——见下。

#### 为什么不先修完归因：探针不需要跑 run

原本的顾虑是"变异探针要跑 30 次完整 check，15s 未归因会被放大 30 倍"。这个顾虑建立在错误的实现上：探针是**直接调单项判据函数**，`only` 参数让它只扫一个文件，与 `toollint.run` 完全解耦。实测整表 0.1s。

由此结论反转：**15.2s 归因从 P0 降级为已知项**，探针直接上。

#### 探针要回答的问题

654 条 TOOLS / 30 项判据 / 423 个测试，但从没有一条记录说明"哪条判据真的命中过"。判据从不报错有三种完全不同的原因：

- (a) 没违规 —— 健康
- (b) **已空跑** —— `here.glob` 扫不到东西、路径搬走后 `return []` 静默 skip
- (c) 判据写反 —— 条件反了、豁免正则吃掉了全部命中

`test_toollint_banner` 那次就是 (b)：`bind/bind_gate.py` 移到 `bind/bind_gate.py` 后整条判据静默跳过，靠人肉发现的。

> 通过率与有效率不是同一个指标。`gate_mutation_probe` 量的是后者。

#### 设计：三态 + 不跑要说明

| 态 | 含义 | 判据行为 |
|---|---|---|
| `hit` | 确定违规 | 必须命中，否则失败 |
| `clean` | 干净输入 | 必须不命中（抓"无条件报红"的疯判据） |
| `gap` | 已知盲区 | 不命中是已知的，进 GAP 清单逼人决定，不算通过也不算失败 |
| `SKIP` | 需要账仓/bpy/git 历史 | 显式记原因，**不计通过** |

两条实现纪律：

1. **坏例写在 `mkdtemp()` 空目录里跑**，不碰真实仓、不拷 76MB。判据扫 `here.glob("*.py")`，空目录 + 一个坏例就是精确命中，也没有并发污染。
2. **断言比到文件名，不比"有没有命中"**。否则真实仓的存量命中会让坏例假通过——这是最容易被绕过的一环。

#### 实测与首个真发现

10 命中 / 0 失败 / 1 已知盲区 / 1 SKIP，**0.1s**，覆盖规则 19–30 的主形态。

`check_polygon_area_fan` 的 `has_cross` 只认 `xx.cross()`（`ast.Attribute`），而 `from numpy import cross` 后裸调 `cross(...)` 是同一类缺陷却漏判。**没有擅自改判据**——它进 GAP 清单，补还是接受窄化由人决定。探针的第一个产出是"判据的边界"，不是"判据的通过"。

#### 自证 7 例与反证

| 用例 | 防的是什么 |
|---|---|
| 死判据（永远 `return []`），list 与 dict 两种返回形态 | 探针对死判据放行 |
| 疯判据（无条件报红）→ clean 用例必须失败 | 探针对误报放行 |
| `_hit` 命中别的文件不算本用例命中 | 真实仓存量导致的假通过 |
| 抛异常的判据必须失败，不能当通过 | 判据崩了但 rc=0 |
| 坏例真写进判据目录、跑完真清掉 | 探针污染仓库 |
| 集成：仓库现状下静态用例全绿、命中数 ≥ 10 | 大批判据集体死亡 |

**反证**：把探针的 `ok = hit` 改成 `ok = True`（探针自己撒谎）→ 2 红；恢复 → 7/7 OK。

#### 边界

- 探针**不回答**"覆盖够不够"，只回答"这条判据是不是活的"。
- 判据通过探针 ≠ 判据正确。`hit` 只证明它在叫，不证明它叫得对。
- 30 项判据里本轮只覆盖 12 项；其余需要账仓快照/bpy/git 的暂列 SKIP，原因已写在用例里。

提交：`6f4fcbd`（性能三处 + wall/未归因打点）、`660e914`（探针 + 7 例自证）。

### §三十一.30 两个口径修正：判据是 46 项，账单漏了 11 条规则

上一节把 15.2s 未归因"降级为已知项"，理由是不阻塞探针。这一节把它查清了，结论比预期严重：**不是查不出，是账单本身是假的**。

#### 根因：计时器只包了一个模块

`_prof_wrap` 遍历 `toollint` 模块的 globals，给 `check_*` 包一层计时。但规则 18–30 的实现体在 `infrastructure/lint/toollint_rules.py`，`run` 里通过 `_trules.check_xxx()` 调用——`Attribute` 形态，不在 `toollint` 的 globals 里。

于是这 11 条规则**照跑、照打印结果，但从不进耗时账单**。

| 口径 | 修前 | 修后 |
|---|---|---|
| 计入项数 | 31 | **47** |
| 计到 | 45.1s | **50.9s** |
| 未归因 | 15.2s | **6.8s** |

剩下 6.8s 与实测 GC 6.3s / 2454 次吻合，账单闭合。

`_prof_report` 同时从"只打前 15 项"改为全打——藏掉第 16 项以后，让"31 项"这个数字无法复核，正是同一类毛病。

#### 连带修正：判据数是 46，不是 30

`python3 toollint.py . | grep -c "^toollint/"` = **46**。之前的"30 项"完全来自漏计时的账单。

这个数字还影响探针的注册真源：从 `toollint.run` 的 AST 提取判据集时，只认 `Call(func=Name)` 会漏掉 `_trules.check_*` 的 11 项，必须同时认 `Attribute`。**与未归因同一个根因，两处一起修。**

> 一个数字被引用得越久，越要复核它是怎么算出来的。"30 项判据"被引用了十几轮，从没人问过它为什么是 30。

#### polygon-fan：补漏，但按来源识别

`has_cross` 原先只认 `xx.cross()`，`from numpy import cross` 后的裸调漏判。

补法不是"所有叫 cross 的都算"——本仓 `eyediag_core.py:126` 就有 `cross(lo[-2], lo[-1], p)`，那是自定义 3 参叉积。放宽成宽口径会立刻变成误报机器。

新增 `_numpy_cross_refs(tree)`，只认能证明来源的四种形态：

| 输入 | 判定 |
|---|---|
| `import numpy as np` + `np.cross()` | 命中 |
| `import numpy` + `numpy.cross()` | 命中 |
| `from numpy import cross` + `cross()` | 命中 |
| `from numpy import cross as c` + `c()` | 命中 |
| `np.cross()` 但模块无 numpy 导入 | 不判（来源不可证明） |
| 自定义 `def cross` | 不判 |
| `obj.cross()` | 不判 |

存量复核 `polygon-fan：新增 0 / 存量 0`——收紧没有丢掉任何真实命中，说明原来的宽口径在本仓一直是空转的。

#### 46 项登记：从"检查器在跑"到"检查器有能力"

`GATE_COVERAGE` 逐项登记 46 项：11 项 `active`（有可执行坏例）、35 项 `not_implemented`（逐项写原因）。

`integrity()` 双向核对两类缺口：**run 里执行但没登记**（判据在裸奔）、**登记了但 run 不调**（陈旧登记）。

`detect_environment()` 一次检测 `repository_tree / asset_snapshot / bpy / git`，全部探针共享。不让每条用例自己 `try import bpy`——同一轮报告里出现"这条认为 bpy 可用、那条认为不可用"，比缺能力本身更难排查。

**SKIP 是运行时结论，不是判据的永久属性**：同一条用例缺能力时 SKIP、能力恢复后真跑并命中。有专门测试钉住这一条，防的是把"没能力"写成永久 skip 文案、报告上永远显示"已处理"。

#### strict：阻断"46 项都登记、35 项永远不跑"

`--strict` 下任一存在即 rc=1：失败 / 完整性缺口 / 盲区 / SKIP / **无责任人**。

最后一条是用户提的"另一种假绿"。现在实测：`严格模式阻断：无责任人 35 → rc=1`。这条不是 bug，是发布前必须有指派动作的显式闸门。

#### 接入 selftest，不进 pre-commit

`run.py selftest --probe-strict`。`_run_probe()` 用子进程跑（探针会动模块级缓存，同进程会污染观测值），落 `baselines/probe_report.json` + `probe_history.jsonl`（同摘要 1 小时内不重复写）。

两个入口职责不同：pre-commit 拦本次提交引入的已知问题；探针证明检查体系本身还有效。

#### 边界

探针只证明**代表性违规能被发现**，不证明判据覆盖所有可能违规。`hit` 只证明判据在叫，不证明它叫得对。46/46 不能读成"46 项判据绝对正确"。

提交：`3468d9e`。

### §三十一.31 外部白模 QA 规划对照：8 项已有、3 项真缺、3 项不该照做

用户给了一份 GPT 的完整规划（存 `docs/2026-12-13-tripo3d-qa-plan-外部规划.md`）。逐项对照现状，结论是**不宜照它新建管线，宜当覆盖率清单**。

#### 它建议的六大类，项目已有 8 项

| 规划项 | 项目现状（证据） |
|---|---|
| 拓扑：非流形边 | `mesh/mesh_struct.py` / `mesh/mesh_view.py`（边界边与非流形边**分开计数**，丛雨实测 5349 / 195） |
| 水密判定 | `core/actiongate.py:42`「水密 = 无边界边 且 无非流形边」；且非流形边分全局/局部两档（比规划细） |
| 连通组件 | `mesh/mesh_topology.py` 并查集、`uv/uv_conncomp_probe.py` |
| 尺寸比例/朝向 | `tools/geometry/obj_facing.py`（镜像拟合定左右轴）、`tools/gate/axis_guard.py`、`rigfit` 高度带 |
| 逐件/碎件 | `part/part_peek.py`（suspect）、`part/part_join_audit.py` |
| UV 质量 | `glb/glb_uv_peek.py`（岛数 / texel 密度 / 材质数分档） |
| 多视角截图 | `deliver/deliver_shots.py`、`group_color.py`、`shot_manifest` 回填链（比规划的「六方向截图」成熟） |
| 一条命令出总判定 | `tools/gate/g1gate.py`（PASS / PASS_WITH_LIMITS / BLOCKED + 机读 JSON + 退出码映射 + known_limits） |

`g1gate` 的设计比规划的 `PASS/WARNING/FAIL` 更细：它把「未焊件」「碎件 suspect」明确判为处理步骤而非缺陷（`PASS_WITH_LIMITS`），且坚持「零新判据、规则引用既有单源」。

#### 真缺 3 项

1. **通用 mesh 自交**（triangle-triangle intersection）。仓库只有领域特化版（`hair/hair_cross.py` 头发穿插、`armpit_constraint_probe.py` 腋下），没有「这件网格自己跟自己相交」的通用判据。规划特意提醒 `is_watertight` ≠ 自交，这一条是对的。
2. **按模型类型分规则**。全库没有 `model_type` 概念，人物/动物/产品共用 S3 一套标准。
3. **缺陷证据页**。有 `infrastructure/reports/reportlib.py` / `tools/viewer/vrt_report.py`，但没有「缺陷位置 + 区域截图 + 修复建议」的 HTML 聚合页。

#### 不该照做 3 点

1. **不新建 `tripo3d_qa/` 平行管线**。它建议的六层目录（loader/checks/render/reports）在 895 脚本里全部已有对应物，再开一套等于第二事实源。
2. **不用 trimesh 取代 bpy 主链**。trimesh 适合无 bpy 环境兜底，但项目渲染/权重/骨架全在 Blender 内；主链换库会丢功能。
3. **不引入「AI 判完」**。`g1gate` 现在的做法是「视觉完整性缺失是人工出口，工具点名提示、不冒充判完」——这比让多模态模型给结论更诚实，也符合本项目对假绿的长期治理。

#### 建议动作

把它当 checklist，把缺的 3 项补进 `g1gate` 的 known_limits 或新增判据，而不是另建系统。第 1 项（通用自交）优先级最高：它是唯一「规划点出、项目完全没有、且能被确定性算法判定」的项。

### §三十一.32 通用自交检测：三次「判据自己错了」，一次「反证自己撒谎」

`tools/geometry/self_intersect.py` + 接入 `g1gate`。这是外部规划里唯一值得立刻做的缺口。

#### 为什么 `is_watertight` 不算数

水密只说明没有边界边。自交的球可以是水密的，自交的白模也可以是。两者是不同的拓扑事实。

#### 分级，不是布尔

| 类型 | 含义 | 判定 |
|---|---|---|
| `TRANSVERSE` | 交线确实从三角形内部穿过 | **FAIL** |
| `EDGE_PIERCE` | 边扎在面边上（重心 ≈ 0） | WARN |
| `COPLANAR_OVERLAP` | 共面重叠薄片 | WARN |
| `CONTACT` | 贴面/贴边接触 | WARN |

分级不是为了让数字好看，是因为处置不同：穿模要改模或重生成，重叠薄片该焊该删。

#### 三次判据自己错了（全部由真实数据撞出来）

**① 量纲混用**：`eps` 是长度（对角线 × 1e-6），却拿去跟 `u/v/t`（无量纲）比。1e6 尺度下 `eps≈5.6`，把所有 `t∈[0,1]` 都放过，真实穿透被判成接触。改为分量纲。

**② 交线落在剖分边上**：两个同构立方体穿插，交线恰好沿三角剖分边，每条边-三角形命中都只报 `touch`。改为「双向命中点距离 > eps ⇒ 交线是线段」，并加「双向跨越对方平面」——否则「竖直三角形底边贴在平面上」（面贴合）会被判成穿模。

**③ BARY 判据过严**：原要求交线中点同时在两个三角形内部。但三角-三角相交时交线天然落在**一个内部、一个边上**，要求两者都在内部会把真实穿模降级成扎边。改为 `max(重心A, 重心B) > 0.01`。

#### 真实数据校准

| 件 | 面数 | 耗时 | trans | pierce | coplanar | contact | 结论 |
|---|---|---|---|---|---|---|---|
| `head_v7b.obj` | 8 292 | 2.8s | 0 | 0 | 0 | 0 | PASS |
| `src_h31.obj` | 90 213 | 12.5s | 27 | 1 364 | 1 | 17 048 | BLOCKED |

- 200 条 pierce 抽查重心**全为 0.0000**（确实贴边，不是穿模）
- 27 处 trans 的 bary 分布 0.0145–0.28，一半 > 0.2（明确内部）
- 真实尺度对照：50 单位立方体平移 20 单位穿插 → FAIL；分离 → PASS

**没有为了让数字好看调 0.01 这个阈值**，而是把 `bary / line_len / via` 写进证据，让临界项可以逐条审查。

#### 接入 S3 Gate

作为独立 row `SELF_INTERSECT`，不并进其他拓扑行。`SKIP_SELF_INTERSECT=1` 可单独豁免，但会留 `PASS_WITH_LIMITS` 一行——不会变成「没人知道它没跑」。面数 > 120k 或候选溢出时如实报「未判/不完整」。

#### 反证自己撒谎了（这段比算法更值得记）

第一次反证：把 `max(bary) > BARY_INSIDE` 改回 `and`，预期测试变红——**没红**。原因：那行在重构中已变成 `bx = max(...)`，字符串没匹配上，注入等于没做。

第二次按变量级注入 `max → min` → 3 例红，恢复 15/15 OK。

如果没查这一步就写「已有反证」，文档里会留下一条假的防伪记录——**比没有反证更糟**：它让人以为这里有防线。任何注入式反证，替换后必须确认目标字符串真的变了（`assert` + 打印），不能只看测试结果。

#### 边界

- 候选溢出（> 40 万对）时结果不完整，报告会写明，但**不完整的结果仍可能漏掉穿模**。
- 坏例只证明「代表性违规能被发现」，不证明覆盖所有穿模形态。
- 27 处穿模是否该重生成，是资产侧决定；本判据只负责让它显形。

提交：`60b366c`。

### §三十一.33 把反证变成机制；以及「不完整」两个字有多重

#### P0：反证必须证明自己真的发生过

`tools/geometry/mutation.py` 把上一轮的事故固化成一个守卫。五步，缺一步就抛 `MutationError`：

| 步 | 断言 | 挡住什么 |
|---|---|---|
| 1 | 注入前 `old` 必须在文件里 | **反证写错了**（上一轮的 27 次事故就是这一步没做） |
| 2 | 替换后 sha256 必须变 | `str.replace` 静默无操作 |
| 3 | 调用方断言测试变红 | 断言太弱、改的不是关键路径 |
| 4 | 退出后 sha256 必须回到原值 | 恢复失败 |
| 5 | 回调抛异常/又改文件时仍强制恢复 | 工作树残留 |

用上一轮那个真实案例验证：把已经重构掉的 `if max(_bary_min(...)) > BARY_INSIDE:` 注入进去，守卫**当场拦下**并给出提示——

```
× 反证无效：注入目标不存在于 tools/geometry/self_intersect.py
  → 这是**反证写错了**，不是代码变了。
```

如果当时有这个工具，那份假反证根本写不进提交信息。8 例自证（目标缺失 / 多次命中 / 正常注入 / 异常恢复 / 回调二次改文件 / 注入生效但测试没红 / 等价替换）。

#### P1：退化三角形

`DEGENERATE_GEOMETRY` 独立成类，**不参与精判**，也不许冒充 `CONTACT`。理由：共线三角形法线是零向量，Möller–Trumbore 的 `det` 趋近 0，`u/v/t` 算出的是浮点噪声。

判据用相对量 `2*面积 / 最长边²`——共线是 1e-15 量级，正常细长三角形 ~1e-3。绝对阈值（`面积 < eps²`）在 1e6 尺度下几乎不触发。原因分 `duplicate_vertex` / `collinear`，因为修法不同（合并顶点 vs 补面）。

真实件复核：两个测试件退化面都是 0，说明过滤没改变结果。

#### P1：共面边界

补了两例之前没有的：**绕向相反的共面重叠**（法线反向，靠 `|cos|` 和绝对平面距离仍能认出）、**共面但只共边零重叠**（正常焊接，不许报重叠）。

#### 最重的一条：截断不是「保守」，是「撒谎」

`MAX_CANDIDATES` 之前只是一个 `set` 上的切片。把候选枚举改成逐桶组合 + int64 去重后，第一次能报出真值：

| 口径 | 候选总对 | 已测 | 未处理 | 真穿模 |
|---|---|---|---|---|
| cap=400k | 3 642 399 | 400 000 | **3 242 399（89%）** | 22 |
| 全量 | 3 642 399 | 3 642 399 | 0 | **259** |

**低估 9.6 倍。** 而且同一件、同一 cap、只因为候选枚举顺序变了，从 27 变成 22——**截断值既低估又不稳定**。

更糟：截断版报「最深 0.242% 对角线」，全量报「最深 0.683%」——**连「最深多少」都会错**。

结论：`candidate_overflow=True` 时，报告里的每个数字都只是采样，不是结论。`g1gate` 现在会把「总/已测/未处理」三个数原样打出来，并给出全量复判命令（`--max-candidates=0`，90k 面约 64s）。

#### 第 4 个「说的和做的不一致」

全量跑完发现 259 处 `TRANSVERSE` 的 `line_len` **全是 `None`**。

原因：`_pair_kind` 遇到第一个 `through` 就 `break`，于是永远走不到收集线段的分支。而 §31.32 写的是「收集双向全部命中点，两点距离 > eps ⇒ 交线是线段」。

修法是先收全量，再取最远两点。修复后同样 259 处，`via` = 198 条 `edge_segment` + 2 条 `edge`，`line_len` p50 = 0.0282。

这和「假反证」同源：**文档描述的算法和代码运行的算法不一致，而测试只验了分类结果，没验证据字段**。

#### 穿透深度：259 处里没有一处是深穿

| 分位 | depth_rel（交线长 / 对角线） |
|---|---|
| p10 | 4.03e-05 |
| p50 | 2.45e-04 |
| p90 | 1.15e-03 |
| max | 6.83e-03 |

模型对角线 135.2，即 p50 ≈ 0.033 单位、最深 0.92 单位。**全部在 1% 对角线以内**，是缝合级微穿，不是「模型卷了」。

这与截断版的画像（27 处里一半 bary > 0.2）完全不同。所以「259 处穿模」这个数字不能直接用来决定重生成，必须配深度分布看。阈值要不要把 `depth_rel` 纳进分级，是资产侧的业务决定——本轮只把分布摆出来。

#### 边界

- 全量 64s 不适合放进默认门禁，默认仍是 400k cap + 明确标注。
- 分桶是「按单元格切」，跨桶对靠 `seen` 去重，**没有漏**（逐桶枚举覆盖所有共现桶）；但内存仍是 O(候选数)。
- 真正的「分块 + 可续 + 每块成功才算完整」还没做；当前全量是一次跑完。
- `depth_rel` 只在 `TRANSVERSE` 上有意义；`EDGE_PIERCE` 的 line_len 是扎边长度，不是穿透深度。

提交：`e7e9a14`。

### §三十一.34 去重逻辑裸奔；以及反证第二次撒谎

#### 内存：676MB → 179MB，结果一字不变

上一轮的「逐桶枚举」是假的——我仍建了全局 `pairs` 列表和全局 `seen`。

真正的做法：**一对三角形的字典序最小共现桶 = 两 AABB 逐轴下界取 max**。这是 O(1) 判定，不需要任何全局表。同一对天然只会在自己的最小共现桶里被处理一次。

| 口径 | 耗时 | 峰值增量 | 真穿模 |
|---|---|---|---|
| 全局 pairs + seen | 63.4s | 676MB | 259 |
| 无表（本版） | 46.2s | **179MB** | **259**（一致）|

#### 候选四分账：364 万对里只有 5.8% 真做了精判

| 项 | 数量 | 占比 |
|---|---|---|
| 同桶候选总对 | 3 642 399 | 100% |
| 邻接剔除（共享顶点） | 430 372 | 11.8% |
| AABB 不交剔除 | 2 999 371 | 82.3% |
| **真精判** | **212 656** | **5.8%** |
| 未处理 | 0 | — |

所以「364 万对」不能单独拿来吓人，也不能单独拿来证明扫得全——必须看精判数。反过来，`candidate_pairs_total` 现在是一个可复核的四分账，加起来必须等于总数。

#### cap 的语义错位（第三次「声明和实现不符」）

`MAX_CANDIDATES` 原来作用在「候选对列表长度」上（364 万），40 万会触发截断。改成作用在「真精判数」上（21 万）之后，**cap 永不触发**——于是 g1gate 默认路径从「秒级 + 采样」变成「46 秒 + 完整」。

两个数字都对，但参数名没说清它管哪个。这属于同一类毛病：**名字承诺的语义和代码执行的语义不一致**。

现在 `MAX_CANDIDATES = 4_000_000`，明确是「同桶候选总对预算」；面对的是 364 万，所以 90k 件走全量。真正的时间闸门另设 `SELF_INTERSECT_MAX_TRI = 120_000`（面数）。

#### 超预算时不报数字

之前超预算是「报 22 处 + 标注不完整」。实测同件全量是 259 处，差 9.6 倍，换枚举顺序还会变 27。

**报一个采样值比报「未判」更误导**——读者只会记住 22。所以现在超预算直接：

```
! SELF_INTERSECT  未判：同桶候选 3642399 对超预算（预算 10000）
   -> 全量复判：python3 tools/geometry/self_intersect.py <path> --max-candidates=0
```

`PASS_WITH_LIMITS` 保证它可见，但不给任何穿模数字。

#### 去重逻辑完全没有测试保护

这是本轮最值钱的发现。

关掉「最小共现桶」去重（`if iz != ...` → `if False:`）后，**24 个测试全绿**。

原因：所有既有用例的三角形对都只共现 1 个桶，去重与否结果相同。真实件上同一对最多可共现 600+ 桶——这在测试里从未出现。

补了 `test_cross_bucket_pair_counts_once`：20 个孤立小三角形把 cell 压到 ~2，再用两个**三轴都跨多桶**的大三角形，使同一对共现数千个桶。断言 `candidate_pairs_total == 1`。

第一版只让 A 在 z=0 平面（z 方向 1 个桶），关掉 z 轴去重仍然绿——**测试自己也没跨桶**，跟被测代码犯同一个错。改成两片三轴都跨桶后，x / y / z 三轴分别关掉去重，均变红。

#### 反证第二次撒谎（换了种形式）

做去重反证时，我用：

```bash
bash -c 'python3 tests/... | grep -c "^FAIL\|^ERROR"; exit $?'
```

`grep -c` 在**没有匹配**时返回 1。于是「测试全绿」被读成「测试失败」，反证报「√ 注入生效」——**又一次假反证**。

形式不同，根因相同：**用一个间接信号冒充直接事实**。第一次是「字符串替换没匹配」，这次是「退出码语义用反」。

现在这条规则要扩展：**反证里任何管道/包装都可能翻转语义，最终必须直接看被测进程的退出码或断言结果**。`tools/geometry/mutation.py` 的 `verify()` 只接受被测进程的 rc，不接受管道。

#### 边界

- 46s / 179MB 是 90k 面的实测边界；120k 面以上直接「未判」。
- 精判 0.22ms/对的 Python 循环是主要成本，向量化未做。
- 「分块可续 + 每块成功才算完整」仍未做：当前是一次跑完，中途失败则整体失败。
- 去重正确性只验了「一对多桶」，未验「一桶内多对 + 跨桶」的组合；现有四分账是其间接守卫。

提交：`afc21d2`。

### §三十一.35 证据完整性成了机制；line_len 不是深度

外部评审（2026-12-13）的核心判断：最重要的成果不是 259，而是「检测结果曾同时存在覆盖率错误、证据字段缺失、去重测试失效和反证机制误判」。据此补了四项。

#### 一、`validate_finding`：kind 与证据必须同源

规则：**`kind` 与它引用的证据必须由同一次精判产出**，不能一个来自分类分支、另一个靠事后补。

| 类型 | 必须有的证据 |
|---|---|
| `TRANSVERSE` / `EDGE_PIERCE` | `via`、`line_len`、`bary`、`depth` |
| `COPLANAR_OVERLAP` | `overlap_measure` 或 `bary` |
| `CONTACT` | `via` |
| `DEGENERATE_GEOMETRY` | `reason`，且**不许有** `face_b`（单面自身问题） |

`None` 与 `0` 严格分开：`line_len=0` 是「测了，长度 0（单点扎入）」，`None` 是「没测」。

**接进 `check_mesh` 自检且覆盖全量 hits**（不只是被 `max_report` 截断的前 200 条），产出 `evidence_defect_count` / `evidence_problems`。实测 90k 件 13 万余条证据（259 + 11 012 + 3 + 132 285）**缺陷 0**。

它第一次运行就抓出一个真缺口：共面重叠只有 `position`，没有重叠量——叠 1% 和叠 90% 在报告里长得一样。

补 `overlap_measure` = 2D 裁剪重叠面积 / 两者较小面积（`_clip2d_overlap_area`，Sutherland–Hodgman；1.0 = 小面被整片覆盖）。

#### 二、`depth` ≠ `line_len`（评审明确指出，我原先混用了）

`line_len` 是交线几何长度；`depth` 是**沿法向的最大穿透距离**。两片薄片斜插时交线可以很长而穿透很浅；细杆扎薄壳则交线极短、法向很深。

实现 `_penetration_depth`：取 A 的顶点到 B 所在平面的有符号距离，**要求顶点投影落在 B 三角形内部**且两侧都有顶点（真跨越），双向取大。

修的过程中又撞到一个判据误用：`_bary_min` 对子三角形面积取**绝对值**，所以它能回答「离边界多远」，不能回答「在不在里面」——外部点三块面积和大于总面积，最小值仍可能为正。改用 `_in_tri`（2D 有符号叉积，三点同号才在内）。验证：

| 构造 | 期望 | 实测 |
|---|---|---|
| 杆伸到另一侧 5 单位 | 5.0 | 5.0 |
| 浅杆 1 单位 | 1.0 | 1.0 |
| 同深度但三角形外 | 0.0 | 0.0 |
| 浅穿 0.9 | 0.9 | 0.9 |

**真实件上两者差 3–4 倍**：

| 分位 | line_len / 对角线 | 法向深度 / 对角线 |
|---|---|---|
| p50 | 2.45e-04 | **6.36e-05** |
| p90 | 1.15e-03 | **5.27e-04** |
| max | 6.83e-03 | **2.02e-03** |

绝对量：p50 = 0.0086 单位，max = **0.27 单位**（模型对角线 135.2）。

也就是说：259 处里最严重的一处，法向只扎进去 0.27 单位、约对角线的 0.2%。**之前报的 0.92 单位是交线长度，高估了 3.4 倍。**

`g1gate` 现在报法向深度，并把交线长度注明「不是深度」。

#### 三、风险分级只加字段，不改判定

新增 `severity`：`SHALLOW_INTERSECTION` / `SIGNIFICANT_INTERSECTION` / `UNCLASSIFIED`（无深度时**不许猜**）。

阈值 `SHALLOW_DEPTH_REL = 1e-3`（0.1% 对角线）**明确标注为临时值**——评审建议不要用固定 1% 做通用标准，还要考虑局部面片尺度、可见性、是否处于形变区。所以它只挂在证据上，`status` 仍是二元。

前 200 条证据：194 浅 / 6 显著。全量 depth p90 = 5.27e-04 < 1e-3，即约九成是浅穿。

#### 四、桶坐标 ↔ AABB 相交：差分对照

评审要求验证「桶坐标取整规则与 AABB 相交规则完全一致」，覆盖桶边界、仅边界接触、负坐标、极小跨桶、浮点近整数。

做法不是手写 5 个用例，而是**独立实现对照**：`_brute_same_bucket` 用 O(n²) 直接算「两 AABB 区间之交是否非空」，与生产的「逐轴 max 下界」是完全不同的路径。两者候选数必须逐对相等。

覆盖 5 种边界构造 + 4 组随机几何（[-10,10]、含负坐标），全部一致。

反证：`np.floor` → `np.trunc`（负坐标会错）→ 测试红；`max` → `min`（共现下界）→ 5 个测试红。

#### 又一个「反证里塞了管道」

做上面两个反证时，我在命令里写了 `python3 tests/... | tail -2; exit $?`，`$?` 取到的是 `tail` 的退出码 0。于是「测试红了」被读成「没红」。

这是第三次同源事故，形式各异：
1. 字符串替换没匹配（第一次）
2. `grep -c` 无匹配返回 1（第二次）
3. 管道吃掉退出码（第三次）

**统一规则**：反证命令里不允许出现管道/`tail`/`grep` 包装，只允许 `cmd >/dev/null 2>&1; exit $?`。要看清失败原因就单独跑一次，不要塞进反证的那一条命令里。

#### 边界

- `SHALLOW_DEPTH_REL` 是临时阈值，未做资产侧分级。
- `overlap_measure` 的分母取较小面积；两片同大小时比值语义偏大，尚未区分。
- `severity` 未参与 `status`，也未进入台账统计。
- 差分测试只验了「候选枚举不重不漏」，未验「精判后命中不重不漏」。

提交：`4e444a4`。

### §三十一.36 对着「产品化批评」做的三件事（含一条数据反驳）

外部有一份对仓库的产品/工程评价（2026-12-13），要点：目录失控、不是开箱即用的工具、TA 黑话挡住目标用户。数字我实测核对过，基本准确。这轮做了三件，其中一件是数据反驳。

#### 一、`g1gate` 加「鼠标该点哪」

`detail` 回答「发生了什么」（给复核者看数字），`action` 回答「往哪个方向走」，新增的 `HOWTO` 回答「在 Blender 里按哪个键」。

只在**阻断项**展开——提醒项可以先不管，阻断项用户必须做点什么，最容易卡住。当前阻断项只有三个：`SELF_INTERSECT` / `WELD_STUCK` / `TRI_BUDGET`。

`detail` 不为此变模糊：那会毁掉复核性。分层，不是降级。

顺手修了一个会让人白找半小时的问题：evidence 的 `face_a` 是**三角化后 0-based**，Blender 界面从 1 开始。HOWTO 里明写「设成 face_a + 1」。

**门禁**：`tests/test_g1gate_howto.py` 用 AST 扫源码，把所有判为 BLOCKED 的 code 和 HOWTO 的键对齐。新增阻断项不写步骤，立刻红。另有「每步必须是动作」与「HOWTO 里不许有已改名的死条目」。

#### 二、`--quick`：快，但绝不用快出来的假数字

90k 件全量自交约 57s。绑骨前跑一次可以接受，批量筛 200 件不行。

`--quick` 把候选预算压到 40 万，**结果报「未判」而不是给采样值**。测试钉住：`--quick` 的输出里不许出现「真穿模」。

#### 三、性能：profiler 说瓶颈不在相交算法

| 热点 | tottime |
|---|---|
| `check_mesh` 主循环（364 万次 Python 层） | 7.6s |
| `frozenset.isdisjoint`（364 万次邻接检查） | 5.6s |
| `np.cross` 的 `normalize_axis_tuple` + `moveaxis` | 7.7s |
| `_seg_tri_hit`（cumtime） | 18.6s |

试了一刀「AABB 检查提到邻接检查前面」——**数值完全一致，因为共享顶点的对 AABB 必然相交，一次调用都没省**。回滚。

顺带得到一个方法论教训：回滚后重测仍是 57s 而非最初的 46s，说明**是环境负载变了**，不是改动。跨时间对比性能数字不可靠，必须同批次。

#### 四、目录：用数据反驳「一堆垃圾」

`infrastructure/ci/dir_hygiene.py` 把「失控」变成可复核读数，不动任何文件。

第一次跑出「311 个根脚本无引用」——全是误报。原因：本仓 blender_script 不靠 import，全在 `rigcheck_tools.py` 台账里以 `{"file": "add_toe_bones.py"}` 注册。

补上「带引号引用」后变成 0 个，又太宽——裸文本（多半是注释）也把文件救活了。

三档拆开后：

| 判定 | 数量 |
|---|---|
| 有 import 或带引号引用 | **553** |
| 只在裸文本里出现 | 0 |
| 完全无引用 | 0 |

根目录 553 个平铺脚本，**每一个都被显式引用**（import 或台账字符串）。没有死文件堆。

所以「目录失控」的真实性质是：**全部在用，只是没有分层**，不是「边写边扔垃圾」。这改变了改进策略——不能靠「归档死文件」解决，只能搬迁 + 改引用，而 553 个引用点就是改引用的成本下限。

**结论**：目录问题不值得现在动。动它的成本（553 个引用点）远大于收益（可读性），除非先有自动化重构工具。这份评价在这点上是「症状判断对、成因判断错」。

命名分裂实测：`part/`(15 py) vs `parts/`(11 py)，`probe/`(2) vs `probes/`(28)，`shot/`(14) vs `shots/`(0)。三个都是真的并存，但两侧都活着——不是「一个该删」，是「历史上各长了一半」。

#### 边界

- `HOWTO` 只覆盖三个阻断项；提醒项仍是技术语。
- `--quick` 的 40 万是拍的，没有「多少对能保证不漏」的依据。
- `dir_hygiene` 的「带引号引用」包含测试里读源码的路径，也算存活；这个判定是宽松的。
- 未做：目录搬迁、`rigcheck.py` 单入口封装、bpy 缺失时的降级说明。

提交：`f1fe9aa`。

### 三十一.37　截断不是抽样，是切一刀——以及据此推翻自己的 `--quick`

上一节把 `--quick` 的 40 万标成「拍的，没有依据」。这节把它量出来，结果是**这个设计本身错了**，不是数字没调好。

#### 预算-召回曲线

同一件（`src_h31.obj`，90,213 tri，同桶候选 3 642 399），只改 `max_candidates`：

| cap | 召回 | 已测 | 耗时 |
|---|---|---|---|
| 100 000 | 0 / 259 | 6 210 | 4s |
| 200 000 | 0 / 259 | 10 822 | 5s |
| 400 000 | 20 / 259（7.7%） | 23 275 | 8s |
| 800 000 | 40 / 259（15.4%） | 40 282 | 12s |
| 1 600 000 | 90 / 259（34.7%） | 80 571 | 22s |
| 全量 | 259 / 259 | 212 656 | 46–57s |

cap=100 万级以下几乎什么都拿不到。但**光看召回率只能得出「采样不足」，那会把定性搞错**。真正的问题在空间分布。

#### 漏掉的是半个模型，不是零散样本

全量 259 处穿模的 y 坐标：`min 46.2 / p25 74.6 / p50 74.7 / p75 74.9 / max 90.5`——p25、p50、p75 三点几乎重合在 74.6~74.9，意味着**绝大多数穿模挤在 y≈74.7 这一薄层**（一对叠合的板），另有少数散在 46.2 与 90.5。

再看 cap=400 万级以下拿到的那 20 处：`y 75.1~90.5`。

**74.7 那一整层，一处都没碰到。** 不是「每处漏 90%」，是「这一整片完全没查」。

原因在枚举方式：截断用

```python
if cap is not None and total_cand > cap:
    continue        # 只数不判
```

而 `total_cand` 是**按桶遍历顺序**累加的。桶的顺序由三角形出现顺序决定，于是「预算用尽」等价于「走到模型某一处就停手」——**从中间切一刀**，后半段的所有对连候选统计都进不了精判。

这个定性比「低估 9.6 倍」准确得多，也严重得多：抽样意味着「到处都看了，但不确定」；切一刀意味着「只查了模型一部分，然后说这部分没问题」。用户读到的「20 处」会理解成「这个模型基本干净」，实际是「另半个模型没查」。

#### 所以在 `g1gate` 里把 `--quick` 改成跳过

原设计是「压预算 → 8s 出结果、明确写未判」。测完发现：那 8 秒查的是模型的一个切片，而且报告里除了「未判」不会暴露这件事。

改为不做：

```python
if globals().get("_QUICK"):
    _row(checks, "SELF_INTERSECT", "PASS_WITH_LIMITS",
         "未判：--quick 模式跳过自交",
         "去掉 --quick 重跑。截断式快扫只覆盖模型一部分，本工具不提供")
    return
```

代价：`--quick` 从 57s 降到 4.8s（不再跑自交），但结论是「没查」，不是「查了一半」。**省下的 8 秒换来的原本是一个会让人误判的数，这笔交易从来就不划算。**

同时全量路径的超预算分支也改了口径：不只说「超预算」，还要说「截断按桶顺序进行，等于只查了模型的一部分（不是抽样），这个数字不能当结论」。

#### 用一个两团夹具把这件钉住

`test_truncation_cuts_one_side_not_samples`：在 x=-3 与 x=3 各造 6 对「竖板穿水平板」，全量 64 处（x 跨 -2.5~3.5）。cap 压到 20 时：

```
cap=20  trans= 2  unprocessed=298  x 范围 -2.5~-2.5
```

**只有 x=-2.5，另一端一处都没有。** 断言就写这个：截断时所有命中的 x 必须 `< 0`。如果哪天枚举顺序变了、另一端开始出现命中，这条测试会红——因为那时「截断=切一刀」的前提不成立，`--quick` 的取舍得重新算。

三次反证（都用 `mutation.verify`，只认 rc）：

| 注入 | 改坏什么 | 结果 |
|---|---|---|
| `if cap is not None and total_cand > cap:` → `if False:` | cap 完全失效 | 红 |
| `unprocessed = total_cand - tested - ... ` → `unprocessed = 0` | 掩盖截断 | 红 |
| `buckets.items()` → `list(buckets.items())[::-1]` | 桶顺序反转（x>0 先处理） | 红 |

第三条最有价值：它证明测试真的钉住了「切哪一刀」的方向，而不只是钉住「有截断」这个事实。

### 三十一.38　`prebind` 的名字在骗人——以及裸跑该给什么

外部批评说「装上跑不了」。实测已不成立：`pip install -e _rigcheck` 能装出 `rigcheck`，README 的 30 秒流程（`fixtures/demo/demo_bad_rig.glb`）真能跑出 FAIL 与三条下一步。真正卡人的是下一步：`rigcheck --help` 列 **100+ 子命令**，没有一句「我该点哪个」。

所以 `run.py` 裸跑（不带任何子命令）不再报 `required: cmd`，改打分流。写这段时撞到一个自己的错：

- 初版写「已经绑好骨的（.blend / .glb） → prebind」。
- 查 `cmd_prebind` 的 docstring：「**绑前闸门（只读骨架）**：臂下垂角 + 手骨→腿骨距」。它吃 `.blend/.glb`，但查的是**骨架本身**合不合格，不是已绑好的皮。

三个命令的真实分工：

| 命令 | 输入 | 查什么 |
|---|---|---|
| `g1gate` | `.obj` / 生成件 `.glb` | 还没绑的白模：水密、分件、UV、穿模、三角预算 |
| `prebind` | `.blend` / `.glb` | 有骨架、还没绑皮：骨架摆位（臂下垂角、手骨到腿骨距离） |
| `quickcheck` | `.glb` / `.vrm` | 已绑好皮、要进引擎：权重、面数、骨骼数、目标平台档位 |

分流写成「按文件 + 到哪一步」，因为**文件是用户攥在手里的东西，阶段是黑话**。

`tests/test_entry_guide.py` 4 例。最值钱的一条不是措辞，是**引导里的命令必须真存在**——用 `build_parser()` 拿顶层 choices 集合，与正文里 `rigcheck <cmd>` 的抽取结果求差；差集非空即红。写了不存在的命令，用户敲下去得到 `invalid choice`，从此连引导也不信，比没有引导更糟。反证注入 `prebindXYZ` 即红。

另两例钉住：裸跑不许出现 `required: cmd`；`-h` 仍要给全表（引导是分流，不是替代）。

顺带清掉 `tools/gate/gate_mutation_probe.py` 自带的两处门禁红：时间戳解析失败从 `except Exception: pass` 改成精确捕获并显式落 `age = None`（门禁抓的是 `pass`，写注释没用）；夹具里故意写死的资产名加 `# name-ok:` 说明——那三处是**测规则本身**的样本，不是违规。

#### 边界

- `--quick` 现在是「跳过」，不是「快查」。批量筛 200 件时用户拿到的是 200 行「未判」，仍得逐件全量。真正的批量快筛需要另一套算法（空间均匀采样 + 可量化的漏检上界），没做。
- `TRI_BUDGET` 放到 12 万面，但自交预算 `4 000 000` 在 12 万面上多大不知道——**两个闸门没有联立校验**，存在「面数过了、自交却超预算」的区间。缺一件 12 万面的实测。
- `prebind` 名字本身有歧义（「绑前」听起来像绑骨前，实际吃 `.blend`）。改名会牵动引用，没动，只在引导里说清。
- 裸跑引导只覆盖三条命令；其余 100+ 仍未分类。

提交：`cad4e38`。

### 三十一.39　把「字段有值没信息」变成读数：EDGE_PIERCE 11 012 → 40

上一节说「字段有值但不承载信息」只能靠眼睛。这节把它变成可跑的读数，然后在第一个读数上就抓到本仓最大的一次数字虚高。

#### 普查方法

对同一件（90k 面、143 559 条证据）按 `type` 分组，逐字段算：`None` 率、唯一值数、p10/p50/p90/max。

第一次跑出来的表（只用前 200 条不够，必须 `max_report=10**9`）：

| 类型 | 条数 | 字段 | None | unique | 分布 |
|---|---|---|---|---|---|
| TRANSVERSE | 259 | `line_len` | 0 | 258 | p10 0.0054 / p50 0.033 / max 0.924 |
| TRANSVERSE | 259 | `depth` | 0 | 106 | p10 0 / p50 0.0086 / max 0.273 |
| **EDGE_PIERCE** | **11 012** | **`line_len`** | **0** | **39** | **p10 0 / p50 0 / p90 0 / max 0.221** |
| EDGE_PIERCE | 11 012 | `depth` | 0 | 84 | p10 0 / p50 0 / p90 0 / max 0.758 |
| CONTACT | 132 285 | `position` | 0 | 55 196 | — |

一眼就看见：**`EDGE_PIERCE` 的交线长度中位数是 0，90 分位也是 0**。而 `TRANSVERSE` 的 p50 是 0.033——同一个字段，一组有信息、一组没有。

#### 拆开看

| 情形 | 条数 | 占比 |
|---|---|---|
| `line_len==0` 且 `depth==0` | 10 909 | **99.1%** |
| `line_len==0` 而 `depth>0` | 65 | 0.6% |
| `depth==0` 而 `line_len>0` | 12 | 0.1% |
| 两者都 >0 | 26 | 0.2% |

真穿透是后三档合计 103 条。**前 10 909 条是「在一点相切」，却被记成了穿透。**

#### 根因两条，都跟上一轮同源

**一、`_crosses` 只证平面相交，不证交线有长度。**

```python
if _crosses(pa, pb) and _crosses(pb, pa):
    ll, seg = _farthest(touches)      # ← ll 可能为 0，但当年没判
    return ("TRANSVERSE" if max(bxa,bxb) > BARY_INSIDE else "EDGE_PIERCE"), ...
```

这个门槛在补 `line_len` 之前**立不起来**——那时 `line_len` 恒为 `None`，判据里没有可比的量。补了字段、没补门槛，于是字段有了值，判据仍然不看它。这跟 §31.35 是同一个模式：**证据字段产出了，但判据不用它做决策**。

**二、那些「相切」对，其实是没焊干净的重复顶点。**

从真实件里取一对（三角化后 face 3 / face 4）：

```
TA = [[4.883758, 90.336769, 7.919635], [5.239158, 90.173759, 8.524962], [4.709108, 90.266182, 7.998281]]
TB = [[4.883758, 90.336769, 7.919635], [5.230765, 89.967552, 7.657411], [5.296459, 90.622765, 7.644354]]
```

**第一个顶点完全相同。** 但邻接剔除去重是**按索引**做的：

```python
if not tset[a].isdisjoint(tset[b]):    # 共享顶点索引 → 跳过
```

重复顶点让「共享同一位置」变成「不相邻」，于是进了精判，判出「相切」。这 10 972 条的真实身份是**焊接缺陷的自接触**，不是自交缺陷。

顺带解释了 `hits` 分布：`{4: 10 879, 3: 91, 2: 2}`——hits=4 正好是「两条边 × 两个方向」各报一次同一顶点。

#### 改法与守恒

`touches` 分支交线长 `ll <= eps` 时判 `CONTACT`（`via="tangent"`）。90k 件：

| | TRANSVERSE | EDGE_PIERCE | COPLANAR | CONTACT | 合计 |
|---|---|---|---|---|---|
| 改前 | 259 | 11 012 | 3 | 132 285 | 143 559 |
| 改后 | 259 | **40** | 3 | 143 257 | 143 559 |

**合计守恒**：只搬分类，不吞证据。`TRANSVERSE` 一条没动——它另有 `bary > BARY_INSIDE` 门槛，这次不越界改它的口径。

`EDGE_PIERCE` 从 11 012 降到 40，**高估 275 倍**。

#### 护栏

只加改法不加护栏，下次还会有人把字段填上却不拿它做判据。所以 `validate_finding` 加一条：

> `EDGE_PIERCE` 且 `line_len == 0` 且 `depth == 0` ⇒ 证据缺陷。

只对 `EDGE_PIERCE` 报，因为它是唯一没有穿透量门槛的档。改后全量跑 `evidence_defect_count = 0`。

这里撞到一个旧测试：`test_validate_rejects_transverse_without_line_len` 里有一行

```python
good = dict(bad, line_len=0.0, depth=0.0)   # 0 是「测了，值 0」，不是缺失
self.assertEqual([], SI.validate_finding(good))
```

它为了证明「0 ≠ None」，随手把两个 0 一起写成合法，**没想过两个 0 同时出现意味着什么**。这条测试本身是「假设写松了」，但它当时的用意没错（区分缺失与零值）。处理办法不是改它，而是把新规则限定在 `EDGE_PIERCE`——`TRANSVERSE` 的 `0/0` 另有 `bary` 门槛兜着，不动。

#### 测试与反证

- `test_shared_vertex_with_duplicate_index_is_contact`：真实件切出来的那一对，必须判 `CONTACT`，不许 `EDGE_PIERCE`，更不许 `TRANSVERSE`。
- `test_validate_finding_rejects_zero_pierce`：零长零深必须报缺陷；`depth=0.3` 的「单点扎入」不许误报。

反证两条，均红：

| 注入 | 结果 |
|---|---|
| `if ll <= eps:` → `if False:` | 相切重新冒充穿透 → 红 |
| `if (t=="EDGE_PIERCE" and ...)` → `if False:` | 护栏失效 → 红 |

#### 边界

- `ll <= eps` 用的是 `eps_len`（90k 件约 1.4e-4，即 0.14mm 尺度）。**真穿透但交线短于这个量的，会被归到 CONTACT。** 极浅穿透的漏检上界 = `eps`，不是 0。
- 邻接剔除仍按索引。改成按位置哈希能一次消掉这 10 972 条在精判里的出现，但那是另一个改动（会影响所有按顶点判邻接的判据），没动。
- 普查只在 3 类字段上做了；`COPLANAR_OVERLAP` 的 `plane_dist` 全 0（共面本来就该是 0）是正常，但没设「该不该有分布」的判据，仍是人看。

提交：`4dd61db`。

### §31.40 实测：裙子逐帧穿深在本机跑不起来（单资产定制）

2026-12-13。为回答「本机到底能不能跑裙子尺」，把三条前提逐项验。

**前提是写死的。** `skirt/skirt_pen_fix_lib.py` 顶部：

| 写死的 | 值 | 依赖的是 |
|---|---|---|
| 对象名 | `tripo_part_7/4`（裙）、`tripo_part_1/2`（腿） | 鞍马小春私服的 Tripo 分件编号 |
| 骨名 | `SKIRT-*` 裙骨链、`L_Thigh/L_ThighTwist*` 腿骨 | 该件 refit rig 命名 |
| 坐标 | `z < 0.56`、`BAND_Z = 0.545` | 该件归一化高度 |

**本机资产（1175 个 `.blend`，全部 zstd 压缩，二进制 grep 无效，须用 zstandard 解压后再搜）**：

- 含 `tripo_part_1` 对象名：6 个。其中 `lian_peak_r3` / `lian_seam_r3_nb` / `lian_walkik` 是完整分件版（241 对象、`walk_cycle` 0–60 帧）；莲 v17/v19/v20 已合并成 `tripo_part_0`。
- 含 `SKIRT-` 字符串：107 个（莲 v19–v24 的 `DEF_Rig` 骨名、`barb_*` 系列）。
- 分件对象 + 裙骨链 + 60 帧动作三者同时满足：**0 个**。

**实测读数。** `lian_walkik.blend` 分件齐、动画在（`Lian_Rig` 上 `walk_cycle_v2`），跑 `_rigcheck/skirt/skirt_depth_frames.py -- lian_probe1`：60 帧无报错，输出 60 行 `DEP f 0.000 0`，json 全 0。

**全 0 不是「零穿深」，是「一个点都没量」。** 三层断点：

1. `CHAIN = [pb for pb in arm.pose.bones if pb.name.startswith("SKIRT-")]`：莲的三个 armature（`Armature` 42 骨 / `Lian_Rig` 501 骨 / `Metarig` 158 骨）里带 `SKIRT` 的 **0 个**，`best` 全 `None`；
2. `arm = next(o for o in bpy.data.objects if o.type == "ARMATURE")` 取到第一个 `Armature`（42 骨），真绑定是 `Lian_Rig`（501 骨）——**就算有裙骨也会抓错 rig**；
3. `CAND` 要求 `b and z < 0.56 and w > 0.05`，结果 `CAND = [0, 0]`，而 `GRP` 本身有 1866 / 3577 个元素。

把 `CAND` 换成全索引绕过前两条，仍在 `hip_plane` 炸：`leg_segments()` 找 `L_Thigh` 等五个骨名，莲是 Rigify 的 `ORG-thigh.L` / `thigh_tweak.L.001`，`segs` 为空。

**结论**：`skirt/` 不是裙子通用尺，是「鞍马小春私服 + Tripo refit」这一件的一次性工具。它输出的 0 是「未判」，与 §31.39 的 `EDGE_PIERCE` 同源——**有值，但值的含义被掏空**。表里 `6.73mm / 19 点 / 91.5 / 3.40×` 只能来自资产机那件，本机不可能复现；任何「接进流水线」的动作（待办 #10 穿零门接线）都必须先把这种情形拦成未判，否则流水线会拿 60 行 `0.000` 当绿灯。

**改动**：新增 `skirt/skirt_guard.py:measure_guard(chain_names, cand_counts)`（纯判定，返回 `(ok, reason)`）；`_rigcheck/skirt/skirt_depth_frames.py` 跑帧前调用，失败打印 `NO_MEASURE reason=... arm=... n_bones=...` 并 `exit 2`、不写 json；`tests/test_skirt_guard.py` 4 例（无链 / 链有但候选 0 / 候选列表空 / 正常）。反证：撤掉 `if not chain_names` 分支后 `measure_guard([], [1])` 返回 `(True, '')`，测试变红。

实测 `lian_walkik` 现在直接报 `NO_MEASURE reason=no_skirt_chain arm=Armature n_bones=42 n_skirts=2`，无 json。

**没做的**：没改 `arm` 选取为「骨数最多」、没把 `z < 0.56` 改成相对分位、没做骨名映射表——三项都会动到 `skirt/` 下 90+ 个共用 `skirt_pen_fix_lib` 的脚本，得单独立项。

提交：`5e2cc42`。

### §31.41 skirt 跨资产改造的三条前置约束（立项用，本次未动 lib）

跨资产改造如果只写启发式，会换一批资产又抓偏。逐条核对现有数据源：

**约束 1：arm 不能只靠「骨数最多」。** 现状 `next(o for o in bpy.data.objects if o.type == "ARMATURE")` 在莲上抓成 42 骨的 `Armature`（真绑定 `Lian_Rig` 501 骨）。改 `max(n_bones)` 能修这一例，但带面部/头发辅助骨或带 Metarig 的资产照样抓偏。要落的是：清单显式 `rig_name` 为权威 → 无指定再启发式 → 启发式命中必须在输出里打标，不静默。

**约束 2：骨名映射放边界层。** 不在 90 个脚本里散 `L_Thigh / ORG-thigh.L` 兼容分支。入口把 Rigify / VRM / Tripo 三套规范映射成语义角色（`thigh_L` / `pelvis` / `skirt_chain`）再喂 lib；关键角色映射为空 → `skirt_guard` 报 `NO_MEASURE`。

**约束 3：z 阈值相对化。** `BAND_Z = 0.545`、`z < 0.56` 不是随手常数：`莲-常服-绑定基线v17.manifest.json` 的 `pipeline.weight_version` 写着「躯干位置连续场（分离双ramp 0.550-0.670 / 0.675-0.795）」，0.545 就是那件资产权重场的分界。它只在身高 ≈1.0 时成立（同文件 `mesh.height_m: 0.9995`、`z_range: [-0.0, 0.9995]`）。改成 `z_min + k*(z_max-z_min)` 或 `k*height_m`，k 从清单读。

**数据源缺口（三条共同卡点）**：`<tag>.manifest.json` 现有 `mesh.bones: 83`（个数）、`glb_structure.joints: 83`（个数）、`vrm.human_bones`（19 个 VRM 角色**名字符串**，如 `leftUpperLeg`）。**没有 rig 名字段，也没有 角色→骨名 映射**。所以约束 1、2 不能只改 skirt 脚本，必须由 pipeline 侧增字段（建议 `roles: {thigh_L: "ORG-thigh.L", ...}`、`rig_name: "Lian_Rig"`）。在此之前，边界层只能靠前缀启发式——正是要避免的东西。

**约束 4（#10 原网格对照）**：`6.73mm / 19 点 / 91.5 / 3.40×` 来自资产机「鞍马小春私服 + Tripo refit」，本机 1175 个 blend 里三前提交集为 0。补跑必须在**同一件**上做：原网格、无前置改动、对比有无锥化，才能判定 3.64 是锥化带来的还是加密拖坏的。

### §31.42 第二处假绿灯：`skirt_zero_cross` 全 SKIP 仍报 PASSED（已修 rc=4）

并发会话已把 #10 落到 `_rigcheck/skirt/skirt_zero_cross.py`（三指标 + `--status shadow|gate` + `1b7a9e9` 的 UNDERDSAMPLED/rc=3）。核它时发现同一个病：

```python
overall = "PASSED"
for name in [...]:
    if ob is None:
        print("ZERO|…|SKIP|no such object: %s"); continue
```

对象名对不上就 SKIP + continue，`overall` 停在初值 → `RESULT|PASSED` → gate rc=0。实测莲-常服 v20（只有 `tripo_part_0`）：默认 `--objs tripo_part_7,tripo_part_4` → `SKIP×2` + `RESULT|PASSED|status=gate` + **rc=0**。

改法（11 增 1 删）：加 `tested` 计数；`tested == 0` 时 `overall = "NO_MEASURE"`；RESULT 行带 `tested=`；gate 模式加 `rc = 4`。退出码表补成 `0 通过 / 1 FAILED / 2 --expect 不符 / 3 UNDERSAMPLED / 4 NO_MEASURE`。

实测：默认 objs → `NO_MEASURE|tested=0|status=gate`、rc=4；`--objs tripo_part_0` → `PASSED|tested=1`、rc=0（不误伤，48273 面 / 82413 面两件都验过）。

`tests/test_skirt_zero_cross_nomeasure.py` 2 例（unittest，blender 缺失或 v20 不在时 skip），20s 通过；反证：撤 `if tested == 0` 分支 → `AssertionError: 0 != 4`。

**并发提示**：本轮执行期间 HEAD 被另一会话从 `5e2cc42` 推到 `1b7a9e9`，我的两个夹具文件被其 commit 一并收走；`_rigcheck/skirt/skirt_zero_cross.py` 的 diff 已确认只含本改动。

提交：`5d00484`。

### §31.43 更正 §31.40：本机**有**裙子资产，缺口是名字不是资产

§31.40 写「分件对象 + 裙骨链 + 60 帧动作三者交集 0」。**这个结论是错的**，错在三处方法：

1. 用**字符串**命中代替**对象**存在。`tripo_part_1` 命中 6 个，但 v19/v20 里那是顶点组残留，不是对象；`SKIRT-` 命中 107 个，但字符串可能是骨、也可能是顶点组。
2. `SKIRT-` 命中 107 个，只看了 `head -8`（barb 5 个 + 莲 v19–24），**剩下 99 个没看**就下了“交集 0”的判断。
3. 只扫了 `AI-3d-model-library` 下的 `.blend`，没按仓核查：`rigcheck-assets`（`.gitignore` 写着 `*.blend`，资产是 `.obj` 生成源，4 角色多套服装）、`rigcheck-binding`（4 个 blend，`Metarig` 67 骨 / `Rig` 410 骨，**0 根 SKIRT 骨**）、`bind-studio`（2 个，`DEF_Rig` 79 骨，0 根裙骨）。

**实际存在**：`.work/tripo_h35_miko_2026-12-08/` 下 101 个 blend 含 `SKIRT-`。`card1_chain_skirt.blend`：

- `RIG-geo` 52 骨，其中 **`SKIRT-ROOT` + 24 根 `SKIRT-i-j`**
- 对象是语义化分件：`cloth_long`(15591v) / `cloth_top`(10724v)、`leg_L`(1291v) / `leg_R`(534v)、`arm_*` / `hand_*` / `head` / `foot_*`
- 腿骨 `DEF-thigh.L` / `DEF-shin.L` / `DEF-thigh.R` / `DEF-shin.R`
- 无 action（求解期姿态由脚本驱动，`skirt_pen_fix_lib` 里 `if False: arm.animation_data_clear()` 就是那个约定）

**默认跑**：`NO_MEASURE reason=no_candidate_verts arm=RIG-geo n_bones=52 n_skirts=0`，rc=2——对象名不是 `tripo_part_7/4`，`SKIRT_OBJS` 为空。

**换真名后能测**（`name_override.apply` 重建 GRP/CAND）：`cloth_long` 有 15590 顶点带裙骨权重、`cloth_top` 为 **0**（它是上衣不是裙），CAND `[15587, 0]`。

| 姿态 | max | >1mm 点数 |
|---|---|---|
| REST | **4.47mm** | **12** |
| 左大腿抬 45° | **19.47mm** | **114** |

几何算法本身可用，**唯一缺口是入口三处名字写死**。

**改动**：新增 `_rigcheck/skirt/skirt_name_override.py`（按显式名字重建 `SKIRT_OBJS/LEG_OBJS/LEGNAMES/GRP/CAND`，不改 lib 内部；原 `name_override.py`，已补族前缀）；`_rigcheck/skirt/skirt_depth_frames.py` 接 `--objs/--legs/--legbones` 并加 `THRESH=`。实测 miko：传真名 rc=0 / 60 帧 `DEP 4.473 12` / 出 json；不传 rc=2 / `NO_MEASURE`。`_rigcheck/tests/test_skirt_depth_frames_override.py` 2 例（13.6s）。

**对 §31.41 的修正**：约束 2 有了第一个落点——`name_override` 证明「显式名字 → 候选集重建」可跑；但语义角色表（`thigh_L → DEF-thigh.L`、`skirt_chain → SKIRT-*`、`skirt_mesh → cloth_long`）仍是手工传参，没进清单。

**仍未闭环**：#10 原网格对照（有无锥化）要同一件跑三组；本轮只验了 REST 与单侧 45°，没跑逐帧回归曲线。

提交：`5eed538`。

### §31.44 姿态驱动逐帧曲线：miko 三版同口径对照，两版同源

miko 的三件 `card1_chain_skirt` / `card1_chain_v2_skirt` / `card1_chain_mb_skirt` 拓扑完全一致（11 对象、同顶点数、`RIG-geo` 52 骨、25 根 SKIRT）。没有 action，改用 `skirt/skirt_pose_frames.py` 由脚本驱动左大腿 `DEF-thigh.L` 按 `(1:0°, 12:0°, 34:45°, 52:45°, 60:0°)` 摆动，逐帧算穿深。

| 版本 | 峰值 | 峰值帧 | 曲线 json md5 |
|---|---|---|---|
| `card1_chain_skirt` | 23.52mm | f26 | `3a3c7e0a1357` |
| `card1_chain_v2_skirt` | 23.52mm | f26 | `3a3c7e0a1357` |
| `card1_chain_mb_skirt` | 23.52mm | f26 | `a171f15fb118` |

**`_skirt` 与 `_v2_skirt` 是同源数据**：`cloth_long` 顶点坐标哈希 `04a51edaf1b4`、顶点权重哈希 `8e5fcbfee539`、`leg_L` 哈希 `64d873ff2488` 三者全同，曲线 json 也逐位相同。两个文件名代表的两版**在 cloth_long 上根本没产生不同的解**。

这比“读数逐位相同”的证据更硬（直接比顶点坐标和权重，不比汇总读数），给表里「历史否决复核」的疑问（加密 / A2 / 平滑三项几何量逐位相同）补了同型证据：很可能也是没产生不同解，而不是“强修复吸收到同一解”。

**口径提醒**：23.52mm 是 miko 件、左大腿单侧 45°、`THRESH=1.0mm` 下的读数；与表里鞍马小春的 6.73mm / 19 点不同资产不同口径，**不可横比**。

**并发教训**：并发会话的批量改名把 `name_override` 替换成 `skirt_name_override` 时，`skirt/skirt_depth_frames.py` 里已经带 `skirt_` 的引用被二次替换成 `skirt_skirt_name_override`（模块不存在）——`tests/test_skirt_depth_frames_override.py` 会因此变红。这类批量补前缀要先做幂等判断，已在 `0a55dbb` 修正。

提交：`e0a3929`。
