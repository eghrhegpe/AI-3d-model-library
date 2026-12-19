# 738 · 臃肿与判据有效性盘点（2026-12-03）

> 一句话：**臃肿在「层」不在「件」**：未归类试验/渲染尾 79 件占 29.8%，E 层存档 35 件永不退役；**「未收编 105」是口径虚高**（22 件本有入口、71 件是命令入口）；**另有一条量不到的结构臃肿：8/8 资产 `绑定成品/` 平铺压着「服装×生成线×版本」三维（107 件）**；判据是「严」不是「准」——形变闸门 8/8 全红零区分力、同一份字节 PASS/FAIL 两解、预算闸门重复计数；方案 A→F 六条，**A/B 经对抗性复核后已改**
> 服役：证据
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
  说明派生链在工作；**真正漏网的是 `toollint/index` 报的「未挂进 016 的工具 1 个」= `view/view_compare.py`**
  （既不在 `run.py`，也不在索引里 ⇒ **新脚本等于不存在**）。
- `_rigcheck/reports/` **575 MB / 1,308 件**（账仓 523 件已跟踪）；`legacy/` 1.2 GB。
- 查看器前端：`app.js` **4,148 行** vs 外提 `js/*.js` 合计 740 行——12-01 那五批只搬走 15%。

## 二、臃肿的五个具体病灶

### 病灶 1：入口只有一个，台账认 15 件；但「105」这个数**口径虚高**（`run.py` 32 子命令 vs 盘上 168 件）

`run.py` 是唯一入口（AGENTS 明写），但它只驱动 **11 件**（`_script()` 表）+
模块 import 驱动 10 件。`rigcheck_tools.TOOLS` 台账 **15 件**，
`toollint/tools-registry` 报：**「台账 15 / 盘上 168 / 缺文件 0 / 坏 entry 0 / 未收编 105」**。

> **「105 件没有任何入口能调到」这句话本身是错的，经逐件复算拆开**（复算见 §七）：
> `toollint` 的 `unreferenced` 定义是「**不在 TOOLS 台账、且不被任何其它脚本 import 或字面量提及**」，
> **不是「没有入口」**——工具自己的注释就写着「只告警不阻断：大量一次性试验/独立入口本就无需进编排表」。
> 105 件的真实构成（按 `toollint.py:194-255` 同口径复算）：
>
> | 构成 | 件数 | 它其实有入口吗 |
> |---|---|---|
> | `test_*.py` | **20** | **有**——`run.py:1775` `HERE.glob("test_*.py")` 逐个 subprocess 跑（`selftest`） |
> | `viewer_contract_check` / `viewer_a11y_check` | **2** | **有**——各自独立 `--json` CLI 入口，AGENTS 明写 |
> | 带 `if __name__` 的真命令入口 | **71** | **有**——`python x.py` / `blender -b -P x.py` 直接跑 |
> | 纯库件（无 `__main__`） | 34 | 无 |
>
> ⇒ **真「无任何入口」的只有几十件，不是 105**。
> **真问题不是「没有入口」，是「没进统一索引/台账，读者和 AI 查不到」**——
> 即 `016` 索引与 `TOOLS` 台账的**可发现性**，不是脚本的能力。
> **而且 105 不是不变量**：`_rigcheck/` 是共享工具仓，磁盘瞬态件会让它 105↔106 地漂。

**顺带纠正本文初稿的一处错引**：初稿写「`view/view_compare.py` 既不在 `run.py` 也不在 `016` 索引」——
**实测不成立**：`docs/016:164` 与 `:177` 都收录了它，
`toollint/index` 实测 **「168 个脚本 / 未挂 0」**（无漏网）。
`run.py` 里没有它**属实**，但「索引漏网」不属实。

### 病灶 2：「GLB → 点云」有 **2 份**并行实现（`glbchunk` 收了底层，**没收上层**）

**先说已经守住的**（别只报坏消息）：容器解析与 accessor 读法**确实单源**——
`glbchunk.load` / `parse_strict` / `read_accessor` / `node_world_matrices` / `mesh_primitives_world`
是唯一实现；`glb_gate.parse_glb`（`glb/glb_gate.py:75`）、`glb_uv_peek.load_glb`（`glb/glb_uv_peek.py:37`）、
`glb_texture_peek.load_glb`（`glb/glb_texture_peek.py:45`）都是**委托 shim**，
`obj_three` 明确复用 `part_peek.load_glb_mesh`（`tools/part/obj_three.py:37`，注释写「别在这儿重写一套」）。

**但上层没收**：「取 POSITION → 拼世界矩阵 → 对齐多 mesh/多 primitive → 处理 sparse → 出 (nv, coords, faces)」
这段**逐字实现了两遍**：

| 实现 | 位置 | 走位 | 1-based 面索引 |
|---|---|---|---|
| `part_peek.load_glb_mesh` | `part/part_peek.py:58-105` | 自建 `mesh_node` 映射（`nd["mesh"]→ni`） | **是**（`+1`） |
| `obj_facing.load_glb_cloud` | `tools/geometry/obj_facing.py:94-130` | 走 `glbchunk.mesh_primitives_world` | **否**（0-based） |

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
真死的是 1 个脚本 `dbg_cdp_home`（已并入 `tools/viewer/home_shot.py`，`016` 里明写「本体不再存在，留此条目作历史指针」）。
**这 11 条死条目还挂在 `016` 的「工具全景索引」里**——索引把文档号与脚本名混列。
留档策略没有退役判据，于是这 35 件（5,878 行 = 14%）**永久占位**：
`arp_trial` / `arp_graft` / `fix_weights` / `geodesic_bind` / `smart_metarig` / `redo_idlewalk` /
`tripo_finale` / `xfer_weights` …——**全部指向已被 AGENTS 死路表判死的方向**（ARP、整包换骨架、
改权重救丛雨）。它们留在仓根 = 留在「可能被误用」的层级。

对照：`legacy/` 1.2 GB 已被 `.gitignore` 排除，是**物理退役**；
E 层 35 件是**逻辑退役**（在盘、进索引、但结论已死）——**比物理退役更危险，因为它看着还活着**。

> **但「35 件全部指向已判死的方向」这句话经复核是错的**：
> `docs/120`（**服役：现役**）把 `redo_weld` / `tripo_stageb` / `redo_idlewalk` / `tripo_finale` / `rtt_tripo`
> 写成**同构链的 5 步标准作业**，每步都给了具体 `blender -b --python _rigcheck/<脚本名>.py` 命令；
> `AGENTS.md:129` 点名 `rtt_tripo.py` 是**交付链的现役步骤**，
> `AGENTS.md:353` 点名 `smart_render → smart_joints → smart_metarig` 是**推荐摆位流程**。
> 且 `docs/215` §四 记着一次**同类误判**：上一轮把 `tripo/tripo_move_to_sym.py` 判成「6 条路径全死→退役候选」，
> 实测 8 条前置件全在盘，真病只是 `160f1a9` 收敛删了 `fr` 赋值而 `print` 仍读——
> 教训原文明写「**如果照上一轮的结论退役，会删掉一个仍在用的公共脚本**」。
> ⇒ **E 层不能按「层」退役，只能按「件」退役**（见方案 C 的 E-活/E-死/E-疑 三分）。
> **另外注意**：`.py` 引用**不在任何死指针闸的扫描范围内**（`docs_lint` 规则 ⑤ 只追 `reports/*.json`），
> 所以「退役制造新死指针」**不会被机器闸拦下，只能靠人**——而人肉判断刚在 `docs/215` 翻过一次车。

### 病灶 4：治理层 6,169 行 = 14.7%，体检的是「文档/代码风格」，交付判据反而最薄

- `toollint` **22 条规则标签**，其中 **19 处硬红条件**（`rc = 1`）——判据侧并不宽松；
  但其中**没有一条管「未收编」**：`tools-registry` 报「台账 15 / 盘上 168 / 未收编 105（疑似重复 1）」
  却**不判红**，是 22 条里少数只报数的。
  「未收编 105」因此只会涨、不会降——**这才是收编率上不去的机制原因，不是纪律问题**。
- `docs_lint` **18 处 `problems.append`**（编号唯一 / README 收录 / 四行头 / 引用不悬空 / 生成块外无手写行 …），
  全部挂在**一个 `main()` 里**（`infrastructure/docs/docs_lint.py:806`）——**没有像 `toollint` 那样的规则注册表**，
  想加一条规则要改函数体而不是加一行登记。
- `docdup` / `docgen` / `critique_log` / `flowcheck` / `file_dedup` 又是一层。

**这些规则确实拦住了真东西**（`220` §一列的四项镜像闸全绿、`selftest` 从 6/9 修到 9/9），
不能一笔抹掉。但对照体检对象：**204 篇文档 / 8 份 asset.json / 12 资产**，
治理层 6,169 行 vs 交付闸门 4,012 行——**体检自己的代码比被体检的资产还多**。
`docs_lint` 今日唯一硬红是「`docs/1007` 未收录进 README」——**为一篇新文档的索引行红整个 doctor**。

### 病灶 5（**本轮新增，前四个病灶全没覆盖到**）：产物目录的「维」没分开——服装 × 生成线 × 版本压在一个平铺目录里

前四个病灶量的都是**脚本层**。但把镜头移到**资产目录结构**，臃肿是另一种形态：
**8/8 交付件的 `绑定成品/` 全部是平铺的**，8 个目录合计 **107 个文件**：

| 资产 | 指针所在目录 | 该目录文件数 | `asset.json` 服装层数 | 根级 `生成源` 数 |
|---|---|---|---|---|
| 千恋万花-丛雨 | `绑定成品/` | 18 | 2 | 0 |
| 千恋万花-常陆茉子 | `绑定成品/` | 16 | 2 | 0 |
| 千恋万花-朝武芳乃 | `绑定成品/` | 12 | 2 | 0 |
| 千恋万花-鞍马小春 | `绑定成品/` | 19 | 0 | 2 |
| 千恋万花-马庭芦花 | `绑定成品/` | 20 | 0 | 2 |
| 战舰少女-独角兽 | `绑定成品/` | 9 | 0 | 3 |
| 永不枯萎的世界与终焉之花-莲 | `绑定成品/` | 7 | 0 | 1 |
| 碧蓝航线-独角兽 | `绑定成品/` | 6 | 0 | 2 |

**平铺目录里混的是什么**（以丛雨 18 件为例）：
`congyu_animated` / `congyu_rigged_v2` / `congyu_rigged_v3` / `congyu_textured` /
`congyu_school_v4` / `congyu_jindoufu_v4` / `congyu_sym_animated` / `congyu_tripo_animated`
+ 两个 **ARP 线**遗留（`ARP绑骨参考坐标.blend` / `ARP绑骨成品.blend`——
ARP 已被死路表判死且 `docs/100` 判「骨架是负担」，这两件却还躺在**交付目录**里）。

⇒ **一个目录里同时压着三个维：服装（4 种）× 生成线（sym/tripo/ARP）× 版本（v2/v3/v4/animated/textured）**，
**靠文件名约定区分，没有目录结构区分**。

**这不是审美问题，是 AGENTS 自己写下的坑的成因**：
硬规矩里那条「**文件名 ≠ 指针**（`*_sym_animated.glb` vs `*_tripo_animated.glb` 同目录并存，骨架不同）」
就是平铺结构的**症状**，不是偶然失误——`asset.json` 的指针确实指进这个平铺目录
（`千恋万花-丛雨/绑定成品/congyu_sym_animated.glb`）。（dangling-ok：绑定成品已清理）
另有一个**规约不落**：5/8 资产已有服装层（`和服/`、`居家服/`、`校服/`…），
但 `生成源（tripo3d-p2）/`、`生成源（混元3d-3.1）/` 仍**留在资产级**，
而 AGENTS 的目录约定要求生成源**随服装层**（`docs/1001` 的多服饰规约即为此）。
⇒ **「多服饰资产」那套 `files.outfits` 机制在 5/8 资产上其实没有对应的目录结构**，
`asset.json` 里 5/8 资产的 `outfits` 是**空的**。

**另外 4 个资产目录根本没有 `asset.json`**：`千恋万花-蕾娜`、`樱花云-所长`、
`闪耀星骑士-百可花`、`闪耀星骑士-静羽-心愿`——`status` 只能停在 S1，
其中「所长无指针 glb」正是 `docs/703` §三 记的那个反例。

**这一层为什么前四个病灶量不出来**：`git ls-files` 数的是**文件**，
平铺目录里 107 个文件在文件数上「很正常」；臃肿在**维度没有分开**，
只有把「目录 × 服装 × 生成线 × 版本」的笛卡尔积列出来才看得见。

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
`tools/asset/manifest.py:798` → `probe_bad = failed_poses > 0` → 全体 `PASS_WITH_LIMITS`。
**8/8 资产同一状态 = 这条闸门没在筛任何东西。**

判据自相矛盾处：AGENTS 同时说「失败率不是质量分」（`docs/149`）又把它当不合格判词用。
**它既是尺子又是闸门，两套口径混在同一句里。**

### 判据 2：结构闸门 —— **冻结读数不记规则版本，同一份字节能有两套结论**

`千恋万花-鞍马小春` 的指针件 `绑定成品/koharu_sym_animated.glb`：（dangling-ok：绑定成品已清理）

| 来源 | 结论 |
|---|---|
| `asset.json` 冻结读数（2026-11-29T17:42:24 固化） | `glb_gate.verdict = "PASS"`，`findings = []` |
| 今日 `run.py gate .` 重跑（同一份字节，`glb_sha` 完全一致 `0e2720c2…`） | **FAIL**：`EMPTY_CHAIN forearm 整族 0 权重`（+ WARN hand） |

**sha 一致 ⇒ 不是文件变了，是规则变了。** 追因：
`rig/rig_families.py` 的 `CORE` 集合（`{"upperarm","forearm","thigh","calf"}`，
空族在 CORE 内判 FAIL）自 11-27 起就是这个集合；
但 `glb/glb_gate.py` 在 11-29 → 12-03 期间改过 5 次（`160f1a9` / `70e69b8` / `9920d4a` / `2546dee` 等），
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
`glb_texture_peek` / `seam_slip` / `g1gate` / `variant_select` / `ref_overlay` /
`budget` / `layout` / `flowcheck`……**贴图与 UV 阶段（S3.5 / S5）完全靠人工目视**，
skill 里明写「目视对照仍人工出口」（AGENTS 快速上手表）。这不是 oversight，是**已知缺口**，
但它意味着：**资产在贴图阶段任何时候都能「过闸门出库」**——因为那阶段没有闸门。

### 判据 5：闸门与状态口径一致的部分（不能只报坏消息）

- `tools/asset/manifest.py:796-808` 的三档判定（`gate_bad||bind_bad` → BLOCKED；`probe_bad||anim_bad` → PASS_WITH_LIMITS；
  否则 PASS）**逻辑干净**，没有第二通道（`220` R31-F1 已删掉 `parse_bind` 文本回退，本轮复核确认未回潮）。
- `rigcheck_util.gate_mm` / `UV_ISLAND_GATE` / `BUDGET_TIERS` / `GATE_HEIGHT_RATIO` 阈值**确实单源**
  （`gate_mm` 共 8 个调用文件 / 8 处调用点，全部 `from rigcheck_util import gate_mm`，无一自实现）。
- `infrastructure/registry/status_scan.py:738-753` 已经抓到「`PASS_WITH_LIMITS` 但 `known_limits=[]`」= 疑被 deliver 洗掉——**这条是好闸门**。
- `toollint` 的镜像闸（uv-mirror 12 值 / flag-spec-mirror 5 类 / uv-code-tables 18 码 / readout-abs-path 0）
  **全绿且真的拦过手抄**（`docs/213`）——治理层不是白写的。
- `selftest` 20/20（21s），`doctor` 13 环节 18.4s 跑完——**工程底子扎实**。

## 四、精简方案（按性价比排序，每条带可验收判据）

> **总则（承 ADR-006 的「一个事实只允许一处人工维护」，此处扩到代码层）**：
> **一个契约只允许一份实现；一个结论只允许一处带版本。** 以下四条不是「少写代码」，
> 是**把已经付过学费的判据固定住，别再让它漂**。

### 方案 A：让冻结读数**带上它用的那套规则版本**（最高优先级，治判据 2）

**问题**：同一份字节 PASS/FAIL 两套结论，`status` 查不出。

> **初稿的「新增 `rule_rev` = 判定分支源码 hash + `RULE_DRIFT` 硬红」已撤回**，
> 撤回理由经复核成立（三份对抗性批评意见的要点已进锐评台账 `_rigcheck/reports/critique/ledger.json`，
> 轮次 **R40**；人读索引 `docs/critiques/README.md`）：
> ① 硬红新闸会**重犯本文自己开的病**——8/8 全红 = 零区分力；
> ② 撞 `docs/181` §四④/§七.2「读数失配这条链**已有闸**，别再提新闸」；
> ③ 判定逻辑**跨多文件**（`glb_gate` → `rig_families` → `glbchunk` → `rigcheck_util`），
> 「判定分支源码片段」无定义；只哈希主文件会漏掉 `rig_families.CORE`——**那正是小春翻转的真凶**；
> ④ 整文件 hash 对注释改动过敏，而现有约定本就是**手写整数**（`GLB_GATE_REV = 1`）。

**复核后发现的缺口比初稿说的小得多，且不需新概念**（全部实测）：

- `glb/glb_gate.py:432-435` **已经产出** `tool_rev` 与 `src_sha256`；
- `tools/asset/manifest.py:715-718` 固化时**只抄了** `verdict` + `findings`，**把版本信息丢了**；
- `toollint` 规则 16 的双键契约（`src_sha*` + `*rev*`）**已经覆盖** `part_peek`/`uv_peek`/`obj_diff`/
  `defect`/`anim_defect`/`glb_uv_peek`/`g1gate`/`ref_overlay`——**只是没要求冻结副本也带**；
- `probe_deform.py` / `anim/anim_probe.py` / `rig/rig_families.py` **都没有 rev 键**（grep 0 命中）；
- 8 份 `asset.json` 的 `checks` 里**一个 rev 都没有**（四键 `glb_gate`/`deform_probe`/`deform_pose`/`anim_probe`，无 rev）。

**做法**（只补缺口，不造概念）：
1. `tools/asset/manifest.py` 固化 `glb_gate` 时，把报告里**已有**的 `tool_rev` + `src_sha256` 一并抄进 `checks.glb_gate`；
   其它探针同理抄各自已有的键。
2. `probe_deform.py` / `anim/anim_probe.py` 各加一个**语义 rev 常量**（形如 `PROBE_REV = "2026-12-03"`），
   与 `glb_uv_peek.REV = "2026-12-01b"` 同形态——**字符串版本比整数更抗「忘记 +1」**。
3. `rig/rig_families.py` 加 `RIG_FAMILIES_REV`，并让 `glb_gate` 把它并进 `tool_rev`
   （如 `tool_rev = f"gate{GLB_GATE_REV}/fam{RIG_FAMILIES_REV}"`）——
   否则改 `CORE` 集合时**不会留下任何痕迹**，而那正是小春 PASS→FAIL 翻转的成因。
4. `status_scan` **新增一条信息项（黄）**：冻结副本缺 rev ⇒ `RULE_REV_UNKNOWN`；
   rev 与当前工具不一致 ⇒ `RULE_REV_OLD`。
   **不做成硬红**：判据一改，旧读数的**数值**仍然有效、只是**判词**过期；
   红绿是交付口径，黄旗是信息位。
5. `toollint` 规则 16 扩一条：**冻结副本必须带 rev**——不是新建规则，
   是把既有双键契约延伸到 `asset.json` 的 `checks`（现状：8 件全缺）。

**验收**：
- 小春：`checks.glb_gate` 现无 rev ⇒ 补齐后 `status` 报 `RULE_REV_UNKNOWN`（黄）；填上当前 rev 后转绿。
- **注入验证**：先补齐 rev，再改 `RIG_FAMILIES_REV` ⇒ 8 件全部报 `RULE_REV_OLD`（黄）。
- `toollint` 规则 16 扩展后重跑：无 rev 的冻结件数从 **8 → 0**。

**为什么先做这条**：它是「判得准不准」的地基。没有它，**任何一次判据改动都会静默作废全部冻结读数**，
而现在没有任何机制告诉任何人这件事发生了。

### 方案 B：形变判词从「率」改到「量级」；回归检测走「同资产 vs 上一版」（治判据 1）

**问题**：超线率 32%–76% 的分布下，「超线姿态 >0 即不合格」零区分力。

> **初稿的「相对档 = 跨 8 件比中位数 × 1.5，超 1.5× 即 `DEFORM_REGRESSION`（红）」已撤回**，
> 三条硬证据（实测复算）：
> ① **锚点是错的**：初稿引「`docs/703` §九 只认同批横向比值先例」——
>    `grep '同批\|横向\|比值\|相对' docs/703` = **0 命中**，该先例**不存在**。
>    真身是 `docs/223:70`「本版 ≥ 其余三版中位 ×1.5」，而那里「同批」= **同一资产的多个版本**（茉子 v1–v4）；
>    `docs/717:52` 更明文写「**同批四版互比，不是跨资产排名**」。
>    ⇒「8 件不同角色比中位数」是既有文档**没有、且被明文禁止**的新用法。
> ② **量纲禁令**：`docs/149:33`「凡量纲不与 mm 共享的（IoU、**失败率**、拉伸比）一律只做横向比较，**不进验收**」——
>    `failed_poses/poses_run` 就是失败率，拿它当闸门直接踩已定案原则；
>    `docs/001:506-509` 同义：「失败率不能用来判『绑得好不好』，否则所有资产都是 PASS_WITH_LIMITS」。
> ③ **零区分力复算**：8 件率排序中位 = 53.08%，×1.5 = 79.62%，最大 76.03% ⇒ **0/8 触发**。

**修正后的做法（只改判词，不改测量）**：

1. **横向比用「量级」不用「率」**：`docs/001:508` 认的判别量是**最坏 mm + 超线边数**
   （量纲与 mm 共享 ⇒ 可比，不受量纲禁令约束）。
   跨件比 `over_total` **必须先归一面数**（`docs/721:121-123`「跨件比 over_total 前先看面数分母」）：
   本轮实测 `over_total/千面` = **121.9–2,119.3，中位 638.4**（极差 17×）⇒ 跨件比**有量级区分力**。
   归一后的量级**与商用基线同量纲**（`docs/001` §五：商用超线边 141–355、最坏 mm 几十到四百）。
2. **回归检测走「同资产 vs 上一版」，形态沿用既有 idiom**：`tools/gate/e1_gate.py` 已有「相对基线不恶化」
   （`--baseline` 上一版读数）。基线 = 该资产**上一版** probe 读数（盘上 `reports/` 每件都有多份版本），
   量用 `peak_mm`（有 mm 量纲）。这才是 `docs/223:70`「同批」的正确口径用法，
   也避开了跨资产的姿势差 / 面数差 / 骨数差（`docs/300` 三轴、`docs/223` §七）。
3. **不进 pass/fail，做成报告项（黄）**：不新增硬红闸（`docs/181` §四④/§七.2）；
   `peak_mm` 虽有 mm 量纲可进验收，但本轮**不新增交付口径**——先出报告项看它有没有区分力。
4. **`known_limits` 门槛不动**：`infrastructure/registry/status_scan.py:738-747` 的 `LIMITS_WASHED`
   （PASS_WITH_LIMITS 但 `known_limits` 空 = 疑被 `deliver` 洗掉）是**好闸门**；
   若把写入门槛改成「相对档触发才写」，任何干净新件都会误报 `LIMITS_WASHED` ⇒ **把好闸门架空**。
   初稿这条改动撤回。
5. **根因归位**：`PASS_WITH_LIMITS` 语义过载（8/8 全写 = 零区分度）**已登记为 `R33-F3`（挂起）**，
   已定案解法是**五态分解**（`RIGGED_INTERMEDIATE` / `ENGINE_READY` / `VALIDATED_WITH_LIMITS` /
   `QUALITY_BLOCKED` / `NOT_EVALUATED`）+ **用户拍板** + 并入 `ADR-001`。
   **方案 B 与 R33-F3 合并拍板，不另起相对阈值**——同一根因上两个竞争方案比一个更糟。
   同族 `R33-F5`（极限姿态不合格可写进 `known_limits` 绕过，**挂起**）警告的正是「放宽 known_limits 门槛」。

**验收**：
- 8 件的 `over_total/千面` 排出来有量级区分（121.9–2,119.3），且**面数分母写在旁边**；
- 回归检测在「同资产 vs 上一版」上至少有一个可验证的正例（把某件权重改坏 ⇒ `peak_mm` 相对基线恶化）；
- **不新增任何硬红闸**；`status` 对 8 件的结论不因方案 B 改变（仍 PASS_WITH_LIMITS，仍写 `known_limits`）。

**为什么不是「把阈值调松」**：调松阈值 = 把 0.9% 改成 3% = 商用的 22–49% 带也过不了，
**还是零区分力**。能产生区分力的只有**有 mm 量纲的量级**，且要**同资产同口径**比。

### 方案 C：收编改成「**只拦增量**」+ E 层**分层**退役（治病灶 1、3）

> **初稿的「E 层 35 件整体物理退役」已改**——实测发现 **E 层里至少 4 件是现行管线的活步骤**，
> 整层退役会砍掉 AGENTS 自己写的流程：
> - `smart_render` → `smart_joints` → `smart_metarig`（`AGENTS.md:353`，Rigify metarig 摆位链）；
> - `rtt_tripo.py`（`AGENTS.md:129`，动画重定向**交付**步）；
> - `tripo/tripo_move_to_sym.py`（`AGENTS.md:261`，Tripo 朝 +X 的导入步）；
> - `tools/rig/bl_bridge.py`（`AGENTS.md:319`，GUI 看视口入口）。
>
> 且 `AGENTS.md:261` 已经记着一次**同类误判**：扫描器把 `tripo/tripo_move_to_sym.py` 判成「6 条路径全死→退役」，
> 实测 8 条前置件全在盘，真病是 R16 收敛删了 `fr` 赋值而 `print` 仍读。
> ⇒ **E 层不能按「层」退役，只能按「件」退役**，退役判据必须先过「AGENTS/现行文档是否仍引用」。
>
> **另：`docs/120`（服役：现役）把 `redo_weld`/`tripo_stageb`/`redo_idlewalk`/`tripo_finale`/`rtt_tripo`
> 写成同构链 5 步标准作业，每步给了具体 `blender -b --python _rigcheck/<脚本名>.py` 命令**
> ⇒ 这 5 件也属 **E-活**，不许进 C 档。

**做法**：
1. **E 层 35 件先分层，再退役**：
   - **E-活**（AGENTS/现行文档仍当现行步骤引用，**保留并升级**到 B/A 档）：
     `smart_render` / `smart_joints` / `smart_metarig` / `rtt_tripo` / `tripo_move_to_sym` / `bl_bridge` /
     `redo_weld` / `tripo_stageb` / `redo_idlewalk` / `tripo_finale`；
   - **E-死**（结论已落 docs 且无现行引用）⇒ 移进 `_rigcheck/legacy/`（已被 `.gitignore` 排除，
     和现在 1.2 GB 的 `legacy/` 同一处置法）；
   - **E-疑**（引用关系存疑）⇒ **先留档 + 在 `016` 注明「存疑，待裁」，不删**。
   - **退役判据**：`016` 的 E 层条目 ∧ 无现行文档引用 ∧ 无脚本 import 引用 ⇒ 才退役。
     **「结论都落 docs」不够**——`smart_*` 的结论也落 docs，但它本体还是活步骤。
   - **同时把 `016` 的 E 层从「脚本清单」改成「活件 / 已退役件（+对应 docs 编号）」两栏**——
     现在 E 层列的是**脚本名**（`arp_trial` 等），读者会以为它们还能跑；
     一栏混列又制造了「能跑」的错觉。
   - **退役必须同步改文档里的「怎么跑」命令**（`docs/120` / `docs/103` / `docs/200` / `docs/601` …），
     否则指针死——而 `.py` 引用**没有任何死指针闸管**（`docs_lint` 规则 ⑤ 只追 `reports/*.json`）。
     ⚠️ 改 `docs/120` 这类**现役 SOP = 改 SOP，需单独决策**，不属本方案。
2. **「未收编」改成只拦增量，不罚存量**：
   - **不把「未收编 > 0」直接改成硬红**——那样当前 105 件**当场全红**，`doctor` 立刻 ❌，
     硬红就变成噪音（同 `docs/181` §四④ 的教训）。
   - **照抄 `docs/218` §二 的成熟机制**（**只减不增**先例，可直接搬）：
     `infrastructure/ci/reports_root_baseline.py` 生成 328 个根级文件名的**冻结名单**，
     `toollint` 规则 14 = 「根级出现**名单外**文件 → 硬红」，
     且明写「**存量 328 个不迁移**（每条都可能是活引用，`216` 已实证『零引用≠可删』两轮），**冻结即止损**」。
   - ⇒ **脚本侧照搬**：做一份 `_rigcheck` 根级 py 的**冻结基线**，
     规则改成「**基线外新增、且未收编的 `.py` → 硬红**」。存量 105 件不红、不强制搬，
     新写的工具（如 `view/view_compare.py` 这类）会红。
   - **「105 件分三档」保留，但降级为「可选的整理清单」**：先做 A 档（收编常用件进 `run.py`），
     C 档**只限「AGENTS 死路表 ∩ 结论已落 docs ∩ 无任何活引用」三交集**（≈10–15 件，**远小于 35**）。
   - **与既有台账对齐**：`R31-F6`（挂起）的 `plan` 明写「**先收编 run.py 实际驱动的常用件再谈包化；
     包化要把 142 件全搬一遍，收益不抵本轮成本**」——**本方案与它同向**（先 A 档、反对大规模搬移），
     但**初稿把「物理退役 35 件」当主体是反方向的**，已改。
   - **B 档进 `rigcheck_tools.TOOLS` 台账**：台账 15 件 ⇒ 收编到 **「A+B 覆盖全部真命令入口」**为止，
     纯库件（34 件无 `__main__`）**不收编**（它们要么被 import（那就不算孤儿）、要么就该退役）。

**验收**：**「新增未收编件数 = 0」**（增量闸生效）；
`tools-registry` 仍报「未收编 ≈105（存量，黄）」但**不红**；
`toollint/index` 全绿（实测已是「168 个脚本 / 未挂 0」——
**`view/view_compare.py` 已在 `docs/016:164/177` 收录，初稿说它「不在 016」是错的**）。

### 方案 D：GLB→点云契约收成一份（治病灶 2）

**做法**：把上面那**两份**实现的上层逻辑（取 POSITION → 拼世界矩阵 → 对齐多 mesh/多 primitive →
处理 sparse → 出 (nv, coords, faces)）收进 `glbchunk.mesh_cloud(path)`，
`part_peek.load_glb_mesh` 与 `obj_facing.load_glb_cloud` 改成调它。
**底层 accessor 读法已经单源了，不动。**

**三个必须先定的前提**（不定就合，会改判据）：
1. **面索引基准**：`part_peek` 出 1-based、`obj_facing` 出 0-based。
   收口时要**各自保留自己的对外契约**（`mesh_cloud` 出一种基准，两个调用点各自转换），
   **不能顺手统一基准**——`part_peek` 的 1-based 契约被 `tools/part/obj_three.py:65` 依赖
   （`_nv, (xs,ys,zs), faces = load_glb_mesh(path)`，faces 直接当 1-based 用）。
   **收口后 `obj_three` 的读数必须逐位不变**——它才是 1-based 契约的真正消费方。
2. **`mode` 过滤口径不同（初稿漏了这条）**：`part/part_peek.py:89` **显式**检查
   `pr.get("mode",4) != 4` 并跳过；`tools/geometry/obj_facing.py:108` **只查 `POSITION` 存在与否，不查 mode**。
   两份都默认 4，但**若用 `glbchunk.mesh_primitives_world`（不产 mode）作唯一路径，
   `part_peek` 侧会静默丢掉「显式非三角 mode」的检查**——这是一次**判据收窄**，
   不能当「等价」静默收掉。⇒ `mode` 检查必须做成 `mesh_cloud` 的显式参数并写进 docstring。
3. **sparse POSITION 跳过口径**：两份实现都写了「与 glb_gate 同口径」的注释，
   收口时该口径**逐字保持**——`rig_families` 的 EMPTY_CHAIN 判词被自己推翻过四次
   （`docs/178`），`test_regression` 有 golden 用例兜底。

**另两条边界**：
- **`mesh_cloud` 绝不内置焊接**：`obj_facing.load_glb_cloud` 有 `weld=True` 默认（走 `rigcheck_util.weld_remap`），
  `part_peek.load_glb_mesh` 出的是**裸点云**。⇒ `mesh_cloud` 只出**原始 0-based 面 + 原始点**，
  焊接由各调用点**下游自理**（`weld_remap` 已经是单源，收口不碰它）——
  否则 `part_peek` 会凭空多一层没要的焊接，`docs/712` 的「块数按索引数」口径就乱了。
- **返回纯 list 三元组**（`obj_facing` 现在用 `np.asarray`，`part_peek` 用 list），
  保持 `part_peek` 既有契约，`obj_three` 的消费方不受影响。

**验收**：收口后对 8 件交付件跑对拍——
`part_peek` 与 `obj_facing` 的点云读数（顶点数 / 面数 / 包围盒 / 焊后连通块数）**逐位不变**；
**`obj_three` 的读数（分件数）逐位不变**；
`selftest` 20/20 保持；`run.py gate .` 与 `run.py status` 结论不变。

### 方案 F（新增，治病灶 5）：把产物目录的「维」分开——`绑定成品/<服装>/<生成线>/`

**问题**：8/8 资产的 `绑定成品/` 平铺压着「服装 × 生成线 × 版本」三维（107 个文件），
靠文件名约定区分；AGENTS 那条「**文件名 ≠ 指针**」硬规矩就是它的症状。

**做法（分阶段，**指针兼容优先**——不许一次改 8 件的指针**）**：
1. **先立规约**（零风险，先做）：把「`绑定成品/` 按 `服装/生成线/` 两级分层」写进 AGENTS 的目录约定，
   并让 `status` 报一条**黄旗**：`LAYOUT_FLAT`（指针文件所在目录仍平铺）。
   ——**先让新件按新规约生，老件原样保留**，不改任何指针。
2. **收编口**：新交付件（`deliver`）默认写到 `绑定成品/<服装>/<线>/`，
   `asset.json` 指针直接写新路径（**新件不经过平铺**）。老件继续平铺，**指针不动**。
3. **存量迁移（按需，逐件）**：只在**该资产要出第二套服装**时迁——
   AGENTS 的多服饰机制本来就要求「第二套服装先读断点矩阵」，
   此时把平铺目录里属于该服装的件搬进 `绑定成品/<服装>/<线>/`，
   **同步改 `asset.json` 的 `files.glb`/`files.blend` 指针 + `files.outfits`**。
   ⇒ **迁移动机 = 业务需要，不是「大扫除」**，这与 `docs/218`「存量不迁移、冻结即止损」同向。
4. **死线另放**：ARP 遗留（`ARP绑骨参考坐标.blend` / `ARP绑骨成品.blend`，
   `docs/100` 判「骨架是负担」、AGENTS 死路表判 ARP 是死路）**不进交付目录**——
   移到该资产的 `.work/`（AGENTS 的 Sandbox 纪律：实验产物进 `.work/`）。

**验收**：新交付件的指针路径含两级目录；`status` 的 `LAYOUT_FLAT` 黄旗对**新件**为 0；
8 件老件的指针**逐位不变**（不因本方案改动任何既有 `asset.json`）。

**为什么排在最后**：这是**唯一会动交付指针的方案**，收益（目录可读、指针不再靠文件名猜）
大但风险也最大；且它治的是**结构**不是**判据**——A/B 不做完就动指针，
等于把零区分力的判词搬进新目录。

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

## 四·补、落地状态（2026-12-03 实施轮）

> 方案 A/B/C/D/F 已落地（E 不做）。落地口径与 §四各方案的「验收」条款一一对应。

| 方案 | 落地物 | 状态 |
|---|---|---|
| **A** 规则版本随读数固化 | `rigcheck_util.RULE_SOURCES` + `read_const`（AST 读常量，不被注释/字符串骗到）；`rig_families`/`glb_gate`/`probe_deform`/`anim_probe` 四个 rev 常量 + `glb_gate` 的 `rule_deps`（R41-F2 后续增 `g1gate`/`budget`/`rigfit`，`RULE_SOURCES` 现八项）；`manifest` 把 `tool_rev`/`rule_deps`/`src_sha256` 抄进 `checks`；`status_scan` 比对出 `RULE_REV_UNKNOWN`/`RULE_REV_OLD` **黄旗** | ✅ 落地；`tests/test_rule_rev.py` 12 项全过 |
| **B** 量级替代率 | `_rigcheck/infrastructure/reports/magnitude.py`：跨件只展示 `over_total/千面`（面数分母写在旁边）+ `peak_mm`；回归只比**同资产同骨架**的上一版（异 rig 线不可比、排除当前值自己那份读数）；**不用率、不跨资产排名成判词、不新增硬红闸** | ✅ 落地（报告项）；`tests/test_magnitude.py` 10 项全过 |
| **C** 只拦增量 | `infrastructure/ci/scripts_root_baseline.py`（171 个存量根级脚本的**词干**名单）+ `toollint` 规则 17：新增未收编出红、存量只报数 | ✅ 落地；实测造 `zz_tmp_probe.py` → rc=1「新增未收编 1 个」，删掉即净 |
| **D** GLB 契约收一份 | `glbchunk.mesh_cloud`（**0-based**、不内置焊接、`require_tri` 开关收 mode 口径）；`part_peek` 仍转 1-based（`obj_three` 依赖），`obj_facing` 焊接/IoU 口径不动 | ✅ 落地；8 件 × 2 读法对拍 **0 差异**，`tests/test_glb_cloud.py` 24 项全过 |
| **F** 产物目录分层 | 规约 = `绑定成品/<服装>/<生成线>/`；`status` 出 `LAYOUT_FLAT` **黄旗**（指针仍平铺时）；`deliver/deliver_layout.py` 算落点（**只算不搬**）；`deliver` 在平铺时只提醒不拦 | ✅ 落地（立规约 + 新件走新路）；**老件指针逐位未动** |
| **E** 治理层瘦身 | 不做 | 按 §四 E 的结论 |

**落地轮的实测数字**：8 件 `over_total/千面` = **121.9 – 2,119.3**（极差 17×，中位 638.4）⇒
量级**有**区分力；失败率 32%–76% ×1.5 = 79.6% ⇒ 0/8 触发（量纲禁令 + 零区分力，不改）。

**一处收窄（诚实记）**：`obj_facing` 旧契约**不检查 primitive mode**，
收口到 `require_tri=True` 后，仓内若有 mode≠4 的 GLB 会**静默少读**；
8 件交付件实测全是单 primitive `mode==4` ⇒ 零影响，但这是**收窄的代价**，不掩盖。

### 四·补之二、治理层自己的两条「断链」已修（2026-12-03 第二轮）

问「治理层改进会不会碰到断链就畏惧不前」——**不空谈，先量**：治理层自身的断链**已经有账**
（R38 轮的代码级审计记了 78 条），其中**两条正好是「为可移植性而设的闸门，自己绑死了一台机器」**。
它们不需要动任何 `docs/` 指针、不需要改任何资产指针——**断链在治理层内部，修复面全是代码**。

| 台账 | 断链 | 修法 | 回归 |
|---|---|---|---|
| **R38-F10** | `toollint` 规则 13（读数里不许出现仓内绝对路径）的仓根前缀是**硬编码字面量** ⇒ 仓 clone 到别处后，仓内绝对路径**全体漏检** | 删常量，改 `_repo_prefixes(root)` **运行时算**（含 Windows 短名/长名两形态；`resolve()` 与原样各一份） | `tests/test_path_portability.py` |
| **R38-F25** | `tools/rig/relocate_paths.py --root` 只改**扫描目录**、不改**相对化基准** ⇒ 拿别的仓跑时干跑全 0、`--write` 静默不动 | `_in_repo`/`_rel`/`walk_transform`/`_has_in_repo` 全部带 root 基准；**字符串前缀判**（`Path.relative_to` 对短名/大小写敏感 ⇒ 同一处目录会判成「不在仓内」） | 同上（端到端：假仓 `--root` ⇒ 仓内绝对路径被改写） |

**顺带挖出的第三处（同族，更硬）**：`diagnostics/probes/bend_probe.py` 把工具仓目录写死成
`RIG = r"D:\GameDev\assets-3d-model\_rigcheck"` ⇒ **换机后脚本直接崩**
（这不是「闸门漏检」，是「脚本压根跑不起来」）。改成
`os.path.dirname(os.path.abspath(__file__))`（与本仓其它 Blender 脚本同款）。

**复发防线**：`tests/test_path_portability.py` 用 AST 取**代码里的字符串字面量**
（注释与 docstring 里的路径示例不算），全量扫 `_rigcheck/*.py`，
**指向本仓根的绝对路径字面量一律红**；仓外绝对路径（`C:/Windows/Fonts/…`）是系统事实，不算。

**可移植性闸门自己被绑死**这件事本身的教训，比这两条修复更值钱：
写侧单源是 `rigcheck_util.repo_rel()`（运行时按 `__file__` 算），
**闸门侧现在也同源**——「路径只写仓库相对路径」这条规矩，
从「写侧单源」升级成「写侧 + 闸门侧同源」。
新写的闸门若要判「仓内路径」，**一律从传入的 root 算，不写字面量**。

### 四·补之三、R40 复核后的度量与入口补丁（2026-12-03 第三轮）

> 三组对抗性复核里，第三组（判据链证据）指出三处「守卫在、但没被咬住」的缺口；
> 落地如下，均不改交付判据、不新增硬红闸。

| 补丁 | 落地物 | 验收 |
|---|---|---|
| **量级报告项没有入口** | `run.py magnitude` 子命令（`cmd_magnitude` 懒 import）；此前只有 `python _rigcheck\infrastructure/reports/magnitude.py` 直跑，按「run.py 命令表是唯一入口清单」等于不存在 | `tests/test_magnitude.py` +2 项（子命令存在 / `--help` 含 `--asset`），12 项全过 |
| **未收编口径」被误读成「没入口」** | `toollint` 新增 `_entry_kind()` 五分：测试 34 / viewer CLI 2 / **Blender 直跑 49** / 独立 CLI 23 / **纯库 5** | 实测 `未收编 113` 的真无入口只有 **5 个**；§二病灶 1 的「纯库件 34」按 bpy 口径重算作废（49 个是 `blender -b --python`，不是无入口） |
| **假干净守卫零测试** | `rigcheck_util.refused_empty_deform()` 收单源，`defect_export` 调用；新增 `tests/test_defect_guard.py` 6 项（四态 + 调用点单源 + 旧内联式已删） | `tests/test_defect_guard.py` 6/6；`tests/test_deliver_rc.py` 补第 6 个崩溃场景 `crash_deform_glb`（原 `crash == "deform_glb"` 是死分支），7 场景全过 |

> **口径自纠**：本文 §二病灶 1 原写「105 件里 34 件纯库（无入口）」——那是**按 Python `__main__` 判的**；
> Blender 侧脚本没有 `__main__` 是常态。按「实际怎么跑」重算：纯库只有 5 个，
> 其余是测试（selftest）、viewer CLI、Blender 直跑、独立 CLI。**「没有入口」这个说法必须带跑法。**

### 四·补之四、R41：8 件 glb_gate 重冻结 + 小春手臂链真缺陷（2026-12-03 第四轮）

> R39 找到「8/8 冻结 `checks.glb_gate` 缺 tool_rev」，R40 修了消费端；本轮做**重冻结**，
> 顺手抓到两个冻结链路的 bug 和一件真缺陷。判据不改，只让冻结读数重新自证。

| 事 | 结果 | 落地 |
|---|---|---|
| 8 件指针 GLB 跑现行 `glb_gate` | 7 件 PASS / 1 件 **FAIL**（小春 `EMPTY_CHAIN:forearm`，CORE 族） | 全部重固化 `checks.glb_gate`（`tool_rev=1`、`rule_deps.rig_families=2026-12-03b`、`src_sha256`）；`sha_src` stamped→freeze |
| 小春指针件真缺陷 | 73 joints 只有 **28 根**有权重；`DEF-forearm.*`/`DEF-hand.*`/手指骨全 0（逐骨复算 179,874 顶点）→ 肘腕在引擎里不会弯；同目录 `koharu_animated`/`koharu_textured_pbr` 均 PASS（但只有 idle/walk） | status **BLOCKED** + `known_limits` 第 4 条；处置（ADR-004 转正 PBR vs 重刷手臂权重）待拍板，未擅动指针 |
| 单传 `--gate` 会洗状态 | manifest 的 status 只按本次传入的 `--gate/--probe/--anim` 重算：只刷新 gate 时 `PASS_WITH_LIMITS` 被降成 `PASS`、旧 reasons 丢失 | 无新 probe/anim 时从保留 checks 推导 probe/anim/bind 判词；旧 bind/`known_limits`/reasons 保全；`tests/test_gate_refreeze.py` 8 项 |
| `checks.glb_gate.tool_rev` 恒 null | manifest 读记录级 `rec.tool_rev`，而 glb_gate 把版本放在**报告顶层**——照原样固化永远清不掉 `RULE_REV_UNKNOWN` | 记录级优先、顶层兜底；同测试断言 `tool_rev=1` |
| `--outfit` 子块 reasons 未同步（R41 审计） | 顶层的「剔失效 GLB 判词再拼旧 reasons」只做了一半：服装块仍用旧逻辑，gate 刷新成 PASS 后 `reasons` 里还留着「GLB 结构性错误」，自相矛盾 | 服装块套用同一合并（旧未重跑维度保留、已重跑 gate 的失效判词剔除），测试⑥ |
| 形变超线只进 status 不进 reasons（R41 审计） | `PASS_WITH_LIMITS` 可能 `reasons` 为空或只剩动作判词，读者无法从台账看出是形变超线 | 重跑 probe 且 `failed_poses>0` 时写一条「形变超线：N 个单骨姿态超 gate」，测试⑧；沿用旧读数仍由保留逻辑负责 |

> 重冻结后 `status`：7 件 PASS_WITH_LIMITS、小春 BLOCKED；`glb_gate` 维度的 `RULE_REV_UNKNOWN`
> 8/8 消失。`deform_probe`/`deform_pose`/`anim_probe` 三维仍是 `RULE_REV_UNKNOWN`
> （要重跑 Blender 探针才诚实，本轮不伪造版本号）。

## 五、不做清单（防过度精简）

| 不做 | 理由 |
|---|---|
| 删 `docs/` 证据档 | `ADR-006` 已定：0 孤儿、引用网中位 18 入站/篇，合并收益 7% 代价全仓 |
| 删治理层 6,169 行 | `220` §一列的四项镜像闸全绿、`selftest` 6/9→9/9，**它们拦过真东西** |
| 改 `gate_mm` = 身高×0.9% | 阈值单源、8 个文件 8 处调用点一致，**测量口径没问题**；问题是判词的档位设计（B） |
| 删 `reports/` 读数 | 575 MB 里已跟踪账只有 523 件 / 9.0 MB，其余是「料」（`219` 已定：料出库） |
| 动 `legacy/` 1.2 GB | 已被 gitignore，物理退役即达标 |
| 收编 `docs/219`之外的账仓 | ADR-005 尚未拍板（用户倾向「文档与项目分开有严重负面影响」） |
| **把存量 105 件脚本搬进 `legacy/`** | `docs/218` §二 已定「存量不迁移、冻结即止损」（`216` 实证「零引用≠可删」两轮）；`R31-F6` 的 plan 明写「包化要把 142 件全搬一遍，收益不抵本轮成本」——**只罚增量，不罚存量** |
| **一次性把 8 件的 `绑定成品/` 全部分层** | 方案 F 分阶段：先立规约 + 新件走新路，**存量只在「要出第二套服装」时按需迁**；一次全迁 = 一次改 8 件交付指针，风险与收益不成比例 |

## 六、本轮发现的五条缺陷（可直接进台账）

> **轮次号 = R39**（R38 已被并行会话的「脚本代码级缺陷审计」占用）。
> **去重**：R39-F2 与 `R33-F3`（PASS_WITH_LIMITS 语义过载）**同族但不是同一条**——
> R33-F3 说的是「状态标签过载」，本条说的是「**闸门判据本身零判别力**」（超线率 32%–76% 的分布）。
> **修法归位（经对抗性复核后改）**：R39-F2 **不另起相对阈值**，与 R33-F3 的五态分解**合并拍板**；
> 判据侧只保留「有 mm 量纲的量级」这条（`docs/149:33` 允许），
> 「率」进验收的路径**整条撤回**（撞 `docs/149:33` 量纲禁令 + `docs/717:52` 跨资产禁令）。
> R39-F3 与 `R38-F3`（`frame_worst.py` 硬编码 9mm）**同一根因的不同表现**：
> 那条是「阈值被抄了一份」，本条是「阈值抄对了但抄到了另一个判据上」。
> R39-F4 经复核**缩小了范围**：E 层不能整层退役（`docs/120` 现役 SOP + `AGENTS:129/353` + `docs/215` 误判先例），
> 本条说的是「**没有退役判据**」，不是「这 35 件都该删」。

| 建议 id | 缺陷 | 证据 | 归属 | 与既有发现的关系 |
|---|---|---|---|---|
| R39-F1 | **冻结读数不记规则版本**，判据一改全部旧读数静默作废，`status` 查不出 | 小春同一 sha：asset.json PASS vs 今日 gate FAIL（`rig/rig_families.py:130-134`）；`glb/glb_gate.py:432-435` **已产出** `tool_rev`+`src_sha256`，但 `tools/asset/manifest.py:715-718` 固化时**只抄** `verdict`+`findings`；8 份 asset.json 的 `checks` 无一 rev | `tools/asset/manifest.py` / `infrastructure/registry/status_scan.py` / `rig/rig_families.py` | **新增**，无重叠 |
| R39-F2 | **形变闸门零判别力**（8/8 全红，超线率 32%–76%），且与「失败率不是质量分」自相矛盾 | 8 份 asset.json 的 `deform_probe` 读数；`tools/asset/manifest.py:798` | `tools/asset/manifest.py` | 与 `R33-F3` 同族，判据/修法不同 |
| R39-F3 | **`budget` 重复计数**（rglob 未排除 `_rigcheck/.work/`），且 `BONES_LOW` 使退出码恒 1，与文案「不是出库闸门」矛盾 | `run.py:62`；`budget .` 输出 16 行 / 8 资产 | `run.py` | **新增**，与 `R38-F3` 同根因不同表现 |
| R39-F4 | **E 层存档层 35 件永不退役**（无退役判据），且 `016` 用脚本名列存档件，读者以为还能跑 | `docs/016` E 层 46 个点名 / 35 个在盘 / 11 个已死（10 个是文档号假条目）；**E 层里 10 件（smart 链 4 + redo/tripo 链 5 + `bl_bridge`）是现行活步骤**（`AGENTS:129/353`、`docs/120` 现役 SOP） | `docs/016` / `toollint` | 与 `R31-F6`（台账未收编 88）**同族**：本条补上「E 层永不退役」这半边 |
| **R39-F5** | **产物目录的「维」没分开**：8/8 资产的 `绑定成品/` 平铺压着「服装 × 生成线 × 版本」三维（合计 107 件），靠文件名约定区分；5/8 资产已有服装层但 `生成源` 仍在资产级 ⇒ AGENTS 的「多服饰」机制在 5/8 资产上没有对应目录结构；4 个资产目录**根本没有 `asset.json`**（`status` 停在 S1） | 8 份 asset.json 的 `files.glb` 全部指进平铺目录（如 `千恋万花-丛雨/绑定成品/congyu_sym_animated.glb`）；丛雨 18 件里混着 4 服装 × 2 线 × N 版本 + 2 个 ARP 遗留；`AGENTS` 硬规矩「文件名 ≠ 指针（`*_sym_animated.glb` vs `*_tripo_animated.glb` 同目录并存，骨架不同）」= 本条的症状 | 资产目录结构 / `status_scan` / `deliver` | **新增**，无重叠；与 `docs/1001`（多服饰规约）、`docs/703` §三（所长无指针 glb）相邻 |（dangling-ok：绑定成品已清理）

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
git -C _rigcheck log --format="%h %ad" --date=short -- glb/glb_gate.py   # 判据 5 次改动
git -C _rigcheck show 9f17c75:glb/glb_gate.py | grep -n anatomy          # 11-29 的判据
grep -n "GLB_GATE_REV" _rigcheck/glb/glb_gate.py                        # 12-02 才引入

# 「未收编 105」的口径拆解（复算病灶 1 的表）
python _rigcheck\run.py toollint .                                # 报「未收编 105」
ls _rigcheck/test_*.py | wc -l                                   # 20 —— 全被 run.py selftest 跑
ls _rigcheck/viewer_*_check.py | wc -l                            # 2  —— 独立 CLI 入口
grep -L "if __name__" <未收编清单> | wc -l                         # 34 —— 纯库件

# 结构臃肿（复算病灶 5）
for d in */; do [ -d "$d" ] && [ ! -f "$d/asset.json" ] && echo "${d%/}"; done   # 4 件无 asset.json
ls 千恋万花-丛雨/绑定成品/ | wc -l                                # 18 —— 平铺，混服装×线×版本
find 千恋万花-鞍马小春 -maxdepth 1 -name '生成源*' -type d         # 2 —— 根级生成源（已有服装层）
python -c "import json;d=json.load(open('千恋万花-丛雨/asset.json',encoding='utf-8'));print(d['files']['glb'],d['files'].get('outfits'))"

# E 层活步骤（复算方案 C 的 E-活清单）
grep -n "smart_render\|rtt_tripo\|tripo_move_to_sym\|bl_bridge" AGENTS.md
grep -n "redo_weld\|tripo_stageb\|redo_idlewalk\|tripo_finale\|rtt_tripo" docs/120*.md
```

## 八、结论

**臃肿在「层」不在「件」。** 168 件脚本不是问题——20 件测试 4,620 行、
12 类秒检件、5,611 行的秒检层，密度都健康。**问题是 79 件「试验/一次性/渲染」尾
（12,494 行 = 29.8%）与 35 件永不退役的 E 层存档混在现役层里**。
**「105 件没有入口」这句本身是错的**——逐件复算：20 件测试件全被 `run.py selftest` 跑、
2 件 viewer 校验有独立 CLI、71 件带 `__main__` 是命令入口，
**真「查不到的」是「没进 `016` 索引 / `TOOLS` 台账」**，即**可发现性**问题，不是能力问题。
治理层 6,169 行不是白写的，但它体检的是文档风格，
**交付判据（4,012 行）反而只覆盖了绑骨链的三段，贴图/UV/选版/参考图四段没有闸门**。

**还有一条前四个病灶都量不到的臃肿：结构。** 8/8 资产的 `绑定成品/` 平铺着
「服装 × 生成线 × 版本」三维（107 件），靠文件名约定区分——
AGENTS 那条「**文件名 ≠ 指针**」硬规矩是它的**症状**，不是孤立失误；
5/8 资产已有服装层却把 `生成源` 留在资产级 ⇒ **多服饰机制在 5/8 资产上没有对应目录结构**；
另有 4 个资产目录**根本没有 `asset.json`**。

**判据是「严」而不是「准」。** 形变闸门 8/8 全红（32%–76%），零区分力，
且与 AGENTS 自己的「失败率不是质量分」直接冲突；
结构闸门能在**同一份字节**上给出 PASS 和 FAIL 两个结论（**冻结读数丢掉了规则版本**——
根因是 `tools/asset/manifest.py` 把探针**已经产出**的 `tool_rev`/`src_sha256` 丢了）；
预算闸门输出重复计数且退出码与文案矛盾。
**唯一能产生区分力的是「有 mm 量纲的量级」**（最坏 mm + 按面数归一的超线边数），
且要**同资产同口径**比（`docs/223:70` 的「同批」= 同一资产的多个版本，**不是跨资产**——
`docs/717:52` 明文禁止跨资产排名）。

**优先级**：A（规则版本随读数固化）→ B（量级替代率）→ C（只拦增量 + 分层退役）→ D（GLB 契约）→ E（治理分档）→ F（产物目录分层）。
**A 和 B 是「准不准」，C–F 是「臃不臃」，顺序不要换**——
没有 A，后面每次判据改动都在静默作废全部历史读数；
没有 B，收编再多件也只是把零区分力的闸门搬来搬去。
**B 须与 `R33-F3`（五态分解，挂起）合并拍板**，且**不新增硬红闸**。

> **本轮方案经三组对抗性批评复核后改了五处**（详见 §四各方案的撤回说明）：
> 初稿的「规则指纹 hash + 硬红漂移闸」「跨资产中位数 ×1.5 相对档」「放宽 `known_limits` 门槛」
> 「E 层 35 件整体退役」「未收编 > 0 直接硬红」
> **全部撤回**——分别撞「别再提新闸」、量纲禁令 + 跨资产禁令、`LIMITS_WASHED` 假红、
> `docs/120` 现役 SOP + `docs/215` 误判先例、`docs/218` 存量不迁移先例。
> **留下的是缺口更小、修法更窄的版本**：抄已有键、量级替代率、同资产比上一版、
> E 层按件分层、只拦增量；**并补上原稿没量到的第五个病灶（结构臃肿）与对应的方案 F**。

> **一处自引错引已改正**：初稿把「`docs/703` §九 只认同批横向比值」当作先例引用，
> 实测该先例在 `docs/703` 全文 **0 命中**；真先例是 `docs/223:70` + `docs/717:52`。
> **另一处事实断言已改正**：初稿说 `view/view_compare.py`「不在 `016` 索引」——
> 实测 `docs/016:164/177` 都收录了它，`toollint/index` 实测「未挂 0」。
