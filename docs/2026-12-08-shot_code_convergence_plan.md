# 2026-12-08 · 截图代码大收敛：65 个入口 → 1 台相机

> 一句话：不重构脚本，重构「截图」这件事的单位——把「脚本 = 一次出图」换成「spec = 一个镜头」，65 个入口塌成 1 个引擎 + 5 类能力，15,378 行砍到约 3,100 行（1/5），而闸数与判据一个不降。
> 服役：现役
> 来源：本机实测 2026-12-08（`loc_budget.py freeze` 冻结 72 文件 15,378 行、`refgraph.py` 反向引用图、33 处 `bpy.ops.render.render`、20 处自建相机、17 处 PIL 拼图、140 处 argv 解析、14 天 churn）+ `docs/1164` / `1165` / `1166` / `1126` §13.26
> 状态：2026-12-08 建；T0 工具已落地（`loc_budget` / `refgraph` / `shot_ssim`），T6 已出 vertical slice（`shot.py` + `shot/shot_engine.py` + 1 份 spec）；非方形 shadow 已跑 24 例并抓到 1 个真 bug，见 §10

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
| 被引用 ≤5 次的脚本 | **41 个 / 6,904 行**（`refgraph.py --docs` 实测：DEAD 16 个 / 2,227 行，SEMI 25 个 / 4,677 行） | 占生产截图代码 52%——这是**候选池**，实测 **0 件可退休**（见 §6/T1：`inbound=0` 是独立 CLI 的设计，不是废弃） |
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

**统计口径（拍板，别再改）**：行数预算**只算 `.py` 物理行**；fixture / JSON / YAML 数据文件不计入行数。为防止用数据文件绕过代码预算，fixture 单独设上限 **≤350 组**（`loc_budget.py --check` 会一起判）。

**提交纪律（双仓）**：主仓 `AI-3d-model-library` 只动 `docs/`；代码落嵌套仓 `_rigcheck`（独立 git 仓，当前 ahead 149）。每个 T 批次产出**两个独立提交**（docs + 代码），body 互相引用对方 commit hash；**禁止**把两个仓的改动混进一个提交——这是「56 文件标题写 docs」那条教训的直接延续，不写死，T2 出口收口时一定重演。另一路会话的未提交改动**不 stash、不代提**，只 `git add` 指定路径。

**引擎启动唯一路径**：引擎只从 `blender_path.find()` 起的**二进制**进程跑（`blender -b --factory-startup -P shot/shot_engine.py`），禁止在系统 python / `bpy` venv 里 `import bpy` 渲染。`shot.py` 已按此实现；这条与「双仓纪律」同级，作为启动侧的机械断言（`test_shot_contract` 守着三元组与入口税）。

## 6 梯次（8 批，每批独立可回退；删减合计 = −12,278）

| 批 | 动作 | 行数变化 | 数字来源 | 验收 | 回滚 |
|---|---|---|---|---|---|
| **T0 快照** | golden fixture（资产 × 机位 × 期望 JSON/图指纹）+ `refgraph` + `loc_budget` 基线 + `shot_ssim` | 0 改（工具另计） | 簇内实测（72 文件自由） | fixture 全绿；基线落盘 | 无（只读） |
| **T1 退役闸（重定，2026-12-08）** | 原计划「删 ≤5 引用件 −2,000」**实测不成立**：16 个 DEAD 逐个查证据，0 个可退休（每件都有 1–17 处 docs 点名 / 在基线名单 / 是台账入口 / 60 天内改过）。T1 改为交付**死亡证明闸 + 替换清单**，删除额挂到替换批次 | **−0**（原 −2,000 并入 T6：旧 CLI 随 spec 覆盖后一次删） | 簇内实测（refgraph --docs） | ① `refgraph.py --docs` 报「可退休 0 / 0 行」= 删死件路径已穷尽；② 每件替换产出一行「旧件 → 新件 → 可删行数」；③ 全测试绿 | 无删除可回滚 |
| **T2 出口收口（已收口，含口径修正）** | ① `shot_util` 并入 `shotlib`（b732dc3）；② 6 处自建相机 → `create_ortho_cam`、5 处单帧直渲 → `render_to`（22e7a78） | **实测 −85**（−75 + −10），**不是 −226**：簇内只有 9 处自建相机 / 17 处直渲（各含 2 处定义），计划里的 20/33 是全仓口径，混进了骨骼调试工具。差额 141 并入 T6 | 簇内实测（9/17，含 2 定义） | ① 五向与三视图逐像素 **maxdiff=0**（已达成）；② 新契约测试 `SingleCamera`：簇内定义处外出现 `bpy.data.cameras.new` 即红（**簇 = `loc_budget` 冻结的 72 文件清单**；新文件默认不在簇内，进簇须显式改清单，进簇即受此约束） | 按脚本分组提交，可单组回滚 |
| **T3 拼图统一（待开工）** | 5 处拼图实现收成 1 个 writer：`contact_sheet`(358) / `preview_sheet`(91) / `legend_render`(92) / `shot_turnaround` 内嵌 numpy 拼接(~20) / `vrt_report`(288，**簇外**) | **实测池 541（簇内，不含 vrt_report），不是 310**；净减候选 **−390**（541 → 约 150 的新 writer），待拍板 | 簇内实测（见 §12） | ① **至少一条 legacy 拼图链被删除**（不是「sheet.py 存在」）；② 机械容差：文字区域外 SSIM ≥0.999、文字 bbox 位移 ≤8px，超出即 FAIL；③ 同索引同格图 | 保留旧 writer 一版，按链回滚 |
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
| 非方形画幅把结构差异当回归 | 宽件/横躺件上 legacy ×1.15 与 `frame_span` 差 15–20%，16:9 下 legacy 裁 35% | **影子许可证三档（实测后定）**：① 1:1 → SSIM ≥0.999；② 非方形竖立（4:5 / 3:4）→ 要求「引擎四边 margin ≥1px + 跨度差已记录（实测 0–33%）」，SSIM 降 warn；③ 横幅（16:9）→ 要求「引擎不裁 + 覆盖 ≥2%」，允许引擎更紧（实测横躺 Δ−43.7%），SSIM 只作 warn。**前置**：真宽件资产未补前，不得对宽件发许可证（§10 第 1 条） |
| 删过头 | gate 数或判据数下降 | 预算表单列「判据数」；删脚本必须附「判据迁到哪」的一行 |
| 双 Blender 版本并存 | `bpy` venv 5.3.0 vs `blender` 二进制 5.2.5（本机实测） | shadow 必须钉**同一二进制**；`shot.py` 从 `blender_path.find()` 取，不 import bpy 跑渲染 |

## 10 首轮实测（2026-12-08 15:10–15:25，真跑，不是推演）

落地文件（新栈，全部计入预算）：

| 文件 | 行 | 作用 |
|---|---|---|
| `loc_budget.py` | 157 | 冻结清单 + 行数预算 + fixture 组数 |
| `refgraph.py` | 117 | 反向引用图 / 删除池 |
| `shot.py` | 122 | 唯一入口：spec 按资产自动发现，`--spec` 可选 |
| `shot/shot_engine.py` | 153 | Blender 侧：load → shade → frame → render → meta |
| `shot/shot_ssim.py` | 124 | 影子读数：尺寸 / 覆盖 / bbox / SSIM / MAE / IoU |
| `shot/shot_shadow.py` | 168 | 非方形影子：6 资产 × 3 画幅真渲 + legacy 公式预测 + 三档判词 |
| `shots/specs/验收/three_view_gray.yaml` | 12 | 丛雨-制服 glb，512，灰模，front/right/back |

| 读数 | 结果 |
|---|---|
| 冻结基线 | 72 文件 **15,378 行**（prod 12,730 / test 2,648） |
| 删除池 | 生产件 47；DEAD 14 个 / 1,859 行，SEMI 23 个 / 4,411 行，合计 **37 / 6,270 = 49%** |
| 入口断言 | `shot.py selftest` **PASS**，全仓唯一入口必填参数只有 `asset` |
| 渲染耗时 | legacy：4 视图 **+ 拼图** **11.0 s** / 引擎：3 视图 **3.66 s**（**拼图未计入**；墙钟 6.7 s 含 boot）。**不是同口径对比**，同功能加速读数要等 T3 拼图落地后才成立 |
| 像素对照 | front / right / back：**SSIM 1.0000、MAE 0.0000、IoU 1.000、位移 [0,0]**（512×512）；同 spec 重跑仍 1.0000。**样本仅 1 资产 × 3 视图 × 1:1 画幅**，只能证「这个资产在这个画幅下一致」，不能外推成「像素一致」的结论 |
| 回归 | 截图底座 5 个模块 **25/25**、契约 **6/6**、shadow 数学 **5/5** 通过；`loc_budget.py --check` 按预期报 BUDGET_FAIL（基线本来就超，用于证明门是活的） |

**一个阻断项（已实测）+ 一个新发现的引擎 bug + 两个必须登记的约定**：

1. **【T2 前置阻断，实测数据已到手】** 用 `shot/shot_shadow.py` 跑 **6 资产 × 3 画幅 = 18 例竖立 + 2 资产 × 3 画幅 = 6 例横躺**：

| 画幅 / 姿态 | 引擎（真渲） | legacy（公式预测，不重渲） |
|---|---|---|
| 4:5 竖立 | **18/18 不裁**，margin 25–33px | 不裁；legacy 跨度 = 引擎（Δ0.0%） |
| 3:4 竖立 | 18/18 不裁，margin 25–33px | 不裁；**Δ跨度 5.3–7.4%**（莲 7.4%、小春 6.0%、芳乃 5.3%） |
| **16:9 竖立** | 18/18 不裁，margin 18–19px | **全部裁 35.3%**（AUTO 把竖向跨度映射成横向） |
| 4:5 横躺 | 不裁，margin 27px | **裁 7.9%**，Δ跨度 **+24.9%** |
| 3:4 横躺 | 不裁，margin 25px | **裁 13.8%**，Δ跨度 **+33.3%** |
| 16:9 横躺 | 不裁，margin 21–33px | 不裁；引擎反而更紧（Δ **−43.7%**，属取景增强） |

结论：**两边不是同一个口径，且 legacy 在非方形下真的会裁**（16:9 竖幅 35.3%、横躺竖幅 7.9–13.8%），而引擎在 24/24 例全不裁。所以 §9 的「非方形允许合法差异」有实测支撑，不是放水。
**但**：18 例里没有一件真「宽件」（dist 全是竖立角色，dx/dz 0.30–0.81），横躺是我们用 `lying: true` 合成的代理位——真实宽件（横躺/摊开）资产仍缺，**发宽件许可证前必须补 1–2 件真资产**。
2. **【新发现：引擎真 bug，已修】** 16:9 首轮引擎自己裁了（bbox y 0..287/288）。根因不是 `frame_span`，而是 **`ortho_scale` 的语义依赖 `sensor_fit`**：默认 `AUTO` 在横幅画幅把 `ortho_scale` 映射到**横向**，于是「竖向跨度」变成横向跨度，高个主体上下被切。修复 = 引擎钉 `cam_data.sensor_fit = "VERTICAL"`，修后 18/18 不裁；meta 落 `sensor_fit` 字段，`shot_shadow.verdict` 见非 VERTICAL 直接 FAIL。这是 fixture 抓到的第一个真缺陷——证明「补 fixture」不是流程洁癖。
3. **【约定】朝向进登记表**：`shots/front_axis_registry.yaml` 已建并实测登记三条线（千恋万花 / 永不枯萎 / 碧蓝航线待复测）；`shot.py selftest` 三条断言（入口税 / 全部 spec 可解析 / 无二写）。
4. **【约定】engine_ver 三元组**：`(blender 二进制版本, bpy 版本, 引擎代码 sha)`。实测 meta 已落 `engine_ver = blender=5.2.5 LTS | bpy=5.2.5 LTS | code=<sha>` 与 `cas_id`；任一字段变化即换 id。

**读数口径声明**：上表 legacy 一列是**公式预测**（`shot_turnaround` 只吃方形，无法真渲非方形），不是像素读数；引擎一列是**真渲 + margin 实测**。

**预算现状（2026-12-08 二次实测）**：prod 13,383 / test 2,785，`--check` 仍 BUDGET_FAIL。**T1 不能靠删死件动账**：候选池 6,904 行若全删，prod 仍剩 6,479 > 2,400——这不是删除力度不够，是**删除池里没有死件**（16 个 DEAD 逐件查证：docs 点名 1–17 处、基线名单、台账入口、60 天内改动，0 件通过四道证据）。门要转绿只有一条路：**替换**——引擎覆盖某能力后，旧件才获得死亡资格，账随之下降。

**T1 判据改写**：不再以「删了 2,000 行」或「门转绿」验收（两者在当前都做不到，前者删的是活件，后者需要 T6 完成），改为 ① `refgraph --docs` 可退休 0 行（证明无死件可删，而不是没去删）；② 替换清单每件一行「旧件 → 新件 → 可删行数」，把 −2,000 挂到 T6。

## 11 下一步（按依赖排，不按批号排）

1. **提交**：已按双仓拆（代码 `ce8d054` / 文档 `9ae3c8c`；本轮修正另起一对提交）。13 个无关改动属另一路会话，不 stash、不代提。
2. **补 fixture + 扩 shadow 到 5–10 资产**（T2 前置）：**已完成 24 例**（6 资产 × 4:5/3:4/16:9 = 18 竖立 + 2 资产 × 3 画幅 = 6 横躺），引擎 24/24 不裁；并抓到 1 个真 bug（`sensor_fit` AUTO 导致 16:9 裁 35%），已修。剩余：**补 1–2 件真宽件资产**（dist 全是竖立角色，现用合成横躺位代理），补齐前不发宽件许可证。
3. **T1 已跑，结论是「无货」**：`refgraph --docs` 四道证据 → 可退休 0 个 / 0 行（证据不足 16 个 / 2,227 行）。删除不能先做，只能等替换：引擎覆盖 4 视图/拼图/判据/CAS 后，旧件才获得死亡资格。**下一步把 T1 的 −2,000 挂到 T6**，并在每个替换批次开工前先写「旧件 → 新件 → 可删行数」一行台账。
4. **T2b 已做完（22e7a78）**：6 处自建相机 + 5 处单帧直渲收口，新 `SingleCamera` 契约测试守住不回升；`animation=True` 的两处多帧出口不在 `render_to` 范围，另议。
5. **front_axis 进 schema + registry**（与 T1 并行）：登记表已建、selftest 已三条断言；剩余工作是把其余资产线实测后登记，并把「spec 手写 front_axis」从模板里彻底删掉。
6. **engine_ver 三元组**：已落 §4.3 与 meta，纯文档 + 已有实现，随本轮一起提交。
7. **一周**：T2 已收口（实测 −85，不是 −226；簇内已无可再收口的相机/单帧直渲）；并行 T3 拼图（拼图落地后才做同功能计时对比）。**下一个能动账的池子是 T3 拼图 −190 与 T7 单测 −1,918**。
8. **两周**：T4/T5 判定与基线；T6 spec 收口后立 **ADR-010「截图栈单引擎」**。
9. **转正判据**：`loc_budget.py --check` 绿（≤3,100）+ 4 道闸全在闸内 + shadow 同版本 5–10 资产 / 多画幅过线 + 负向测试全拦 + `shot.py selftest` PASS。

## 12 T3 簇内实测（拼图，2026-12-08）

**5 处实现，不是 3 处**（旧计划只数了前三个，且 310 这个数对不上任何口径）：

| 实现 | 行数 | 在簇内 | 形态 | 消费者 | 可删性 |
|---|---|---|---|---|---|
| `contact_sheet.py` | 358 → **381**（当天仍在长） | ✓ | PIL：网格 + `draw_info` 信息面板(104) + 标题；并行会话今天又加了 2×2 右栏信息卡/等比线 | `bind_views` 子进程调用 | 需先换它到新 writer |
| `preview_sheet.py` | 91 | ✓ | PIL：网格 + 数据卡（spec 驱动） | `preview_parts` 子进程调用 | 需先换 |
| `legend_render.py` | 92 | ✓ | PIL：色块图例（不是网格） | **无调用方**（基线里写着「独立 CLI，暂无调用方」） | 可直接退役（改 docs 点名） |
| `shot/shot_turnaround.py` 内嵌 | ~20（在第 240–263 行） | ✓ | numpy `concatenate` 三联，不引 PIL | 自身输出 | 归 T6（四视图链整体退役） |
| `vrt_report.py` | 288 | **✗（簇外）** | PIL：证据页 / 色板 / 放大图 / 对照面板 | `run.py` 视觉证据页 | 不在预算口径内，但同族，收口时必须一起动 |

**簇内拼图行合计 541 行**（358+91+92+20 内嵌近似；`contact_sheet` 当天已长到 381，合并前必须重测），旧计划写 310。差 231 行的来源是：310 只算了「网格段」，把 `contact_sheet` 的信息面板（104 行，画标题/读数/刻度）和 `legend_render` 整个漏了。

**级联关系（删拼图会连带什么）**：

- `contact_sheet` ← `bind_views`（子进程 + `test_bind_views` 直接 import `contact_sheet as cs`）
- `preview_sheet` ← `preview_parts`（子进程 + `test_preview_sheet`）
- `legend_render` ← 无代码依赖；docs 与基线名单里有点名（删要同步改 `docs/016` 与 `scripts_root_baseline`）
- `shot_turnaround` 的三联 ← `run.py cmd_shots` 与 `batch_shots_backfill`（**归 T6，不归 T3**）

**结论**：T3 的净减候选是 **−390**（541 → 约 150 的新 writer），而不是 −190；但 `legend_render`（92 行、零调用方）可以**独立先退役**，这一笔不依赖 writer 落地。

### 12.1 已落地两笔（2026-12-08，`legend_render` 退役 + `preview_sheet` 并入 `sheet.py`）

| 笔 | 提交（`_rigcheck`） | 动作 | 行数账（簇内实测） |
|---|---|---|---|
| 第一笔 | `23e1695` | 退役 `legend_render.py`（零调用方，改 docs/基线名单/冻结清单留档） | **−92** |
| 第二笔 | `7700acd` | 新建 `sheet.py`(116) 接 `preview_sheet.py`(91)：`--mode` 分派、布局常数提模块级；`preview_parts` 子进程改调、`test_preview_sheet`→`test_sheet` | **净 +25**（91→116），但拼图 writer 从 2 份变 1 份，`contact_sheet` 的 index 模式可直接接入 |

第二笔**不是删代码**，是「先合流、再收编」：`contact_sheet` 当天仍被并行会话改写（358→381，`9835e8a`/`99a587e`），不能安全并入，所以先让 `preview_sheet` 这条**无并发冲突**的链并到共享 writer，把 `sheet.py` 的布局常数（`BG/FG/DIM/TITLE_H/PAD/LABEL_H`）固定成 `contact_sheet` 迁移时的对齐基准。

**像素证明（机械断言，T3 容差口径）**：同一 blend（`/tmp/congyu_t2.blend`）/ 机位 front,back,q34 / 700×900 / `--sheet`，合并前后 `1454×2070`：

- 文字区外像素：`maxdiff=0`，异像素 **0**
- 文字区差异：仅 `y 2036–2054 / x 225–373`（页脚 `tool=preview_parts.py + preview_sheet.py` → `sheet.py` 的 19px 单行文字带），文字 bbox 位移 **0 px**（远小于 8px 上限）
- 结论：**只发生文字位置差 → PASS**

**同时补的计量口子**：`loc_budget.scan()` 原来只按 `CLUSTER_RE` 判簇，清单形同虚设——`sheet.py` 这种不含 `shot/preview/render` 词根的文件天然在簇外，而新引擎 6 个文件一直挂在「未登记新增」里不进总数。现在改为 `scan(names)`：**命中正则 or 已登记 = 簇内**，把「清单即准入」（评审要求）真正写进代码，7 个文件补登记后未登记新增归零。

**当前口径**：簇 **76 文件 prod 13,436 / test 2,811 = 16,247**（基线 15,378 冻结于 T0，之后再新增引擎 637 行 + `sheet.py` 116 行，均在「引擎桶 ≤1,000」设计内）。**T3 剩余**：`contact_sheet`(381) 接入 + `shot_turnaround` 三联归 T6，可再拿 **−250 左右**（381 → 约 130 的 index 模式）。

### 12.2 第三笔：`contact_sheet` 并入 `sheet.py --mode index`（拼图 5 份 → 3 份）

| 笔 | 提交（`_rigcheck`） | 动作 | 簇内行数 |
|---|---|---|---|
| 第一笔 | `23e1695` | `legend_render` 退役 | −92 |
| 第二笔 | `7700acd` | `preview_sheet`(91) → `sheet.py` 的 panels 模式 | −66（91→25 净增，但整份 writer 落到一处） |
| 第三笔 | `61bed5e` | `contact_sheet`(381) → `sheet.py` 的 index 模式 | −40（381+116=497 → 457） |

**拼图簇内总账：564 → 457 = −107**；实现份数 **5 → 3**（`sheet.py` 两种模式算一份、`shot_turnaround` 内嵌三联归 T6、簇外 `vrt_report`）。这条链原来是「两套 PIL writer 各自长」，现在 `layout_grid / fit_text / dashed / tile_caption / diagnostic_order` 五件套共用，只把**调色板**按模式分开（index 浅底 245,246,248 / panels 深底 24,24,28）——共用几何、分离配色，是这次能零像素差的前提。

**像素证明比 T3 容差更严**：两条真实调用路径各渲一次，合并前后 **5 张 sheet 全部 `maxdiff=0`、异像素 0**（连文字都没有位移，不是「只有文字位置差」）：

- A `reports/analysis/views_arms_制服/views_index.json`：8 状态 × 2 视角，`--max-rows 2` → 4 页，覆盖分页 / MISSING 格 / 每格标题 / 表头判词
- B `reports/analysis/viewcompare_auto_制服/contact_index.json`：1 行 3 列，`--info-w 430`，覆盖右栏信息卡（VIEW GEOMETRY / Y-PROFILE 曲线 + 4 条 legend / CHECK DIGEST / ANCHOR 六行）+ 四格 guide 线（顶/底 + 25/50/75% + 中轴）

**消费者全部改指向**：`bind/bind_views.py`（子进程）、`vrt_report.make_contact_sheet()`（`import sheet as CS` + `--info-w 430`）、`tests/test_bind_views.py`、`tests/test_vrt_report.py`（`from sheet import diagnostic_order`）、`docgen` 渲染分组。测试：`test_sheet` OK、`test_vrt_report` 7/7。

**T3 剩余的真实空间**：`sheet.py` 里的信息卡（`draw_info`，约 104 行）是给「人眼联审」的排版逻辑。若把它换成 panels 模式的数据卡（读数照样在、位置从右栏竖排变格内横排），可再拿约 −100，但这是**视觉变更**，必须单独出影子证（不是零像素差，是「读数集合不变」的文字级判据），不与本笔混提。

**顺带的文档副作用（诚实记一笔）**：`docs/016` 的工具表是生成块，删 `contact_sheet`/`preview_sheet` 必然重写整块，于是并行会话那天新加的 `bind/bind_contract.py` 行也被同一块带进来——生成块不能半写，这一行归属属于对方，不是我的改动。

## 13 T4 判据插件：先测后写（2026-12-08）

**簇内实测，不是全仓估算**：判定簇 5 个文件现在是 **1,915 行**（`view_selfcheck` 905 / `view_compare` 358 / `shot_diff` 310 / `shot_base` 296 / `view_contract` 46），计划表里写的 1,928 是 12-07 的数（`view_selfcheck` 当时 886，后被并发会话改到 905）。T4 目标 550 不变，但要拿的差额是 **−1,365**，不是 −646——原表的 −646 是「1,928→1,282」，那个 1,282 只砍了一半，不是目标值。

**「判据重复」这个假设先证伪了一半**：`deltae2000` / `rgb_to_lab` / `load_mask` / `view_stats` / `palette_*` 在簇内**只有一份**（无重复定义）。所以 T4 的差额不可能来自「合并重复函数」，只能来自**结构拆分**：把纯读数、判级、编排、CLI 四件事从 905 行的大文件里分开，每层各自有天花板。

**第一刀（`048011b`，零行为变更）**：`b1probe/metrics.py`(303) 拿走 19 个纯函数 + 5 组判级阈值常量，`view_selfcheck` 905 → 627（`check()` 316 行原样不动，它仍是唯一编排层）。

**等价证明（真资产，不是单测自证）**：`reports/shots/congyu_school_v4`（四视图真实渲染），HEAD 版与新版各跑一次 `--json`：

- 报告 JSON 全部键相同，**digest 均为 `66826b8a5cb0f256`**，diff keys = **0**
- `test_view_selfcheck` 77/77、`test_baseline_store` 5/5 全绿

**行数账诚实记**：`metrics 303 + view 627 = 930 > 905`，这一刀是 **+25**（文件头 + import 的成本）。它的价值不在行数，在于两个机械契约现在被测试钉住：`metrics` 不许 `import bpy` / 不许有 `main()`（纯层），且 `V.<metric> is metrics.<metric>`（防「拆一份、老文件里再留一份」的假拆分）。没有这两条，后面把 `check()` 压到 150 行时一定会有人把读数抄回来。

**下一刀（T4 主体）**：`check()` 316 行 → 声明式判据表（C0–C6 每条 `id + 读数 + 阈值 + 判词` 一行），目标 316 → 约 150；文本渲染 `text()`(21) 与 `apply_ambiguity`(17) 合并进 gate 报告层；`shot_diff`/`view_compare` 改为 `from metrics import ...`。预计 T4 合计 **−700 上下**，但要先出「C0–C6 判词逐条不变」的影子证（同一批 fixture 上 digest 不变）。

### 13.1 `check()` 逐段实测（决定 T4 到底能拿多少）

`view_selfcheck` 里 `check()` 316 行，按注释分段实测（簇内，逐行数出来的）：

| 段 | 行数 | 内容 | 可压性 |
|---|---|---|---|
| C0 视图齐全 | 28 | 缺视图/命名/`_normalize_view` | 低（判词唯一来源） |
| C1 正交标定 | 9 | 顶/底差 vs `CAL_TOL_PX` | 低 |
| C2 轮廓剖面 | 21 | corr + 局部位移，**record-only 不判级** | **高**（不判级，可并进 C1 或删） |
| C3 左右镜像 | 69 | 4 对视图的镜像 IoU + 分块 | 中（表驱动可到 ~35） |
| C4 断体/远端碎屑 | 23 | 主体块占比 + 远端块分类（发型放行） | 中 |
| C5 反重复 | 69 | 轮廓 IoU + 像素 MAD 双条件 | 中（表驱动可到 ~35） |
| C6 色域 | 32 | 三档 ΔE + Jaccard 门控 | 中 |
| 准备段（掩膜/rgb/stat/baseline 合并） | 65 | `load_mask`/`rgb`/`stat` 与基线合流 | 低 |

**结论（必须先说清，否则 T4 会重演 T1）**：判定簇 **1,915 → 550（−1,365）在「判词一个不少」的前提下做不到**。文件内可压的只有 C2(21) + C3/C5 表驱动(约 70) + C4/C6 小幅(约 20) ≈ **−110~150**；要再往下必须动**能力**（去掉 ambiguity 层、baseline 放行、剖面记录），那是产品决定，不是重构。

所以 T4 的实际口径建议改成 **−200（1,915 → 约 1,715）**，并把差额移到 T6/T7（shot 引擎接管判据入口后再删旧编排与旧测试）。这条和 T1 的教训同型：**目标数字不能由「希望」定，只能由「可删单元」定**。

**已落地的第二刀（`14dd291`）**：`shot_diff` 删两个纯委托包装——`iou()` 全仓零调用方（引用都在 `pixlib.iou_fg`/`iou_geom`），`bbox()` 只 `return P.bbox(mask)`，两处调用点改直调。310 → 295（**−15**），真资产 front/back 对拍报告 **逐键相同**，`test_shot_diff` 43/43。

### 13.2 实测：文件内「表驱动」压不动（C2/C6 等价重写净 ±0）

按上个结论的顺序做了两段等价重写（都保持 `values` 键、msg 文本、evidence 数值逐字不变，`test_view_selfcheck` 77/77 与真资产 JSON 全等）：

| 段 | 原 | 重写后 | 净 |
|---|---|---|---|
| C2 轮廓剖面（含把 `edge_diff` 导入上提、删死导入 `json as _json`、闭包 `_arr` 提为模块函数 `_edge_records`） | 69 | 74 | **+5** |
| C6 色域（evidence 用 `(dict, metric)` 二元组循环生成、de/mc 先算再取 max） | 65 | 60 | **−5** |
| 合计 | | | **±0** |

**为什么压不动（这是本轮真正的结论）**：`check()` 的行数大头不是分支骨架，是**键值装配**。`digest_of()` 只取 `id/level/values`，所以 `values` 里每个键都是**对外契约**——`edge_max_px`、`deltae_views`、`far_frac`、`body_px` 这些 mirrors 一旦合并或删掉，digest 就变、历史基线全部作废（`!=0` 就报红）。能自由改的只有 `msg` / `summary` / `evidence`，而这三样本身就不长。

所以「C3/C5 表驱动可到 ~35」这个估计同样偏乐观：C3 只有 23 行、C5 32 行，它们的体积也在 evidence/values 侧。**T4 在「零行为变更」前提下的文件内上限 ≈ 0**（已由两段实验证伪「−110」）。这两段重写**已回滚**，不留在历史里当噪音；下一步要真拿数，只有两条路：
- **删能力**：C2 record-only 段 69 行（不判级，只是诊断）、ambiguity 层、baseline 放行三者取一，需产品拍板；
- **换载体**：判据入口搬到 spec 引擎（T6），旧编排整段退役。

### 13.3 T5 先测：三个文件正好 732

| 文件 | 行数 | 角色 |
|---|---|---|
| `shot/shot_base.py` | 296 | N 视图自洽/基线写入的唯一入口（调 `view_selfcheck`） |
| `shot/shot_track.py` | 241 | 目录间比对（`match` / `compare_dirs` / 文本报告） |
| `shot/shot_audit.py` | 195 | 基线目录审计 |
| 合计 | **732** | 与计划表「1,282→550 = **−732**」**完全相等** |

这说明 T5 的 −732 **不是「压一压」，而是「三件全退役」**：`shot_track` 的目录比对能力与 `shot_audit` 的审计能力都必须先被 spec 引擎/CAS 覆盖，否则删一个就少一条工具。所以 T5 的真实前置是 **T6**，不是独立可做的批次。这条与 T1 同型：目标数字恰好等于某几个文件的总和时，多半意味着「计划把删除量当成了压缩量」。

## 14 T6 垂直切片 #2：正交四向（`four_view_gray`）

**动作**：新增 spec `shots/specs/验收/four_view_gray.yaml`（`views: [front, left, right, back]`、512 灰模、body framing、mult 1.15），`shot.py render --asset 丛雨` 自动发现即可出图，**`--spec` 仍非必填**（`selftest` 两条断言均 PASS）。

**影子证（同 blend 同机位，legacy `shot_turnaround --fast --front-axis +Y` vs 引擎 spec）**：

| 视图 | SSIM | maxdiff | 差异像素 / 263,144 |
|---|---|---|---|
| front | 0.99999 | 18 | 1,073（0.41%） |
| left | **1.00000** | 20 | 520（0.20%） |
| right | **1.00000** | 3 | 542（0.21%） |
| back | 0.99999 | 21 | 944（0.36%） |

差异全部落在轮廓边缘的亚像素抗锯齿（灰度差 ≤21，位置不偏），按 T3 已拍板的机械容差（SSIM ≥0.999）**PASS**。这是「旧四视图链可以退役」的第一份完整证据：四向都有人接管，不是三向。

**计时（诚实标注，非同功能）**：legacy 四视图 + grid 拼图 **4.43 s**；引擎四视图 **2.62 s**（**不出 grid**）。四视图本身引擎快约 1.7×，但「拼图未计入引擎」，等 `sheet.py` 的 spec 模式接上后再做同功能计时。

**新增契约测试（`tests/test_shot_contract.py`，9/9 绿）**：
1. `test_ortho_four_covered`：spec 集合必须覆盖 `front/left/right/back`——否则退役旧链时会静默少一个视角（这正是 T0 那次「三视图看着够用」的坑）；
2. `test_spec_budget_and_size`：`shading` ∈ {gray, material}、`size ≤ 1024`（spec 不许悄悄变大图吃预算）。

**下一步（仍属 T6）**：`run.py cmd_shots` 的入口改为「先查 spec 命中、未命中才落旧脚本」，这样旧链的**调用次数**能被计数——退役需要的是「调用次数归零」这个读数，不是「代码写得更整齐」。

### 14.1 旧链退役的「可数读数」：`cover` + `shot_spec_hits.jsonl`

**问题**：上一节证明了「四向有人接管」，但接管率是**代码事实**，不是**运行事实**。旧脚本哪天不再被调用，靠读代码是读不出来的——T1 已经栽过一次（16 个「看起来没引用」的工具，全都有台账/文档/测试在拉着）。

**做法**（`32643d5`）：老链一行不改，渲完记一行账。

- `shot.py cover --source <路径>`：按 spec 的 `source` **精确匹配**（源文件不同就不是同一件活，不做文件名相似度匹配），命中 `COVERED` 退 0，未命中 `BARE` 退 3；
- `shot.py record_hit()` 追加写 `reports/shot_spec_hits.jsonl`：一行 = 一次调用（`ts/source/mode/outdir/tag/covered/specs/views`），路径可用 `RIGCHECK_SPEC_HITS` 覆盖以便测试；
- `run.py cmd_shots` 在 legacy 渲染后调它，打 `SPEC_COVERED` / `SPEC_BARE`；**记账失败只打 `SPEC_HIT_SKIP`，不挡渲染**（记账不许成为新的失败点）。

**现测读数**（两份 spec 落地后第一次真实跑）：

```
SPEC_COVERED congyu_school_v4.glb specs=['four_view_gray', 'three_view_gray']
SELFCHECK → /tmp/rs_shots/selfcheck.json       # 老链与自洽闸都照常
```

**新增契约（11/11 绿）**：① 按源路径精确匹配，换源文件必须不命中；② **每次调用各留一行**（合并/覆盖就是假读数）；③ 入口税只管 `render` verb，`render` 必填仍是 `['asset']` 且不含 `spec`——`cover`/`selftest` 是记账与自检，不是截图入口（为这条专门改了 `selftest` 的打印，否则它会把自己也当入口报 FAIL）。

**退役判据（下一批按这个执行）**：某旧脚本可删 = `shot_spec_hits.jsonl` 里该 `tag` 的 `covered` 行**连续 N 次为真**（N≥20，覆盖至少两种资产）+ `toollint`/`scripts_root_baseline` 里该脚本名录被摘掉 + 无测试直接 import 它。三个条件缺一不可，缺的那条会像 T1 一样让「删死件」变成「删活件」。

### 14.2 第二条资产线落地（莲·常服）+ `hits` 汇总

**新 spec**：`shots/specs/验收/four_view_gray_lian.yaml`（永不枯萎的世界与终焉之花-莲，四向 512 灰模；registry 已有实测 `+Y`，无需新登记）。

**影子证（同 blend 同机位，legacy `shot_turnaround --fast` vs 引擎）**：

| 视图 | SSIM | maxdiff | 差异像素 |
|---|---|---|---|
| front | 0.99999 | 17 | 254 |
| left | **1.00000** | 9 | 146 |
| right | **1.00000** | 11 | 168 |
| back | **1.00000** | 1 | 207 |

**这比第一份更有说服力**：莲是**另一条系列线**（骨架名 `Lian_Rig`、`l_side` 还标着「非 canonical，rig 左右与标准相反」），仍然零位置偏移——说明 spec 的四向定义不依赖某个资产的骨架习惯，而是依赖「facing + 正交四向」这条口径本身。

**新 verb `shot.py hits`**（退役判据的计算器）：按 `tag` 统计 `runs / covered / bare / 资产数`，输出 `READY` / `BLOCKED`。判据硬编码为 `covered ≥ min(默认 20) 且 资产数 ≥ 2`。

**现读数（机制跑通、次数还差）**：

```
BLOCKED cmd_shots    runs=2 covered=2 bare=0 （covered 2/20、资产 2/2）
```

**新增 3 条负向测试（14/14 绿）**：① 同一资产刷 30 次**仍 BLOCKED**（防「用同一件活刷次数」）；② 两资产各 10 次 → READY；③ `bare` 不影响已有 covered 计数，但必须被记下来（否则「今天有几件活没 spec 接」会被掩盖）。

**下一步**：让真实使用累积读数（每跑一次 `run.py shots` 就是一行），到 `covered ≥ 20` 且两种以上资产时，`shot_turnaround` 才进退役候选；在那之前它继续服役，不删。

### 14.3 评审后的三处校准（埋点自检 / 判据拆细 / 独立硬门禁）

**① 埋点自检（先证伪「零」，再攒次数）**：手动跑一次 `run.py shots`，前后对比台账行数 **3 → 4**，新增行 `tag=cmd_shots`、`covered=true`、`source/outdir` 正确，`shot.py hits` 计数 **2 → 3** 同步可见。结论：计数器本身会记、会读，`BLOCKED` 是真的 BLOCKED，不是采集缺失。

**② 判据拆细（原判据有结构性漏洞）**：原式「covered ≥20 且 资产数 ≥2」会被 **19 次 A + 1 次 B** 判 READY——B 只被验过 1 次，根本不叫「两种资产都验过」。现改为四条件同时成立：

| 条件 | 阈值 | 挡住的漏洞 |
|---|---|---|
| 全功能 covered 总数 | ≥20 | 次数不够 |
| **每个资产各自** covered | ≥5 | 19+1 凑数（新增 `--min-each`） |
| 资产数 | ≥2 | 只有一条线 |
| 首末 covered 的日历跨度 | ≥7 天 | 「一小时内跑 20 次」冒充稳定覆盖（新增 `--min-days`，输出里带 `跨度=Nd`） |

**③ 只认全功能跑**：`record_hit` 落 `grid_emitted`（`run.py` 渲染后按 `<stem>_grid.png` 是否存在给值）。缺该字段的旧行记作**未知**、不进 `valid`——「引擎没出 grid」的跑不能当退役证据。现读数因此从 `covered=4` 正确地退回到 `valid=1`。

**④ 独立硬门禁 `shot_ssim.strict_diff`（SSIM 之外的第二把尺）**：SSIM 是区域结构相似度，整体轮廓一致时对「一两个像素的真变化」几乎不敏感；硬门禁只看**排除抗锯齿后还剩多少差异**，必须为 0。

- `AA` 的定义：贴强边缘（±1px 邻域）**且** 幅度 ≤ `26/255`；
- 只判「贴边」不判幅度会出假绿：实测把整图右移 2px 时，所有差异都落在边缘上，曾被全部判成 AA（`hard_px=0`、gate=PASS）——现在的幅度上限让这类结构位移必然 FAIL（`hard_px=96`）。

**实测（8 张真实对拍）**：丛雨四向 + 莲四向，`hard_px` **全 0**、`aa_px` 0–9、`gate` 全 pass。

**负向（证明它抓得住）**：2px 平移 → `hard 96` FAIL；6×6 换色 → FAIL（首个硬点落在改动块内）；平坦区 10/255 位移 → FAIL（tol 8/255）。

**测试**：`test_shot_contract` 16/16（含 19+1 BLOCKED、同日刷量 BLOCKED、`grid` 未知不计），`test_shot_pixgate` 4/4。

### 14.4 死锁澄清（选 A）+ 平移专用尺 + 跨度 N/A

**死锁是真的，不是假想。** `shot.py` / `shot/shot_engine.py` 全文件没有任何 grid 产物，而 `run.py cmd_shots` 走的是 legacy `shot_turnaround`（grid 由它 `annotate_cells` 写出）。所以自检那一行 `valid=1` 的路径是 **legacy**，它的 grid 是 legacy 给的——按原定义，它恰恰**不能**当作「spec 已接管」的证据。原判据下：spec 跑得再多也进不了 `valid`，只有 legacy 能产 `valid`，而 `valid≥20` 又是退役前提 → 循环成立。

**收口方式：A（covered 与 full 分列）**，已写进 `hits_summary` docstring：

| 字段 | 含义 | 用途 |
|---|---|---|
| `covered` | 有 spec 接管、路径正确，**不含 grid 要求** | 判据主体（≥20、每资产 ≥5、资产 ≥2、跨度 ≥7d） |
| `full` | covered 且 `grid_emitted=true` | 单独成列 |
| `grid_ratio` | `full/covered` | 判据加一条 **≥90%** |

这样 spec 路径可以先攒 covered（计数器不再停摆），但 grid 缺口会把比例压住、`reasons` 里直接写「全功能(grid) 1/20 < 90%（缺 grid = 引擎件集不完整：spec 路径尚未产出）」。**判据仍然拦着——但它拦的是一个看得见的缺口，而不是让所有人对着永远不动的 `valid=0` 猜。** 换句话说：sheet.py spec 模式接上之前，正确状态是「BLOCKED，理由是 grid 件集」，不是「BLOCKED，理由不明」。

**跨度 N/A**：`covered<2` 时 `span_days` 输出 `None`，CLI 打 `跨度=N/A`，`reasons` 写「跨度 N/A（covered<2，不可判定——不是「不稳定」）」。避免以后 `covered=19/6.9d` 与 `covered=2/6.9d` 显示成同一句 BLOCKED。

**平移专用尺 `best_shift`**（第 3 件的结构性盲区）：

- 做法：≤512px 降采样后，在 ±3px 内做整数位移搜索，取平均绝对误差最小的位移；**位移非零且误差降到零位移时的 1/3 以下** 才判真位移（只贴边缘的小幅抖动不算）。
- 为什么必须有：2px 平移的 2385 个差异点里只有 96 个落到 hard，其余都被「贴边 + 幅度 ≤26/255」归成 AA；靠 `hard>0` 才 FAIL 是**运气**。1px 平移更极端，可能一个 hard 都不剩。
- 实测：8 张真实对拍 `shift=[0,0]` 全 pass；1/2/3px 平移确定性 FAIL（`shift=[-k,0]`，误差 0 或接近 0）。

**参数是经验值，写明不许搬走**：`aa_max=26/255` 来自丛雨/莲两套灰模实测上限（真实对拍最大 21/255）。AA 的中间值幅度随边缘对比度变化——深色/高对比材质可能把真 AA 顶过 26（误判 hard），低对比资产也可能让真差异躲进 26（漏判）。换材质类别（色卡/高光/贴图）必须复测这组参数。

**证据清单（新增，按「如果没有第二把尺会怎样」记）**：

| # | 事实 | 如果不做会怎样 |
|---|---|---|
| E-01 | 整图右移 2px：SSIM 判 PASS，`strict_diff` 判 FAIL（hard 96） | 一次真实的相机/构图错位会被当成「等价」，legacy 被错误退役 |
| E-02 | 只用「贴边」判 AA、不加幅度上限：2px 平移 2385 点全归 AA、gate PASS | 硬门禁变成装饰 |
| E-03 | 1px 平移：逐像素判据可剩 0 个 hard，`best_shift` 确定性抓到 | 靠 hard>0 兜底是运气，不是判据 |

测试现状：`test_shot_contract` **18/18**、`test_shot_pixgate` **6/6**。台账读数：`cmd_shots covered=4 full=1(25%) 资产=2 跨度=0.0d → BLOCKED`，理由含「全功能(grid) 1/4 < 90%」。

### 14.5 covered 定义与「口径自证」——同源裂缝第二次

**实测结论：改造前 `covered` 是假的，而且三处同源。**

| 事实（代码级） | 后果 |
|---|---|
| `record_hit` 原式 `covered = bool(covering(source))`——`covering` 只回答「这个 source 有没有 spec」 | 有 spec 的资产**跑一次 legacy** 就 covered=true |
| `run.py cmd_shots` 无条件走 `shot_turnaround`，却按 covered 记账 | 台账 4 行 covered 全部是 legacy 跑出来的 |
| 反向缺口：`shot.py render` 是真 spec 渲染，**从来没调用过 `record_hit`** | 唯一能产 covered 的入口是 legacy + `cover` 干查 |

也就是说，A 方案解开了 `valid` 死锁，但把「谁算 covered」从暗处挪到了明处：**在 cmd_shots 接上 spec 命中信号之前，这一列会被 legacy 自己刷满**。

**修法（路径证据制）**：

- `record_hit(..., rendered_by)`，取值 `spec` / `legacy` / `query` / 空；
- `spec_hit` = 这个 source 有没有 spec（资产属性，单独留列）；
- `covered = spec_hit and rendered_by == "spec"`；
- `hits_summary` **不信任行内自称的 covered**，按路径证据重算：legacy 行进 `legacy` 计数、旧行/干查进 `unmarked`（provisional），两者都不计 covered；
- `cmd_render` 成功后按 `rendered_by="spec"` 记账（引擎不出 grid → `full` 仍 0，比例那一条继续拦）。

**主动退回读数**：5 行旧台账全部 provisional，`covered` 从 4 退到 **0**。代价是 5 行，不是攒到 20 次才发现全是 legacy。

**口径自证纪律（新增，写进本节以免第三次犯）**：任何计数列上线前，必须能回答三问——① 它由哪个代码路径写入？② 这些路径是否**全部**是它想证明的那件事？③ 有没有反向缺口（该写的没写）？本轮三问的答案分别是 `record_hit` / 否（legacy 也在写）/ 有（spec render 没写），三问全否，字段即作废。

**grid_ratio 的真实含义**（写进 reasons 措辞）：`full` 的分子只来自 spec 渲染，而 spec 引擎当前不出 grid，所以 **sheet.py spec 模式接上之前，这个比例恒等于 0，它等的是件集，不是使用次数**。「多跑几次 legacy 把 full 补上去」这条路已在结构上堵死（legacy 的 grid 不计入分子）。

**best_shift 分类输出**：`shift_kind ∈ {none, translated, residual}`——残差≈0 是确定性平移（换渲染器版本后第一个报警的就是它），残差仍明显则更像亚像素/版本差；两者都 FAIL（宁严勿松），但读的时候不用再看数字。

测试：`test_shot_contract` **20/20**（新增 legacy 30 次 covered=0、旧行自称 covered 但无路径证据 → provisional、record_hit legacy 行不得标 covered），`test_shot_pixgate` 6/6。

### 14.6 口径自证脚本（把人工推理换成机械枚举）

同一列（`covered`）两次出现「定义 ≠ 想证明的事实」，说明靠人读文档拦不住。`hits_audit.py` 把这条链路全部枚举成五项断言：

| # | 断言 | 违背时的后果 |
|---|---|---|
| A1 | `shot_spec_hits.jsonl` 只允许在 `shot.py` 出现 | 旁路写入 / 旁路读，口径分裂 |
| A2 | 每个 `record_hit(` 调用点必须显式传 `rendered_by` | 漏传 = 默认自称 covered，legacy 又灌满 |
| A3 | `hits_summary` 必须读 `rendered_by` | 回到「信任行内自称」 |
| A4 | 台账里 `covered=true` 且 `rendered_by≠spec` → FAIL | 已有脏行没被发现 |
| A5 | 空 `rendered_by` 旧行允许存在，但打印 provisional 数量 | 假装干净 |

首跑输出正好把三处漏洞列全：写入口 5 个（`run.py:1537` legacy、`shot.py:123` spec 渲染、`shot.py:210` query、两处测试），台账 5 行全空路径。**它同时抓到了我自己的一次探针污染**（一条 `outdir` 为空的 legacy 行：手工验证 `covered` 时忘了设 `RIGCHECK_SPEC_HITS`），已清掉——这正是「脚本比人可靠」的现场证据。

脚本已进回归：`test_shot_contract` 里 `HitsAudit.test_audit_script_passes` 直接跑它，非 0 即失败。**以后新增任何记账字段，先加一条 A 断言，再加代码。**

### 14.7 三处口径定死（rendered_by 证据化 / 审计负样本 / 资产分两列）

**① rendered_by 从「声明」变「证据」**：新增 `render_token(argv)`，按 argv 里挂的入口反推——`shot/shot_engine.py` → `spec`，`shot/shot_turnaround.py` → `legacy`，判不出给空。`cmd_render` 记账改为 `rendered_by=render_token(argv)`。

同时把 **fallback 这件事写死**：`cmd_render` 只走 spec 引擎，无 spec → 报错退出（rc=2），渲染失败 → **不写台账行**。所以这里自报 `spec` 安全；将来任何 fallback 分支都会先被审计抓到。

`hits_audit` A2b（新增）：写 `rendered_by="spec"` 的调用点**所在函数体内**必须出现 spec 引擎符号（`ENGINE` / `shot/shot_engine.py`），且**不得**出现 `shot_turnaround`；写 `legacy` 的必须有 legacy 入口符号。声明与分支不一致即 FAIL——这正是「字段记录意图」的静态克星。

**② 审计自身的负向样本（E-04）**：`hits_audit.py --selftest` 造四条脏样本，必须各自被抓：

| fixture | 脏样本 | 期望 |
|---|---|---|
| F1 | 台账 `covered=true` + `rendered_by=legacy` | A4 FAIL |
| F2 | 调用点省略 `rendered_by` | A2 FAIL |
| F3 | 旁路写 `shot_spec_hits.jsonl` | A1 FAIL |
| F4 | 声明 spec，函数体内含 `shot_turnaround`（fallback） | A2b FAIL |

**`--selftest` 已进回归**（`test_shot_contract::HitsAudit`）。理由写清楚：干净台账 PASS 只证明「没坏」，不证明「能抓坏」；永远 PASS 的审计比没有审计更危险，因为它制造「已审计」的错觉。

**③ 资产数分两列**：

| 列 | 定义 | 是否参与判据 |
|---|---|---|
| `spec_hit_assets` | 台账里 `spec_hit=true` 的 source 去重（命中即算，不看谁渲染） | **否**，只作进度显示 |
| `covered_assets` | `rendered_by="spec"` 的行里出现过的 source 去重 | **是**（「≥2 资产」只认它） |

`reasons` 在两者不等时显式写：「spec 命中资产 2 / 接管资产 1（差 1：命中存在但未接管）」。这样 cmd_shots 只写 `spec_hit` 不切路径时，读数是「命中在涨、接管仍是 0」，缺口一眼可见，不会等到 20 次才发现路径没切。

**证据清单新增 E-04**：审计脚本缺负向样本 → 审计沦为形式；同一类错误第三次出现（计数器未验证 → 灌满；审计未验证 → 永远 PASS）。

测试：`test_shot_contract` **23/23**、`test_shot_pixgate` 6/6、`hits_audit --selftest` PASS。

### 14.8 两个探针实测 + 混合入口规则 + source_key 归一

**探针 A（spec 路径，验证 `render_token` 在真实调用下能拿到证据）**：

```
RIGCHECK_SPEC_HITS=/tmp/probe_hits_spec.jsonl python3 shot.py render \
  --asset 千恋万花-丛雨 --spec four_view_gray --outdir /tmp/probe_spec4
→ 台账行：rendered_by=spec, covered=true, grid_emitted=false, spec_hit=true
```

结论：`cmd_render` 的 argv 里确实带 `-P shot/shot_engine.py`，token 反推成立；**不是**返回空进 unmarked。2.48s 四视图。

**探针 B（legacy 路径 + 显示路径首次产出）**：

```
run.py shots --glb ../rigcheck-dist/…/lian_tri_atlas_animated.glb --fast
→ 行：spec_hit=true, rendered_by=legacy, covered=false, grid_emitted=true
→ hits：spec_hit=2 covered=0 接管资产=0 命中资产=2
  ! spec 命中资产 2 / 接管资产 0（差 2：命中存在但未接管）
  ! legacy 执行 2 行（有 spec 却仍走旧脚本，不算接管）
```

这就是「查询涨、接管不涨」的可见证据，早于攒满 20 次。用干净临时台账跑的，旧 5 行 unmarked 文案没有和它混在一起。

**探针里抓到的第四个静默缺口（不在原计划里）**：同一资产 `--glb ../rigcheck-dist/x.glb`（相对）与 `shot.py render --asset`（内部 source 是 `rigcheck-dist/x.glb`）是**两个不同字符串**，`per_asset` 会把一件资产数成两件——「19A+1B」漏洞的路径版本。新增 `source_key()`：原样 → 仓库根（`HERE.parent`）→ `_rigcheck` 内依次找存在的，取 `realpath`；找不到退回原串（不猜）。台账落 `source_key`，`hits` 按它统计。实测 3 行 → 2 个 key（congyu 相对/绝对合并，莲独立）。

**混合入口规则**：`render_token` 同时看到 `shot/shot_engine.py` 与 `shot/shot_turnaround.py` → 返回 `mixed`；`record_hit` 收到 `mixed` 直接 `raise ValueError`（调用点 try 里 → 打 `SPEC_HIT_SKIP`，不挡渲染）。**空值只表示「没有路径信息」，不再兼表示「路径有歧义」**——歧义必须报错，因为一次混合执行既不能算接管，也不该伪装成旧行。

**spec 命中判定单源**：`covering(source)` 是唯一「source → spec」判定，`record_hit` 的 `spec_hit` 与将来 cmd_shots 的路由决策必须调同一个函数（docstring 已写死）。否则会出现 `spec_hit=true` 但路由判不中、covered 不涨且无从排查的分裂态。

**证据清单新增 E-05（原则，优先于 E-01~E-04）**：> 任何参与退役判据的字段，在开始计数前必须有一次「已知输入 → 期望输出」的探针，且结果要落进台账或测试，不能只存在于对话里。

理由：这轮四次同类（计数器未自检 → 被 legacy 灌满；审计无负向 → 可能永远 PASS；`render_token` 未验证调用方式 → 可能静默返回空；`source` 字符串未归一 → 资产被数成两件）。字段名每次都变，结构不变：**语义写对了，证据源没被独立证明能产出那个值**。E-05 是能拦住下一次那条。

测试：`test_shot_contract` **26/26**、`test_shot_pixgate` 6/6、`hits_audit` PASS。

### 14.9 切换前最后一道门：views_emitted / phase / 视觉对拍基准

**① `covered` 加第三条件：方向必须齐。** `returncode=0` 只证明「命令跑完了」，不证明「四个方向都写出来了」——某向超时被吞、相机参数异常静默跳过都会返回 0，而 `grid_emitted` 只看 grid 文件在不在，对这种情况完全无感。

- 新增 `views_emitted`：按 outdir 里 `*_<view>.png` 数实际方向数；`views_expect` 是 spec 声明数；
- `covered = spec_hit and rendered_by=="spec" and views_emitted == views_expect > 0`；
- 部分成功单独进 `partial` 列，reasons 单列「部分成功 N 行（最少 3/4 方向）」——**不让「今天有几件活只做了一半」被 `covered=0` 掩盖**。

**② `phase` 边界。** `record_hit(..., phase="pre-switch")`；切换那次提交把默认值改成 `post-switch`。`hits_audit` 新增 **A6**：`post-switch` 行必须带 `rendered_by`（非空），并打印 phase 分布。没有它，20 次攒到一半发现切换后第 3 次起有问题时，只能靠手工查记录定位切换点。

**③ 四个缺口在 reasons 里必须各说各的**（不合并成「件集不完整」）：

| 缺口 | 独立措辞 | 等谁 |
|---|---|---|
| 方向缺 | 部分成功 N 行（最少 3/4 方向） | 渲染稳定性 |
| grid 缺 | 全功能(grid) 0/2=0% < 90% | sheet.py spec 模式 |
| 命中未接管 | spec 命中资产 2 / 接管资产 1（差 1） | 真实使用 |
| 次数/跨度 | covered 2/20、跨度 3.0 天 < 7 天 | 使用量 |

实测（合成台账 4 行）四条同时出现，互不掩盖。

**④ 探针 C（views 门槛 + 视觉基准）**：spec 实跑输出 `views_expect=4 / views_emitted=4 / covered=true / phase=pre-switch`；产物与基线同资产同方向四张对拍 **SSIM 1.0 / hard_px 0 / shift [0,0]**。这条同时证明两件事：引擎输出确定性成立（否则基线不能当基准），以及**切换后的对拍判据已经可用**。

**切换后第一条真实使用的验收（写死）**：台账三条（多一行 spec_hit=true/rendered_by=spec、covered 涨、grid 仍 0%）**加** 一次视觉对拍：取该次输出与基线同资产同方向比 `strict_diff`，**`hard_px` 非零则这条 covered 作废并回滚**——因为 `render_token` 只看入口名，参数拼错（`--glb` vs `--asset`、视图集指定方式）不会报错，只会渲出不对的图再写 covered。

测试：`test_shot_contract` **27/27**、`hits_audit` A1–A6 + 五条负向样本 PASS。

### 14.10 切换落地：调用点全集 grep / 原子提交 / 首跑对拍

**① `shot_turnaround` 调用点全集（`grep -rn` 仓库级，排除 docs/reports 文本）**：

| 位置 | 性质 | 处理 |
|---|---|---|
| `run.py:1534` `cmd_shots` → `run_blender(_script("shot_turnaround"))` | **生产入口** | 本次切换：有 spec → spec 引擎；`--cel` / 无 spec → 仍 legacy |
| `batch_shots_backfill.py:79` 直接 `subprocess([blender, … shot/shot_turnaround.py])` | **生产入口（第二处）** | 已接 `record_hit(rendered_by=legacy)` —— 不接的话「零调用」只覆盖 cmd_shots 那条路 |
| `rigcheck_tools.py:390` registry（`entry: "shots"`） | 元数据 | 无需改，指向 run.py shots |
| `scripts_root_baseline.py:155` / `toollint.py:1264` | 名单/口径 | 无需改 |
| `test_cel_shader` / `test_regression` / `test_shot_contract` | 测试与源码断言 | 不产生调用 |

结论：生产调用点 **2 处**，都已在台账可见（spec 或 legacy 分类），「零调用」口径第一次覆盖全部生产调用。

**② 一处原子提交 `fe6a000`**：渲染切换 + `phase` 默认值 `post-switch` 同提交。单改一处会产出脏行：

- 渲染切了、phase 没改 → 新行是 spec 渲染却标 `pre-switch`，回滚无法区分；
- phase 改了、渲染没切 → 新行标 `post-switch` 实为 legacy，A6 只查「有 rendered_by」，会放它进 post-switch 段。

**回滚边界（写在此刻，回滚时照做）**：post-switch 起点 = **commit `fe6a000`**（2026-12-08 19:55 起）。若回滚，把台账中 `timestamp ≥ 2026-12-08T19:55:00` 且 `phase=post-switch` 的行标 `rolled_back`，不计入 covered。

**③ 首跑实测（512，fresh outdir + 临时台账，真实台账未污染）**：

```
SPEC_ROUTE congyu_school_v4.glb specs=['four_view_gray','three_view_gray'] → spec 引擎
render four_view_gray … SHOT_OK views=['front','left','right','back'] 2.55s
render three_view_gray … SHOT_OK views=['front','right','back'] 2.09s
SPEC_NO_GRID 当前 spec 路径不产出 grid（由 sheet.py spec 模式提供），勿因此退回 legacy
SPEC_HIT rendered_by=spec views=4/4 covered
→ 行：phase=post-switch / spec_hit=true / views 4/4 / covered=true / grid=false
→ 对拍基线四向：SSIM 1.0、hard 0、shift [0,0]
```

这是第一行「完整的 spec 接管」证据：路径、方向、视觉三重都过。**第一条单独验收**（不连跑），坏一条只回滚一条。

**④ 新暴露的件集缺口（与 grid 并列，不合并）**：spec 引擎不写 `pose_sidecar.json` → `cmd_shots` 打印 `SIDECAR_MISS`，`view_selfcheck` 退化为 `UNTESTED`（C0/C1/C2 未测，不当 pass）。这是既知缺口，等 spec 引擎补 sidecar（与 grid 一起归 sheet/spec 件集补齐）。**它不是 covered 作废的理由**（covered 只管「四向视图是否完整」，自检是另一道闸），但必须留在 reasons 视野里，不能被「SPEC_HIT covered」盖掉。

**⑤ 顺带发现**：`covering` 对同一资产返回**两条 spec**（`four_view_gray` 四向 + `three_view_gray` 三向），切换后一次 `cmd_shots` 会渲 7 张图（2.55s + 2.09s）。不算错，但重复渲了 front/right/back。下一步应给「一次活选哪条 spec」定规则（如四向优先、三向仅兜底），否则 covered 的每次运行成本翻倍。

### 14.11 第一次真跑：能跑，而且立刻踩到第五个静默缺口

**能直接跑。** 切换后 `run.py shots` 对两件真实资产各跑一次（512，真实台账），第一轮就出了两条 `covered` 真行——但在修一件事之前，它们是 `views=0/4`。

**第五个缺口：outdir 分裂（相对路径双解）**。`shot/shot_engine.py` 把相对 outdir 按**仓库根**（`parent.parent`）解析，而 `run.py` 的 selfcheck / manifest 按 **cwd（`_rigcheck`）** 写 → 同一个逻辑路径裂成两个物理目录：图在 `reports/shots_spec/…`，`selfcheck.json` 在 `_rigcheck/reports/…`；`count_views` 数到空目录，`covered` 直接为 0。

这跟 `source_key` 是同一类（路径归一），但**探针没抓到**——因为探针全用 `/tmp/…` 绝对路径，绕过了相对路径解析。**这是 E-05 第一次以「实跑」而不是「探针」的形式兑现**：已知输入→期望输出的探针只覆盖了绝对路径这一支。

**修法**：`resolve_outdir()`（与引擎同口径，仓库根），`spec_argv` / `count_views` / `run.py` 统一走它；台账 `outdir` 落 `realpath`。首跑那 2 条脏行按 §14.10 的回滚规则标 `rolled_back`，`hits` 遇到该标记保留证据、不参与任何计数（理由里显示「已回滚 2 行」）。

**修完复跑（真实台账）**：

```
BLOCKED cmd_shots runs=7 spec_hit=2 covered=2 full=0(0%) 接管资产=2 命中资产=2 跨度=0.0d
  · congyu_school_v4.glb: 1（全功能 0）
  · lian_tri_atlas_animated.glb: 1（全功能 0）
  ! covered 2/20
  ! 单资产不足 5 次：2 个
  ! 跨度 0.0 天 < 7 天
  ! 已回滚 2 行（保留证据，不计 covered）
  ! 未标路径 5 行（旧行/干查，provisional）
  ! 全功能(grid) 0/2=0% < 90%
```

**视觉验收（8 张全过）**：两资产四向与 512 基线对拍 `SSIM 1.0 / hard 0 / shift [0,0]`。

**当前判据状态**：`covered=2`（两资产各 1）、`grid_ratio=0%`、`partial=0`。四条阻塞独立显示，没有一条被另一条盖住。下一步是把 `covered` 攒到每资产 ≥5、跨度 ≥7 天，同时等 sheet.py spec 模式把 grid 与 sidecar 补齐。

### 14.12 攒量前收口：单 spec / 五桶等式 / sidecar / outdir 回归

**① 一次活只选一条 spec（`primary_spec`）**。四向优先、同分按名字、命中即停；`cmd_shots` 与 `shot.py render` 共用这一个函数（选择规则也必须单源，否则两个入口各渲各的）。

改之前的状态：`covering` 返回两条 spec（四向+三向）→ 一次活渲 7 张图、记一行 `views=4/4`。那一行能算「四向齐」纯靠**两 spec 输出同目录同名、front/right/back 互相覆盖**的运气；一旦输出按 spec 名分目录，`count_views` 该数哪个目录就没有答案。实测复跑已是 `SPEC_ROUTE … specs=['four_view_gray']`，只渲一条。

**② 五桶互斥 + 等式断言**。原先 `bare` 与 `unmarked` 会**同一行双计**（`spec_hit=False` 的行走 bare 分支后又落 unmarked）。现在：

| 桶 | 定义 |
|---|---|
| `covered` | covered 且路径证据 spec |
| `partial` | spec 渲染但方向不全 |
| `legacy` | 有 spec 却由旧脚本执行 |
| `bare` | 压根没有 spec（纯 legacy 活） |
| `unmarked` | 路径未标（旧行/干查） |

`runs = covered + partial + legacy + bare + unmarked`，暴露 `equation_ok`；`hits_audit` **A7 独立重算**五桶与 `hits` 输出逐项比对（不共享实现），负向样本 F6：方向齐却标 `covered=false`。

**③ sidecar 进 reasons**（不再只在 stderr 打一次）。台账落 `sidecar_emitted`，`hits` 独立显示「sidecar 缺失 N 行（C0/C1/C2 未测，不当 pass）」，与 grid 缺口并列分列。这样攒到 20 次时不会出现「covered=20、grid=0%，但没人记得 C0/C1/C2 从没被测过」。

**④ `batch_shots_backfill` 活跃性**：标注为**一次性回填**（2026-12-05，9 件已渲完，当前非活跃入口）。若再跑 `--apply`，写的是 `tag=backfill` 的 legacy 行，`hits` 里独立成一行、可见——「legacy 零调用」会因此卡住，但卡得住看得见，不是静默。

**⑤ outdir 回归测试（补 E-05 的盲区）**：`reports/x`、`./reports/x`、`Path("reports/x")` 三种写法 + 两种 cwd（`/tmp` 与 `_rigcheck`）必须得到同一 realpath。原探针全走 `/tmp/...` 绝对路径，正是这里漏掉的。

**复跑读数（真实台账）**：

```
BLOCKED cmd_shots runs=9 spec_hit=4 covered=4 full=0(0%) partial=0 接管资产=2 命中资产=2 跨度=0.0d
  · congyu_school_v4.glb: 2　· lian_tri_atlas_animated.glb: 2
  ! covered 4/20　! 单资产不足 5 次：2 个　! 跨度 0.0 天 < 7 天
  ! sidecar 缺失 2 行（C0/C1/C2 未测，不当 pass）
  ! 已回滚 2 行　! 未标路径 4 行
  ! 全功能(grid) 0/4=0% < 90%
```

五桶之和 = 9 = runs，等式成立。

### 14.13 攒量期口径：epoch 分代 / 跨度语义 / 活跃日

**① `epoch`：判据证据的“条件标签”。** `CURRENT_EPOCH` 常量在 `shot.py`，`record_hit` 默认写入；**任何影响渲染语义（件集、spec 定义、引擎参数）或判据语义的提交，必须同一提交里改这个值**。判据加一条：`至少 min_runs 次 covered 落在同一个 epoch`，跨代要 `--allow-cross-epoch` 并在文档里写明理由。

预定义：`e1 = spec 接管期（无 grid、无 sidecar）`；**sheet.py spec 模式接上 = e2**。这样“20 次里 M 次在件集补齐前、N 次在之后”说得清，不会在 reasons 消失时把两代混成一代。

旧行回填：6 条 post-switch 但缺 epoch 的行补 `epoch=e1`（它们 grid=false、无 sidecar，与 e1 定义一致）——这是**按定义重构**，不是编造，理由写在本节。

**② 跨度语义写死**：`span_days` 只算**当前有效 covered 行**的首末差；`rolled_back` 行已排除在计数之外，也不参与跨度——否则回滚掉的两行会继续把跨度撑大（“台账首末差” ≠ “有效 covered 首末差”）。

**③ 活跃日 `active_days`**：有 covered 的不同日期数，`--min-active-days` 默认 **0**。这是**有意为之的权衡**：首末差是最省的定义，能挡“一小时 20 次”，挡不住“第 1 天 1 次 + 第 8 天 19 次”。真要防突击时开 `--min-active-days 4`。这句写在此处，免得 7 天后有人问“这 7 天里到底几天在跑”。

**④ A8**：post-switch 行必须带 epoch（缺失 → FAIL）。这是 A7 等式之外的第二个“证据条件”断言——等式证明计数对得上，epoch 证明**这些计数在什么条件下产生**。

**当前读数（真实台账）**：

```
BLOCKED cmd_shots runs=10 spec_hit=5 covered=5 full=0(0%) epoch=e1:5 活跃日=1 跨度=0.0d
  · congyu_school_v4.glb: 3　· lian_tri_atlas_animated.glb: 2
  ! covered 5/20　! 单资产不足 5 次：2 个　! 跨度 0.0 天 < 7 天
  ! sidecar 缺失 3 行　! 已回滚 2 行　! 未标路径 4 行　! 全功能(grid) 0/5=0%
```

### 14.14 攒量期判据收口：A9 / sidecar 归属 / 距 READY

**① A9：epoch 必须名副其实。** `epoch=e1` 的行不许 `grid_emitted=true`。sheet.py spec 模式一接上、第一行带 grid 的 covered 落账，A9 立即 FAIL 并提示「e1 定义被破坏，需开 e2」。

这让 e2 的开辟从「人记得改 `CURRENT_EPOCH`」变成「机制拦住」——原设计最大的失败模式正是：sheet.py 已经出 grid 了，但没人改常量，新行继续记 e1，而 A8 只查字段存在、不查它是否符合定义。A8/A9 是一对：A8 保证**有标签**，A9 保证**标签不骗人**。负向样本 F7 已加（e1 + grid → 必须 FAIL）。

**② sidecar 判据归属：选「显式排除」。**

- 不进 `covered`：`covered` 的语义是「四向视图被 spec 完整接管」；sidecar 缺的是 C0/C1/C2 三项**自检**，塞进去会把 covered 的语义变宽；
- 不进 `grid_ratio`：两者缺口来源不同（一个等 sheet.py 出件、一个等 sidecar 落盘）；
- 只作为**已知缺口**记录，reasons 措辞写明「**不参与退役判据**，范围划分：C0/C1/C2 由 view_selfcheck 在 sheet.py 接上后补测」。退役时被问「这 20 次里有几次 sidecar 缺」，答案是范围划分，不是忘了。

**③ 「距 READY」差距行**（不是新机制，是把四个阻塞项翻译成还差多少）：

```
距 READY：总 5/20 · 跨度 0.0/7d · lian_tri_atlas_animated 差 3 · congyu_school_v4 差 2 · grid 0/18（等 sheet.py spec 模式）
```

资产缺口按**升序**排（最缺的排最前），跑完一眼知道下一步该跑哪件——攒量期最贵的是时间，其次是「跑了不该跑的那件」。

### 14.15 e2 开门前写死：grid 分母只取当前代

**问题**：`grid_ratio ≥90%` 而 `e1` 定义就是「无 grid」——e1 攒到 20 条，ratio 仍是 0%，永远不会 READY。若不写死，「e1:20 + 只差 sheet.py」会在 7 天后被误读。

**口径（已写进 `hits_summary` docstring）**：

| 判据项 | 跨代合并 | 理由 |
|---|---|---|
| 总次数 / 每资产 / 活跃日 / 跨度 | **可合** | 衡量「接管能力」，e1 的行照样算数 |
| `grid_ratio` | **只按当前 epoch** 的 covered 算分母 | e1 无 grid，拉进来会稀释分母（e2 得攒到 20/0.9≈22 条才够 90%，等于用 e1 的缺口给 e2 下绊） |

输出上：`full=0/0(0%@e1)`，reasons 写「全功能(grid) 0/0=0%（**仅 e1 段**）< 90%」。同时**去掉**「单一 epoch 必须 ≥20」的硬条件——它的语义已由上面的划分承接。

**测试钉死**：e1 20 条（无 grid）+ e2 2 条（有 grid）→ `grid_cov=2`、`grid_ratio=1.0`、`covered=22`、**READY**。这条同时证明两件事：跨代合并生效，且 grid 分母没被 e1 稀释。

**攒量期的停止点（执行口径，非代码）**：若 sheet.py spec 模式一两周内能接上，e1 不必追 20——按此口径它进不了 grid 分母。e1 只需满足每资产 ≥5、跨度 ≥7 天、活跃日够；剩余量留给 e2。避免为了凑 20 多跑。
