# 731 · VRM 样板步骤3 实测：贴图型表情三条通道全堵 + 交付件复核

> 一句话：莲 VRM 样板的「贴图型表情」（ADR-001 定调）实测三条 VRM 原生通道全走不通——碎壳脸无连续眼睑可做几何 morph、单材质碎岛图集无第二格可 UV 平移、材质色绑不改纹理；交付口径收为 humanoid-only（expressions 是 spec 可选段），表情回生成端局部重绘。
> 服役：现役
> 来源：ADR-001 定调（2026-12-02）S6 垂直样板莲 · 步骤3/4 实测
> 状态：已收口（步骤4 交付件探针逐毫一致；步骤3 判负留证据，余项开下一轮）

## 一、预检三行（AGENTS「试验前预检」）

1. **工具前提**：VRM 1.0 `expressions` 三条绑定通道——`morphTargetBinds`（几何形状键，前提=脸是连续可 K 的网格）、
   `textureTransformBinds`（按**材质**整体平移 UV/scale，前提=图集里有表情格且目标部件材质独立）、
   `materialColorBinds`（改材质颜色，前提=表情靠颜色区分）。
2. **莲差在哪**：三条前提逐条不符（下节实测）。且 ADR-001 定调写的前提「头是**贴图面片**不是几何五官」**实测不成立**——
   脸是几何凸出的（眼球前凸可见），但为 Tripo 碎壳几何。
3. **验证口径**：morph 路线成败看眼周壳连通性（`glb_probe` 之外用纯 Python union-find 数壳）；
   交付件成败看 `lian_tri_atlas_vrm.glb` 探针数字与图集版指针件逐毫一致（ADR-001 §影响面「映射不改权重」口径）。

## 二、三条通道实测判负

### ① 几何 morphTarget：碎壳脸，无连续眼睑

纯 Python 对交付 GLB 数连通壳（union-find over indices）：

| 口径 | 读数 |
|---|---|
| 全网格连通壳 | **6,721**（54,577 顶点 / 48,248 面） |
| 头部区域（y>0.82）涉及壳 | **2,463** |
| 头部最大壳 | 仅 337 点 |
| 眼周 3cm 邻域 | 约 220 顶点散在 **36–38 个壳**，最大壳占 41 点 |

- blink/口型 morph 需要眼睑/嘴唇是**一块连续可形变的网格**；莲眼周碎成 36+ 壳，K 形状键等于对 36 块碎片各 K——
  必然穿模/撕裂，且**已绑权重的件禁止焊**（AGENTS 硬规矩：耀星 Body 共位点全跨壳体、权重差 p99 1.0，焊=强行同步变形→撕）。
- 正撞 `docs/721` 碎壳脸死路（茉子 v3 实测 1,568 壳=岛数、脸=左右两片+几十三角碎壳穿插）；莲 6,721 壳更碎。
- 对照 `docs/012`：120 形态键路线的前提是「有映射头模/参数化脸」，我们两者皆无。

### ② textureTransformBinds（UV 平移）：单材质 + 无表情格

- **单材质**：交付件 1 mesh / 1 primitive / **1 material**（`atlas_mat`，ADR-002 图集版正是为 draw call 103→1 才合并）。
  VRM 的 textureTransform 绑在**材质**上，平移 = 全身 UV 一起动，脸/身/手无一幸免——与「只换表情」自相矛盾。
- **无表情格**：图集（4096×4096）是 Tripo Smart UV 自动打包的碎岛网格（6,549 岛），
  读图确认**只有一张中性脸**，没有 VRoid 式「闭眼/微笑/腮红」并排格。
  UV 平移只能挪到图集里**已存在**的另一块，莲图集里没有第二块脸可指。
- 要造表情格 = 回生成端局部重绘闭眼/表情变体 → 重打包 UV → 重烘图集，非本地脚本可补（**表情格是贴图内容，不是 UV 布局**；缺 UV 的单网格另可走 S3.5a 网页 Smart UV，Save 后导出带 UV 件——这与「造表情格」是两回事）。

### ③ materialColorBinds：改色不改纹理

只动 baseColor/shade/rim/outline 颜色，无法切换眼睛开闭或嘴型。对「blink + 7 表情」无实质贡献。

## 三、定调前提修正

ADR-001 §定调写「morph：贴图型表情（现有头是贴图面片不是几何五官）」——**「贴图面片」不成立**：
`mesh_render.py` 渲脸部正视图（`.work/vrm/lian_face_front.png`）显示眼球几何凸出，是**几何碎壳脸**。
定调真正想表达的「脸靠纹理表达、非可 K 五官」方向没错，但据此选「贴图型」通道的前提（存在表情格/独立脸部材质）不成立。

## 四、步骤4 交付件验证（通过）

**交付件**：`永不枯萎的世界与终焉之花-莲/绑定成品/lian_tri_atlas_vrm.glb`
（`run.py vrm lian_tri_atlas_animated.glb --out …/lian_tri_atlas_vrm.glb --name 莲`，52 骨 / 15 必需全覆盖）

**探针复核**（`blender -b` 导入重跑，同机串行；口径 `docs/194` §一）：

| 探针 | 图集版指针件 | VRM 交付件 | 一致？ |
|---|---|---|---|
| deform poses_run | 438 | 438 | ✓ |
| deform failed（超线姿态） | 141 | 141 | ✓ |
| deform peak mm | 268.47 | 268.47 | ✓ |
| deform over_total | 13037 | 13037 | ✓ |
| deform worst0 指纹 | DEF-spine Z 268.47 823 | DEF-spine Z 268.47 823 | ✓ |
| anim poses_run | 88 | 88 | ✓ |
| anim 5 动作逐条 peak/over/frames | 全同 | 全同 | ✓ |

读数：`_rigcheck/reports/defect/永不枯萎的世界与终焉之花-莲/lian_vrm_deliv_{deform,anim}.json`。
**结论**：VRM 注入不改几何/蒙皮/动画，验收口径通过（ADR-001 §影响面「映射完重导 GLB 重跑探针数字应一致」）。

## 五、收口口径与余项

- **样板交付 = humanoid-only VRM 1.0**：`expressions` 是 spec **可选段**（vrm-c README：humanoid/meta required，
  expressions/lookAt/firstPerson optional），缺它仍是合法 VRM 1.0，引擎正常加载（`docs/733` 实测坐实；
  注意「正常加载」的前提是 meta 合规——首版 licenseUrl 用 0.x 地址被 three-vrm 抛错拒载，同文）。
- **表情判负回生成端**：blink + 7 表情需要生成端出「带表情格 + 脸部独立材质」的网格，本地不硬做（AGENTS：贴图边生成端解决）。
  这与 `docs/721`「碎壳脸只能回生成端局部重绘」同结论。
- **R33-F3（状态语义拆分）**：莲 VRM 件到「humanoid 就绪、表情未做」，是 `ENGINE_READY` 档的活样本——
  但整档拆分需用户拍板（五态方案见台账 R33-F3 计划），本文只提供证据不代拍。
- **下一步入口**（12-02 晚已执行）：three-vrm 无头引擎实测完成 → `docs/733`（E1–E7 全绿、retarget 17/17 活、
  licenseUrl 坑修复）。VRChat/VSeeFace 的 GUI 端验证仍挂起（本机无 GUI 通道，判据已由 three-vrm 代跑）。
  表情另开一轮（生成端局部重绘闭眼/表情变体 → 重烘图集 → `vrm_inject` 补 expressions）。

## 六、相关

- `docs/728`（vrm_inject 工具与 spec 核对）、ADR-001（定调）、ADR-002（莲图集翻指针）
- `docs/721`（碎壳脸死路，本件再复现）、`docs/012`（120 形态键路线前提）、`docs/194` §一（探针四数口径）
