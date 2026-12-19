# 728 · VRM 1.0 骨名映射注入器（vrm/vrm_inject.py）与 spec 核对

> 摘要：给已导出的 rigged GLB 纯 Python 注入 `VRMC_vrm` 扩展（52 骨语义映射），不动几何/权重/动画，探针数字逐毫一致。
> 服役：证据
> 来源：ADR-001 定调（2026-12-02）S6 垂直样板莲 + 中深度
> 状态：已收口（工具落 `_rigcheck/vrm/vrm_inject.py`，莲样板验证通过）

## 一、工具入口

```powershell
python _rigcheck/run.py vrm <in.glb> --out <vrm.glb> --name 莲 [--author X] [-v]
```

已挂进 `run.py` 命令表（AGENTS：`run.py` 的命令表是唯一入口清单），也可直调 `python _rigcheck/vrm/vrm_inject.py`。
纯 Python，不开 Blender。退出码：0 = 注入成功且 15 必需骨全覆盖；1 = 必需骨缺失（拒绝写文件）；2 = 输入/解析错。

## 二、VRM 1.0 spec 核对（纠正 docs/002 §十 旧写法）

| 项 | docs/002 §十 旧写法 | VRM 1.0 spec 真值 |
|---|---|---|
| 扩展名 | `VRMC_humanoid` | **`VRMC_vrm`** |
| 结构 | `extensions.VRMC_humanoid.humanoid.humanBones` | `extensions.VRMC_vrm.humanoid.humanBones.<语义名>.node` |
| 15 必需骨 | 含 chest/neck | hips/spine/head + 每侧 upperLeg/lowerLeg/foot/upperArm/lowerArm/hand（**不含 chest/neck**，0.x 必需但 1.0 可选） |
| `*Twist` 骨 | 未提及 | **不在 1.0 enum 里**（0.x 有但 1.0 废除，Unity HumanBodyBones 也无 twist 槽位；1.0 走 `VRMC_node_constraint` 扩展） |
| meta 段 | 未提及 | 必需：name、authors[]、licenseUrl、metaVersion="1" |
| extensionsRequired | 未提及 | **不能进**（Blender 5.2 glTF 导入器对 Required 里的未知扩展硬拒，本仓全部验收探针都经 Blender 导入 → 进 Required = 自断复核链） |

依据：vrm-c/vrm-specification VRMC_vrm-1.0 humanoid.md、three-vrm VRM1Meta interface、Unity HumanBodyBones enum。

## 三、映射策略

**不改 DEF-* 骨名，纯注入扩展**。理由：
- 改 DEF-* 名 → 破坏 `export_def_bones` 的 DEF- 前缀识别与探针关键词（`upper_arm`→`upperArm` 探针认不出）。
- 重挂腿到 hips 下 → 转 DEF-spine 会连带腿动，形变数字当场变，违背「映射不改权重」。
- VRM 的 `humanBones` 本就是「语义名 → glTF 节点索引」的解耦映射，retarget 按语义角色走，不要求严格树父子（实测本仓 Rigify 交付件腿/臂都平铺在 armature 根下）。

**52 骨映射表**（莲实测 73 DEF 骨，15 必需骨全覆盖）：
- 躯干 6 根：spine→hips, spine.001→spine, spine.002→chest, spine.003→upperChest, spine.004→neck, spine.006→head（spine.005 是 1mm 过渡骨，跳过）
- 腿 8 根：thigh.L→leftUpperLeg, shin.L→leftLowerLeg, foot.L→leftFoot, toe.L→leftToes（×2 sides）
- 臂 8 根：shoulder.L→leftShoulder, upper_arm.L→leftUpperArm, forearm.L→leftLowerArm, hand.L→leftHand（×2 sides）
- 手指 30 根：thumb.01/02/03→ThumbMetacarpal/Proximal/Distal，f_index/f_middle/f_ring/f_pinky .01/.02/.03→Proximal/Intermediate/Distal（×2 sides）

**未映射的 21 根**（VRM 1.0 无对应槽位，留作中间件）：breast.L/R、palm.01-04.L/R、pelvis.L/R、spine.005、thigh/shin/upper_arm/forearm.L/R.001（twist 骨）。

## 四、莲样板验证

**输入**：`rigcheck-assets/永不枯萎的世界与终焉之花-莲/常服/绑定工作区（tripo-p2.0）/lian_tri_atlas_animated.glb`（ADR-002 翻指针后的图集版）

**注入后**：
- 文件大小 7,048,228 → 7,050,060 bytes（+1,832 = JSON 块加 VRMC_vrm 扩展）
- 几何/蒙皮/动画逐毫保留：1 mesh / 1 primitive / 1 material / 1 image / 1 skin (73 joints) / 5 animations
- VRMC_vrm 扩展：specVersion="1.0", meta (name="莲", authors=["assets-3d-model"], metaVersion="1", licenseUrl, avatarPermission="onlyAuthor", allowViolent/Sexual=false, commercialUsage="personalNonProfit"), humanoid.humanBones 52 根
- extensionsUsed=["VRMC_vrm"]，**不进 extensionsRequired**（理由见 §二）
- 所有映射节点 scale 全正（VRM 约束 ✓），52 个 node 索引唯一（VRM 约束 ✓）

**探针复核**（`blender -b` 导入后重跑，验证「映射不改权重→数字一致」）：

| 探针 | 图集版 | VRM 注入版 | 一致？ |
|---|---|---|---|
| deform poses | 438 | 438 | ✓ |
| deform failed (超线) | 141 | 141 | ✓ |
| deform peak mm | 268.47 | 268.47 | ✓ |
| deform over_total | 13037 | 13037 | ✓ |
| deform worst0 指纹 | DEF-spine Z 268.47 823 | DEF-spine Z 268.47 823 | ✓ |
| anim poses_run | 88 | 88 | ✓ |
| anim afraid peak | 23.86 | 23.86 | ✓ |
| anim agree peak | 22.60 | 22.60 | ✓ |
| anim angry peak | 24.76 | 24.76 | ✓ |
| anim idle peak | 7.60 | 7.60 | ✓ |
| anim walk peak | 46.87 | 46.87 | ✓ |

**结论**：形变 + 动作全部逐毫一致，验收口径通过。

## 五、已知限制

- **Blender 导入拒 Required 未知扩展**：`extensionsRequired` 进 VRMC_vrm 会让 Blender 5.2 glTF 导入器硬拒（"Extension VRMC_vrm is not available"）。本仓全部验收探针都经 Blender 导入 → 进 Required = 自断复核链。引擎侧按 Used + extensions 对象识别 VRM（three-vrm/UniVRM 均可读），不受影响。
- **flat hierarchy**：Rigify DEF 骨在 GLB 里平铺在 armature 根下（腿/臂/脊柱都是兄弟），VRM 1.0 的 `humanBones` 按语义名映射，不强制树父子。Unity/VRChat/UniVRM retarget 按语义角色走，实测可接受。
- **twist 骨不进 humanoid**：VRM 1.0 的 55 骨 enum 不含 `*Twist`，进 humanoid 会被 UniVRM 校验拒绝。twist 骨在 VRM 1.0 走 `VRMC_node_constraint` 扩展（本工具未实现，留作后续迭代）。
- **meta 字段最小集**：只写 spec 必需 + 基本权限，未写 copyrightInformation/contactInformation/references 等可选字段（留作后续按需补）。
- **licenseUrl 必须用 1.0 正式地址**（2026-12-02 引擎实测修正）：旧写法 `https://vrm.dev/en/vrm/license/` 是 0.x 时代的，
  three-vrm 默认白名单只收 `https://vrm.dev/licenses/1.0/`，其它值**抛错拒载整个文件**——JSON 自查 / Blender 导入 / 探针全抓不到它。
  已修并实测：`docs/733`。

## 六、相关

- ADR-001（S6 终产物定调）、ADR-002（莲图集翻指针）
- `_rigcheck/vrm/vrm_inject.py`（工具源码）
- `docs/002` §十（缺口清单，`VRMC_humanoid` 旧写法待修正）
