# ADR-010 · 交付物定为 VRM（1.0 容器 + 标准骨名），GLB 降为中间件

| 项 | 值 |
|---|---|
| 状态 | **已定（2026-12-10，用户定调）**：「记录交付物为 vrm」——对外交付件统一为 `.vrm`，方向按 VRChat 链（Tripo 绑骨 → 人形骨架 → 权重转移 → 骨链 → VRM → 引擎）走 |
| 影响 | 交付腿扩展名（`.glb` → `.vrm`）、`vrm_inject`（由「可选加扩展」升为交付必经步）、`rig_names`（补 VRM 族与手指/spine/chest/neck/shoulder）、台账与指针的扩展名统计、`docs/002` §九 格式三腿 |
| 类别 | 交付格式决策（出去的文件长什么样），不是生成侧质量 |
| 出处 | `ADR-001`（S6 走 VRM 1.0，深度=中）；`ADR-009`（骨架来源）；`_rigcheck/vrm/vrm_inject.py`（已落库，`run.py vrm`）；教程《从角色设定图到 VRChat 游戏模型②》（yuuki64，2026-12-09） |

## 一、背景：这条线其实已经走了一半，卡在「名字」不在「容器」

| 事实 | 读数 / 出处 |
|---|---|
| 终产物格式早在 2026-12-02 就定成 VRM 1.0 | `ADR-001`：骨名映射 + 基础 morph，深度=中 |
| 注入工具已落库并带退出码闸门 | `vrm/vrm_inject.py`：15 必需骨全覆盖才写文件，缺骨退 1、不写半成品 |
| 但它输出的是 `--out x.glb`，交付件扩展名仍 `.glb` | 用法行；`docs/016` 索引里 `vrm_inject` 归在「GLB → VRM 注入」，不是交付腿 |
| 规范细节已核对过 | VRM 1.0 扩展名是 `VRMC_vrm`（非 `VRMC_humanoid`）；必需 15 骨 = hips/spine/head + 每侧 upperArm/lowerArm/hand/upperLeg/lowerLeg/foot；chest/neck/手指/twist 在 1.0 可选、0.x 必需 |
| 骨名侧只认两套族 | `rig/rig_names.py`：9 个语义族 × {Rigify `DEF-*`, mixamo `mixamorig:*`}；VRM 的 `J_Bip_*` 族、手指、`spine/chest/neck/shoulder` 均未进 |
| 朝向基准已经是 VRM 的 | `tools/geometry/facing.py`：facing=+Y(Blender) = −Z(引擎，VRM 0.x)，2026-11-30 定 |
| 但注入对交付件是 **0/15**：只试 `DEF-` 前缀，交付件实为 mixamorig 系 | 2026-12-10 实测「常陆茉子-制服-绑定-v2.glb」当场 15/15 全缺；同批修好后 **15/15、22 根 VRM 骨**、`.vrm` 2.92 MB |
| 语义反推不能跨族 | Rigify 的 hips 落在 `DEF-spine`，mixamo 骨盆叫 `mixamorig:Hips`——按 def_suffix 反推会把 hips 错绑到 Spine，故 mixamo 表按 VRM 语义名单独列 |

所以「交付物是 VRM」不是换容器，是把已经注入好的那份文件**正名为交付件**，并把骨名那一层补齐——教程第 2 步「改顶点组名字改成对应名字」和第 8 步「Rig=Humanoid 全绿」，本质上都是「骨名对照表有没有」这一个问题。

## 二、选项

| 选项 | 做法 | 代价 | 收益 |
|---|---|---|---|
| **A（旧）** 交付 `.glb` + 内含 `VRMC_vrm` | 现状：文件叫 .glb，VRM 扩展只是「加了」 | 对外交付物认不出是 VRM；进 Unity 要手工改 Rig 类型；每台消费端都要重答「这是不是 VRM」 | 探针/索引/指针零改动 |
| **B（定案）** 交付 `.vrm`，`.glb` 作中间件 | `vrm_inject` 直接写 `.vrm`；交付腿只出 .vrm；舞台中间件仍是 .glb | 探针与索引要认 `.vrm` 扩展名（解析层不动，仍是 glTF 二进制）；现有 8 件已交付件要补转 | 一份文件同时被 VRChat / VRM 生态 / Unity 认；骨名映射成为交付门槛而不是可选项 |

**进 VRChat 的链路要写明确**（此前只写「引擎」二字，含混）：

`.vrm` → UniVRM 导入 Unity 工程 → Rig 设 Humanoid、Configure 全绿 → 加 VRC Avatar Descriptor（视角/Viseme）+ 发裙发骨链的 PhysBone → SDK `Build & Test` 本地验证 → `Build & Publish` 上传。

VRM **不省这一步**，省的是「配 Humanoid 时逐骨对名」——humanBones 已经在文件里，UniVRM 读得到。反过来说，若走 FBX 直入 Unity，那一步必须手工对 15 骨，且没有 meta/表情预设可继承。骨名五套体系（VRM 1.0 / VRM 0.x / Unity `HumanBodyBones` / mixamo / Rigify）的对照见 [`docs/1070`](../_archive/1070-骨名四表对照.md)。

**关键不变量**：VRM 1.0 就是 glTF 二进制容器，`glb_probe` 解析的是同一套 JSON + BIN 块。所以「数值只认 GLB」这条 AGENTS 硬规矩**不被打破**——它约束的是「量在导出件上，不在 .blend 视口」，`.vrm` 正是导出件。要改的只是文件名白名单，不是读数口径。

## 三、验收口径（拍板后跑这些，看这些数）

1. `python _rigcheck/run.py vrm <in.glb> --out <件>.vrm --name <名>` 退出码 **0**（15 必需骨全覆盖；缺骨退 1 且不写文件）。
2. `python _rigcheck/glb/glb_probe.py --glb <件>.vrm --poses` 读数与注入前逐毫一致（`002` §十 第 1 条：改名不改权重）。
3. `python _rigcheck/run.py status` / 指针统计里，交付腿计数落在 `.vrm`，`.glb` 落中间件。
4. 骨名覆盖率读数：拿一份标准 VRM 0.x 骨架与 Tripo 41 骨件各跑 `rig_names.resolver`，看 15 必需骨命中 n/15——这条决定教程第 2 步会不会卡。

## 四、梯次（按依赖排，不并行跳步）

1. **记录**（本 ADR）：口径先落在决策层，其余按它对齐。
2. **探针认扩展名**：`glb_probe` / `status_scan` / 指针的 `.glb` 白名单扩成 `{.glb, .vrm}`，加一条快照测试（同一文件换名读数逐毫一致）。
3. **骨名族补齐**：`rig_names.FAMILIES` 加 `J_Bip_C_*` / `J_Bip_L_*` / `J_Bip_R_*`（VRM 0.x 参考骨架）与手指族（thumb/index/middle/ring/little × 近远末），补 spine/chest/neck/shoulder。
4. **交付腿切换**：`vrm_inject` 输出 .vrm 并进 `DELIVER_CHAIN`；8 件已交付件批量转，逐件过 §三 的 1–3 条。
5. **台账对齐**：台账与索引按 .vrm 记账（`P0 链弯台账` 第一块 15 行的交付列同步）。

## 五、待决

- **现有 8 件**（`ADR-001` 记的 S6 交付件）是「原地转 .vrm 并保留 .glb 副本」，还是「只留 .vrm」——留副本多一份漂移风险，只留 .vrm 则中间件要重新生成一次。**谁回答**：用户，在梯次 4 开跑前。
- **VRM 0.x 还是 1.0**：`ADR-001` 定的是 1.0，但 VRChat 侧实际消费 Humanoid 映射，两者都吃；教程与 BOOTH 素体多为 0.x（`J_Bip_*`）。是否双出（1.0 主 + 0.x 备）**谁回答**：用户，梯次 3 完成后看覆盖率再定。
