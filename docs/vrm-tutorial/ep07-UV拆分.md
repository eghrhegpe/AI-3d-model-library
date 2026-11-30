# 第7集 UV 拆分（Blender + Codex 装 Blender MCP）· 论文级整理

> BV1E7xJ6XEHN · UP「中二少年柳下书」· 21:51 · 播放 359 · 第 7 集
> 本集主题：**给修好布线的模型展 UV + 让 Codex 装 Blender MCP / PT MCP 自动辅助**。减面后必须做这步。

## 0. 前置

第 5/6/8 集已把布线修好、面数减到目标。本集决定「分几张 UV、哪些部件归哪张图」。UP 原话：「先确定需要多少张 UV，接着再算……尽可能讲清楚，每张哪些部件」。

## 1. 让 Codex 装 Blender MCP（本集最值的一招）

- 让 Codex「**帮我安装 Blender MCP**」——装好后「后面的交给他就行」（Blender MCP 让 AI 直接驱动 Blender 操作）。
- 把**模型所在文件夹**（含之前的三视图等工程文件）选好，拖进去，输提示词，**AI 自动分 UV**。
- 手动分 UV 的手艺（AI 跑着时 UP 演示的，作为对照）：
  - 材质里 **Ctrl T** 新建 UV 栅格图。
  - **U 展开**；**展开失败就标记缝合边 / 循环边**，再 U 展开一次。
  - 进 **UV 编辑器**（展开失败时切过去才能看到 UV）。
  - 叠加层 → 打开「修改后的边」，看哪些边是缝合/循环。
  - 眼睛/脸/皮肤要**放大占 UV 面积**（要画的东西多）；背面/肤色/小面积部件占小点。
  - 重合了就再修；**越表面、面积越大的部件在 UV 图里占越大**。

**能搬什么**：「让 Codex 装 Blender MCP，把工程文件夹拖进去自动分 UV」→ 这是本工作 blender-rigging 已经在用的「AI 驱动 Blender」模式的**UV 环节扩展**（现在 skill 只覆盖绑定/权重，没覆盖 UV 拆分）。值得把「Codex + Blender MCP 分 UV」补进 blender-rigging 或 blender-modeling。

## 2. 手动画 UV 的补救（展开失败时）

- **标记缝合边（seam）+ 循环边**再 U 展开——AI 生成的乱 UV 90% 是缺 seam。
- **眼睛放大**（要画得多）、**脸部放大**（要画腮红，精细）、**背面/肤色缩小**。
- 分完 **F4 导出 FBX**。

**能搬什么**：「展开失败 ⇒ 标缝合边/循环边再展开」是 Blender UV 的标准补救 → 写进 blender-modeling 的 UV 断言（验 UV 岛无重叠/无拉伸）。

## 3. Codex 接着配 PT MCP

- 分完 UV、导出 FBX 后，「**Codex 继续配置 PT 的 MCP**」（PT = Substance Painter）。
- 打开 PT，把 FBX 拖进来；保持模板（Blender 模板，「其实不是很重要」）。
- 改键位：UP 把 PT 的键位改成 Blender 习惯（视图旋转=鼠标中键、镜头平移=Shift+中键）。
- **保存 PT 文件**（文件名=角色名+贴图）。

**能搬什么**：「Codex 装 PT MCP + 键位改 Blender 习惯」→ 写进 blender-modeling/blender-rigging 的「AI 驱动 Substance 操作」一节。

## 4. 本集可搬进本工程的清单（汇总）

1. Codex + Blender MCP 自动分 UV → blender-rigging/blender-modeling 扩展
2. 展开失败标缝合边/循环边 + 眼睛/脸放大 → blender-modeling UV 断言
3. Codex 配 PT MCP + 键位改 Blender 习惯 → 贴图章节

> 本集是「减面后重展 UV」的关键一环。字幕里数字（F4 导出、Ctrl T 栅格图、U 展开、叠加层修改后的边）均照保留；「面数减到多少」目标仍由总纲给（3万–8万）。