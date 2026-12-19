# 入库/体检、视觉自洽与蒙皮基线合卷（2026-12-07）
> 主张：12-07 三卷合一：社区成品过不了裸蒙皮闸（82 姿态 63 超、p99 4.1mm）；入库默认值/体检/G4 眼件与肢端越区纠偏；截图链单帧 1024²、剥三处假读数并加 view_selfcheck 六条。
> 类型：实测
> 前提：12-07 甜品店服入库、rigcheck-dist 25 件、glb_probe 与截图链实跑；原件在 `_archive/` 保号。
> 证据：三节总览表；原件收编 1079/1095/1097–1107/1121–1122 等。
> 边界：doctor 资产级增量不做；`shot_base` 曾未接 `run.py shots`；`view_selfcheck` 语义层未做；deepseek 探针读数为清理后转述。
> 服役：证据
> 状态：2026-12-07 落地；2026-12-17 三卷合一。

## 一、成品模型过不了自家蒙皮闸：DeepSeek RESET 4K Lite 基线
### 一、为什么跑这件

用户问「我们的绑定思路靠谱吗，对成品模型用差异多大」。`upstream/DeepSeek_Reset_4K_Lite/` 是现成的社区成品：Mixamo 骨架 67 根形变骨（`mixamorig:*`）、40 个网格、全套表情形态键 + 驱动 + Vellum 裙子布料 + MMD 物理骨。这是第一个「社区标准答案」的量化样本——此前基线只有 Seed-san（`docs/113`）。

### 二、读数

| 读数 | 数值 | 备注 |
|---|---|---|
| 判定 | **FAIL**（poses_run 402，failed 82，spike 63） | 与 4 件 DEFORM_FAIL_KNOWN 同档 |
| gate | 8.91 mm | 身高 0.9897 m，gate 随身高缩放 |
| 峰值 | Head Z-45° 92.5 mm；Spine2 ~58 mm | 看着吓人 |
| **p99** | **Spine2 4.1–4.3 mm** | 99% 顶点完全没问题 |
| 超线分布 | Body 5501 / 裙 706 / 发 67 / Acc_BB 45 | 集中裙摆、发梢、轮廓壳边缘 |
| BONE_AXIS_OUTSIDE | Hips/Toe 5/5、Foot 2/5 | 骨架规范不同，非缺陷 |

### 三、怎么读（口径发现）

1. **FAIL ≠ 不能用**。63 个超线姿态的 p99 只有 4 mm，超线的是裙摆/发梢——成品用布料模拟（裙子）与物理骨（头发）接管这些部位，裸蒙皮探针把「不归蒙皮管的部分」也算进蒙皮的账。与 `docs/181` 低报问题同族：闸门口径只覆盖四机制之一。
2. **绑定思路靠谱，差距在兜底层**。结构上 Mixamo 67 骨与 Rigify 73 DEF 同粒度；真差距是成品靠**手工分区权重 + 修正形态键**压住躯干（p99≈4 mm @ gate 8.9），我们的件缺「形态键兜底」这一层，所以超线边高出 1–2 个量级（76/438~260/438 vs 本件 Body 5501/总顶点但 p99 极低——量纲不同，对比的是 p99/gate 比值）。
3. **骨名不借、只借关节位**的既有结论再证（`docs/103`/`1013`）：`BONE_AXIS_OUTSIDE` 全在脚趾/髋，是规范差异不是质量问题。

### 四、用途

- 后续在本件上试体素测地权重（`docs/1060` §四.1）或 UniRig 骨架，直接对 `reports/deepseek_baseline/glb_probe_4K_Lite.json` 做 A/B。
- 成品地板参考：**躯干 p99≈4 mm @ 8.9 mm gate（身高 1 m）**。
- 口径提醒：对带物理/修正件的资产判 FAIL 时，先看 p99 与超线部位分布，再下「不可用」判词。

### 五、边界

- 探针只量蒙皮，未测表情驱动与布料层（本来也不归它管）。
- 单样本，且该件身高仅 1 m，gate 偏紧；换标准身高件需重算。
- 本机 GPU（RTX 4050 6 GB）与 `docs/1060` 云端机「无 GPU」判词的差异尚未用于任何试验，UniRig 本机可行性未验。

## 二、入库默认值、落账判据、体检提速、G4 眼睛与肢端越区（1079 等）
### 一、六件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1079 | 入库链历史问题与改进 | ①`tools/part/fbx_to_obj.py` 写死 `export_uv=False`，甜品店服 FBX 原生 UV 转 OBJ 变 0（手工重导 28,753/29,012 vt）→ 改 True + 测试；②`genintake` 未传 `tool_root`，近 40 份读数落资产根 `_rigcheck/reports` → 显式传 `REPO_ROOT` 重落（parts=15/diffs=11/uv=16/sel=1）；③多服饰默认 `--dst` 仍资产级 → 有服装层时首段必须服装层，否则 SystemExit；④`ref_audit` 白名单漏 `选稿池`；⑤S0 卡补「先注册再收件」；⑥拆分件直贴边界复核。2026-12-08 `layout_audit` 14 条硬：A2 已归零、C2 12 处、B5 2 件。P0 剩余：`tool_root or root` 残留、`genintake` 写盘前直调 `layout_audit`；P1：桥接器默认保留全部属性、存量 FBX 回填 UV、`.work/variants` 批次隔离；P2：`new-outfit` 一条命令、G2 网页贴图 贴图件认源、A2 存量 7 资产 |
| 1095 | rigfit 落账判据更正 | `skillxref.ledger_gaps` 原来查 `manifest` 有没有 `--rigfit` 参数，实际 `g1gate` ④ 段调 `rigfit.fit()` 把六码（`TRI_BUDGET/FACE_BONE_RATIO/FLIP_SHEET/MTL_MISSING/FACING/JOINT_LOOPS`）写进 `checks.g1gate` 再经 `manifest --g1gate` 进账 → 改按去向表 `_reach` 判，输出「U1 已接的」「无处落账」。测试三层：源码层（AST 抽 `_code` 六码）、真读数层（真 OBJ 跑 g1gate 六码齐全，无 OBJ 显式跳过）、落账层（`--g1gate` 在 `_REQUIRED`）。`texprobe` 真无账（仅 relink 闸，纯色件合法不能简单按 images==0 报错）。顺补 `deliver` 报告读不出也是崩溃（`split_badjson` 桩 rc=0 断言交付 rc=2）；`test_ledger_reach` 6 项、`test_deliver_rc` 9 场景、selftest 127/127 |
| 1097 | Δ 读数文件名字节预算 | `_diff_<A>__<B>.json` 两套服装前缀叠加到 304/320 字节，超 ext4 `NAME_MAX=255`，`pull` 直接 `ENAMETOOLONG`；`rigcheck_util.pair_readout_name`：预算内一字节不改，超 200 字节按 `头24B~尾40B~sha1(全串)[:8]` 截（UTF-8 字节切不切坏多字节、保留方向、幂等），`variant_scan` 改调；两件迁后 188B，`test_pair_readout_name` 4 组，回归 353 全过 |
| 1098 | 体检提速 playbook | `doctor` 118.5→24.4s、命中 0.66s；`toollint` 42→9.3s、`entrycheck` 38→1.35s、`table` 39.2→3.2s、`status` 6.6→3.6s。四层快照：判词（`infrastructure/ci/gate_cache.py`：六仓 HEAD+status+顶层签名，失效=任何仓脏/HEAD 变，审计强制 scope 含 `_rigcheck`）、目录与正文（`infrastructure/registry/fsmemo.py`：写/删/改名按目录失效、mtime 2s racy 窗口）、AST（`tools/animation/fastast.py`：内容 sha1，2292→382 次 parse）。七原则：对拍先行（抹耗时/路径、行序保留、强制 `--no-cache`）、缓存键=判定输入、失效粒度跟写者走、racy 保护、fd/int 绝不作键、子进程是缓存边界、先 profile。资产级增量不做（walk 2.58s 只省 ≤3.1s，git status 对 dist 631 个 ignored 件失明）；落地读数级增量（toollint 规则 13 结果缓存 2.11→0.42s） |
| 1099 | 拆分门禁 G4 眼睛 | 旧 G4 只查名字，丛雨整模 5 红拆 48 件后只剩 G4；两张 4 顶点无 UV/材质/权重的平面命名 `eye_L/eye_R` 就把 `SPLIT_FAIL` 翻 `SPLIT_PASS`。`eyeprobe`：脸件眼带 UV 跨度 0.996/0.987 → `EYE_PAINTED_NO_ISLAND`。rev3：眼件 L/R 均有 UV 且带材质或权重→过；有空壳→ERROR；单侧→ERROR；一件眼件都没有→WARN `EYE_PAINTED_NO_ISLAND`（交 eyeprobe + S5 观感单独判）；G1 红→G4 降 INFO。退出码：SPLIT_PASS（含画眼 WARN）0、SPLIT_FAIL 1；`stats.eye_mode` 四态；`test_split_gate` 16/16；拆件不解决形变（丛雨拆完 162/438 姿态仍坏） |
| 1106 | 肢端骨越区普查 | 口径 `misbind_audit --limb-only --tol 0.12`（主导骨为肢端骨且顶点距骨段 >120mm）。`rigcheck-dist` 25 blend → 17 唯一件：最高小春 `koharu_sym_animated` 6.18%（1,848/29,912，`DEF-shin.R.001` 199mm）、丛雨制服 5.82%（`DEF-hand.L` 306mm，腿区 1,273）、芳乃私服 4.77%、丛雨私服 3.85%、居家服 3.64%、刀服 2.66%、芳乃制服 1.25%、丛雨 tpose 1.06%、莲 0.94%、芦花 0.35%，其余 ≤0.20%（4 件 0.00%）。同一张 29,912 顶点网格两次绑定：6.18% vs 0.00% → heat 解方差；拆件不重绑读数不变（小春未拆 52 vs 拆 58 件 52；丛雨 tpose 46 件 1.06%）。越区集中在长摆/长发/袖口垂到手腿旁。建议验收线 ≤0.5%（样本 0–0.35% 全过、0.94%+ 全不过；但不充分，芦花 0.35% 仍整件挂脊柱）。`leak_preview.py` 先出红/绿对照图；`--apply` 把越区顶点肢端权重收回最近 k=3 躯干/颈骨（距离^-4 分股）：丛雨制服 1,481→0、结构不变、权重和不变；`--color island` 按连通块上色（50 块 9 片受影响、6 片整块 100% 挂 hand.L）；`head/neck` 为非变形控制骨，要跟头须显式挂 `DEF-spine.006` |

### 二、验证与遗留

- 遗留：`tool_root or root` 残留、`genintake` 未直调 `layout_audit`、`.work/variants` 快照跨批覆盖、G2 网页贴图 贴图件缺 outfit 级 `gen_obj`、A2 存量 7 资产（小春多服装待拍板）；`texprobe` 无账位（缺「应不应该有贴图」声明）；`doctor` 资产级增量不做，`_repo_prefixes` 相对 root 前缀分叉留待统一；G4 画眼仍不保证眨眼/表情；1106 只读越区不看「该跟没跟」、跨骨混合只归主导骨、蹲/坐姿不适用、`--reclaim` 按距离近似不识别独立发片，生产仍应走「分链+块内平滑」；体检缓存 fd/racy 规则与性能地板属长期维护约束。

### 三、原件索引（`_archive/`，保号留档）

- [1079-入库链历史问题与改进_2026-12-07.md](_archive/1079-入库链历史问题与改进_2026-12-07.md)
- [1095-rigfit有账是判据在按名字认人_2026-12-07.md](_archive/1095-rigfit有账是判据在按名字认人_2026-12-07.md)
- [1097-diff_readout_name_byte_budget_2026-12-07.md](_archive/1097-diff_readout_name_byte_budget_2026-12-07.md)
- [1098-体检提速playbook_2026-12-07.md](_archive/1098-体检提速playbook_2026-12-07.md)
- [1099-split_gate_g4_eyes_2026-12-07.md](_archive/1099-split_gate_g4_eyes_2026-12-07.md)
- [1106-limb_leak_survey_2026-12-07.md](_archive/1106-limb_leak_survey_2026-12-07.md)

## 三、视觉证据链与视图自洽闸（1100–1107、1121–1122）
### 一、九件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1100 | 截图链与读数对账 | 按序跑 `shots/views/limbprobe/viewcompare/shotdiff/overlay`：`views` rev1 清 `matrix_basis` 把 Tripo 25 根骨对齐姿态清掉，双臂读数 160.6mm/25,640v 是假的，rev2 保姿态后 132.3mm/2,682v；私服2 四张贴图全 MISSING（洋红），texlink 接 4K 贴图后 shotdiff over32=11.79%、IoU 0.8287；`cloth 6.94× vs 1.56×` 是峰值边拉伸不是面积（热区 50,954 vs 53,180px，side 只差 1.4×）；`eyediag` 拒跑=眼睛是画在脸上的像素 |
| 1101 | 截图差读数诚实 | 三处假读数：空前景 iou=1.0 → `NO_SUBJECT`、退化帧（前景>90%）iou → `None`、终端 `REPORT` 的 `OK` → `可比`；新建 `tools/part/pixlib.py` 单源（`iou_geom` 空并集=0、`iou_fg` 空=None、`bbox/components/seam_candidates`：宽≤2px、长≥24px、长宽比≥6）；实拍注入 1px×62 竖线被 `SEAM v 62x1 @[634,307,634,368]` 命中（面积仅 0.01%）；`shot_audit.compare` 补盘上 sha 校验（不符归 `stale`）；仍不进闸、无验收基线 |
| 1102 | 截图画布统一 | 单帧统一 1024×1024：`views` 380×540→1024²、`limbprobe` 700²→1024²（三联 3072×1024）、`viewcompare` 800²→1024²（拼图 2048²）、`overlay` 910×1450→1024² 居中补底、`eyediag` 900×700→1024²；拼表 2×2 分页（约 2084×2238）；顺修 `views` 自动拼表一直无产出（子进程落 Blender python 缺 PIL 且 WARN 被吞）；`shotlib.stamp` 绝对路径改相对 |
| 1103 | 对标社区截图差工具 | pixelmatch 8.0.0 / odiff / pytest-regressions 只读对照：AA 豁免对 1px×59 缝只差 3px（59→56），对 1px 漂 22,624→22,506，等于没用；0.1% 容差把 59px 缝（0.006%）放过；1px 平移改 22k 像素但 bbox ±1px 放过 → 新增 `frame_moment` 质心读数，**≥0.5px 记疑漂**（缝 0.02 vs 漂 1.00，差 50 倍），`shot_track` 五态；值得抄的是基线模型/区域豁免/退出码语义 |
| 1104 | 截图基线落地 | `shot_base accept` 冻结带 sha256 的基线副本、默认拒绝覆盖（`--force` 才可）；`check` 先验指纹（手改 rc=2）再走 `shot_track` 同套判据；rc 0 PASS / 1 DIFF（疑漂、细缝、换帧、无主体、血缘变、新帧未入册）/ 2 基线不可用 / 4 没配上；同参 0 差 PASS、注入 1px×59 缝 rc=1、1px 漂 rc=1、改 blend sha 像素不动也 rc=1；Workbench/EEVEE 两件各两轮 0 差 |
| 1105 | 截图读数微调与图上文字 | `views` 热力量程按跨状态峰值向上取整 25mm（不再固定 60/200mm，制服峰值 151.8→量程 175）；caption 统一 `max 132.3 mm · 2,682 v`；`shotdiff` 补 p99 与 p95=0 注记；`annotate_cells` 用系统 python PIL 给 shots/limbprobe/overlay/viewcompare 格内写字（overlay/viewcompare 改 `pos="top"` 半透明底、字号上限 30px） |
| 1107 | viewcompare 选图与相机方向 | 原无自动选图且相机放 `-forward` 实际拍背面；改 `--ref-auto` 按 `三视图输入源→整件三视图→权威源立绘` 逐视角取图；相机改 `+forward*dist`；参考图三步归一（切人物框→按模型高缩放→换底色+18px 羽化），拼图 3072×2048 逐列对齐；残差：参考人物仍矮 5–6%、q34/top 机位未复核 |
| 1121 | 视图自洽闸 | 新增 `view/view_selfcheck.py` 纯 numpy+PIL 判据 C0 视图齐全 / C1 正交标定（顶差≤max(2px,0.2%)）/ C2 前背逐行宽度相关≥0.90 / C3 左右镜像 IoU≥0.90 / C4 连通块 / C5 反重复（轮廓 IoU≥0.97 且均差≤6，双条件防对称白模误判）/ C6 色域 Jaccard≥0.45；三级 `fail/untested/na`；默认接进 `shot_base accept|check`；补测：剪影对深度偏移恒等映射，悬浮检出靠 3D `part_gap`（离群件最小距离，升 postbind_suite 第三环 critical）；L0 契约五项仍未落工具 |
| 1122 | 自洽闸多资产试跑 | 18 个真机目录：8 个规范视图全绿；C4 从「块数一致」改「最大块<60% 前景=断体硬红 + 离主体≥20px 且≤1% 孤立块=碎屑硬红、1–3% warn」（像素距离用 MaxFilter 膨胀 20px，非 bbox 间隔）；`auto_views` 同视角多候选不猜、报歧义留空用 `--map` 点名（`*_diff_front` 不再冒充 front）；`--selfcheck` 改默认开、`--no-selfcheck` 显式跳过 |

### 二、三条主线

1. **图先否读数**（1100、1101、1105）：`views` rev2 保保存姿态、私服2 接贴图、`shot_diff` 空前景/退化帧/OK 标签、质心疑漂与 p99、热力量程与图上文字——所有「图与数对不上」先修口径再谈结论。
2. **从报告到回归闸**（1101–1104、1121–1122）：`pixlib` 单源 + `SEAM` 细缝候选 + 质心疑漂 + `shot_base` 指纹基线闸 + `view_selfcheck` C0–C6 默认开；进闸的是「要不要人看」，不是「好不好看」。
3. **对标与纠偏**（1103、1107、1121）：AA 豁免/百分比容差无效，抄基线冻结与显式接受；`viewcompare` 修相机方向与参考图归一；纯剪影检不出深度偏移，L0 3D 契约（`part_gap`）→ L1 图像自洽 → L2 VLM 语义。

### 三、验证与遗留

- 验证：`test_pixlib` 16、`test_shot_diff` 43、`test_shot_track` 24、`test_shot_base` 19、`test_shot_audit` 8、`test_view_selfcheck` 27；真机同参 0 差、注入 1px×59 缝被 `SEAM`/`shot_base` 拦截、1px 平移疑漂拦截、改 blend sha 血缘拦截；18 目录试跑零假阳。
- 遗留：0.5px 疑漂门槛仅一件资产两轮标定；`shot_base` 未接 `run.py shots`；`view_selfcheck` 阈值仅三套资产背书、语义层 VLM 未做、L0 五项契约未落工具；`viewcompare` 参考图高度残差 5–6% 与 q34 机位未复核；`shot_audit` 血缘仍是 blend sha；多进程并发渲染噪声未测。

### 四、交付现状图自动留痕（2026-12-09 补）

`deliver --shots auto` 在固化 `asset.json` 前渲四视图（后扩为 5 视图）contact 到 `<件目录>/体检图/交付现状/`，manifest 冻结 `checks.shots`（目录 + contact/source 双 sha256 + epoch）。默认关；`asset.json` 不存在的新件自动按 auto；渲染失败只落 `deliver_shots_error.log` 不拦交付；用临时 `RIGCHECK_SPEC_HITS` 不污染生产账本。

- 实测：四视图 512 单次 30.8–47.4s；obj8k 新件端到端 1m38s（现状图 53.5s、`deliver_shots_audit` PASS、source sha 与 `files.glb_sha` 一致）；5 视图（+q34 3/4 视图，45° 平分向）69.2s，版式 3+2 单页。
- 体检：`deliver/deliver_shots_audit.py` 三问（账/图在不在、contact sha 一致、血缘相符），PASS / WARN（有账无图或老件未冻结）/ FAIL；覆盖分母显式报「有图 / 标历史 / 待补」。12 件老件 0 可补图（6 HISTORICAL / 5 REGEN / 1 REWORK，莲 105 件未绑碎件），已拍板全部标历史，重出后再删台账行。
- 界面与台账：`tools/viewer/sheet.py` 是「网格 + 右栏信息卡」唯一落点；`sheet_usage.jsonl` 按 caller 记账；`shot_meta` 统一图抬头（资产·判词·关键数·sha 前 8·rev·时间，缺项跳过）；contact 信息卡加 RIG/骨骼块（armatures/bones/DEF/meshes/带权重，obj8k 73 骨/59 网格/58 带权重）。
- `shots_compare`：默认 `--chain-mute 1`（静音子孙链约束，修「单骨 45° 假弯」：甜品店服 20/44/38.3mm → 真弯 181/495/69.5mm，改三节各 5° 后 0/4/15.8mm）；新增 `--shade clay|bones|wire`、`--hide` 隔离件、`--preview-smooth`；`POSE_NO_EFFECT`（位移 <0.1mm，除 `--allow-static`）与 `PREVIEW_NO_EFFECT` 防假对照图；三个通用修法 `--heal-smooth`/`--heal-loops`/`--skirt-grad` 在真弯下更差，只留诊断默认关。

### 五、原件索引（`_archive/`，保号留档）

- [1100-visual_proof_chain_2026-12-07.md](_archive/1100-visual_proof_chain_2026-12-07.md)
- [1101-shotdiff_readout_honesty_2026-12-07.md](_archive/1101-shotdiff_readout_honesty_2026-12-07.md)
- [1102-review_canvas_unified_2026-12-07.md](_archive/1102-review_canvas_unified_2026-12-07.md)
- [1103-shotdiff_vs_community_2026-12-07.md](_archive/1103-shotdiff_vs_community_2026-12-07.md)
- [1104-shot_baseline_gate_2026-12-07.md](_archive/1104-shot_baseline_gate_2026-12-07.md)
- [1105-screenshot_readout_tuning_2026-12-07.md](_archive/1105-screenshot_readout_tuning_2026-12-07.md)
- [1107-viewcompare_ref_selection_and_facing_2026-12-07.md](_archive/1107-viewcompare_ref_selection_and_facing_2026-12-07.md)
- [1121-view_selfcheck_gate_2026-12-07.md](_archive/1121-view_selfcheck_gate_2026-12-07.md)
- [1122-view_selfcheck_multiasset_2026-12-07.md](_archive/1122-view_selfcheck_multiasset_2026-12-07.md)
- [2026-12-09-deliver_shots_auto.md](_archive/2026-12-09-deliver_shots_auto.md)

## 原件索引（`_archive/`，保号留档）
- [`2026-12-07-deepseek_skin_baseline.md`](_archive/2026-12-07-deepseek_skin_baseline.md)
- [`2026-12-07-intake_ledger_doctor_limb_leak.md`](_archive/2026-12-07-intake_ledger_doctor_limb_leak.md)
- [`2026-12-07-visual_proof_and_view_selfcheck.md`](_archive/2026-12-07-visual_proof_and_view_selfcheck.md)
