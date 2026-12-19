# 219 — reports 账/料分治：什么证据配进 git（2026-12-02）

> 摘要：账/料总则：唯一存放处进库、可重跑 dump 出库；跟踪集 262.9→9.0MB，例外点名 R5-F1
> 服役：证据
> 来源：本机实跑
> 状态：—

> **哈希失效注（2026-12-03 实测）**：本文引用的工具仓提交 `a89564e` / `f320f40` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-12-03 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

触发：图生 3D 批量后跟踪集膨胀到 **551 份 / 262.9MB**（pack 29MB 全靠 JSON ~10:1 压缩顶着），
用户质疑「没见过往仓库塞东西的项目」并要求挪走 reports。方向选择时先拍了「整个挪出仓库」，
评估耦合面（REPORTS 常量散在 9 个脚本 + docs 105 处 `_rigcheck/reports/…` 引用 + 217 刚收口的
仓内相对路径口径）后缩窄为本方案：**不动物理位置，动入库判据**。

## 一、总则（以后新读数照这条判，不再逐轮打洞）

> **这份文件是不是「唯一存放处」？是 → 账，进库；能用仓内脚本 + 交付件重跑出来 → 料，不进库、本地保留。**

> **⚠ 2026-12-02 补正（R36 实测）**：本总则写的是「本地保留」，但**执行时连文件一起删了**——
> 实测 42 条 docs 里写死的 `reports/*.json` 指针（28 篇文档）在本机 `_rigcheck/reports/` 下
> **完全不存在**，既不在库也不在盘。所以「料」的正确处置是两条**都别留死链**：
> ① 文档要么改指**活着的**等价读数；② 要么在指针处**正文自陈**「已出库/已转述」
> （`docslint` 第 ⑤ 条机读拦截，措辞表见 `_rigcheck/infrastructure/docs/docs_lint.py` 的 `RE_SELF_DECLARED`）。
> **别靠机器侧名单静默豁免**——读者按图索骥扑空，就是「结论失去可复核性」。
> 本篇 §二 说「本地文件一个没删」指的是**那次 git rm --cached 的分家动作**，
> 与后续 `218` 磁盘清理（真删）是两件事，别混读。

> **✅ 2026-12-02 收官（R37）**：上面那 42 条**已逐条销完**——
> 改指活着的等价读数 1 条（`docs/201` → `reports/ch_congyu_deform.json`，12-05 复查该文件**已出库**，
> 201 当天改为在指针处自陈；12-02 时它确在盘），
> 其余在指针处正文自陈「已出库/已转述」并附复核命令。
> 机器侧冻结名单（`docs_lint.DEAD_EVIDENCE_BASELINE`）**已清空并退休**，
> 闸门改常驻体检：`python _rigcheck
un.py dead-evidence .`，
> **未销账 >0 即退出码 1**；此后新增死链接一律出红，不再有兜底名单。
> 顺带补了一个盲区：闸门原先只认带 `reports/` 前缀的指针，
> 同一行清单里没重复写目录的**兄弟裸名**（如 `b.json`）原先完全看不见——
> 实测 5 处，现已纳入同一判据。

历史上的 PNG 轮（`941a53a`）、贴图外置轮、anim_video 轮本质都是同一条判据的碎片——
缺的只是把判据写在一处。按此分族：

| 族 | 实测 | 判定 | 依据 |
|---|---|---|---|
| `reports/part/**/*_three.json` | 49 份 / 141.8MB | 料，出库 | 顶点级 3D 诊断 dump，`tools/part/obj_three.py` 重跑即得 |
| `reports/defect/**/*.json` | 18 份 / 108.4MB | 料，出库 | defect_export 全量点云；docs 引的是小账数字 |
| `reports/*_deform.json`（根级） | 31 份 / 2.5MB | 料，出库 | bone_dump 同族；**小件同判**——按族不按体积，别开特例 |
| `critique/` 台账 | 1 份 / 0.3MB | 账，保留 | AGENTS 钦定锐评结论唯一存放处 |
| 门面 ×2 + `koharu_chirality_4view/front_posY.png` | 3 份 / 0.9MB | 账（点名例外） | R5-F1：公开 clone 必须拿得到的证据图，走 `!` 白名单 |
| 其余 ≤200KB 小读数（status/gate/对拍/契约/uv 等） | 452 份 / 9.0MB | 账，保留 | docs 引用锚点 + table/doctor 的比对基，diff 有历史价值 |

## 二、落地与验证（工具仓 `f320f40`）

- `.gitignore` 三条族规则 + `git rm -r --cached`（**本地文件一个没删**，viewer/对拍照常用）；
- 跟踪集：262.9MB → **9.0MB / 452 份**；`toollint/readout-abs-path 0`、`reports-root-frozen 新增0/缺项0` 复查绿；
- 出库时口径修正一处：上轮曾报「跟踪仅 10MB」——那是 **`core.quotepath` 八进制转义让 `stat` 全失败**的假账
  （中文路径 `M`/`D` 列表同理要 `-c core.quotepath=off`），本文数字全部走 NUL 分隔 + 显式 UTF-8 读取。

## 三、代价（说破不装）

**公开 clone 的证据链从「账+料」缩为「账」**：换机/他人 clone 后，形变页红线、3D 诊断层、deform 逐帧数
要重跑探针才有（`deliver`/`defect` 链本就一键）。文档结论不受影响——数字回填在 `asset.json` 冻结读数、
小账与 docs 正文里，`doctor/table` 机制继续保证「文档写的 = 机器算的」。
「必须公开可得」的个别证据按 R5-F1 先例**点名进白名单**（可数、带理由），不再按后缀整族放行。

## 四、历史本体账（12-02 同日补）：gc 才是答案，重写挂起

`.git` 侧实测：工具仓 `.git` 205MB 的病根**不是 pack 而是 172MB loose**——auto gc 按 loose 个数
（阈值 ~7000）触发、不看字节，大 JSON 提交唤不醒它。`git gc`（非重写维护，两周保护期内 dangling 保留）后
**205→71MB**。历史 raw 746MB 中三族料占 94.6%（three 61.5/defect 32.0/deform 1.1），
filter-repo 砍料仅再省 ~61MB，代价=全仓 60 个唯一哈希引用作废（`215` §三 剧本重走）+ force-push/换远端
+ 并行会话同刻对齐（现另有 3 个未推提交属并行 WIP）。**决定：不重写**；触发条件=工具仓公开共享或换机克隆实测疼痛。
主仓 .git 8MB，无账。

## 五、再切一刀：账也搬出工具仓（同日，用户「别人克隆一看几百行资产，离谱」）

体积合规不等于身份合规——`rigcheck-tools` 的 tip 里 452 份「常陆茉子-校服3_parts.json」是身份错位。
解法取**最小 diff**：`reports/` 原地升格为嵌套独立账仓（与 `_rigcheck` 嵌在主仓同一手法）：

- 工具仓 `git rm -r --cached reports` + ignore `reports/`（工具仓分家提交；12-02 历史重写后该纯 index 提交被裁不可解析，效果以现 tip 与 `.gitignore` 为验，见 §六，tip 归纯代码，144 脚本零数据目录）；
- `reports/.git` init + 自带 .gitignore（本文件 §一 的料族/位图规则随行，例外白名单点名）→ **491 份 / 9.2MB**
  首提交（账仓 `522ba2b`）；>200KB 仅 6 件，全部是点名例外图/小账/测试夹具（synthetic/bigblob.obj）；
- 路径、viewer URL、docs 105 处引用、217 相对口径**零改动**（分家只动 git 归属，不动物理位置）；
- 顺手修规则 14 一处粗粒（点文件豁免，账仓自带 .gitignore 不算散件，工具仓 `f320f40`）。

**远端已落（同日，用户点名执行）**：`github.com/eghrhegpe/rigcheck-data`（PUBLIC，跟随 rigcheck-tools/AI-3d-model-library 两库家族口径），首提交已推。
并行会话改道信号：在工具仓 `git add reports/...` 会被 ignore 静默跳过（status 空），数据提交须进 `reports/` 里做。

## 六、历史重写执行记录（同日稍后，用户「来吧」点名翻案）

§四当时判「不重写」的前提是 tip 已净——**分家把定位改成「纯代码库」后该前提塌了**：
clone 仍拖 71MB pack（94.6% 料族多代快照），观感账只结了一半。经批准执行：

- 保险先行：全 refs `git bundle` 备份 68MB → `D:/GameDev/sandbox/tools_history_pre219rewrite.bundle`；
  窗口核实 = 工作区 clean + 与 origin 零分歧（并行会话已推完）。
- `git filter-repo --invert-paths` 剥 `reports/ · legacy/ · papers/ · defect_viewer/vendor|refs`：
  **pack 71,832KB → 1,251KB（57×）**，1.24s；tip 树不变（reports 早在 index 外），工作文件零扰动。
- force-push origin/master（重写后历史换代，旧哈希在 GitHub GC 前仍可达——「移除」= 正常路径不再可达，非销毁）；
  账仓、主仓历史未动（无账可删）。
- 哈希引用对账（bundle 新旧双解析）：**13 个新死引用** = 11 个 subject 映射改号（如 `941a53a`/`f320f40`/`a89564e`）
  + 2 个真裁死（纯 reports/index 提交 `52174c8`、`c0addae`）按 215 §三剧本**加注不删**，
  涉及 9 份文档 16 处 + 3 处注记。11-30 先例的 53 个既有死账不在本轮范围（早已按规矩处置）。

**教训**：「重写值不值」不是常数——同一笔哈希成本，在「tip 够用」时不值，在「仓库定位换了」时必值。
判据变了要重算，别把上一轮的结沦当永久结论。

压缩后续（同日 02:51 后的二次翻案）：用户误 rebase 实际产出与远端 tip **树全等**，
经确认改为采纳——19→16 笔（`f320f40` 吸收 paths 收尾等 9 连、`a89564e` selfint 选版），force-push 完成；
§六 改号的 `eb02d79/bfb40e6/aafe55a/5c79021/a830dae` 实为未 gc 的孤儿对象假活，已重锚到在链提交。
账仓 `522ba2b` 在自己库里解析，不受影响。

## 相关

`218-reports_root_freeze_and_dedup_speedup_2026-12-02.md`（根级冻结 + dedup 提速——出库后语料小账侧
仍 261MB 盘上原文，dedup 提速不因本方案而免）、`194`（冻结指纹=为什么 dump 可弃）、`149`（R5-F1 证据图例外）。
