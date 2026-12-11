# 外部对照：hello-3dneko v0.3.1 与本仓的差距在哪（2026-12-12 00:50）

> 一句话：**hello-3dneko 的强项是"模型返回之后的五步合成链"（重拓扑/UV/烘焙/反投/表情/发束），我们的强项是"可追责的验收链"；差的是能判的对象，不是判据。**
> 服役：现役
> 来源：本机读码 + 实跑（对方 162 测试单命令全绿 70.4s）；两仓 HEAD `5d5701d` / `1fb17a4`
> 状态：2026-12-12 00:50 对照完成；四个迁移候选已排序，均未动工


对照对象 `/home/user/dev/_ref/hello-3dneko`（`Lynays/hello-3dneko` v0.3.1，上游 `caishi490-pixel/hello-3dneko` 的增强发行版），
HEAD `1fb17a4`。本仓 HEAD `5d5701d`。两边都是 **BYOK 外部模型**（他们 Hyper3D Rodin，我们 Tripo / Hy3d），
所以「模型实力」确实不是变量——差异全在**模型返回之后的处理链**，以及**怎么证明它没坏**。

## 一、底数（同机实测，不是估）

| 项 | hello-3dneko | 本仓 |
|---|---|---|
| `.py` 文件 | **168** | 829（根级）+ 355（`tests/`） |
| 代码行 | **52,735** | **180,947**（根级）+ 44,687（tests） |
| 测试 | **162 个 / 70.4s / 单命令全绿**（`unittest discover`，13 skip） | 355 个文件，`selftest` 逐文件起 subprocess |
| 子命令 | **19**，每个=一种**生成/修复能力** | **100**，其中 561 条台账里 **194 条是 check 类** |
| 文档 | 3 篇 docs + `skills/*/references` SOP | 424 篇 + 13 篇 ADR |
| CI | 3.10/3.12 双矩阵 + 前端 typecheck/test/build + 离线零 CDN 闸 | pre-commit hook + `toollint` 28 条判据 |

两边的测试/代码比其实接近（他们 20.4%，我们 25%）。**差的是测试的"单位"**：
他们测的是「一个函数在给定输入下是否守约」，我们测的是「一个工具在整棵树上是否守约」。

## 二、能力矩阵：差的是生成侧，不是验收侧

| 能力 | 他们（有真东西的地方） | 本仓 | 判词 |
|---|---|---|---|
| 2D 三视图 → 3D | Stage1 模板 + Stage2 Rodin，`generation_id` 先落盘再轮询 | 接 Tripo/Hy3d，但没有自己的 stage 链 | **平**（都是外部模型） |
| 闭环重拓扑 | `AutoRemesherAdapter` + `PyMeshLabAdapter` + `topology_agent_loop` + 6 柱 validator + `500k` dojo 评分 | **0**（`quad_remesh` 全仓零命中；我们只有支撑环修复、拆件） | **差一代** |
| UV 展开/打包 | `xatlas` 后端 + `atlas_mip_audit` + UV 像素密度审计 | `rebake_probe` / `quad_seam` / `repack_export`（有重打包与保真度对比，无展开器） | 差 |
| 烘焙 | BaseColor / AO / Normal / ORM + `normal_bake_diagnostics` + Toon bake | 只有烘焙保真度探针（`bake`/`fidelity`） | 差半代 |
| 高清反投 | `uv_hd_retex`（prepare / align / rebake，固定机位） | 无 | 差 |
| 发束重建 | `hair-craft` 6 柱 + `hair-rebuild` 四边面月牙 + 壳提取 | 发片对齐（`apply_align_card`） | 差 |
| 服装拟合绑骨 | `cloth_rig_agent_loop` + 4 姿态应力 + 穿透审计 | **强**：权重/LBS/DQS、极限姿态、Chain Gap、Twist 辅助骨 | 平/略强 |
| 面部表情 | **5,148 行**：19 模型 $C^2$ 先验 + thin-plate PDE（`scipy.sparse` 真解）+ 8×8 图集 + UV 缝虚拟焊合 + 立体睫毛压平 | **0**（`eyelid|blink|expression` 全仓零命中） | **差一整个子系统** |
| 硬表面精修 | `gre/` **3,357 行**：RANSAC / relations / 分位数规划 + 五相 QA + dojo 自动评分 | **0** | **差** |
| SpringBone | `pack-spring-bone`（纯 Python，无 Blender） | `springinject` + `spring` 探针 + `rebuild-lian` | **我们强** |
| 资产验收纪律 | dojo 评分卡 + manifest 幂等 + 许可隔离测试 + 熔断/脱敏 | `toollint` 28 条 + 读数指纹 + rc 单源 + 基线冻结 + 并发协议 | **我们强** |
| 交付形态 | Windows 桌面 exe + MCP 19 工具 + Studio HTTP | CLI + `viewer_serve` | 差（但非核心） |

## 三、差距可以归纳成三句话

1. **模型是商品，链才是产品。** 他们把外部模型吐出的三角汤一路推到「四边面 + UV + PBR + 反投 + 发束 + 表情」，
   我们把这堆东西推到了「能不能出库」的判定上。100 个子命令里，**能改变资产形状的只有绑骨/弹簧/权重那几条**，
   其余全是看。
2. **我们缺的不是"更准的判据"，是"能判的对象"。** 重拓扑/UV/烘焙/表情缺位，意味着我们的闸门只能对
   「已经是好资产」的输入做二次确认——**上游形状质量从来不在我们的因果链里**。
3. **他们缺我们的可追责性。** 他们的 162 测试是模块级契约，没有「这份读数是谁算的、判据什么版本、上次何时重算」；
   我们的 `readout_fp` / `reports_root_baseline` / `gate_rc` 这套东西，他们一处都没有。
   两条链拼起来才是完整的：**他们能造，我们能证。**

## 四、该抄什么（按 ROI，不按"先进程度"）

1. **表情子系统（最值钱，且我们零基础）**。`pipeline/face_expressions/lid_fit.py` 的 thin-plate 求解是真的在解 PDE
   （拉普拉斯克罗内克和 + 刚度平方正则），不是调参糊出来的；19 模型 $C^2$ 先验是稀有资产。
   移植路径：先只做 `BlinkL/R` 两个键 + UV 缝焊合，拿我们自己的头模量「眼窝外位移 0.00%」这条验收。
2. **UV 展开 + 烘焙闭环**。我们已有 `rebake_probe` 的保真度对比（`bake`/`fidelity`），缺的是展开器和 validator；
   接 `xatlas` 比接重拓扑便宜一个数量级。
3. **闭环重拓扑**。成本最高：外部二进制（AutoRemesher）+ 沙箱 + 预算分配，且我们本机**没有 Blender**，跑不了验收。
   先抄它的**评分卡定义**（6 柱 + 500k 用例），把"重拓扑合格"变成可判的词，再决定后端。
4. **离线可跑的测试形态**。他们 CI 里塞 `HELLO_3DNEKO_BLENDER_EXE=blender-not-installed-for-offline-ci`，
   13 个真需要 Blender 的用例显式 skip——**"缺环境"是账本里的条目，不是静默通过**。
   这正是我们 `selftest` 三桶里最该借的一招。

**不抄**：桌面端/前端（我们没有 UI 需求）、Studio MCP 本身。但「把体检类子命令暴露成 MCP 工具」这个交付形态值得记一笔。

## 五、一小时内能出数的三件事

- `pip install -e '.[face]'` 后跑 `face-expressions study sheet` + `build`，看 8×8 图集与眼睑先验在真实 GLB 上的表现（需要一件带 UV 的角色）。
- 把 `lid_geometry.py` 的 19 模型参数表喂给我们的头模，量眼窝/眉骨/颧骨位移百分比，判断先验是否可跨风格迁移。
- 用他们 162 个测试当"外部基线"，反过来审我们 `selftest` 的判词：哪些 `env-miss` 其实是真红被环境掩盖了。

> 口径声明：以上行数为 2026-12-12 00:50 快照；本机无 Blender，dojo / retopo / 烘焙均**未实跑**，只做代码与测试面核对。
> 他们的 162 测试在本机 **实跑通过**（`rc=0`，70.4s，13 skip），这一条是实测而非引用。
