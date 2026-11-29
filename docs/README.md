# docs/ — 项目知识库（所有经验都在这）

`AGENTS.md` 在根目录（入口/宪法，工具默认读根）。**这里收全部经验类文档**：标准、调研、试验决策记录、逐资产验收报告。
资产自己的 `说明.md` 留在各资产目录（目录摘要 + 指向这里的报告）。

> **2026-11-28 定的规矩**：经验/报告/决策记录一律 `*.md` → `docs/`；
> `_rigcheck/reports/` 只放数据（`*.json` 读数、`*.png` 渲染），不放文档。
> 起因：经验曾经放在 `_rigcheck/reports/*.md`，没人会想到去那里翻，同一条结论被两路各自重验了一遍（0912/0920 那批）。

## 进门顺序（新来的 AI 按这个读）

1. `../AGENTS.md` — 死路表、四条闸门、入场预算、目录约定（**先看这个，别先看代码**）
2. 本文 = 索引
3. 按下面「按用途读」跳，不要顺着目录瞎翻

## 全量清单

| 文档 | 是什么 | 来源 | 状态 |
|---|---|---|---|
| `003-PIPELINE.md` | **全流程状态机 S0–S6**（生成→体检→绑骨→扫描→动画→贴图→终产物）+ 各资产当前阶段 + 推进规则（说明.md 承载阶段指针） | 本机实跑汇总 | 11-28 落档（起因：AI 绑完就停，无 next 指针） || `001-RIGCHECK.md` | **闸门手册**：三步用法、判据口径、五条检测、`.blend` vs GLB、基线、坑、`run.py` 各子命令 | 本机工具链实测 | 11-28 从 `_rigcheck/README.md` 迁入 |
| `002-ASSET_STANDARD.md` | 绑定前口径：面数/骨/面骨比/预算硬门槛 + 交换格式取用规则（OBJ 查拓扑 + 素模/贴图交换腿/.work 中间件默认 OBJ，GLB 验形变交付） | 外标+实测+自定 | 11-28 扩 |
| `016-tool_index_2026-11-29.md` | **`_rigcheck/` 72 工具全景索引**：按编排/纯Python秒检/Blender无头探针/渲染出图/试验存档五层分流，每工具一句用途+可视化形态；上荧幕原则（viewer 缺数据供给不缺 UI） | 全量盘点 | 11-29 |
| `100-AUTORIG_TRIALS.md` | 自动绑定试了什么、闸门量出什么（**决策记录，非工具评测**）；含「只搬权重回 24 骨」的结论 | 本机实跑（莲的 4 个 Rigify 工程 + ARP 3.78.32） | 11-27 落档 |
| `005-VRM_TUTORIAL_PIPELINE.md` | 柳下书 VRM 教程 0–15 集逐集手法整理（含「绑定前先合并顶点」） | B 站 UP「中二少年柳下书」 | 11-27 落档 |
| `vrm-tutorial/`（00-总纲 + ep00/03–15 共 16 篇） | **新时代 VRM 教程论文级长文档**：00 总纲=全流程拓扑+面数预算专章（3万–8万 皮套预算、按部件分配）；ep 逐集「能搬什么」清单（生成控面/分件/布线/UV/PT 贴图/绑骨/shapekey/Unity 导 VRM/Warudo 验证/MMD/ARP 动画） | B 站 UP「中二少年柳下书」逐集字幕（挪入自 bili-duty） | 11-28 挪入，入口 `vrm-tutorial/00-总纲-面数预算与全流程.md` |
| `006-AI_PIPELINE_NOTES.md` | 五条 AI 产线调研（Claude娘/Gemini/GPT6/柳下书/openagi）+ 待验清单；openagi 条目含贴图语义重绘 12 条件对照的可用结论 | B 站实战视频简介+评论区 + openagi 仓库实测文档 | 11-28 增补 |
| `004-GEN_SIDE_NOTES.md` | 生成侧入口实测：输入互斥、ViewType 白名单、多视图限制、三角/四边面路径 | 本机调用 WorkBuddy 3D 接口 | 11-28 从 `_rigcheck/` 迁入 |
| `007-PAPERS.md` | 论文怎么读、读哪几篇、为什么论文给不了 gate 答案 | 本机读 PDF | 11-28 从 `_rigcheck/papers/` 迁入 |
| `200-ch_congyu_refit_trials.md` | 丛雨改判三方向全失败 + 孤岛骨链/中继骨链的边际收益 | 本机实跑 | 11-27 |
| `300-matsuri_rigify_trial_2026-11-27.md` | 常陆茉子 Rigify 绑骨三版摆位对照（T-pose / 整体转 50° / 逐骨摆位） | 本机实跑 | 11-27 |
| `101-vrmify_contrast_2026-11-27.md` | VRMify 转存量资产为什么不行（只吃 PMX / 只验 schema） | 本机实跑 + 读码 | 11-27 |
| `008-bl_scripts_audit.md` | `_rigcheck` 脚本盘点：每个探针实际量什么、哪些会骗人 | 读码 + 抽查 | 11-27 |
| `009-topology-wireframe.md` | 布线/拓扑三层结论（引擎三角化机制 / 四边面·N-gon 规则 / 智能拓扑·改线）+ **2026 面数分流**（低面数 <4000 三角网页端智能拓扑可直出可动模型，跳过重拓扑；高面数/精细卡结构仍桌面端重拓扑+手动改线） | B 站 H_M_Z/羊驼青年/茶澧工/腾讯混元1.1/Tripo一键绑骨 字幕 | 11-27 落档（11-28 挪入 3D 工作区） |
| `403-tripo-rework-ledger.md` | Tripo 角色返工账 + 分步计时模板（生成/修拓扑/改贴图/绑骨各多久、固定灯机只换材质定位塑料感卡哪层）+ **openagi（虚幻茅场 plusdd234）UV 岛拆件算法**（并查集按 UV 一致性并岛，拆头发 15min→1min，已复刻成 Blender bmesh 接进 image-to-3d skill） | 本机实战 + B 站 openagi 仓库实测 | 11-28 落档 |
| `400-honami_obj_health_2026-11-28.md` | 朝武芳乃 v1–v4 智能网格 OBJ 体检（929–1,073 块 = 没焊，边界边 −86%） | 本机实跑 | 11-28 |
| `401-honami_noweights_misjudge_2026-11-28.md` | 朝武芳乃 BLOCKED 冤案：692/27,091 无权重顶点被判「全部为空」；neutral_bone 上接缝榜 = 补权信号；重导 GLB 必须复刻导出参数 | 本机实跑 | 11-28 |
| `402-fangnai_walk_dynamic_2026-11-28.md` | 芳乃 walk 动画**引擎侧观感验证**（Godot 4.7.2 headless 渲 6 帧）：动画真实生效、温和包线（大腿±30°/膝 0..25°）无撕裂、贴图分区动态成立；两个坑直接抄：**不 force_draw 全是同一帧**、GLB 实例旋转被重置（绕行=相机加 roll，正式用走导入器 -Z up） | 本机实跑（Godot headless） | 11-28 |
| `404-fangnai_texture_trials_2026-11-28.md` | 朝武芳乃贴图阶段试验：z 分区底色 v1→v2（对照立绘校正）、OpenAGI char3d-exp 反投 **⛔ 不适用**（1,294 碎岛覆盖率 55%、丢 305 岛）、Tripo 网版入口；含「跑工具前先写前提假设」的预检教训 | 本机实跑 | 11-28 |
| `405-fangnai_texture_figurine_pipeline.md` | **朝武芳乃贴图手办图流水线**（S5）：图生 3D 贴图的输入图标准=手办图（硬体块/纯色/无描边），四视图像素对齐，含用户卡点与报警→补救递进链 | 本机实跑 | 11-28 |
| `600-luhua_obj_health_2026-11-28.md` | 马庭芦花 v1–v4 同批体检（983–1,138 块，独立复现同一结论） | 本机实跑 | 11-28 |
| `502-koharu_refit_aposeless_2026-11-28.md` | **换 T 姿 2D 原画风参考图重生成补缺件**：提示词两坑（禁 `for 3D modeling`/`flat colors`，必须 `precise T-pose`）；指尖区顶点 229/239→**467/539**、五指成形、眼窝发丝改善、拓扑变（2 块→1 块）；40 积分 / 2 分钟；**重跑绑定链待拍板** |
| `500-koharu_rigify_delivery_2026-11-28.md` | 鞍马小春绑骨交付实测：5.2 metarig 无 neck/head 骨 + connect chain 链式摆位、手臂 y 厚度剖面定位关节、删 face 子树超线边 −47%、glTF corner 顶点数、BONES_LOW 读法 | 本机实跑 | 11-28 |
| `601-luhua_rig_2026-11-28.md` | 马庭芦花全管线绑定 + **链密度参数扫描出 v2**（worst 825→751mm）：heat 全零=零面积面、GLB 导出四连坑（raw_copy deform / DEF- 过滤 / ORG 父过滤 / 祖先保护）、后台摆姿口径（evaluated mesh + IK 目标）、**单变量最优不可加（确认组合实测）** | 本机实跑 | 11-28 |
| `602-luhua_texture_trials_2026-11-28.md` | 芦花贴图五版对比（v3 纯色 / v4/v5 岛级投影 / v6/v7 顶点级投影），**island-count gate 实测复现**（3493 岛 vs 茉子 ~200 vs 芳乃 1294）；**第三轮校准推翻第二轮**：v7「全部对」被渲染+源码复核打回（白斑/斑驳 + 低饱和门/classify_v 两 bug），v3 仍是观感最优，四条取色路线全灭 | 本机实跑 | 11-28（当晚三改） |
| `603-generation_defects_ledger_2026-11-28.md` | **各角色生成端缺件缺陷台账**（小春无手指、茉子眼部空洞、芳乃发白…）+「缺顶点回生成端 / 缺骨权重色走脚本侧」判据 + 白模回 Tripo 对照实验设计（未跑）。含 PBR 直用（自带 UV 件直用 > 投影）vs 投影两路线分治；只论网格层缺件，不背书贴图取色路线 | 本机实跑 | 11-28 |
| `201-congyu_rigify_redo_2026-11-28.md` | 丛雨重做绑骨交付实测（PASS_WITH_LIMITS）：**抄模板前必量轴向**（30 秒量法，v1/v2 四肢骨摆进空气、读数全骗）、FACE_KEEP 对照实验定论「有五官也删 face」、heat 部分无解（离散小岛）+ .blend 判语比 GLB 诚实 + 最近骨补权、seam 同壳 420mm/p95 63mm（v2 的 p95 414 是错轴假象）、anim_probe 修复后首跑 | 本机实跑 | 11-28 |
| `102-matsuri_anim_ikfk_2026-11-28.md` | 茉子 idle/walk 交付 + **Rigify IK 吞 FK 键实锤**：打键前必须 IK_FK=1.0，否则 GLB 动画轨道恒定（小春/丛雨 animated.glb 实测 span 1~2° 全是假动画，茉子修后 35.5°）；动画验收要成对读 anim_probe mm + GLB 轨道 span | 本机实跑 | 11-28 |
| `103-smart_metarig_trial_2026-11-28.md` | **ARP AI 关节检测自动化 metarig 摆位试点**（茉子实测：DEF-spine 最坏 134mm vs 手写 220mm）：smart_render/smart_joints/smart_metarig 三脚本入口、侧别交换铁律（ARP left↔stageA .R）、膝/踝「大误差」目检裁决法、spine.004 精确接链、眼位网格实测锚；手指推理追加（exe 参数序坑、侧别交换同理、表面吸附、**ARP random_pairs 不可复现：单次读数会出假优势**，全对三角化定稿与默认缩放打平，默认不启用） | 本机实跑 | 11-28 |
| `104-appearance_bake_2026-11-28.md` | **零 UV 生成件底色烘焙管线（S5）**（丛雨跑通）：Smart UV→分区顶点色→Emit+AO 烘 2048，蒙皮读数逐项不变；三坑：Workbench TEXTURE 读 **active 图像节点**（烘完没指回最终贴图=渲纯黑）、头部颜色分区必须按**连通块**（几何盒子把刘海误判成脸）、z 带按立绘核对别连片 | 本机实跑 | 11-28 |
| `106-view_workshop_trial_2026-11-28.md` | **视图工坊（openagi multiview）落地实测**（丛雨 945 岛）：深度图/遮罩图/四视图/逐岛平涂 2048²；回投 52% 独立复现岛数闸门，**参数推到顶也只 56%**（六视图救 lost 167→52 但单格 1024→682；inset=0 +3%——瓶颈=岛级 LOD 缺失非参数）；OBJ 无 UV 优雅降级 + **四边面线框无对角线**；与 mesh_render 分工（像素对齐多视图+深度+遮罩用它，进 deliver 链用 mesh_render）；只进 S5 手动参考图，不进自动链。**UV 岛结构色碎岛仍可读 ⇒ 岛数闸门只管采样型取色**（`AGENTS` S5 已补边界）；blob 拦截法拿导出件；AI 拆件依赖 LLM 后端未实跑（与我们并查集拆岛两条路）；**11-28 补**同仓 `char3d-exp` 两条可搬方法（遮罩逐行剖面推 neck/shoulder/waist/hip/ankle 比例；多 seed 按 `0.7*iou+0.3*edgeRatio` 挑参考图，读码未实跑） | 本机 controlled browser | 11-28 |
| `107-genref_prompts_2026-11-28.md` | **生成侧参考图提示词模板**（沙盒 openagi 代码实证）：部位图 8 张 + 全身 3 张英文模板（`apps/chara/app.js:25-42`）、POS/NEG + 5 高度带部位词 + 背/侧视角换词（`tools/char3d-exp/generate.js:35-62`）、补洞「不要写 portrait/face」（`complete.js:38-53`）；**两口径分治**：贴图投影用去描边手办图（`405`）、喂 3D 生成网格用 clean lineart+flat colors（浅灰底）；三条硬规则（CLIP 只懂英文/负向不混正向/图生图不改写）；A-pose vs T-pose 标未校准 | 读码（未实跑生成） | 11-28 |
| `108-voxel-chibi-route_2026-11-28.md` | **体素 Q 版路线实跑**（B 站 BV17mykzjEQq → `Douglath/voxel-chibi-character`）：银灰母版 → 丛雨配色版真跑通，**2,742 三角面 / 5,912 顶点 / 43 骨 / 0 贴图（顶点色）/ 448 KB**（我方丛雨 49,692 面 / 73 骨 / 1 图 / 4.3 MB）；三条读数：`glb_gate` PASS、`budget` **BONES_LOW**（43<90/150）、`glb_probe --poses` 单骨最坏 `coat_L` 643.74 mm；**口径结论**：1 体素=21.7 mm > gate 9 mm，形变闸门对体素风不适用；含三个坑（配色后处理覆盖 palette / 删块要连括号 / Blender 自带 Icosphere 骗图）+ 7 仓库验活 + 「426 个 GLB 实为 479 MB 不是 50 MB」实测修正 | 本机实跑（Node 24 + Blender 5.2） | 11-28 |
| `116-route_uv_compare_glb_uv_peek_2026-11-29.md` | **两条生成路线的 GLB 侧 UV 对照**（新工具 `glb_uv_peek.py`，uv_peek 的 GLB 分身 + 岛数 + texel 密度 + 贴图成本）：小春 quad 智能UV 1,265 岛 / 1 材质 3 张 4096² 图集 vs 莲 tri 拆件 6,569 岛（5.2×）/ 103 材质 103 张碎片——总 texel 反而 9.4M vs 8.8M 几乎一样，「103 张」的真实成本在 draw call 与接缝蜂窝化不在显存；两路线 texel 密度离散都 ~9×（反投不可用再证）。岛数算法三版教训（角点 uvid + 三角形自连才是面邻接连通）与拆件节点变换坑记录在案；二轮加岛级密度定位：两资产独立复现「最糊=头部/发饰区」（worst5 带世界坐标），评质量看岛级/评拉伸看三角级 | 本机实跑（纯 Python GLB 解析） | 11-29 |
| `116-tripo_mesh_redo_line_2026-11-29.md` | **Tripo 网格重做线定调 + 芦花全链试点（成功交付）**：用户拍板保 Tripo 网格+UV+自烘 8192² 贴图（自洽零投影）、剥坏绑定、smart_metarig+Rigify 重绑、动画重定向；芦花读数——S2 单骨最坏 **176mm**（旧线 751mm）、fist 62mm（真五指）、idle 3.6mm / walk 123mm / afraid 101mm；`shots` 观感碎花/五官像素级远超 v3–v7 纯色；**PASS_WITH_LIMITS 入库指针 `luhua_tripo_animated`**。坑：rtt 的 FBX 残留混进交付 GLB（2 mesh，交付前必查 meshes=1）、stageB 对象名硬编码。四千恋资产可推广，每件半小时级；**当晚批量完成五件：芳乃 167mm（afraid 16.4mm，旧线 203mm 接缝随旧网格消失）/茉子 269mm（松袖口）/丛雨 85mm/小春 442mm（网格源换 502 refit 件补手指，裙摆拉拽族，afraid 19.3mm）全 PASS_WITH_LIMITS 入库** | 本机实跑（Blender 5.2.3 全链 + deliver） | 11-29 |
| `115-tripo_fbx_anim_retarget_2026-11-29.md` | **Tripo FBX 库存动画重定向实跑（试点→五资产批量）**：本地增量转移法 + UE→DEF 映射，泛化 `_rigcheck/rtt_tripo.py`（映射 JSON 参数化、骨架自动挑选）；批量读数——茉子 42mm/96 ✅、芦花 52mm/32 ✅、丛雨 92mm/165 ✅、芳乃 203mm/63（与自家 walk 同量级，挂 known_limits）、独角兽 30mm/**3025 条**（143 万面/24 骨刚度不足，仅静态展示）。峰值归因三轮追查：颈段空隙假设证伪（rig7b 补映射无变化）；芳乃 63 条超线边定位在头↔肩权重边界=资产自身接缝（远在 torso_twist 1094mm 包络内）；教训：驱动着的 pose 上做逐骨静默会全被曲线覆盖、evaluated data 顶点数错位使位移读数不可信只认边长、step 4 漏奇数帧要 step 1。附带复现 `113` 判词（Tripo 网格×Tripo 绑定 angry_01 = 489mm）；坑：anim_probe 非 NLA 不静音 NLA（已修入 `_rigcheck`）、5.2 先挂 action 再插键、`pick_armature` 混文件误选 41 骨 FBX | 本机实跑（Blender 5.2.3 无头 + anim_probe） | 11-29 |
| `114-fbx_vs_glb_export_2026-11-29.md` | **导出格式选型实测**（芦花 animated + 小春 PBR 件同资产 GLB/FBX 往返对比）：GLB 往返零丢项（骨/权重/动画/贴图自动内嵌/动画名干净）；FBX 骨权重几何无损但**两个实锤坑**——`embed_textures=True` 单独给无效（必须 `path_mode='COPY'`，否则贴图全丢）、FBX 7400 无 PBR 槽（4 张 PBR 只活 basecolor+normal）；动画名带骨架前缀要引擎里改名。**结论：交付/交换一律 GLB 不变，FBX 只在目标引擎点名要时导且必带 COPY+embed 旗标** | 本机实跑（Blender 5.2.3 无头往返） | 11-29 |
| `113-seedsan_baseline_tripo_rig_2026-11-28.md` | **权威形变基线 Seed-san（VRM 联盟 CC0，80 骨全手指链）+ Tripo 自带绑定判词**：同探针同口径对比——Seed-san 单骨超线率 15% / 最坏 85 mm / 最坏边 310（落 `001` 商用基线内，**探针口径被权威样本校准为可信**）；莲 Tripo 42 骨 80% 超线 / Root 700 mm / CalfTwist01 869 边；权重解剖=44.3% 落 Root + 四肢主骨 1–5 顶点（肘膝无铰链），**结构像样权重是坏的，别在坏权重上增量修补，剥骨走自家 Rigify+heat**；修复目标用 Seed-san 定标（最坏三位数 mm / 边几百）；顺手修 probe_deform 词表（+calf/lowerleg/upperleg/lowerarm），并记 stdout UNMATCHED 段=部分未命中≠整姿态跳过的读数坑 | 本机实跑（Blender 5.2 + `glb_probe --poses`） | 11-28 |
| `112-voxel_three_routes_2026-11-28.md` | **体素化三条路线实测**（丛雨：降级/挤出/手工）：**只有手工逐格码能产出真正的体素角色**（8786 体素/20 部件/738 面/81 KB，gate PASS，银发红夹紫瞳藏青和服红腰带白足袋全齐）；存量模型降级（5 档全 PASS，3cm 档 89KB，形状保真但无骨无色，走静态道具档）+ 立绘轮廓挤出（**失败**：形状倒错/颜色是描边阴影杂色/空心壳）；**三条硬结论**：体素角色=手工艺活算法替代不了、体素角色和体素化资产是两个物种、体素件形变闸门不适用（1 体素 21-52mm > gate 9mm）；含 palette/逐格 box() 示例/可改点 | 本机实跑（Node 24 + Blender 5.2） | 11-28 |
| `109-voxelize_existing_2026-11-28.md` | **存量网面体素化实测**（把丛雨交付件 `congyu_textured.glb` 真正体素化）：源 49,692 面 / 4.3 MB / 1 图 → 5 档体素全 gate PASS，**3 cm 档 2,218 面 / 89 KB / 0 图**（面数 1/22、体积 1/48），2 cm 档 5,208 面 / 203 KB 进 mobile 档；两个硬前提（网格必须先封口：1,237 个开放洞，`fill_holes` 30 轮零效果，**Voxel Remesh 是唯一可行的封口器**；颜色必须靠投影重取，本文未做）+ 四个坑（`fill_holes` 对开放边界无效 / remesh voxel_size 取目标一半 / 导出前必须清场否则混入原身骨架 / glTF 导入器自带 Icosphere）；与 `108` skill 路线定位对比（skill 从零建有骨有表情但形状是母版，本文保形状真但无骨无色） | 本机实跑（Blender 5.2） | 11-28 |
| `105-defect_viewer_2026-11-28.md` | **缺陷定位工具**（defect_export.py + defect_viewer/）：探针读数 → 超线边/接缝点坐标导出（快照网格免 GLB 解析）→ three 单页叠加渲染（色带=mm/gate、顶点热力、X光、拾取 tooltip 带两端主导骨）；丛雨实测：最坏 torso_twist 242mm 集中在领圈刚性环带、拾取直指 DEF-spine.005；三坑：贴面线输深度（X光是答案）、Z-up→Y-up 转换、顶点序错位免疫；11-29 加 UV+贴图面板（uvs/textures 内嵌，岛密度一眼读） | 本机实跑 | 11-28 |
| `105-defect_viewer_2026-11-29.md` | **控制台三教程对照质疑**（010/011/014 子代理审计）：功能分区成立=「闸门后质检」视角，生成侧步骤不进控制台；采纳三共识项（UV 面板「连通块≠UV岛」注释、后端 tex_dims/2^n 贴图分辨率检查、口径速查页桥接三教程）；事故教训：内联 module 括号未闭合=整页假死无报错，`node --input-type=module --check` + 括号深度扫描器是排查手法，「页面停在加载中」先怀疑语法错误；**附：预览器定位与局限性分析**（=探针读数空间索引非模型预览器；三层局限排序：动作帧级定位缺>变形态可视化缺>贴图不上3D）+ 实现层两洞修复（退化UV过滤叉积写错从未生效、img.src 二次赋值，同日终验通过：`贴图4096×4096（2的幂✓）`+画布采样为贴图像素）；**同日再收「变形态可视化」缺口**：`defect_export.py --posed-poses N` 导出最坏前N姿态形变位置快照 + viewer「变形形态」线框层跟随选中姿态（叠加线位置源 linePosArr 同步），不读Blender源码/不引GLB加载器（`evaluate_positions` 早已算出形变坐标，落盘即用）；朝向担忧核验：rest/posed同源同转换、bbox一致、独立复算189.27mm/1547边≈报告值，非新引入风险 | 本机实跑（浏览器终验读数在文末） | 11-29 |
| `010-huanmao-crawler-modeling-uv.md` | 虚幻茅场 openagi 工具链 **1/5**：「AI 爬虫（广搜上百篇→关键词粗读→选择性精读→深度搜索）」+「自研建模工具（**UV 岛选岛拆件 15–20min→<1min**、贴图吸色、自写挤出轴）」+「视图工坊（结构/UV 岛线框/描边图层 → 喂 nano banana 2 得**像素对齐**）」；含「AI 监督 AI」双 agent 迭代法 | B 站 UP「虚幻茅场」BV1S7sG61E5a 字幕 + 本机 clone 实查（§8：智搜/视图工坊/建模均可用；建模代码在共享层 `js/model-desk.js`，§8.3 记「看入口文件大小判功能」的误判教训） | 11-28 落档，§8.3 二改 |
| `011-huanmao-node-workstation-pipeline.md` | **2/5**：可编程节点工作站（**把 AI 当函数节点**：分类→分支→专用提示词→Tripo 桥→图像压缩→**自动抽卡门禁**）+ 29 分钟全 AI 建模实录（九特征点修原画、**必须 P2 才有四边面才能摘循环边**、三拆、四视图像素对齐、25 分钟一个） | BV1RJsX6iEpu 字幕 7,020 字 | 11-28 |
| `012-huanmao-morph-texturelayer-anim.md` | **3/5**：120 形态键**比例重定向**（绝对偏移→比例偏移，一个头模套所有脸）+ **纹理图层/UV 遮罩**（不拆件得拆件效果）+ 动画四层（**骨骼位置+深度打包 JSON 代替截图**、虚拟骨标记脚尖/武器尖端、基础轨带根运动 + 叠加轨相对旋转增量） | BV1vqyRzrEMs / BV1Fjpy6SEmF / BV142n36AEdm 字幕 | 11-28 |
| `013-huanmao-texcoords-perf.md` | **4/5**：纹理坐标当**可编程 2D 画布**（点/线/Y=KX+B/二次/三角、Repeat vs Extend 的取小数 vs 截断）+ 性能四维（道具 5,000→**1,300** 面、**UV 岛数决定顶点**（合并岛反而更多）、GPU 纹理缓存 128K / 未命中差 100 倍、4K **10,000KB→43KB**、2 的幂 mipmap） | BV1pHtB6SERo / BV1J4tP6EEsA 字幕 | 11-28 |
| `014-huanmao-texture-alignment-ue-deploy.md` | **5/5**：**多级多角度正向投射**（模型正交截图当画布 + 复杂部位放大单独画）+ 一体 vs 拆解双贴图流程（Meshy 软/硬参考、手办图、图集补细节）+ **UE 模块化拆件绑定**（主骨/附加骨/无骨、**拆分在拓扑后 UV 前**、权重用数值编辑不用笔刷、Set Leader Pose） | BV1kXnu6nEXg / BV1rdRTB8EvA / BV1A3t36kEmi / BV1pY9oBvEyt 字幕 | 11-28 |
| `015-vrchat-xiaoke-modeling-tutorial-2026-11-28.md` | **外部教程原文落档**：yuuki64「从角色设定到 VRChat 内模型①」——Tripo 正面图提示词 / Smart Mesh P2.0 25k 四边面 / Blender 头身分离 / FBX 回传设置 / Smart UV + 四视图结构图 / GPT Image 上色 + PS 蒙版对齐 / Tripo 分件贴图 / lilToon + VRChat 去光照。**只存原文不背书判据** | 社区专栏（用户粘贴转录） | 11-28 落档；**不进 `003` 分发表**（无新数值判据）；能搬/存疑判定见 `006` 第六条 |
| `110-brief_and_shots_2026-11-28.md` | **`run.py brief`（资产简报：阶段指针/版本链/known_limits 全文/按阶段该读 docs/.work 盘点/红黄旗，秒级不开 Blender）+ `run.py shots`（标准验收三视图：EEVEE 正交 front/side/back+拼图，观感裁定统一输入，只渲不判）**；渲染三坑：world 白底=光源过曝（定稿 world 0.6+sun 0.6，clip 2.1%）、5.2 合成器 API 变迁且 headless 不稳定（AlphaOver 钉底色方案废弃）、取景只统计 ≥100 顶点网格；副产物发现 congyu_textured.glb 孤儿 Icosphere（引擎三路互证不可见，纯文件卫生） | 本机实跑 | 11-28 |
| `700-lian_triangle_pipeline_review_2026-11-28.md` | **莲「三角面原始模型」三件套观感评审**（单网格 → 103 拆分 → 103 贴图）：拆分几何无损（最大偏差 0.0153 mm）、贴图是生成端直出 PBR（绕开岛数闸门与四条取色死路）、`glb_gate` PASS + 48,273/80,000 过；**拦路虎是拓扑开洞**（零闭合块、6,569 块全开壳、2,653 边界边 / 6,613 环、379 非流形边、134 面绕向与顶点法线矛盾）+ 8 颗纽扣浮空 2.24–10.03 mm + 77/103 件贴图 ≤64²（眼/嘴碎裂）+ **朝向坑：脸朝 +X 不是 −Y，须绕 Z 转 −90°** | 本机实跑（Blender 5.2.3 headless EEVEE/Workbench + 裸 GLB 解析） | 11-28 落档 |
| [701 · 莲 · 三角面 vs 四边面路线：补「UV 重绘」实测](701-lian_route_uv_repaint_experiment_2026-11-28.md) | 两条路线差在第 4 步「UV 重绘→整模图集」；实测图集重打包无损、三方对照、生图受控实验 | 本会话实测（原始 GLB/OBJ 解析 + Blender 无头渲染） | A 选项落地见 `702` |
| `702-lian_atlas_delivery_2026-11-29.md` | **莲图集版落地到交付件**：把 103 张 Tripo 碎图货架打包进 1 张 4096 自烘图集 + 归一化重 UV + 面 material_index 清 0 → **1 材质 1 primitive（draw call 103→1）**；几何/骨架/权重/动画与 v1 `lian_tri_animated` 逐毫相同（probe/anim 对照表），糊点原样（像素预算没变）；Blender 5.2 四坑（`f.loop_indices` / 材质层级 / primitive 拆分 / `export_image_format` 合法值）；候选 `asset_atlas_candidate.json` PASS_WITH_LIMITS，主指针未翻 | 本机实跑（Blender 5.2.3 无头 + `glb_probe --poses`） | 11-29 |
| `111-rigfit_objdiff_docslint_2026-11-28.md` | **`rigfit`（绑前预检：面数/面骨比预测/焊接含 0.1mm 焊接模拟/UV/翻面/材质/GLB 结构+有权重禁焊，逐项判定+动作清单）+ `objdiff`（两版 OBJ 13 项 Δ 表+主轴对调检查）+ `docslint`（docs 互引/README 双向收录/STAGE_DOCS 分发指向）**；首轮 4 发现=2 真 2 假（措辞误报修措辞比修 lint 聪明；信任>覆盖）；**GBK 控制台字符纪律**（✓⚠✗ 会 UnicodeEncodeError，用 √!×过超） | 本机实跑 | 11-28 |

## 按用途读

- **进门这份资产该长什么样 / 现在处于流程哪一步、下一步是什么** → `002-ASSET_STANDARD.md` + `003-PIPELINE.md`（S0–S6 状态机）
- **要进引擎/VRM 复用现成动画还缺什么** → `002-ASSET_STANDARD.md` §十（DEF-* 中间件 → 最终产物五步缺口清单，2026-11-28 定调暂不动手）
- **生成侧：文件怎么被 AI 搓出来的 / 拿回来先做什么** → `004-GEN_SIDE_NOTES.md` + `006-AI_PIPELINE_NOTES.md` + `005-VRM_TUTORIAL_PIPELINE.md`；**生成件处理口径总纲（白模定位/四边面/拆件贴图形态/件→骨绑定分路）** → `119-route_generation_part_policy_2026-11-29.md`（结论全部挂 113–118 实跑证据）
- **想换一条「无 UV、零积分、代码生成」的产线（体素/Q 版）/ 想知道体素件为什么过不了形变闸门** → `108-voxel-chibi-route_2026-11-28.md`（实跑数字 + 7 仓库验活 + 三个坑）；**想给已有资产减面降档 / 存量网面体素化** → `109-voxelize_existing_2026-11-28.md`（5 档全 PASS，3 cm 档 89 KB / 2,218 面，两个硬前提 + 四个坑）；**参考图提示词抄哪份、手办图那套该不该用**（生成网格 vs 投影贴图两条口径）→ `107-genref_prompts_2026-11-28.md`
- **柳下书 VRM 教程逐集细看（论文级长文档，16 篇）/ 面数预算怎么定 / 出 VRM 皮套走哪 10 步** → `vrm-tutorial/00-总纲-面数预算与全流程.md`（入口，含面数预算专章+全流程拓扑+逐集「能搬什么」）；逐集手法速查回 `005-VRM_TUTORIAL_PIPELINE.md`
- **布线选型：四边面 vs 三角面 vs 智能拓扑 / 智能拓扑能不能跳过重拓扑** → `009-topology-wireframe.md`（2026 面数分流表）；**拆件加速：按 UV 岛选块（拆头发 15min→1min）** → `403-tripo-rework-ledger.md` §4（UV 岛并查集算法 + bmesh 复刻，已接进 image-to-3d skill 183 行）；**Tripo 角色值不值得跑 / 返工账** → `403-tripo-rework-ledger.md` §1（实战：Tripo 贴图一坨、SP+ARP 权重还得搓、最后买可商用）
- **要照「虚幻茅场 / openagi」那套跑（爬虫→生成→拆件→贴图→动画→UE）** → `010`–`014`（五篇，全部由 B 站字幕整理，逐句原话 + ASR 勘误都标了）；**UV 岛并查集算法实现**看 `403-tripo-rework-ledger.md` §4，**仓库 docs/ 实测结论**看 `006-AI_PIPELINE_NOTES.md` §五；**这五篇怎么落进流程**（哪个阶段翻哪一节、什么条件下才准用）→ `003-PIPELINE.md`「教程 → 阶段分发表」；**他的视图工坊真跑起来值不值**（本地起页面 + 丛雨 945 岛实测：多视图/深度/遮罩可用、回投 52% 塌）→ `106-view_workshop_trial_2026-11-28.md`
- **看 yuuki64 小克那篇 VRChat 教程到底能抄多少** → `015`（原文完整落档，不背书判据）+ `006` 第六条（能搬三条 / 存疑四条，全挂证据）。**不进 `003` 分发表**：它没有新数值判据；结构图 + PS 蒙版对齐那两条搬进 `405`/`106`，Tripo 分件贴图那步先数 UV 岛再决定。
- **智能网格（quad remesh）OBJ 进门** → `400-honami_obj_health_2026-11-28.md`（另见 `600-luhua_obj_health_2026-11-28.md` 的独立复现）；**单图 PBR 路径进门**（obj_peek 三数全 0 免焊）→ `500-koharu_rigify_delivery_2026-11-28.md` §一
- **立绘重出参考图喂生成端补缺件（手指/发丝/眼窝）** → `502-koharu_refit_aposeless_2026-11-28.md`（提示词两坑 + 新旧顶点对比 + 拓扑变了必须重绑）
- **贴图阶段（S5）走哪条路线** → `404-fangnai_texture_trials_2026-11-28.md`（底色/反投/Tripo 三路实测 + 岛数前提）+ `405-fangnai_texture_figurine_pipeline.md`（手办图输入标准与四视图对齐）+ `104-appearance_bake_2026-11-28.md`（零 UV 底色烘焙）+ `602-luhua_texture_trials_2026-11-28.md`（芦花取色五版对照）
- **判断某个形变超线是绑定问题还是动作问题** → `103` §形变归因（三探针 + 折算标签 + 实测：idle 全安全 / afraid-angry 才崩）；**先查有没有现成做法（指标撞在哪、折算为什么不建议继续投入、临界角怎么用、现成工具能不能替）** → `123-deform_attribution_prior_art_2026-11-29.md`
- **要不要上 autorig / ARP / Rigify** → `100-AUTORIG_TRIALS.md`；绑不动时先看 `200-ch_congyu_refit_trials.md`
- **Rigify metarig 怎么摆不炸（5.2 骨名 / connect chain / 关节反推）** → `500-koharu_rigify_delivery_2026-11-28.md` §二三；**抄模板前量本件轴向（VAST 件每件朝向不同）** → `201-congyu_rigify_redo_2026-11-28.md` §一
- **给 Rigify 骨架打动作键 / 存量 animated.glb 播起来不动** → `102-matsuri_anim_ikfk_2026-11-28.md`（IK_FK=1.0 + GLB 轨道 span 验真）；**动画在引擎里播起来到底真不真（观感验证 + headless 渲帧两坑）** → `402-fangnai_walk_dynamic_2026-11-28.md`
- **heat 全零 / 二级链骨在 GLB 里断成根关节 / neutral_bone** → `601-luhua_rig_2026-11-28.md`（`_rigcheck/rig_fixup.py` 四件套）；**链密度怎么调、参数扫描怎么跑** → 同文档 §方法设计+两轮实测（`sweep_driver.py` 脚手架在资产 `.work/`）
- **heat 部分顶点拿不到权重 / .blend 判 BLOCKED 但 GLB 看着没事** → `201-congyu_rigify_redo_2026-11-28.md` §三（最近骨补权已内联 `.work/rig_congyu_v3.py`；v2 独立脚本 `fix_weights_v2.py` 是错轴版留档）
- **出门前用数字证明没坏** → `001-RIGCHECK.md`（判据、五条检测、`.blend` vs GLB 的坑）+ `_rigcheck/reports/*.json`（读数）
- **不知道该用哪个 `_rigcheck` 工具** → `016-tool_index_2026-11-29.md`（72 个工具五层分流全景表：编排/秒检/探针/渲染/存档）
- **要向人指出「哪里坏了」（超线边/接缝在模型哪个位置、绑了哪根骨）** → `105-defect_viewer_2026-11-28.md`（defect_export 三条命令 + three 叠加页，缺陷审查开 X 光）
- **接手资产先看现状（阶段/版本链/known_limits/该读什么/.work 有什么）** → `python _rigcheck\run.py brief . --asset X`；**观感裁定/交付验收要每次一样的图** → `python _rigcheck\run.py shots --glb x.glb`（用法与渲染坑都见 `110`）
- **拿到一个「生成端直出贴图」的分件三角面件，想知道能不能直接交付/能不能绑** → `700-lian_triangle_pipeline_review_2026-11-28.md`（拆分是否无损、贴图是否绕过岛数闸门、开洞/浮空件怎么判、**朝向必须先量**）；**已绑交付件想消除 103 碎图 draw call（货架打包成单图集、不重画不重采样糊点）** → `702-lian_atlas_delivery_2026-11-29.md`（Blender 5.2 四坑 + 与 v1 逐毫对照）
- **生成件绑骨前预检会不会撞墙（面数/面骨比/焊接/UV/材质）** → `python _rigcheck\run.py rigfit x.obj|x.glb`；**两版生成件改了什么** → `objdiff a.obj b.obj`；**多变体逐件体检数字（件清单/健康/高度带/可疑件）** → `part_peek.py x.obj`（`--compare` 出两版 Δ）；**逐件纯色可视化（件切分/跨件错位一眼看）** → `part_color.py`（Blender 渲）；**docs 引用悬空/忘挂索引** → `docslint .`（判据与误报教训见 `111`，part_peek/color 与 §五登记规范见 `119`）
- **要不要换工具/换格式** → `101-vrmify_contrast_2026-11-27.md`、`006-AI_PIPELINE_NOTES.md` 的待验清单

## 收录规则

- **经验一律进这里**，包括逐资产的验收报告、试验记录、死路复盘；`_rigcheck/reports/` 只放 json/png。
- 每份新文档落档时在本文件「全量清单」加一行（文档 / 是什么 / 来源 / 状态），并在「按用途读」挂一句。
- 一次性结论若能并进 `AGENTS.md` 就别单开文件；但**只要带数字与复现命令，就值得单开**。
- **结论必须挂证据**（2026-11-28 三改）：渲染图/读数路径或源码行号，缺证据的判断标「未校准」。
  起因：`602` 曾写「v7 全部对」，用户渲染目检 + 源码复核（低饱和门放行白斑、classify_v 规则咬合）当场推翻——
  没挂证据的文档结论，下一轮就会变成幻觉源头。
- **文件名编号规范**（2026-11-28 二改：两位数顺序编号在并行会话下必撞号——21 号当场撞了一次，
  改**百位分段**，段内留 90 个空号）：
  - `001–099` 核心手册（冻结区，基本不加：001 闸门 / 002 标准 / 003 状态机 / 004+ 生成侧与盘点）；
  - `100–199` **跨资产通用方法试验**（autorig、AI 摆位、IK-FK 口径…）；
  - `200+` **逐资产试验记录**，每资产一个百位段：丛雨 200、茉子 300、芳乃 400、小春 500、芦花 600，
    新资产从 700 起顺次领段；段内按时间递增。
  - **新文档选号**：先判类别（手册/通用/某资产），取该段现有最大号 +1——只有同一会话连写
    同一资产才会相邻，撞号概率趋近零。日期后缀保留；改名必须全仓改引用（含 `_rigcheck/*.py`）。| `117-lian_tripo_rig_retarget_2026-11-29.md` | **莲 Tripo 三角面件全链实录：103 碎件剥骨重绑+三动作重定向一次跑通（PASS_WITH_LIMITS）**：焊接 0.1mm 把 103 件归并 67 块（71 件是发饰碎片，「100 部件」的成本在蜂窝 UV 不在绑骨）；肘/膝/握拳 5–13mm vs Tripo 自带绑定 knee 160mm；跨件错位 0.0（焊接消缝）；重定向 afraid/agree/angry_01 全中 22 对、最坏 22.6–24.6mm 落 Seed-san 基线；torso 268mm 写 known_limits（家族脊柱极限）。7 个坑：ACTIONS 模式带出无主轨道 / 多动作孤儿要 fake_user / 选骨架禁用 [0] / OBJ 中转丢纹理（GLB 抠 blob 按材质名回接 103/103）/ 空选择静默空跑 / edit_bones 才能删骨 / head 密度 478px/m | 本机实跑（Blender 5.2.3 无头全链） | 11-29 |
| `118-route_c_unicorn_2026-11-29.md` | **独角兽路线C实录**：FBX 52k 底模 + GLB 高模烘焙 → 自家绑骨 → 动作重定向（`116` 舰队普查唯一红项 1.49M tri 超预算 18× 的解法）；spine 单骨 44–64mm、全量最坏 ≤57mm、重定向 angry_01 25.4mm、walk 190mm，**PASS_WITH_LIMITS**；坑：smart_joints 乱帧踝骨读地板/左右踝坐标相同（先验解剖合理性再信） | 本机实跑 | 11-29 |
| `119-route_generation_part_policy_2026-11-29.md` | **生成件处理口径定调（路线总纲）**：白模定位**仅质检样品与重绑源**，UV/贴图只认生成端直出、本地不补（602 死路根源）；四边面不必要——本地 quad remesh 丢 UV 是负资产，判据是「生成端贴图是否可接受」而非默认步骤；三角面照收（GLB 必三角化），拆件双刃剑——代价在贴图形态不在几何，口径「三角面 + 单图集，避免逐件小贴图」；绑定按件-骨域对齐度分路：件=骨域直接指定权重 1.0，跨关节长壳与 Tripo 自由拆件走 heat+吸附（含 `part_bind.py` 工具缺口判定：暂不做）；**§五 多变体登记规范**（Tripo 100 积分换 4 变体全保留全 `part_peek` 登记、区分设计级 vs 拓扑级、局部重绘件登记来源） | 汇总既有实跑（113–118/200/601/603） | 11-29 |
| `120-isomorphic_redo_sop_2026-11-29.md` | **同构模型重做链 SOP**：把各资产 `.work/` 里手抄 N 份的重做链收敛成公共脚本 + 标准作业顺序（5 份 `anim_*_tripo.py` 只差 6 行常量、stageB 三抄、weld_clean 多抄），显式标出「必须人看 30 秒」的分叉点，其余全自动；下一个同构件（蕾娜/静羽/樱花云）进门照此走不再抄 | 本机收敛实跑 | 11-29 |
| `121-unicorn_ijn_tripo_redo_2026-11-29.md` | **战舰少女-独角兽 Tripo 重做线**：`战舰少女-独角兽-动作.zip` 名字写「动作」，里面的 FBX 却是 45,824 tri 底模 + 自带 UV + 4K 贴图 + 41 骨 angry_01 的全套（`.fbm/` 藏贴图 jpg）——素材盘点只看文件名是预检三行的盲区；当日全链跑通 PASS_WITH_LIMITS，与 `118` 碧蓝路线C 同构少一步烘焙 | 本机实跑 | 11-29 |
| `122-shared_pipeline_tools_2026-11-29.md` | **Tripo 重做线共享管线工具收拢账**：散落 `.work` 的 stageB/finale/heat 排障 copy-paste 账 → 收进 `_rigcheck/`（`tripo_stageb.py` 拆岛逐岛 heat+join 断言、`tripo_finale.py` 重定向+贴图回接+清场+先存 blend 再导 GLB，战舰少女复跑逐毫一致）；三条纪律教训（动手前先 ls _rigcheck、第三份 copy 出现即收拢、共享断言是资产） | 本机实跑 | 11-29 |
| `900-pipeline_overview_2026-11-29.md` | **全树总览（活文档）**：整条流水线（S0–S6 状态机 + 同构件快车道两层）、端到端输入/输出、**什么定死了/什么故意留口**（含全树 4 条待拍板）、12 资产现状表（机读 status.json 为底）；重大变化时顺手更新 | 机读+手写快照 | 11-29 |
| `123-deform_attribution_prior_art_2026-11-29.md` | **形变归因方法的先例普查（是否重复造轮子）**：三条先例线（Rest-Post Deformation Error θ=30° 单骨定角 / SkinTokens R_mo 边长比 / DeePSD Edge Length mm）证明「单骨旋转+边长畸变」是成熟方法族；「按动作幅度折算」查无同名工作且我们有真值通道（anim_probe 逐帧）故**降级为无动作时的外推**；折算副产品**每骨临界角 θ_crit** 与教材 60° 经验律 + Weber bone links（中继骨链）对口，建议改输出三列并指修法；现成工具盘点（Deform Doctor 多姿势扫 / Auto Weight Pro ROM / UE 官方 ROM Tool 均**纯目视不出数**）→ 真正没现成件的是「headless 出数 + 身高归一 gate + 写 asset.json」 | 网络检索（arXiv/ACM/教材/插件发布页） | 11-29 |

