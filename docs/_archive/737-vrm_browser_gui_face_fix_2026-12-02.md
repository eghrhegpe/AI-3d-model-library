# 737 · VRM 浏览器 GUI 端实渲 + 朝向修复 + R33-F3 五态状态语义

> 一句话：拿真实浏览器（three-vrm 渲染栈）加载莲 VRM 件，抓到无头引擎检查结构性抓不到的朝向缺陷（1.0 约定 +Z、本仓交付件朝 −Z → 默认机位看到后脑勺），`vrm/vrm_inject.py` 补根节点 180° 刚性旋转修复；顺带把 R33-F3 的 `status_class` 五态派生落进 `infrastructure/registry/status_scan.py`（显示层派生，不写回 `asset.json`）。
> 服役：证据
> 来源：本机实跑（`.work/vrm_browser_gui/` 浏览器通道 + `blender -b` 探针复核 + `run.py status` 全树分类）
> 状态：已收口（工具已改、件已重生成、test 已钉；台账 R33-F3 销项）

## 一、预检三行（AGENTS「试验前预检」）

1. **工具前提**：three-vrm 浏览器渲染栈（three 0.187.0 模块拆分 + three-vrm 3.6.1 bundle），按 VRM 1.0 spec 渲染，默认机位在 +Z 方向看模型正面。
2. **我们资产差在哪**：本仓 8/8 交付件按 `docs/172` 拍板朝 −Z（VRM 0.x 口径）；VRM 1.0 约定面朝 +Z。**假设不匹配的点正是本轮要抓的东西**——无头 E1–E7 只验结构/许可/retarget，不验「默认机位看到的是脸还是后脑勺」。
3. **预期产物与验证口径**：浏览器实渲截图对照 Blender `shots` 基准（脸朝机位）；修复后 `glb_probe` 形变/动作数字与修复前逐毫一致（刚性旋转不改边长）。

## 二、浏览器渲染通道搭建（无头引擎检查之外的第二通道）

`docs/733` 的无头引擎检查跑在 Node 里，只能验「加载、许可、humanoid retarget」三类结构性通道。
**它验不了观感**——机位角度、朝向、表情渲染这类「眼睛判」的东西必须上真实渲染器。本机没有 VSeeFace/Unity
（VSeeFace 只吃 VRM 0.x，见 `docs/733` 调研），所以自建浏览器通道：

- `永不枯萎的世界与终焉之花-莲/.work/vrm_browser_gui/`：three-vrm 完整渲染栈（`three.module.js` +
  `three.core.js` + `three-vrm.bundle.mjs` + `GLTFLoader.js` + `utils/`），`viewer.html` 接
  `?vrm=<url>`，单帧渲染接口 `window.__RENDER_ONCE()`（**不跑 RAF 动画循环**——合成器线程被 RAF
  占用时截图必撕裂，这是实测踩过的坑）。
- 裸模块说明符 `from "three"` 在浏览器不能直接 import，bundle 内改写为 `'./three.module.js'`；
  GLTFLoader 的 `../utils/` 引用改 `./utils/`。http.server 起在 `.work/vrm_browser_gui`，
  仓库根另有一个 CORS 服务器供跨端口取件（中文路径用百分号编码 URL）。

## 三、抓到的缺陷与修复：VRM 1.0 朝向约定

**缺陷**：莲 VRM 件（`lian_tri_atlas_vrm.glb`）在 three-vrm 默认机位下**显示后脑勺**。
根因：VRM 1.0 spec 约定模型面朝 +Z（three-vrm 默认机位在 +Z 方向看正面）；本仓交付件按 `docs/172`
拍板朝 −Z（= Blender +Y，VRM 0.x 口径）。`vrm/vrm_inject.py` 注入的是 `VRMC_vrm` 1.0 扩展，
three-vrm 的 `rotateVRM0()` **只对 `metaVersion=="0"` 生效**，救不了 1.0 件。

**修复**（`_rigcheck/vrm/vrm_inject.py`，`inject()` 新参数 `no_face_z`）：给场景根节点加
`rotation=[0,1,0,0]`（绕 Y 180° 四元数）。这是**刚性旋转**——不改任何边长/权重/动画，
所以 `glb/glb_probe.py --poses` 的形变与动作读数必须与修复前逐毫一致（实测一致，见 §五）。
默认开启；`--no-face-z` 留给「交付件本身已朝 +Z」的场合（将来若有）。

## 四、R33-F3：status_class 五态派生（显示层，不写回 asset.json）

`PASS_WITH_LIMITS` 一词过载：既指「绑定/形变验收带已知限制」，又指「VRM 引擎通道已就绪」。
R33-F3 要求拆细。落地在 `_rigcheck/infrastructure/registry/status_scan.py` 的 `_status_class(rec, data)`，
**只读派生进 `status.json` 的 `status_class` 字段，不写回 `asset.json` 的 `status`**
（`asset.json` 的 `status` 仍是四闸门口径，语义不动）。

五态与判据（判据顺序固定）：

| 状态 | 判据 | 语义 |
|---|---|---|
| `NOT_EVALUATED` | 没 `asset.json` 或没 `status` | 未走验收 |
| `QUALITY_BLOCKED` | `status=BLOCKED` | 闸门/绑定硬伤 |
| `ENGINE_READY` | `PASS_WITH_LIMITS` + `files.vrm` 在盘（`raw` 非空） | VRM 引擎通道就绪（莲样板，`docs/731`/`733`/本文坐实） |
| `VALIDATED_WITH_LIMITS` | `PASS_WITH_LIMITS` + 无 vrm + 交付指针 ≥S4 | 标准交付带已知限制 |
| `RIGGED_INTERMEDIATE` | `PASS_WITH_LIMITS` + 无 vrm + 指针 <S4 | 绑定完未贴图的中间件 |
| `PASS` | 原样透出 | 全过无限制 |

两个设计决定：
- **ENGINE_READY 的区分信号 = `files.vrm` 在盘，不是指针阶段**。莲指针 = S4 但落 ENGINE_READY，
  因为「VRM 引擎通道」这个维度与「交付进度」维度独立——有 vrm 件就标就绪，管它贴图做到哪。
  这消解了此前「莲该落 VALIDATED_WITH_LIMITS 还是 ENGINE_READY」的张力：`docs/731` 说莲是
  ENGINE_READY 档活样本，与本判据一致。
- **不引入新状态字段**。只用 `files.vrm`（机读）+ 说明.md 阶段指针（人读，`rec["pointer"]`）
  两个既有只读信号。

全树落位实测（`run.py status .`，2026-12-02 晚）：莲 → `ENGINE_READY`，其余 7 件交付件 →
`VALIDATED_WITH_LIMITS`，4 个无 `asset.json` 的目录 → `NOT_EVALUATED`。`RIGGED_INTERMEDIATE`
与 `QUALITY_BLOCKED` 无真实资产落位，由 `_rigcheck/tests/test_status_class.py`（12 项合成 rec）钉住。

## 五、修复后复核（数值只认 blender -b）

修复件重导后跑了两条探针（读数落 `_rigcheck/reports/defect/永不枯萎的世界与终焉之花-莲/`）：

- `lian_vrm_facez_deform.json`：形变读数与修复前逐毫一致（姿态 438 / 失败 141 /
  `torso_twist Y-45°` max 268.47mm / 最坏 823mm——刚性旋转不改边长，预期即如此）。
- `lian_vrm_facez_anim.json`：5 条动作读数与修复前一致，`src_sha` 变化确认读的是新文件。

浏览器侧：`viewer.html` 加载修复后件，默认机位（yaw=0）截图显示**完整正脸**，与 Blender
`shots` 基准的正面视图对照一致。

## 六、遗留与边界

- **表情仍未做**：莲脸是碎壳多岛（`docs/731` §五），三条贴图型表情通道判负 → 回生成端。
  表情轮的两条试验路线（碎壳直 K shape key / 外挂眼睑贴片）见 `docs/731`，本轮未动。
- **浏览器通道是辅助尺子**：截图对照只做同资产横向比较，数值仍只认探针（AGENTS 硬规矩）。
- **VRChat/VSeeFace GUI 端验证仍挂起**：本机无这两个运行时；three-vrm 通道代跑了引擎侧判据
  （`docs/733`），GUI 端行为差异不在本通道覆盖内。
