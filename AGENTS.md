# assets-3d-model — 3D 资产全平台共享区

**新 AI 入口：`.agents/skills/3d-asset-pipeline/SKILL.md`**（项目级 skill，随仓库走；住隐藏目录 `.agents/`，列目录看不到，直接 Read；`git ls-files .agents` 共 34 件全部入库）。
任何建模资产任务先加载它——它判阶段、给命令、按一层深 references 指到 `docs/`。本文件只留 always-on 硬规矩与快速上手表，证据归 skill 的 references。

进目录做任何交付前先读 `docs/`（索引 `docs/README.md`），再动 `_rigcheck/`（工具与数据）。
分仓（六仓，`docs/740`）：`docs/`=经验/报告/决策；`_rigcheck/`=纯代码库；`_rigcheck/reports/`=独立账仓（账进它、料不进任何库，`docs/219`）；
`rigcheck-dist/`=**成品区**（绑定工程 `.blend` 直接入库=工程源、权威 `asset.json`+S4–S6 日记同址；glb 等派生产物不入库防双源，按需挂 Release）；
`rigcheck-assets/`=资源区（生成侧不变量含生成源/参考图字节+S0–S3.5 日记，**禁塞成品/状态/交付日记**）；
`rigcheck-binding/`=绑定过程石山（大字节排除、试验 `*.py`+`*.md` 进库）；
主仓只收 `*.md`（根 `.gitignore` 白名单），成品资产用用户语言文件名（搜索工具因此不可靠）。
开工按 `docs/README.md`「每轮注意力预算」：一轮一个主问题，先写范围、停止条件、读取预算，按需 Read/Grep，不整树/大文件全量展开；
一轮最多 3 个写入 agent。对照试验要留证据。
**写法规矩**：本文件只写会改变行为的规则（一行触发器 + 指针），超过 3 行就下沉 `docs/`（归档 `docs/149`）。
**新建 docs 必带四行头部**（`> 一句话 / > 服役 / > 来源 / > 状态`）；索引是 `auto:docs-index` 生成块，手写索引行/漏头部由 `docslint` 判红；回填跑 `_rigcheck\docs_meta.py --seed / --reclass`（`docs/decisions/ADR-006`）。
请尽可能避免往`App.js`塞代码，采用工厂编排更佳。

## 快速上手（先照这张表跑，别一上来遍历 docs）

| 我要做什么 | 一条命令 | 详读 |
|---|---|---|
| **先查这活干过没**（接手第一步） | `python _rigcheck\run.py brief . --asset X`——「已登记」= 生成批登记跑过，别重跑 | `docs/705` §四 |
| 生成批登记（多变体/zip/纯 GLB） | `python _rigcheck\run.py genintake <资产目录> --zip <包/文件/通配>` | `docs/705` |
| **单件 S3 总判定** | `python _rigcheck\run.py s3gate x.obj\|x.glb`（三数+逐件+UV+预算，pass/fail 进退出码；未焊/碎件不上闸，目视人工出口） | `docs/222`、`704` §八 |
| **原生多部件 GLB/OBJ 逐件审计** | `python _rigcheck\run.py multipart x.glb\|x.obj --out 读数.json`（L0 引用闭合+逐件 UV/岛/贴图/POT/小图/draw call；GLB 直读不转 OBJ，观感密度仍归 `glb_uv_peek`） | `docs/751` |
| 散件/zip 落 Downloads 待认领 | `python _rigcheck\run.py intake [--file x.zip]` | `docs/122` |
| 建全新角色目录骨架（S0，别手搓 mkdir） | `python _rigcheck\run.py new-asset X [--source tripo3d-p2] [--dry]` | `docs/142` E6 |
| 绑骨前预检（BLOCKED 就别开绑） | `python _rigcheck\run.py rigfit x.obj\|x.glb` | `docs/111` |
| **绑完 / 交付前查拆分形态**（合并件直接退 1） | `python _rigcheck\run.py splitgate x.blend\|x.glb` | `docs/1018` |
| 出库交付 | `python _rigcheck\run.py deliver --asset X --blend x.blend --glb x.glb --out rigcheck-dist\<资产>\asset.json --poses` | `§出库路径` |
| 接手/全树现状（秒级不开 Blender） | `python _rigcheck\run.py status`；单件 `run.py brief . --asset X` | `docs/003` |
| **多服饰** | 先读断点矩阵 `docs/715`；叠加 `run.py overlay --asset X --outfit 服装 --glb y.glb`；二套交付 `run.py deliver --outfit 服装`（写 `files.outfits`）；立绘 `manifest.py --ref-view 服装.character_art=REL`。**生成源目录形状看 genintake 的 `dst`，别猜版本子目录**（`docs/713` §二.2） | `docs/1001`；串台 `docs/716` |
| 贴图阶段数岛（>200 禁采样取色） | `python _rigcheck\uv_peek.py x.obj`（原始+焊后双口径，闸门认焊后）；GLB 用 `glb_uv_peek.py x.glb` | `§贴图阶段入口` |
| 改 `_rigcheck` 代码后自测（23s） | `python _rigcheck\run.py selftest [--only 子串]`——cwd 固定主仓根 | `docs/220` |
| 开控制台 GUI | `python _rigcheck\run.py serve` → http://127.0.0.1:8123 | `§资产控制台` |

读法：**本表 → 对应阶段章节 → 章节末尾指针**。表里没有的再 Grep 关键词。

## 开新活先读死路表（同一堵墙别撞第二次；全树数据 `docs/001-RIGCHECK.md`）

| 撞过的墙 | 结论（触发器） | 证据 |
|---|---|---|
| 改权重救丛雨 | 98.9% 主导骨==空间最近骨，三方向改判全失败 | `docs/200` |
| 上 autorig / 整包换 ARP 骨架 | 骨架是负担、权重才是值：只搬权重回 24 骨 → 最坏 92.7→46.8mm、超线边 1,674→390；ARP 导出 339 joint/29 根带权重 | `docs/100` |
| VRMify / 外部工具救存量 | 只吃 PMX、QA 只验 schema；外部工具 4 仓库 2 死链、无自动生成发丝/裙摆二级骨 | `docs/101`、`docs/006` §4 |
| 直接给 Rigify 打 FK / 用简骨 Animate 接 IK / 拿控制骨摆姿 | 三类同族：**先确认通道真驱动下游**（IK_FK 默认 0=IK 生效，FK 键被吞；84 条 BBone 驱动硬拒；控制骨是空壳，转 65° 下游全 0mm→「腋下撕 62 倍」是假读数）。**摆姿前跑骨跟随表，全 0 就换通道** | `docs/102`、`docs/175`、`docs/176` §五、`docs/179` |
| 换权重源救 73 骨形变 / 修 ARP 过出库闸 | 三臂实测 Rigify 现权重最平衡；ARP 上臂 45.6% 给 `shoulder`、32.3% 给控制骨，过闸=重做分层，不如只搬权重 | `docs/168`、`docs/178` |
| 把「整体转动」当形变噪音 | `gt_2x` 是**边长变化**不是位移倍数：`c_root_master` X-45° 1,654 条 >18mm=真撕裂；两口径分叉看 `reasons` | `docs/178` §四/五 |
| 把「脸串色」当沟槽渗色直接 padding | Tripo 脸是多壳多岛碎片（茉子 v3 1,568 壳）：逐岛抹色=马赛克、沟槽 padding 只改善 0.35%。**先跑 3D 连通壳计数**，碎壳脸回生成端局部重绘 | `docs/721` |

**同一堵墙**：17 骨 × 143 万面 = 面骨比 8.4 万:1；不先减面/分件/补骨，换工具/调权重/读论文都是原地转。补骨有效但有限：孤岛骨链削 Idle 23%/Wave 17%，跨关节长壳要中继骨链（`docs/200` 末节）。

## 出库路径（一条命令）

```powershell
python _rigcheck\run.py deliver --asset ch_x --blend x.blend --glb x.glb --out rigcheck-dist\ch_x\asset.json --poses
```

坑（`docs/149` §二、`docs/181` §四⑤）：**`--poses` 必带**（否则 .blend 读数冒充 GLB）；**重跑 deliver 洗掉 known_limits**（带 `--note` 或事后 `manifest.py --gate/--probe/--anim` 固化，不必重跑探针）；
**手工 `--gate` 必须指当前 `--glb`**（按路径匹配，指旧件整段静默消失）；**`--ref-view`/`--ref-art` 是 refs 入口不是重建入口**——单跑会洗 bind/清指针/丢 geometry（已修为 metadata-only，由 `toollint/manifest-ref-safety` 闸拦截）。

按序跑 结构→绑定→形变→动作→`asset.json`，`status` 由事实推导，BLOCKED 退出码 1。排错 `run.py audit --blend x.blend`（硬分段/错绑）、`run.py where --blend x.blend --bone chest`（定位到边）。
结构闸门（只扫资产目录，生成源件列「素材」不计判定/读数仍进 gate.json，`--all` 全树，`docs/191`）：`python _rigcheck\run.py gate .`
全树刷新（秒级不开 Blender）：`python _rigcheck\run.py status`——红=成品或输入丢失（退出码 1），机读落 `_rigcheck/reports/status.json`，与手写冲突以它为准（`docs/003` 规则 4）。
**首屏判定不出现裸 PASS**：`status`/`brief` 第一行是「判定 ｜ 结构 ｜ 形变超线」；交付件形变未过闸一律 `DEFORM_FAIL_KNOWN`，S1 件只写 `S3_PASS`（`docs/759`）。
接手现状 `run.py brief . --asset X`；观感要图 `run.py shots --glb x.glb`（只渲不判，`docs/110`）；目视判定（渲染→逐项问→三态记录→写回，AI 不出观感结论）走 `_rigcheck\view_compare.py`，规范 `docs/1007`。
**模型在生成阶段就有问题 → 告知用户局部重绘。**

**文档机器数字不手抄**：`run.py table --write` 回填生成块，`doctor` 抓「文档写的≠机器算的」，手改生成块被拦、记号别进代码围栏、`说明.md` 阶段指针仍手写、工具计数认工具仓 HEAD（`docs/149` §二）。
**锐评只读、结论进台账**：唯一存放处 `_rigcheck/reports/critique/ledger.json`，索引 `docs/critiques/README.md`，校验 `run.py critique .`（挂 `doctor`）；数值类回 `blender -b` 复核，不改交付件/`asset.json`；写台账只 `critique_log.py --add-round/--add-finding`（`docs/critiques/README.md` 头部、`docs/194` §七）。
**账仓「已跟踪却不在盘」= 未提交删除**（`toollint/accounts-missing` 硬拦，`docs/720` §七）：提交删除或还原，别红着跑 `table --write`。
**文档 `reports/` 死指针在正文自陈**（`docslint` 第⑤条硬拦，措辞表 `_rigcheck/docs_lint.py` 的 `RE_SELF_DECLARED`），别靠机器侧名单豁免；新增死链一律出红，未销账查 `run.py dead-evidence .`（退出码 1）。
**「重导过没重固化」认冻结指纹 `files.glb_sha/blend_sha`**，五种新鲜度状态见 `docs/194` §二。

**设定图叠模型正视图**：`run.py overlay --asset X`（不给 `--ref` 自动取 `asset.json` 的 `refs.character_art`；`--all` 全树、`--check` 指纹秒级，跨版本比较前先 `--check`）。**辅助尺子不是闸门**（读数三坑 `docs/149` §二：先看 `model_clipped`/躯干对齐/`chirality_*`）。
**白模对照**（`docs/223` §七）：`run.py overlay --glb x.obj --ref views/back.png --view back [--front +X]`；判桥看躯干带宽度误差，只认同批横向比值（绝对地板被姿势差假触发）。
**基准立绘登记在 `asset.json`（`manifest.py --ref-art`），别在命令行敲路径**。
**素材页两套立绘堆一起/三视图不显示**：refs 失效+推测层不隔离+`views/` 被跳过（`docs/138` §五）。

## 生成侧入口（图片 → 网格）

**参考图先合规**（`011` §2.2、`014` §4.2）：原画直喂 = 杂色/描边被当纹理+阴影烘死；先炼**手办图**（硬体块、部件单色、无描边、无杂阴影；设计细节全保留 > 只去三样，逐部件打勾，翻车 `405`），九特征点（眼/眉/鼻/嘴/发际/耳/肩/手/脚尖）缺的先补全。
**两条口径别混**（`docs/107`）：贴图投影用「手办图」（`405`），Tripo/WorkBuddy 生成网格用「`clean lineart`+`flat colors`+浅灰底」；提示词一律英文（SD1.5 CLIP 不吃中文）。
**缺件先查台账 `603`**：缺顶点（手指/发丝/眼部）回生成端补；缺骨/权重/色脚本侧补。生成接口约束 `docs/004`；本机已有 blender，**别重复搭 html 查看器**。
**权威源与白模分工**（`docs/116` + 3d-asset-pipeline skill 的 `s3.5-uv`）：白模过检后分流——A 整模/单网格走 **S3.5a Tripo Studio 网页 Smart UV**：展 UV 后 **Save，再导出 UV-only GLB/OBJ**，导出件带当前布局（未 Save 的导出件带上次已保存/导入默认 UV），本地 `uv_peek`/`glb_uv_peek` 过闸 → S3.5b 贴图；B 拆分/多部件直接 S3.5b 贴图、不展 UV（`docs/730`）。**贴图/PBR 图由生成端或 S3.5b 提供**；`602` 四条取色路线的适用范围限定在洗白丢 UV 后的采样型取色。剥坏绑定走自家 Rigify + `rtt_tripo.py` 交付。网页版选**三角面**；拆件可但**贴图落单图集**。
**本地 quad remesh 不是默认步骤**：判据是生成端贴图是否可接受——可用就保留原网格重绑，不可用才 remesh 且等生成端贴图。
**多变体登记**（`docs/119` §五）：一次出 4 变体**全部保留登记**，不挑一版走人；一条链 `run.py genintake <资产目录> --zip <包/通配>`（`docs/705`），坏件局部重建。素体进门只见数字不见分色图 = 多层 model_dirs 断裂（`docs/151`），分色图按需触发。
**格式三腿分治**（`docs/119`、`docs/002` §九）：素模/贴图交换与 `.work/` 中间件**默认 OBJ**（FBX 无纯 Python 读取器，`114`），形变/动作探针例外只认 GLB，交付腿 GLB+`.blend`。
**未绑生成件 OBJ 进门先焊**：`obj_peek.py x.obj` 看连通块/边界边/重合顶点；块数按索引不按坐标（零容差≈0.1mm，容差不是变量别调，`docs/712`），观感上焊前焊后一样别用眼睛判；带贴图 GLB 过焊接链已修（`docs/1004`）。
> ⚠️ **「先焊」只管未绑生成件：已绑权重资产禁止焊**——耀星 Body 17,510 共位点全跨壳（权重差 p99 1.0），焊了就撕（commit `091dc17` 留档）。**先看有没有权重，有权重不许动拓扑**（除非重刷权重+重测）。部件拆分定调 → `docs/1003`。
**朝向别靠眼睛/脚部几何**：只用 `python _rigcheck\facing.py x.glb --json`（骨）或解 GLB 矩阵；OBJ 导入 90°X 只是 Y-up→Z-up，Tripo 源朝 +X（`forward_axis='NEGATIVE_X'`，绑骨前 `Ctrl+A`），**交付件 8/8 实测朝 −Z（定稿，`docs/172`）**。
**两个 canonical 别混**：`facing_spec_ok`=朝向轴合规，`l_side`=左右骨标注 canonical（后者错≠镜像，对调骨名+镜像权重，转 90° 没用，`docs/017` §七）。

## 贴图阶段入口（S5；教程 `010`/`014`，实测 `602`/`603`/`405`）

- **动手前先数原始 obj 有没有自带 UV+PBR**（最易被跳过）：`grep -c '^vt ' obj原始模型/*.obj`+ls 同目录 basecolor。有 UV+PBR → 直接接 Principled BSDF 导 GLB、**别走投影链**；**零 UV 单网格 → 先走 S3.5a 网页 Smart UV**（Save 后导出 UV-only GLB/OBJ，本地读数过闸）再 S3.5b 贴图；**拆分件**直接 S3.5b，不展 UV；只有不走网页时才考虑投影/色块且受岛数闸卡（`docs/603`）。
- **先出像素对齐参考图再谈贴图算法**：同相机渲「四视图+深度+带遮挡线框+透明底」复合图（`010` §3、`405`）。
- **岛数闸门**：UV 岛 **>200 → 不做岛选拆件、不做反投烘贴图**（芳乃 1,294/芦花 3,493 复现）；数岛 OBJ `uv_peek.py`、GLB `glb_uv_peek.py`；闸门只管采样型取色，结构型逐岛平涂不受限（`106`）。
- **跨版比岛数先认焊后口径**：排序只认 `uv_islands_welded`（0.1mm 虚拟焊后），原始数被同坐标重复顶点切碎（茉子私服原始 2,257/2,207/2,039 → 焊后 562/630/629），一壳多岛是 UV 缝不是未焊（`docs/723`）。
- **取色路线四条全灭，贴图优先生成端解决**（`602`、`405`）；本地只做 AO/修色/known_limits。道具过 `run.py budget . --tier prop`（≤1,500 面），贴图边长 2 的幂。
- **数值验收通道**（`012` §2.2）：`blender -b x.blend --python _rigcheck/bone_dump.py -- --out bones.json --step 8 --deform-only 1`，边界点加 `VIRT-*` 辅助骨（use_deform=False）。
- 各阶段翻教程哪一节：`003-PIPELINE.md`「教程 → 阶段分发表」（唯一分发点，别处别复制结论）。

## 入场预算（硬门槛：不过就不许往下走）

**门禁不是参考值**：`budget` 不过就停手——先减面/分件/补骨再谈权重；绑不动先查规格别先查权重。标准 `docs/002-ASSET_STANDARD.md`：
`python _rigcheck\run.py budget .`（`--tier mobile / pc / vrchat-pc / quest / prop`）
- **三角面**：可动 ≤3.5 万（移动/网页）、≤8 万（PC），静帧高模不限；**AI 生成件默认 PC 档**，别为凑移动档减生成端面数（减面=丢 UV+贴图，`119` §二）。
- **骨数**：唯一权威 `_rigcheck/rigcheck_util.py` 的 `BUDGET_TIERS`：PC 150/移动 90/VRChat-PC·Quest 75，含手指链。**别用旧口径「≥60」**（`docs/002` §五）；17 根只 VRM 形式合规，没手/表情/发丝。
- **面/骨比**：>2,000 硬分段必现，>10,000 等于这根骨绑不动这块面（VRoid 样本 173）。
- **道具/静物短路**：`--tier prop` 走 S0→S1→prop budget→S5/S6，跳过 S2–S4（`013` §2.1）。

## 验收口径：闸门与尺子（分类总表 `docs/149` §一）

**一个词几个意思先查术语表 `docs/017-GLOSSARY.md`**（交付/阶段指针、两个台账、四个形变数、五种新鲜度状态），新文档用规范词别造别名。
**四条闸门（唯一验收口径，pass/fail）**：结构=`RIG_NO_SKIN`（有权重无骨架=引擎静态模型）；绑定=`weighted`<顶点数（权重空的）；形变=单骨 ±45° **超线姿态数>0**（`over_line_poses`/`failed_poses`，**别与超线边 `over_total`/`gt_edge` 混读**，分母不同，`docs/017` §四），必须写进 `known_limits`；动作=自带动作超线=权重或关键帧错，不是风格问题。
主指标**边长绝对增量(mm)**，gate=身高×0.9%，别用拉伸比；**指标成对读**（峰值 mm+超线边数，只盯峰值会被骗）。
**台账四数各是什么别互相冒充**（峰值/worst[0]/over_total/failed_poses）：worst[0] 是「撕边最多」不是「撕最大」，标数带口径（曾低报 3.6~16 倍），认 `worst` 指纹（bone+max_mm+gt_edge，`docs/194` §一、`docs/181`、`docs/166` §八）。
**有判别力的是量级**：修复目标=超线边回几百、最坏 mm 回三位数，不是归零（商用模型也 22–49% 单骨超线）。`known_limits` 带版本号、跨件比 `over_total` 先归一面数；**碎壳脸看焊后壳数、串色面看 UV 岛，两数别混**（`docs/721`）。
**报告项（不进 pass/fail，但必须跑/看）**：接缝错位 `seam_slip.py`（硬分段+分离壳骗过主指标，边长没变却错开 75.8mm；分同壳/跨件、看 p95）；骨在不在肢体里 `asset_rig_frame.py`（J1–J4，`docs/129`/`503`；**朝向判据只读骨架，骨架能自洽胡说**，`facing.py` 必须配网格侧交叉验证）；overlay/shots/defect viewer 是辅助尺子，数值只认探针。

## 试验前预检（跑工具前 3 分钟写三行）

上任何新工具/新管线前写三行：①工具的前提假设（岛数/件数/格式/拓扑来源）②我们的资产差在哪（逐条对）③预期产物与验证口径。
依据：OpenAGI 反投跑通全链才发现 1,294 碎岛 vs 少岛假设不匹配，全白跑（`docs/404`）。

## 硬规矩（都踩过；证据指针在条末）

- **数值只认 `blender -b`**（GUI 有状态，丛雨 Idle 读成 689mm 真实 93.3mm）；探针读前先 `riglib.clear_pose()`。**`.blend` 视口≠GLB**（修改器栈不导出）；交付数字只认 `glb_probe.py -- --glb x.glb --out r.json --poses`。
- **JSON 自查≠引擎验收**：VRM 0.x licenseUrl 被 three-vrm 拒载整文件，三关全绿也抓不到（`docs/733`）。
- **交付判据只走 `--out` JSON**，不开第二条文本通道（`parse_bind` 正则回退已删；`records` 缺失/空即 rc=2，`docs/220`）。
- **先查已撞的墙再挖新工具**：进 `_rigcheck/reports/`、`docs/` 的 `*_TRIALS.md`/`*_NOTES.md` 扫一眼；四条线曾各自独立得出同一结论。
- **上游 `upstream/`（本机本地、不进库）引用前先看 `docs/735`**：外部实测≠本项目读数，多数无再分发授权（别搬代码/模型/素材）。
- **子代理/审查报告的「文件:行号」是快照不是事实**：动手前按符号名 grep 重定位，数值回 `blender -b`；**建议项先查有没有已定案的相反决定**（两批实测有假结论，`docs/149` §二）。
- **路径只写仓库相对路径**：写侧 `rigcheck_util.repo_rel`、读侧 `resolve`（`docs/217` §三）；复发由 `toollint/readout-abs-path` 硬拦（原账 `docs/183`）。**闸门判「仓内路径」不许把仓根写死**——从传入 root 运行时算，`--root` 同时驱动扫描范围与相对化基准（`docs/738` §四·补之二）。**判路径死不死先量基准目录**（脚本配置常存资产内相对路径，`tripo_move_to_sym.py` 因此被误判退役；`unbound_scan` 已补，`docs/215`）。
- **文档引用工具仓提交哈希先 `git -C _rigcheck cat-file -t` 验**，不可解析加注别删引用（历史重写废过 8 篇，`docs/215` §三）。
- **改 viewer JS 后跑 `doctor/viewer_js_syntax` 即可**：顶层 `let/const` TDZ、import 与顶层函数重名（`node --check` 按 CommonJS 抓不到）都由它按 `.mjs` 硬拦（`docs/147` §五 B12、`docs/152`）；本文件不再抄病理。
- **顶点组索引≠骨枚举序号**：读某骨权重重心一律先 `mesh.vertex_groups[g.group].name` 再按名字找骨（`docs/504` §五）。**「标注左右对不上」先量网格**，别把几何 bug 做成标注 bug。
- **「负体积」只在闭合件上认、「开放薄面」不是缺陷**：`part_peek` 的 `vol_na`/`topo` 只作信息位、不拼 `suspect`（637 负体积 632 是开壳，`docs/709`/`712`）。
- **判据类别只认 `rigcheck_util.FLAG_SPEC`**：改完跑 `toollint.py --write-viewer-contract` 重生成 `readout_contract.js`，前端只 import 它，`toollint/flag-spec-mirror` 硬检过期与前端再抄（`docs/707`）；**镜像闸绿≠覆盖到**，先确认判据已导出，没导出时手抄是唯一可写形态（`docs/213`）。
- **别在任何渲染/比对脚本里硬编码朝向**：每件导入先 `facing.py` 判（`run.py shots` 已自动判，`docs/125`）；**零骨架白模用 `run.py objface x.obj`**（`docs/184`）。轴向按生成线成族（Tripo p2 ±X、混元 3.x ±Z，`docs/184`）。
- **关节布线口径分两档**：`run.py loops x.obj`（已并进 `rigfit` ⑧）；「≥3 圈循环边」只在 quad 流成立（Tripo 72–82% 四边面，混元 0% 只有密度代理，死路 `docs/184`）。
- **量任何东西前先认「当前指针件」**：交付件是 `asset.json` 的 `files.glb`，**文件名≠指针**（`*_sym_animated.glb`/`*_tripo_animated.glb` 同目录并存骨架不同），拿错全废。**四条闸门全过≠资产可用**，还要查「骨在不在肢体里」。
- **形变页接缝全量真值**：probe 先对骨架名、按「精确指针 stem+全量件」重出（`docs/703` §八/九），旧骨架 probe 喂指针 GLB 会静默 skip 写零姿态假件，`REFUSED_EMPTY_DEFORM` 已拦；落位计数会漂，现判认 `docs/703` §九矩阵（R27-F2 挂起）。
- **overlay 读数只在同一版工具下横向比**：读数 JSON 带 `tool_version`/`glb_sha256`，工具一改或交付件一重导就作废。
- **性能/口径改动先取基线，基线从 HEAD 来**：同工作区多会话并行，就地替换会盖别人未提交改动；一律 `git show HEAD:path` exec 成新模块或 `git archive` 解临时目录。A/B 只认**整入口+新进程+双向交替**——同进程换序给过反号结论（`docs/189` §四）。

## 资产控制台

入口：仓库根 `python _rigcheck\run.py serve`（127.0.0.1:8123），`run.py` 命令表是唯一入口清单；`/api/status` 带 `viewer.sha`（改后端没重启页面会说「跑的是旧代码」）。换机器双击 `_rigcheck\serve.cmd`（先切 UTF-8、纯 ASCII+CRLF）；同端口重复启动被拒（`docs/146` §五）。AI 走 `/api/status`、`/api/analyze`、`/api/defect`（`docs/105`）。
defect/animdefect 读数按资产分目录 `reports/defect/<资产目录名>/`（**目录即归属**，别平铺到根）；`anim_defect_export.py` 出动作 defect（`docs/506`）；`defect_export.py`+`defect_viewer/` 叠加渲染（数值仍只认探针）。
**形变页跨资产误读窗口**：切资产后 URL 的 `data=` 不改，警告条常亮+一键切回，别把别人读数当本件判（`docs/193`）；**形变页数字是诊断读数不是交付判词**（交付认 `asset.json` 的 `known_limits`/`over_total`+`glb_probe`，机读最坏骨走 `snapshot().poses[].bone`）。
**变体页收纯 GLB 源**（`docs/704`）：`part_peek`/`obj_three` 支持 `.glb`（只几何/分色），跨源按 `curGen` 过滤。**UV 页认读数不认阶段指针**（`docs/195`）：只 `uv_reports==0` 才置灰；配色绝对阈值 500/2000/10000 单源在 `rigcheck_util`；①方法轨是信息条，③成本轨才有行动。
**阈值/判据码改单源再生成**：改完 `toollint.py --write-viewer-contract` 重生成 `readout_contract.js` 并 import，`toollint/uv-mirror`/`uv-code-tables` 硬检过期，别手抄第二份（`docs/213` §八）。
看视口不产数值：`python _rigcheck\bl_bridge.py shot --out x.png`（别为看视口装 MCP）；看首页整幅：`python _rigcheck\home_shot.py --asset X`（CDP 无头截图，`docs/150`）。
**AI 操作契约**（`docs/152`）：`defect_viewer/contract.json` 是选择器与 URL 参数唯一清单，`doctor/viewer_ai_contract`+`viewer_contract_check.py` 双校验。**无障碍契约**（`docs/154`）：同文件 `a11y` 段，`doctor/viewer_a11y_contract`+`viewer_a11y_check.py` 双校验（项数别在 AGENTS 抄，`docs/194` 判过是错数）。脚本读状态走 `window.__V.snapshot()`、超线边走 `#edgeTable` 文本表，别猜 DOM。
**前端已分模块**（`docs/169`）：纯工具/舞台/缓存/配置/UI 域在 `defect_viewer/js/*.js`+`viewer.css`；新代码准入=不读顶层可变状态才可外提，读 `gate/D/stat/curAsset` 的编排留 app.js。

## 新资产绑骨入口（2026-11-27 茉子实测）

生成件默认无骨架，走 **Rigify 带手指 metarig+骨热**（Blender 5.2 内置），别拉外部工具；论文只验闸门不给 gate 答案（`docs/007`）。动权重/绑骨方案前先查文献对标（清单 `docs/007`、范式 `docs/185`、判据对照 `docs/709`）。
**权重分路看件-骨域对齐度**（`docs/119` §四）：件边界对齐单骨影响域（解剖边界/硬质附件）→ 件→骨直接 1.0；跨关节长壳与自由拆件 → heat+零权重吸附；跨多骨域的件硬整件绑死必撕裂。
**长壳先判「壳独立不独立」再选手术**（`docs/173`–`176`）：独立壳按连通壳拆出→2 级骨链→按高度/弧长 `smoothstep` 权重（抬相邻骨 30° 位移=0、动挂点骨局部残差≈0）；焊合壳（大袖+躯干+长发同壳）剥不出来、加骨链必撕袖根，只能 band 内权重平滑、判据换边长拉伸倍数（p99≈1.1，>2× 红线）。**同族第三次踩坑见 `docs/176`**。
**绑前 30 秒预检**：`run.py rigfit x.obj|x.glb`，BLOCKED 别开绑（`docs/111`）。流程要点（`docs/103`/`300`/`500`/`201`/`601`）：
0. 摆位可走 ARP AI 自动化（DEF-spine 134mm 优于手写 220mm）：smart_render→smart_joints→smart_metarig，只支持站立 A/T-pose，手指推理默认不启用。
1. 生成端先控面 `--face-count 60000`（默认 50 万是存量 143 万面元凶）。
2. metarig 按实际关节逐骨摆位，不整体缩放/旋转 T-pose；**抄别件 rig 模板前先量本件轴向**，GLB 转 DEF-thigh 45° 数腿区被驱动顶点占比。
3. **形变只在导出 GLB 上量**（`glb_probe.py --poses`）：Rigify `DEF-*` 带 `COPY_TRANSFORMS`，`.blend` 里转被覆盖→空跑假通过。
4. `deliver --poses` 假通过已修（skipped/blocked 自动用 glb_probe 补跑），交付后仍单独复核。
5. **挡不住的别硬修**：`DEF-spine` 45° 的 182mm 是几何必然，四次实验全无效（`docs/300`），写进 `known_limits` 别试第五种。
6. metarig 摆位链式走（human metarig 无 neck/head，`spine.004/005/006` 是颈头）；generate 前恢复默认 CONN、**一律删 face 子树**（表情走贴图/morph，−49%）。
7. **heat 全零/GLB 链骨断裂**（`docs/601`）：删零面积面/零长度边；二级链骨要 DEF- 前缀+use_deform=True+父骨换 DEF-*；后台摆姿读 evaluated mesh、转 IK 目标不转 FK。

## 目录约定

- **权威 `asset.json` 在成品区 `rigcheck-dist/<资产>/`**（日记同址规则，`docs/740`）；资源区/主仓不留第二份状态台账。每资产在其**成品区资产目录**（`rigcheck-dist/<资产>/`）放一份 `asset.json`（`manifest.py` 生成、`status` 由事实推导、不手填），子目录旧副本删。**阶段指针机读真源在台账、按服装层**：`files.stage`/`files.outfits.<服装>.stage`，入口 `manifest.py --stage S4 [--outfit 服装]`；`说明.md`「下一步」只写当前 S 几+下一阶段命令（状态机 `docs/003`），不符报 `STAGE_LEDGER_CONFLICT`/`MISSING`；旁套读数进 `files.outfits` 不开第二份 `asset.json`（`docs/1001`）；候选件 `asset_*.json` 报 `POINTER_CANDIDATE`、待拍板 ADR 报 `ADR_PENDING`（`docs/1005` §七）。
- 脚本只进 `_rigcheck/`、文档只进 `docs/`（`_rigcheck/reports/` 只放数据不放 `*.md`）；资产目录只放资产、`asset.json`、该资产的 `说明.md`；`dbg_*`/`diag_*` 属中间件不进交付目录，同资产多版本用 `-vN` 不覆盖。
- **新交付件落成品区 `rigcheck-dist/<资产>/<服装>/绑定工作区（<生成线>）/`**（`docs/740`，取代旧 `绑定成品/` 平铺，`docs/738` 方案 F）：平铺目录把「服装×生成线×版本」压一层，是「文件名≠指针」的来源；`status` 报 `LAYOUT_FLAT` 黄旗，**老件不迁**，出第二套服装时按需搬+同步改指针；落点算 `python _rigcheck\deliver_layout.py --asset X --outfit Y --line Z`。资源区禁放绑定成品；`生成源*/高精度/` 只作烘焙/参考不作绑定输入（`layout_audit` B3）。
- **判据版本随读数固化**（`docs/738` 方案 A）：探针出 `tool_rev`/`rule_deps`，`manifest` 抄进 `checks`，`status` 比对不一致报 `RULE_REV_OLD`（缺版本 `RULE_REV_UNKNOWN`）；**改判据常量必 bump 对应 `*_REV`**（单源 `rigcheck_util.RULE_SOURCES`）。**重冻结单传 `--gate` 不洗状态/版本**（R41，`test_gate_refreeze` 钉）：从保留 checks 推导，旧 bind/`known_limits`/reasons 保全；`glb_gate` 的 `tool_rev`/`rule_deps` 在报告顶层。**形变判词看量级不看率**（`docs/738` 方案 B）：跨件比 `over_total` 先归一面数，回归只比同资产同骨架上一版 `peak_mm`，失败率不进验收（`docs/149:33`），报告项跑 `run.py magnitude`。
- **`_rigcheck/reports/` 根级散件已冻结**（328 历史件，`toollint` 规则 14 硬拦新增）：新读数只进 `defect/<资产>/`·`part/<资产>/`·`<资产>_parts/`，跨资产一次性件进 `legacy/`，根级只减不增（`docs/218`）。
- 资产随迁后依赖资产扫描的生成块要退役不硬留（README `assets-status`、`docs/900` `assets-overview`、`docs/003` `anim-summary`）；嵌套 `rigcheck-*` 仓文档不进主仓 table 检查（`docs/1008`）。
- 主仓 git 只收 `*.md`（根 `.gitignore` 白名单）；生成源/参考图字节进资源区仓、**绑定工程 `.blend` 进成品区仓**（12-04 拍板推翻清单-only：blend 是云端开发的工程源，glb 等派生产物不入库防双源分歧，按需挂 Release）、过程石山大字节不进任何库，改完资产重跑 `backup_manifest.sha256`；`_rigcheck/` 是嵌套独立仓，改脚本去那里单独提交推送。
- 探针共用 `_rigcheck\riglib.py`：新写先看它；**导入模型一律 `riglib.import_model(path)`**（工厂重置+按扩展名分发+对象分类唯一实现，别再手写 `read_factory_settings+import_scene`，漏重置=场景残留假读数，旧件触碰顺手迁）。
- **外来脚手架不进本库**：OfficeAce governance pack 注入的 `BACKLOG.md`/`SOP.md`/`features/` 再注入再删（锐评台账 R7-F36）。
- 已绑定资产 8 件（千恋五人+莲+碧蓝/战舰独角兽），7 件 PASS_WITH_LIMITS、鞍马小春 12-03 复检 BLOCKED（指针件 forearm/hand 整族 0 权重，待拍板）；**认 `rigcheck-assets` 内 `run.py status . --layer invar` 的 `files.glb.raw`，别按文件名猜指针**（`docs/738` 四·补之四、`docs/116`、`docs/149` §二）。
- **石山（绑定过程死代码）判据 = 无入口/无引用/无测试，与文件类型无关**；轻量探针脚本可放代码区，别按「石山不放 py」的口头规矩处理（`docs/016`/`170`）。

## 提交纪律（全交，不犹豫）

- **工作区有改动就一次性全交**：`git add -A`+一个提交，不挑文件、不问「要不要提交」；一次改动一个提交，message 写清改了什么，多人改动允许一个提交装下并列要点。
- **改动是为提交而生的：不撤销、不重做、交全量**；验证要改文件先复制备份、用完从备份还原，**别用 `git checkout --` 恢复现场**（会撤掉同文件未提交真改动）。
- 六仓各自独立 git：生成源/参考图字节在资源区仓、绑定工程 `.blend` 在成品区仓（glb 等派生产物不入库，需要时从 blend 重建或挂 Release）、过程石山大字节不进任何 git（指纹走 `_rigcheck/reports/backup_manifest.sha256`，改完资产重跑）；主仓只收 `*.md`（根 `.gitignore` 白名单）。各仓改动分别 commit，先工具/数据仓后主仓，push 前 `git pull --rebase`，只有真冲突才停，不 `--force`。
- 提交前跑 `table`/`critique`/`toollint`（各秒级）；**红了也交**，红项写进汇报——提交不是质量门，检查才是。**动了判据或编排代码再加 `run.py selftest`**（23s，`doctor --tests` 才一起跑，`docs/220`）。

## Sandbox 纪律（资产内 `.work/`）

- 资产实验全部走 `资产目录/.work/`（中央沙箱按日期/拼音建目录已废除），`.work/` 在 `.gitignore` 排除；**动手前先 ls 该资产的 `.work/`** 看有无可复用脚本/报告，公共设施不复制（探针、Blender 在原处）；最终 .blend/.glb 落成品区 `rigcheck-dist/<资产>/<服装>/绑定工作区（<生成线>）/`（落点算 `deliver_layout.py`，`docs/740`），asset.json files 指向仓库内相对路径。
