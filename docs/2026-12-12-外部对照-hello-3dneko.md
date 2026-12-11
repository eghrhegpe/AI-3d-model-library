# 外部对照：hello-3dneko v0.3.1 与本仓的差距在哪（2026-12-12 00:50）

> 一句话：**hello-3dneko 的强项是"模型返回之后的五步合成链"（重拓扑/UV/烘焙/反投/表情/发束），我们的强项是"可追责的验收链"；差的是能判的对象，不是判据。**
> 服役：现役
> 来源：本机读码 + 实跑（对方 162 测试单命令全绿 70.4s）；两仓 HEAD `5d5701d` / `1fb17a4`
> 状态：2026-12-12 00:50 对照完成；07:0x 补 §六 三件实测（先验系数/截断机制/我们的 env-miss 洞）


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

## 六、实测三件（2026-12-12 07:0x，同一台机）

### 6.1 表情先验不是「19 模型」，是 38 只眼上冻住的 5 个系数

`lid_geometry.py` 第一行注释就写着 `Frozen topology-balanced fit on 38 eyes`，模型本体是：

```
COEFFICIENTS = (0.09215, 0.00673, -0.00247, 0.01573, 0.04824)
amplitude = a + b·clip(brow_drop,±.6) + c·(aspect−.5) + d·gauss(v/H;−.22,σ.12) + e·gauss(v/H;.30,σ.14)
```

拿真代码跑出来的读数（眼睛宽度 W=26mm 折算）：

| 量 | 实测 |
|---|---|
| 峰值位移 | **0.141 eye-w = 3.67 mm**（在 v/H≈+0.30 的上睑隆起带） |
| 次峰（下睑 −0.22） | 0.092 eye-w = 2.39 mm |
| aspect 0.30→0.60 的峰值变化 | 0.1409→0.1401（**±0.3%**） |
| brow_drop −0.3→+0.3 | 0.1385→0.1425（**±1.5%**） |

**结论：这个先验对眼型和眉骨落差几乎不敏感，可以原样迁移，不需要在我们的脸上重新拟合。**
真正贵的是它前面的测量层（halfedge 边界配对焊接 + 薄板 PDE 解 + 4 个 Gaussian 残差场），不是这 5 个数。

### 6.2 截断机制不是 dome 核，是薄板边界夹紧——README 的"眉骨 0.00%"来源不同

`lid_dome` 在 `d = 0.5·aspect` 处**饱和到 1**（不是衰减到 0），0.225 eye-w ≈ 5.85mm 之外恒为 1。
所以"眼窝外位移 0.00%"不可能是核函数的功劳，而是 **chart 域（apron 0.06 eye-w）+ thin-plate 的 free 掩码夹紧**。

实测这条链的代价：apron 处 dome 已到 **0.122**，即峰值 0.45mm 的位移台阶被夹断在 chart 边缘。
若我们的头模 UV 岛比它细，这个台阶会落在更靠近睑缘的位置——**这是移植时要盯的量，不是"眉骨 0%"**。

*（四联图：amplitude 面 / dome 与 apron 截断 / aspect 灵敏度 / 边界曲率；位图不进账仓，随交付附件给）*

### 6.3 Blender 边界是真成本，但他们的入口是诚实的

拿我们的成品 GLB（常陆茉子 v8）直接喂：

```
python run_pipeline.py face-expressions prepare --input <ours>.glb --work /tmp/face_demo
→ Gate or worker: Set HELLO_3DNEKO_BLENDER_EXE / BLENDER_BIN or pass --blender
→ rc = 2（不是 0），并把这次拒绝写进 knowledge.jsonl
```

rc=2 而不是 0 —— 他们的入口纪律在这条路径上是对的（对照我们 `gate_rc` 的 0/1/2 语义，同一套话）。
代价也很直白：**没有 Blender，这条链一步都走不动**，宿主侧只有 landmark/绘制/审计能跑。

### 6.4 测试形态：差 9 倍，差在进程模型不在用例质量

| | 他们 | 我们 |
|---|---|---|
| 一次全量 | 162 用例 / **70.4s** / 单进程 `unittest discover` | 355 文件 / **≈11.4 分钟**（实测 145 件/280s 外推）/ **每件一个 subprocess** |
| 直接 `import bpy` 的测试 | 4 / 29 文件 | 12 / 355 文件 |
| 缺环境表达 | `HELLO_3DNEKO_BLENDER_EXE=blender-not-installed…` + 13 个显式 skip | `ModuleNotFoundError` 正则 → env-miss 桶 |

顺手审了我们自己的判词，**发现一个已存在但今天没被踩到的洞**（负控实测）：

```
# 懒导入 + 真断言失败
def test_lazy(self):
    import no_such_optional_dep
    self.assertEqual(no_such_optional_dep.X, 1)
→ 真 rc=1，但输出里有 "ModuleNotFoundError: No module named 'no_such_optional_dep'"
→ 被 `_selftest_verdict` 归进 env-miss（今天 145 件的 env-miss 全是 bpy，所以没暴露）
```

修法很轻：env-miss 只在「**unittest 没有总结行**（`Ran N tests` / `FAILED (`）」时成立——
有总结行说明测试真跑了，红了就是红；没有才按缺的模块名分桶（bpy 系 → 0，别的 → 2）。

**已修并提交**（工具仓 `6475194`）：`run._selftest_classify` + `_selftest_ran`，
`tests/test_selftest_envmiss.py` 六例双向钉（顶层 import bpy 仍 skip、skip 垫片仍 skip、
懒导入失败算红、懒导入 bpy 失败也算红、`Ran N` 出现即不算未跑、红桶非空 rc 必为 1）。

## 七、怎么复现他们的「睑缘测量」：不是懂 PDE，是凑齐 5 个输入（2026-12-12 07:2x）

问题不是"数学不会"，是"他们的输入我们没有"。他们把复杂度关在两层里：
一层是**测量**（Blender 里取上/下睑折线、正交深度栅格、眉骨/颧骨参考点），
一层是**求解**（`thin_plate` 的稀疏拉普拉斯 + `lid_geometry` 的 5 系数）。

`thin_plate` / `lid_geometry` / `lid_fit` 全是纯 numpy+scipy，**可直接 import 当黑盒**；
真正要我们自己产出的只有 5 样输入，其中 4 样现有工具已经能拿：

| 输入 | 他们怎么来 | 我们怎么来（今天就能） | 状态 |
|---|---|---|---|
| 眼宽 W（chart 单位） | Blender 量铰点 | `eye_ruler` 量渲染（像素），或 UV ink 的 3D 跨度 = **51mm** | ✅ 有数（需复核 band） |
| 眼高 H | 同上 | ink 3D 跨度（当前被发/眉污染，要收紧 band） | ⚠ 待收紧 |
| 上/下睑折线 | 人工点在 `neutral_face.png` | 渲染 mask 的上下边界（像素级 1.11mm/px）+ 正交反投影 | ✅ 方法明确 |
| 深度栅格 | Blender 正交射线 | mesh 三角光栅化（z-buffer，纯 numpy） | ✅ 可写（约 80 行） |
| stiffness / apron | 默认值 | 照抄 `LID_DEFAULTS` | ✅ 直接抄 |

**卡点实测（不是猜）**：我们现有资产的眼是**画在 atlas 上的**，
`eye_island_probe` 判 `EYE_PAINTED_NO_ISLAND`；再把暗色 ink 投回网格看——

- 莲 v23：眼带 7,935 个三角形里，落在脸带（0.90–0.96H）的 ink 三角形只有 **13 个**；
- 单个三角形 ≈ 1–2cm ⇒ **网格里根本没有"睑缘"这条曲线可供测量**（他们能跑，是因为输入是 90 万顶点高模）。

*（两联图：ink 三角形在身高上的分布 / 位移绝对量随眼宽的线性放大；位图随交付附件给）*

### 7.1 量级换算：先验以 eye-width 为单位，绝对量随 W 线性放大

| 眼宽 W | 峰值位移 | apron(0.06W) 处预夹紧量 |
|---|---|---|
| 他们典型 26mm | 3.65 mm | 0.45 mm |
| 我们 51mm | **7.17 mm** | **0.87 mm** |

含义有两条：① 系数可以照抄，**不用按 mm 改**（它会随 W 自动缩放）；
② 但"台阶"这类绝对量会线性放大——**我们的眼比他们大一倍，同一个 apron 会给出 2 倍的边缘位移**，
所以移植时必须把 apron 从 0.06W 调小（或先细分脸区让薄板解去吸收）。

### 7.2 三条复现路线（按成本排，各有验收口径）

1. **贴图帧眨眼（不改几何，1–2 天）**：照他们 8×8 图集思路，只在 atlas 上画 8 帧闭合，
   几何侧一个整体压平形态键。验收 = 半闭帧的像素差 + 睫毛不悬空（纯看图，不需要 PDE）。
2. **细分脸区再跑他们的解（3–5 天）**：脸区加 2–3 万顶点（局部细分到 ≈2mm），
   把上面 5 个输入喂给 `lid_fit.thin_plate`。验收 = 形态键峰值与 7.17mm 差 ≤5%、夹紧后边界台阶 ≤0.5mm。
3. **真对拍（要 Blender，1 小时/件）**：容器里跑他们 `prepare → build`，拿 `blink_audit.json` 与
   8×8 图集，逐帧比我们的输出。这是唯一能证明"看得见"的一步，前两条都只是必要条件。

> 一句话回答"知识量有限怎么复现"：**把他们的求解层当现成库，把力气花在产输入**——
> 而产输入的四件里我们已有三件（渲染相机尺度在 `manifest.json`，1.11mm/px；眼宽有数；折线从 mask 取）。
> 唯一要新写的是正交反投影（约 80 行），不是图形学。
