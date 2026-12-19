# 未结清台账、拓扑安全/GSD 区域与门禁性能合卷（2026-12-12～15）
> 主张：12-12～15 四卷合一：现役待办 6 条全部结清；蝶形删除几何收益近零、`MIN_WARP` 折叠 309→246；GSD 七态状态机 confirmed 始终为 0；CI 全量 673 条，`table --write` 213→107.7s、pre-commit 41–49→12.8s。
> 类型：实测
> 前提：四卷原文与对应工具实测；844–850、902–916 等原件在 `_archive/` 保号。
> 证据：四节内容；`actiongate` 3,395→3,346 可删、折叠 309→246、视觉差分 0.225%；pre-commit 12.8s。
> 边界：`actiongate`/`minwarp_glb` 未接生成链；GSD 所有候选与 Override 均 pending；pre-commit 剩余三项提速未获批、`shared_check` 只覆盖绑定核心 20 项。
> 服役：证据
> 状态：2026-12-12～15 落地；2026-12-17 四卷合一。

## 一、未结清项台账（12-12，6 条已全部结清）
### 怎么重扫

```bash
python3 - <<'PY'
import re, pathlib
for p in pathlib.Path("docs").glob("*.md"):
    if p.name == "README.md": continue
    h = {}
    for ln in p.read_text(encoding="utf-8", errors="ignore").splitlines()[:20]:
        m = re.match(r"^>\s*(服役|状态)\s*[：:]\s*(.*)$", ln)
        if m: h[m.group(1)] = m.group(2)
    if h.get("服役") != "现役": continue
    if re.search(r"待拍板|待补|待做|待定", h.get("状态", "")):
        print(p.name, "|", h["状态"][:80])
PY
```

### 清单

| 文档 | 待什么 | 类型 | 不做的后果 |
|---|---|---|---|
| ~~`1046-首屏判定出口体检`~~ | ~~收法~~ | ✅ 12-12 结清 | 选 A：`STAGE_UNKNOWN` 已实现并实测（4 件） |
| ~~`1047-Δ表对照类型`~~ | ~~`worse` 口径~~ | ✅ 12-12 结清 | 选 B+C：`diff_json` 默认 `worse=None` 只给 `dir` 箭头；`judge_direction=True` 仅标定台用；新增 `changed_keys`；tests 21 项 |
| ~~`1048-判据方向标定`~~ | ~~`sheet_comps` 判据~~ | ✅ 12-12 结清 | `thin_m`（PCA 最小主轴）早已替换原点体积口径，docs/1058；补注释 + 平移不变性测试（13 项） |
| ~~`802-archive_candidates_audit`~~ | ~~台账补录~~ | ✅ 12-12 结清 | `add_island_bones` 入台账，001 PMX 段加停用注记 |
| ~~`808-texture_source`~~ | ~~`texlink`~~ | ✅ 12-12 结清 | `run.py texlink` 早已实现（选包+--apply+glb 回退）；是状态字段没跟上，不是待做 |
| ~~`818-skill_vs_code_gap`~~ | ~~接线~~ | ✅ 12-12 结清 | 落差 2/3 接进 `glb_gate`（split FAIL 拦交付、无 skin 标素材件），tests 7 项锁住 |

### 判读规则

- 这 6 条**不是**文档过时，是文档自己声明的未结清项；它们仍是「现役」，因为有已落地的部分。
- 结清一条就在对应文档的状态行把「待…」改成落地结论，本文表里划掉并在「状态」记日期。
- 本文只做汇总，不替任何一条做决定；每条的判据都在原文档里。

## 二、四边面蝶形、拓扑安全守卫与 MIN_WARP（844–850）
### 一、七件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 844 | 蝶形现状与缺口 | 134 件 Tripo 源件（122 Tripo/11 混元）、3982 蝶形：针（宽<3mm）3660、条 288、折 34；不是洞，全是多出一片。判据被视觉验证打回 5 次，最终宽度=PCA 次轴投影跨度、折片用两侧射线判层；三类对非蝶形对照（4080 面中位 4.5°、≥90° 占 0.22%）中位折叠角 104.9–149.6°、≥90% 占 98.6–100%，差 449 倍；等价于「自身对折≥90°」；34 折片里 26 夹在两层间可删、3 内层倾向可删、5 需人看；29 个可删版复跑蝶形 840→811（正好 −29）。删面不免费：针 51.5%/条 69.8% 在边界上，删 29 面边界边 +49（仅 4/22 件增量为 0）
| 845 | 拓扑安全守卫 `actiongate` | 检出与许可分层：`quadq` 只分类建议、`actiongate` 只吃动作字符串。三态白名单 `SAFE_ACTIONS`/`GUARDED_ACTIONS`/未登记拒绝；规则：水密拒删、非水密放行进事务、空快照拒；「删面会加剧非流形边」被推翻（删面只会让边计数 −1，单调不增）。壳数判据被推翻（49 个被拒面 48 个最大壳一面没少，precision 1/49），改 `drop=before.max_shell_faces−after.max_shell_faces` 拒当 `drop>=2 且 drop>1%` → 0 拒；事务+二分：整批删除仅 25/102 件过 → 3395 入队可删 3346（98.6%）、拒 49、未验证 0。三层许可 + 一次性票据（`topology_only`/`full` 指纹不混用、规则版本变则票据作废）；56 条负控断言。四审：删除拓扑安全但几何近乎无效（最大簇 5 面、83% 孤立，46.3% 四边全变边界=整块挖洞，全库 80.1cm²），且未实现「重建」，`action` 应改名；邻面互相夹角中位仍 86–100°，蝶形是症状不是病因 |
| 846 | 蝶形尺度校准 | 修口径 bug（`arccos` 前取 abs 把 150° 压成 30°、钳位 90°）。全库 223 万四边面：面积 <1mm² 面 max≥90° 占 8.68%，1–10mm² 0.62%、10–100mm² 0.11%、>1000mm² 0.24%；3982 报警面积中位 0.89mm²、88.4%<10mm²、51.8%<1mm²（OBJ 量化步长 0.00049m，一半报警面比它还小）。三分类：健康 99.69%、三角化可修 0.27%、真对折 0.04%（997 个恰好 90° 是共线伪影）；3982 报警里真对折 0。Blender BEAUTY 在 56 个报警面上 44/56 选更差对角线。落地：`scale_gate` 4mm² 门槛（3982→qualified 831=针516/条281/折34；micro 3151 里 3144 是针）；`MIN_WARP` 可消除 8204、剩 5397 `UNRESOLVED_WARP`；视觉差分统一平滑后 ≥32px 占 0.225%（丢法线曾假报 0.99%） |
| 847 | qualified 区域聚类与分类 | 75 件（70 独立几何，5 件贴图变体贡献 21% 报警）315 面聚成 302 簇、最大 3 面、290 孤立 → 不存在区域性折叠。分类：绕向反了 79（abs 折叠 <30°、ratio 1.29 与周围一致）、中等折叠 226（ratio 中位 3.28、>2 占 163）、真几何折叠 >90° 为 0、退化 10。部位：高曲率 163 集中腰/胯 84、小腿/膝 51。5397 UNRESOLVED 中 79%<4mm² 但 ≥4mm² 仍有 1151、≥10mm² 657，不是纯噪声。权重/变形两层无法做：生成源未绑定、绑定件另存且面号不对应 |
| 848 | 折叠/平滑探针 | 前两版探针无效（绕最长边旋转落在同一权重带=刚体转动；对照抽样错）。第三版 Taubin（λ=0.5/μ=−0.53、2 环）+ 目标自身 1 环邻面对照（562 面）：12 步面积保留 0.454 vs 0.591（0.77×）、翻转率 10.8% vs 7.7%（1.41×）、折叠角 32.0° vs 21.3° → 程度差异非质变；绕向面 0.646 反而比邻面稳；最脆 8 面全是孤立碎块（边界收缩效应），绝对值不可信只读相对比；结论「315 面不会因曲率而崩」，权重打架仍卡面号映射 |
| 849 | 四边面在绑定侧不存在 | 绑定件与 glb 全三角（51,258/52,978 面，0 四边面），四边面蝶形只存在于生成源中间态。三角化不在 `bind_obj8k.py`，而在第一跳 glb 导出；面号映射做不了——源与绑定件姿态尺度不同（身高 1.000 vs 1.166、臂展 0.308 vs 0.998，最近邻中位 600mm、0.1mm 内 0 匹配）。glb 导出器在 20,998 可判定四边面上 10,125（48.2%）选更差对角线；≥90° 折叠 70 vs min-warp 50、≥60° 264 vs 143、中位 5.6° vs 5.2°。315 面里 266（84%）属 7 个有绑定件角色 → 绑定侧只是三角化选线 0.33% 尾部 |
| 850 | MIN_WARP 接 glb 导出前一跳 | 位置纠正：`obj→glb` 第一跳就已拆四边面，不是 bind 脚本。工具 `_rigcheck/minwarp_glb.py` 用 `bmesh.ops.connect_verts` 原位连对角线，不重建网格；带 UV 层 `REFUSED|HAS_UV`、多材质 `REFUSED|MULTI_MATERIAL`。三件（小春/芳乃-v2/丛雨和服1，64,911 四边面）≥90° 309→246（−20.4%）、≥60° 984→614（−37.6%）、≥30° 5216→4299（−17.6%）；单面下界 50/55/135 实测 52/55/139（差 2–4 是相邻 quad 共用对角线的 `claimed` 回退）。守恒：面数一致或仅差退化面、顶点 −0.14%–0、面积差 ≤5e-4；着色需写回原顶点法线（否则朝武芳乃中位 1.1°、p99 37°）→ 写回后中位 0.0007°、>1° 仅 5 个。坑：`connect_verts` 无 `faces` 参数、`bm.faces[i]` 索引失效要先 `snap=list(bm.faces)`、重建网格顶点涨 2% |

### 二、三条主线

1. **检出、许可、有效性分开**（844、845）：98.9% 检测精度推不出「删了安全」；守卫判安全也推不出「删了有用」——实际删面只留微孔、邻面仍折，`删面重建` 名不副实；真正该修的是三角化选线。
2. **尺度与分类先于缺陷判定**（846、847、848）：88% 报警在 <10mm² 微面、真对折 0；315 qualified 无区域聚类、25% 只是绕向写反、163 高曲率面只是比邻面脆 20–40% 无质变 → 不构成独立绑定风险类别。
3. **下游只需管三角化选线**（849、850）：绑定与 glb 全三角，四边面问题只活在生成源；BEAUTY 48.2% 选差对角线，`MIN_WARP` 把三件 ≥90° 折叠降 20.4% 且守恒拓扑/着色，但视觉差分仅 0.225%，定位是「别让导出器抛硬币」。

### 三、验证与遗留

- 验证：`test_actiongate` 8 组负控 / 56 条断言；`core.scale_gate`/`core.triangulate` 21 条断言（含争对角线夹具）；`verify_triangulation` 4 件全 OK；三件 MIN_WARP 离线对照 + glb 往返；134 件全库 topofl 基线。
- 遗留：5 个折片判不出；`flipped` 覆盖不全；删面只在 `fixed/` 回放链验过，未接 `deliver`；`actiongate.plan_deletes` 每件 5–13s（全库约 15 分钟），未进 `run.py` 子命令；`is_watertight` 不查自交；权重/变形层缺面号映射（源与绑定件姿态尺度不同，weld 也损索引）；多源泛化只 11 件混元；4 件碎片化件未拦；`minwarp_glb` 未接生成链、`run.py deliver` 未调；微面合并（9 万个 <1mm²）未做。

### 四、原件索引（`_archive/`，保号留档）

- [844-quad_bowtie_state_2026-12-13.md](_archive/844-quad_bowtie_state_2026-12-13.md)
- [845-action_safety_gate_2026-12-13.md](_archive/845-action_safety_gate_2026-12-13.md)
- [846-bowtie_scale_calibration_2026-12-13.md](_archive/846-bowtie_scale_calibration_2026-12-13.md)
- [847-qualified_region_audit_2026-12-13.md](_archive/847-qualified_region_audit_2026-12-13.md)
- [848-deform_probe_2026-12-13.md](_archive/848-deform_probe_2026-12-13.md)
- [849-tris_in_binding_2026-12-13.md](_archive/849-tris_in_binding_2026-12-13.md)
- [850-minwarp_glb_2026-12-13.md](_archive/850-minwarp_glb_2026-12-13.md)

## 三、GSD 语义区域与审查工作台（902–916）
### 一、15 件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 902 | 服装网格语义现实 | 22 套实测四种形态并存：主流「单 Object + 缝合处顶点重复」（松散块 1400–1900、焊 1mm 后 14–55 真壳）；`tripo_part_N` 有 103–169 段但名字零语义；真单壳仅 2 件 |
| 903 | 面级资产基线 part_manifest | 验收标准是「任意输入 OBJ 每个原始面去哪、为什么、属于哪版」；入口 `run.py partmanifest` |
| 904 | 语义词典 + 几何候选 | 22 套只产出 41 条结构候选（body_ring 23 / torso 18）；前后/左右/内外方向性语义 0 命中——OBJ 无观察方向 |
| 905 | region 层与 G3 契约 | 价值在标得可查、可拒、可追溯：三套盲测全过（单壳切多语义/多壳归一/不读 `o` 段名/改一行源即旧标注失效）；`semantic_precision` 留空 |
| 906 | 审查工作台 P0/P1 | P0 面号保真 5 套 × 100 面 = 500 抽样全对、面序逐面一致；P1 只读 proxy；当时 P0-b（Blender 序号对照）留空 |
| 907 | P2-lite 浏览器审查页 | 单文件 Canvas 2D 内联 59,854 面与面→region 表（1.9MB），点选回原始面号，不引第三方 loader、不二次三角化；只读不写文件 |
| 908 | P0-b Blender 核验 + 六视图 | 本机有 Blender 5.2.5（`~/opt/blender-5.2.5-linux-x64/blender`，不在 PATH）；五套金标 210,674 面逐面等于 polygon 序号，页内点选与 `ray_cast` 24/24 一致；906 的「本机无 Blender」作废 |
| 909 | 门禁构成与对象（审计基线） | 37 步拆成 5 个对象边界：代码与文档已有自动保护，几何/读数口径/证据生成没有；27 道判据 ≠ 27 个风险都受保护 |
| 910 | G3.1 人工语义裁决 | 七态状态机落地；蕾娜 z=0 对切判 `REJECTED/INVALID_GEOMETRIC_SPLIT` 并生成 v2（59,854 面全退回 unknown）；G4 可从原始面反查，仍锁只读 confirmed |
| 911 | 蕾娜结构候选 | 40° 切 3 块（51.33/32.39/11.88%），60°+ 并成一块（99.56%）；UV 1,437 个图集块；无几何/贴图证据能给出前片/后片；且该 OBJ 是全身角色网格（含头发/皮肤/腿/鞋） |
| 912 | layer ontology v2 | G3 输入改判为全身角色；region 拆 layer / semantic / binding_role 三轴冻结，v1 一律迁 `layer=unknown`；新增 `LAYER_SEMANTIC_COMPATIBILITY`；芳乃/百可花 `body_ring` 以 `NEEDS_SPLIT / CROSS_LAYER_REGION` 挂起 |
| 913 | 上方向轴纠错 | `part_seg` 误按 z 算高度，生成源全 Y-up（y 跨 1000–1170mm、脚底 y=0）；旧 `height_band`/`touches_ground`/「ground 2% 带」作废；按 Y 重跑：脚部 25° 5 块（含 15mm 厚、68×140mm 鞋底纵带），头部 3 块但大块有 5,013mm 开口边界；全部 `layer=unknown` |
| 914 | 尺寸读数接入裁决旁证 | 新增 `part_measure` 把脚长/腿长/腰围变成可复算 mm，只校核人工边界位置、不产生语义；五套落盘，暴露百可花 178mm 靴口有真实周长突变但无候选覆盖 |
| 915 | Selection Mode P0 与 Override | 扩 `part/part_viewer.py` 不新起页面，只产原始面号集合；Override 独立文件绑源 SHA 与候选版本，SHA 不符即拒；蕾娜首份 458 面跑通校验→重放→六视图一致→hash；`ray_cast` 120/120 零分歧；`boundary_confidence=pending` |
| 916 | Selection Mode C1/C2 | C1 Playwright 真实点击回放（UI-01…06+空白点击+Review 回归，连续 10 轮稳定），抓出两真 bug（Shift 被当减选、测试点被底部按钮遮挡）；C2 蕾娜 v2 鞋体 Override 1040 面，六视图判 `needs_review`——右脚只有平台鞋底，鞋面只在左足（左右不对称） |

### 二、语义工程主线

1. **现实与基线**（902/903）：22 套服装形态参差，先立面级 `part_manifest` 保证每个原始面可追溯、版本化；验收以「面去哪 + 为什么 + 哪版」为准，不以识别出多少部件为准。
2. **候选与契约**（904/905）：几何规则只产 41 条结构候选，方向性语义无法从 OBJ 得到；region 层靠「可查、可拒、可追溯」的三套盲测与未知即拒的契约。
3. **本体修正**（911/912/913/914）：G3 对象是全身角色；region 分 layer/semantic/binding_role 三轴，v1 迁 unknown，跨层挂起；方向轴改 Y-up 后重算高度带与脚/头候选；尺寸读数只做边界旁证，不产语义。
4. **裁决链**（910）：七态状态机处理「签署/推翻/绑定」；对切不成立即 `REJECTED/INVALID_GEOMETRIC_SPLIT` 并整份回落 unknown，G4 门禁从原始面反查，confirmed 保持只读。

### 三、审查工作台与 Selection Mode

- **保真链**（906/908）：P0 500 抽样面 + P0-b Blender 逐面 210,674 面核验 + `ray_cast` 24/24，证明页内面号与 Blender polygon 序号一致；六视图供人工对照。
- **浏览器页**（907）：单文件 Canvas 2D 内联 59,854 面，只读，语义仍走 `manual_override.json` → reconcile。
- **Selection Mode**（915/916）：P0 只产原始面号，Override 绑源 SHA/候选版本，SHA 不符拒绝；C1 用 Playwright 连续 10 轮验证交互可信并修 Shift 减选、遮挡两 bug；C2 蕾娜 v2 因鞋面左右不对称判 `needs_review`，未签。

### 四、门禁审计与状态

- 909 审计基线：37 步/5 对象边界，代码与文档层已有自动保护，几何、读数口径、证据生成缺失；27 道判据不等于全面覆盖——整改按四轮另走。
- 当前状态：`confirmed` 仍为 0（未签语义是正确状态）；`boundary_confidence=pending`；蕾娜 v2 鞋体 `needs_review`；百可花 178mm 靴口周长突变无候选覆盖；芳乃/百可花 `body_ring` 挂 `NEEDS_SPLIT / CROSS_LAYER_REGION`。
- 验证：`run.py partmanifest`、`part_measure` M-01…M-04 全绿、六项 Override 硬校验全绿、C1 连续 10 轮通过；P0-b Blender 路径已确认可用。

### 五、原件索引（`_archive/`，保号留档）

- [902-服装网格语义现实与拆分策略_2026-12-14.md](_archive/902-服装网格语义现实与拆分策略_2026-12-14.md)
- [903-面级资产基线part_manifest_2026-12-14.md](_archive/903-面级资产基线part_manifest_2026-12-14.md)
- [904-语义词典与几何候选规则_2026-12-14.md](_archive/904-语义词典与几何候选规则_2026-12-14.md)
- [905-语义区域层与G3契约_2026-12-14.md](_archive/905-语义区域层与G3契约_2026-12-14.md)
- [906-审核工作台P0面号保真门_2026-12-14.md](_archive/906-审核工作台P0面号保真门_2026-12-14.md)
- [907-区域审查工作台P2lite_2026-12-14.md](_archive/907-区域审查工作台P2lite_2026-12-14.md)
- [908-区域审查工作台P0b与六视图_2026-12-14.md](_archive/908-区域审查工作台P0b与六视图_2026-12-14.md)
- [909-门禁构成与对象_2026-12-14.md](_archive/909-门禁构成与对象_2026-12-14.md)
- [910-G3.1人工语义裁决_2026-12-14.md](_archive/910-G3.1人工语义裁决_2026-12-14.md)
- [911-蕾娜结构候选与全身资产事实_2026-12-14.md](_archive/911-蕾娜结构候选与全身资产事实_2026-12-14.md)
- [912-layer_ontology_v2与对象层修正_2026-12-14.md](_archive/912-layer_ontology_v2与对象层修正_2026-12-14.md)
- [913-上方向轴纠错与脚部头部候选_2026-12-14.md](_archive/913-上方向轴纠错与脚部头部候选_2026-12-14.md)
- [914-尺寸读数接入语义裁决旁证_2026-12-14.md](_archive/914-尺寸读数接入语义裁决旁证_2026-12-14.md)
- [915-SelectionMode_P0与Override链路_2026-12-14.md](_archive/915-SelectionMode_P0与Override链路_2026-12-14.md)
- [916-SelectionMode交互可信与蕾娜v2_2026-12-15.md](_archive/916-SelectionMode交互可信与蕾娜v2_2026-12-15.md)

## 四、测试/提交门禁、性能与运行环境真相（919 等）
### 一、六件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1044 | CI 跑全测试 | `ci.yml` 回归原写死 `tests/test_regression.py`（1 文件/290 条），另有 82 文件/383 条从不执行；改 `python -m unittest discover -s . -t . -p "test_*.py"`，本机 673 条 OK/60.4s；加 `TestCIGateRunsAllTests` 守 `ci.yml` 含 `unittest discover`；坑：`unittest discover` 不认裸 `def test_*`，测试文件头注释说「可以 discover」与闸门实际不一致 |
| 1094 | 自检台只认行为 | 三条排版敏感断言改行为判（`test_verdict_audit` 改 `dead_labels`、`test_status_refresh_rc` 改超时分支正则、`test_viewer_nogl` 改邻近正则）；`test_deliver_rc` 补 `split/split_gate.py` 桩与 `SPLIT_FAIL` 专属场景（rc=1、无 asset.json、结构闸未调用）；`skillxref` 补 `STAGE_UNKNOWN` 判词表、删过期「拆件闸未接」节；`selftest` 把缺 bpy 单列「缺依赖未跑」不再计入分母；坑：`pkill -f viewer/viewer_serve.py` 杀自身，改 `"[v]iewer_serve"` |
| 1203 | 测试与启动门禁 | `testrun` 管模块内断言（unittest / pytest 裸函数 / 无守卫脚本式子进程三形态，每文件独立子进程+超时；`--fast`/`--known-fails`/`--staged` 约 4s 接 pre-commit）；`PASS_INLINE` 不算真断言；2026-12-15 修 `_judgement_counts` 假绿（造夹具 `V()/png()/case()` 与 `rebind_snapshots` 被当判据入口，8 个文件 117 条断言被绕过 → module 侧 strict 判据入口，全量 534 文件无 NOTEST，成本 +2.4s）；`smoke_start` 只判导入期错误（缺参/SystemExit/业务失败算过，超时记 SLOW）；首跑 py 112（0 错）、修过的 blender 30（0 错）；坑：`.pyc` 复用假红要 `rm -rf __pycache__` 或 `python3 -B`；协作规范：提交前查 `git diff --cached --stat`/`MM`，必要时私有索引 `GIT_INDEX_FILE` 绕开他人暂存 |
| 919 | `table --write` 增量 | 213s→107.7s：`--only BLOCK`（`docs-index` 18.5s）、`_LazyTruth`（省 9.75s）、`--skip-pointer`、指针扫描合并正则（122s→3.1s，1138 名×599 篇旧实现命中 329 处、新实现分歧 0）；口径刻意不动：`docs-index` 仍只读 HEAD blob、`src:` 计数与表格行两套计数未动；`--write` 自查到未提交文档会明示「INDEX 只描述 HEAD，先 commit 再跑」；块级源指纹未做（`tool-index` 56s 仍在） |
| 1205 | 提交闸门性能 | pre-commit 41–49s→12.8s、闸门墙钟 7.6s：根因 `registry.tracked_texts` 用 `git cat-file --batch` 灌 1,150 行 HEAD:path 一次 58.7s；修 HEAD 键磁盘缓存、`gate_cache` 落盘漏传 `paths` 致命中率恒 0、七段并行+原子落盘（`PRECOMMIT_SERIAL=1` 保留串行）、`_ast_facts` 合并 parse/walk（11.5→0.70s）、`_LazyTruth`（7.9→0）、`facts_*` 缓存（toollint 5.1→0.26s）、`ls-files -s` sha 缓存（6.3→0.62s）；坑：`git grep` 必须 `-c core.quotePath=false`（否则中文路径 C-quote 漏 5 篇）；被否想法：单进程编排省不到 2s、`PRINT_RE` 手写不等价（21 文件翻转）已撤、规则路径缓存零收益；smoke 7.6s 是 6s 超时窗口地板；三项改判据提速未获批 |
| 1196 | Blender 环境真相与假失败 | ENV 列表从头只有 `vm` 一台、零次 switch，「设备锁没了」实为 Cloud 端任务只挂云主机；`which blender` 为空但 `~/opt/.../blender` 一直在（`infrastructure/registry/blender_path.py` 自 12-06 已探测），连续五轮文档继承错判；`run.py status` 增 `BLENDER` 行；首次 `shots --fast` 端到端 13.1s、CLAY 读数 87.0/14/0.64/19/154.5 与离线回填一字不差；修两 bug：`measure_dir` 按目录名拼 stem 失败应反推 `*_front.png`、`pose_hash` 用 `SystemExit` 无骨架时整只 Blender 退出 → `NoArmature(RuntimeError)` + sidecar `pose_state`（`hashed/no_armature/unavailable`）；Blender 迁 `~/dev/_tools/` 留软链、探测排 `~/opt` 前、README 自解释、`AGENTS.md` 加路由行 |

### 二、两条主线

1. **闸门不许假绿也不许假红**（1044、1094、1203、1205）：CI 全量 discover、`PASS_INLINE` 判据入口收紧、排版断言改行为、`smoke_start` 只判导入失败并把 SLOW 单列、缺 bpy 单列未跑、`.pyc` 假红与共享索引回退给出固定动作。
2. **变慢与「没有环境」都要查到根因**（919、1205、1196）：`re` 512 模式缓存被 1138 个模式击穿、`gate_cache` 少传参数命中 0、HEAD blob 重复拉取；Blender 用 `run.py status` / `try_find()` 不用 `which`，无骨架件在 shots 链是合法输入。

### 三、验证与遗留

- 验证：`unittest discover` 673 OK（60.4s）；`selftest` 126/126 + 2 缺 bpy 单列；`test_deliver_rc` 8 场景、`test_skillxref` 5 项；`testrun` 全量 534 文件无 NOTEST；`table --write` 指针对照 0 篇分歧；pre-commit 三份输出 diff 为空 + rc 相同；`shots --fast` 13.1s + SELFCHECK PASS + CLAY 可复现。
- 遗留：CI 未查测试用例级重复、`doctor` 不进 CI（设计）；`--known-fails` 基线写在脚本里不随仓库；`table --write` 块级指纹未做、`tool-index` 仍 56s、`docs-index` 不渲染未提交文档；pre-commit 剩余地板 7.6s 与三项需改判据选项未批；`shared_check` 只覆盖 20 项、`_rigcheck` 全目录未收编多；`bind_gate`/`runtime_accept` 的 `/tmp` 默认仅 WARN；并发会话抢 HEAD 只能缩小窗口不能根治。

### 四、原件索引（`_archive/`，保号留档）

- [919-table_write增量与指针扫描_2026-12-15.md](_archive/919-table_write增量与指针扫描_2026-12-15.md)
- [1044-ci_runs_all_tests_2026-12-06.md](_archive/1044-ci_runs_all_tests_2026-12-06.md)
- [1094-自检台只认行为不认排版_2026-12-06.md](_archive/1094-自检台只认行为不认排版_2026-12-06.md)
- [1196-blender_env_truth_and_false_failures_2026-12-09.md](_archive/1196-blender_env_truth_and_false_failures_2026-12-09.md)
- [1203-测试与启动门禁.md](_archive/1203-测试与启动门禁.md)
- [1205-提交闸门性能_2026-12-15.md](_archive/1205-提交闸门性能_2026-12-15.md)

## 原件索引（`_archive/`，保号留档）
- [`2026-12-12-未结清项台账.md`](_archive/2026-12-12-未结清项台账.md)
- [`2026-12-13-topo_safety_bowtie_minwarp.md`](_archive/2026-12-13-topo_safety_bowtie_minwarp.md)
- [`2026-12-14-gsd_region_review.md`](_archive/2026-12-14-gsd_region_review.md)
- [`2026-12-15-gates_test_perf_and_env.md`](_archive/2026-12-15-gates_test_perf_and_env.md)
