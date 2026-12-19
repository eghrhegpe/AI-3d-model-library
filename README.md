# AI 3D 角色资产档案馆

这里收录用 AI（Tripo / 混元 / WorkBuddy）生成、在本机 Blender 5.2 中完成重绑骨与动画重定向的二次元角色资产。
每件资产以 **GLB + `.blend` 模型、`asset.json` 机读档案、`说明.md` 制作记录** 共同归档，
并保留从原始立绘、生成网格到绑定成品的过程材料。

**这里保存的不只是模型，还有可复用的制作经验**：成功路线、失败试验、判据与工具都沉淀在项目文档中。
项目灵感来自AI对抗赛，各语言模型能否在视觉能力有限的情况下，纯靠算法，协作跑通3D绑定全流程呢,待本仓库慢慢开发。

## 30 秒试一下：拿一个坏模型跑体检

不需要资产库、不需要 Blender，一个文件就能出结论。

```bash
pip install -e _rigcheck                        # 装出 rigcheck 命令（也可直接 python3 _rigcheck/run.py）
python3 _rigcheck/fixtures/demo/make_demo_glb.py   # 生成 270 KB 样例（已入库，跳过也行）
rigcheck quickcheck _rigcheck/fixtures/demo/demo_bad_rig.glb --target quest
```

样例是按「外部用户最常撞上的三种病」造的：权重和 0.5、8 个顶点权重全零、7,938 面超 quest 档。输出：

```
结论        FAIL
面数        7,938 / 7,500  超 438：引擎压力上升…
骨骼        2 / 75
结构        FAIL
  [FAIL] UNWEIGHTED_VERTS  有顶点完全没被骨骼影响
        → 这些点会钉在原地：在 Blender 里逐个查权重
  [FAIL] WEIGHT_SUM  顶点权重和不是 1
        → 导出前归一化权重（Normalize All），否则形变会缩
跳过        形变探针｜截图回归｜动作可用性（需 Blender）
```

三件事值得注意：**每条判词都带一句「会出什么事」和「下一步做什么」**；**跑不了的检查明写「跳过」，不会被当成通过**；退出码 `0/1/2` 分别表示「过 / 没过 / 没跑成」，可直接接 CI（`--strict` 把 WARN 也算失败）。机器可读报告落在 `./.quickcheck/quickcheck.json`。

## 三分钟跑通

不需要装 Blender，三条命令就能看到这个仓在管什么：

```bash
git clone https://github.com/eghrhegpe/rigcheck-assets
cd rigcheck-assets && git clone https://github.com/eghrhegpe/rigcheck-tools _rigcheck
python3 _rigcheck/run.py status
```

你看到的是一张实时状态表：每件资产走到哪一步（生成侧 G0–G4 / 绑定侧 U1–U5；旧件仍可能记 S4–S6）、判定是什么、卡在哪条读数上。

![run.py status 的实际输出](docs/assets/quickstart-status.png)

判定栏里的红**不是「模型坏了」**，是「这一关没过的具体读数」——`SPLIT_BLOCKED` 是拆件没过、`DEFORM_FAIL_KNOWN` 是形变超线已知未修。每一条都能顺着 `run.py` 的下一步去查，口径见 [收录标准：四道闸门](#收录标准四道闸门)。

装好 Blender 后想体检整仓：

```bash
python3 _rigcheck/run.py doctor      # 8 项串跑，约 15 秒
```

`doctor` 报红在公开 clone 上是**预期行为**——原因见 [公开 clone 的预期红项](#公开-clone-的预期红项不是仓库坏了)。

### 装 Blender（只有要跑绑定/出图才需要）

`status` / `doctor` / `table` 这些**不需要 Blender**。要跑 gate、出图、形变验收才要。

本仓在 **Blender 5.2 LTS** 上开发和验收（当前基线 5.2.5），4.x 未验证。从 [blender.org/download](https://www.blender.org/download/lts/) 下 Linux x64 / macOS 的压缩包，解压即可，不用安装。

让 `run.py` 找到它，任选一种：

```bash
# ① 环境变量（最稳，也最不容易被别的 Blender 顶掉）
export RIGCHECK_BLENDER=/path/to/blender-5.2.5-linux-x64/blender

# ② 放进 PATH
export PATH="/path/to/blender-5.2.5-linux-x64:$PATH"

# ③ 解压到约定位置（什么都不用设）
#    ~/dev/_tools/blender-5.2.5-linux-x64/blender
```

查找顺序是固定的七级：`RIGCHECK_BLENDER` → `BLENDER_EXE` → `PATH` 里的 `blender` → `~/dev/_tools/blender*` → `~/opt/blender*` → `/opt/blender*` → `/usr/local/bin`·`/snap/bin`。

验证（打出路径就成了）：

```bash
python3 -c "import sys; sys.path.insert(0,'_rigcheck'); import blender_path; print(blender_path.find())"
```

`SystemExit: 找不到 blender` 说明七级都没命中——最常断在「解压到了一个不在上面列表里的目录」，回填 `RIGCHECK_BLENDER` 即可。

## 馆藏现状

馆藏以千恋万花系列角色为主，同时收录其他动漫与游戏角色。资产覆盖生成网格、骨骼绑定、形变验收、贴图与动画交付等阶段。

**资产档在独立仓 [`rigcheck-assets`](https://github.com/eghrhegpe/rigcheck-assets)**（本仓只留方法文档）；**权威台账与绑定成品在 [`rigcheck-dist`](https://github.com/eghrhegpe/rigcheck-dist)**
（`docs/740`）。实时状态表由 `run.py status` 推导（见上节）。

## 收录标准：四道闸门

所有完成绑定与动画的资产都按同一口径验收，不用“看起来还行”代替可复核的读数。
注意：能依靠原始立绘跑通**通过智能网格生成单件3D模型**模型，难点在于分件，如果四边面的P键连通不可靠，会大大降低AI绑定权重的可靠性。

| 检查 | 不通过的含义 |
|---|---|
| 结构 | `RIG_NO_SKIN` = 有权重无骨架，引擎里是静态模型 |
| 绑定 | `weighted` < 顶点数 = 权重是空的 |
| 形变 | 单骨 ±45° 超线姿态数 > 0，必须写进 `asset.json` 的 `known_limits` |
| 动作 | 自带动作本身超线 = 权重或关键帧有错 |

主指标是**边长绝对增量 (mm)**，gate = 身高 × 0.9%。数值只认 `blender -b` 无头探针，交付只认 GLB 侧读数。

## 在研技术

收录标准管「什么算过」，这一节管「正在攻什么」。每条背后都有一份证据文档，含读数、反例与复跑命令。

**生成侧几何**

- **四边面蝶形/折叠** — 134 件源件全部带蝶形（中位 37.5 个、92% 是宽 <3mm 的针），能定位到面号、能自动删 29 面 → [844](docs/_archive/844-quad_bowtie_state_2026-12-13.md)
- **拓扑安全守卫** — 检出精度推不出删除安全：全库 3395 个待删面里 98.6% 可删、1.4% 会劈开壳必须拒，未判定面单列不吞，三态覆盖 100% → [845](docs/_archive/845-action_safety_gate_2026-12-13.md)
- **rest 面-面自交** — 一件试点即出 7,367 对严格穿透（≥10mm 506 对），故只出读数、不定阈值 → [719](docs/_archive/719-selfintersection_rest_census_2026-12-02.md)
- **碎片泡沫 vs 连续壳** — 混元直出「读数好看」是因为面被切成 1,437–4,190 个壳，不是几何更干净；两个指标测的不是一回事 → [1191](docs/_archive/1191-fragmentation_vs_continuous_shell_2026-12-08.md)

**测量与参照**

- **没骨架时抓网格立骨 + PMX 参照骨架** — `rig_stub` 五个坑（飞点/轴序/开壳热权/裙摆/转轴）；PMX 只可当躯干+腿模板、同角色同姿月鸢 0.72%H 最稳 → [1200–1202 合卷](docs/_archive/2026-12-10-reference_skeleton_and_pmx.md)、[1085](docs/_archive/1085-pmx_baseline_band_2026-12-08.md)
- **腿比例对账** — 七款 MMD 成品同尺对照，koharu 腿根错位是大腿段短 50mm，不是整条腿短 → [019](docs/_archive/019-leg_proportions_mmd_2026-12-12.md)
- **读数干扰项** — 16 条骗到过我们的坑（读错对象 / 读到旧状态），逐条对齐自动防护 → [843](docs/_archive/843-measurement_confounders_2026-12-09.md)

**绑定与形变**

- **绑定六阶段与判据选择** — 60+ 命令收成一张表，同一问题几把尺子时先查表 → [792](docs/_archive/792-bind_pipeline_sop_2026-12-06.md)、[1031](docs/1031-判据选择表_2026-12-06.md)
- **形变口径的盲区** — 现闸门只有「边长」一条腿；判「通过」的姿态里 4/26 有 >90° 硬折、16/26 面积塌到 <50% → [718](docs/_archive/718-deform_metric_blindspot_bend_collision_2026-12-02.md)
- **形变契约闸** — 用「预测位移 vs 实测位移」一个量替掉逐层巡检（网格/骨骼/组名/摆骨/权重和） → [1173](docs/_archive/1173-bind_contract_gate_2026-12-08.md)
- **裙骨绑定** — 级联探针 → route 诊断 → 按信号选路线，正文只留操作口径 → [2026-12-12-裙骨绑定SOP](docs/2026-12-12-裙骨绑定SOP.md)

**贴图与验收**

- **四边面 UV 三方案** — Tripo atlas 占 80.0% / 圆盘补缝 76.3% / xatlas 56.7%（畸变最低但只占 56.7%）→ [1077](docs/_archive/1077-quad_uv_three_way_2026-12-07.md)
- **截图链对账** — `shots`→`views`→`limbprobe`→`viewcompare`→`shotdiff`→`overlay` 按序跑，才能证明视觉回归和数据是同一件事 → [1100](docs/_archive/1100-visual_proof_chain_2026-12-07.md)

## 如何浏览一件资产

资产档在 `rigcheck-assets` 仓（`<资产名>/`），建议按以下顺序阅读：

1. **`说明.md`** — 制作进度、当前阶段、版本链、已知限制与下一步（按阶段拆两本：生成侧在资源区、绑定侧在成品区）。
2. **`asset.json`** — 权威台账（在成品区）：当前交付文件、骨骼与动画信息、验收读数和限制的机读来源。
3. **`绑定工作区（<生成线>）/`** — 各生成线的最终指针对（`.blend`/GLB，在成品区）。
4. **生成源目录** — 智能网格、高模、贴图，用于对照成品，反查生成端或重绘侧的问题（在资源区）。

过程材料不在资产仓：试验脚本与逐版本试验件在 `rigcheck-binding` 的 `绑定过程石山/`，
冻结分发在 `rigcheck-dist`。目录与命名约定见 [AGENTS.md](AGENTS.md)。

## 项目文档：方法与经验档案

项目文档是资产档案的第二层：**模型说明记录“这一件做了什么”，文档沉淀“下一件怎么做、哪些路已经走过”**。

- **[docs/README.md](docs/README.md)** — 知识库总索引，按用途分流到标准、试验、逐资产报告与教程。
- **[docs/003-PIPELINE.md](docs/_archive/003-PIPELINE.md)** — S0–S6 全流程状态机与阶段推进规则。
- **[docs/002-ASSET_STANDARD.md](docs/002-ASSET_STANDARD.md)** — 面数、骨骼、面骨比预算与交换格式标准。
- **[docs/001-RIGCHECK.md](docs/001-RIGCHECK.md)** — 闸门手册与 `run.py` 子命令说明。
- **[docs/016-tool_index_2026-11-29.md](docs/016-tool_index_2026-11-29.md)** — 工具全景索引。
- **[docs/critiques/README.md](docs/critiques/README.md)** — 审计与质疑台账，保留结论、证据和证伪记录。

## 上游参考项目（`upstream/`，本地素材，未进本库）

本项目的许多方法并非原创：**生成链、贴图路由、拆件思路都借鉴了上游项目**。
它们 clone 在本机 `upstream/` 下（`.gitignore` 已整目录排除，**不随本库分发**），只作对照与参考。
逐条盘点、许可要点与「被哪些文档引用」的统计见 **[docs/735](docs/_archive/735-upstream_inventory_2026-12-02.md)**。

> **2026-12-07 现状**：云主机上没有 `upstream/`（它从不进 git）。能拉到公开仓的已补在
> 与主仓平级的 `../_external_repos/`（Charakuru / voxel-chibi-character / cxp-character-forge /
> virea / arknights-character-console，只读不入库），阅读入口见该目录 `README.md`；
> openagi 用本库 `docs/010`–`014` 代替，DeepSeek_Reset 无公开源。

| 上游项目 | 是什么 | 对本项目的用处 | 许可（要点） |
|---|---|---|---|
| **openagi-tutorials** | OpenAGI 作者五支演示视频的文字底稿 | **参考最深**：已转录成本库 `docs/010`–`014`；「一体生成、分件上色」「UV 岛即部件」等原话来源 | 无 LICENSE，仅文字整理稿 |
| **Charakuru** | AI 角色建模套件（立绘 → VRM，含 Agent Skills） | 部件图 → Tripo 候选 → **部件拆分排序 + UV 恢复** → 重贴图 → 权重迁移 → 摇摆物理 | source-available：商用可，**再分发/集成需事先联系作者** |
| **cxp-character-forge** | 给编码 Agent 的角色制作 skill（DeepSeek 鲸娘真实项目） | **分组件贴图方法表**（Tripo 重贴图 / Codex 投影 / 几何生成 / 平涂）；「头身不要分开生成」 | 无根 LICENSE，上游未声明许可 |
| **virea** | 可验证的具身 Agent 运行时（VRM / VRChat retarget） | 骨架 retarget 数学（Rest 帧、关节层级、旋转约定、根运动）与可检查执行契约 | 代码许可尚未选定 |
| **voxel-chibi-character** | Q 版体素角色技能包（出图 → 建模 → 离线预览页） | 完整体素方案（直方肢体、通用配件件型、表情模板）；Apache-2.0 但**排除角色造型数据** | Apache-2.0（代码） |
| **arknights-character-console** | 明日方舟同人模型本地浏览器控制台 | 「模型条目 / 精确形态 / 人物」三分数据模型 + 单文件离线 HTML 交付形态 | 控制台 MIT；**生成模型 CC BY-NC（非商用）** |
| **DeepSeek_Reset_4K_Lite** | 一个做好的资产实例（`.blend` + `.glb`） | 表情驱动控制器的**实物样张**（0–1 全套表情） | **无授权声明**，仅本地参考 |

> **各上游许可互不相同，且多数不含再分发授权**：本库只引用其**方法与结论**，不搬运其代码、模型或素材；
> 引用他人数值时须标明出处（属**外部实测**，不是本项目读数）。

## 项目组成与本地还原

模型二进制按区分流：**生成源与参考图字节进资源区仓**、**绑定工程 `.blend` 进成品区仓**（均 clone 即得）；glb 等派生产物不入库，按需走 Release（`fetch.py` 取回校验）；过程石山与 `.work` 不进 git，由 `backup_manifest.sha256` 留文件 sha 指纹。普通浏览者只需阅读本页与各资产 `说明.md`，无需搭建本地环境。

**六仓协同**：文档/账/料/工具/资源/成品各归其位（`docs/740`）。
本仓现只收**方法文档**——资产账在资源区 `rigcheck-assets`，成品与权威台账在成品区 `rigcheck-dist`。

| 仓库 | 装什么 | 地址 |
|---|---|---|
| **本仓库**（`AI-3d-model-library`） | 方法文档 `docs/`、入口规则 `AGENTS.md`（资产账已迁出） | https://github.com/eghrhegpe/AI-3d-model-library |
| **资源区**（`rigcheck-assets`） | **资产根（生成侧）**：参考图、生成源（含模型字节，clone 即得）、G0–G4 日记（旧生成编号已退役；不变量层） | https://github.com/eghrhegpe/rigcheck-assets |
| **成品区**（`rigcheck-dist`） | **绑定成品**：绑定工程 `.blend`（骨架/权重/修改器）、权威台账 `asset.json`、绑定侧日记同址（U1–U5 + S6；旧件 S4–S6）（clone 即得）；glb 等派生产物不入库，按需挂 Release | https://github.com/eghrhegpe/rigcheck-dist |
| **工具链仓库**（`rigcheck-tools`） | `_rigcheck/` 全部脚本（探针 / 闸门 / `run.py` 编排），**纯代码**，不收读数 | https://github.com/eghrhegpe/rigcheck-tools |
| **账仓**（`rigcheck-data`） | `_rigcheck/reports/` 的读数与台账（`status.json`、`critique/`、`uv/`、`backup_manifest.sha256`） | https://github.com/eghrhegpe/rigcheck-data |
| **绑定工作区**（`rigcheck-binding`） | 绑定过程石山：大字节排除、试验脚本 `*.py`+`*.md` 收编进 git | https://github.com/eghrhegpe/rigcheck-binding |

> **表外例外**：`bind-studio/` 是主仓内的绑定工作室（只跟踪 `README.md`、`SOURCES.json`；WIP `.blend` 不入库，T-pose 种子件在 `rigcheck-dist/_seed/`）；`rigcheck-dist` 保留 `fetch.py` / `pack_stage.py` 两个发布通道脚本；`_rigcheck/reports` 保留少量可复现分析脚本。细节见 `REPO_MAP.md` §二。

本地开发时，按目录语义克隆到对应位置。**两种布局工具都认**（`auto_bind_root` 同时探测兄弟目录 `../rigcheck-*` 与子目录 `rigcheck-*/`，见 `_rigcheck/rigcheck_util.py`）——照哪种 clone 都跑得起来，别混着放：

**布局 A（平级，公开读者推荐）**——资源区/成品区/绑定工作区与主仓平级，`git clone` 到主仓外（工具仓与账仓按下面命令嵌在主仓内）：

```bash
git clone https://github.com/eghrhegpe/AI-3d-model-library.git
cd AI-3d-model-library
git clone https://github.com/eghrhegpe/rigcheck-tools.git _rigcheck
git clone https://github.com/eghrhegpe/rigcheck-data.git  _rigcheck/reports
# 资源区、成品区与工作区 clone 到主仓**平级**目录：
git clone https://github.com/eghrhegpe/rigcheck-assets.git ../rigcheck-assets
git clone https://github.com/eghrhegpe/rigcheck-dist.git   ../rigcheck-dist
git clone https://github.com/eghrhegpe/rigcheck-binding.git ../rigcheck-binding
```

**布局 B（嵌套，本机开发现用）**——五个独立仓全部 clone 进主仓内当子目录（`assets-3d-model/rigcheck-*`，含 `_rigcheck` 与 `_rigcheck/reports`）。
两种布局 `status`/`brief`/`deliver` 都按仓根自动发现，不受影响；**同一批仓选一种放，别一半平级一半嵌套**（会让 `auto_bind_root` 的探测结果因 root 不同而漂）。

`rigcheck-assets` 仓根即资产根，工具链直接以它为工作目录跑 `status`：

```bash
cd ../rigcheck-assets          # 布局 A；布局 B 用 cd rigcheck-assets
git clone https://github.com/eghrhegpe/rigcheck-tools.git _rigcheck
python _rigcheck/run.py status
```

根 `.gitignore` 已把 `_rigcheck/` 及其下的 `reports/` 排除出本仓库，两个嵌套仓库都不会被误提交。

克隆完成后，在本仓和工具仓各启用一次版本化 hooks（不随 clone 自动生效）：

```bash
git config core.hooksPath .githooks
git -C _rigcheck config core.hooksPath .githooks
```

## 公开 clone 的预期红项（不是仓库坏了）

公开 clone 里生成源与参考图在资源区仓、绑定工程 `.blend` 在成品区仓，均随 clone 到位；glb 等派生产物按需走 Release（`fetch.py` 取回前不在盘）、`.work/` 与石山大字节不进 git，「料」（探针可重跑的 png/dump）按账/料分治也不进任何库。
因此 `run.py doctor` 在未取回成品字节的 clone 上有四项**结构性红**：

| 检查 | 红在哪 | 性质 |
|---|---|---|
| `status` / `docslint` | `DELIVERABLE_MISSING`、目录表指向的 `.blend/.glb` 不在盘 | `.blend` 缺失=字节真丢/装错（已入库仓，不属预期）；glb 缺席=派生产物未取回 |
| `table` | 三角面数、动作段数等「二进制派生事实」算不出 | 同上 |
| `critique` | 台账证据指向被 ignore 的料 | 账/料分治 |

这些红与真回归混在一起时，闸门就没有信号。所以有专门的**公开形态判据**：

```bash
python _rigcheck/run.py doctor --public
```

它把**已登记**的缺件条降级成 `·` 并标注 `[public] 预期缺件：原因`，单列豁免数量；
**没登记的 red 一律照红**——例如文档编号缺失、跨仓引用断裂，以及账仓没 clone 到位时的
「真源塌缩」（那是装错，不是缺件）。判据放宽到「已知缺件」，不放宽到「所有红」。

口径与实测边界见 [docs/143](docs/_archive/gen-2/143-distribution_test_2026-11-30.md)；
`backup_manifest.sha256` 记不进 git 的大文件（石山/`.work`）文件 sha 指纹，公开 clone 上按仓内容多为查无此行，属预期（复原靠资源区/成品区 clone、glb 按需 Release + 本清单校验）。

## 目录约定

```
AI-3d-model-library/          ← 本仓库（方法文档）
├─ AGENTS.md                  ← AI 协作入口与项目规则
├─ README.md                  ← 本文件：档案馆介绍与浏览入口
├─ docs/                      ← 项目知识库（索引 docs/README.md）
├─ _animlib/                  ← Tripo 库存动画固化区：`catalog.md` 进库，`clips/`+`src/` 本机本地不可再生（换机先确认在盘；见 docs/README 库存动画条）
├─ _rigcheck/                 ← 嵌套仓库（clone 自 rigcheck-tools）：脚本 + reports/ 读数
└─ rigcheck-*/                ← 其余三仓（资源区/绑定工作区/成品区，各自独立 git；平级或嵌套见上方「布局 A/B」——本行画的是平级形态，嵌套时它们落在 AI-3d-model-library/ 内；连同工具仓/账仓共五个独立仓）

rigcheck-assets/              ← 资源区（独立，仓根=资产生成侧根）
├─ <资产名>/                  ← 说明.md（G0–G4）+ 参考图/ + 生成源（来源）/
└─ README.md                  ← 权威 asset.json 在成品区 rigcheck-dist（docs/740 日记拆书）

rigcheck-tools/               ← 工具链仓库（独立）
├─ run.py                     ← 出库 / 闸门 / 预算 / brief / shots / overlay / docslint 编排入口
├─ *.py                       ← 探针与工具（见 docs/016-tool_index）
└─ reports/                   ← *.json 读数 + *.png 渲染（不进主仓库）

rigcheck-binding/             ← 绑定工作区（独立）：石山大字节排除、试验脚本收编
└─ <资产>/<服装>/绑定过程石山/ ← 试验脚本、dbg_*、逐版本试验件（大字节不进 git）

rigcheck-dist/                ← 成品区（独立）：权威 asset.json + 绑定侧日记（U1–U5 + S6；旧件 S4–S6）+ 绑定成品目录
├─ <资产>/asset.json          ← 权威台账（status/brief 从它取数）
└─ <资产>/<服装>/绑定工作区（<生成线>）/ ← `.blend` 入 git（clone 即得）；glb 派生产物按需挂 Release / 从 blend 重建
```

`_rigcheck/` 下的探针与工具清单见 `docs/016-tool_index`（条数随表更新，不在这里另存一份）。

## 一条命令出库

```bash
python _rigcheck/run.py deliver --asset ch_x --blend x.blend --glb x.glb --out rigcheck-dist/ch_x/asset.json --poses
```

`--poses` **必带**（否则形变步只跑 `.blend` 侧、Rigify 约束挡住时空跑判过，正是「`.blend` ≠ GLB」要防的事）。
不合格但不知原因：`run.py audit` / `run.py where`；全树状态刷新：`run.py status`；提交前体检：`run.py doctor`。
重跑会洗掉 `known_limits`、`--gate` 必须指向当前 GLB 等坑，见 [AGENTS.md](AGENTS.md) 出库节。

## 许可与边界

**代码**：工具链在 `_rigcheck`（独立仓），用 [MIT](https://github.com/eghrhegpe/rigcheck-tools/blob/master/LICENSE)——可商用、可修改、可再分发，保留版权声明即可。

**文档与台账**：本仓是「方法与读数」的档案馆，引用其中的结论、表格与截图请注明出处；本仓本身未另外声明 CC 协议。

**角色资产**：模型、贴图与绑定工程里的角色版权归原 IP 方，本仓**不授予**任何再分发或商用权利；它们是研究「AI 生成 → 重绑骨 → 可复核读数」这条管线的样本，不是可自由使用的素材。上游项目许可盘点见 [docs/735](docs/_archive/735-upstream_inventory_2026-12-02.md)。

## AI 协作入口

**给 agent 看的（人请跳过）**：

> **开工第一读（按序）：**
> ① `.agents/skills/3d-asset-pipeline/SKILL.md` —— 项目级 skill，判阶段、给命令、按一层 references 直达 `docs/`（隐藏目录，直接 Read；`3d-asset-pipeline` 管全流程、`rig-binding` 管绑骨与闸门）；
> ② [REPO_MAP.md](REPO_MAP.md) —— 六仓落点表；
> ③ [AGENTS.md](AGENTS.md) —— always-on 硬规矩与快速上手表。
>
`REPO_MAP.md` 管六仓落点：工程源只认 `.blend`，glb 是派生产物不入库，提交前 `git check-ignore` 自检——模型字节提交到主仓必被忽略，先看那一页再动手。

AI 执行交付任务前，先读 **[AGENTS.md](AGENTS.md)**，再按 **[docs/README.md](docs/README.md)** 的进门顺序定位证据。
普通浏览与项目了解无需阅读上述工程规则。
