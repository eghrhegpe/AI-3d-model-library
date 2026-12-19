# 143 · 纯逻辑脚本分发测试（独立 worktree 分支 · 空格+中文路径 · 无二进制 clone，2026-11-30）

> 一句话：纯逻辑脚本分发测试（worktree + `python -I` 复现 GBK 恶劣环境），修 6 类可分发性缺陷
> 服役：证据
> 来源：worktree 实跑矩阵
> 状态：11-30

> **哈希失效注（2026-12-02 实测）**：本文引用的工具仓提交 `301b427` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-11-30 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

> 起因：用户要求「纯逻辑类能开分支仓库测试吗，也借此测试一下脚本的可分发性，别到时候公开了还得栽倒在路径问题上」。
> **结论先行：纯逻辑脚本已通过「空格+中文路径 / 无二进制 / 独立 checkout」三关；本轮累计修掉 6 类可分发性缺陷（路径 4 + 证据 1 + 编码 1），公开前不再依赖本机盘符、CWD 或 `PYTHONUTF8`。**

## 预检三行（AGENTS「试验前预检」）

1. **工具的前提假设**：脚本默认「在资产库根运行、`_rigcheck/` 与主仓库同盘、`PYTHONUTF8` 已设、`.blend/.glb/.obj` 二进制在盘、`.work/` 存在」。公开 clone 上这五条都可能不成立。
2. **我们的资产差在哪**：本仓库白名单只收 `*.md` + `asset.json`（`.gitignore`），二进制一律不进 git；`.work/` 被 gitignore；开发机设了 `PYTHONUTF8=1` / `PYTHONIOENCODING=utf-8`。→ 公开用户拿不到二进制与 `.work`，且默认编码多为 GBK。
   ~~开发机设了 `PYTHONUTF8=1` / `PYTHONIOENCODING=utf-8`~~ **此前提已失效，见文末「更正」**：本机两变量实测皆未设，
   `sys.stdout.encoding=gbk` —— 编码坑在**本机管道下就能复现**，不必等换机器。结论方向不变（修法照旧），但「被本机掩盖」这句是错的。
3. **预期产物与验收口径**：在带空格+中文的独立目录用 `git worktree` 拉一份工具仓 + `git archive` 出主仓库，跑纯 Python 侧矩阵（`critique/toollint/table/test_regression` + B 层 peek 脚本）。**只要不崩、不开错文件、不依赖盘符即算通过**；`table` 里「二进制派生事实」允许 stale（如实记录，不当失败）。

## 环境与方法

- 主仓库 HEAD `2324a1d`（`AI-3d-model-library`）/ 工具仓 `301b427`（`_rigcheck`，独立 `rigcheck-tools` 仓）。
- 独立测试根：`D:/GameDev/分布测试 资产库`（**路径含空格 + 中文**）。
  - 主仓库侧：`git archive HEAD | tar -x`（只含 md + asset.json，天然模拟公开 clone）。
  - 工具仓侧：`git worktree add .../_rigcheck dist-path-test`（独立分支，不污染 master）。
- 跑法：从**外来 CWD**（`/d/GameDev`）以**绝对路径**调用；纯脚本再额外用 `python -I`——
  `-I`（隔离模式）会**清掉 sys.path[0] 且忽略 `PYTHONUTF8/PYTHONIOENCODING`**，等价于「没设 UTF-8 的干净机器 + 管道重定向」这一最恶劣场景。

## 发现与修复（按类）

| # | 缺陷 | 触发场景 | 修法 | 落地 |
|---|---|---|---|---|
| 1 | `manifest._norm` 用 `os.path.normcase` 比大小写、又把结果拿去 `relpath` → Windows 上 `README.md` 被写成 `readme.md`，Linux 侧解不开 | 归一 asset.json 交付路径 | 比较仍用 `normcase`，输出改用**原始大小写**的 `_REPO_PATH` 求 relpath | `tools/asset/manifest.py` `_norm`；回归 `test_manifest_norm_relative_forward_slash` |
| 2 | 存量 `asset.json` 锁死绝对路径（换机器即失效） | 挪目录 / 换渲染机 | `normalize/normalize_asset_paths.py` 绝对→仓库相对（正斜杠）；`files = dict(...)` 保留 `blend_mb/glb_mb` | `normalize/normalize_asset_paths.py` |
| 3 | `blender_path` 只认 Windows 固定盘符 / 固定根 | 公开 clone 在 macOS/Linux 或非默认安装 | 加 `shutil.which("blender"/"blender.exe")` + `_OTHER`（mac/linux/snap 常见路径）+ `RIGCHECK_BLENDER`/`BLENDER_EXE` 环境变量 | `infrastructure/registry/blender_path.py` `try_find()`；回归 `test_blender_path_env_override` |
| 4 | 四个脚本硬编码 `D:/GameDev/...` 默认值 | 换机器即 `FileNotFound` | 改由 `__file__` 推仓库根，或读环境变量（`ARP_ADDON_DIR`/`KOHARU_DIR`），缺失时给用法而非崩 | `joints/joints_symcheck.py`/`tools/viewer/inspect_koharu.py`/`workflows/binding/arp_trial.py`/`workflows/binding/arp_headless_patch.py` |
| 5 | 锐评台账证据指向 `.gitignore` 里的 `upstream/`、`.work/` 脚本 → 公开 clone 缺证据，`critique` 直接红 | `python run.py critique .` | 清洗台账证据到可发布的读数/文档路径；加回归 `test_ledger_evidence_is_shippable`（`git check-ignore` 命中即判红） | `reports/critique/ledger.json` + `tests/test_regression.py` |
| 6 | **stdout 编码**：`glb_uv_peek/e1_gate/part_peek/e1_synthetic_test/run.py` print 的 `✓/✅/❌/→` 不在 GBK 字符集，GBK 控制台 + 管道重定向时抛 `UnicodeEncodeError: 'gbk' codec can't encode character '\u2713'` | `python -I glb/glb_uv_peek.py x.glb \| tail`（原文写「本机被 `PYTHONUTF8=1` 掩盖，换机器才现形」——**实测本机根本没设**，管道重定向当场现形，见文末「更正」；`-I` 只是又叠了「摘掉 sys.path[0]」这一层） | 新增 `rigcheck_util.ensure_utf8_stdio()`（`stdout/stderr` 切 UTF-8、`errors="replace"`、幂等、对 StringIO/已分离流空操作）；`run.py` 在 `main()` 首行调用（进程内 `docgen`/`flowcheck` 一并覆盖），4 个独立 peek 脚本各调一次；**2026-11-30 晚推广到 26 个直跑件**（见下） | `rigcheck_util.py` + `run.py` + 4 脚本 → 26 脚本 |

## 测试结果矩阵（空格+中文独立根，外来 CWD）

| 检查 | 结果 | 说明 |
|---|---|---|
| `run.py critique .` | ✅ 0 个问题 | 证据全可发布（修复 #5 生效） |
| `run.py toollint .` | ✅ 104 脚本 / 未挂 0 / 旁路 0 | 索引覆盖 + Blender 路径旁路都干净 |
| `tests/test_regression.py -q` | ✅ 17 tests OK | 含 4 条分发回归（#1/#3/#5 + 路径） |
| `glb/glb_uv_peek.py`（`-I`） | ✅ 判读 PASS | **修复 #6 前直接 crash**（GBK 编 `✓` 失败） |
| `part/part_peek.py`（`-I`） | ✅ RC0 | 修复前 `-I` 下 `ModuleNotFoundError: rigcheck_util`（`-I` 去掉了 sys.path[0]）→ 已显式 `sys.path.insert` 兜底 |
| `obj_peek/uv_peek/glb_anim_peek/rigfit/glb_gate`（`-I`） | ✅ 均 RC0 | 文件路径含空格+中文、外来 CWD 全部正常读写 |
| `run.py table --check .` | ⚠️ 7 stale | 全是**二进制派生事实**（见下），非路径错误 |
| `run.py docslint .` | ⚠️ 31 问题 | 说明.md 目录表列的是 gitignore 的 `.blend/.glb`，公开 clone 天然缺文件 |
| `run.py toollint .`（docs-work-refs） | ⚠️ 36 条告警 | 文档引用的 `.work/*.py` 在公开 clone 不存在；已按 R7-F22 设计为「只告警」 |

## 已知限制（公开 clone 必然，**不是路径 bug**）

- **`table` 的 7 个 stale**：4× `说明.md` 的 `tri` 三角面数、1× `docs/003` 的动作段数、2× 资产清点行数——全是从盘上 GLB/OBJ 现算的机器事实，无二进制 clone 算不出，和文档写死的值自然不等。要全绿必须带二进制的工作树（`doctor` 日常跑的就是工作树）。
- **`docslint` / `toollint` 的 `.work`/二进制引用**：`说明.md` 目录表与文档正文引用的 `.blend/.glb`、`.work/*.py` 全在 `.gitignore`，公开 clone 必然缺失 → 这两项在纯 md clone 上恒红/恒告警。这是「仓库只收 md+asset.json」的**结构性代价**，不是脚本路径解析错误。
- **剩余非纯逻辑脚本**：~~`flowcheck`（经 `run.py` 进程内调用已被 `ensure_utf8_stdio` 覆盖）、`gen3d_fetch`/`intake_watch`（开发端网络/下载工具）单独运行若在 GBK 管道下仍可能踩同样的编码坑——公开前若要单跑请设 `PYTHONUTF8=1`，或按需补同样的兜底。~~
  **已收口（2026-11-30 晚，见文末「更正」）**：`gen3d_fetch`/`intake_watch` 及全部同类直跑件共 26 个脚本已各补一行兜底，
  并由 `toollint` 规则 6 守门（缺兜底判红），不再要求「先设 `PYTHONUTF8=1`」。

## 更正（2026-11-30 晚，锐评 `146` R13-F12 复核时发现）

**被更正的原文**：预检第 2 行「开发机设了 `PYTHONUTF8=1` / `PYTHONIOENCODING=utf-8`」+ 修复表 #6 触发场景「本机被 `PYTHONUTF8=1` 掩盖，换机器/被 `-I` 隔离/CI 重定向即现形」。

**实测（同一台开发机，2026-11-30 08:13）**：

```powershell
python -c "import os,sys,locale; print(os.environ.get('PYTHONUTF8'), os.environ.get('PYTHONIOENCODING'), sys.stdout.encoding, locale.getpreferredencoding(False))"
# → None None gbk cp936        # sys.stdout.encoding 在管道下实测 gbk，非 utf-8
cmd.exe /c set | findstr /i python   # → 只有 PATH 里含 python，两个环境变量都不存在
```

`~/.bashrc` / `~/.bash_profile` / `~/.profile` 里也无 `PYTHONUTF8` / `PYTHONIOENCODING` 导出。

**所以**：
1. **这条坑不是「换机器才现形」，本机即可复现**：`python -c "print('check ✓')" | cat` 当场抛
   `UnicodeEncodeError: 'gbk' codec can't encode character '\u2713'`。当时用 `python -I` 造恶劣场景，
   其实普通管道就够——**多此一举的不是 `-I`，是以为本机被掩盖**。
2. **修复表 #6 的修法与验收结论都不变**：`ensure_utf8_stdio()` 该加、加了有效，`-I` 那层（摘 `sys.path[0]`）也真踩到过；
   被推翻的只有「本机环境提供了掩盖」这一句前提。
3. **推广落地**：本轮按「有 `__main__` 且打印非 GBK 符号」批量清点，**26 个直跑脚本**补上同一守卫
   （`toollint.py` 里 `check_stdio_guard` 规则 6 从此守住增量：漏一件 `doctor` 判红），全仓 33 件带兜底。
   守卫必须写成三行——只 `from rigcheck_util import …` 在 `python -I` 下 `ModuleNotFoundError`（`-I` 隐含 `-P`，
   把脚本目录一并摘掉），先锚 `sys.path` 再 import。
4. **`import bpy` 的豁免判据**：不能用全文 `'import bpy'` 子串——`workflows/binding/arp_headless_patch.py`（把 `import bpy as _bpy` 写进注入用的**字符串**）
   和 `tools/asset/intake_watch.py`（把 `--python-expr "import bpy;…"` 写进**命令模板串**）都不是 Blender 进程内脚本，却会被全文匹配误豁免；
   `toollint` 用行首正则 `^\s*(import .*\bbpy\b|from mathutils)`，这两件因此被规则 6 抓到并补了守卫。
   真·Blender 侧（`glb/glb_probe.py:24`、`defect/defect_export.py:31` 的行首 `import bpy`）才走豁免。

## 结论

- **纯逻辑脚本已通过可分发性验收**：不依赖盘符、CWD、`PYTHONUTF8`；空格+中文路径无障碍；无二进制 clone 不崩（`table` 的 stale 如实暴露「缺二进制」，而非开错路径）。
- 建议公开前在根 `README.md` 声明：「本仓只收 `*.md` + `asset.json`，公开 clone 无二进制与 `.work`，`doctor` 的 `table`/`docslint`/`toollint` 部分项会红属**预期**」——避免用户把结构性缺失误判为脚本坏了。
- 模型签名：`magpie/codearts/deepseek-v4.1-flash-1017`
