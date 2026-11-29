# 900 · 全树总览：整条流水线 + 各资产输入/输出 + 固定与未固定（活文档）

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
3. **S6 终产物定调**（`002` §十 五件事：语义骨名 / morph / lookAt / 减面 / 物理）——**全树 8 件交付件全卡在这**，定调前不动手；
4. **逐资产指针取舍**（如莲图集版是否翻主指针 `702`、小春 PBR 转正）——见下「待拍板」。

## 四、各资产现状（2026-11-29 机读，`status.json` + `asset.json`）

| 资产 | 阶段 | asset_id | 面/骨 | 输出（绑定成品，= `status.json` 当前指针） | 下一步 |
|---|---|---|---|---|---|
| 千恋万花-丛雨 | S4 完 | congyu_tripo | 49,777/73 | `congyu_sym_animated.*` | S6 等定调 |
| 千恋万花-常陆茉子 | S4 完 | matsuri_tripo | 49,890/73 | `matsuri_tripo_animated.*` | S6 等定调 |
| 千恋万花-朝武芳乃 | S4 完 | 千恋万花-朝武芳乃 | 48,512/73 | `fangnai_sym_animated.*` | 眼部 A/B 待决策 + S6 |
| 千恋万花-鞍马小春 | S4 完 | 千恋万花-鞍马小春 | 59,968/73 | `koharu_sym_animated.*`（502 refit 补手指） | S6；PBR 转正待拍板 |
| 千恋万花-马庭芦花 | S5 完 | luhua_tripo | 52,158/73 | `luhua_sym_animated.*`（DEF-spine 751→176mm） | S6；旧线 v3/v7 已降存档 |
| 永不枯萎…-莲 | S4 完 | ch_lian | 48,248/73 | `lian_tri_animated.*`（103 件焊接版）；图集版 `lian_tri_atlas_animated` 待翻指针 | S6 + 图集版取舍（`702`） |
| 碧蓝航线-独角兽 | S4 完 | unicorn | 51,239/73 | `unicorn_animated.*`（路线 C 52k 底模+烘焙，`118`） | S6 |
| 战舰少女-独角兽 | S4 完 | unicorn_ijn | 45,824/73 | `unicorn_tripo_animated.*`（121；旧 143 万面件仅静态展示） | S6 |
| 千恋万花-蕾娜 | S0 | — | 待生成 | — | T 姿图已备，**待积分**生成 |
| 闪耀星骑士-静羽-心愿 | S0 | — | 待生成 | — | T 姿图已备，复用 502 `run_gen3d` 注入，需积分 |
| 千恋万花-樱花云-所长 | S0 🔴 | — | 生成件丢失 | — | 找回 `obj原始模型/` 或重走 S0 |
| 闪耀星骑士-百可花 | S1 | — | 无 asset.json | — | 目录未开档，先读 AGENTS 死路表 |

**两列别混**（2026-11-29 修正）：`asset_id` 是 `asset.json` 里的逻辑名（芳乃/小春两件历史上直接用了中文目录名），
**不是**交付文件名；「输出」列才是 `status.json` 里 `files.glb.raw` 指向的当前指针件。旧版本链里
`*_tripo_animated` 之后又翻了 `*_sym_animated`（103 侧偏修复），本表此前 5 行还停在 tripo 旧指针——
以机读为准，手写表只做快照。核对命令：`python _rigcheck\run.py status .`

**待拍板决策（全树共 4 条，都在上面表的「下一步」列）**：S6 定调（全 8 件卡此）、莲图集翻指针、
芳乃眼部 A/B、小春 PBR 转正。

## 五、读法约定

- 全量文档索引 → `docs/README.md`；逐资产明细 → 各 `说明.md`（阶段指针落点）；
- 机读现状 → `python _rigcheck/run.py status .`（秒级，红=成品或输入丢失）；
- 接手单件 → `python _rigcheck/run.py brief . --asset X`（该件该读什么 + 要重新生成什么）；
- 同构件进门 → `docs/120` SOP 八步，两处目检其余全自动。
