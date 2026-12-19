# 2026-12-08 · 截图代码大收敛：65 个入口 → 1 台相机

> 摘要：不重构脚本，重构「截图」这件事的单位——把「脚本 = 一次出图」换成「spec = 一个镜头」，65 个入口塌成 1 个引擎 + 5 类能力，15,378 行砍到约 3,100 行（1/5），而闸数与判据一个不降。
> 服役：证据
> 来源：本机实测 2026-12-08（`tools/viewer/loc_budget.py freeze` 冻结 72 文件 15,378 行、`infrastructure/registry/refgraph.py` 反向引用图、33 处 `bpy.ops.render.render`、20 处自建相机、17 处 PIL 拼图、140 处 argv 解析、14 天 churn）+ `docs/1164` / `1165` / `1166` / `1126` §13.26
> 状态：2026-12-08 建；T0 工具已落地（`loc_budget` / `refgraph` / `shot_ssim`），T6 已出 vertical slice（`shot.py` + `shot/shot_engine.py` + 1 份 spec）；非方形 shadow 已跑 24 例并抓到 1 个真 bug，见 §10

## 1 口径：什么算「截图代码」，1/5 怎么算

- **计入**：出图、拼图、比对、基线、截图布局、截图清单（生产代码及其单测）。
- **暂不计入**：viewer 前端（`viewer/viewer_serve.py` 2,748 行 等）——它的单位是「一次交互会话」，不是「一次出图」，套进镜头模型只会造出无法归类的例外。但**不给它无限期豁免**：出现下列任一信号即强制立独立计划（前端组件化/API 化，不用截图引擎的逻辑）：
  - `viewer/viewer_serve.py` 突破 3,000 行；或
  - viewer 相关文件 14 天 churn 出现单文件 ≥15 次（补丁式生长的阈值，当前 `viewer_serve` 12 次已在警戒线内）。
- **实测账**：`tools/viewer/loc_budget.py freeze` 冻结 **72 文件 15,378 行**（生产 12,730 / 单测 2,648）——比手数多出 6 个文件、45 行，是正则把 `asset_facing_sheets`、`_bpy_piece` 这类间接出图件也收了进来，宁可多算不可漏算。
- **目标**：**≤3,100 行**（1/5，容差 ±10%），且**闸数不降**——1166 的 4 道闸、1121 的 C0–C6、1166 的 2 套触边口径，一条都不许少。

## 2 现状读数（全部现场量，不引旧账）

| 指标 | 读数 | 含义 |
|---|---|---|
| 生产 LOC / 文件 | 12,501 / 43 | 单文件平均 291 行，最热 2,748（viewer） |
| `bpy.ops.render.render` 直接调用 | **33 处 / 25 文件** | 1166 自陈 38 处未接 `render_to`，实测对得上 |
| 自建相机（绕过 `create_ortho_cam`） | **20 处** | 1164 说「2 处」已被 1165 修正，实际面更宽 |
| PIL 拼图（`Image.new`/`paste`） | **17 文件** | 4 套格子逻辑各写各的标题/行高/边距 |
| `sys.argv` / argparse 分散解析 | **140 处** | 每个入口自带一套参数解析与路径推断 |
| 被引用 ≤5 次的脚本 | **41 个 / 6,904 行**（`infrastructure/registry/refgraph.py --docs` 实测：DEAD 16 个 / 2,227 行，SEMI 25 个 / 4,677 行） | 占生产截图代码 52%——这是**候选池**，实测 **0 件可退休**（见 §6/T1：`inbound=0` 是独立 CLI 的设计，不是废弃） |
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
asset: 千恋万花-丛雨
views: [front, right]          # 经 view_contract 清洗
framing: body                 # body | head | closeup | custom
shading: gray                 # gray(Workbench) | tex(EEVEE) | cel
pose: rest                    # rest | file:poses/A3.json
labels: "{view}"              # 格子标题模板
output: reports/shots/{asset}
gates: [blank, crop, selfcheck]
```

**朝向不进 spec，进登记表**（2026-12-08 评审）：`shots/front_axis_registry.yaml` 按系列/单位登记，spec 不写 `front_axis`；写了必须与表一致，否则 `shot.py` 直接报错（`FRONT_AXIS_CONFLICT` / `FRONT_AXIS_UNREGISTERED`），**不落到任何默认**。理由：朝向是资产属性，不是镜头属性；19 份 spec 各手写一次就会再分裂出 19 套约定。

- 收益：19 个出图 CLI 变成 19 份 spec；新需求 = 加一份 spec，不是加一个脚本。
- 风险：诊断类脚本（探针、单骨定位）天生不适合 spec —— 进 `probe`（有上限，见 §8），不硬套。

### 4.2 一台相机（One Camera）

唯一出图出口：`scene.build(spec) → frame(spec) → render_to(scene, path)`。**33 处直渲 → 0，20 处自建相机 → 0。**

三种运行形态，同一份引擎：

| 形态 | 用途 | 关键点 |
|---|---|---|
| `single` | 单镜头，替代旧 CLI | 与旧脚本同机位，可逐像素比 |
| `batch` | 一个资产一场戏（多视角 × 多姿态） | 一次 boot 渲 N 张，启动税 65→1 |
| `shadow` | 新旧并排跑同一 spec | 仅用于「删旧代码的许可证」 |

### 4.3 截图内容寻址（Shot CAS）

图名 = `hash(spec_sha ⊕ asset_sha ⊕ engine_ver)`，旁边挂 `*.meta.json`（读数、gate 结果、时间、`cas_id`）。

**`engine_ver` 必须是三元组**（2026-12-08 评审）：`(blender 二进制版本, bpy 版本, 引擎代码 git sha)`。只记 bpy 版本会让 5.2.5 与 5.3.0 出的图撞 hash。本机现状是 `blender=5.2.5 LTS | bpy=5.2.5 LTS | code=<sha>`；将来任何人用 venv 跑一次，code/bpy 字段变化即换 id，CAS 不分裂。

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

**统计口径（拍板，别再改）**：行数预算**只算 `.py` 物理行**；fixture / JSON / YAML 数据文件不计入行数。为防止用数据文件绕过代码预算，fixture 单独设上限 **≤350 组**（`tools/viewer/loc_budget.py --check` 会一起判）。

**提交纪律（双仓）**：主仓 `AI-3d-model-library` 只动 `docs/`；代码落嵌套仓 `_rigcheck`（独立 git 仓，当前 ahead 149）。每个 T 批次产出**两个独立提交**（docs + 代码），body 互相引用对方 commit hash；**禁止**把两个仓的改动混进一个提交——这是「56 文件标题写 docs」那条教训的直接延续，不写死，T2 出口收口时一定重演。另一路会话的未提交改动**不 stash、不代提**，只 `git add` 指定路径。

**引擎启动唯一路径**：引擎只从 `blender_path.find()` 起的**二进制**进程跑（`blender -b --factory-startup -P shot/shot_engine.py`），禁止在系统 python / `bpy` venv 里 `import bpy` 渲染。`shot.py` 已按此实现；这条与「双仓纪律」同级，作为启动侧的机械断言（`test_shot_contract` 守着三元组与入口税）。

## 6 梯次（8 批，每批独立可回退；删减合计 = −12,278）

| 批 | 动作 | 行数变化 | 数字来源 | 验收 | 回滚 |
|---|---|---|---|---|---|
| **T0 快照** | golden fixture（资产 × 机位 × 期望 JSON/图指纹）+ `refgraph` + `loc_budget` 基线 + `shot_ssim` | 0 改（工具另计） | 簇内实测（72 文件自由） | fixture 全绿；基线落盘 | 无（只读） |
| **T1 退役闸（重定，2026-12-08）** | 原计划「删 ≤5 引用件 −2,000」**实测不成立**：16 个 DEAD 逐个查证据，0 个可退休（每件都有 1–17 处 docs 点名 / 在基线名单 / 是台账入口 / 60 天内改过）。T1 改为交付**死亡证明闸 + 替换清单**，删除额挂到替换批次 | **−0**（原 −2,000 并入 T6：旧 CLI 随 spec 覆盖后一次删） | 簇内实测（refgraph --docs） | ① `infrastructure/registry/refgraph.py --docs` 报「可退休 0 / 0 行」= 删死件路径已穷尽；② 每件替换产出一行「旧件 → 新件 → 可删行数」；③ 全测试绿 | 无删除可回滚 |
| **T2 出口收口（已收口，含口径修正）** | ① `shot_util` 并入 `shotlib`（b732dc3）；② 6 处自建相机 → `create_ortho_cam`、5 处单帧直渲 → `render_to`（22e7a78） | **实测 −85**（−75 + −10），**不是 −226**：簇内只有 9 处自建相机 / 17 处直渲（各含 2 处定义），计划里的 20/33 是全仓口径，混进了骨骼调试工具。差额 141 并入 T6 | 簇内实测（9/17，含 2 定义） | ① 五向与三视图逐像素 **maxdiff=0**（已达成）；② 新契约测试 `SingleCamera`：簇内定义处外出现 `bpy.data.cameras.new` 即红（**簇 = `loc_budget` 冻结的 72 文件清单**；新文件默认不在簇内，进簇须显式改清单，进簇即受此约束） | 按脚本分组提交，可单组回滚 |
| **T3 拼图统一（待开工）** | 5 处拼图实现收成 1 个 writer：`contact_sheet`(358) / `preview_sheet`(91) / `legend_render`(92) / `shot_turnaround` 内嵌 numpy 拼接(~20) / `vrt_report`(288，**簇外**) | **实测池 541（簇内，不含 vrt_report），不是 310**；净减候选 **−390**（541 → 约 150 的新 writer），待拍板 | 簇内实测（见 §12） | ① **至少一条 legacy 拼图链被删除**（不是「tools/viewer/sheet.py 存在」）；② 机械容差：文字区域外 SSIM ≥0.999、文字 bbox 位移 ≤8px，超出即 FAIL；③ 同索引同格图 | 保留旧 writer 一版，按链回滚 |
| **T4 判据插件** | `view_selfcheck` 拆 metrics；`shot_diff`/`view_compare` 复用 | **−646**（judge 1,928→1,282） | 全仓/估算（未复核） | C0–C6 与 4 道闸逐条跑通，判词不变 | 旧 gate 入口保留只读 |
| **T5 CAS 基线** | `shot_base`/`shot_track`/`shot_audit` → 指针 + meta | **−732**（1,282→550） | 全仓/估算（未复核） | 故意手改基线必须报红（负向测试） | 旧基线目录只读保留一轮 |
| **T6 spec 引擎** | 19 CLI → 1 CLI；旧脚本进 `legacy/`；**含原 T1 的 −2,000 + T2 未达成的 −141** | **−8,707**（shoot 7,166→600，含并入 2,141） | 全仓/估算（未复核） | shadow 过线；`shot.py selftest` 断言 `--spec` 非必填 | 旧 CLI 保留一个发布周期 |
| **T7 单测重写** | 单测随实现重写，覆盖不随行数降 | **−1,918**（2,648→730） | 全仓/估算（未复核） | 每闸有快照、每指标有 2 条负向 | 旧测试逐批替换 |

**数字来源纪律（方法论，2026-12-08）**：表里每个手写数字必须标来源。「全仓」只作方向，不作验收；凡写进验收的，必须是簇内实测。T2 的 20/33 就是全仓数直接当验收数的后果（簇内实为 9/17），后续批次（T3 起）一律先测后写。

算术校验（T1/T2 两次重定后）：`0 + 85 + 190 + 646 + 732 + 8,707 + 1,918 = 12,278`；`15,378 − 12,278 = 3,100`。**注意这条算术只说总量成立，不说 T1 能单独动账**：删除池 6,904 行是「引用稀薄」不是「死」，其死亡依附于替换（引擎覆盖同一能力后才敢删）。新增代码（引擎/spec/sheet/metrics/meta）**已含在各簇目标内**，不额外加预算——否则「收敛」会被新栈自己的体积吃掉。

## 7 验证真实性（不靠「感觉更整齐」）

1. **快照**：每组 fixture 的 PNG 与 JSON 都落指纹；像素 `SSIM ≥ 0.999` 或 `ΔE ≤ 0.5`，JSON 做字段级 diff。
2. **同机位**：shadow 模式两版共用同一 `create_ortho_cam` 参数；差异必须分类为「允许（抗锯齿/采样）」或「禁止（构图/裁边/朝向）」——禁止项出现即该批不算过。**同版本内**比对；跨版本只记差异、不发许可证。
3. **门禁回归**：`run.py selftest` 全绿；`doctor` 红项不增；`docslint` 不增。
4. **预算断言**：每批结束跑 `tools/viewer/loc_budget.py --check`，超预算即 FAIL，不进下一批。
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
| 非方形画幅把结构差异当回归 | 宽件/横躺件上 legacy ×1.15 与 `frame_span` 差 15–20%，16:9 下 legacy 裁 35% | **影子许可证三档（实测后定）**：① 1:1 → SSIM ≥0.999；② 非方形竖立（4:5 / 3:4）→ 要求「引擎四边 margin ≥1px + 跨度差已记录（实测 0–33%）」，SSIM 降 warn；③ 横幅（16:9）→ 要求「引擎不裁 + 覆盖 ≥2%」，允许引擎更紧（实测横躺 Δ−43.7%），SSIM 只作 warn。**前置**：真宽件资产未补前，不得对宽件发许可证（§10 第 1 条） |
| 删过头 | gate 数或判据数下降 | 预算表单列「判据数」；删脚本必须附「判据迁到哪」的一行 |
| 双 Blender 版本并存 | `bpy` venv 5.3.0 vs `blender` 二进制 5.2.5（本机实测） | shadow 必须钉**同一二进制**；`shot.py` 从 `blender_path.find()` 取，不 import bpy 跑渲染 |

> **附卷（§10–§14 实测轮次）**：首轮实测、T3 簇内实测、T4 判据插件、T6 垂直切片等约 620 行（2026-12-08）已原样迁出至
> [`docs/_archive/2026-12-08-shot_code_convergence_plan-实测附卷.md`](_archive/2026-12-08-shot_code_convergence_plan-实测附卷.md)（节号不变，`§10`–`§14` 可检索）。
> 本页保留 §1–§9：口径 / 现状读数 / 结构性税 / 大统一模型 / 预算表 / 梯次 / 验证真实性 / 不做什么 / 风险与失败预案。
