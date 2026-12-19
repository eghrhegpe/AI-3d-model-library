# UV 盲区、立骨/脚本统一与权重 zone 合卷（2026-12-09～11）
> 主张：12-09～11 五卷合一：白模对 UV 盲、眼睛清晰度主因是绘制、薄片判据 <0.1mm；biped 立骨与 PMX 参照边界；脚本收敛 B0 快照；裙摆链弯 13/15 不可分件；zone v3.1 校服 arm 60° 231.9→64.8mm。
> 类型：实测
> 前提：736/1058/1197、1200–1202、1081–1083 原篇与 15 个交付 GLB、校服/刀服重测；原件在 `_archive/` 保号。
> 证据：五节总览表；`test_sheet_thickness` 7 项、`pmx_fit` 11 个 PMX、`part/part_scan.py` 扫描 15 GLB、`core/part_vote.py` 22 项测试。
> 边界：13 条抽入脚本仅 AST 过；易混分类为启发式；链弯 45° 只测 6 轮；zone 跨件仅两套、肩缝 64.8mm 属拓扑/过渡骨问题。
> 服役：证据
> 状态：2026-12-09～11 落地；2026-12-17 五卷合一。

## 一、白模盲区、眼睛像素预算与薄片判据（736、1058、1197）
### 一、三件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 736 | 眼睛像素预算 + 发/脸分组 | 归因顺序：先查眼睛→再查串色→最后谈像素。茉子：A 版 2048 绿色虹膜 893px/4 块/最大 26×17，交付 4K 3,957px/9 块（图集里画了多张脸）/最大 58×33；4K 仍紧贴「画不出高光」下限；8K 只线性 ×2 仍不够；×9–25 只是「够画细节」量级非承诺。反例独角兽同为 4K 单图集、UV 更乱（771 块 vs 404）、texel density 更低（22,813 vs 44,874 px/m），但虹膜 54×57/51×51、像素只多 ~1.5×，却有渐变+高光+锐利睫毛 → 糊的主因是绘制质量，像素是下限非充分条件。路线：B 发/脸分组成件（脸面积份额 0.85%→19.6% ×23，顺带物理断串色通道，uv_overlap≈1.0、本地 padding 只改善 0.35%；代价：发壳横跨整头难切净、UV 替换式写回未验证、多 draw call）；A 自展 UV（脸×3.5，重排作废旧贴图）；C 8K/16K 兜底。已判死：拆头（脸份额仅 1.7%→3.6%）、重出整件（抽卡）。表情准入：要真开合眼须独立眼部 UV 岛（`run.py eyeprobe`），事后无解 |
| 1058 | 薄片判据改 PCA 厚度 | 旧 `sheet_comps` 数「壳签名体积≈0」取决于原点（平面抬 0.5m 就变实心；绕向抵消也凑 0），伤于平移/朝向。新：焊后壳顶点协方差最小特征值 λmin，\(t=\sqrt{12\lambda_{\min}}\)，阈值 `SHEET_THICK_EPS=1e-4`（0.1mm），与原点/朝向/绕向无关；实现 `mesh_topology.thin_m()`，同循环累加一/二阶矩。`tests/test_sheet_thickness.py` 先快照旧口径错（平移/倾斜漏报），再翻正向断言；8 格合成件（平面/平移/倾斜带洞→薄片；实心 1m/2cm/开盒/弧面开片→非薄片）。真读数：14 份 GLB 旧 15→新 8：congyu_school_v4 2→0、朝武芳乃-居家服 5→0、luhua 3→0 等 13 处旧误报；真薄片两件旧漏报：`bind_koharu_obj8k_split` 1→5、`lian_tri_atlas_animated` 1→3。`part_peek` 逐件 `sheet` 换口径（新增 `thickness_m`，旧值留 `sheet_vol0`），`TOOL_REV` 1→2，存量 `parts.json` 标过期；后续 `obj_diff` 加 `metric_rev` 防跨版横比（见 1064 等判词卷） |
| 1197 | 白模与 UV 的关系 | 12 件交付件 join（白模正面读数 × GLB UV 读数）：面数全在 47k–60k 同档，UV 岛数 155–6549、块/千面差 45×。Spearman：剪影连通块 vs UV 岛数 ρ=-0.08（p=0.795）；洞数 +0.10；细节能量 +0.66（p=0.018，唯一过阈）；镜像 IoU vs 块数 -0.30；连通块 vs UV 面积和 +0.15。结论：①白模不读 UV、对 UV 盲，「白模干净」不代表 UV 拆得好；②细节↔块数耦合是碎发/小件共享上游，估块数会差一个数量级（细节 8.04→155 块 vs 9.56→6549 块）；③UV 真问题是层叠（`uv_area_sum` 16.0–36.5 全≫1），面积预算必须按层算，把 30 当总面积会错 30 倍。口径：UV 一律跑 `glb_uv_peek --json`；块数 >200 只否「采样型取色」不否交付；白模只回答剪影层（形体/取景/破洞），与 UV 判词并列不互替 |

### 二、验证与遗留

- 验证：`test_sheet_thickness` 7、`test_criterion_probe` 13、`test_regression` 330；8 格合成件 + 14 份真 GLB 全量对照；`scipy.stats.spearmanr` n=12（仅一对过 p<0.05，结论以方向为主）。
- 遗留：薄片顶点展布不等于真实厚度、未按面积加权、阈值 0.1mm 与焊量化同量级（调焊半径须复核）；`part_peek` 旧缓存需刷新；白模表只含 12 件有白模帧的交付件（`bind_koharu_split`、`koharu_tripo_refit` 无帧不在表内）；`uv_area_sum` 含重叠不扣层，真实层数需分色图人工判；B 路线三步（发/脸干净分离、KDTree 写回、合并图集）均未在本项目跑过；虹膜掩膜只测绿/蓝眼，数值当量级用；`1069` 术语表（壳=顶点连通、UV 岛=loop 邻接、round4 焊、质心 1 位 cm、稳定键）仍是现役口径单源。

### 三、原件索引（`_archive/`，保号留档）

- [736-eye_pixel_budget_hair_face_split_2026-12-02.md](_archive/736-eye_pixel_budget_hair_face_split_2026-12-02.md)
- [1058-薄片判据改成厚度_2026-12-06.md](_archive/1058-薄片判据改成厚度_2026-12-06.md)
- [1197-white_model_vs_uv_relationship_2026-12-09.md](_archive/1197-white_model_vs_uv_relationship_2026-12-09.md)

## 二、未绑定网格立骨与 PMX 参照骨架（1200–1202）
### 一、三件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1200 | 未绑定网格抓取与基线骨架 | `tools/asset/source_scan.py` 扫 `rigcheck-assets/ .work/ upstream/` 232 个源（obj 132/fbx 67/glb 33），解析 232/0 失败；flag：OPEN_SHELL 121、NO_UV 91、NO_SKIN 31、NO_MTL 16；`rig/rig_stub.py` 从网格量关节（颈=0.72–0.90H 最窄层、裆=两腿分开最上稳定层、膝=0.22–0.34H 最鼓层、臂=横向分箱），`DEF-*` 骨名可接 `vrm_inject/chain_bones/bind_gate`；芳乃 19 骨实测 H 992.2、裆 509.9、颈 803.1、膝 252.0、踝 78.3 |
| 1200 | 五个坑与形变读数 | ①飞点（4 个 ±1000 角点使 H=2000）→ z 0.2–99.8% 分位后 992mm；②轴序/T-pose（手臂沿 Y 张、人朝 ±X）→ 0.66–0.82H 带找左右轴，宽>0.45H 记 ARMS_OUT 改用横向分箱；③开壳上 bone heat 只回 warning、19 组 0 权重点→按实际 weighed 顶点判空骨，覆盖<50% 记 BONE_HEAT_FAILED 退回距离权重（139,800 赋值/34,950 顶点）；④裙摆吸走膝/裆（膝从 0.25H 跳到 0.45H）→ 按本层比例 + 连续 2/3 层稳定 + 膝带 0.22–0.34H + 两侧差>0.04H 镜像；⑤骨局部 Y 沿骨长（转 Y 45° 只 60.9mm，X 45° 331.1mm）→ 读形变必须报轴；p50 恒 0，看 `位移>4mm 占比` 与 max（thigh.L X 45° max 331.1mm/33.4%、upper_arm.L Z 60° 193.4mm/9.0%）；库内全 ACG 无医学件，chain 只是通用兜底 |
| 1201 | PMX 跨角色契合度 | 库内 11 个 PMX 无千恋万花原版；参照质量：芭芭拉 273 骨/单骨 25.7%（有平滑）/T-pose，凌波 410 骨/单骨 88.3% 硬权重/A-pose；`pmx_fit` 口径 FIT≤2%H/NEAR 2–5%H/OFF>5%H，身高归一+躯干带中位对齐+朝向四档择优；6 件合计芭芭拉 mean 2.08%H（FIT 84-114）优于凌波 4.31%H（39-114）；分骨：中轴+腿+肩 0.3–2.4%H 可当模板（颈 0.59/头 0.60/胫 0.75/足 0.90），手臂越末端越差（前臂 3、手 7.5–9%H，臂展比导致）；凌波小腿足 5.3–5.7%H 是系统性偏差；口径：PMX 的 Y 才是上、对齐不用 bbox 中心（刀/长发带偏，2.75→2.08%H）、`inside` 只参考、跨生成器只比 `%H`、必须报 yaw（六件 0/90/180/270 都出现） |
| 1202 | 丛雨两副原版 PMX | 结构：芭芭拉 273 骨/单骨 25.7%/BDEF4 15,299/表情 70；RiceTan90 552 骨/24.4%/16,372/**292 表情**；月鸢 534 骨/36.8%/2,629/22 表情（三者无 SDEF/QDEF）；契合：月鸢校服 v4 **0.72%H/19-19**、最坏 2.86/1.71/2.91%H；Rice 校服 v1 手 5.24%H；主因是 bind pose 同姿（月鸢 T-pose 对齐 tripo；Rice A-pose 30–40° 手臂必偏）；结论：骨位参照用月鸢（T-pose，肘膝先 `blend_band` 再 `weight_prune4`），权重分布参照用 Rice（≈芭芭拉但 A-pose）；下一步 `pmx_fit --emit-joints` 喂 `rig_stub` |

### 二、验证与遗留

- 复现：`tools/asset/source_scan.py`；`rig/rig_stub.py --preset auto|biped|chain --weight none|auto|nearest`；`pmx/pmx_peek.py --tex --json`；`pmx/pmx_fit.py <ref.pmx> <target.obj> --json`。
- 遗留：biped 19 骨为直链、无 twist、标 `stub: true` 不宣称 humanoid 合规；器官正确骨轴需资产自定义（库内无医学件）；PMX 手臂段跨角色 7–12%H 偏大，建议躯干+腿取 PMX、手臂用 `rig_stub` 列追踪；两副丛雨 PMX 无 SDEF/QDEF；「与原版对齐」需原版 PMX 或设定三视图量测，库内没有。

### 三、原件索引（`_archive/`，保号留档）

- [1200-未绑定网格抓取与基线骨架.md](_archive/1200-未绑定网格抓取与基线骨架.md)
- [1201-PMX参照骨架契合度.md](_archive/1201-PMX参照骨架契合度.md)
- [1202-丛雨双风格PMX参照.md](_archive/1202-丛雨双风格PMX参照.md)

## 三、脚本大统一与绑定区抽入（2026-12-10）
### 一、脚本大统一（1048→1129 现状）

| 维度 | 读数 |
|---|---|
| 规模 | 1129 脚本 / 209,962 行；需 bpy 450 / 纯 python 643 |
| 入口 | 有 main 533、`sys.argv.index("--")` 281、argparse 224，≥8 种；`run.py` 92 个命令只覆盖 31 个文件名 → **入口覆盖率 9%** |
| 重复 | 函数级真副本 10 组（41 组旧口径）；涉及 20 文件 / 3,898 行（2%）；`evald` 曾 9 份、`seg_dist` 曾 12 份 |
| 台账 | `TOOLS` 登记 189 / 盘上 1093 → **904 未登记（83%）**，悬空 0 |
| 判决词 | FAIL 273 / PASS 211 / OK 151 / SKIP 98 / VERDICT 24 / RESULT 7，6 种方言 |

病灶 P1 入口碎片 → P2 核心函数副本 → P3 同域平行脚本（`skirt_` 26、`uv_` 25、`weight_` 23）→ P4 台账失联 → P5 判决方言。

目标结构：`core/ probe/ gate/ pipeline/ + run.py`；所有脚本统一契约 `RESULT {"verdict": "...", "metrics": {...}, "inputs": [...]}`，退出码 `0 PASS / 1 FAIL / 2 UNMEASURABLE / 3 RIG_UNUSABLE`，六档 VERDICT 在 `gate/verdict.py` 一处定义。

批次：B0 快照已完成（默认锁主链 41 文件/277 函数 + 1970 标量；`--all` 才锁全仓）；B1 核心合并（`evald` 13→1、`seg_dist` 2+9→1、`sole_of` 3→1、`skirt_pairs` 2→1）；B2 域内收敛（`skirt_` 26→3、`uv_` 25→4、`weight_` 23→5、`hand_` 16→3，删文件不删 alias）；B3 `TOOLS` 自动生成；B4 判决统一。不做：并单件手术、动 parts 几何、砍 92 子命令、追行数 KPI（测试脚手架另起一轮）。

风险：并发写入会被 `git add -A` 卷走；alias 双入口期须标 deprecated；快照只锁数值型关键件。待拍板：范围只做 `_rigcheck` 内部还是并入用户侧 `tools/rig/unify.py`；四层目录 vs 扁平前缀；alias 保留 90 天还是立即断。

### 二、绑定区抽入清单

- 从 300+ 条石山一次性脚本中抽 **22 条**：13 条文件头带来源（`probe_glb`、`measure_joints`、`measure_arm`、`side_audit`、`isl_report`、`edge_weights`、`anim_probe_nonla`、`shell_render_blender`、`tex_render_blender`、`export_obj_solid`、`fix_obj_yup`、`decimate_mobile`、`bone_liveness`）+ 9 条我方工具（`detach_hand`、`handskirt`、`leg_halo`、`peak_band`、`pose_pair_delta`、`topo_gate`、`topo_probe`、`vis_strain`、`xside_legs`），全部登记 `TOOLS`。
- 删除 `gauge_overlay.py`（被 `body/body_sheet.py` 完全取代）；不收单件手术（结论已进 docs）与已收敛脚本。
- 冒烟诚实口径：13 条只过 `ast.parse` + `probe_glb` 空跑，其余需具体 blend/glb；第一次真用跑不通当场修。

### 三、原件索引（`_archive/`，保号留档）

- [2026-12-10-脚本大统一方案.md](_archive/2026-12-10-脚本大统一方案.md)
- [2026-12-10-绑定区抽入清单.md](_archive/2026-12-10-绑定区抽入清单.md)
- [2026-12-10-脚本大统一方案-批次附卷.md](_archive/2026-12-10-脚本大统一方案-批次附卷.md)（保留原附卷，不收卷内）

## 四、裙摆骨链、易混部位与链弯重测（2026-12-09～10）
### 一、三条主线

| 主题 | 关键结论 / 读数 |
|---|---|
| 裙摆骨链教程对标 | 教程路线 = 8 向 45° 扇形骨 ×4 段、挂髋、无碰撞；本项目 `175` = 8×2 段 + 角度扇区线性插值 + z 分层 smoothstep。骨架拓扑与取舍同构，差异在段数（4 vs 2）与权重（heat 自动权重 vs 扇区插值；173 实测 heat 长壳 27.1% 顶点离主导骨 >8cm）。教程未讲的四件事：权重和、45° 撕边、抬腿 >60° 碰穿、GLB 导出骨筛选（350→366）。猫耳篇补全 Damped Track：影响系数 0.3–0.5、链式追踪、根部挂髋骨。可搬的是阻尼追踪链与「auto 权重作起点再剥离」；不可搬的是随手转一根骨当验收 |
| 易混 / 易干扰部位统一摸排 | 七类：裙装、长发、袖/腋/肩、肩带、飘带/蝴蝶结、内外叠穿、面部附件。15 个交付 GLB 中 **13 个整件（2 mesh）不可隔离**，仅 koharu 甜品店服 63 件与 obj8k_split 59 件可分件。茉子三套 `max_influences=1`（硬切，peak 269.38mm 全库最高）；跨类权重最高 koharu 私服 0.40、丛雨私服 0.35、芳乃制服 0.32、甜品店服 0.29；`hair_tail_R` 0.42（head 仅 9%）、`skirt` 0.65；薄片 3/9 件，后者 7 件是睫毛/眼睑。P0 统一 `--chain-mute 1` 重测；P1 拆裙/发/袖/附件并标 `NOT_ISOLATABLE`；P2 单影响升 ≥4；P3 裙骨梯级/发尾分段/带子统一权重；P4 层叠分离与睫毛刚性绑 head |
| 链弯台账 v2 | 旧流程把 15° 姿势当 45° 基线且 glTF 残留首帧 pose，45° 系统性少算 15°：茉子制服红 688→792（max 94.8→146.6mm）、莲常服 129→131（116.2→172.4mm）、obj8k 1290→1722（121.9→176.8mm）。v2 改一档一进程 + 零姿势基线（只清旋转、保留骨位偏移），15 件重测：4 个结构待修，11 件 15° 全过；最接近红线的是 `koharu_tripo` 私服 45° 红 876（60.5mm）。6 轮扩散可把 15° 清零（obj8k 需 8 轮），但 45° 仍余 397/112/656 条红线，只削尖峰不抹「整块壳绕腰刚转」；分件必须逐件扩散，旧曲线 599→0 不可复现 |

### 二、边界与未做

- 教程仅作演示参考，不入管线输入；`docs/175` 静态权重未做二级摆动，若要飘动需另开实测加 Damped Track 链。
- 易混部位只看静态 GLB 与账上读数，没扫动画帧；3 个同角色不同交付按角色汇总，不按文件数。
- 链弯 45° 未扫 8 轮；分件逐件扩散会软化发片/袖口，形貌只做过 15° 目检。
- 复现：`_rigcheck/part/part_scan.py --list <glbs> --out <json>`；`blender -b -P _rigcheck/tools/viewer/shots_compare.py -- --glb <glb> --pose "DEF-spine.001:X:5;DEF-spine.002:X:5;DEF-spine.003:X:5" --mode world --baseline zero --gate 8.92 --no-shot --de-stiff 6`。
- 引用：`docs/175`、`docs/173`、`docs/1003`；`.agents/skills/rig-binding/references/u2-bind-core.md` 已指向本卷。

### 三、原件索引（`_archive/`，保号留档）

- [2026-12-09-skirt_chain_tutorial_alignment.md](_archive/2026-12-09-skirt_chain_tutorial_alignment.md)
- [2026-12-09-易混部位统一摸排.md](_archive/2026-12-09-易混部位统一摸排.md)
- [2026-12-10-chain-bend-v2.md](_archive/2026-12-10-chain-bend-v2.md)

## 五、权重 zone 算法四代与投票单源（1081–1083）
### 一、三件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1081 | 权重算法四代对照 | 占比与 max 判据结论相反（hard 占比最低但 max 231.9/182.9；nearest max 好看是权重被躯干稀释的软失败）。五姿态（thigh.L 30°/upper_arm.L 60°/head 30°/foot.L 25°/hand.R 40°，伸长线 9mm/1m）：hard → v1 硬掩码（arm 164.1）→ v2 软掩码（thigh 70.4→38.4、arm/hand 不动）→ v3 壳级否决（143 壳被否决，arm 164.1→135.6、hand 88.3→80.4）→ v3.1 接缝 Laplacian（6,951 点/17.1%：arm 135.6→64.8、hand 80.4→44.9、head 48.9→25.4、thigh 33.4→24.8）。v3.1 对比 hard：arm 231.9→64.8、hand 182.9→44.9，>线占比 0.38%/0.12% 与 hard 0.35%/0.11% 基本持平；位移读数逐位同 hard（骨位未动）、covered 40,569/40,569、组赋值 82,907（+3.4%）。参数全为结构派生（side_band 0.06H、seam_band 0.04H、power 4、topk 2、壳否决 ≥50 点且 ≥60% 同链） |
| 1082 | 最差边判词 + 投票单源 + 刀服复跑 | 补最差边两端 top-2 权重后三处残留改性质：thigh 最差边两端主导都是右腿、实际是左腿 0.40 次权重；arm 肩缝躯干侧 `chest .41+spine .41` ⟷ 臂侧 `upper_arm.L .48+forearm.L .26`；hand.R 落在裙侧 `thigh.R .54`。刀服 v4（39,831v/1,837 壳，16/19 FIT）：thigh 51.8、arm 118.6、head 22.2、hand 42.9mm（校服 1.8–2.1×）；壳投票机制一致（校服 143 壳/锁 21,219 顶点，刀服 146 壳/锁 23,101）但 `min_frac=0.60` 在「宽袖+衣身同壳」失效。抽 `core/part_vote.py` 单源（`chain_of_bone` 认 `DEF-` 与裸名）；重构前后校服 assigns 82,907、seam 6,951、五姿态读数逐位一致。清掉并行提交写回的两份 `weight_zone` 后定义撞车 |
| 1083 | 三候选实测 + 应变比口径 | ①带投票（同链连通区各自锁定）更差：校服 arm 64.8→105.6、刀服 118.6→176.7（链标签错处加硬边界）；②关平滑更差：135.6/216.4，平滑承担约一半改善量，且「对半次权重」是平滑的代价；③dominance（≥0.60 或 ≥0.50 且领先次名 1.5×）多锁 1 壳，刀服 118.6→115.1（−3.5mm），保留但非解法。口径改「应变比」：最差边同时报 `stretch_mm/rest_gap_mm/strain_x`，校服 arm 64.8/25.7=2.5×、刀服 115.1/6.2=18.5×（mm 只差 1.8×）；thigh 1.5× vs 7.1×、hand 3.4× vs 4.8× → 跨件比用应变比，mm 只用于同件跨版本。现役 v3.1 不变 |

### 二、主线与边界

- 判词两列同取：占比与 max 必须一起看；最差边要报两端 top-2 权重（次权重 0.26–0.40 才是撕开的那个）。
- 整件归属由连通壳投票决定，不由逐顶点距离；但「一件衣裳=一个壳」时整壳投票失效，需局部连通带或禁止跨链骨共现（未做）。
- 肩缝 64.8mm 是平滑与硬边的内在矛盾：平滑制造 0.36–0.49 次权重，关平滑回到硬边；出口只在网格层（肩缝该不该焊）或布料层（肩部过渡骨）。
- 遗留：`min_pts=50`/`min_frac=0.60` 只两件样本、未敏感性扫描；次权重跨链未禁止（topk=2 结构性缺口）；`pose_metrics` 仍未固化最差边两端坐标；1,947 壳内翻面/重复面未统计；异角色（凌波等）未覆盖；刀服 hand.L 仅 7 顶点无统计意义；`core/weight.py` 仍只有 `read_weights`。

### 三、原件索引（`_archive/`，保号留档）

- [1081-权重算法四代对照.md](_archive/1081-权重算法四代对照.md)
- [1082-最差边判词与跨件投票单源.md](_archive/1082-最差边判词与跨件投票单源.md)
- [1083-三个候选的实测与应变比口径.md](_archive/1083-三个候选的实测与应变比口径.md)

## 原件索引（`_archive/`，保号留档）
- [`2026-12-09-white_model_uv_blindness_and_thin_sheet.md`](_archive/2026-12-09-white_model_uv_blindness_and_thin_sheet.md)
- [`2026-12-10-reference_skeleton_and_pmx.md`](_archive/2026-12-10-reference_skeleton_and_pmx.md)
- [`2026-12-10-script_unification_and_binding_intake.md`](_archive/2026-12-10-script_unification_and_binding_intake.md)
- [`2026-12-10-skirt_and_region_deform.md`](_archive/2026-12-10-skirt_and_region_deform.md)
- [`2026-12-11-weight_zone_algorithm_v3.md`](_archive/2026-12-11-weight_zone_algorithm_v3.md)
