# 五段流程的 3D 查看器矩阵：白模页摘掉 UV 密度（2026-12-06）
> 一句话：五段流程并没有五套 WebGL 上下文——白模/UV 就地预览/形变/动作共用一个单例视口按借还切换，只有 UV 判读的交付 GLB 视图是独立 canvas；真正会串内容的是全局 `vMode`，本次把着色模式按页分槽，白模页不再出现 UV 密度。
> 服役：证据
> 来源：用户「五部流程下各流程是否都有独立 three 查看器、别让我看到白模显示 UV」的审计
> 状态：已落地（工具仓未推送）；未拆 WebGL 上下文

## 一、现状矩阵（先回答「有没有」）

| 流程 | 3D 查看器 | WebGL 上下文 | 内容 |
|---|---|---|---|
| 素材/参考图 | 无 | — | 立绘/四视图/手办图/线稿（2D） |
| 白模（S2 变体 3D） | `#viewport`（借） | 单例共享 | obj_three 白模：素模 / 连通块 / 可疑块 / 判据分色 / 高度带 |
| 贴图 UV · 判读 | `#uv3dCanvas`（`js/uv3d.js`） | **独立** | 交付 GLB 的 UV 岛/纹理/热区，点岛跳定位 |
| 贴图 UV · 3D 密度预览 | `#viewport`（借 `uv3dHost`） | 单例共享 | 源 OBJ 的素模 / 逐三角形 UV 密度 + 2D 岛联动 |
| 贴图 UV · 源选版 3D | `#viewport`（借 `uvArea3dHost`） | 单例共享 | 壳色面积份额（只此一种着色） |
| 形变（S4 定位） | `#viewport`（默认家） | 单例共享 | 素模/热力/连通块/可疑块 + 超线/接缝/姿态叠加 |
| 动作（S4 验收） | `#viewport`（借 `anim3dHost`） | 单例共享 | animdefect 热力 + 姿态帧 |
| 台账 | 无 | — | 表 |

结论：**不是每段一套上下文**。只有 UV 判读的 GLB 视图是独立 canvas；其余四段共用一个渲染器/场景/相机，靠 `borrowViewport/releaseViewport` 把同一个 `#viewport` 搬进各页宿主。这是 2026-12-04 的刻意取舍：避免多 WebGL 上下文与显存翻倍。

## 二、真正的串内容点：全局 `vMode`

单例视口只是壳，串色来自 `vMode` 是**全局单值**：

1. 白模页模式按钮里原本有「UV 密度」（`vw-vmode-uvdensity`），这是 UV 的内容挂在白模页。
2. UV 就地预览把 `vMode` 设成 `uvdensity` 后，切回白模 3D 没有恢复白模模式，白模会继续染 UV。
3. 深链 `?tab=variant&vtab=3d&vmode=uvdensity` 也放行，绕过按钮。

修法（单一源 `V_STAGE_MODES` + `vModeAllowed`）：

- 白模模式表只留 5 个：`clay/comp/sus/flags/band`；UV 预览留 `clay/uvdensity`（素模看几何、密度看热区）。硬约束是 `uvdensity` 不进白模、判据色不进 UV，`clay` 允许两边共用。
- `setVMode` 先按当前页（`_vpBorrower === 'uv' ? 'uv' : 'variant'`）校验，不属本页就回落本页默认。
- 每页记住自己的上次模式（`_vModeByStage`）；进白模 3D 显式恢复白模模式，UV 的密度色留在 UV 页。
- 进白模 3D 的第一步就把本页模式写回全局 `vMode`，再发 `/api/obj-three`：`applyData` 是用全局模式上色的，原顺序「先载数据、后 setVMode」会先按 UV 密度画一帧（一闪而过，截图也可能撞见）。
- 深链只认白模模式表；`vmode=uvdensity` 在白模页回落到 `sus`。
- 白模 DOM 删除「UV 密度」按钮与对应契约项（静态 testid 199→198）；UV 页保留自己的 `vw-uv-3d-density`。
- 2D 岛联动浮窗的显示条件仍是 `vMode==='uvdensity'`，但白模页已不可能进入该模式。

## 三、验证

- 新增 `js/viewer_stage_modes.test.mjs`：18 条断言（白模 5 模式允许 + UV 密度拒绝；UV 允许素模/密度、拒绝判据色；`uvdensity` 不在白模表；未知页/未知模式拒绝）。
- `viewer_js_syntax` 21 个源 0 失败；`viewer_js_tests` 11 个测试件 / 57 项断言 / 0 失败；`viewer_ai_contract`（静态 198）与 `viewer_a11y_contract` 全绿。
- 实机（chromium headless，1500×1150）：
  - 丛雨白模 3D：模式行只剩「素模/连通块/可疑块/判据分色/高度带」，`uvdensity` 按钮不存在，默认 `sus`。
  - 深链 `vmode=uvdensity` 进白模：高亮仍是 `sus`。
  - 朝武芳乃 UV 页点「3D 密度预览」：`#viewport` 进 `#uv3dHost`、`#uv3dDensity` 亮、名称为 `朝武芳乃-私服-v4-uv`；回白模 3D 后模式恢复 `sus`。
  - 丛雨 UV 预览打不开是旧数据问题（该智能 UV 件 `registered=false`，入口静默退回），不是本次回归。

## 四、边界

- **没有拆成每段一套 WebGL 上下文**。要真正做到「五段五套 renderer/scene/camera」，需要把 `geo/mesh/camera/controls/applyData/raycast/resize` 全部从单例改成按查看器实例注入；显存、上下文上限、resize 与截图契约都要重做，属于另一个量级。
- 形变页仍保留 `comp/sus` 两个白模件级着色：定位撕裂时按件看归属仍有价值，未按「只留热力」收紧。
- UV 判读的独立 canvas 与 UV 密度预览是两件事：前者是交付 GLB，后者是源 OBJ；不要互相替代。
