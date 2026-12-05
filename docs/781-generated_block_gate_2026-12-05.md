# 生成物别再手工合：`table --check` 进 CI，冲突只剩一条解法

> 一句话：今天三次 CI 红里两次是「生成块漂了」——`docs/README.md` 的索引、`docs/016` 的工具计数、根 `README` 的计数。它们全是 `<!-- auto:xxx -->` 生成物，却一直只在本机 `doctor` 里拦。更糟的是文档里到处写着 `table --check`，而 argparse **根本不认这个旗标**，照着敲会直接 usage 报错。
> 服役：证据
> 来源：本机实测（argparse 报错复现 + 干净树五仓复验 + 210 条回归 + CI 47526151279 之后的实测漂移）
> 状态：已落地

## 一、先复现：文档教的命令是假的

`docs/773` 和 `docs/775` 都写「`table --write` 加 `--check`」，结果：

```
$ python _rigcheck/run.py table --check
run.py: error: unrecognized arguments: --check
```

默认不带旗标本来就走 check 分支，所以功能一直在，**只是命令名对不上**——这类「文档说的和 CLI 认的不是一回事」比缺功能更磨人：人照着敲一次失败，就学会了绕过闸门。

修法：`--write` 与 `--check` 做成互斥组。默认仍是 check，显式旗标是为了让流水线能自证「我跑的是检查不是写盘」。

## 二、再量：闸门不跑，漂了整周也没人知道

在干净工作区直接跑 `table --check`，一次报 5 块过期：

```
× docs/016: 行内块 auto:tool-count 与实际不符（文件里 '248'，实际 '250'）
× docs/README.md: 生成块 auto:docs-index 已过期（磁盘 256 行 vs 现算 256 行）
× README.md / docs/README.md: auto:tool-count-short '248' vs '250'
```

这 5 块是别的会话加了两篇文档、两个脚本之后自然漂的——**本地 doctor 能拦，CI 拦不住**，因为 CI 的 docs 步骤只跑 `docs_lint`，而 `docs_lint` 明确不查生成块（实测：把 016 的 249 改成 248，`docs_lint` 仍然 0 问题）。两条闸各管一半，中间那条缝正好是今天反复踩的地方。

顺带修了一句误导文案：行数相同而内容不同时，原来报「磁盘 256 行 vs 现算 256 行」，读起来像没错。现在写「同为 256 行但内容不同」——加一篇文档、索引条目挪一位，就是这种形态。

## 三、落地

| 件 | 内容 |
|---|---|
| CLI | `table --check` 真存在；`--write` 与 `--check` 互斥（argparse `mutually_exclusive_group`） |
| CI | 新步骤「生成块新鲜度（run.py table --check）」，接在 docs_lint 之后、回归之前；失败时把 `×` 行打成 `::error::` 并点名「本地跑 table --write 后一起提交」 |
| 文案 | `docgen` 过期提示区分「行数不同」与「同 N 行但内容不同」 |
| 测试 | `TestTableGate` 四条：旗标可接受且干净树 rc=0；`--write --check` 互斥；`mock` 掉 `docgen.check` 返回问题时 rc=1；**CI 工作流里必须真有这道闸**（防止哪天有人把步骤删了而没人发现） |

回归 **206 → 210**。

## 四、为什么没做「索引按编号区间分片」

`docs/773` 里我给 P1 排的第一步是「索引分片」，理由是 243 篇共用一个 `auto:docs-index` 块、并行会话必冲突。落地时改判了：

- 今天的冲突**不是文件级 merge 冲突**，是「生成物被手工编辑 / 忘了重生成」——三次红全是这一类；
- 分片要动 `docgen`、`docs_lint` 的全量清单判据、`docs/README.md` 256 行、外加二十来个新文件，而兄弟会话正在同一片文档区高频改动，风险明显高于收益；
- 而 `--check` 进 CI 之后，冲突只剩一条解法：`table --write` 后提交。**生成物不需要被合并，只需要被重算。**

分片留作备选：如果将来真出现「两个会话同时加文档、索引块天天撞」的形态，再按区间拆，那时上面这条「重算而非合并」的原则照样成立。

## 五、验收

- 本地：`table --check` 0 块；回归 210 OK；`docs_lint` 0 问题。
- 干净树（五仓齐拉）：`docs_lint` 0、`toollint/index` 未挂 0、回归 OK、`table --check` 0。
- CI：新步骤随下一次工具仓 push 生效（本轮 `47526151279` 之后）。
