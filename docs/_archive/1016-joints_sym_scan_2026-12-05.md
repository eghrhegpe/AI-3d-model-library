# 从「点名」到「扫盘」：一个检查件怎么悄悄漏看的

> 摘要：`joints/joints_symcheck.py` 原来写死 5 条 `…/.work/tripo_redo/joints.json`。名单不会跟着资产长，于是新件/换了 `.work` 子目录的件**永远不被查**——而输出看起来完全正常。改成扫盘后，读数一落盘就自动进检查，原来那 5 条一条不丢。
> 服役：证据
> 来源：本机实测（磁盘扫描 + 夹具等价测试 5 条 + toollint 253 脚本 + 226 条回归）
> 状态：已落地（P2 第二档试点，规则 25 存量 59 → 54）

## 一、这类 bug 为什么比「难看」严重得多

写死资产名的两种形态要分开看，`docs/1015` 处理的是第一种：

| 形态 | 例子 | 后果 |
|---|---|---|
| **表**（每件一行的事实） | Tripo 的源件名 / Rig 前缀 | 改名后查不到对象，但**会报错**——看得见 |
| **名单**（只查这几件） | `joints_symcheck` 的 5 条路径 | 新件根本不进检查，**不报错**——看不见 |

第二种的坏处是「绿着但少看了一件」。它比红更贵：红了会有人看，绿了没人看。而且它天然扩散——每多一件资产，覆盖率的缺口就大一分，缺口本身不出现在任何一行的输出里。

## 二、改法：判据不动，只换「找谁」

`fix_joints_sym.PAIRS` / `X_TOL` / `Z_TOL` / `check()` 全部不动（那是判据单点，`R14-F6` 说好了共用）。只把**选目标**这一步换掉：

```python
def candidates(root):          # 原来：CANDIDATES = ["千恋万花-丛雨/.work/tripo_redo/joints.json", ...]
    for base in asset_dir_candidates(root):        # 主仓 / rigcheck-assets / rigcheck-dist 三头
        for p in sorted(base.glob("*/.work/*/joints.json")):  ...
```

跨根是必须的（`docs/714` 账本搬家）：资产目录可能住在三个根里，`asset_dir_candidates` 把三头都列出来。

## 三、两个差点漏掉的细节

1. **`MISS` 不能变成静默**。原来名单里的路径缺了会打 `MISS`；扫盘之后「缺」就等于「不出现」，于是「扫到 0 份」会被读成「全都对称」。补了 `orphans()`：有 `.work/` 但没有任何 `joints.json` 的资产打 `SKIP …（这一腿没跑过，不是对称）`，末尾再打一行 `扫到 N 份 / 跳过 M 件`。
2. **工具仓自己的 `.work` 不是资产**。第一次跑就把 `_rigcheck/.work` 报成「跳过 1 件」——那是我自己的工作目录。`orphans()` 跳过 `_`/`.` 开头的目录。

## 四、怎么证明没少扫

`TestJointsSymScan` 5 条：

- **等价**：夹具里造出原来那 5 条路径 → `candidates()` 的结果集**逐条等于** `LEGACY`（换写法丢一件就是这条红）；
- **覆盖**：夹具里多一个 `千恋万花-蕾娜/.work/tripo_redo/joints.json` → 出现在结果里，**代码一行没改**（这条就是本次的全部意义）；
- **SKIP 语义**：有 `.work` 无 joints → `orphans()` 认得，`main()` 输出含 `SKIP` 与 `扫到 5 份`，且**不含 `MISS`**；
- **不误报**：`_rigcheck/.work` 不进 `orphans()`；
- **规则 25 归零**：该文件在 `hardcoded-asset-name` 里必须 0。

真树跑：本 checkout 没有资产 `.work`（资产在 `rigcheck-assets` sparse 里只有 `说明.md`），输出 `扫到 0 份 / 跳过 0 件`——空跑不报错，符合预期。

## 五、余下的同类件，按这个模板走

`docs/1015` §四第二档还剩 9 件，全是 CDP/浏览器件（`dimension_check`、`render_registry_check`、`v3d_check`、`vmode_check`、`viewer_a11y_check`、`viewer_contract_check`、`variant_*`、`parts_tab_check`、`tab_insights_check`）。它们和 joint 检查的差别是：**默认目标写死，且改完必须在真浏览器上跑一遍才算验过**。

所以下一件的做法要分两半：

1. **选目标**照本文学——从 `status.json` 派生（例如「第一个 >1 服装的资产」），配置覆盖仍然保留 `--asset`；
2. **验证**：夹具测「派生结果 == 原来的字面量」（当前快照下行为不变），真浏览器那一遍需要你这边起 serve，我改完把命令给你。

这样改的风险上限是「选了同一个资产，页面行为不变」；不这样改的风险上限是「新资产永远没人看它的首屏」。

## 六、验收

- `toollint/hardcoded-asset-name：新增 0 / 存量 54`（59 → 54，`joints_symcheck` 清零）
- `toollint/index：253 个脚本 / 未挂 0`
- 回归 221 → **226**
- `docs_lint` 0 问题 / 20 条提醒
