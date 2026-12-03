# 738 · 臃肿与判据有效性盘点（2026-12-03）

> 一句话：**臃肿与判据有效性盘点**：臃肿在「层」不在「件」——168 件 / 41,860 行里，未归类的试验/一次性/渲染尾 79 件占 29.8%，E 层存档 35 件永不退役，105 件脚本无任何入口调得到（台账只认 15 件）；判据是「严」不是「准」——**形变闸门对 8/8 资产全红（超线率 32%–76%）零区分力**，**同一份字节能拿到 PASS 与 FAIL 两个结论（冻结读数不记规则版本）**，预算闸门重复计数且退出码与文案矛盾；精简方案 A→E 五条，A（规则指纹）B（相对档）治「准不准」，C（收编+退役）D（GLB 契约）治「臃不臃」
> 服役：现役
> 来源：静态测量（`git ls-files` / AST 行数 / 锚定 grep）+ 实跑（`run.py doctor` 18.4s、`gate .`、`budget .`、`selftest` 20/20、`toollint .`、`docdup`、`docslint`）
> 状态：12-03 建

> 本轮主问题只有一个：**当前代码哪里臃肿，判据判得准不准则、有没有实用价值。**
> 分两问回答，证据全是本仓可复算的读数（不含任何形变数值类结论——那类只认 `blender -b`）。
> 与 `220`（代码设计审计）不重复：`220` 查的是**件与件的接口**，本轮查的是**层的重复**与**判据的判别力**。

## 一、体量基线（复算见文末）

| 层 | 件数 | 行数 | 占根级 py | 性质 |
|---|---|---|---|---|
| 编排层（run.py + 台账 + status + manifest + viewer_serve） | 6 | **6,196** | 14.8% | 现役，但要拆 |
| 治理/lint（toollint/docgen/docs_lint/critique/flowcheck 等 15 件） | 15 | **6,169** | **14.7%** | 全是体检自己的代码 |
| 秒检/peek（16 件） | 16 | 5,611 | 13.4% | 现役，多入口重复 |
| 闸门/探针（22 件） | 22 | 4,012 | 9.6% | 现役 |
| 工具层（rigcheck_util/riglib 等 10 件） | 10 | 2,756 | 6.6% | 现役 |
| **试验/一次性/渲染/查看器检查（未归类尾）** | **79** | **12,494** | **29.8%** | **主要臃肿源** |
| 根级 py 合计 | 168 | 41,860 | 100% | |

并行事实：
- **测试 20 件 / 4,620 行**（11.0%），`run.py selftest` 20/20 全绿（21s）——**这是全仓最健康的一块**。
- `docs/` 204 篇 / 25,846 行；`docs/016` 工具索引的 `auto:tool-count` 块写着「167 个脚本」，
  现算是 **168**（HEAD 根级 py）——**这条已被 `table --check` 抓住**（今日 `doctor` 的三项红之一），
  说明派生链在工作；**真正漏网的是 `toollint/index` 报的「未挂进 016 的工具 1 个」= `view_compare.py`**
  （既不在 `run.py`，也不在索引里 ⇒ **新脚本等于不存在**）。
- `_rigcheck/reports/` **575 MB / 1,308 件**（账仓 523 件已跟踪）；`legacy/` 1.2 GB。
- 查看器前端：`app.js` **4,148 行** vs 外提 `js/*.js` 合计 740 行——12-01 那五批只搬走 15%。

## 二、臃肿的四个具体病灶

### 病灶 1：入口只有一个，但台账承认 105 件没被收编（`run.py` 32 子命令 vs 盘上 168 件）

`run.py` 是唯一入口（AGENTS 明写），但它只驱动 **11 件**（`_script()` 表）+
模块 import 驱动 10 件。`rigcheck_tools.TOOLS` 台账 **15 件**，
`toollint/tools-registry` 报：**「台账 15 / 盘上 168 / 缺文件 0 / 坏 entry 0 / 未收编 105」**。

后果不是「多」，是**新脚本等于不存在**：
`view_compare.py`（367 行）已写完，**既不在 `run.py` 也不在 `016` 索引**，
`toollint/index` 当场报红 → `doctor` 今日 ❌（三项红：`docslint` / `table` / `toollint`）。
`016` 的维护规则自己写着「新工具没进本表会红」，但**红灯只报「没进表」，不报「这活没人调得到」**。

### 病灶 2：「GLB → 点云」有 **2 份**并行实现（`glbchunk` 收了底层，**没收上层**）

**先说已经守住的**（别只报坏消息）：容器解析与 accessor 读法**确实单源**——
`glbchunk.load` / `parse_strict` / `read_accessor` / `node_world_matrices` / `mesh_primitives_world`
是唯一实现；`glb_gate.parse_glb`（`glb_gate.py:75`）、`glb_uv_peek.load_glb`（`glb_uv_peek.py:37`）、
`glb_texture_peek.load_glb`（`glb_texture_peek.py:45`）都是**委托 shim**，
`obj_three` 明确复用 `part_peek.load_glb_mesh`（`obj_three.py:37`，注释写「别在这儿重写一套」）。

**但上层没收**：「取 POSITION → 拼世界矩阵 → 对齐多 mesh/多 primitive → 处理 sparse → 出 (nv, coords, faces)」
这段**逐字实现了两遍**：

| 实现 | 位置 | 走位 | 1-based 面索引 |
|---|---|---|---|
| `part_peek.load_glb_mesh` | `part_peek.py:58-105` | 自建 `mesh_node` 映射（`nd["mesh"]→ni`） | **是**（`+1`） |
| `obj_facing.load_glb_cloud` | `obj_facing.py:94-130` | 走 `glbchunk.mesh_primitives_world` | **否**（0-based） |

两者的 primitive 遍历路径**不同**（一个自建 node↔mesh 映射、一个走 glbchunk 的 `mesh_primitives_world`），
**sparse POSITION 跳过的注释都写着「glb_gate 同口径」**——但两条路各自实现了一遍这个口径。

**风险不是「多写了几行」**：是**两份实现可能对同一份 GLB 给出不同的点云**
（node↔mesh 映射 vs glbchunk 的遍历、0-based vs 1-based 面索引、numpy vs 纯 Python），
而 `part_peek` 的读数进 `reports/part/`、`obj_facing` 的进朝向判定——**两条判据链共用一个「GLB 几何」概念却各自实现**。
这正是 `220` §四点名「探针结果 schema」的前半段：**同一契约两份实现 = 判据可能两份口径**。

### 病灶 3：E 层「存档层」永不退役（35 件 / 5,878 行，声明了 46 个、死了 11 个）

`docs/016` 的 E 层写着「结论已落 docs，**本体留档不删**」。实测：E 层点名 46 个脚本，
**只有 35 个还在盘**，死掉的 11 个里 **10 个是文档编号被当脚本名解析出来的假条目**
（`100`/`103`/`120`/`122`/`136`/`149`/`200`/`601`/`717`/`722`），
真死的是 1 个脚本 `dbg_cdp_home`（已并入 `home_shot.py`，`016` 里明写「本体不再存在，留此条目作历史指针」）。
**这 11 条死条目还挂在 `016` 的「工具全景索引」里**——索引把文档号与脚本名混列。
留档策略没有退役判据，于是这 35 件（5,878 行 = 14%）**永久占位**：
`arp_trial` / `arp_graft` / `fix_weights` / `geodesic_bind` / `smart_metarig` / `redo_idlewalk` /
`tripo_finale` / `xfer_weights` …——**全部指向已被 AGENTS 死路表判死的方向**（ARP、整包换骨架、
改权重救丛雨）。它们留在仓根 = 留在「可能被误用」的层级。

对照：`legacy/` 1.2 GB 已被 `.gitignore` 排除，是**物理退役**；
E 层 35 件是**逻辑退役**（在盘、进索引、但结论已死）——**比物理退役更危险，因为它看着还活着**。

### 病灶 4：治理层 6,169 行 = 14.7%，体检的是「文档/代码风格」，交付判据反而最薄

- `toollint` **22 条规则标签**，其中 **19 处硬红条件**（`rc = 1`）——判据侧并不宽松；
  但其中**没有一条管「未收编」**：`tools-registry` 报「台账 15 / 盘上 168 / 未收编 105（疑似重复 1）」
  却**不判红**，是 22 条里少数只报数的。
  「未收编 105」因此只会涨、不会降——**这才是收编率上不去的机制原因，不是纪律问题**。
- `docs_lint` **18 处 `problems.append`**（编号唯一 / README 收录 / 四行头 / 引用不悬空 / 生成块外无手写行 …），
  全部挂在**一个 `main()` 里**（`docs_lint.py:806`）——**没有像 `toollint` 那样的规则注册表**，
  想加一条规则要改函数体而不是加一行登记。
- `docdup` / `docgen` / `critique_log` / `flowcheck` / `file_dedup` 又是一层。

**这些规则确实拦住了真东西**（`220` §一列的四项镜像闸全绿、`selftest` 从 6/9 修到 9/9），
不能一笔抹掉。但对照体检对象：**204 篇文档 / 8 份 asset.json / 12 资产**，
治理层 6,169 行 vs 交付闸门 4,012 行——**体检自己的代码比被体检的资产还多**。
`docs_lint` 今日唯一硬红是「`docs/1007` 未收录进 README」——**为一篇新文档的索引行红整个 doctor**。

## 三、判据判得准不准、有没有实用价值

### 判据 1：形变闸门 —— **严，但零区分力**（最严重的发现）

AGENTS 定的形变闸门：单骨 ±45° **超线姿态数 >0** 即不合格。

实测 8 件交付资产的 `deform_probe` 冻结读数：

| 资产 | 姿态数 | 超线姿态 | 超线率 | 最坏 mm | gate mm |
|---|---|---|---|---|---|
| 千恋万花-丛雨 | 438 | 268 | **61.2%** | 95.35 | 9.11 |
| 千恋万花-常陆茉子 | 438 | 260 | **59.4%** | 232.95 | 8.92 |
| 千恋万花-朝武芳乃 | 438 | 205 | **46.8%** | 79.67 | 9.01 |
| 千恋万花-鞍马小春 | 438 | 157 | **35.8%** | 141.60 | 10.51 |
| 千恋万花-马庭芦花 | 438 | 333 | **76.0%** | 207.61 | 8.95 |
| 战舰少女-独角兽 | 438 | 276 | **63.0%** | 107.18 | 9.00 |
| 永不枯萎的世界与终焉之花-莲 | 438 | 141 | **32.2%** | 268.47 | 9.00 |
| 碧蓝航线-独角兽 | 438 | 204 | **46.6%** | 64.19 | 9.00 |

**8/8 全红，0/8 通过。** 这不是「资产都坏」——`docs/001` §五实测「商用模型同口径单骨超线 22–49%」，
本项目 32–76% 落在同一带内，**是口径问题不是质量问题**。

判据在这种状态下只有两种用法：**当「全都红」的标签（区分力 = 0）**，
或**当相对排序尺（超线率 32% vs 76% 有信息量）**。
AGENTS 现在把它写成**硬闸门**（「超线姿态数 >0 必须写进 known_limits」），实际执行是
`manifest.py:798` → `probe_bad = failed_poses > 0` → 全体 `PASS_WITH_LIMITS`。
**8/8 资产同一状态 = 这条闸门没在筛任何东西。**

判据自相矛盾处：AGENTS 同时说「失败率不是质量分」（`docs/149`）又把它当不合格判词用。
**它既是尺子又是闸门，两套口径混在同一句里。**

### 判据 2：结构闸门 —— **冻结读数不记规则版本，同一份字节能有两套结论**

`千恋万花-鞍马小春` 的指针件 `绑定成品/koharu_sym_animated.glb`：

| 来源 | 结论 |
|---|---|
| `asset.json` 冻结读数（2026-11-29T17:42:24 固化） | `glb_gate.verdict = "PASS"`，`findings = []` |
| 今日 `run.py gate .` 重跑（同一份字节，`glb_sha` 完全一致 `0e2720c2…`） | **FAIL**：`EMPTY_CHAIN forearm 整族 0 权重`（+ WARN hand） |

**sha 一致 ⇒ 不是文件变了，是规则变了。** 追因：
`rig_families.py` 的 `CORE` 集合（`{"upperarm","forearm","thigh","calf"}`，
空族在 CORE 内判 FAIL）自 11-27 起就是这个集合；
但 `glb_gate.py` 在 11-29 → 12-03 期间改过 5 次（`160f1a9` / `70e69b8` / `9920d4a` / `2546dee` 等），
其中 `2546dee`（12-02）才引入 `GLB_GATE_REV = 1`。
**旧读数是旧规则产出的，但 asset.json 里没有任何字段记「这条结论是哪版规则判的」**
（`checks.glb_gate` 只有 `verdict` + `findings` 两个键）。

`status` 查不出来：它比的是**文件指纹**（`files.glb_sha`，一致 → 不算 stale），
**不比规则指纹**。所以一件「规则已变、结论已翻」的资产，状态页永远显示「在」。

这条是**真缺陷**，且方向和 AGENTS 自己写的相反：
AGENTS 强调「读数要可复现」，但**判据变了不通知 = 读数不可复现也不可比**。

### 判据 3：预算闸门 —— **口径自相矛盾，且输出重复**

`run.py budget .` 实测输出**每个资产出现两遍**（16 行 / 8 资产）：
`cmd_budget` 用 `root.rglob("asset.json")`（`run.py:62`），**没有排除 `_rigcheck/.work/`**——
`_rigcheck/.work/ledger_fix_2026-12-01/` 下有 8 份同名副本，全部被算进来。

同时判据自相矛盾：
- `BUDGET_TIERS["pc"]["bones"] = 150`，73 骨的 Rigify 件 < 150 → **8/8 报 `BONES_LOW`**；
- 但 `rigcheck_util.BONES_MIN = 60`，注释写明「60 以下才是合规红线」，
  且 AGENTS 明写「**别再用『≥60』这个旧口径**」；
- `cmd_budget` 的 `bad` 计数把 `BONES_LOW` 算进去 → **退出码 1**，
  但打印文案同时说「这不是出库闸门……73 骨 Rigify 件照样 PASS_WITH_LIMITS」。

**一个永远红的「不是闸门」+ 一个永远绿的「闸门」，两个出口码自相矛盾。**

### 判据 4：门槛覆盖缺口 —— 贴图/UV/选版/参考图 四段**没有机器闸门**

实测 8 份 asset.json 的 `checks` 键全集：`glb_gate` ×8、`deform_probe` ×8、
`deform_pose` ×8、`anim_probe` ×6。**只有这四个键。**

而 `_rigcheck/` 里明明有：`glb_uv_peek` / `glb_uv_overlap_peek` / `uv_area_budget` /
`glb_texture_peek` / `seam_slip` / `s3gate` / `variant_select` / `ref_overlay` /
`budget` / `layout` / `flowcheck`……**贴图与 UV 阶段（S3.5 / S5）完全靠人工目视**，
skill 里明写「目视对照仍人工出口」（AGENTS 快速上手表）。这不是 oversight，是**已知缺口**，
但它意味着：**资产在贴图阶段任何时候都能「过闸门出库」**——因为那阶段没有闸门。

### 判据 5：闸门与状态口径一致的部分（不能只报坏消息）

- `manifest.py:796-808` 的三档判定（`gate_bad||bind_bad` → BLOCKED；`probe_bad||anim_bad` → PASS_WITH_LIMITS；
  否则 PASS）**逻辑干净**，没有第二通道（`220` R31-F1 已删掉 `parse_bind` 文本回退，本轮复核确认未回潮）。
- `rigcheck_util.gate_mm` / `UV_ISLAND_GATE` / `BUDGET_TIERS` / `GATE_HEIGHT_RATIO` 阈值**确实单源**
  （`gate_mm` 共 8 个调用文件 / 8 处调用点，全部 `from rigcheck_util import gate_mm`，无一自实现）。
- `status_scan.py:738-753` 已经抓到「`PASS_WITH_LIMITS` 但 `known_limits=[]`」= 疑被 deliver 洗掉——**这条是好闸门**。
- `toollint` 的镜像闸（uv-mirror 12 值 / flag-spec-mirror 5 类 / uv-code-tables 18 码 / readout-abs-path 0）
  **全绿且真的拦过手抄**（`docs/213`）——治理层不是白写的。
- `selftest` 20/20（21s），`doctor` 13 环节 18.4s 跑完——**工程底子扎实**。

## 四、精简方案（按性价比排序，每条带可验收判据）

> **总则（承 ADR-006 的「一个事实只允许一处人工维护」，此处扩到代码层）**：
> **一个契约只允许一份实现；一个结论只允许一处带版本。** 以下四条不是「少写代码」，
> 是**把已经付过学费的判据固定住，别再让它漂**。

### 方案 A：冻结读数加**规则指纹**（最高优先级，治判据 2）

**问题**：同一份字节 PASS/FAIL 两套结论，`status` 查不出。

**做法**：
1. `glb_gate` / `probe_deform` / `anim_probe` 三个探针的 JSON 顶层统一带 `rule_rev`
   （`glb_gate` 已有 `GLB_GATE_REV`，另两个还没有）；`rule_rev` 值 = **判据逻辑的 hash**
   （`sha256(判定分支的源码片段)[:8]`），不是手写整数——手写整数必然忘记 +1。
2. `manifest.py` 固化时把 `rule_rev` 抄进 `checks.*`（现在只有 `verdict`/`findings`）。
3. `status_scan` 新增一条黄/红判据：**`checks.*.rule_rev` 与当前工具算出的对不上 ⇒ 判 `RULE_DRIFT`**
   （并列在现有 5 种新鲜度状态里，`docs/194` §二的判据表要同步加一行）。

**验收**：拿今天的小春当回归——`asset.json` 无 `rule_rev` ⇒ `status` 报 RULE_DRIFT（红）。
补上当前 `rule_rev` 后转绿。**注入验证**：改一条判据阈值 ⇒ 8 件全部报 RULE_DRIFT。

**为什么先做这条**：它是「判得准不准」的地基。没有它，**任何一次判据改动都会静默作废全部冻结读数**，
而现在没有任何机制告诉任何人这件事发生了。

### 方案 B：形变闸门拆成「绝对线 + 相对线」两档（治判据 1）

**问题**：超线率 32%–76% 的分布下，「超线姿态 >0 即不合格」零区分力。

**做法**（**不改测量，只改判词**）：
1. `manifest.py` 的三档判定拆两支：
   - **绝对档**（现口径保留）：`failed_poses > 0` → 仍记 `PASS_WITH_LIMITS`，
     但**降级为「记录」而非「不合格」**，措辞从「不合格」改成「有超线姿态（口径：商用同量级）」。
   - **相对档**（新增，唯一有判别力的档）：**同批次横向比**——`failed_poses/poses_run`
     超过**同批中位数 × 1.5** ⇒ `DEFORM_REGRESSION`（红）。
     判据锚点：`docs/703` §九 的「只认同批横向比值」先例（绝对地板会被姿势差假触发，跨资产复现 `docs/223` §七）。
2. 阈值 1.5 放 `rigcheck_util`（单源），**不许写在 `manifest.py` 里**。
3. `known_limits` 的门槛同步放宽：现在「超线姿态 >0 必须写 known_limits」⇒ 8/8 资产每件都要写，
   **8/8 全写 = 这条要求也是零区分力的**。改成「相对档触发 ⇒ 必须写」。

**验收**：8 件资产跑相对档，**必须能分出档**（当前超线率 32.2% / 35.8% / 46.6% / 46.8% / 59.4% /
61.2% / 63.0% / 76.0% ——**中位数 ~53%，×1.5 = ~80%，当前无件触发**，这正说明
**绝对线与相对线要合看**：相对档用于「改完变差了」，绝对线只做记录。
真实触发场景：把某个资产的权重改坏后，同批比值应越过中位数 ×1.5）。

**为什么不是「把阈值调松」**：调松阈值 = 把 0.9% 改成 3% = 商用的 22–49% 带也过不了，
**还是零区分力**。唯一能产生区分力的是**同批横向比**。

### 方案 C：收编 105 件 + E 层 35 件物理退役（治病灶 1、3）

**做法**：
1. **E 层 35 件物理退役**：移进 `_rigcheck/legacy/`（已被 `.gitignore` 排除，
   和现在 1.2 GB 的 `legacy/` 同一处置法）。**判据**：`016` 的 E 层是「结论已落 docs」，
   结论确实都在 docs（逐件 grep 过）⇒ **本体无保留价值**。
   **同时把 `016` 的 E 层从「脚本清单」改成「已退役清单 + 对应 docs 编号」**——
   现在 E 层列的是**脚本名**（`arp_trial` 等），读者会以为它们还能跑。
2. **105 件未收编分三档处置**：
   - **A 档（进 `run.py` 子命令）**：高频、面向人/AI 的入口类（`obj_peek` / `part_peek` /
     `uv_peek` / `glb_uv_peek` / `s3gate` 已有；补 `mesh_render` / `part_color` /
     `facing` / `pose_render` / `smart_*` 系列 / `redo_*` 系列）。
   - **B 档（进 `rigcheck_tools.TOOLS` 台账，声明 runner 但不挂子命令）**：
     探针类、一次性体检类（`xfer_weights` / `attach_mat` / `samecheck` / `pmx_peek` …）。
   - **C 档（退役或降级为 `legacy/`）**：已被死路表判死的方向（ARP 线 6 件、
     `fix_weights` / `geodesic_bind` / `island_motion_bind` / `add_island_bones` 5 件、
     `redo_weld` / `tripo_stageb` 等已被收敛进公共版的）。
   **判据**：`016` 的 E 层 + `TOOLS` 台账 + 死路表 AGENTS 三者取交集 ⇒ 必进 C 档。
3. **`toollint/tools-registry` 的「未收编 105」从「只报数」改成硬红**——
   **这是让 C 档不再复发的唯一闸**。现在这条只告警，所以 105 这个数只会涨。

**验收**：盘上根级 py 从 168 → **≤110**；`tools-registry` 报「未收编 0」；
`toollint/index` 全绿（`view_compare.py` 要么进 A 档要么进 C 档）。

### 方案 D：GLB→点云契约收成一份（治病灶 2）

**做法**：把上面那**两份**实现的上层逻辑（取 POSITION → 拼世界矩阵 → 对齐多 mesh/多 primitive →
处理 sparse → 出 (nv, coords, faces)）收进 `glbchunk.mesh_cloud(path)`，
`part_peek.load_glb_mesh` 与 `obj_facing.load_glb_cloud` 改成调它。
**底层 accessor 读法已经单源了，不动。**

**两个必须先定的前提**（不定就合，会改判据）：
1. **面索引基准**：`part_peek` 出 1-based、`obj_facing` 出 0-based。
   收口时要**各自保留自己的对外契约**（`mesh_cloud` 出一种基准，两个调用点各自转换），
   **不能顺手统一基准**——`part_peek` 的 1-based 契约被 `obj_three` 等 6 处调用点依赖。
2. **sparse POSITION 跳过口径**：两份实现都写了「与 glb_gate 同口径」的注释，
   收口时该口径**逐字保持**——`rig_families` 的 EMPTY_CHAIN 判词被自己推翻过四次
   （`docs/178`），`test_regression` 有 golden 用例兜底。

**验收**：收口后对 8 件交付件跑对拍——
`part_peek` 与 `obj_facing` 的点云读数（顶点数 / 面数 / 包围盒 / 焊后连通块数）**逐位不变**；
`selftest` 20/20 保持；`run.py gate .` 与 `run.py status` 结论不变。

### 方案 E（低优先，可选）：治理层瘦身

- `docslint` / `table` 今日因**一篇 `docs/1007` 未进索引**就让整个 `doctor` 红。
  **建议**：`doctor` 的分档——**资产侧硬红**（gate / status / layout / accounts-missing）
  与**文档侧硬红**（docslint / table / critique）分开报，
  文档侧红只提示「跑 `table --write`」，**不让它把资产体检结论染红**。
  现在是「一条命令串 13 环全红」，**信号被稀释**。
- `016` 索引的「167 件」改为**派生**（`docgen` 已能生成工具计数块，
  `auto:tool-count` 改为同时生成「盘上件数」，指数与盘面不一致即红）。
- 查看器 `app.js` 4,148 行：AGENTS 的「只搬工具/舞台/缓存/配置表」已做完，
  **剩下的全是编排渲染**（读 `gate/D/stat/curAsset` 的那些）——**按 AGENTS 自己的准入线，
  剩下的本来就不该外提**。**结论：app.js 不再瘦身**，改文档口径：
  「4,148 行是编排层的设计上限，不是待办」。

## 五、不做清单（防过度精简）

| 不做 | 理由 |
|---|---|
| 删 `docs/` 证据档 | `ADR-006` 已定：0 孤儿、引用网中位 18 入站/篇，合并收益 7% 代价全仓 |
| 删治理层 6,169 行 | `220` §一列的四项镜像闸全绿、`selftest` 6/9→9/9，**它们拦过真东西** |
| 改 `gate_mm` = 身高×0.9% | 阈值单源、12 处调用点一致，**测量口径没问题**；问题是判词的档位设计（B） |
| 删 `reports/` 读数 | 575 MB 里已跟踪账只有 523 件 / 9.0 MB，其余是「料」（`219` 已定：料出库） |
| 动 `legacy/` 1.2 GB | 已被 gitignore，物理退役即达标 |
| 收编 `docs/219` 之外的账仓 | ADR-005 尚未拍板（用户倾向「文档与项目分开有严重负面影响」） |

## 六、本轮发现的四条缺陷（可直接进台账）

> **轮次号 = R39**（R38 已被并行会话的「脚本代码级缺陷审计」占用）。
> **去重**：R39-F2 与 `R33-F3`（PASS_WITH_LIMITS 语义过载）**同族但不是同一条**——
> R33-F3 说的是「状态标签过载」，本条说的是「**闸门判据本身零判别力**」（超线率 32%–76% 的分布），
> 判据与修法都不同（相对档 vs 换标签），建议两条并存、互相指认。
> R39-F3 与 `R38-F3`（`frame_worst.py` 硬编码 9mm）**同一根因的不同表现**：
> 那条是「阈值被抄了一份」，本条是「阈值抄对了但抄到了另一个判据上」。

| 建议 id | 缺陷 | 证据 | 归属 | 与既有发现的关系 |
|---|---|---|---|---|
| R39-F1 | **冻结读数不记规则版本**，判据一改全部旧读数静默作废，`status` 查不出 | 小春同一 sha：asset.json PASS vs 今日 gate FAIL（`rig_families.py:130-134`）；`checks.glb_gate` 只有 `verdict`+`findings` 两键 | `manifest.py` / `status_scan.py` | **新增**，无重叠 |
| R39-F2 | **形变闸门零判别力**（8/8 全红，超线率 32%–76%），且与「失败率不是质量分」自相矛盾 | 8 份 asset.json 的 `deform_probe` 读数；`manifest.py:798` | `manifest.py` | 与 `R33-F3` 同族，判据/修法不同 |
| R39-F3 | **`budget` 重复计数**（rglob 未排除 `_rigcheck/.work/`），且 `BONES_LOW` 使退出码恒 1，与文案「不是出库闸门」矛盾 | `run.py:62`；`budget .` 输出 16 行 / 8 资产 | `run.py` | **新增**，与 `R38-F3` 同根因不同表现 |
| R39-F4 | **E 层存档层 35 件永不退役**，且 `016` 用脚本名列存档件，读者以为还能跑 | `docs/016` E 层 46 个点名 / 35 个在盘 / 11 个已死（10 个是文档号假条目） | `docs/016` / `toollint` | 与 `R31-F6`（台账未收编 88）**同族**：本条补上「E 层永不退役」这半边 |

### 与既有台账的交叉（不重复提，只指出连接）

- `R31-F6`（TOOLS 登记 15 / 盘上 144 / 未收编 88）——**本轮实测同族数字已漂到 15 / 168 / 105**，
  半年涨了 17 件未收编。**`R39-F3` 治「为什么 `budget` 会重算」，
  `R31-F6` + `R39-F4` 治「为什么未收编只会涨」**（缺硬红闸）。
- `R38-F3`（`frame_worst.py` 硬编码 9mm）——**与 `R39-F2` 一起看更完整**：
  形变判据这条链上，**一处抄错了阈值（frame_worst）**、
  **一处用对了阈值但判据本身零区分力（manifest 的 failed_poses>0）**。
- `R38-F6`（deliver 固化的是 `.blend` 侧读数）——**补强 `R39-F2`**：
  形变闸门的输入本身可能偏乐观（修正形变不导出），**判词又零区分力** ⇒ 这条闸门是双重不可靠。

## 七、复算命令

```powershell
# 体量
git -C _rigcheck ls-files "*.py" | xargs wc -l | tail -1
python _rigcheck\run.py toollint .            # 未收编数 / 22 条规则 / 索引缺口
python _rigcheck\run.py selftest              # 20/20
python _rigcheck\run.py doctor                # 13 环（今日 ❌：docslint/table/toollint）

# 判据有效性
python _rigcheck\run.py budget .              # 16 行 / 8 资产（重复计数）+ 8×BONES_LOW
python _rigcheck\run.py gate .                # 小春指针件 FAIL（与 asset.json 的 PASS 冲突）
python -c "import json;d=json.load(open('千恋万花-鞍马小春/asset.json',encoding='utf-8'));print(d['checks']['glb_gate'])"
python _rigcheck\run.py status                # 8 件全 PASS_WITH_LIMITS，形变超线率 32%–76%

# 病灶定位
git -C _rigcheck log --format="%h %ad" --date=short -- glb_gate.py   # 判据 5 次改动
git -C _rigcheck show 9f17c75:glb_gate.py | grep -n anatomy          # 11-29 的判据
grep -n "GLB_GATE_REV" _rigcheck/glb_gate.py                        # 12-02 才引入
```

## 八、结论

**臃肿在「层」不在「件」。** 168 件脚本不是问题——20 件测试 4,620 行、
12 类秒检件、5,611 行的秒检层，密度都健康。**问题是 79 件「试验/一次性/渲染」尾
（12,494 行 = 29.8%）与 35 件永不退役的 E 层存档混在现役层里**，
以及 **105 件脚本没有任何入口能调到**（台账只认 15 件）。
治理层 6,169 行不是白写的，但它体检的是文档风格，
**交付判据（4,012 行）反而只覆盖了绑骨链的三段，贴图/UV/选版/参考图四段没有闸门**。

**判据是「严」而不是「准」。** 形变闸门 8/8 全红（32%–76%），零区分力，
且与 AGENTS 自己的「失败率不是质量分」直接冲突；
结构闸门能在**同一份字节**上给出 PASS 和 FAIL 两个结论（**冻结读数不记规则版本**）；
预算闸门输出重复计数且退出码与文案矛盾。
**唯一有效的闸门是「相对判据」——同批横向比**（`docs/703` §九已有先例）。

**优先级**：A（规则指纹）→ B（相对档）→ C（收编 + 退役）→ D（GLB 契约）→ E（治理分档）。
**A 和 B 是「准不准」，C 和 D 是「臃不臃」，顺序不要换**——
没有 A，后面每次判据改动都在静默作废全部历史读数；
没有 B，收编再多件也只是把零区分力的闸门搬来搬去。
