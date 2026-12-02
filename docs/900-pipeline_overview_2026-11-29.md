# 900 · 全树总览：整条流水线 + 各资产输入/输出 + 固定与未固定（活文档）

> 一句话：**全树总览（活文档）**：S0–S6 + 快车道 + 12 资产现状表；重大变化时顺手更新
> 服役：现役
> 来源：机读+手写快照
> 状态：11-29

**定位**：新会话 30 秒看懂「这条产线长什么样、每件资产在哪、什么定死了、什么还没定」。
数据源 = `run.py status` 机读（`_rigcheck/reports/status.json`）+ 各资产 `asset.json` + `说明.md` 阶段指针；
与手写结论冲突时以 `status` 为准（`003` 推进规则 4）。本文件是**活文档**，全树有重大变化（新资产入库/指针翻转/S6 定调）时顺手更新。

---

## 一、整条流水线（两层）

### 底层：通用状态机 S0–S6（`003-PIPELINE.md`，唯一权威）

```
S0 生成      S1 体检      S2 绑骨       S3 扫描      S4 动画      S5 贴图        S6 出库
图→网格  →  三数门禁  →  摆位+Rigify → 参数扫描   → 重定向+    → PBR直用/图集  → deliver
(Tripo/     (obj_peek:   (ARP/手写    (可选,     idle/walk    单图集,        asset.json
 WorkBuddy)  连通块/      metarig+    链密度)    (IK_FK=1.0)  糊点原样       status 由事实
  控面6万    边界边/      heat)      (601 链)                          推导, --poses 必带
  --face-count)  重合顶点)
               面数门禁: run.py budget . --tier pc/mobile/prop
```

每个阶段的**出口判据**（数字闸门，不是感觉）：

| 阶段 | 出口 = 过什么 | 不过怎么办 |
|---|---|---|
| S0 | 参考图合规（`107` 两口径）+ 九特征点齐 | 回生成端补图/重绘 |
| S1 | `obj_peek` 三数（连通块/边界边/重合顶点）+ `budget` 过线 | 焊接 / 减面 / 补骨，**再**谈权重 |
| S2 | `glb_gate` 结构 PASS + `rigfit` 不 BLOCKED | 查 5.2 摆位七条（AGENTS §新资产绑骨入口） |
| S4 | `anim_probe` mm + GLB 轨道 span 成对读（`102` 假动画判据） | 打键前没设 `IK_FK=1.0` 就是假动画 |
| S5 | `glb_uv_peek` 岛数 ≤200（采样型取色）/ 糊点定位 | >200 岛只做结构型平涂（`602`） |
| S6 | `deliver --poses` status 推导 | BLOCKED 时退出码 1，`audit`/`where` 定位 |

### 上层：同构件快车道（Tripo 重做线，`116` + `117` + `120` SOP + `122` 工具账）

近三天五资产全走的一条固定链（公共脚本全在 `_rigcheck/`，**不再在各资产 `.work` 手抄**）：

```
量轴向(30秒,目检①) → rigfit 预检 → redo_weld 焊接 → smart_metarig 摆位(103 三命令)
→ tripo_stageb 绑骨 → tripo_finale 重定向+贴图 → redo_idlewalk idle/walk → deliver --poses
```

## 二、输入 / 输出（端到端）

- **输入**：一张立绘或 T 姿图（`107` 合规）→ 生成端出**带 UV+PBR 贴图的素模**（`.glb/.obj`，
  常自带坏绑定——`113` 判词：结构像样权重是坏的，剥骨走自家 Rigify+heat）。
- **输出**：`资产目录/绑定成品/*.glb + .blend`（骨架 73 deform 骨 + 权重 + 动画 + 单图集贴图）
  + 资产根 `asset.json`（status 由事实推导：PASS / PASS_WITH_LIMITS / BLOCKED，known_limits 挂超线读数）。
- **交付口径**：引擎侧可动的中间件（DEF-* 命名），**不是**任何引擎即用成品——到引擎即用还差 S6 五件事（见下）。

## 三、什么定死了 / 什么还没定（这是「五花八门」的收敛判据）

**已固定**（下一件同构件照此走，不改）：

| 项 | 定在哪 |
|---|---|
| S0–S6 状态机与各阶段出口判据 | `003` + `002`（硬门槛） |
| 同构件 8 步链 + 公共脚本入口 | `120` SOP + `122` 工具账（`_rigcheck/redo_weld·tripo_stageb·tripo_finale·redo_idlewalk·rtt_tripo`） |
| 数值口径：四条闸门 + 接缝第五条 + mm 与超线边成对读 | AGENTS 四条闸门 + `001` |
| 权重分路：件=骨域直接指定 / 跨域 heat+吸附 | `119` §四 |
| 贴图：生成端直用 > 本地投影（四条取色路线全灭 `602`）；碎件件单图集化（`702`） | `119` §一 + `702` |
| 格式三腿：交换腿 OBJ / 验收腿 GLB / 交付腿 GLB+.blend | AGENTS 格式三腿 + `002` §九 |
| 数字只认 `blender -b`；重导必重固化（gate 指当前 GLB）；known_limits 重跑必带回 | AGENTS 三条硬规矩 |

**故意留口**（塞进自动链会产出「读数全骗」的假通过）：

1. **30 秒量轴向**（每件朝向不同，抄上件=骨摆进空气，`201`）——目检点①；
2. **face 子树删不删**（按角色五官定，`201/500` FACE_KEEP 对照）；
3. **S6 终产物定调**（`002` §十 五件事：语义骨名 / morph / lookAt / 减面 / 物理）——**8 件交付件的下一步都是它**；
   这是一次**主动推迟的产品决策**（2026-11-28 用户定调「先确保通用性」，管线保持 DEF-* 中间件口径），
   不是流水线坏块。决策记录与选项见 [`ADR-001`](decisions/ADR-001-s6-终产物定调.md)——
   **五件事不是同质的**：语义骨名映射与预算档引擎中立、可单独开工；morph/lookAt/物理要目标引擎先定。
4. **逐资产指针取舍**（莲图集版是否翻主指针、小春 PBR 转正、芳乃眼部 A/B）——见 [`docs/decisions/`](decisions/README.md)。

## 四、各资产现状（2026-11-29 机读，`status.json` + `asset.json`）

> **整表是生成块**（`assets-overview`）：改动任何资产后，先跑
> `python _rigcheck\run.py status .`，再跑 `python _rigcheck\run.py table --write`
> 刷回来——**手改生成块会被 `run.py doctor` 拦下**。
> 「下一步（派生）」列 2026-12-02 起也生成（`docgen._next_of`：`files.stage` +
> `files.outfits.<服装>.stage` + `ADR_PENDING` + `POINTER_CANDIDATE` 拼出来的投影）。
> 这列原来是手写、且本文件自认「不生成，跟着决策走」——于是每推进一个资产它就悄悄变假，
> 正是锐评台账 **R7-F24** 挂起项的正身（本次随 ADR-006 选 A 一起结）。
> **备注列仍是人工**：那是人对着实物写的判断（哪次 refit 补了手指、哪版降存档），没有机读源。

<!-- auto:assets-overview -->
| 资产 | 阶段 | asset_id | 面/骨 | 交付指针 | 下一步（派生） |
|---|---|---|---|---|---|
| 千恋万花-丛雨 | S5 | congyu_tripo | 49,777/73 | `congyu_sym_animated.*` | S5 → 进 S6；服装层 校服 S4、神刀服 S4 |
| 千恋万花-常陆茉子 | S5 | matsuri_tripo | 49,890/73 | `matsuri_tripo_animated.*` | S5 → 进 S6；服装层 休闲服 S4、忍者服 S4 |
| 千恋万花-朝武芳乃 | S4 | 千恋万花-朝武芳乃 | 48,512/73 | `fangnai_sym_animated.*` | S4 → 进 S5；ADR-003 待拍板；服装层 居家服 S4、私服 S4 |
| 千恋万花-蕾娜 | S1 | — | 59,854/— | 未绑骨，无 `asset.json` | S1 → 进 S2 |
| 千恋万花-鞍马小春 | S4 | 千恋万花-鞍马小春 | 59,968/73 | `koharu_sym_animated.*` | S4 → 进 S5；ADR-004 待拍板 |
| 千恋万花-马庭芦花 | S5 | luhua_tripo | 52,158/73 | `luhua_sym_animated.*` | S5 → 进 S6 |
| 战舰少女-独角兽 | S4 | unicorn_ijn | 45,824/73 | `unicorn_tripo_animated.*` | S4 → 进 S5 |
| 樱花云-所长 | S1 | — | 59,938/— | 未绑骨，无 `asset.json` | S1 → 进 S2 |
| 永不枯萎的世界与终焉之花-莲 | S4 | ch_lian | 48,248/73 | `lian_tri_animated.*` | S4 → 进 S5；候选件待翻指针；ADR-002 待拍板 |
| 碧蓝航线-独角兽 | S4 | unicorn | 51,239/73 | `unicorn_animated.*` | S4 → 进 S5 |
| 闪耀星骑士-百可花 | S1 | — | 59,996/— | 未绑骨，无 `asset.json` | S1 → 进 S2 |
| 闪耀星骑士-静羽-心愿 | S1 | — | 54,648/— | 未绑骨，无 `asset.json` | S1 → 进 S2 |

> 全树级待拍板（不点名到件，任何资产的行里都不会出现）：`ADR-001`、`ADR-005`
<!-- src: _rigcheck/reports/status.json=1 -->
<!-- /auto -->

**每件的额外备注**（人写的判断，随决策变，**不生成**；「下一步」看上面的派生列）：

| 资产 | 备注 |
|---|---|
| 千恋万花-丛雨 | — |
| 千恋万花-常陆茉子 | — |
| 千恋万花-朝武芳乃 | 502 refit 补手指 |
| 千恋万花-鞍马小春 | 502 refit 补手指 |
| 千恋万花-马庭芦花 | DEF-spine 751→176mm；旧线 v3/v7 已降存档 |
| 永不枯萎…-莲 | 103 件焊接版；图集版 `lian_tri_atlas_animated` 待翻指针；12-02 搬权重路线实测成立（`说明.md`） |
| 碧蓝航线-独角兽 | 路线 C 52k 底模+烘焙，`118` |
| 战舰少女-独角兽 | 121 线；旧 143 万面件仅静态展示 |
| 千恋万花-蕾娜 | 混元 v1 已产出，rigfit 判定 OK |
| 闪耀星骑士-静羽-心愿 | 混元 v1 已产出，rigfit 判定 OK；Tripo p2 四变体是零 UV 零贴图白模 |
| 樱花云-所长 | 混元 v1 已重生，rigfit WARN：重合顶点 1 / 绕向冲突 1 |
| 闪耀星骑士-百可花 | 用 **v2 多视图版**，帽子已修好、岛最少；v1 帽子坏 |

> 这一张表**只留机读没有的判断**（哪次 refit 补了什么、哪版降存档、选哪个变体当基准）。
> 原来第三列「下一步」写的是 S 几 + 哪条 ADR 卡着——那两样 `status.json` 全都有，
> 手写等于维护副本，R7-F24 说的就是它。

**两列别混**（2026-11-29 修正）：`asset_id` 是 `asset.json` 里的逻辑名（芳乃/小春两件历史上直接用了中文目录名），
**不是**交付文件名；「输出」列才是 `status.json` 里 `files.glb.raw` 指向的当前指针件。旧版本链里
`*_tripo_animated` 之后又翻了 `*_sym_animated`（103 侧偏修复）。
核对命令：`python _rigcheck\run.py status .`

**S1 四件的说明**：2026-11-29 之前本表把这四件写成「S0 待生成 / 生成件丢失」，是**错的**——
生成件当时已在盘上并过了 `rigfit`；照着旧表走会白花积分重新生成，现已改正。

**待拍板决策（全树共 5 条）** → 决策记录在 [`docs/decisions/`](decisions/README.md)：
S6 定调（`ADR-001`，全 8 件卡此）、莲图集翻指针（`ADR-002`）、
芳乃眼部 A/B（`ADR-003`）、小春 PBR 转正（`ADR-004`）、
两仓分治复盘（`ADR-005`，含 help 独立文件建议 ②）。

## 五、读法约定

- 全量文档索引 → `docs/README.md`；逐资产明细 → 各 `说明.md`（阶段指针落点）；
- 机读现状 → `python _rigcheck/run.py status .`（秒级，红=成品或输入丢失）；
- 接手单件 → `python _rigcheck/run.py brief . --asset X`（该件该读什么 + 要重新生成什么）；
- 同构件进门 → `docs/120` SOP 八步，两处目检其余全自动。
