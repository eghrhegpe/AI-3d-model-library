# 2026-12-08 · 截图代码大收敛：65 个入口 → 1 台相机

> 一句话：不重构脚本，重构「截图」这件事的单位——把「脚本 = 一次出图」换成「spec = 一个镜头」，65 个入口塌成 1 个引擎 + 5 类能力，15,378 行砍到约 3,100 行（1/5），而闸数与判据一个不降。
> 服役：现役
> 来源：本机实测 2026-12-08（`loc_budget.py freeze` 冻结 72 文件 15,378 行、`refgraph.py` 反向引用图、33 处 `bpy.ops.render.render`、20 处自建相机、17 处 PIL 拼图、140 处 argv 解析、14 天 churn）+ `docs/1164` / `1165` / `1166` / `1126` §13.26
> 状态：2026-12-08 建；T0 工具已落地（`loc_budget` / `refgraph` / `shot_ssim`），T6 已出 vertical slice（`shot.py` + `shot_engine.py` + 1 份 spec），见 §11

## 1 口径：什么算「截图代码」，1/5 怎么算

- **计入**：出图、拼图、比对、基线、截图布局、截图清单（生产代码及其单测）。
- **暂不计入**：viewer 前端（`viewer_serve.py` 2,748 行 等）——它的单位是「一次交互会话」，不是「一次出图」，套进镜头模型只会造出无法归类的例外。但**不给它无限期豁免**：出现下列任一信号即强制立独立计划（前端组件化/API 化，不用截图引擎的逻辑）：
  - `viewer_serve.py` 突破 3,000 行；或
  - viewer 相关文件 14 天 churn 出现单文件 ≥15 次（补丁式生长的阈值，当前 `viewer_serve` 12 次已在警戒线内）。
- **实测账**：`loc_budget.py freeze` 冻结 **72 文件 15,378 行**（生产 12,730 / 单测 2,648）——比手数多出 6 个文件、45 行，是正则把 `asset_facing_sheets`、`_bpy_piece` 这类间接出图件也收了进来，宁可多算不可漏算。
- **目标**：**≤3,100 行**（1/5，容差 ±10%），且**闸数不降**——1166 的 4 道闸、1121 的 C0–C6、1166 的 2 套触边口径，一条都不许少。

## 2 现状读数（全部现场量，不引旧账）

| 指标 | 读数 | 含义 |
|---|---|---|
| 生产 LOC / 文件 | 12,501 / 43 | 单文件平均 291 行，最热 2,748（viewer） |
| `bpy.ops.render.render` 直接调用 | **33 处 / 25 文件** | 1166 自陈 38 处未接 `render_to`，实测对得上 |
| 自建相机（绕过 `create_ortho_cam`） | **20 处** | 1164 说「2 处」已被 1165 修正，实际面更宽 |
| PIL 拼图（`Image.new`/`paste`） | **17 文件** | 4 套格子逻辑各写各的标题/行高/边距 |
| `sys.argv` / argparse 分散解析 | **140 处** | 每个入口自带一套参数解析与路径推断 |
| 被引用 ≤5 次的脚本 | **37 个 / 6,270 行**（`refgraph.py` 实测：DEAD 14 个 / 1,859 行，SEMI 23 个 / 4,411 行） | 占生产截图代码 49%——这是 T1 的删除池，不是全部都能删（见 §6） |
| 14 天 churn | `view_selfcheck` 21 次、`shot_turnaround` 12、`shotlib` 11、`view_compare` 4 | 热点=补丁式生长，谁出问题谁加一层 |
| 截图簇 gate 覆盖 | 4 道闸只守在 `render_to` 与 `shot_base` | 33 个直渲点全在闸外 |

## 3 三种结构性税（砍代码要砍税，不是砍功能）

1. **启动税**：一次 Blender boot 8–15 s；一个资产跑「三视图 + 姿态 + 贴图对照」要起 3–6 个进程，65 个入口就是 65 份 boot + 65 份 argparse + 65 份路径推断。
2. **口径税**：同一件事有 2–4 个实现——取景已从 3 套收到 1 套（1165），但拼图仍是 4 套、manifest 有 3 个写点、触边有 2 套合法口径需换算、空图守门只覆盖 1 条出口。
3. **入口税**：使用者和 agent 都得先知道「该跑哪个脚本」。1164 自己写的结论就是「丰富过头了」——65 个脚本不是能力，是检索成本。

## 4 大统一模型：Shot = Spec + Engine + CAS + Metrics + Sheet

### 4.1 镜头即数据（Shot-as-Data）

每个旧脚本塌成一份 **15–30 行 spec**（`shots/specs/<line>/<shot>.yaml`），schema 固定九键：

```yaml
asset: rigcheck-dist/碧蓝航线-独角兽
views: [front, right]          # 经 view_contract 清洗
framing: body                 # body | head | closeup | custom
shading: gray                 # gray(Workbench) | tex(EEVEE) | cel
pose: rest                    # rest | file:poses/A3.json
labels: "{view}"              # 格子标题模板
output: reports/shots/{asset}
gates: [blank, crop, selfcheck]
```

- 收益：19 个出图 CLI 变成 19 份 spec；新需求 = 加一份 spec，不是加一个脚本。
- 风险：诊断类脚本（探针、单骨定位）天生不适合 spec —— 留 `probe` 逃生舱，不硬套。

### 4.2 一台相机（One Camera）

唯一出图出口：`scene.build(spec) → frame(spec) → render_to(scene, path)`。**33 处直渲 → 0，20 处自建相机 → 0。**

三种运行形态，同一份引擎：

| 形态 | 用途 | 关键点 |
|---|---|---|
| `single` | 单镜头，替代旧 CLI | 与旧脚本同机位，可逐像素比 |
| `batch` | 一个资产一场戏（多视角 × 多姿态） | 一次 boot 渲 N 张，启动税 65→1 |
| `shadow` | 新旧并排跑同一 spec | 仅用于「删旧代码的许可证」 |

### 4.3 截图内容寻址（Shot CAS）

图名 = `hash(spec ⊕ asset_sha ⊕ engine_ver)`，旁边挂 `*.meta.json`（读数、gate 结果、时间）。

- 基线从「冻结副本 + 指纹」变成「指针」：`shot_base`(296) + `shot_track`(241) + `shot_audit`(195) = **732 行 → 约 200 行**。
- 「基线被手改」这类问题在 CAS 下不存在——改内容就换 hash，指针自然指不回。
- 代价：磁盘。只对冻结基线保留像素，诊断图 7 天 TTL。

### 4.4 判据插件（Metrics Registry）

`view_selfcheck`(886) / `shot_diff`(310) / `view_compare`(356) / `ref_overlay`(707) 本质都是「两张图/两张 mask 比」。抽 6 个纯函数：

`blank` / `coverage` / `edge_touch` / `iou` / `diff_map`（ΔE、SSIM、可换算 mm²）/ `label_match`

- gate 只负责编排（先 L0 后 L1、先自检后冻指纹），指标只负责算。
- 触边两套口径**不合并**（1166 §3 已钉住），在 registry 里做「同一行两列 + 换算断言」，而不是各写一份。

### 4.5 一张表（Sheet as Layout）

拼图不再是独立脚本，而是引擎的输出格式：`rows = pose/状态，cols = view，label = spec.labels`。
`contact_sheet`(178) + `preview_sheet`(91) + `legend_render` 的拼图段 + `pose_shot` 的格子段 → **1 个 sheet writer，约 120 行**。

### 4.6 三个增强（按收益排，可分批上）

1. **`renderd` 常驻渲染器**：一个 Blender 进程 + 本地 socket 接 spec，job 级 `read_factory_settings` 清状态。批量 50 张的 boot 从 50 次降到 1 次。
2. **影子对照（shadow）**：旧脚本与新引擎同机位各出一张，`SSIM ≥ 0.999` 且 `ΔE ≤ 0.5` 才允许删旧。这是删代码的**唯一许可证**，不是「看起来一样」。**许可证只在同一引擎版本内有效**：Blender 升级、渲染引擎版本变化造成的差异记为「行为差异已记录」，不构成跨版本删除许可——否则每次升级 Blender，旧代码都会因「跨版本不可能 SSIM 0.999」而永远删不掉。
3. **截图税仪表盘**：每次 batch 记 boot / render / gate 三段耗时与「闸外直渲数」，让「下一刀砍哪」有数，而不是凭印象。

### 4.7 删除预算制（1 进 4 出）

`loc_budget --cluster shots` 断言截图簇 ≤3,100 行，超出即红；每批提交附「删/增」两列。1/5 是**预算**，不是口号——没有预算的收敛会在第三周反弹。

## 5 预算表（现在 → 目标，按 `configs/shot_cluster.json` 实测分桶，合计对得上）

| 簇 | 现在（文件 / 行） | 目标 | 手法 |
|---|---|---|---|
| 出图入口 | 26 / **8,407** | 600 | 19 CLI 整体删除，换成 1 CLI + spec + 3 shim |
| 底座 / 口径 | 5 / **1,226** | 1,000 | `shot_util` 并入 `shotlib`；`view_contract` 由 schema 生成 |
| 判定 / 基线 | 5 / **1,928** | 550 | CAS 200 + metrics 250 + gate 编排 100 |
| 拼图 | 3 / **310** | 120 | 1 个 sheet writer |
| 布局 / 迁移 / 清单 | 8 / **859** | 100 | 删迁移/回填/审计；只留 1 个 layout 校验 |
| 单测 | 25 / **2,648** | 730 | 每闸 1 快照 + 每指标 2 单测，不按行数对齐 |
| **合计** | **72 / 15,378** | **≈3,100** | **−12,278，正好 1/5** |

**统计口径（拍板，别再改）**：行数预算**只算 `.py` 物理行**；fixture / JSON / YAML 数据文件不计入行数。为防止用数据文件绕过代码预算，fixture 单独设上限 **≤350 组**（`loc_budget.py --check` 会一起判）。

**提交纪律（双仓）**：主仓 `AI-3d-model-library` 只动 `docs/`；代码落嵌套仓 `_rigcheck`（独立 git 仓，当前 ahead 149）。每个 T 批次产出**两个独立提交**（docs + 代码），body 互相引用对方 commit hash；**禁止**把两个仓的改动混进一个提交——这是「56 文件标题写 docs」那条教训的直接延续，不写死，T2 出口收口时一定重演。

## 6 梯次（8 批，每批独立可回退；删减合计 = −12,278）

| 批 | 动作 | 行数变化 | 验收 | 回滚 |
|---|---|---|---|---|
| **T0 快照** | golden fixture（资产 × 机位 × 期望 JSON/图指纹）+ `refgraph` + `loc_budget` 基线 + `shot_ssim` | 0 改（工具另计） | fixture 全绿；基线落盘 | 无（只读） |
| **T1 删除** | 布局/迁移/清单 8 件 → 留 1；从 `refgraph` 的 ≤5 引用件里删被 spec 覆盖的出图件 | **−2,000**（layout −759 / shoot −1,241） | 全测试绿；三视图逐像素不变 | `git revert` 单提交 |
| **T2 出口收口** | 33 处直渲 → `render_to`；20 处自建相机 → `create_ortho_cam`；`shot_util` 并入 `shotlib` | **−226**（底座 1,226→1,000） | 空图 0 次、裁边 0 次、图差 ≤1 LSB | 按脚本分组提交，可单组回滚 |
| **T3 拼图统一** | 3 件拼图 → sheet writer；标题模板进 spec | **−190**（310→120） | 同索引同图，只允许文字位置差 | 保留旧 writer 一版 |
| **T4 判据插件** | `view_selfcheck` 拆 metrics；`shot_diff`/`view_compare` 复用 | **−646**（judge 1,928→1,282） | C0–C6 与 4 道闸逐条跑通，判词不变 | 旧 gate 入口保留只读 |
| **T5 CAS 基线** | `shot_base`/`shot_track`/`shot_audit` → 指针 + meta | **−732**（1,282→550） | 故意手改基线必须报红（负向测试） | 旧基线目录只读保留一轮 |
| **T6 spec 引擎** | 19 CLI → 1 CLI；旧脚本进 `legacy/` | **−6,566**（shoot 7,166→600） | shadow 过线；`shot.py selftest` 断言 `--spec` 非必填 | 旧 CLI 保留一个发布周期 |
| **T7 单测重写** | 单测随实现重写，覆盖不随行数降 | **−1,918**（2,648→730） | 每闸有快照、每指标有 2 条负向 | 旧测试逐批替换 |

算术校验：`2,000 + 226 + 190 + 646 + 732 + 6,566 + 1,918 = 12,278`；`15,378 − 12,278 = 3,100`。新增代码（引擎/spec/sheet/metrics/meta）**已含在各簇目标内**，不额外加预算——否则「收敛」会被新栈自己的体积吃掉。

## 7 验证真实性（不靠「感觉更整齐」）

1. **快照**：每组 fixture 的 PNG 与 JSON 都落指纹；像素 `SSIM ≥ 0.999` 或 `ΔE ≤ 0.5`，JSON 做字段级 diff。
2. **同机位**：shadow 模式两版共用同一 `create_ortho_cam` 参数；差异必须分类为「允许（抗锯齿/采样）」或「禁止（构图/裁边/朝向）」——禁止项出现即该批不算过。**同版本内**比对；跨版本只记差异、不发许可证。
3. **门禁回归**：`run.py tests` 全绿；`doctor` 红项不增；`docslint` 不增。
4. **预算断言**：每批结束跑 `loc_budget.py --check`，超预算即 FAIL，不进下一批。
5. **入口税断言**：`shot.py selftest` 必须 PASS——全仓唯一入口的必填参数里不允许出现任何 spec 路径；`--spec` 只作单镜头覆盖。
6. **负向测试**：故意造空图、裁边图、手改基线，新栈必须照样拦——只测「通过」等于没测。

## 8 不做什么（防止收敛变成第四套口径）

- 不把绑定/几何算法搬进截图栈，只调用。
- **不给诊断脚本无限配额**：`probe` 是**有上限的小集合**——**≤5 个文件、≤300 行**。准入判据只有一条：这份诊断能不能用「一份 spec + 一个 gate」复现？能→删；不能→才进 probe。超限不是「再加一个 probe」，而是「spec 没覆盖到位，回头补 spec 或补 gate」。`guard=False` / `--no-selfcheck` 仍保留（1166 §4 的设计界限，不是逃生舱）。
- 不动 `_archive`、不动 viewer 前端（触发阈值见 §1）。
- 不做「自动生成 spec」的黑盒：spec 人写、人 review，模板 ≤30 行。

## 9 风险与失败预案

| 风险 | 触发信号 | 预案 |
|---|---|---|
| `renderd` 状态污染 | 批量中第 N 张与单跑差 >1 LSB | 每 job `read_factory_settings`；失败即退回 `single` 形态 |
| spec 抽象过度 | 新需求要加 3 个可选字段才跑通 | 承认 80% 覆盖；剩余 20% 走 `probe` 脚本，spec 不强行收编 |
| CAS 撑爆磁盘 | 截图仓 >20 GB | 冻结基线留像素，诊断图 TTL 7 天，hash 索引可重建 |
| 像素对比假红 | 抗锯齿导致 3–5 LSB | 阈值分级 + 人工复核清单；**禁止**为过线改构图参数 |
| 跨版本对照当回归 | Blender 升级后新旧不可能像素一致 | 许可证只发同版本；跨版本输出「差异已记录」清单，不阻断删除 |
| 删过头 | gate 数或判据数下降 | 预算表单列「判据数」；删脚本必须附「判据迁到哪」的一行 |
| 双 Blender 版本并存 | `bpy` venv 5.3.0 vs `blender` 二进制 5.2.5（本机实测） | shadow 必须钉**同一二进制**；`shot.py` 从 `blender_path.find()` 取，不 import bpy 跑渲染 |

## 10 首轮实测（2026-12-08 15:10–15:25，真跑，不是推演）

落地文件（新栈，全部计入预算）：

| 文件 | 行 | 作用 |
|---|---|---|
| `loc_budget.py` | 157 | 冻结清单 + 行数预算 + fixture 组数 |
| `refgraph.py` | 117 | 反向引用图 / 删除池 |
| `shot.py` | 122 | 唯一入口：spec 按资产自动发现，`--spec` 可选 |
| `shot_engine.py` | 153 | Blender 侧：load → shade → frame → render → meta |
| `shot_ssim.py` | 124 | 影子读数：尺寸 / 覆盖 / bbox / SSIM / MAE / IoU |
| `shots/specs/验收/three_view_gray.yaml` | 12 | 丛雨-制服 glb，512，灰模，front/right/back |

| 读数 | 结果 |
|---|---|
| 冻结基线 | 72 文件 **15,378 行**（prod 12,730 / test 2,648） |
| 删除池 | 生产件 47；DEAD 14 个 / 1,859 行，SEMI 23 个 / 4,411 行，合计 **37 / 6,270 = 49%** |
| 入口断言 | `shot.py selftest` **PASS**，全仓唯一入口必填参数只有 `asset` |
| 渲染耗时 | legacy：4 视图 + 拼图 **11.0 s**；引擎：3 视图 **3.66 s**（含 boot；墙钟 6.7 s） |
| 像素对照 | front / right / back：**SSIM 1.0000、MAE 0.0000、IoU 1.000、位移 [0,0]**（512×512）；同 spec 重跑第二次仍 1.0000（确定性成立） |
| 回归 | 截图底座 5 个测试模块 **25/25 通过**；`loc_budget.py --check` 按预期报 BUDGET_FAIL（基线本来就超，用于证明门是活的） |

**三个会改方案的发现**（都是实测，不是推测）：

1. **像素一致只在 1:1 画幅成立**。legacy 的 `ortho_for` = 平面内跨度 ×1.15；引擎用 `frame_span` = mult × max(dz, dx/aspect)。aspect=1 时两者恒等（本例才 1.0000）；4:5 且 `dx/aspect > dz`（宽件/横躺件）时 legacy 会裁 15–20%（1165 已实测）。→ 影子许可证必须补一组**非方形 fixture**，否则宽件资产永远过不了 T2。
2. **朝向是第三套隐藏口径**。`shotlib._VIEW["front"] = (0,+Y)`（相机在 +Y，等于假设面朝 +Y），`shot_turnaround` 默认 `front = (0,-1,0)`；本件骨架实测判出 **+Y**，spec 必须写 `+Y` 才对得上。→ `front_axis` 不得有默认，必须显式或由 facing 自动判。
3. **本机两个 Blender**：`bpy` venv 5.3.0 与 `~/opt/blender-5.2.5/blender`。本轮全部走 5.2.5 二进制。→ shadow 许可证必须钉同一二进制；`shot.py` 已只从 `blender_path.find()` 起进程，不在系统 python 里 import bpy。

**预算现状**：新增 399 行（`shot*.py` 入簇）+ 274 行（`loc_budget`/`refgraph` 出簇）= 673 行；当前 15,814，比基线 **+436**。这正好说明：T1 若不真删 ≥2,000 行，1/5 就是空话。

## 11 下一步（48 小时 / 一周 / 两周）

- **48h**：T1 首批删除清单定稿（从 `refgraph` 37 个候选里按「spec+gate 能否复现」筛 12 个，先从 8 个布局/迁移件开刀）；补非方形 fixture 一组（4:5 宽件）。
- **一周**：T2 出口收口（33 处直渲进闸）；并行 T3 拼图。
- **两周**：T4/T5 判定与基线；T6 spec 收口后立 **ADR-010「截图栈单引擎」**。
- **转正判据**：`loc_budget.py --check` 绿（≤3,100 行）+ 4 道闸全在闸内 + shadow 同版本 300 组过线 + 负向测试全拦 + `shot.py selftest` PASS。
