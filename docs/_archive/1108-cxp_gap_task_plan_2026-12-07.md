# 1108 · 借 CXP 流程补我们缺的两层：可分配任务单（2026-12-07）

> 摘要：拿 `cxp-character-forge` 的 8 步与我们 `run.py stages` 逐条对完，**差距不在工具数量，在「顺序前置」与「表情网络 / 物理」两层**；本单把缺口切成 6 个可独立分派的任务，每项带验收线与冲突风险。
> 服役：证据
> 来源：2026-12-07 用户「开始换家得了」（附 CXP 简介与仓库地址）
> 状态：2026-12-07 立项；**2026-12-08 复核**：T2/T4 已收口（`test_split_gate` 16/16、`test_glb_morph` 10/10）；**T1 完成**（烟测前置 + `blend_sha` 落账 + `rig_task` 同件指纹比对，见 `docs/2026-12-08-joint_source_and_motion_fingerprint.md`）；T3 判据表 + 壳审计已落（`docs/1112`/`1120`，Tripo 四组待积分）；T5 调研收口（`docs/1114`，Houdini 未验）；**T6 完成**（2026-12-08 口径修正 + `--cel` 最小切片落地：茉子 1024 中位 18.88s / 灰模 12.15s = 1.55×，产物 `acceptance=false`，见 `_rigcheck/reports/cel_preview_timing_2026-12-08.md`）
> 提交出处：T1/T2/T5 的代码随 `_rigcheck` 的 `c18e43d`（56 文件 / +6280 行，标题为「docs: 引用 docs/1137」）一并落入——该提交不含 T 项字样，按任务名回查会漏；历史上不拆，此处留档。

## 一、先摆事实（同一口径，两件资产）

| 读数 | DeepSeek 4K Lite（CXP 同族路线成品） | 朝武芳乃·私服 4K（我们） | 口径 |
|---|---|---|---|
| 形变 p99 / gate | **0.48**（4.27 mm @ 8.91） | **0.66**（5.95 mm @ 9.0） | `glb_probe --probe deform`，tool_rev 2026-12-06c |
| 失败姿态 | 63/402（16%） | 115/438（26%） | 同上 |
| 形态键（表情网络） | **60+ 键**：`EA_*` 眼/眉、`OD_*` 口型 25 键（含舌与口腔）、`QC_*`、`AP_*` | **0**（探针 PASS 只因预期清单为空） | `glb_morph_peek` |
| 骨架 | 67 骨（Mixamo 命名），40 网格 | 73 骨（DEF-），单件 | GLB JSON |

结论：**蒙皮精度只差 1.4 倍，表情网络差「有/无」**。这就是「五个 deepseek 啃不下来」的真身——不是骨架不会绑，是表情与物理这两层没建起来。

## 二、8 步对照（CXP 路线 vs 本仓现状）

| CXP 步 | 本仓对应 | 现状 | 缺口 |
|---|---|---|---|
| 1 设定图同姿同尺度 | `ref_audit` / `normalize_views` | 有 | — |
| 2 头身整体一次生成、不抽卡 | `gen3d_drive` / `genintake` | 有工具 | **纪律未固化**（仍会分开抽卡） |
| 3 灰模 + 当场试拆，拆不开就重出 | `splitgate` + `part_peek` | 有闸 | **无「退回重生成」出口** |
| 4 快绑 + 套一段 MMD 动作烟测 | `bind_gate`（含动作抽检） | 有判据 | **位置太晚**（在 U3 之后） |
| 5 分组件重贴图 + 转回 UV | `texture_transfer` | 只有跨拓扑迁移 | **无「每组件选方法」** |
| 6 表情/眼睛/嘴（三缺一不做） | `eyediag` / `glb_morph_peek` | 有眼、有探针 | **无表情网络与口腔** |
| 7 衣发物理（SpringBone / Houdini） | 无 | **空** | 整层缺失 |
| 8 快材质迭代 + 最后精渲 | `shots` / `view_compare` | 有渲染 | 无「快材质」层（灰模看不出贴图污染） |

## 三、任务单（6 项，可并行分派）

### T1 · 动作烟测前置到 U2（P1，0.5 天，纯本仓）✅ 2026-12-07 立项落地 / 2026-12-08 指纹闭环
- **改哪**：`stages`（`BIND_STAGES`）判词位 + `bind_gate` 的动作抽检调用点；把「套一段 MMD 动作看肩肘膝颈」从 U3/U4 移到 U2 绑权之后。
- **验收**：`run.py stages` 文本显示 U2 判词含烟测；`test_bind_gate` 增一条「烟测未跑 → 不得 U3」；既有 `run.py stages --check` 通过。
- **风险**：`run.py` 正被并行会话改写——已确认其工作树干净后再动。
- **已落地**：`bind_gate --json` 增 `motion_smoke{ran,g6,g8,clip,cells}`；`--register` 只认账主件（`files.blend`），副件读数拒绝覆盖主账；`run.py bindgate --register <asset.json>` 把同一块落进 `checks.bindgate`；`rigcheck_util.motion_smoke_ok()` 成为唯一判据，`rig_task` 在「没有动作」分支先问烟测，没跑就停在 U2 绑权；`BIND_STAGES` 的 U2 判词与 U3 入口同步。验收：`stages --check` 一致、`test_bind_gate` 32 项（新增「烟测未跑 → 不得 U3」「G6 FAIL → 不得 U3」）。
- **2026-12-08 指纹闭环**：`motion_smoke_ok(checks, root)` 用账内 `blend`+`blend_sha` 复算当前件；不一致 / 缺指纹 / 件丢失三档一律不放行，`rig_task.card()` 传仓根。`--register` 在 rc∉{0,1}、缺 `--json`、读数没生成时改为明示 `REGISTER_REFUSE`。验收：`test_bind_gate` 41 项、新增 `test_rig_task` 10 项（含「重刷权重后旧 ran 不得放行」端到端）、芳乃现存证据复算一致；细节见 `docs/2026-12-08-joint_source_and_motion_fingerprint.md`。**同日二次补缝**：上一版只在「无动作」分支核烟测，8 件已有动作的资产重刷后旧 `ran` 仍跳 S6；已把检查移到 U2 后公共位置（陈旧即降 U2 短路）、并加账主件 `files.blend` 的归一化比对（仓根 / `rigcheck-dist` / 绝对 / `./` 四种写法），`test_rig_task` 16 项，12 件判定与 HEAD 逐件 diff 无差异；见同文 §七。**第三次（同日）**：整闸 `verdict` 与 `GATE_REV` 没人读、读数缺被测件归属（split/deform），一并补上并把 U1 校正为「只卡绑定前」；`test_rig_task` 32 项，12 件快照改为 S6 5 / U2 绑权 1 / U2 绑骨 6，见同文 §八。

### T2 · splitgate 加「退回重生成」出口（P1，0.5 天）✅ 2026-12-07 已完成
- **改哪**：`split/split_gate.py` 判词枚举加 `SPLIT_FAIL_REGEN`（拆不开/缺面/破洞 → 回生成端改设定图重出），并在终端给一句「别硬拆」。
- **验收**：合成 3 例（粘连/缺面/破洞）各出该判词；`test_split_gate` 增 3 条；`docs/1003` 回退表同步一行。
- **风险**：`docs/1099-split_gate_g4_eyes` 显示并行会话正在改 split_gate，**先对齐再动**。
- **已落地**：`judge()` 增 `topo` 与 `SPLIT_FAIL_REGEN` 判词；`probe_blend` 用 bmesh 计非流形/零面积/边面总数，按占比判（5% / 2%，开放壳不判破洞）；终端打印「别硬拆 → 回生成端」；`rig_task`/`status_scan`/`readout_audit` 已接三档。验收：`test_split_gate` 16/16（新增破洞/粘连/缺面/正常四例），丛雨制服实跑 REGEN、莲常服仍 FAIL。

### T3 · 分组件重贴图选法表（P2，2–3 天，需 Tripo 积分）
- **改哪**：新 `docs/*` 一张「组件 × 方法（Tripo / 投影 / 几何生成 / 平涂）」判据表 + 一件真资产试跑记录；不落代码，先落判据。
  **已落表**：[`1112-component_texture_methods_2026-12-07`](1112-component_texture_methods_2026-12-07.md)（判据表 + 芳乃私服试跑单；试跑待积分）。
- **已完成（2026-12-07，零积分部分）**：[`1120-shell_list_audit_and_slice_2026-12-07`](1120-shell_list_audit_and_slice_2026-12-07.md)
  壳清单 65/65 对账、P1 29,807 面守恒；`shell/shell_slice.py` 按稳定键切出 9 组（P1/P2 过）；
  同时发现 Sxx 在 10 组面数并列上不唯一、P5 按原 1% 口径有三组不过——这两条在试跑前必须先定。
- **验收**：至少 1 件资产按表走完（发/脸/身/配件四组），每组记录选法理由与失败模式；与 `texture_transfer` 的适用边界写清。
- **风险**：消耗 Tripo 积分（外部成本）；CXP 仓库**无 LICENSE**，只能借方法、不能拷脚本。

### T4 · 表情网络审计（P0，1 天，纯离线）
- **改哪**：扩 `glb_morph_peek` 的「预期清单」为三档（眼/口/眉），新增「口腔结构存在性」判据（`OD_*` 族键名 + 口腔网格件）；对自家件跑出覆盖率。
- **验收**：自家件产出 `0/3 档` 报告（现状即证据）；DeepSeek 件产出 `3/3`（当前 60+ 键实测）；`test_glb_morph` 增 4 条。
- **已完成（2026-12-07）**：`glb/glb_morph_peek.py --coverage`（`expression_coverage` 纯函数 + 终端 `EXPR` 行），
  `test_glb_morph` 10/10。实测：DeepSeek `眼 17 / 眉 7 / 口 23，口腔有 → 齐`；
  芳乃·私服 `0 / 0 / 0，口腔无 → 缺 3 档 且无口腔`，而它的结构判读仍是 **PASS**——又一个「结构绿 ≠ 内容齐」。
  未接 `run.py morph`（`run.py` 正被并行改写），走 `python3 _rigcheck/glb/glb_morph_peek.py <glb> --coverage`。
- **风险**：低。唯一要求是别把「有形态键」误读成「表情对」——探针只判结构，不判表演。

### T5 · 物理层可行性（P2，3–5 天，需外部依赖）
- **改哪**：先只做调研 + 最小验证：Charakuru 的 SpringBone 方法能否套到我们 DEF 骨架上（VRM addon 导链），Houdini 侧只记录不实施。
- **验收**：一份「能/不能」结论 + 一条最小裙摆链在 GLB 里可播（`glb_probe` 需识别并跳过物理骨，已有 `VRMC_springBone` 过滤）。
- **风险**：Houdini 授权、VRM addon 版本；很可能结论是「本机做不了，得走云端」。

### T6 · 快材质迭代层（P2，1 天）
- **改哪**：`shots` 现为**三档并列**，不是「灰模 + 一档」：
  - **默认 = EEVEE 带材质**（验收口径，观感/贴图裁定只认它）；
  - **`--fast` = Workbench 灰模**（结构目检，骨架/姿态/穿模）；
  - **`--cel` = cel 预览**（迭代用：四阶硬色阶 + rim；Z 渐变 / 竖丝 / 天使环仅 `hair=true` 才开，默认关）。
- **价值定位（2026-12-08 修正）**：T6 的收益是**色块分区与明暗结构可见**，不是省时间。本批 12 件全是 1 材质，`shot_turnaround` 注释里「EEVEE 单件 64s」的前提在这批资产上不成立——茉子 1024 实测 `--fast` 12.15s、`--cel` 18.88s、默认 EEVEE 27.08s；cel 耗时是 EEVEE 的 0.70×（只少 30%），不足以支撑「快材质层」的说法。详见 `_rigcheck/reports/cel_preview_timing_2026-12-08.md`。
- **验收**：同件同尺寸、只测 1024、热跑三次取中位，`--cel` ≤2× `--fast` 中位；产物落 `reports/shots_cel_*`，manifest **生成时**写死 `acceptance=false`（不靠目录名区分，目录名会被复制粘贴带走、字段不会）；一张 fast/默认/cel 三联并排图。
- **不含**：描边（Freestyle / 反向外壳）不做——改轮廓后 C2/C5 不可比，要做得单开目录另立口径。
- **风险**：cel 的 rim/硬色阶会改变跨视图配色，所以 `--cel` 下**整体跳过** `view_selfcheck`（不做部分降级，避免 ΔE 逻辑混进迭代图），只保留产物存在性/尺寸检查；`--cel` 图不得进入任何验收报告引用。
- **已落地（2026-12-08）**：`_rigcheck/tools/body/cel_shader.py`（四阶 + rim，hair 默认关，纯内存覆盖）；`shot/shot_turnaround.py --cel/--cel-hair`（逐机位侧向主光）；`shotlib.stamp(acceptance=)`；`run.py shots --cel`（默认落 `reports/shots_cel_*`、跳过自检、`CEL_BAD` 硬校验）。验收件茉子 1024 热跑三次中位：灰模 12.15s / cel 18.88s（1.55×）/ EEVEE 27.08s；三联图与 manifest 样例见 `reports/shots_cel_matsuri_tripo_animated/`，计时明细见 `_rigcheck/reports/cel_preview_timing_2026-12-08.md`。描边未做（按要求单开目录才算）。（该件已清理，本结论已转述，料不进库）

## 四、分派建议

| 顺序 | 任务 | 依赖 | 建议给谁 |
|---|---|---|---|
| 1 | T4 表情审计 | 无 | 能独立跑脚本的人，当天可交 |
| 2 | T6 快材质 | 无 | 与 T4 并行 |
| 3 | T1 烟测前置 | 等 run.py 稳定 | 熟悉 stages/bind_gate 的人 |
| 4 | T2 splitgate 出口 | 等 split_gate 并行改动落地 | 同上 |
| 5 | T3 重贴图表 | 需积分 | 有 Tripo 额度的人 |
| 6 | T5 物理 | 需 Houdini/VRM | 最后做，允许「做不了」 |

## 五、边界与纪律

- **不拷代码**：`_external_repos/cxp-character-forge`（`db9f7a2`）无根 LICENSE → 只借方法与顺序，脚本不得进本仓；引用处标 `docs/735`。
- **外部数字 ≠ 本仓读数**：§一 两行是同一探针同一口径实测，可直接引用；CXP 文中的「一次生成、不抽卡」是经验，不是读数。
- **两个并行冲突点**（run.py / split_gate）必须等窗口，不许硬改。
- **编号**：远端 `docs/1099-成品蒙皮闸基线_DeepSeek4K` 与本地未跟踪 `docs/1099-split_gate_g4_eyes` 撞号，合并前必须改一方。
