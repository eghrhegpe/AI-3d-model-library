# 838 · 一个猜想被证伪，两个守卫假红被修掉：doctor 4 红 → 1 红

> 一句话：**「给决策记录加速查来源」这个候选守卫在实测里 precision 太低，没收编**；顺手把两条真假红修掉（future 注解下的未绑定名、注释里的 → 被当成打印），doctor 存量红从 4 项降到 1 项（只剩 `status`，是资产级真信号）。
> 服役：现役
> 来源：用户「继续优化」（接 docs/837 遗留：来源标记普查 → 再决定规则）
> 状态：2026-12-06 落地

## 一、先说被证伪的那条

上一轮留的候选：docs 里凡是「选版 / 定口径 / 定分支」类记录，强制带来源（用户选定 / 机检读数 / 沿用 docs/N），没有来源判红。

**普查结果**：343 篇 docs，含决策词的语句 231 句，其中 151 句（65%）不带任何来源 token——数字看着很香。

**抽样 16 条一看全是假的**：

- 「结论：」单独成行的标题；
- 教程引用「采用**包裹（Repeat）**采样」（讲的是 Blender 采样模式）；
- 「选定物体只选**骨骼和网格**」（Blender UI 按钮名）；
- 「把第 3 集拉满改成第 4 集」（教程改写建议）。

**precision 大概 3/16**。收窄到操作层（`.agents/skills`）也一样：52 条决策句里 18 条"无来源"，逐条看基本是「指向另一份 reference」或「解释选版是什么」，不是决策记录。

**结论：这个判据不可用，不做成守卫。** 这已经是这个项目里第三个被实测否掉的弱信号（前两个：行级 3-gram 查重、路径存在当销账依据 1/6）。共同点在「用词命中」测「行为发生过」——词是行为的下游，不是行为本身。

要真做，得先能给「决策记录」下机器可认的形状（例如：一份 ADR 的 `## 决定` 小节 + 必填 `依据:` 字段），那是给文档加结构，不是加正则。记进台账待评估，不进本轮。

## 二、索引漂移：根因是生成顺序

今天一天里工具计数漂了三次：322 → 326 → 328。`doctor/table` 每次都能抓到，但每次都得手跑 `table --write`。

根因不是生成器错，是**顺序**：`auto:tool-count` 认工具仓 HEAD，先写索引、后提交工具仓，就必然落后一个提交。规矩落成一句：**工具仓先 commit + push，再跑 `table --write`**。本轮就是这么做的（`03541ad` 先推，再生成）。

## 三、两条真假红

`doctor/toollint` 报的两条红，查下来都是守卫自己的口径问题，不是代码缺陷：

**1）`unbound-name` 误报 future 注解**

`mesh/mesh_topology.py:71` 报 `Path` 未绑定。该文件第 14 行有 `from __future__ import annotations`，注解不求值、永不抛 NameError——而 `unbound_scan` 把注解里的 `ast.Name` 当普通读取。

修法：识别 future 导入后，收集函数参数注解 / 返回值注解 / `AnnAssign` 注解子树里的 Name，从候选中剔掉。

**2）`stdio-guard` 把注释里的 `→×✓` 当成打印**

`tests/test_clav_yoke.py` 被报"直跑件打印 GBK 外字符却没兜底"。实际该文件只 `unittest.main()`，符号出现在注释（`z=0.70 切一刀 → 24.98×`）和断言消息里。

修法：判据从「文件里出现该字符」收窄到「`print(...)` / `sys.stdout.write(...)` 的实参里出现该字符」。

## 四、验证（两边都钉住）

新增 `tests/test_unbound_scan.py` + `tests/test_stdio_guard.py`，各 4 例：真 NameError 必抓、future 注解不误伤、注释符号不算、`ensure_utf8_stdio` 不误伤。8 例全绿。

**变异测试**：把豁免逻辑删掉再跑同一批用例——future 注解重新报 `Path`、注释符号重新报 `zz.py`。也就是说这两条测试不是恒绿，是真红。

## 五、结果

- `doctor`：4 红（status / table / toollint / viewer_types）→ **1 红（status）**。
  - table：重跑 `table --write`（顺序按上面那条改）；
  - viewer_types：`source_picker.js` / `stats_rows.js` 补 JSDoc 形参类型，`uv.js` 给 `querySelectorAll` 的元素加 `HTMLButtonElement` 类型断言；
  - toollint：本节两条假红；
  - **status 留着**：`GUARD_BLOCKED` + 独角兽「交付 缺、红 2/7」，是资产级真信号，不是文档层能修的。
- `entrycheck`：`ENTRY_OK`（19 码）；`docslint` 0 问题。

## 六、局限与失败预案

- **没做的事**：`status` 的 `GUARD_BLOCKED` 没查根因（要开 blender / 读资产台账），本轮只把它记成"剩余唯一红"。
- **精度这件事没有通用解**：本轮又验证一次「词命中 ≠ 行为」。下一轮如果还要找守卫候选，先跑 20 条抽样看 precision，低于 80% 直接弃，别再写规则。
- **失败预案**：若 `unbound-name` 因为豁免变松而漏掉真问题（例如有人在 future 导入文件里写注解名当表达式用），补一条测试：注解名在**非注解位置**出现时仍要报。
