# GSD 语义区域与审查工作台合卷（902–916，2026-12-14～15）

> 一句话：GSD 从「服装语义现实」到 part_manifest → 语义词典 → region/G3 → 三层本体 v2，并把人工裁决焊成七态状态机与面号保真/Blender 核验/浏览器审查页/Selection Mode；**confirmed 始终为 0（正确状态）**。
> 服役：证据
> 来源：902–916 共 15 轮（12-14～12-15）；原件已入 `_archive/` 保号。
> 状态：2026-12-14～15 落地；合卷 2026-12-17；所有候选与 Override 均为 pending，未签语义。

## 一、15 件总览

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

## 二、语义工程主线

1. **现实与基线**（902/903）：22 套服装形态参差，先立面级 `part_manifest` 保证每个原始面可追溯、版本化；验收以「面去哪 + 为什么 + 哪版」为准，不以识别出多少部件为准。
2. **候选与契约**（904/905）：几何规则只产 41 条结构候选，方向性语义无法从 OBJ 得到；region 层靠「可查、可拒、可追溯」的三套盲测与未知即拒的契约。
3. **本体修正**（911/912/913/914）：G3 对象是全身角色；region 分 layer/semantic/binding_role 三轴，v1 迁 unknown，跨层挂起；方向轴改 Y-up 后重算高度带与脚/头候选；尺寸读数只做边界旁证，不产语义。
4. **裁决链**（910）：七态状态机处理「签署/推翻/绑定」；对切不成立即 `REJECTED/INVALID_GEOMETRIC_SPLIT` 并整份回落 unknown，G4 门禁从原始面反查，confirmed 保持只读。

## 三、审查工作台与 Selection Mode

- **保真链**（906/908）：P0 500 抽样面 + P0-b Blender 逐面 210,674 面核验 + `ray_cast` 24/24，证明页内面号与 Blender polygon 序号一致；六视图供人工对照。
- **浏览器页**（907）：单文件 Canvas 2D 内联 59,854 面，只读，语义仍走 `manual_override.json` → reconcile。
- **Selection Mode**（915/916）：P0 只产原始面号，Override 绑源 SHA/候选版本，SHA 不符拒绝；C1 用 Playwright 连续 10 轮验证交互可信并修 Shift 减选、遮挡两 bug；C2 蕾娜 v2 因鞋面左右不对称判 `needs_review`，未签。

## 四、门禁审计与状态

- 909 审计基线：37 步/5 对象边界，代码与文档层已有自动保护，几何、读数口径、证据生成缺失；27 道判据不等于全面覆盖——整改按四轮另走。
- 当前状态：`confirmed` 仍为 0（未签语义是正确状态）；`boundary_confidence=pending`；蕾娜 v2 鞋体 `needs_review`；百可花 178mm 靴口周长突变无候选覆盖；芳乃/百可花 `body_ring` 挂 `NEEDS_SPLIT / CROSS_LAYER_REGION`。
- 验证：`run.py partmanifest`、`part_measure` M-01…M-04 全绿、六项 Override 硬校验全绿、C1 连续 10 轮通过；P0-b Blender 路径已确认可用。

## 五、原件索引（`_archive/`，保号留档）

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