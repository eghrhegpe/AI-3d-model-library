# 220 · 工具仓代码设计审计（2026-12-02）

> 一句话：**工具仓代码设计审计**：146 件 / 34.3k 行、142 件平铺无包、118 件自带 `sys.path.insert`、1,043 处 `print` / **0 处 `logging`**、共享报告写入器 0 个——件与件之间靠 stdout 文案认识；自检层 7,776 行 = 22.7%（镜像闸真拦住了手抄，接口层却没人管）。落地四条：删 `parse_bind` 文本回退（绑定判据单通道，空 `records` 也拦；回归场景 `crash_bind_norec` 实测旧路照样落 `bind="-"` + `PASS_WITH_LIMITS`）、`run.py selftest` 给 9 件 / 2,749 行测试一条执行入口（cwd 固定主仓根，6/9→9/9，四条红项全是测试自身的病）、`toollint` 规则 15 `blender-dep` 锁 `TOOLS.runner` 与 `import bpy` 对拍、台账证据判据改按**仓库归属三分**（账 484 / 账仓 30 / 料 37，整条只剩料才红）；附带发现：`.gitignore:52` 整目录 `reports/` 把上面所有 `!reports/...` 例外覆盖失效（R5-F1 门面图当场变死条款）
> 服役：现役
> 来源：HEAD `a89564e` 静态测量 + `run.py selftest` 9/9 + `toollint/blender-dep：分叉 0 / 未声明 58 / 共 66`
> 状态：12-02 建

> **哈希失效注（2026-12-03 实测）**：本文引用的工具仓提交 `a89564e` / `f320f40` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-12-03 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

> 本轮主问题只有一个：**`_rigcheck` 的代码「接口」水位在哪**——不是证据留得多不多，
> 是 146 个 Python 件彼此靠什么认识。答：靠 stdout 文案。本轮收四条（R31-F1~F4）+ 一条附带发现（R31-F10），
> 并记下证伪的两条我自己的错判。
>
> 数字口径：全部为**静态测量**（`git ls-files` + 锚定正则 + 实跑 `toollint`/`selftest`），
> 采集于 2026-12-02，工具仓 HEAD `a89564e`。**不含任何形变/数值类结论**（那类只认 `blender -b`）。
> 复算：文末「五、复算命令」。

## 一、水位（测了什么）

| 维度 | 数 | 读法 |
|---|---|---|
| Python 件 / 行 | 146 / ≈34,300 | 其中 **142 件平铺在仓根**，无包、无 `__init__.py` |
| 自带 `sys.path.insert` | 118 件（≥8 种写法） | 无包结构的直接代价：每件自己 bootstrap |
| 顶层 `import bpy` | 66 件 | 与 73 件纯 stdlib 脚本同命名空间；台账 15 件里 13 件声明宿主（`blender_*` 只有 8 件）→ **58 件的宿主靠读源码** |
| `def main(` | 104 个 | 其中 13 件裸摸 `sys.argv`（toollint 规则 4 只告警） |
| `print(` / `logging` | 1,043 / **0** | 且**共享报告写入器 0 个**：56 件各自拼路径 `json.dump` |
| 自检层（toollint/docgen/docs_lint/docdup/flowcheck/critique_log/manifest/status_scan/两个 viewer 契约校验） | 7,776 行 = **22.7%** | 花得多，也确实拦住了镜像手抄（下列四项现全绿） |
| `rigcheck_tools.TOOLS` | 台账 15 / 盘上 144 / 未收编 88 / 疑似重复 1 | 「run.py 命令表是唯一入口清单」的实际覆盖率 |
| 测试件 | 9 件 / 2,749 行 / **执行入口 0 个** | 无 CI、无 pytest、无 `requirements.txt`；全仓只在注释里提到它们 |

**已经守住的单源（别只报坏消息）**：
`toollint/blender-path` 旁路 0——`run.py:310`、`ref_overlay.py:41`、`viewer_serve.py:98` 三处同名
`find_blender()` 全是委托 `blender_path` 的 shim，不是分叉；`uv-mirror` 12 值、`flag-spec-mirror` 5 类、
`uv-code-tables` 18 码、`readout-abs-path` 0 份、`unbound-name` 0、`reports-root-frozen` 新增 0——全绿。

**另一处「看着像缺陷」但不是**：`defect` 读数按资产分目录（`reports/defect/<资产>/` 8 个目录齐）；
根级平铺的 256 份 `_gate/_deform/_anim` 是探针报告，不在该规则范围。数据面也不是负担：
账/料出库（`219`、`f320f40`）后跟踪集 9.0 MB。

## 二、本轮落地（四条 + 一条附带发现）

**R31-F1 绑定判据收成单通道**（已落地）
`run.py` 曾有**两份同构判据**：`parse_bind_records`（吃 `check_bind --out` 的 JSON，主路径）与
`parse_bind(text)`（正则吃 `check_bind.py:89` 那行 `verts=… weighted=` 排版）。探针改文案只会让
回退那份静默漂移，不会让它报错。现删 `parse_bind`，`deliver` 第 2 步无 `records` 即
**rc=2、不固化**（并把该步的 rc 护栏并进公共 `_crash`）。

- 空 `records` 一起拦：零网格时「没有一条不合格」不等于「全部合格」。
- 回归：`test_deliver_rc.py` 新增 `crash_bind_norec` 场景，**旧逻辑照样落一份
  `bind="-"` + `status=PASS_WITH_LIMITS` 的 asset.json**（实测复现），新逻辑 rc=2 不落件。
- 收回上一轮的错判：**R8-F2 的 JSON 通道早就落地了**（`run.py:554` 主路径 + `check_bind.py:105` 落盘），
  残留只是那条回退；我原话「欠了 20 轮没落地」不成立。

**R31-F2 测试有了执行入口**（已落地）
新增 `run.py selftest [--only 子串]`：**cwd 固定主仓根**，一次跑全 9 件并汇总（约 23s）。
`run.py doctor --tests` 把它串进去；默认不串——doctor 的「秒级」口径不能让 26s 的套件冒充。

接入后基线 6/9 → **9/9**，四条红项归因如下（**没有一条是判据本身错**）：

| 件 | 红因 | 处置 |
|---|---|---|
| `test_stage_strategies` | 路径按 `_rigcheck/…` 相对 cwd，在工具仓里跑出 `_rigcheck/_rigcheck/reports/status.json` | cwd 由 selftest 固定，件不改 |
| `test_variant_scan` | `--root` 默认 `.`，同因（报「只命中 0/12 件」） | 同上 |
| `test_ledger_metrics:1171` | 断言写死 `age_days == 0` 配 fixture 日期 `2026-12-01`——**写它那天是今天，隔天就红**（同文件上一行却是 `date.today() - date(...)` 的算法，两种风格并存） | 改成与上一行同式 |
| `test_regression` | 台账证据闸，见 R31-F4 / R31-F10 | 判据改归属三分 + 补账指针 |

**R31-F3 宿主声明可见**（已落地）
`toollint` 加规则 15 `blender-dep`——把 `TOOLS.runner` 与「文件是否 import bpy」对拍。
分叉即硬红（说 python 却碰 bpy = 进程内 import 当场炸；说 blender 却不碰 = 白起一次 Blender）；
`runner=None` 不判宿主，未收编的 58 件只报数不判红。现值：**分叉 0 / 未声明 58 / 盘上 66**。
顺带发现台账头部自己就在撒谎：规则 14（`docs/218` 根级冻结）落地时**没更新计数行**，
头部还写「十三条规则」——本轮补成十五条并点名 14 的出处。

**R31-F4 台账证据判据改到「归属 + finding 粒度」**（已落地）
`test_ledger_evidence_is_shippable` 原按**单条路径**判红（被 ignore 命中即红）且逐条 `self.fail`
——只喊第一条，修一条要再跑一轮，等于把闸门伪装成会自愈。现按仓库归属分三类判：

| 类 | 定义 | 实测（551 条引用） |
|---|---|---|
| 账 | 代码仓 / 主仓跟踪（docs、asset.json、代码 文件:行号） | **484** |
| 账仓 | 落在 `reports/` 且被那个独立仓跟踪（三仓分治，`219` §五） | **30** |
| 料 | 三仓都没有：可重跑的 defect/part dump，按设计不进任何库 | **37** |

判红只看**整条 finding 只剩料**（换机即无从复核），一次报全。修完暴露 3 条欠账，全部用
`critique_log.py --edit-finding` 补账指针（原证据保留）：`R26-F3`/`R27-F1` 补 `docs/703` §八/§九，
`R14-F18` 补 `docs/193` + `util.js` + `viewer_serve.py`。另把剥 `:行号` 的写法收进
`critique_log.evidence_path` 单源——此前 `check` 与 `add_finding` 各写一份，其中一份漏了反斜杠归一。

**R31-F10 一条 ignore 规则杀光了上面的例外**（已落地判据，死条款待清）
工具仓 `.gitignore:52` 新加的整目录 `reports/`（三仓分治）把 26–30 行所有 `!reports/...` 白名单
**全部覆盖失效**——gitignore 后条赢前条。R5-F1 点名保留的那张门面图
`koharu_chirality_4view/front_posY.png` 当场从「例外」退回「被忽略」，且已随工具仓 reports 分家（12-02 历史重写后该提交被裁，见 `219` §六）退出代码仓索引。
**写闸的人看不见自己写的例外死了**：本轮把判据改成不依赖 ignore（见 F4），白名单本身等账仓口径拍板再清。

## 三、遗留（挂进台账，别本轮硬收）

- **stdout 仍是人读通道**：`DIGEST`/`keep` 靠关键词过滤子进程输出（`run.py:331` 自称「过渡」）。
  判据不再依赖它，但摘要还依赖——真收口要给探针定结果 schema，工作量比本轮这几件大一个量级。
- **TOOLS 未收编 88 件**：收编要逐件判 runner/entry/digest，属批量改动；`toollint` 只报数。
- **`.gitignore` 死例外**：见 R31-F10，待账仓口径拍板后清理或改指账仓。
- **入口约定 13 件裸 `sys.argv`**、**stdio 兜底缺 10 件**、**索引未挂 1 件（`cdp_harness`）**、
  **白模 three.json 落后 4 组**：都是增量闸已就位、存量待收敛。
- **查看器**：`app.js` 4,035 行 vs 外提模块合计 681 行（12-01 那五批只搬走 14.4%），
  顶层 `let/var` 35 个——TDZ 与「同名顶层绑定」两条硬规矩就是为它写的。
- **文档层剩的是体量，不是断链**：AGENTS.md 44,257 字节 / 402 行每会话全量注入；
  docs 176 篇 / 21,385 行对 8 份 `asset.json`。`docs_lint` 覆盖面比我说的好——编号唯一、
  docs 互引 + **AGENTS.md 的 72 处短编号引用**、README 收录、分发表指向，本轮实测 0 问题 5 提醒。
- **我自己的两条错判（写下来，别只留对的）**：① 「`find_blender` 三处重复 = 单源失守」——
  三件全是委托 `blender_path` 的 shim，规则 2 旁路 0；② 「`docs_lint` 不查短引用断链」——它查，
  且把 AGENTS.md 算进扫描目标。两条都是**只看 grep 计数没读实现**造成的，同 AGENTS 硬规矩
  「子代理/审查报告里的 文件:行号 是写作时快照，动手前按符号名重定位」同一种病。

## 四、结论

这个仓的失衡不在「证据留得太多」，在**代码之间几乎没有契约**：治理层（文档/台账/镜像闸）
写得比接口层勤，所以规则靠 prose 记忆继续膨胀，而 146 个件互相靠文案认识。
本轮把最疼的一处（交付判据的双通道）拔掉，并让 2,749 行测试第一次真的被跑。
下一步性价比最高的是**探针结果 schema**——它同时收掉 `DIGEST`、56 件各写一份 JSON、
和「未收编 88 件」的登记成本。

## 五、复算命令

```powershell
git -C _rigcheck ls-files "*.py" | xargs wc -l | tail -1        # 件数/行数
python _rigcheck\run.py toollint                                 # 台账/未收编/宿主声明水位
python _rigcheck\run.py selftest                                 # 9 件测试 + 汇总
python _rigcheck\run.py critique .                               # 台账校验
```
