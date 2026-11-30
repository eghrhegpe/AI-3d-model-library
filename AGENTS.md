# assets-3d-model — 3D 资产区

进这个目录做任何交付前，**先读 `docs/`（经验全在那，索引 `docs/README.md`）**，再动 `_rigcheck/`（只放工具与数据）。
文档分工：经验/报告/决策记录一律 `docs/*.md`；`_rigcheck/` 只留脚本 + `reports/*.json|png` 读数与渲染。
**两仓库分治（2026-11-29 定，入口见根 `README.md`）**：本仓库（`AI-3d-model-library`）只收文档与 `asset.json`；
`_rigcheck/` 是独立 git 仓库（`rigcheck-tools`，clone 到本目录下），脚本与 `reports/` 读数 push 到它自己的远端，
改脚本要在 `_rigcheck/` 里单独 commit + push，别指望主仓库带走它们。
本项目的成品资产建议采用中文文件名，但搜索工具也因此不可靠。
开工前确认主线，并按 `docs/README.md`「每轮注意力预算」执行：一轮只回答一个主问题，
先写范围、停止条件和读取预算；按需 Read/Grep，禁止整树或大文件全量展开。
跨文件探索交给子代理分片，主代理只复核决定性证据；达到预算即收口，余项开下一轮。
建模属创意行业，应大胆做对照试验,证实各方案收益场景、证实不可行方案需留下证据。
**写法规矩（2026-11-30 定）**：新坑往本文件里写时，**只写一行触发器 + 指针，证据叙事直接落 `docs/`**；
条目超过 3 行就下沉（下沉件归档在 `docs/149`）。

# 文件路径

工程文件需分类存储，参考如下：

`千恋万花-朝武芳乃\`
├─ `asset.json` ← 骨骼信息
├─ `说明.md` ← 开发进度
├─ `绑定成品\` ← 存储各个绑定环节中较好的一版模型，一般为 .blend/.glb
├─ `obj智能拓扑模型（tripo3d-p2）\` ← 保存原始模型，用于反查tripo3d生成侧是否输出异常
├─ `xx服-三视图\` ← 保存获取的原始立绘，生成的三视图，裁剪出的三张单图。
└─ `.work\` ← 脚本、dbg_*、废版、报告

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

**同一堵墙**：17 骨 × 143 万面 = 面骨比 8.4 万 : 1。不先减面 / 分件 / 补骨，
换工具、调权重、读论文都是原地转。补骨有效但有限：孤岛骨链削 Idle 23% / Wave 17%，
跨关节长壳要中继骨链，见 `docs/200-ch_congyu_refit_trials.md` 末节。

## 出库路径（一条命令）

```powershell
python _rigcheck\run.py deliver --asset ch_x --blend x.blend --glb x.glb --out 资产目录\asset.json --poses
```

三个坑（证据见 `docs/149` §二）：**`--poses` 必带**（否则 .blend 侧读数冒充 GLB）；
**重跑 deliver 洗掉 known_limits**（带 `--note` 或事后 `manifest.py --gate/--probe/--anim` 单独固化，不必重跑探针）；
**手工固化 `--gate` 必须指当前 `--glb` 的读数**（按路径匹配，指旧件 = 整段静默消失；换文件就重跑 `glb_gate.py`）。

按序跑 结构 → 绑定 → 形变 → 动作 → `asset.json`，`status` 由事实推导，BLOCKED 时退出码 1。
不合格但不知道原因：`run.py audit --blend x.blend`（硬分段/错绑）、`run.py where --blend x.blend --bone chest`（定位到边）。
整棵树结构闸门：`python _rigcheck\run.py gate .`
全树状态刷新（不跑 Blender，秒级）：`python _rigcheck\run.py status`——红=成品或输入丢失（退出码 1），
机读数据落 `_rigcheck/reports/status.json`；与手写状态冲突时以它为准（`docs/003-PIPELINE.md` 推进规则 4）。
接手资产先看现状：`run.py brief . --asset X`（秒级不开 Blender）；观感裁定要图：`run.py shots --glb x.glb`（只渲不判，见 `docs/110`）。
如果模型在生成阶段就有问题，请告知用户进行局部重绘。

**文档里的机器数字一律不手抄**（2026-11-29 定）：`run.py table --write` 回填生成块，
`doctor` 的 table 检查抓「文档写的 ≠ 机器算的」。记号三种与已生成块清单见 `docs/149` §二。
要点：**手改生成块会被 doctor 拦下**；别把记号塞进代码围栏；**`说明.md` 的阶段指针仍然手写**（生成会成环）。
**锐评结论一律进台账**：唯一存放处 `_rigcheck/reports/critique/ledger.json`，人读索引 `docs/critiques/README.md`，
校验 `run.py critique .`（已挂进 `doctor`）。四条规矩与八字域分类见该文件头部；
**数值类锐评结论不直接采信**，回 `blender -b` 复核后再进编号文档；**锐评只读，不得直接改交付件与 `asset.json`**。
**「重导过没重固化」黄标看 sha256 不只看 mtime**（2026-11-29 实测批量拷贝顶高 mtime 假警 8/8）：
内容与 `backup_manifest.sha256` 一致 = 只是被拷贝过，不报警（`stale = "copy_only"`）。

**设定图叠模型正视图**：`run.py overlay --asset X`（不给 `--ref` 自动取 `asset.json` 的 `refs.character_art`；
`--all` 全树刷、`--check` 只比指纹秒级，退出码 1 = 有读数过期。跨版本比较前先跑 `--check`）。
**这是辅助尺子不是闸门**，只做同资产横向比较；输入用错时工具会拒绝出数。
读数三坑（画幅裁切/镜像摆位/横向锚点）见 `docs/149` §二；量前先确认 `model_clipped`、躯干对齐误差、`chirality_*`。
**基准立绘登记在 `asset.json` 元数据里（`manifest.py --ref-art`），别在命令行里敲路径**。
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
全部 `part_peek.py` 登记**，不挑一版走人。区分设计级变体（比件清单/件形态）与拓扑级变体（`objdiff` 比焊接健康）。
坏件单独送生成端**局部重建**，不整件重跑。
**素体进门只见数字、不见分色图 = v3 多层 model_dirs 契约断裂（2026-11-30 模拟新用户实测，工具仓 `197ceac` 修）**；
分色图走变体页「▶ 渲这版」按需触发（`/api/render-variant`，`docs/151` §四）；Blender 环境状态在 `/api/status` 的 `env.blender`。

**格式三腿分治（2026-11-28 定，修订 `docs/119`）**：素模/贴图交换腿与 `.work/` 试验中间件**一律默认 OBJ**
（贴图外挂、纯文本可直读；FBX 无纯 Python 读取器，`114`）。四边面**不再是本地加工目标**；
形变/动作验收探针例外（只认 GLB）。交付腿仍是 GLB + `.blend`。代价与边界见 `docs/002` §九。

**未绑的生成件 OBJ 进门先焊**：`obj_peek.py x.obj` 看「连通块 / 边界边 / 重合顶点」三个数
（四版实测 929–1,073 块，按距离合并 0.1 mm 后 41–56 块，`docs/400`/`docs/600`）。
观感上焊前焊后完全一样，别用眼睛判。取景看形用 `mesh_render.py`（`--weld` 对比、`--box` 特写、`--outdir` 绝对路径）。

> **⚠️ 「先焊」只管未绑的生成件。已绑好权重的资产禁止焊**——耀星 Body 42,195 顶点里 17,510 个共位点
> 全部跨壳体（权重差 p99 1.0）：焊了 = 强行让不同骨同步变形 → 撕（目录已移除，commit `091dc17`，此条留档）。
> 判断顺序：**先看有没有权重**——有权重就不许动拓扑（除非重刷权重+重测）。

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
- **骨数**：≥60 且含手指链。17 根 = VRM 形式合规，但没手、没表情、没发丝。
- **面/骨比**：>2,000 硬分段必现，>10,000 等于这根骨绑不动这块面。参考值：VRoid 样本 173。
- **道具/静物短路**：`--tier prop`——不含形变的资产走 S0→S1→prop budget→S5/S6，**跳过 S2–S4**（`013` §2.1）。

## 验收口径：闸门与尺子（分类总表见 `docs/149` §一）

**四条闸门（唯一验收口径，pass/fail）**：

| 检查 | 不通过的含义 |
|---|---|
| 结构 | `RIG_NO_SKIN` = 有权重无骨架，引擎里是静态模型 |
| 绑定 | `weighted` 小于顶点数 = 权重是空的 |
| 形变 | 单骨 ±45° 超线姿态数 >0，必须写进 `asset.json` 的 `known_limits` |
| 动作 | 自带动作本身超线 = 权重或关键帧有错，不是风格问题 |

主指标是**边长绝对增量(mm)**，gate = 身高 × 0.9%。不要用拉伸比定阈值。
**指标必须成对读**：峰值 mm 和超线边数（只盯峰值会被骗，v4 实测峰值 −59% 而超线边 +34%）。
有判别力的是**量级**：修复目标 =「超线边回到几百、最坏 mm 回到三位数」，不是归零
（商用模型在这口径下也有 22–49% 单骨超线，失败率不是质量分）。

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
- **先查已撞的墙，再挖新工具。** 进 `_rigcheck/reports/`、`docs/` 的 `*_TRIALS.md`/`*_NOTES.md` 扫一眼再动手。
  四条线曾各自独立得出「VRMify 救不了老资产」，谁都没翻对方的报告。同一条结论别验两遍。
- **改 `defect_viewer/app.js` 的模块顶层 `let/const` 声明顺序 = 改初始化顺序。**
  模块体从上往下跑，跨过一个**同步执行的顶层 `if` 块**再读后面的声明 = TDZ ReferenceError
  → 整个模块初始化中断（页面半成品、3D 视口空白，界面无报错）。`?asset=` 深链曾因此必崩（`docs/152` §三）。
- **顶点组索引 ≠ 骨的枚举序号——凡读「某根骨的权重重心」一律按名字映射。**
  `name = mesh.vertex_groups[g.group].name` 再按名字找骨（Rigify 501 骨 / 73 顶点组，顺序差一位全错）。
  见 `docs/504` §五。
- **「标注左右对不上」先量网格，别先怀疑命名。**「镜像左边得右边」的前提是网格左右对称；
  前提不成立就会把几何 bug 做成标注 bug（芳乃 `.L` 链实测）。
- **别在任何渲染/比对脚本里硬编码朝向。**「front」是资产的属性：仓库里同时存在 -Y 与 +Y 两套约定，
  硬编码曾让 8 件资产 `shots` 全线渲反。每件导入先 `facing.py` 判一次；`run.py shots` 已自动判（`docs/125`）。
- **量任何东西之前先认「当前指针件」**：交付文件是 `asset.json` 的 `files.glb`，
  **文件名不等于指针**（`*_sym_animated.glb` vs `*_tripo_animated.glb` 同目录并存，骨架不同）。
  拿错文件读数全废。
- **别把「四条闸门全过」当「资产可用」**——还要查「骨在不在肢体里」（见上面报告项第二条）。
- **overlay 读数只在同一版工具下横向比**：读数 JSON 带 `tool_version`/`glb_sha256`，工具一改、交付件一重导，旧读数当场作废。

## 资产控制台

正式入口：仓库根 `python _rigcheck\run.py serve`（默认 127.0.0.1:8123）→ http://127.0.0.1:8123
（`run.py` 的命令表是唯一入口清单；`/api/status` 带 `viewer.sha`，改了后端没重启页面会自己说「跑的是旧代码」）。
**换机器/双击启动用 `_rigcheck\serve.cmd`**（先切 UTF-8 再起服务；`.cmd` 必须纯 ASCII + CRLF）。
同端口重复启动会被拒绝并提示换端口（Windows 双进程假绑定的教训见 `docs/146` §五）。
AI 走 `/api/status`、`/api/analyze`、`/api/defect`（`docs/105`）。
defect/animdefect 读数一律按资产分目录 `reports/defect/<资产目录名>/`——**目录即归属**，别平铺到 `reports/` 根。
「出动作 defect 数据」按钮 → `anim_defect_export.py`（`docs/506`）：动作撕裂位置与骨归因不必重跑 blender 就能复核。
探针读数变「哪里有问题」：`defect_export.py` + `_rigcheck/defect_viewer/` 叠加渲染（数值仍只认探针）。
只想亲眼看视口（不产出数值）：开 GUI，`python _rigcheck\bl_bridge.py shot --out x.png`。别为了看视口去装 MCP。
AI 要看控制台首页整幅画面：`python _rigcheck\home_shot.py --asset X`（CDP 无头截图；Edge `--screenshot` flag 对 SPA 首页是实测死路，三条看图路由与「立绘启发式归 viewer 勿迁」见 `docs/150`）。
**AI 操作契约**（`docs/152`）：`_rigcheck/defect_viewer/contract.json` 是选择器与 URL 参数的**唯一清单**；
`doctor/viewer_ai_contract` 静态校验（清单外的 testid 判红），`python _rigcheck\viewer_contract_check.py` 运行时校验（真浏览器 8 项）。
**无障碍契约**（`docs/154`）：同文件 `a11y` 段管 ARIA/键盘/focus/动效降级/接缝形状冗余；`doctor/viewer_a11y_contract` 静态校验，
`python _rigcheck\viewer_a11y_check.py` 运行时 13 项（`--data` 可指读数验活路径；现有读数无跨件接缝，点形状靠静态契约锁）。
脚本读状态走 `window.__V.snapshot()`，读超线边走 `#edgeTable` 文本表——**别去猜 DOM 结构**。

## 新资产绑骨入口（2026-11-27 茉子实测）

生成件默认无骨架，走 `Rigify 带手指 metarig + 骨热`，别再拉外部工具或搜论文：
Rigify 是 Blender 5.2 内置，`metarigs/human.py` 自带全手指链；论文只给"合理权重"，
给不了"过不过 0.9% 身高 gate"（`docs/007`）。

**权重分路看件-骨域对齐度（2026-11-29 定，`docs/119` §四）**：
件边界对齐单骨影响域（解剖边界拆件、硬质附件）→ **件→骨直接指定权重 1.0**；
跨关节长壳（裙摆/大袖/躯干）与 Tripo 自由拆件 → 仍走 heat+零权重吸附。
别对跨多骨域的件硬整件绑死，必撕裂。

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
- 每个资产 `说明.md` 的「下一步」必须写**当前处于 S 几 + 下一阶段入口命令**（状态机见 `docs/003`）：
  这是阶段指针的落点，一个阶段收尾时顺手推进它。
- 脚本只进 `_rigcheck/`；**文档一律进 `docs/`**；`_rigcheck/reports/` 只放数据，不再放 `*.md`。
  资产目录里只放资产、`asset.json`、该资产的 `说明.md`。
- `AGENTS.md` 只写会改变行为的规则（一行触发器 + 指针），证据细节落 `docs/`。
- git 只收 `*.md` 与 `asset.json`（白名单在根 `.gitignore`）。`.blend/.glb/.fbx` 不进库，
  改完资产重跑 `backup_manifest.sha256`。`_rigcheck/` 是嵌套独立仓库，改脚本去那里单独提交推送。
- Blender 探针共用 `_rigcheck\riglib.py`。新写探针先看它，别各自再挑一次网格或自己拼 `animation_data.action`。
- 同资产多版本用 `-vN` 后缀，不覆盖旧版；`dbg_*` / `diag_*` 属中间件，不放在交付目录。
- **外来脚手架不进本库**：OfficeAce governance pack 会注入 `BACKLOG.md`/`SOP.md`/`features/` 等，
  **再被注入就再删**（判据见锐评台账 R7-F36）。
- 已绑定资产：8 件（千恋五人 + 莲 + 碧蓝/战舰独角兽）全部 PASS_WITH_LIMITS，指针均出自 Tripo 重做线。
  **别按文件名猜指针，认 `run.py status .` 的 `files.glb.raw`**；指针族谱与旧线存档见 `docs/116` 与 `docs/149` §二。

## 提交纪律（2026-11-29 定：全交，不犹豫）

- **工作区有改动就一次性全交**：`git add -A` + 一个提交，不挑文件、不问「要不要提交」。
- **改动是为提交而生的：不撤销、不重做，交全量**。验证要改文件先复制备份、用完从备份还原，
  **别用 `git checkout --` 恢复现场**——它会撤掉同文件里未提交的真改动（2026-11-29 实际踩到）。
- 一次改动一个提交，message 写清改了什么；多人改动允许一个提交装下，message 列要点。
- 两仓库各自 `git add -A`；先工具仓、后主仓库。push 前 `git pull --rebase`，只有真冲突才停，不 `--force`。
- 提交前顺手跑 `table` / `critique` / `toollint`（各一秒）；**红了也交**，把红项写进汇报——
  提交不是质量门，检查才是。

## Sandbox 纪律（2026-11-28 定稿：资产内 .work/）

- **资产实验全部走 `资产目录/.work/`**，不用中央沙箱按日期/拼音建目录（已废除）。
  `.work/` 在 .gitignore 排除，删资产=删目录无残留。
- **动手前先 ls 该资产的 `.work/`**：先看有没有可复用的脚本与报告，别自建平行目录。
- **公共设施不复制**：`_rigcheck/` 探针、Blender、公共沙箱仍在原处；`.work/` 只放该资产私有的东西。
- **交付物进 `绑定成品/`**：最终 .blend/.glb 复制过去，asset.json 的 files 指向仓库内相对路径。
