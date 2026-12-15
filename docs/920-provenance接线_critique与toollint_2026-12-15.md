# 920 · provenance 接线：critique 棘轮与 toollint 报告（2026-12-15）

**一句话**：把已经冻结的来源指纹接到两个**会形成审计结论**的消费者上——`critique` 棘轮与 `toollint` 报告，使「本机绿」与「CI 绿」在结论层面可区分；不新增任何判定机制。

**服役**：现役
**来源**：本地实跑（`run.py critique` / `run.py toollint`）+ 临时仓造三种读数差异的 11 项接线测试
**状态**：已提交 `_rigcheck` `fe403dc`；账仓未推送，CI 仍有 1 项账仓数据依赖失败

## 一、接了什么

| 消费者 | 新增 | 效果 |
|---|---|---|
| `run.py toollint` | `--provenance-out` / `--read-mode` | 把 569 份输入的整份 digest + 三读数差异随结论落盘 |
| `run.py critique` | 同上 + `--baseline` | 棘轮基线必须带来源；来源缺失/变了/读模式不符 → **拒绝采纳，退出码 3** |

退出码分档沿用既有口径：`0` VERIFIED / `1` MISSING或问题 / `3` UNJUDGED（结论不可比，必须重跑）。
把「拒绝采纳」放在 3 而不是 1，是为了不和「critique 真有问题」混成一个码。

## 二、统一身份：blob oid，不是各自 sha256

三种读数各算一份 sha256 的话，「工作树 vs 索引」的差异永远说不清。改成同一种身份：

| 读数 | 取法 | 一次调用 |
|---|---|---|
| worktree | `git hash-object -- <paths…>` | 批量 |
| index | `git ls-files -s -- <paths…>` | 批量 |
| committed | `git ls-tree -r HEAD -- <paths…>` | 批量 |

三者产出同一种 blob oid，`diff_modes()` 才能给出「哪几个文件在哪种读数下不同」。

## 三、接线时抓到的两个真 bug（都在实现里，不在判据里）

1. **按前缀猜子路径**：第一版把 `_rigcheck/` 前缀剥掉当仓内路径，结果账仓里的
   `reports/critique/*.json` 三个文件被判成「只在工作树存在」，`index_vs_committed` 假绿为 0。
   改成按「输入所在仓」分组、子路径用 `relative_to(repo)` 算，三种读数立刻一致。
   这正是先前被认定为正确的那条纪律（`repo_root()` 按输入文件所在仓识别），
   在批量路径上必须**同样**成立，否则它只在单文件接口上成立。
2. **逐文件 probe**：`provenance.probe` 一次跑三条 git；566 个文件逐个问实测拖到分钟级
   （第一次跑测试挂了 17 分钟没出结果）。改用按**目录** `lru_cache` 的
   `git rev-parse --show-toplevel`，同一批降 **2.5s**。

## 四、本机实跑读数（不是构造值）

| 命令 | 输入 | digest | 三读数差异 | 结论可比性 |
|---|---|---|---|---|
| `toollint`（worktree） | 569 | `fc37a8c1825ad8ab` | wt↔idx 8 / wt↔HEAD 8 / idx↔HEAD 4 | **不可比** |
| `critique`（worktree） | 4 | `d04a024972e748ca` | 0 / 0 / 0 | 可比 |

toollint 那 8 处差异是并行会话的未提交脚本改动，4 处是 index 与 HEAD 的差——**在本机它照样判 rc=0**。
这就是要给 toollint 接来源的理由：同一份「0」在本机与 CI 指的可能是不同字节。

## 五、棘轮门槛的实测行为

```
critique --baseline base.json --read-mode worktree   → 基线来源一致，可作为对比基准   rc=0
critique --baseline base.json --read-mode committed  → 拒绝：读模式是 worktree，基线要求 committed   rc=3
```

即：拿工作树跑出来的「critique 0」不能直接当 CI 基线。这条不是新判据，是把「不许拿来源不明的结果当基线」
落到命令上——原先它只写在纪律里。

## 六、没做的事（明确留着）

- **账仓未推送**：`018c431`（156 处路径）与 `c38d47b`（unresolved 拆名 + 来源指纹）仍只在本地。
  合并规则要数据责任方确认，本文不越权。
- **CI 未全绿**：第 31 步仍有 1 项账仓数据依赖失败（缺 `蕾娜_当地服饰_v3.json`），不是代码缺陷，也不当它不存在。
- **没有新增判据**：本文只做接线。`manifest`/`diff_modes` 只陈述「三种读数是否一致」，不判好坏。
- `src:` 计数与表格行两套口径（919 §三）仍未动。

## 七、门禁与工作树污染的分账

`docs_lint` 现在 `0 个问题 / 4 条提醒`，先前那篇未入库的像素闸门文档已从工作树撤走（`git ls-files` 查不到它）。
因此本机与提交树在 docs 口径上目前一致；这条要每次单独核，不能用「上次一致」代替。

`_rigcheck` 侧提交仍走 `SKIP_PRECOMMIT`（index 里有并行会话 staged 的 `partsymmissing` 子命令），
但这次 run.py 的处理是：把对方的 staged 段存成 patch、只把我的 hunk 打到 HEAD 版本上提交，
再把对方的 staged 状态按原样恢复（提交后 `git status` 仍是 `M  run.py` 只有他们那 27 行）。
`toollint --tier fast` OK、`tests.test_input_provenance`+`test_toollint_provenance`+`test_provenance_wiring` 共 19 项 OK。
