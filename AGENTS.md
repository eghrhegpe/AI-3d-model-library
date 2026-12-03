# assets-3d-model — 3D 资产区

**新 AI 入口：`.agents/skills/3d-asset-pipeline/SKILL.md`（项目级 skill，随仓库走；ZCode/兼容 agent 原生发现）。**
任何建模资产任务先加载它——它判阶段、给命令、按一层深 references 指到 `docs/`，禁止逐篇翻 `docs/` 全树。
本文件以下保留 always-on 硬规矩与快速上手表；证据与详细流程归 skill 的 references。

进这个目录做任何交付前，**先读 `docs/`（经验全在那，索引 `docs/README.md`）**，再动 `_rigcheck/`（只放工具与数据）。
文档分工：经验/报告/决策记录一律 `docs/*.md`；`_rigcheck/` 只留脚本 + `reports/*.json|png` 读数与渲染。
**三仓库分治（2026-11-29 定，2026-12-02 账/料判据 + reports 分家，入口见根 `README.md`）**：本仓库（`AI-3d-model-library`）只收文档与 `asset.json`；
`_rigcheck/`（`rigcheck-tools`）= **纯代码库**，账与料都不进；`_rigcheck/reports/` = **独立账仓**（嵌套分家，路径不变，
viewer/docs/相对路径引用零改动），账（唯一存放处/小读数/点名例外）进它、料（探针可重跑 dump）任何库都不进——
判据与例外见 `docs/219`；改脚本在 `_rigcheck/` 提交，数据读数在 `reports/` 里提交，别指望互相带走。
本项目的成品资产建议采用中文文件名，但搜索工具也因此不可靠。
开工前确认主线，并按 `docs/README.md`「每轮注意力预算」执行：一轮只回答一个主问题，
先写范围、停止条件和读取预算；按需 Read/Grep，禁止整树或大文件全量展开。
跨文件探索交给子代理分片，主代理只复核决定性证据；达到预算即收口，余项开下一轮。
**每轮最多同时排 3 个写入 agent**（2026-12-03 定）：并发写盘会互踩（共享 `.tmp` 撞车、
同路径读数互相覆盖），且子代理改仓库文件会互相看不见的改动；一组跑完再排下一组。
建模属创意行业，应大胆做对照试验,证实各方案收益场景、证实不可行方案需留下证据。
**写法规矩（2026-11-30 定）**：新坑往本文件里写时，**只写一行触发器 + 指针，证据叙事直接落 `docs/`**；
条目超过 3 行就下沉（下沉件归档在 `docs/149`）。
**新建 docs 必带四行头部**（`> 一句话 / > 服役：现役|证据|归档 / > 来源 / > 状态`）：
`docs/README.md` 的全量清单是 `auto:docs-index` 生成块，只由头部拼出来——手写索引行与漏写头部都由 `docslint` 判红，
回填与重判服役跑 `_rigcheck\docs_meta.py --seed / --reclass`（判据与代价见 `docs/decisions/ADR-006`）。

## 快速上手（先照这张表跑，别一上来遍历 docs）

| 我要做什么 | 一条命令 | 详读 |
|---|---|---|
| **先查这活干过没**（接手任何资产第一步） | `python _rigcheck\run.py brief . --asset X`——出「已登记」= 生成批登记跑过，别重跑 | `docs/705` §四 |
| 生成批登记（多变体 / zip / 纯 GLB） | `python _rigcheck\run.py genintake <资产目录> --zip <包/文件/通配>` | `docs/705` |
| **单件 S3 总判定**（三数+逐件+UV+预算一条链，pass/fail 进退出码+JSON） | `python _rigcheck\run.py s3gate x.obj\|x.glb`——未焊/碎件=提醒不上闸门（`704` §八），目视对照仍人工出口 | `docs/222` |
| 散件/zip 落 Downloads 待认领（归属未定先扫一眼） | `python _rigcheck\run.py intake [--file x.zip]` | `docs/122` |
| 建全新角色目录骨架（S0，别手搓 mkdir） | `python _rigcheck\run.py new-asset X [--source tripo3d-p2] [--dry]` | `docs/142` E6 |
| 新资产绑骨前预检（BLOCKED 就别开绑） | `python _rigcheck\run.py rigfit x.obj`&nbsp;或&nbsp;`x.glb` | `docs/111` |
| 出库交付（.blend+.glb → asset.json） | `python _rigcheck\run.py deliver --asset X --blend x.blend --glb x.glb --out 资产目录\asset.json --poses` | `§出库路径` |
| 接手/全树现状（秒级，不开 Blender） | `python _rigcheck\run.py status`；单件 `run.py brief . --asset X` | `docs/003` |
| **多服饰资产**（同角色第二套服装） | 先读断点矩阵；叠加取服装基准 `run.py overlay --asset X --outfit 服装 --glb y.glb`；第二套交付 `run.py deliver --outfit 服装`（写 `files.outfits`，不覆盖主指针）；第二套立绘 `manifest.py --ref-view 服装.character_art=REL`。**服装层生成源目录形状看 genintake 的 `dst` 字段（平铺 `服装-服-vN.obj`），别按手写文档猜版本子目录**——扫描器两种形状都吃，找文件前先 `brief`/读 intake.json 的 `dst`（双形状实测 `docs/713` §二.2） | `docs/1001`；断点 `docs/715`；参考图串台 `docs/716` |
| 贴图阶段数岛（岛>200 禁采样型取色） | `python _rigcheck\uv_peek.py x.obj`（报原始+焊后双口径，闸门认焊后）；GLB 用 `glb_uv_peek.py x.glb` | `§贴图阶段入口` |
| 改 `_rigcheck` 代码后跑自带测试（约 23s，不开 Blender） | `python _rigcheck\run.py selftest [--only 子串]`——cwd 固定主仓根，否则两件按相对路径取真树的会假红 | `docs/220` |
| 开控制台看 GUI | `python _rigcheck\run.py serve` → http://127.0.0.1:8123 | `§资产控制台` |

读法：**本表 → 对应阶段章节 → 章节末尾的 `docs/*.md` 指针**。表里没有的再 Grep 关键词，别整树全量展开。

# 文件路径

工程文件需分类存储，参考如下：

`千恋万花-朝武芳乃\`
├─ `asset.json` ← 骨骼信息
├─ `说明.md` ← 开发进度
├─ `绑定成品\` ← 存储各个绑定环节中较好的一版模型，一般为 .blend/.glb
├─ `生成源（tripo3d-p2）\` ← 保存原始模型，用于反查tripo3d生成侧是否输出异常
├─ `xx服-三视图\` ← 保存获取的原始立绘，生成的三视图，裁剪出的三张单图。
└─ `.work\` ← 裁好的视图\脚本、dbg_*、废版、报告

## 开新活先读死路表（2026-11-27 四个方向各跑一遍的代价）

下面四条是实测过的死路。同一堵墙别撞第二次；全树数据见 `docs/001-RIGCHECK.md`。

| 撞过的墙 | 结论 | 证据 |
|---|---|---|
| 改权重救丛雨 | 98.9% 顶点主导骨 == 空间最近骨，三方向改判全失败 | `docs/200-ch_congyu_refit_trials.md` |
| 上 autorig | Rigify 216 骨交付口径 146/186 超线，比自建 24 骨更差；ARP 单关节最好（586 超线边）但导出 339 joint / 只有 29 根带权重 | `docs/100-AUTORIG_TRIALS.md` |
| 整包换 ARP 骨架 | 骨架是负担，**权重才是值**：只搬权重回 24 骨 → 最坏 92.70→**46.79 mm**、超线边 1,674→**390**、>2× 线 479→**34** | `docs/100-AUTORIG_TRIALS.md` §十 |
| VRMify 转存量资产 | 只吃 PMX，四个资产是 `.blend/.glb`；自带 QA 只验 schema 不验形变 | `docs/101-vrmify_contrast_2026-11-27.md` |
| 外部工具救面骨比 | 4 仓库 2 死链；没有工具自动生成发丝/裙摆/大袖二级骨链 | `docs/006-AI_PIPELINE_NOTES.md` §4 |
| 直接给 Rigify 打 FK 动作键 | `IK_FK` 默认 0.0=IK 生效，FK 键全被吞 → GLB 动画轨道恒定（span 1~2° 是假动画）。打键前先设 `IK_FK=1.0`；动画验收成对读 anim_probe mm + GLB 轨道 span | `docs/102-matsuri_anim_ikfk_2026-11-28.md` |
| 用简骨 Animate 接 Rigify 的 IK | 独立 IK/FK 层被**数据层 84 条 BBone 驱动**硬拒（删驱动=废 Rigify 拉伸）；只剩显示整理可跑，与原生集合重复 | `docs/179` |
| 换权重源救 73 骨形变 | 三臂实测：ARP 峰值 −32% 是假象（超线边 +35%、手指 30 骨 0 权重=不合规）；骨热超线边 −11% 但手指 205mm 弥散。**Rigify 现权重已是最平衡** | `docs/168` |
| 拿「看着像肩膀」的骨去摆姿 | 约束堆满的骨架上，控制骨常是被复制的空壳：转 `c_shoulder.l` 65° 时 `shoulder.l` 转 65°、但 `arm_stretch/forearm/hand` 全 **0mm/0°**（手臂没动），据此量出的「腋下撕 62 倍」是假读数。**摆姿前先跑骨跟随表**（转一根骨 → 下游 DEF 骨的位移/旋转），全 0 就换通道。同族第三次：`docs/102` IK_FK → `docs/175` `c_thigh_fk` → `docs/176` `c_shoulder` | `docs/176` §五 |
| 把 ARP 骨架修到能过出库闸门 | 结构闸门三条 FAIL 与权重质量无关：ARP 把上臂 **45.6%** 主导点给了 `shoulder`（族表按名认作 clavicle）、**32.3%** 给了控制骨 `c_arm_twist_offset`，真上臂名的 `arm_stretch` 只驱动 **35.9mm**（`shoulder` 177.9mm）；小腿 `leg_stretch` 只剩 341 点。族表补 `*_stretch` 只消两条，`forearm` 主骨 0.79% 消不掉。要过闸门 = 重做 ARP 骨架分层 → 仍不如「只搬权重」 | `docs/178` |
| 把「整体转动」当形变噪音放过 | `probe_deform` 的 `gt_2x` 是**边长变化**（`abs(L−L0)×1000`）不是位移倍数：纯刚性转动边长变化应为 0，`c_root_master` X-45° 实测 1,654 条 >18mm = 真撕裂（root 只主导 10% 顶点）。同理 `bind=no-weights` 可能只由 26/32,132 顶点触发，而 GLB 侧 `unweighted_vertices=0`——两口径分叉时看 `reasons` | `docs/178` §四/§五 |
| 把「脸串色」当沟槽渗色直接 padding | Tripo 源的脸常是**多壳多岛碎片**（茉子 v3 实测 1,568 壳=岛数，脸=左右两片+发际/眼/颊几十三角碎壳与发丝穿插）；单岛分层看着像 edge bleed，但碎壳 UV 岛整片吸毛发色。逐岛抹核心色补边 = **马赛克**（改变 3.77%）；沟槽 padding 只改善 0.35%。**先跑 3D 连通壳计数**，碎壳脸只能回生成端局部重绘 | `docs/721` |

**同一堵墙**：17 骨 × 143 万面 = 面骨比 8.4 万 : 1。不先减面 / 分件 / 补骨，
换工具、调权重、读论文都是原地转。补骨有效但有限：孤岛骨链削 Idle 23% / Wave 17%，
跨关节长壳要中继骨链，见 `docs/200-ch_congyu_refit_trials.md` 末节。

## 出库路径（一条命令）

```powershell
python _rigcheck\run.py deliver --asset ch_x --blend x.blend --glb x.glb --out 资产目录\asset.json --poses
```

四个坑（证据见 `docs/149` §二、`docs/181` §四⑤）：**`--poses` 必带**（否则 .blend 侧读数冒充 GLB）；
**重跑 deliver 洗掉 known_limits**（带 `--note` 或事后 `manifest.py --gate/--probe/--anim` 单独固化，不必重跑探针）；
**手工固化 `--gate` 必须指当前 `--glb` 的读数**（按路径匹配，指旧件 = 整段静默消失；换文件就重跑 `glb_gate.py`）；
**`--ref-view`/`--ref-art` 是 refs 入口、不是重建入口**——2026-12-01 实测单跑 `--ref-view` 会把 bind 洗成 `-`、
blend/glb 指针清 null、geometry/rig/checks 整段消失；已修为 metadata-only 分支，并有 `toollint/manifest-ref-safety` 闸。

按序跑 结构 → 绑定 → 形变 → 动作 → `asset.json`，`status` 由事实推导，BLOCKED 时退出码 1。
不合格但不知道原因：`run.py audit --blend x.blend`（硬分段/错绑）、`run.py where --blend x.blend --bone chest`（定位到边）。
结构闸门（只扫资产目录；生成源件另列「素材」不计判定、读数仍进 gate.json，`--all` 恢复真实全树，见 `docs/191`）：`python _rigcheck\run.py gate .`
全树状态刷新（不跑 Blender，秒级）：`python _rigcheck\run.py status`——红=成品或输入丢失（退出码 1），
机读数据落 `_rigcheck/reports/status.json`；与手写状态冲突时以它为准（`docs/003-PIPELINE.md` 推进规则 4）。
接手资产先看现状：`run.py brief . --asset X`（秒级不开 Blender）；观感裁定要图：`run.py shots --glb x.glb`（只渲不判，见 `docs/110`）。
目视判定执行（渲染→逐项问→三态记录→写回，AI 不出观感结论）：多版+参考图并排走 `_rigcheck\view_compare.py`，规范见 `docs/1007`。
如果模型在生成阶段就有问题，请告知用户进行局部重绘。

**文档里的机器数字一律不手抄**（2026-11-29 定）：`run.py table --write` 回填生成块，`doctor` 抓「文档写的 ≠ 机器算的」；手改生成块会被拦、记号别进代码围栏、`说明.md` 阶段指针仍手写（生成会成环）、工具计数认工具仓 HEAD。记号与坑清单见 `docs/149` §二。
**锐评结论一律进台账**：唯一存放处 `_rigcheck/reports/critique/ledger.json`，人读索引 `docs/critiques/README.md`，校验 `run.py critique .`（已挂进 `doctor`）；**数值类不直接采信**（回 `blender -b` 复核）、**锐评只读**不得改交付件与 `asset.json`；写台账只有 `critique_log.py --add-round/--add-finding`（控制台是只读视图）。四条规矩与八字域分类见 `docs/critiques/README.md` 头部，界面契约见 `docs/194` §七。
**账仓「已跟踪却不在盘」= 未提交的删除，一律处理掉**（`toollint/accounts-missing` 硬拦，`docs/720` §七）：要么提交删除、要么还原，别红着不管，也别在红的时候跑 `table --write`。
**文档里的 `reports/` 死指针要在正文自陈**（`docslint` 第 ⑤ 条硬拦）：按 `219` 料不进库，探针读数会连文件一起删 → 文档必须在指针处写明「已出库/已转述」（措辞表见 `_rigcheck/docs_lint.py` 的 `RE_SELF_DECLARED`），**别靠机器侧名单静默豁免**——读者看到的和机器判的必须是同一句话。**R37 起机器侧冻结名单已退休**（42 条销完），新增死链接一律出红；未销账查 `run.py dead-evidence .`（退出码 1 = 还欠着）。
**「重导过没重固化」认 `asset.json` 的冻结指纹（`files.glb_sha/blend_sha`），不认备份清单**（2026-12-01 修正）：五种新鲜度状态（`STALE_FREEZE`/`copy_only`/`STAMPED_BASELINE` 等）的判据与证据见 `docs/194` §二。

**设定图叠模型正视图**：`run.py overlay --asset X`（不给 `--ref` 自动取 `asset.json` 的 `refs.character_art`；
`--all` 全树刷、`--check` 只比指纹秒级，退出码 1 = 有读数过期。跨版本比较前先跑 `--check`）。
**这是辅助尺子不是闸门**，只做同资产横向比较；输入用错时工具会拒绝出数。
读数三坑（画幅裁切/镜像摆位/横向锚点）见 `docs/149` §二；量前先确认 `model_clipped`、躯干对齐误差、`chirality_*`。
**基准立绘登记在 `asset.json` 元数据里（`manifest.py --ref-art`），别在命令行里敲路径**。
**白模对照已接**（2026-12-02）：`run.py overlay --glb x.obj --ref views/back.png --view back [--front +X]`；判桥看**躯干带宽度误差**、别拿整体 IoU 当判别器，且只认**同批横向比值**（绝对地板会被姿势差假触发，跨资产复现 `docs/223` §七）。
**素材页两套立绘堆一起 / 三视图组合图不显示**：refs 路径失效 + 推测层不隔离 + `views/` 被扫描跳过（2026-11-30 三坑同因），防呆与读数见 `docs/138` §五。

## 生成侧入口（图片 → 网格）

**参考图先合规（教程 `011` §2.2、`014` §4.2）**：原画直接喂 = 杂色/描边被当纹理 + 阴影被烘死。先把立绘炼成
**手办图**（硬体块、部件单色、无描边、无杂阴影；prompt 优先级：设计细节全保留 > 只去三样，逐部件打勾验收，翻车实测见 `405`），
分类后走专用提示词/专用分支。九特征点（眼/眉/鼻/嘴/发际/耳/肩/手/脚尖）缺的先补全再喂。
**两条口径别混（`docs/107`）**：喂**贴图投影**用「手办图」（`405`）；喂 **Tripo/WorkBuddy 生成网格**用
「`clean lineart` + `flat colors` + 浅灰底」模板（沙盒 openagi `apps/chara/app.js`）。
提示词一律英文直出（SD1.5 的 CLIP 不吃中文，`107` §二）。
**缺件先查台账 `603`（缺顶点 vs 缺骨）**：缺顶点（手指/发丝/眼部）→ 回生成端补；缺骨/权重/色 → 脚本侧补。

WorkBuddy 自带 3D 生成接口实测约束见 `docs/004-GEN_SIDE_NOTES.md`。生成后回到预算与闸门，本机已有blender，请勿重复搭建html查看器。

**权威源与白模的分工（2026-11-29 定，`docs/116`）**：**白模（本地 remesh / 自建网格）只用于质检**；
**UV 与贴图一律由生成端给**，本地侧补不回来（`602` 四条取色路线全灭）。过检后回 Tripo
**重生成带 UV+PBR 贴图的网格作为权威源**，剥掉它自带的坏绑定，走自家 Rigify 重绑 + `rtt_tripo.py` 动画重定向交付。
网页版选**三角面**；拆件可，但**贴图必须落在单图集**（逐件小贴图 = 蜂窝 UV + 多 draw call）。

**本地 quad remesh 不是默认步骤**（2026-11-29 修正）：判据是**「生成端贴图是否可接受」**——
可用 → 保留原网格直接走重绑链；不可用/没有 → 才值得 remesh，且贴图等生成端。

**多变体登记规范（2026-11-29 加，`docs/119` §五）**：Tripo 一次出 4 个变体时**全部保留、
全部登记**，不挑一版走人；区分设计级变体（比件清单/件形态）与拓扑级变体（`objdiff` 比焊接健康）。
**别手敲散命令：`run.py genintake <资产目录> --zip <包/通配>` 一条链跑完**（耗时账与边界 `docs/705`）。
坏件单独送生成端**局部重建**，不整件重跑。
**素体进门只见数字、不见分色图 = v3 多层 model_dirs 契约断裂**（`docs/151` §二）；
分色图走变体页「▶ 渲这版」按需触发（`docs/151` §四）。

**格式三腿分治（2026-11-28 定，修订 `docs/119`）**：素模/贴图交换腿与 `.work/` 试验中间件**一律默认 OBJ**
（贴图外挂、纯文本可直读；FBX 无纯 Python 读取器，`114`）。四边面**不再是本地加工目标**；
形变/动作验收探针例外（只认 GLB）。交付腿仍是 GLB + `.blend`。代价与边界见 `docs/002` §九。

**未绑的生成件 OBJ 进门先焊**：`obj_peek.py x.obj` 看「连通块 / 边界边 / 重合顶点」三个数。
**块数按索引数不按坐标**：零容差坐标合并 ≈ 0.1mm 焊接（1,560 vs 1,556 件），容差不是变量别去调它（`docs/712` §落地四）；
观感上焊前焊后完全一样，别用眼睛判。取景看形用 `mesh_render.py`（`--weld` 对比、`--box` 特写）。
**带贴图 GLB 过焊接链必崩已修**：视图层过滤 + active 取最大件，焊后材质槽全保；清材质真源在 finale 单图集回接（`docs/1004`）。

> **⚠️ 「先焊」只管未绑的生成件。已绑好权重的资产禁止焊**——耀星 Body 42,195 顶点里 17,510 个共位点
> 全部跨壳体（权重差 p99 1.0）：焊了 = 强行让不同骨同步变形 → 撕（目录已移除，commit `091dc17`，此条留档）。
> 判断顺序：**先看有没有权重**——有权重就不许动拓扑（除非重刷权重+重测）。

**部件拆分定调**（拆不拆、拆完怎么绑、长壳三件套、跨壳粘连判据、过时口径核对） → `docs/1003`。

**朝向别靠眼睛、别靠脚部几何**：判据只用 `python _rigcheck\facing.py x.glb --json`（骨）或直接解 GLB 矩阵；
OBJ 导入带的 90°X 只是 Y-up→Z-up，Tripo 源实测朝 **+X**（导入用 `forward_axis='NEGATIVE_X'` 一步到位，
绑骨前 `Ctrl+A`）；**交付件口径已定稿：8/8 实测朝 −Z（= Blender +Y，VRM 0.x），`002` 已按此改判、不再是待拍板** → `docs/172`。
**两个 canonical 别混**（R35-F1）：`facing_spec_ok` = 朝向轴合规；`l_side` = 左右骨标注 canonical——
后者错 ≠ 角色被镜像，修法是对调骨名+镜像权重（转 90° 没用）；术语表 `docs/017` §七。

## 贴图阶段入口（S5；教程 `010`/`014`，实测 `602`/`603`/`405`）

- **动手前先数原始 obj 有没有自带 UV + PBR（决定整条贴图路线，最易被跳过）**：
  `grep -c '^vt ' obj原始模型/*.obj`（>0 = 有 UV）+ ls 同目录有无 basecolor 真图。
  - **有 UV + PBR**（小春实锤）→ **直接把图接 Principled BSDF 导 GLB**，**别走投影链**。
  - **零 UV** → 才考虑投影/色块，且受岛数闸门卡。
  判据全文见 `docs/603`。
- **先出像素对齐参考图，再谈贴图算法**：同一相机渲「四视图 + 深度 + 带遮挡线框 + 透明底」复合图再喂生图模型（`010` §3、`405`）。
- **岛数闸门**：UV 岛 **>200 → 不做岛选拆件、不做反投烘贴图**（芳乃 1,294 岛、芦花 3,493 岛两次复现）。
  数岛：OBJ 侧 `uv_peek.py x.obj`，**GLB 交付件用 `glb_uv_peek.py x.glb`**（贴图交付件进门先跑它）。
  **闸门只管采样型取色**；**结构型逐岛平涂可视化不受岛数限制**（`106`）。
- **跨版比 UV 岛数先认焊后口径**：`uv_peek` rev3 报 `uv_islands`（原始）/`uv_islands_welded`（0.1mm 虚拟焊后），
  排序只认后者——原始数被同坐标重复顶点切碎（茉子私服 v2/v3/v4 原始 2,257/2,207/2,039 → 焊后 562/630/629，
  「v4 岛最少」不成立）；一壳多岛是 UV 缝正常形态，不是未焊。证据 `docs/723`。
- **取色路线四条全灭，贴图优先由生成端解决**（`602` 第三轮 + `405`）：本地贴图只做 AO/修色/known_limits。
  贴图试验的定位 = 检查脚本，不是产出路线。
- 道具类交付过 `run.py budget . --tier prop`（≤1,500 面）；贴图边长必须是 2 的幂（否则 mipmap 不生效）。
- **数值验收通道（`012` §2.2）**：`blender -b x.blend --python _rigcheck/bone_dump.py -- --out bones.json --step 8 --deform-only 1`
  出逐帧变形骨世界坐标+深度 JSON；边界点加 `VIRT-*` 辅助骨（use_deform=False）按名读数。与 anim_probe/glb_probe 同口径。
- 各阶段该翻教程哪一节：`003-PIPELINE.md` 的「教程 → 阶段分发表」（唯一分发点，别处别复制结论）。

## 入场预算（硬门槛：不过就不许往下走）

**这是门禁，不是参考值。** `budget` 不过就停手——先减面 / 分件 / 补骨，再谈权重。
绑不动先查规格，别先查权重。标准全文：`docs/002-ASSET_STANDARD.md`。一条命令出数字：

```powershell
python _rigcheck\run.py budget .              # --tier mobile / pc / vrchat-pc / quest / prop
```

- **三角面**：可动交付 ≤3.5 万（移动/网页）、≤8 万（PC）；静帧高模不受此限。
  **AI 生成件默认 PC 档**；**别为凑移动档减生成端面数**——减面动拓扑=丢 UV+贴图（`119` §二）。
- **骨数**：按分档机算门槛（唯一权威源 `_rigcheck/rigcheck_util.py` 的 `BUDGET_TIERS`）：PC **150** / 移动 90 / VRChat-PC·Quest 75，且含手指链。**别再用「≥60」这个旧口径**（`docs/002` §五已声明它是自定工程阈值、样本少、需回填；60 会漏判 60–149 骨的 `BONES_LOW`）。17 根 = VRM 形式合规，但没手、没表情、没发丝。
- **面/骨比**：>2,000 硬分段必现，>10,000 等于这根骨绑不动这块面。参考值：VRoid 样本 173。
- **道具/静物短路**：`--tier prop`——不含形变的资产走 S0→S1→prop budget→S5/S6，**跳过 S2–S4**（`013` §2.1）。

## 验收口径：闸门与尺子（分类总表见 `docs/149` §一）

**同一个词有几个意思，先查术语表 `docs/017-GLOSSARY.md`**：交付指针 vs 阶段指针、两个台账（状态台账 / 锐评台账）、
四个形变数（峰值 / 撕边最多 / 超线边 / 超线姿态）、五种新鲜度状态。新写文档用规范词，别再造别名。

**四条闸门（唯一验收口径，pass/fail）**：

| 检查 | 不通过的含义 |
|---|---|
| 结构 | `RIG_NO_SKIN` = 有权重无骨架，引擎里是静态模型 |
| 绑定 | `weighted` 小于顶点数 = 权重是空的 |
| 形变 | 单骨 ±45° **超线姿态数 >0**（= `over_line_poses`，源字段 `failed_poses`；**别与「超线边数」混读**——那是 `over_total`/`gt_edge` 口径，两者分母不同，见 `docs/017` §四），必须写进 `asset.json` 的 `known_limits` |
| 动作 | 自带动作本身超线 = 权重或关键帧有错，不是风格问题 |

主指标是**边长绝对增量(mm)**，gate = 身高 × 0.9%。不要用拉伸比定阈值。
**指标必须成对读**：峰值 mm 和超线边数（只盯峰值会被骗，v4 实测峰值 −59% 而超线边 +34%）。
**台账四个数（峰值 mm / worst[0] / over_total / failed_poses）各是什么、别互相冒充**（2026-12-01 定）：worst[0] 是「撕边最多」不是「撕最大」；
「超线边」全量真值与 `worst[:5]` 子集和两种口径，标数必须带口径（台账曾低报 3.6~16 倍）；认探针报告认 `worst` 指纹（bone+max_mm+gt_edge）。判据与 8 件复算证据见 `docs/194` §一、`docs/181`、`docs/166` §八。
有判别力的是**量级**：修复目标 =「超线边回到几百、最坏 mm 回到三位数」，不是归零
（商用模型在这口径下也有 22–49% 单骨超线，失败率不是质量分）。
**known_limits 数值带版本号、跨件比 over_total 先归一面数**（2026-12-02 定，`docs/721` 末节）。
**判「碎壳脸」看焊后壳数、判「串色面」看 UV 岛，两数别混**（2026-12-02 定，`docs/721` 证据链 2）。

**报告项（不进 pass/fail，但必须跑/看）**：
- **接缝错位**（`seam_slip.py`，2026-11-27 加）：硬分段 + 分离壳会骗过主指标——边长分毫未变却错开 75.8 mm。
  先分**同壳错位**（必是可见裂口）与**跨件错位**（可能被盖住），再看 p95 分「少数点张开」vs「大面积撕裂」。
- **骨在不在肢体里**（`asset_rig_frame.py`，判据 J1–J4，`docs/129`/`docs/503`）：骨架与网格可以差一个变换而闸门全过
  （小春网格差一个反射、手骨悬空 30 cm 仍 PASS_WITH_LIMITS 的教训）。**朝向判据只读骨架，骨架能自洽地胡说**——
  `facing.py` 必须配网格侧交叉验证。
- **overlay/shots/defect viewer**：辅助尺子与可视化，数值仍只认探针。

## 试验前预检（2026-11-28 加：跑工具前 3 分钟写三行，防止跑完才发现前提不符）

上任何新工具/新管线前，先在试验记录（或对话开头）写三行：
1. **工具的前提假设**：它为什么样的模型/数据设计？（岛数、件数、格式、拓扑来源）
2. **我们的资产差在哪**：逐条对，不匹配的点现在说，别等跑完再看。
3. **预期产物与验证口径**：跑完看什么数字判断成败。

依据：OpenAGI 反投管线跑通全链路后才发现 1,294 碎岛 vs 少岛假设不匹配（`docs/404`），全白跑。
预检三行 × 3 分钟，换掉的是整轮废跑。

## 硬规矩（都踩过；证据指针在各条末尾）

- **数值只认 `blender -b`。** GUI 是有状态的，曾把丛雨的 Idle 读成 689mm 而真实 93.3mm。探针读之前先 `riglib.clear_pose()`。
- **`.blend` 视口 ≠ GLB。** 引擎不导出修改器栈（莲 corrective 不导出、丛雨双重形变，方向相反两例）。
  交付数字只认 `blender -b --python _rigcheck\glb_probe.py -- --glb x.glb --out r.json --poses`。
- **JSON 自查 ≠ 引擎验收：VRM 交付件要过严格引擎加载。** 0.x 时代 licenseUrl 被 three-vrm 抛错拒载整个文件，
  自家 JSON 自查 / Blender 导入 / 探针三关全绿都抓不到 → `docs/733`。
- **交付判据只走 `--out` JSON，别再开第二条文本通道。** `parse_bind` 曾用正则吃 `check_bind` 的
  `verts=… weighted=` 排版，与 JSON 通道同构并存——探针改文案只让回退那份静默漂移，不会报错。
  现已删除；`records` 缺失或为空即 rc=2 不固化（`docs/220`）。
- **先查已撞的墙，再挖新工具。** 进 `_rigcheck/reports/`、`docs/` 的 `*_TRIALS.md`/`*_NOTES.md` 扫一眼再动手。
  四条线曾各自独立得出「VRMify 救不了老资产」，谁都没翻对方的报告。同一条结论别验两遍。
- **本库方法大量来自上游项目（`upstream/`，本机本地、不进库）。** 引用上游结论或数字前先看 `docs/735`
  （谁、许可要点、被哪些文档引用）；**外部实测 ≠ 本项目读数**，且多数上游无再分发授权（别搬代码/模型/素材）。
- **子代理/审查报告里的「文件:行号」是写作时快照，不是事实。** 动手前按**符号名** grep 重定位，数值类回 `blender -b` 复算；
  **建议项先查有没有已定案的相反决定**——两批实测：一批 14 条含 3 条假结论，二批 15 条全真、但其中一条建议
  撞 `viewer_serve.py:103` 已写明的「同机 `blender -b` 并发抢 GPU → 串行」既定策略。假结论清单见 `docs/149` §二。
- **路径只写仓库相对路径。** 绝对路径换机即废；写侧单源 `rigcheck_util.repo_rel`、读侧对偶 `resolve`（三个真消费点见 `docs/217` §三）。
  存量已于 2026-12-02 迁完（259 份 / 519 处，重跑 `python _rigcheck\relocate_paths.py --write`；仓外件按语义仍存绝对），
  复发由 `toollint/readout-abs-path` 硬拦；`docs/` 与提交信息里的引用一律仓库相对形式（原账 `docs/183`）。
- **闸门判「仓内路径」不许把仓根写死成字面量。** 写死 ⇒ 仓 clone 到别处后该闸门对仓内绝对路径**全体漏检**（一条为可移植性而设的闸门自己成了断链）⇒ 一律从传入的 root **运行时算**；`--root` 之类参数要**同时**驱动扫描范围与相对化基准。两条实例 + 回归见 `docs/738` §四·补之二。
- **判「路径死不死」先量它的基准目录，再谈退役脚本。** 扫描器按仓库根解析，而脚本配置表常存**资产内相对路径**：
  `tripo_move_to_sym.py` 因此被误判「6 条路径全死→退役」，实测 8 条前置件全在盘；真病是 R16 收敛删了 `fr` 赋值而 print 仍读
  → 一跑即 NameError（`py_compile` 抓不到，已补 toollint 规则 12 `unbound_scan`；修后 9/9 命中 `docs/136` 指纹）。`docs/215` §四/§五。
- **文档里引用工具仓提交哈希，先 `git -C _rigcheck cat-file -t` 验；不可解析就加注、不删引用。**
  11-30 那次历史重写让 8 篇文档的哈希全废（内容仍在 HEAD 可按文件名 grep），处置同 `docs/151` 对 `197ceac`；证据 `docs/215` §三。
- **改 `defect_viewer/app.js` 的模块顶层 `let/const` 声明顺序 = 改初始化顺序。**
  模块体从上往下跑，跨过一个**同步执行的顶层 `if` 块**再读后面的声明 = TDZ ReferenceError
  → 整个模块初始化中断（页面半成品、3D 视口空白，界面无报错）。`?asset=` 深链曾因此必崩（`docs/152` §三）。
  **同族第二种坏法**：import 进来的名字与本文件顶层函数同名 = ES module 顶层重复绑定，实例化当场中断、同样无报错；
  而 `node --check app.js` 按 CommonJS 解析**抓不到它**——改 viewer JS 后跑 `doctor` 的 `viewer_js_syntax`（按 `.mjs` 目标 check，`docs/147` §五 B12）。
- **顶点组索引 ≠ 骨的枚举序号——凡读「某根骨的权重重心」一律按名字映射。**
  `name = mesh.vertex_groups[g.group].name` 再按名字找骨（Rigify 501 骨 / 73 顶点组，顺序差一位全错）。
  见 `docs/504` §五。
- **「标注左右对不上」先量网格，别先怀疑命名。**「镜像左边得右边」的前提是网格左右对称；
  前提不成立就会把几何 bug 做成标注 bug（芳乃 `.L` 链实测）。
- **「负体积」只在闭合件上认（2026-12-01）**：开壳/薄壳件的体积符号取决于怎么补洞、无定义（存量 637 个负体积里 632 个是开壳），
  `part_peek` 记 `vol_na=1` 且不进 `suspect`，前端显示中性灰「体积不适用」——别算成健康 ✓、别当可疑件排序。证据 `docs/709`。
- **「开放薄面」不是缺陷（2026-12-01）**：`part_peek` 的 `topo`（disc/annulus/tube = 单片/环带/筒）只作信息位、不拼 `suspect`；
  碎/开壳只在 `hole_ratio>0.5 且 topo=="multi"` 时命中；前端逐件表「拓扑」列与「正常薄壳」处置读它。证据 `docs/712`。
- **判据类别（薄壳/负体积/碎/开壳/非流形）只认 `rigcheck_util.FLAG_SPEC`**：改完跑 `python _rigcheck\toollint.py --write-viewer-contract`
  重生成 `defect_viewer/js/readout_contract.js`，前端只 import 它（显示色在 `configs.js` 的 `FLAG_STYLE` 按 code 合并）；
  `toollint/flag-spec-mirror` 硬检生成件过期与前端再抄。别在 viewer 里再写一套 `startsWith`/正则（存量 2,381 件分叉 15.2% 的来历，`docs/707`）。
- **镜像闸绿 ≠ 覆盖到**：要前端用某个判据，先得确认 `--write-viewer-contract` **导出了**它——没导出时手抄是唯一可写形态，闸门按名字白名单也抓不到别名（`docs/213`）。
- **别在任何渲染/比对脚本里硬编码朝向。**「front」是资产的属性：仓库里同时存在 -Y 与 +Y 两套约定，
  硬编码曾让 8 件资产 `shots` 全线渲反。每件导入先 `facing.py` 判一次；`run.py shots` 已自动判（`docs/125`）。
  **零骨架白模进门用 `run.py objface x.obj`**——`facing.py` 要骨架，传生成件 OBJ 只会回「判不出」（`docs/184`）。
  **轴向按生成线成族**：Tripo p2 实测面朝 ±X、混元 3.x ±Z（都 up=Y）；抄别件 rig 模板前先量（`docs/184`）。
- **关节布线白模阶段可预警，但口径分两档**：`run.py loops x.obj`（已并进 `rigfit` ⑧）。
  「≥3 圈循环边」只在 quad 流上成立——Tripo 件实测 72–82% 四边面走 quad 连通判据，
  混元件 0% 四边只有密度代理（星号 ≠ PASS）；圈数本轮没量出，死路见 `docs/184`。
- **量任何东西之前先认「当前指针件」**：交付文件是 `asset.json` 的 `files.glb`，
  **文件名不等于指针**（`*_sym_animated.glb` vs `*_tripo_animated.glb` 同目录并存，骨架不同）。
  拿错文件读数全废。
- **别把「四条闸门全过」当「资产可用」**——还要查「骨在不在肢体里」（见上面报告项第二条）。
- **形变页接缝全量真值：选 probe 先对骨架名、按「精确指针 stem + 全量件」命名重出**（2026-12-01，`docs/703`
  §八~九，台账 R24~R27）：旧骨架 probe 喂指针 GLB 会全静默 skip 写零姿态假干净件，`REFUSED_EMPTY_DEFORM`
  已拦；**8 件可动交付件指针线全量真值 7 件已落位**（所长无指针 glb 除外，§三 反例 448.3/536.7mm 全量坐实；**落位计数会漂，现判认 `docs/703` §九 矩阵，此处是 2026-12-01 快照**）。
  遗留：`matchAssetDefect` 精确 stem 规则仍会把某件钉死在旧 sample-only 件上（R27-F2 挂起，修需先确认
  196 会话 app.js WIP 归属）。修法与 5 件矩阵见 `docs/703` §九。
- **overlay 读数只在同一版工具下横向比**：读数 JSON 带 `tool_version`/`glb_sha256`，工具一改、交付件一重导，旧读数当场作废。
- **性能/口径改动先取基线，基线从 HEAD 来，不在工作区里换文件。** 同工作区多会话并行，就地替换在版文件可能盖掉别人未提交的改动；
  对照一律 `git show HEAD:path` exec 成新模块（或 `git archive` 解到临时目录）。A/B 只认**整入口 + 新进程 + 双向交替**——
  同进程里只调换调用顺序的副本给过**反号**结论：重叠哈希池与文档正则「省 135ms」，真实入口实测**慢 110–150ms**（`docs/189` §四）。

## 资产控制台

正式入口：仓库根 `python _rigcheck\run.py serve`（默认 127.0.0.1:8123）→ http://127.0.0.1:8123
（`run.py` 的命令表是唯一入口清单；`/api/status` 带 `viewer.sha`，改了后端没重启页面会自己说「跑的是旧代码」）。
**换机器/双击启动用 `_rigcheck\serve.cmd`**（先切 UTF-8 再起服务；`.cmd` 必须纯 ASCII + CRLF）。
同端口重复启动会被拒绝并提示换端口（Windows 双进程假绑定的教训见 `docs/146` §五）。
AI 走 `/api/status`、`/api/analyze`、`/api/defect`（`docs/105`）。
defect/animdefect 读数一律按资产分目录 `reports/defect/<资产目录名>/`——**目录即归属**，别平铺到 `reports/` 根。
「出动作 defect 数据」按钮 → `anim_defect_export.py`（`docs/506`）：动作撕裂位置与骨归因不必重跑 blender 就能复核。
探针读数变「哪里有问题」：`defect_export.py` + `_rigcheck/defect_viewer/` 叠加渲染（数值仍只认探针）。
**形变界面跨资产误读窗口**：切资产后 URL 的 `data=` 不随资产改（既成对照设计），警告条常亮 + 一键切回，别把别人的读数当本件判（`docs/193`）。
**形变页数字是诊断读数，不是交付判词**（R14-F16）：交付认 `asset.json` 的 `known_limits`/`over_total` 与 `glb_probe`；机读「哪根骨最坏」走 `snapshot().poses[].bone`（`docs/193` §落地）。
**变体页收纯 GLB 源**（2026-12-01，`docs/704`）：`part_peek`/`obj_three` 支持 `.glb`（只几何/分色，不显示贴图）；跨源按 `curGen` 过滤。
**UV 页认读数、不认阶段指针**（2026-12-01 改，`docs/195`）：只有 `uv_reports == 0` 才置灰；配色用**绝对**阈值（500/2000/10000 单源在 `rigcheck_util`）；①方法轨是信息条不是红线，UV 页真正有行动的是③成本轨。
**阈值/判据码改单源再生成**：改完 `toollint.py --write-viewer-contract` 重生成 `readout_contract.js`、前端 import 它，`toollint/uv-mirror`/`uv-code-tables` 硬检生成件过期——**别再手抄第二份**（2026-12-01/02 收口，`docs/213` §八）。
只想亲眼看视口（不产出数值）：开 GUI，`python _rigcheck\bl_bridge.py shot --out x.png`。别为了看视口去装 MCP。
AI 要看控制台首页整幅画面：`python _rigcheck\home_shot.py --asset X`（CDP 无头截图；Edge `--screenshot` flag 对 SPA 首页是实测死路，三条看图路由与「立绘启发式归 viewer 勿迁」见 `docs/150`）。
**AI 操作契约**（`docs/152`）：`_rigcheck/defect_viewer/contract.json` 是选择器与 URL 参数的**唯一清单**；
`doctor/viewer_ai_contract` 静态校验 + `python _rigcheck\viewer_contract_check.py` 运行时校验（项清单见 `docs/152`，**不在此抄项数**——脚本增删项时这里必漂）。
**无障碍契约**（`docs/154`）：同文件 `a11y` 段管 ARIA/键盘/focus/动效降级/接缝形状冗余；`doctor/viewer_a11y_contract` 静态校验 + `python _rigcheck\viewer_a11y_check.py` 运行时校验（项清单见 `docs/154`，**不在此抄项数**——`docs/194` 已判过「AGENTS 的 a11y 项数」是把汇总行一起数的错数）。
脚本读状态走 `window.__V.snapshot()`，读超线边走 `#edgeTable` 文本表——**别去猜 DOM 结构**。
**查看器前端已分模块**（2026-11-30 五批，`docs/169`）：纯工具/舞台/缓存/配置表/UI 域在 `defect_viewer/js/*.js` + `viewer.css`；
新代码准入线 = 不读顶层可变状态才可外提，读 `gate/D/stat/curAsset` 的编排渲染留 app.js；契约闸合并 grep 全部 viewer JS 源，搬代码不误红。

## 新资产绑骨入口（2026-11-27 茉子实测）

生成件默认无骨架，走 `Rigify 带手指 metarig + 骨热`，别再拉外部工具：
Rigify 是 Blender 5.2 内置，`metarigs/human.py` 自带全手指链；论文只给"合理权重"，
给不了"过不过 0.9% 身高 gate"（`docs/007`）。
**要动权重/绑骨方案前，先查文献对标，别空想第五种改法**：已验 PDF 清单（哪篇对应哪条判据）`docs/007`；
调研范式（分层路线 + 采用边界 + 明确不采用项）`docs/185`；缺陷判据与文献对照 `docs/709`。
**论文只验闸门、不给 gate 答案**（`docs/007` §怎么用）。

**权重分路看件-骨域对齐度（2026-11-29 定，`docs/119` §四）**：
件边界对齐单骨影响域（解剖边界拆件、硬质附件）→ **件→骨直接指定权重 1.0**；
跨关节长壳（裙摆/大袖/躯干）与 Tripo 自由拆件 → 仍走 heat+零权重吸附。
别对跨多骨域的件硬整件绑死，必撕裂。

**「一端固定、整体下垂」的长壳要单独建骨链（2026-11-30，`docs/173`/`174`/`175`）**：
整件自动权重会被最近骨切成数段。做法：按连通壳拆出 → 建 2 级骨链（父挂挂点骨）→
按高度/弧长分层 `smoothstep` 权重，重算前清掉该壳全部旧组。验收两条：**抬相邻骨 30° 该壳位移 = 0**；
**动挂点骨后在挂点骨局部空间残差 ≈ 0**。前提：热扩散只在连续单层表面成立。

**先判「壳独立不独立」再选手术（2026-11-30，`docs/176`）**：上面那套只对**独立壳**成立。
焊合壳（大袖+躯干+长发同壳）剥不出来，加骨链必撕袖根；只能做 **band 内权重平滑**，
判据换**边长拉伸倍数**（布面 p99 ≈1.1，>2× 红线）——焊合壳上要求「袖子不动」= 要求「手臂不动」，自相矛盾。
同族第三次踩坑证据与数字见 `docs/176`。

**绑前 30 秒预检**：`run.py rigfit x.obj|x.glb`——面数/面骨比/焊接/UV/翻面/材质逐项判定，BLOCKED 就别开绑（`docs/111`）。

流程要点（完整数字与坑见 `docs/103`/`300`/`500`/`201`/`601`）：

0. **摆位可走 ARP AI 自动化**（茉子试点，DEF-spine 134mm 优于手写 220mm）：smart_render → smart_joints → smart_metarig。
   只支持站立 A/T-pose；手指推理默认不启用（假优势实测）。
1. **生成端先控面**：`--face-count 60000`（默认 50 万是存量 143 万面的元凶）。
2. **metarig 必须按模型实际关节逐骨摆位**，不能整体缩放/旋转 T-pose。
   **抄别的资产的 rig 模板前先量本件轴向**（每件朝向可能不同，照抄 = 四肢骨摆进空气）。
   验证骨真在肢体里：GLB 上转 DEF-thigh 45°，数腿区被驱动顶点占比。
3. **形变只在导出的 GLB 上量**（`glb_probe.py --poses`）：Rigify 的 `DEF-*` 带 `COPY_TRANSFORMS`，`.blend` 里转会被覆盖 → 空跑假通过。
4. `deliver --poses` 的 Rigify 假通过已修（检测到 skipped/blocked 自动用 glb_probe 补跑）；交付后仍建议单独复核一次。
5. **挡不住的别硬修**：`DEF-spine` 转 45° 的 182mm 是几何必然，四次实验全无效（`docs/300`）。
   要过 gate 只能改验收口径，或写进 `known_limits`。别试第五种改法。
6. **metarig 摆位链式走**（human metarig 没有 neck/head 骨，`spine.004/005/006` 是颈头）；断连只为摆位，generate 前按默认 CONN 恢复。
   **generate 前一律删 face 子树，表情走贴图/morph**（face 骨对表情无帮助只贡献撕裂，−49% 实测）。
7. **heat 全零 / GLB 链骨断裂根因**（`docs/601`）：先删零面积面/零长度边；二级链骨要 DEF- 前缀 + use_deform=True + 父骨换 DEF-*；
   后台摆姿读 evaluated mesh、转 IK 目标不转 FK。

## 目录约定

- 每资产在**资产根目录**放一份 `asset.json`，由 `manifest.py` 生成，`status` 由事实推导，不手填；
  子目录旧副本一律删掉。
- **阶段指针的机读真源在台账、按服装层**：`files.stage`（主服装）/ `files.outfits.<服装>.stage`，
  写入口 `manifest.py --stage S4 [--outfit 服装]`；`说明.md` 那段只是人读入口，不符时 `status` 报
  `STAGE_LEDGER_CONFLICT` / `STAGE_LEDGER_MISSING`。旁套读数同样不开第二份 `asset.json`——进 `files.outfits`（`docs/1001`）。
  候选件另有槽位：`asset_*.json` 由 `status` 报 `POINTER_CANDIDATE`，待拍板 ADR 报 `ADR_PENDING`（`docs/1005 §七`）。

- 每个资产 `说明.md` 的「下一步」必须写**当前处于 S 几 + 下一阶段入口命令**（状态机见 `docs/003`）：
  这是**人读**的阶段指针落点，一个阶段收尾时顺手推进它；机读真源是 `files.stage`（上一条），两边不一致由 `status` 打红。

- 脚本只进 `_rigcheck/`；**文档一律进 `docs/`**；`_rigcheck/reports/` 只放数据，不再放 `*.md`。
  资产目录里只放资产、`asset.json`、该资产的 `说明.md`。
- **新交付件落 `绑定成品/<服装>/<生成线>/`**（2026-12-03，`docs/738` 方案 F）：平铺目录把「服装 × 生成线 × 版本」三维压在一层，
  是「文件名 ≠ 指针」那条硬规矩的来源；`status` 报 `LAYOUT_FLAT` 黄旗，**老件不迁**（指针逐位不动），
  只在要出第二套服装时按需搬 + 同步改指针；落点算 `python _rigcheck\deliver_layout.py --asset X --outfit Y --line Z`。
- **绑定工作区按生成线分目录**（2026-12-03）：`<资产>/<服装>/绑定工作区（<生成线>）/`；`生成源*/高精度/` 只作烘焙/参考，**不建工作区、不作绑定输入**，绑定只从智能网格/图生低模进（`layout_audit` 的 B3 抓无线名目录）。
- **判据版本随读数固化**（2026-12-03，`docs/738` 方案 A）：探针产出 `tool_rev`/`rule_deps`，`manifest` 抄进 `checks`，
  `status` 比对当前判据版本，不一致报 `RULE_REV_OLD` 黄旗（缺版本号报 `RULE_REV_UNKNOWN`）；
  **改判据常量必 bump 对应 `*_REV`**（单源在 `rigcheck_util.RULE_SOURCES`），否则旧读数静默过期——黄旗不是红闸（判词过期、数值仍有效）。
- **重冻结单传 `--gate` 不洗状态/版本**（2026-12-03，R41，`test_gate_refreeze` 钉）：status 从保留 checks 推导
  （旧 PASS_WITH_LIMITS 不降 PASS、新 FAIL 升 BLOCKED），旧 bind/`known_limits`/reasons 保全；
  `glb_gate` 的 `tool_rev`/`rule_deps` 在**报告顶层**不在记录级。证据 `docs/738` 四·补之四。
- **形变判词看「量级」不看「率」**（2026-12-03，`docs/738` 方案 B）：跨件比 `over_total` 先归一面数（边/千面），
  回归只比**同资产同骨架**的上一版 `peak_mm`；失败率不进验收（`docs/149:33` 量纲禁令），
  报告项跑 `python _rigcheck\run.py magnitude`（不改交付结论）。
- **`_rigcheck/reports/` 根级散件已冻结**（328 个历史件，基线 `reports_root_baseline.py`，`toollint` 规则 14 硬拦新增）：
  新读数只进 `defect/<资产>/ · part/<资产>/ · <资产>_parts/`（S1 分色渲染约定件），跨资产一次性件进 `legacy/`——根级只减不增（`docs/218`）。
- **资产账迁出后，依赖资产扫描的生成块要退役、不硬留**：主仓 `README.md` 的 `assets-status`、`docs/900` 的 `assets-overview`、
  `docs/003` 的 `anim-summary` 随资产迁入 `rigcheck-assets`（2026-12-03）退役——块标记摘掉、GENERATORS/SOURCES 同步摘除、表体留快照；
  嵌套独立仓（`rigcheck-*`）的文档不进主仓 table 检查，否则主仓扫不到资产时跨界假红。判据与清仓见 `docs/1008`。
- `AGENTS.md` 只写会改变行为的规则（一行触发器 + 指针），证据细节落 `docs/`。
- git 只收 `*.md` 与 `asset.json`（白名单在根 `.gitignore`）。`.blend/.glb/.fbx` 不进库，
  改完资产重跑 `backup_manifest.sha256`。`_rigcheck/` 是嵌套独立仓库，改脚本去那里单独提交推送。
- Blender 探针共用 `_rigcheck\riglib.py`。新写探针先看它，别各自再挑一次网格或自己拼 `animation_data.action`。
  **导入模型一律走 `riglib.import_model(path)`**（2026-12-02 收口）：工厂重置+按扩展名分发+对象分类唯一实现，
  别再手写 `read_factory_settings + import_scene.gltf/obj_import` 两件套（存量 23 处，漏工厂重置=场景残留假读数）；旧件触碰时顺手迁。
- 同资产多版本用 `-vN` 后缀，不覆盖旧版；`dbg_*` / `diag_*` 属中间件，不放在交付目录。
- **外来脚手架不进本库**：OfficeAce governance pack 会注入 `BACKLOG.md`/`SOP.md`/`features/` 等，
  **再被注入就再删**（判据见锐评台账 R7-F36）。
- 已绑定资产：8 件（千恋五人 + 莲 + 碧蓝/战舰独角兽），账已迁入 `rigcheck-assets`（2026-12-03）；
  **7 件 PASS_WITH_LIMITS，鞍马小春 2026-12-03 复检 BLOCKED**
  （指针件 forearm/hand 整族 0 权重，处置待拍板），指针均出自 Tripo 重做线。证据 `docs/738` 四·补之四。
  **别按文件名猜指针，认 `rigcheck-assets` 内 `run.py status . --layer invar` 的 `files.glb.raw`**；指针族谱与旧线存档见 `docs/116` 与 `docs/149` §二。

## 提交纪律（2026-11-29 定：全交，不犹豫）

- **工作区有改动就一次性全交**：`git add -A` + 一个提交，不挑文件、不问「要不要提交」。
- **改动是为提交而生的：不撤销、不重做，交全量**。验证要改文件先复制备份、用完从备份还原，
  **别用 `git checkout --` 恢复现场**——它会撤掉同文件里未提交的真改动（2026-11-29 实际踩到）。
- 一次改动一个提交，message 写清改了什么；多人改动允许一个提交装下，message 列要点。
- 两仓库各自 `git add -A`；先工具仓、后主仓库。push 前 `git pull --rebase`，只有真冲突才停，不 `--force`。
- 提交前顺手跑 `table` / `critique` / `toollint`（各一秒）；**红了也交**，把红项写进汇报——
  提交不是质量门，检查才是。**动了判据或编排代码再加 `run.py selftest`**（23s，不在 doctor 默认串里，
  要 `doctor --tests` 才一起跑；测试件此前无人跑过，见 `docs/220`）。

## Sandbox 纪律（2026-11-28 定稿：资产内 .work/）

- **资产实验全部走 `资产目录/.work/`**，不用中央沙箱按日期/拼音建目录（已废除）。
  `.work/` 在 .gitignore 排除，删资产=删目录无残留。
- **动手前先 ls 该资产的 `.work/`**：先看有没有可复用的脚本与报告，别自建平行目录。
- **公共设施不复制**：`_rigcheck/` 探针、Blender、公共沙箱仍在原处；`.work/` 只放该资产私有的东西。
- **交付物进 `绑定成品/`**：最终 .blend/.glb 复制过去，asset.json 的 files 指向仓库内相对路径。
