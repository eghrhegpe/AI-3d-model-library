# 733 · VRM 引擎实测：严格引擎拒收旧 licenseUrl + retarget 通道 17/17 活

> 一句话：拿 three-vrm（严格 VRM 1.0 引擎实现）无头加载莲 VRM 样板件——旧 `licenseUrl`（0.x 地址）被引擎**抛错拒载**而我们自己的 JSON 自查全绿；改 `vrm/vrm_inject.py` 重生成后 E1–E7 全过，humanoid retarget 通道逐骨实测 17/17 跟随。
> 服役：证据
> 来源：本机实跑（`.work/vrm_engine_test/engine_check.mjs`，three-vrm 3.6.1 + three 0.187.0 / Node 24 无头）+ `blender -b` 探针复核
> 状态：已收口（工具已修、件已重生成、指纹已重固化；R33-F3 状态语义仍待用户拍板，本文只给证据）

## 一、预检三行（AGENTS「试验前预检」）

1. **工具前提**：three-vrm 是 VRM 1.0 spec 的严格实现（Unity 之外最严的公开校验器），
   `VRMLoaderPlugin` 加载即跑 meta 许可白名单 + humanoid 骨名解析 + 管线 update。
   本机无 VRChat/VSeeFace（要 GUI），three-vrm 无头跑 Node 是可行替代。
2. **莲差在哪**：交付件是 `vrm/vrm_inject.py` 纯 JSON 块注入的 VRM 1.0；无 expressions（`docs/731` 判负）、
   raw 骨架平铺（`docs/728` §五定案）。两者都预期引擎侧「合法但空」。
3. **验证口径**：E1 解析不抛 / E2 引擎侧 `getBoneNode` 命中数 / E3 `update()` 管线 /
   E4 逐骨 `setNormalizedPose` 后 raw 骨跟随角 / E5 meta+expressions 在引擎侧的样子 / E6 动画 clip 完整。

## 二、头条：JSON 自查过 ≠ 引擎认（licenseUrl 死路）

首轮加载**直接抛错**：

```
VRMMetaLoaderPlugin: The license url "https://vrm.dev/en/vrm/license/" is not accepted
```

- `vrm/vrm_inject.py` 原写的 `https://vrm.dev/en/vrm/license/` 是 **0.x 时代地址**；
  three-vrm 默认 `acceptLicenseUrls` 只收 `https://vrm.dev/licenses/1.0/`
  （见 `@pixiv/three-vrm` 的 `VRMMetaLoaderPlugin._v1Import`），其它值 = 抛错拒载整个文件。
- **我们自己的验证链抓不到它**：JSON 块自查（spec 字段齐不齐）全绿、Blender 导入全绿
  （Blender 不读 VRMC_vrm 内容）、探针全绿——只有严格引擎会在加载第一行就死。
- 已修：`_rigcheck/vrm/vrm_inject.py` 改写 1.0 正式地址（带注释指本文），重生成
  `lian_tri_atlas_vrm.glb`（7,050,124 → 7,050,120 字节，**只动 JSON 块**）。

## 三、修复后 E1–E7 实测（全绿）

| 项 | 判据 | 实测 |
|---|---|---|
| E1 解析 | GLTFLoader+VRMLoaderPlugin 不抛 | OK |
| E2 骨解析 | 引擎侧 required 命中 | **18/18**（15 必需 + chest/upperChest/neck） |
| E3 管线 | `vrm.update()` 不抛 | OK |
| E4 retarget 活性 | 逐骨 `setNormalizedPose(Z 28.6°)`+`humanoid.update()` 后 raw 骨自身跟随角 | **17/17 全 28.6°**（躯干 5 + 臂 6 + 腿 6） |
| E5 meta | 引擎读出 name/authors | name=莲、authors=[assets-3d-model] ✓ |
| E5 expressions | spec 可选段缺席的样子 | `expressionManager` 不存在、blendshape=0——与 `docs/731` 判负自洽，引擎不报错 |
| E6 动画 | 注入没洗掉 clip | 5 clip 全在（afraid/agree/angry_01/idle/walk，各 219 轨） |
| E7 合规清理 | `VRMUtils.removeUnnecessaryJoints` | OK（弃用警告 → 下版换 combineSkeletons，无害） |

**E4 为什么这么量**：本仓交付件 raw 层级平铺（腿臂挂 armature 根，`docs/728` §五定案），
「转 hips 看手动」不成立；真实 retarget 应用是逐骨喂姿态，所以**逐骨语义名 → raw 骨自身旋转跟随**
才是映射活性的正确判据。28.6° 全跟随 = 映射不是空壳。
（测量坑：`setNormalizedPose` 的 rotation 吃 `[x,y,z,w]` 数组，传 Quaternion 对象会让内部 `.set()`
写出 NaN——首轮读数全 null 即此因，不是文件坏。）

## 四、指纹链收口（件变了，账必须跟上）

- 探针复核（`blender -b` 同机串行）：deform 438 姿态 / failed 141 / peak 268.47mm / worst0 指纹
  DEF-spine Z 823 —— 与旧件**逐毫一致**；anim 88 帧全量结构 diff（除 `generated`/`src_sha256`）**全等**。
  印证「只改 JSON 块不动几何」的口径。
- 新件指纹 `0d5bba9b300d5453…`（旧 `1834ce2d7da02251` 作废）：
  `asset.json` 的 `files.vrm_sha` 经 `tools/asset/manifest.py --stamp-sha` 重固化——本轮把 `files_sha()`
  扩到 vrm 指针（此前 `vrm_sha` 是手登记的、无工具写入口，重生成后停在旧 sha 上假绿）；
  顺手修了 `vrm_mb` 手抄错（按 10⁶ 写成 7.1，实为 6.7，改由 stamp 重算）。
- 读数落盘：`_rigcheck/reports/defect/永不枯萎的世界与终焉之花-莲/lian_vrm_deliv_{deform,anim}.json`
  （重跑件，指纹已指新 sha）+ `lian_vrm_engine.json`（引擎读数，点名例外入库——
  脚本在 `.work/` 不进库，这份 JSON 是唯一存放处）。

## 五、对 R33-F3 的意义（只给证据，不代拍）

莲 VRM 件现在有了「ENGINE_READY」档的**硬定义样本**：humanoid 映射经严格引擎实测可用
（E2/E4），expressions 缺席是设计而非缺陷（E5），动画/几何与主指针件逐毫一致（§四）。
五态方案（`docs/725` R33-F3）是否采纳、`PASS_WITH_LIMITS` 语义怎么拆，仍待用户拍板。

## 六、相关

- `docs/728`（vrm_inject 工具，§五已知限制已补 licenseUrl 条）、`docs/731` §五（下一步入口，本文即其执行）
- ADR-001（S6 垂直样板定调）、`docs/725`（R33 锐评，F3 五态方案）
- 台账：本条属「JSON 自查 ≠ 引擎验收」新坑，AGENTS 硬规矩已加一行触发器
