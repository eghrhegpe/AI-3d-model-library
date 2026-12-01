# S3.6 · Tripo 网页版技能卡：智能拆分 → 部件补全

## 这张卡解决什么

把整模拆成语义部件，并把切割产生的开放切口补成封闭网格。
**这是 S3 之后与 S3.5（Smart UV → 贴图/PBR）互斥的一条分支**，不是同一次加工里可以叠加的两步。

之所以合在一张卡：部件补全依赖分割结果（API 要求输入 `mesh/segment` 返回的 task_id），两者是同一条链上的前后步。

## 分支选择（从 S3 出来先二选一）

| 分支 | 技能卡 | 产物 | 典型用途 |
|---|---|---|---|
| A · UV/贴图路线 | [web-uv-texture](web-uv-texture.md)（S3.5） | 整模 UV + 首版贴图/PBR | 游戏角色、整模渲染 |
| B · 拆分/补全路线 | 本卡（S3.6） | 分离的封闭部件 | 3D 打印、可换装/可替换部件、分件交付 |

**两条分支不要在同一版本上叠加。** 若确实需要「先拆分补全、再 UV 贴图」，把补全后的结果当**新白模**重新走 S3 体检 → S3.5，并在资产说明里写清这次重新入场。

## 口径来源（重要，别混用）

- **项目口径（本次记录）**：智能拆分与部件补全为三角面分支，与 UV 路线互斥；按此执行。
- **官方公开文档现状**：Segmentation v2 给了三档精度与 Fill Parts 模式，但**未明示「仅三角面」或「与 UV 互斥」**；
  官方帮助页还写「平台不要求固定操作顺序，可任意组合模块」。
  因此上述互斥规则在本项目标记为 **待复核**，对外文章里不要当作官方事实引用；
  若要在文章中写，先补一张网页版实际限制提示的截图证据。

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
7. 若目标不是打印而是游戏角色：在 DCC 中组装回整模 → 回 S3 重新体检 → 走 S3.5 重新 UV/贴图。

## 停止条件

- 部件清单已记录、边界落在语义缝、每个待交付部件已封闭（无开边）→ 分件交付进 S6；
- 若还要 UV/贴图 → 必须重新入场 S3→S3.5，不得沿用拆分前 UV；
- 若官方页面提示与「三角面限定 / 互斥」不符 → 先记截图证据，再修本卡口径，别按猜测往下走。

## 官方来源

- [Tripo Segmentation v2 发布（2026-11-19）](https://www.tripo3d.ai/zh/blog/tripo-segmentation-v2) — 三档部件数、Generate in Parts、Fill Parts 两模式
- [智能分割功能页](https://www.tripo3d.ai/zh/features/ai-model-segmentation) — 精度等级、编辑/重命名、导出格式
- [分割与补全工作流说明](https://www.tripo3d.ai/zh-Hant/blog/split-3d-model-into-parts) — 生成→分割→补全→导出
- [网格分割 API](https://developers.tripo3d.ai/zh/docs/mesh-segment) — v2 默认、输入格式与 150MB 上限
- [网格补全 API](https://developers.tripo3d.ai/zh/docs/mesh-complete) — 前置 task_id、两种补全模式
- [Tripo 功能总览](https://www.tripo3d.ai/zh-Hant/help/getting-started/what-features-does-tripo-have) — 「模块可任意组合」的官方表述（与项目互斥口径冲突，需复核）
