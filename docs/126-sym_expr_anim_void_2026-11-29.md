# sym 交付件表情动画真空（2026-11-29 诊断存档，未修复）

## 一句话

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
