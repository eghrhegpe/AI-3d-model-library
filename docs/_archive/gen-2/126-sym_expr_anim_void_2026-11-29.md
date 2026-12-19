# sym 交付件表情动画真空（2026-11-29 诊断存档，**问题已修复，见下方状态栏**）

> 一句话：sym 交付件表情动画真空（诊断存档，问题已修复，见 `133`/`134`/`135`）
> 服役：证据
> 来源：本机实跑（交付 GLB 逐帧）
> 状态：11-29
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

> **⚠️ 状态更新（2026-11-29 晚）**：本文的**诊断结论仍然有效且仍是本仓库的机制教材**
> （`COPY_TRANSFORMS` 覆盖 `DEF-*` 曲线 → 交付 GLB 里动作恒定），但**「四件 sym 的 afraid/angry 是空的」
> 这条状态已作废**：
>
> - `133` 落地了**常量动作闸门**（把这种「写进 GLB 但全通道恒定」的动作自动判死）；
> - `134` **修掉了三件**（芳乃 / 丛雨 / 芦花）的 `retarget` 段——形变 0.00 → 19.44 / 94.21 / 18.82 mm；
> - `135` **补齐到全 8 件**，每件 5 段动作面（`afraid/agree/angry_01/idle/walk_cycle`）。
>
> 当前指针件的实读（`glb_anim_peek`，纯 Python 直读 GLB）：
> 四件 sym 指针件均 **ANIMS=5**，`afraid_retarget` / `angry_01_retarget` 各 **219 通道**，
> 覆盖到 DEF-* 全链（不再是当初那条只写 22 根 DEF 骨的 88 条 fcurve）。
>
> **本文保留**：① 根因机制（重定向目标骨架与重建后 Rigify 架的控制权不匹配）；
> ② 已排除的假因清单；③ 为什么 idle/walk 当时没事——这三条是**同类问题的排查模板**，
> 下次再见到「GLB 里动画恒定」直接照着本文的复现链走。
> 修法与现状见 `133`/`134`/`135`。

## 一句话（**已过时，留档当时状态**）

四件 sym 交付件（芳乃/小春/丛雨/芦花）的 `afraid/angry` 动作**在交付 GLB 里是空的**——
曲线写到了 Rigify 的 `DEF-*` 骨上，被 `COPY_TRANSFORMS`（influence=1.0，拉 tweak 链）整帧覆盖。
`anim_probe` 读到的 `0.00mm` 不是测量造假，是**交付现实**：恐惧/愤怒动画真没形变。
idle/walk 正常，因为它们走 FK 控制骨（约束的源），不被覆盖。

## 复现链（芳乃 sym blend 实测，四件全同）

1. `afraid_retarget` 88 条 fcurve，全指向 **22 根 `DEF-*` 骨**（spine/thigh/shin/foot/toe/
   upper_arm/forearm/hand/shoulder 左右 + spine.006）。
2. 这些 DEF 骨挂着 `COPY_TRANSFORMS → tweak_*`（influence=1.0）——Rigify 交付架的标准接法。
3. fcurve 直灌 DEF 骨 → 约束每帧把它盖回 tweak 链姿态 → **DEF 不动 → mesh 边长恒 0**。
   实测：关掉这些 COPY_TRANSFORMS（influence→0）后 afraid 立刻读到 **106.40mm**（原 0.00）。
4. `idle`（5 骨）/`walk`（7 骨）写的是 FK 控制骨（`chest/hips/upper_arm_fk.L/spine_fk...`），
   它们是约束的**源**、不被覆盖，所以正常出数（1.41/5.49mm）。

## 范围扫描（四件 sym_animated.blend，绑定成品目录）

| 资产 | 骨架 | 表情动作 | DEF骨 | 被CT覆盖 |
|---|---|---|---|---|
| 丛雨 | Congyu_Rig | angry_01_retarget | 22 | 20 |
| 芳乃 | RIG-Fangnai_Sym_Rig | afraid_retarget | 22 | 20 |
| 小春 | Koharu_Sym_Rig | afraid_retarget | 22 | 20 |
| 芦花 | Luhua_Rig | afraid_retarget | 22 | 20 |

idle/walk 全部 `DEF骨=0 被CT覆盖=0`（安全）。**只有表情动作中招**。

## 根因在重定向（不是测量）

`rtt_tripo.py`（docs/115）按 `map.json` 把源动画键到 `tgt_bone`。四件的 map 把表情动作
目标写成了 DEF 骨；而 idle/walk 是 `anim_luhua.py` 移植的（天然写 FK 控制骨）。
所以是**重定向目标骨架和重建后 Rigify 架的控制权不匹配**——表情该写 FK 控制骨，
却写到了被约束覆盖的 DEF 骨。

## 已排除的假因（别再查）

- **slot 名不匹配**：slot 全是 `OBMatsuri_Rig`（重定向链残留源名），tripo 版 slot 一样
  却能读到 16.42mm → slot 名不影响 NLA strip 播放。
- **rest 基线错**：bind pose 与 frame0 evaluated 完全一致（顶点位移 0.00mm）。
- **NLA 没驱动**：pose 骨确被驱动（500/501 移动，max basis 偏移 0.96rad≈55°），mesh 也动
  （顶点位移 35mm），只是**刚性移动不形变**（边长不变）。
- **5.x data_path 格式**：三个动作格式相同（`pose.bones["X"]...`），非区分项。

## 修法（两条，都不需外部源文件——源 FBX/GLB 多已不在盘）

- **原地转移（推荐，不依赖丢掉的源文件）**：DEF 曲线本身编码了正确动作
  （峰值角 100~152°，只是被约束压死）。把「DEF 骨被压制的位移差量」搬到对应 FK 控制骨。
- **修 rtt_tripo.py**（治本，防新件再犯）：把 map 的 DEF 目标解析到对应 FK 控制骨。
  每根动画 DEF 骨都有干净 FK 对应（芳乃实测：spine→spine_fk、thigh.L→thigh_fk.L、
  upper_arm.L→upper_arm_fk.L、shoulder.L→shoulder.L）。

## 下一步（待文件夹整理完，脚本路径可能失效需先核对）

1. **最小化验证**：`/tmp/driver_detect.py`（旋转测试：逐个旋转候选控制骨，看谁真驱动 DEF 骨）
   ——2816 次评估太慢卡住，缩到单骨+少量候选先验通。
2. 解析规则**不靠命名硬编码**，靠旋转测试经验检测（符合本项目「检测优于硬编码」纪律）。
3. 补测量护栏：`anim_probe` 识别「fcurve 在 DEF 骨 + 该骨 COPY_TRANSFORMS influence≥0.99」
   → 报警，避免把假空当干净。
4. 四件表情重跑/转移 → 固化真值 + 回填 asset.json known_limits + 补 docs/116。

工具存档：`_rigcheck/nla_diag.py`（dump NLA 结构，5.x 走 layer→strip→channelbag 读 fcurve）。
注意：本项目主指标见 `docs/001` §76「判据口径」，动作闸门读 `anim_probe` 逐边跨帧最坏增量
（2026-11-29 已回填）。

---

## ✅ 修法已验证成功（2026-11-29 续作）

**驱动链确认**（芳乃 sym blend 旋转测试，baseline 干净 0.00mm）：
- `COPY_TRANSFORMS subtarget` = `tweak_*` 控制骨，转它 30° = 14.81mm。
- 完整链 **FK 控制骨 → tweak → DEF**：转 `spine_fk` 30° = 15.06mm。
- 22 根动画 DEF 骨，20 根有 COPY_TRANSFORMS（DEF-shoulder.L/R 无，保留原位）。
- 映射（DEF → CT subtarget）：spine→tweak_spine、thigh.L→thigh_tweak.L、
  upper_arm.L→upper_arm_tweak.L、toe.L→ORG-toe.L（二层）等。

**修法**：把表情曲线从 DEF 骨搬到 COPY_TRANSFORMS subtarget 控制骨（原地转移，不依赖丢掉的源 FBX）。
DEF 曲线本身编码了正确动作，只是被约束压死；搬到 subtarget 后经同一约束正常驱动 DEF 骨。

**验证结果（芳乃 trial，`docs/126` 附属目录 `_exprfix/`）**：
| 动作 | 修前(交付件) | 修后(blend) | 修后(GLB 导出) |
|---|---|---|---|
| afraid_retarget | **0.00mm** | **61.70mm** (1152边>gate) | **59.24mm** (1458边>gate) |
| idle | 1.41mm | 1.40mm | 1.40mm |
| walk_cycle | 5.49mm | 3.49mm | 3.46mm |

gate=9mm（身高1.001m×0.9%）。**GLB 导出后形变保留（59.24mm）**——修法在交付 GLB 层面成立。

**工具存档**：
- 试运行脚本：`千恋万花-朝武芳乃/.work/tripo_redo/_exprfix/fix_expr_trial.py`
  （搬 DEF→subtarget 曲线，备份原 DEF 曲线到 `_def_curve_snapshot.json`）
- 试运行 GLB：`_exprfix/fangnai_exprfix_trial.glb`（修后）vs `_exprfix/fangnai_sym_animated_original.glb`（原始备份）
- 试运行 blend：`_exprfix/fangnai_exprfix_trial.blend`
- 原始 GLB 备份：`_exprfix/fangnai_sym_animated_original.glb`（sha256 前缀 b9d896a9a681d734）
- glb_probe --probe anim：GLB 层面验证形变

**下一步（固化）**：
1. 把修法收敛到公共脚本（`_rigcheck/tripo/tripo_move_to_sym.py` 后置修复，或新建 `legacy/tripo_expr_fix.py`）。
2. 对四件全部应用：丛雨（angry）、芳乃（afraid）、小春（afraid）、芦花（afraid）。
3. 固化 GLB + 回填 asset.json known_limits + 补 docs/116。
