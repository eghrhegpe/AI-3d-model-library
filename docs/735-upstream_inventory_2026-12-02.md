# 735 · 上游参考项目盘点（`upstream/` 七个目录，2026-12-02）

> 一句话：本库的方法大量来自上游——openagi、Charakuru、cxp-character-forge、virea、voxel-chibi、arknights-console、DeepSeek_Reset 七个项目躺在本机 `upstream/`（已被 .gitignore 整目录排除、不随本库分发）；本页逐条记「它是什么 / 许可要点 / 借了什么 / 被哪些文档引用」，外部实测与本项目读数严格分开。
> 服役：证据
> 来源：本机 `upstream/` 只读盘点（README/LICENSE/THIRD_PARTY_NOTICES/SKILL）+ `docs/`、`AGENTS.md`、`.agents/skills/` 全树引用统计（grep）
> 状态：12-02 建

## 一、为什么要有一页

上游是**别人的方法**，不是本项目的产出。此前它们只存在于盘上与零散引用里，
读者（和后续 AI）看不到「本库哪些结论其实抄了谁」——**这既是溯源缺口，也是许可风险**（多数上游没有再分发授权）。
本页把「谁 → 借了什么 → 引用在哪」钉住；根 [README](../README.md) 同步加了摘要表。

## 二、七个上游逐条

| 上游 | 是什么 | 许可要点 | 我们借了什么 |
|---|---|---|---|
| **openagi-tutorials** | OpenAGI 作者（UP「虚幻茅场」）五支演示视频的文字底稿 | 无 LICENSE，仅文字整理稿 | **最深**：「一体生成、分件上色」、UV 岛即部件、「上游错误在下游放大」；已转录为 `docs/010`–`014` 权威版 |
| **Charakuru** | AI 角色建模套件（本地应用 + Agent Skills，立绘 → VRM） | source-available：商用可，**再分发/集成需事先联系作者** | 部件图→Tripo 候选→**部件拆分排序 + UV 恢复**→重贴图→权重迁移→摇摆物理（`docs/734` §二） |
| **cxp-character-forge** | 给编码 Agent 的角色制作 skill（DeepSeek 鲸娘真实项目） | 无根 LICENSE，上游未声明许可 | **分组件贴图方法表**（Tripo / Codex 投影 / 几何生成 / 平涂）、**「头身不要分开生成」**、按三角形重心回写 UV |
| **virea** | 可验证的具身 Agent 运行时（VRM/VRChat retarget） | 代码许可尚未选定 | 骨架 retarget 数学（Rest 帧、关节层级、旋转约定、手部、根运动）、可检查执行契约 |
| **voxel-chibi-character** | Q 版体素角色技能包 | Apache-2.0（代码），**排除角色造型数据** | 直方肢体、通用配件件型、表情模板、离线单文件预览页 |
| **arknights-character-console** | 明日方舟同人模型本地控制台 | 控制台 MIT；**生成模型 CC BY-NC（非商用）** | 「模型条目 / 精确形态 / 人物」三分数据模型、溯源字段、单文件离线 HTML 交付 |
| **DeepSeek_Reset_4K_Lite** | 一个做好的资产实例（`.blend` + `.glb`） | **无任何授权声明**，仅本地参考 | 表情驱动控制器实物样张（`DeepSeek_ExpressionControls` 0–1 全套表情） |

## 三、引用统计（grep：`docs/` + `AGENTS.md` + `.agents/skills/`）

| 上游 | 被引文档 |
|---|---|
| openagi | `AGENTS.md` · `docs/002 006 010 011 012 013 014 106 107 108 119 403 404 405 502 602 708 710 734` · `README.md` · skill 卡 `tutorial-refimg.md` `tutorial-texture-routes.md` |
| Charakuru | `docs/005 006 108 138 734` · `docs/decisions/ADR-005` |
| cxp-character-forge | `docs/006 108 734` |
| virea | `docs/005 108` |
| voxel-chibi | `docs/108 112` · `README.md` |
| arknights | `docs/108` |
| DeepSeek_Reset | `docs/001 132 148 157`（作**基准资产样张**引用，非方法引用） |

两条读法：

1. **openagi 已被「转录」**：本库 `docs/010`–`014` 就是它的权威阅读版，引用时以本库版本为准；
2. **DeepSeek_Reset 属另一类**——它是躺在盘上的成品，被当**对照样张**用，不是方法来源。

## 四、边界与坑

- **外部数字 ≠ 本项目读数**：上游实例里的数字（如 cxp 的「脸放大 3.5×、利用率 72%」）写进结论时必须标明来源；
  本项目的机器数仍只认 `_rigcheck` 探针。
- **多数上游无再分发授权**（Charakuru 需联系作者；cxp/virea/DeepSeek_Reset 未声明）→ **本库只引用方法与结论，
  不搬运其代码、模型、贴图**；真要用它的代码或素材，先各自核许可。
- **`upstream/` 不进版本库**（`.gitignore:18`），换机不会自动同步；本页因此**只写相对 `upstream/<名>` 的指针**，
  不写绝对路径（遵守 `docs/217` 路径规矩）。
- **名称写法统一**：`voxel-chibi`（连字符，仓库里无 `voxel_chibi` 写法）。
- 本页是**盘点**，不是评价；「该不该继续参考某个上游」是另一件事，别混。

## 相关

- [docs/734](734-part_prompt_landscape_2026-12-02.md) — 分件提示词：上游竞品与网络参考项目怎么做
- [docs/108](108-voxel-chibi-route_2026-11-28.md) — 体素路线（上游引用最集中的一篇）
- [docs/006](006-AI_PIPELINE_NOTES.md) — AI 管线笔记（上游方法来源之一）
- [docs/010](010-huanmao-crawler-modeling-uv.md) – [docs/014](014-huanmao-texture-alignment-ue-deploy.md) — openagi 教程的权威阅读版
