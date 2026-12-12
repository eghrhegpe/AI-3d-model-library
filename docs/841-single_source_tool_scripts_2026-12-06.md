# 841 · 同一条口径的第二份实现：toollint 数盘、docgen 数 HEAD

> 一句话：**tools 侧 `_scripts` 数的是盘上 glob，docs 侧的 `docgen._tool_counts` 数的是工具仓 HEAD——同一个数两处实现，于是并发会话在写新脚本时，toollint 连报「未挂 1 / 016 未覆盖 1 / 新增未收编 1」三条假红。** 已把 `_scripts` 对齐到 HEAD。
> 服役：现役
> 来源：用户「继续分析吧」（接 docs/840 的"两处口径"线）
> 状态：2026-12-06 落地

## 一、现象

doctor 在本轮末尾连红 `table` + `toollint`，报的却是刚被别人写出来的三个文件：

```
× 未挂进 docs/016 的工具 1 个： test_bind_gate
× 新增未收编的根级脚本 1 个： legend_render.py
× docs/016 未覆盖的脚本 1 个： tests/test_bind_gate.py
```

而主仓文档按 HEAD 计数（`docgen._tool_counts`，注释里写得很清楚：**别人正在写的 WIP 不该让主仓文档当场变假**），永远追不上盘上 glob。

## 二、修法

`toollint._scripts()` 原来是 `here.glob("*.py")`，改成先问 `git -C here ls-tree -r HEAD --name-only`，只取根级 `.py`；git 不可用才退回 glob。

改完三条红当场消失，只剩 `legend_render.py` 一条——它是并发会话新提交的独立 CLI（PIL 画分件图例），确实没有调用方，按「冻结即止损」并入 `scripts_root_baseline.FROZEN`，注释写明来源。

## 三、这一轮真正学到的东西

「同一口径两处实现」今天已经出现两次，形状不同但病根一样：

| 实例 | 一处口径 | 另一处口径 | 后果 |
|---|---|---|---|
| 工具计数 | `docgen` 数 HEAD 根级 `.py` | E20 初版数 HEAD 全深度 `.py` | 误红 7 件 |
| 脚本名单 | `docgen` 数 HEAD | `toollint._scripts` 数盘 | 并发 WIP 误红 3 条 |

**共同点：两处都在算"现在有几件"，但"现在"的定义不同——一个是已提交的事实，一个是盘上的现场。** 文档要的是前者（可复现），守卫要的是后者（能拦人），分歧本身没错，错在两边都以为对方跟自己一样。

## 四、验证

- `toollint` → `OK`；
- `table --write` → `[OK] E20 文档 [340] / 工具仓 HEAD 340`；
- 并发会话仍在提交（本轮末尾 HEAD 从 334 → 338 → 340），E17 因对方新写的一篇 `docs/1046-首屏判定出口体检_2026-12-06.md` 尚未入索引而红——**这是对方的在制品，不是我该动的东西**，写在这里备查。

## 五、局限与失败预案

- **`_scripts` 改 HEAD 后**：本地刚写完、还没 commit 的脚本不再进 `未挂` 检查——这正是设计意图（与 docgen 一致），但也意味着"忘了登记"要等到提交后才会被抓到。够用，因为登记本来就该和提交一起做。
- **E20 在并发提交下会翻红**：它读 HEAD 的瞬间与文档生成瞬间不同步。已接受，规矩是"工具仓先提交、再 `table --write`"；若同一秒内还有别的会话在推，重跑一次即可，不另做容差。
- **没做**：把 `_scripts` 的 git 逻辑抽成公共函数给 docgen/E20/toollint 三处共用。三处现在**同口径但三份实现**，下一轮若要彻底消掉这类 bug，应该抽 `tool_scripts(head_only=True)` 一个函数，三处都调它——本轮没做，因为要动 `docgen` 的 import 链。
