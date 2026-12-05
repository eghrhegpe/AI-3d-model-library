# S4b · Tripo 网页版技能卡：智能拆分 → 部件补全

## 这张卡解决什么

把整模拆成语义部件，并把切割产生的开放切口补成封闭网格。
**这是 S3 之后与 S4a（Smart UV）互斥的一条分支**；贴图（S5a）是两条分支的**共同下游**，
不是 UV 的专属下一步。

之所以合在一张卡：部件补全依赖分割结果（API 要求输入 `mesh/segment` 返回的 task_id），两者是同一条链上的前后步。

## 分支选择（从 S3 出来先二选一）

| 分支 | 技能卡 | 产物 | 典型用途 |
|---|---|---|---|
| A · 整模 UV→贴图 | [s4a-smart-uv](s4a-smart-uv.md) → [s5a-texture-first](s5a-texture-first.md)（S4a→b） | 整模 UV + 首版贴图/PBR | 单网格、要整模图集 |
| B · 拆分→直接贴图 | 本卡（S4b）→ [s5a-texture-first](s5a-texture-first.md)（S5a） | 分离的封闭部件 + 逐部件贴图 | 3D 打印、可换装/可替换部件、多材质 |

**两条分支不要在同一版本上叠加。** 拆分件**默认不展 UV**：网页版 Smart UV 面向单网格，
多部件模型入口不可用/易灰（用户 2026-12-02 实测；第三方评测与更新日志佐证，官方文档未明示，
见 [docs/730](../../../../docs/730-split_skip_uv_2026-12-02.md)）。拆分补全后**直接进 S5a 贴图**；
若贴图模块要求 UV，按页面的逐部件提示处理。

**例外**：确实要「整模单图集 UV」时，在 DCC 把部件合并回整模，重走 S3a 体检 → S4a；
这是例外，不是默认。不要为了「补一道 UV 闸」把拆分件硬塞回整模 UV。

## 口径来源（重要，别混用）

- **项目口径（2026-12-02 用户网页实测）**：Smart UV 面向单网格；模型拆成多部件后 UV 入口不可用/易灰，
  拆分件**直接贴图、不展 UV**。证据与冲突记录见 [docs/730](../../../../docs/730-split_skip_uv_2026-12-02.md)。
- **官方公开文档现状**：Segmentation v2 给了三档精度与 Fill Parts 模式；Smart UV 文档只写面数上限，
  **未明示**多部件限制；官方博客反而建议「先分割再展 UV」，官方帮助页还写「模块可任意组合」。
  这些与当前网页版实测冲突，**项目按实测执行**；对外文章不要把它写成官方互斥事实。
  翻案条件：拿到「多部件模型可正常 Smart UV」的截图证据，再改本卡与 s3.5 两卡。

## 拆分件为什么能直接贴图（≈ 连通域 chart 分解，但不是 UV）

- **分解层**：`docs/726` 实测三件 Tripo 源「原始索引连通块数 = 原始 UV 岛数」（2,039/2,039、1,408/1,408、1,568/1,568）——
  生成端 UV 基本就是每个索引连通块一岛，按连通域拆件复现了这层分解。
- **不等于 UV**：0.1mm 焊后仍有 7.7–10.7 岛/壳，逐壳 unwrap 也只有 58% 壳单岛（开壳/非流形只能再切）。
  拆分给的是 chart 边界/部件分解，不是坐标、接缝质量或图集打包。
- **论文方向**：PartUV（SIGGRAPH Asia 2025）证明「先部件分解再展 UV」对 AI 网格有效
  （Trellis 上 568.7 charts vs Blender 3,352.9），但用的是**语义部件**、且 >1,000 连通组件会碎片化；
  纯连通域是它的简化版（`docs/727` §三）。
- **贴图成本**：逐件小图会重演 103 件 → 6,569 岛 / 103 draw call 的账；要单图集仍得回 DCC 合并/烘图集（`docs/1003` §三）。
- **三角面不是回去补 UV 的理由**：拆分/补全输出是三角面件（项目口径）；GLB 交付本来就要三角化（`docs/114`），
  贴图模块直接吃，不要为了「四边面 UV」把拆分件合并回整模重走一遍。

## 官方可核对的功能事实

- Segmentation v2 三档：**简单 3–6 个部件 / 均衡 6–15 个 / 详细 ≥15 个**（均衡是大多数工作流默认）。
- 两种入口：生成前在 **Model** 标签页开 **Generate in Parts**（预分割），或对已有模型在 **Segment** 标签页执行。
- 结果可逐部件着色查看、在 3D 编辑器里调边界、双击重命名；分割后切割面呈**开放状态**。
- Fill Parts 两种补全模式：
  - **Quick Cap**：封边界，免费、不消耗点数；
  - **AI Completion**：重建水密几何，复杂缺口更稳；网页版口径为「任意付费方案包含、不消耗点数」，
    但 API `/mesh/complete` 示例返回 `credits_consumed`，**两套口径不同，以页面实际显示为准**。
- API 硬约束：`POST /mesh/complete` 的 `input` **必须是 `mesh/segment` 返回的 task_id**；
  `part_names` 取分割结果 GLB 的节点名（如 `tripo_part_0`），省略则补全全部。

## 网页版逐步操作

1. 从 S3 出来的基准版白模，确认走的是分支 B。
2. **Segment** 标签页 → 选粒度（简单/均衡/详细）→ 执行分割。
3. 检查部件着色结果：边界是否落在语义缝（袖与躯干、头与颈、配件与手），不理想就用 3D 编辑器移动边界。
4. 双击重命名部件；记录部件清单，供后续 `asset.json` 与说明文件对齐。
5. **Fill Parts** → 选 Quick Cap（快、免费）或 AI Completion（水密、复杂缺口）；逐部件检查是否仍开边。
6. 导出：STL/3MF 给打印，GLB/OBJ/FBX 给 DCC；分件分别导出时保留部件名。
7. 若目标不是打印而是游戏角色：拆分件**直接进 [s5a-texture-first](s5a-texture-first.md)（S5a）贴图，不展 UV**；
   只有确实要整模单图集时，才回 DCC 把部件合并、重走 S3a 体检 → S4a。

## 停止条件

- 部件清单已记录、边界落在语义缝、每个待交付部件已封闭（无开边）→ 分件交付进 S6；
- 若还要**贴图** → 拆分件直接进 S5a（不展 UV）；若还要**整模 UV** → 合并回整模重走 S3a→S4a（例外）；
- 若官方页面提示与「多部件不能 UV / 直接贴图」不符 → 先记截图证据，再修本卡口径，别按猜测往下走。

## 官方来源

- [Tripo Segmentation v2 发布（2026-11-19）](https://www.tripo3d.ai/zh/blog/tripo-segmentation-v2) — 三档部件数、Generate in Parts、Fill Parts 两模式
- [智能分割功能页](https://www.tripo3d.ai/zh/features/ai-model-segmentation) — 精度等级、编辑/重命名、导出格式
- [分割与补全工作流说明](https://www.tripo3d.ai/zh-Hant/blog/split-3d-model-into-parts) — 生成→分割→补全→导出
- [网格分割 API](https://developers.tripo3d.ai/zh/docs/mesh-segment) — v2 默认、输入格式与 150MB 上限
- [网格补全 API](https://developers.tripo3d.ai/zh/docs/mesh-complete) — 前置 task_id、两种补全模式
- [Tripo 功能总览](https://www.tripo3d.ai/zh-Hant/help/getting-started/what-features-does-tripo-have) — 「模块可任意组合」的官方表述（与项目互斥口径冲突，需复核）
