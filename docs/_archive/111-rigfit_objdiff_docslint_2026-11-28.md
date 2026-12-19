# 111 · rigfit + objdiff + docslint — 绑前预检、版本对比、文档 lint

> 摘要：`rigfit`（绑前预检）+ `objdiff`（两版 OBJ Δ表）+ `docslint`（docs 引用检查）
> 服役：证据
> 来源：本机实跑
> 状态：11-28

> 2026-11-28。缺口分析里 brief+shots（`110`）之后的第二批评测工具：★★☆ 的
> rigfit / docs-lint 与 ★☆☆ 的 obj_diff。共同点：纯 Python 秒级、不开 Blender、
> 判据全部引自已实测的墙，只判定不动手。

## rigfit — 绑前适配度预检（`_rigcheck/tools/rig/rigfit.py`）

```powershell
python _rigcheck\run.py rigfit x.obj [--bones 150]     # 生成件：面数/面骨比预测/焊接/UV/翻面/材质
python _rigcheck\run.py rigfit x.glb [--tier pc]       # 交付件：结构判定+实测面骨比+预算+「有权重禁焊」
```

把散在四处、「绑前没人拦你漏看」的规格合成一次预检（逐项 √/!/× + 动作清单 + 判定，BLOCKED 退出码 1）：

| 项 | 判据来源 |
|---|---|
| 面数预算 | `budget` 的 BUDGET_TIERS（pc 80,000 / mobile 35,000，双档并报） |
| 面骨比预测 | OBJ 无骨数 → 按 @150（pc 档）/ @60（最小可用）估；分带 ≤500 顺 / ≤2,000 可做 / ≤10,000 硬分段必现 / >10,000 绑不动（`002` §六） |
| 焊接 | `obj_peek` 三数 + **内建 0.1mm 焊接模拟**：焊后 ≤100 块 → 「先焊，焊完重跑本命令」；焊后仍 >100 → 「焊救不了，回生成端」（`400`/`600`） |
| UV | 0 vt → S5 走底色烘焙（`104`），反投受 UV 岛数闸门（`602`/`106`） |
| 翻面/薄片 | 绕向冲突边、负体积块、零体积薄片块（裙片/发片摆动露背面，`400`） |
| 材质 | mtllib 指向的 .mtl 缺失（芳乃实测：零材质件喂贴图工具没着落） |
| GLB 结构 | `glb_gate.gate()` 的 findings 直接搬（RIG_NO_SKIN / UNWEIGHTED_VERTS…） |
| 拓扑冻结 | 有权重 → 「禁止焊/改拓扑，除非重刷权重+重测」（耀星跨壳共位点教训，AGENTS ⚠ 条） |

实测四件：芳乃 v4 OBJ **BLOCKED 焊接**（1,040 块/重合 7,549/焊模拟 52 块 −75%，与 `400` 台账互证，
还抓出 `.mtl` 缺失）；丛雨 textured GLB WARN（骨 73<150，与 brief 的 BONES_LOW 同源）；
小春 PBR GLB WARN（821 可做）；blend 不吃（指路 `audit`/`budget`）。

## objdiff — 两版 OBJ 体检数对比（`_rigcheck/tools/geometry/obj_diff.py`）

```powershell
python _rigcheck\run.py objdiff a.obj b.obj
```

13 项指标 Δ 表（顶点/面数/三角/连通块/焊后块数/重合顶点/边界边×2/非流形/绕向/薄片/UV），
每行带 ↓改善/↑恶化 走向；末尾专门查**主轴次序对调**（`201` 的教训：轴向变了还抄 rig 模板 = 骨摆进空气）
与「拓扑变没变（权重可否平移）」。实测 v3→v4：三角 −2,091（改善）但连通块 +101、重合 +922（恶化）
——一屏读出「这版减了面但更碎了」。

## docslint — 文档层一致性（`_rigcheck/infrastructure/docs/docs_lint.py`）

```powershell
python _rigcheck\run.py docslint .
```

`status` 的 `scan_md_pointers` 管资产路径悬空，这里补三层：① docs 内互引（`602`、
`200-ch_....md`）指向的文档存在；② README 全量清单 ↔ docs/*.md **双向收录**；
③ `run.py STAGE_DOCS` 阶段分发表指向存在（手维护、文件重号后静默指空气，而它是 brief「该读」的数据源）。

**首轮实测 4 个发现 = 2 真 2 假**，处置方式本身就是经验：

- 真：`402` 建了文档没挂 README 索引（并行会话写的）→ 已补行；STAGE_DOCS S1 写 `003-S1`
  → lint 加「编号-节名」回落（`003-S1` → `003`）后消除。
- 假：`002` 引用的 rig-standard.md 是**仓库外文件**（原文标注了）、`601` 引用的 chain_sweep.py 是
  **计划中未实施**的脚本（原文写了「本次未实施」）——都是**措辞触发误报，修措辞比修 lint 聪明**：
  002 改成不出现「docs 目录 + 反斜杠 + 文件名」的相邻形态、601 把脚本名与 `_rigcheck/` 拆开。
- 设计取向：**信任 > 覆盖**——裸数字（表格里的 3,493、「105 个」）不算引用，反引号包裹与完整文件名才算；
  宁可漏几条马虎引用，不产假阳性把工具用废。

## 工程坑（都撞过）

1. **GBK 控制台字符纪律**：`✓ ⚠ ✗ ↳ −` 在 Windows GBK 管道里 `UnicodeEncodeError` 直接炸
   （`print` 到被捕获的 stdout 默认 GBK）。安全替代：`√ ! × 过 超 -> ↑↓`（↑↓←→≈×√ 均在 GBK 内）。
   本仓库新脚本一律用后者；`obj_peek`/`status_scan` 早已是这么写的。
2. **glb_gate 的 `skins` 字段是数量不是列表**（`rec.update({"skins": len(skins)})`），复用时别再 `len()`。
3. 复用层关系：rigfit/objdiff import `obj_peek.peek`（含焊接模拟）与 `glb_gate.gate`，
   档位/分带 import `run` 的 `BUDGET_TIERS`/`_ratio_band`——判据单点维护，改预算只动 run.py 一处。
   函数内延迟 import 避开 run↔rigfit 环。

## 边界 / 未做

- rigfit 不开 Blender：`.blend` 输入指路 `audit`/`budget`；UV 岛数不数（vt 条数 ≠ UV 岛数，
  UV 岛数闸门复跑 `flowcheck`/视图工坊口径）；面骨比在 OBJ 侧是预测值（骨还没绑）。
- objdiff 只对比体检数，不做逐顶点位置 diff（面数不同时对不齐，等真需要再说）。
- docslint 不判内容对错（「结论必须挂证据」的裁决是人/读源码的事，`602` 教训）。
