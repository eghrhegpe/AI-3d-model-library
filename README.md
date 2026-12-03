# AI 3D 角色资产档案馆

这里收录用 AI（Tripo / 混元 / WorkBuddy）生成、在本机 Blender 5.2 中完成重绑骨与动画重定向的二次元角色资产。
每件资产以 **GLB + `.blend` 模型、`asset.json` 机读档案、`说明.md` 制作记录** 共同归档，
并保留从原始立绘、生成网格到绑定成品的过程材料。

**这里保存的不只是模型，还有可复用的制作经验**：成功路线、失败试验、判据与工具都沉淀在项目文档中。
项目灵感来自AI对抗赛，各语言模型能否在视觉能力有限的情况下，纯靠算法，协作跑通3D绑定全流程呢,待本仓库慢慢开发。

## 馆藏现状

馆藏以千恋万花系列角色为主，同时收录其他动漫与游戏角色。资产覆盖生成网格、骨骼绑定、形变验收、贴图与动画交付等阶段。

> **以下为六仓迁移（2026-12-03）前的历史快照，不再由 `table --write` 刷新**——
> 资产账已迁至独立仓 `rigcheck-assets`（`.invar-only` 层），其 `README.md` 维护实时状态。
> 本表仅供历史对照，新增资产请以 `rigcheck-assets` 为准。

| 资产 | 状态 | 三角面 | 骨数 | 交付 GLB 指针 |
|---|---|---|---|---|
| 千恋万花-丛雨 | PASS_WITH_LIMITS | 49,777 | 73 | `congyu_sym_animated.glb` |
| 千恋万花-常陆茉子 | PASS_WITH_LIMITS | 49,890 | 73 | `matsuri_tripo_animated.glb` |
| 千恋万花-朝武芳乃 | PASS_WITH_LIMITS | 48,512 | 73 | `fangnai_sym_animated.glb` |
| 千恋万花-蕾娜 | 未出库 | 59,854 | — | — |
| 千恋万花-鞍马小春 | BLOCKED | 59,968 | 73 | `koharu_sym_animated.glb` |
| 千恋万花-马庭芦花 | PASS_WITH_LIMITS | 52,158 | 73 | `luhua_sym_animated.glb` |
| 战舰少女-独角兽 | PASS_WITH_LIMITS | 45,824 | 73 | `unicorn_tripo_animated.glb` |
| 樱花云-所长 | 未出库 | 59,938 | — | — |
| 永不枯萎的世界与终焉之花-莲 | PASS_WITH_LIMITS | 48,248 | 73 | `lian_tri_atlas_animated.glb` |
| 碧蓝航线-独角兽 | PASS_WITH_LIMITS | 51,239 | 73 | `unicorn_animated.glb` |
| 闪耀星骑士-百可花 | 未出库 | 59,996 | — | — |
| 闪耀星骑士-静羽-心愿 | 未出库 | 54,648 | — | — |

`PASS_WITH_LIMITS` = 过闸门但存在写进 `asset.json.known_limits` 的已知形变限制（多为躯干骨 ±45° 的几何必然）。
「未出库」= 有生成件但尚未过闸门 / 未生成 `asset.json`。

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

## 如何浏览一件资产

资产档已迁至 `rigcheck-assets` 仓（`<资产名>/`），建议按以下顺序阅读：

1. **`说明.md`** — 制作进度、当前阶段、版本链、已知限制与下一步。
2. **`asset.json`** — 当前交付文件、骨骼与动画信息、验收读数和限制的机读来源。
3. **`绑定工作区（<生成线>）/`** — 各生成线的最终指针对（`.blend`/GLB）。
4. **生成源目录** — 智能网格、高模、贴图，用于对照成品，反查生成端或重绘侧的问题。

过程材料不在资产仓：试验脚本与逐版本试验件在 `rigcheck-binding` 的 `绑定过程石山/`，
冻结分发在 `rigcheck-dist`。目录与命名约定见 [AGENTS.md](AGENTS.md)。

## 项目文档：方法与经验档案

项目文档是资产档案的第二层：**模型说明记录“这一件做了什么”，文档沉淀“下一件怎么做、哪些路已经走过”**。

- **[docs/README.md](docs/README.md)** — 知识库总索引，按用途分流到标准、试验、逐资产报告与教程。
- **[docs/003-PIPELINE.md](docs/003-PIPELINE.md)** — S0–S6 全流程状态机与阶段推进规则。
- **[docs/002-ASSET_STANDARD.md](docs/002-ASSET_STANDARD.md)** — 面数、骨骼、面骨比预算与交换格式标准。
- **[docs/001-RIGCHECK.md](docs/001-RIGCHECK.md)** — 闸门手册与 `run.py` 子命令说明。
- **[docs/016-tool_index_2026-11-29.md](docs/016-tool_index_2026-11-29.md)** — 工具全景索引。
- **[docs/critiques/README.md](docs/critiques/README.md)** — 审计与质疑台账，保留结论、证据和证伪记录。

## 上游参考项目（`upstream/`，本地素材，未进本库）

本项目的许多方法并非原创：**生成链、贴图路由、拆件思路都借鉴了上游项目**。
它们 clone 在本机 `upstream/` 下（`.gitignore` 已整目录排除，**不随本库分发**），只作对照与参考。
逐条盘点、许可要点与「被哪些文档引用」的统计见 **[docs/735](docs/735-upstream_inventory_2026-12-02.md)**。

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

模型二进制较大，不进入 Git；文档、资产元数据、工具链与读数分仓管理。普通浏览者只需阅读本页与各资产 `说明.md`，无需搭建本地环境。

**六仓协同**（2026-12-03 定稿）：文档/账/料/工具/不变量/分发各归其位。
本仓现只收**方法文档**——资产账已迁 `rigcheck-assets`，模型与工作区不进任何 git。

| 仓库 | 装什么 | 地址 |
|---|---|---|
| **本仓库**（`AI-3d-model-library`） | 方法文档 `docs/`、入口规则 `AGENTS.md`（资产账已迁出，下方表格为历史快照） | https://github.com/eghrhegpe/AI-3d-model-library |
| **资产仓**（`rigcheck-assets`） | **资产根**：参考图、生成源、每资产 `asset.json` + `说明.md`（不变量层，`.invar-only`） | https://github.com/eghrhegpe/rigcheck-assets |
| **工具链仓库**（`rigcheck-tools`） | `_rigcheck/` 全部脚本（探针 / 闸门 / `run.py` 编排），**纯代码**，不收读数 | https://github.com/eghrhegpe/rigcheck-tools |
| **账仓**（`rigcheck-data`） | `_rigcheck/reports/` 的读数与台账（`status.json`、`critique/`、`uv/`、`backup_manifest.sha256`） | https://github.com/eghrhegpe/rigcheck-data |
| **绑定工作区**（`rigcheck-binding`） | 绑定过程件与试验脚本（`绑定过程石山/`），本地石山不上云端 | https://github.com/eghrhegpe/rigcheck-binding |
| **分发仓**（`rigcheck-dist`） | 冻结层分发：清单在 git、字节在 Release（参考图/生成源/UV；成品不进） | https://github.com/eghrhegpe/rigcheck-dist |

本地开发时，按目录语义克隆到对应位置（资产仓是独立根，不嵌套）：

```bash
git clone https://github.com/eghrhegpe/AI-3d-model-library.git
cd AI-3d-model-library
git clone https://github.com/eghrhegpe/rigcheck-tools.git _rigcheck
git clone https://github.com/eghrhegpe/rigcheck-data.git  _rigcheck/reports
# 资产仓与工作区单独 clone（与主仓平级）：
git clone https://github.com/eghrhegpe/rigcheck-assets.git ../rigcheck-assets
git clone https://github.com/eghrhegpe/rigcheck-binding.git ../rigcheck-binding
```

`rigcheck-assets` 仓根即资产根，工具链直接以它为工作目录跑 `status`：

```bash
cd ../rigcheck-assets
git clone https://github.com/eghrhegpe/rigcheck-tools.git _rigcheck
python _rigcheck/run.py status
```

```bash
git clone https://github.com/eghrhegpe/AI-3d-model-library.git
cd AI-3d-model-library
git clone https://github.com/eghrhegpe/rigcheck-tools.git _rigcheck
git clone https://github.com/eghrhegpe/rigcheck-data.git  _rigcheck/reports
```

根 `.gitignore` 已把 `_rigcheck/` 排除出本仓库，所以两个嵌套仓库都不会被误提交。

## 公开 clone 的预期红项（不是仓库坏了）

公开 clone 里没有模型二进制与 `.work/`，「料」（探针可重跑的 png/dump）按账/料分治也不进任何库。
因此 `run.py doctor` 在无件 clone 上有四项**结构性红**：

| 检查 | 红在哪 | 性质 |
|---|---|---|
| `status` / `docslint` | `DELIVERABLE_MISSING`、目录表指向的 `.blend/.glb` 不在盘 | 二进制不进库 |
| `table` | 三角面数、动作段数等「二进制派生事实」算不出 | 同上 |
| `critique` | 台账证据指向被 ignore 的料 | 账/料分治 |

这些红与真回归混在一起时，闸门就没有信号。所以有专门的**公开形态判据**：

```bash
python _rigcheck/run.py doctor --public
```

它把**已登记**的缺件条降级成 `·` 并标注 `[public] 预期缺件：原因`，单列豁免数量；
**没登记的 red 一律照红**——例如文档编号缺失、跨仓引用断裂，以及账仓没 clone 到位时的
「真源塌缩」（那是装错，不是缺件）。判据放宽到「已知缺件」，不放宽到「所有红」。

口径与实测边界见 [docs/143](docs/143-distribution_test_2026-11-30.md)；
`backup_manifest.sha256` 在公开 clone 上为 0 行属预期（模型不进库，复原只在作者备份盘）。

## 目录约定

```
AI-3d-model-library/          ← 本仓库（方法文档）
├─ AGENTS.md                  ← AI 协作入口与项目规则
├─ README.md                  ← 本文件：档案馆介绍与浏览入口
├─ docs/                      ← 项目知识库（索引 docs/README.md）
├─ _rigcheck/                 ← 嵌套仓库（clone 自 rigcheck-tools）：脚本 + reports/ 读数
└─ rigcheck-*/                ← 其余四仓（各自独立 git，与主仓平级 clone 或平级目录均可）

rigcheck-assets/              ← 资产仓（独立，仓根=资产根）
├─ <资产名>/                  ← asset.json + 说明.md + 参考图/ + 生成源（来源）/
└─ README.md                  ← 实时资产状态表（本仓 README 那张表已冻结为历史快照）

rigcheck-tools/               ← 工具链仓库（独立）
├─ run.py                     ← 出库 / 闸门 / 预算 / brief / shots / overlay / docslint 编排入口
├─ *.py                       ← 探针与工具（见 docs/016-tool_index）
└─ reports/                   ← *.json 读数 + *.png 渲染（不进主仓库）

rigcheck-binding/             ← 绑定工作区（独立，本地石山不上云端）
└─ <资产>/<服装>/绑定过程石山/ ← 试验脚本、dbg_*、逐版本试验件（不进 git）

rigcheck-dist/                ← 分发仓（独立）：冻结层清单 + fetch.py，字节在 Release
```

`_rigcheck/` 下共 <!--auto:tool-count-short-->198<!--/auto--> 个探针与工具（清单见 `docs/016-tool_index`）。

## 一条命令出库

```bash
python _rigcheck/run.py deliver --asset ch_x --blend x.blend --glb x.glb --out 资产目录/asset.json --poses
```

`--poses` **必带**（否则形变步只跑 `.blend` 侧、Rigify 约束挡住时空跑判过，正是「`.blend` ≠ GLB」要防的事）。
不合格但不知原因：`run.py audit` / `run.py where`；全树状态刷新：`run.py status`；提交前体检：`run.py doctor`。
重跑会洗掉 `known_limits`、`--gate` 必须指向当前 GLB 等坑，见 [AGENTS.md](AGENTS.md) 出库节。

## AI 协作入口

AI 执行交付任务前，先读 **[AGENTS.md](AGENTS.md)**，再按 **[docs/README.md](docs/README.md)** 的进门顺序定位证据。
普通浏览与项目了解无需阅读上述工程规则。
