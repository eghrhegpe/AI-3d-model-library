# 218 — reports 根级冻结 + dedup 引用扫描提速 + 规则 13 双漏检（2026-12-02）

> 摘要：根级 328 件冻结进规则 14；引用扫描组合正则提速；规则 13 双漏检证伪
> 服役：证据
> 来源：本机实跑
> 状态：—

> **哈希失效注（2026-12-03 实测）**：本文引用的工具仓提交 `f320f40` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-12-03 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

图生 3D 批量跑通后（混元 图生低模 V3.0 线，私服/居家服/校服 v1–v4 一次 40+ 份 `_three.json`），
「脚本区整树扫描」的成本与布局问题集中显形。本轮收三件事：a) `run.py dedup` 190s 的根修；
b) `reports/` 根级散件冻结闸；c) 路径口径的两个漏检。触发对话见 12-02 会话（性能轮⑤）。

## 一、dedup 的 190s 全在引用扫描（性能账补进 `1002`）

cProfile 全量剖析 `file_dedup.scan`：200.7s 里 **198.6s 是 `collect_refs` 的 `re.Pattern.search`**
（762 文本 × 50 目标 = 38,100 次全文独立扫，语料 ≈261MB，主体就是 defect/part 读数 JSON）；
全量 sha256 只花 0.5s，docdup 层 0.8s。哈希、文档层都不是病——**逐目标 N 遍扫**才是。

修法（工具仓）：`collect_refs` 改**一条按长度降序的组合正则单遍 finditer** + 每文件每目标只记首现
+ `'"img"' in text` 提到文件级判一次。A/B 双跑（老实现 `git show HEAD:` exec 成模块、同一时刻同语料）：

- 耗时：老 **228.0s** → 新 **12.8s（17.7×）**；
- 等价性：50 个目标逐条深比，**集合与追加顺序全等**；首轮原型曾多出一条命中，根因是老法 `search`
  每文件只记一次、`finditer` 会把同文件多次出现全记——「首现去重」补齐后消除。

落地后 `run.py dedup` 全程实测：改前 188–198s → 改后 **15.8–16.9s**（热两遍，≈12×）。
余量构成：walk+同 size 组 sha（≈2s）+ docdup 层（≈0.8s）+ status 层与解释器启动。
读数对拍（vs HEAD 版 `dedup_files.json`）：24 组的 sha 集合与定级不变，5 组内容差异全部归因
并行会话的盘上真实变化（3 组＝生成源移进 和服/校服 子目录；2 组＝`docs/216` 新增引用）——
这本身构成对扫描等价性的第三种印证。

## 二、reports 根级冻结（规则 14）

先纠一条上一轮的错判：`reports/<资产>_parts/` **不是布局违规**，是 S1 分色渲染的既定约定——
[viewer/viewer_serve.py:1208] 写、[infrastructure/registry/status_scan.py:289-306] 严格按 `<adir>_parts/` 读并登记封面；
`part/` 与 `defect/` 也都已按资产分目录。真正的欠账只有一个：**根级平铺散件 328 个**
（11-27~12-01 各轮一次性 survey/trial/调试件，autorig_*、_vN_deform.json、零散 PNG…），
`214`/`216` 两轮清的是体积，没堵「继续新增」的口子——AGENTS 旧规只覆盖了 defect/animdefect。

落地（工具仓）：
- `infrastructure/ci/reports_root_baseline.py`：328 个根级文件名的冻结名单（本轮生成）；
- `toollint` 规则 14：根级出现名单外文件 → **硬红**；名单缺项（散件归档了）→ 提示随行，基线随删随更；
- AGENTS「目录约定」加一条：新读数只进 `defect/<资产>/ · part/<资产>/ · <资产>_parts/`，
  跨资产一次性件进 `legacy/`，**根级只减不增**。

存量 328 个不迁移（每条都可能是活引用，`216` 已实证「零引用≠可删」两轮），冻结即止损。

## 三、规则 13 的两个漏检（路径口径尾巴）

`52174c8`（259 份/519 处迁移；该提交在 12-02 工具仓历史重写后不可解析——纯 reports 提交被裁，内容即盘上读数与账仓首提交，见 `219` §六）+ `f320f40`（writer repo_rel）之后盘上仍有 1 处仓内绝对路径：
`reports/gate.json` 的 `"root": "D:\\GameDev\\assets-3d-model"`。查下来是两个叠加的漏检，都在
[toollint.py] `check_readout_abs_paths`：

1. **双反斜杠归一不全**：JSON 源里 `D:\\GameDev` 经 `replace("\\","/")` 变 `D://GameDev`（双斜杠），
   而判据前缀是单斜杠 `d:/gamedev/assets-3d-model/` → 转义形态的仓内绝对路径**全体静默漏检**。
   补 `while "//" in txt: txt = txt.replace("//","/")` 压叠。
2. **仓根整值不带尾斜杠**：判据以「/ 结尾的前缀」匹配，`"root"` 存的就是仓根本身（无尾段）→ 永不命中。
   补「引号包裹的仓根整值」判据。

修后规则 13 先红 1 份（即 gate.json），重跑 `run.py gate .` 后 root 落 `"."`，归零。
验证序列：`toollint/readout-abs-path：0`（且这 0 是补口后的真 0——补口前它也是 0，属假绿）。
对照上述迁移提交的语义保留账：`reports/pmx_survey.json` 197 处指向 `D:\GameDev\【模之屋】泳装-夏装pxm模型合集`
（仓外 PMX 调查件）、3 处 `D:\GameDev\sandbox`——与提交声明「仓外 206 处按语义留绝对」吻合，不动。

**教训**（进 `149` 同族）：闸门报 0 有两种——干净与失明。新加判据时先拿已知脏样本验红，
再验绿（本轮 gate.json 就是那只探针鼠）。

## 四、方法学与遗留

- A/B 基线一律 `git show HEAD:` exec 成新模块（AGENTS 性能纪律），`__file__` 要手工注入——
  否则模块顶层 `sys.path.insert(0, dirname(abspath(__file__)))` 当场 NameError（本轮实测踩一次）。
- 遗留一（待拍板，未动）：1MB 级 `_three.json` 是否继续随工具仓 git 走（现跟踪 261 份 json 是语料主体）。
- 遗留二（并行会话欠账，非本轮引入，doctor 红项）：`cdp_harness`/`selfint_peek` 未挂 016；stdio 兜底缺 9 处。
