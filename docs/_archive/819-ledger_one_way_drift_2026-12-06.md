# docs/819 — 账本只往一个方向错：12 件，12 件都比事实乐观

2026-12-06 · 关联 `docs/818`（卡↔代码落差）、`docs/790`（verdict 优先级）

> 一句话：你说是「常态」，实测比常态更整齐——**12 件里 12 件账本都比首屏乐观，一致的 0 件，账更保守的 0 件**。100% 单向偏移不是随机误差，是账本只能写一次 PASS、之后没有降级路径。
> 服役：证据
> 来源：用户「反正绑定稀烂，状态与事实不符是常态了」
> 状态：已落地（只读度量）

## 一、先把"不符"分成方向

不一致有两种，性质完全不同：

- **账比屏松**（账写 `PASS_WITH_LIMITS`，屏算 `SPLIT_BLOCKED`）：危险。交付的人看账，以为能交。
- **账比屏紧**（账写 FAIL，后来修好了没回写）：只是没更新，不误导。

如果两者都有，说明是噪声；只有前者，说明是**机制**。

## 二、实测

`python3 _rigcheck/run.py ledgerdrift`（只读，不开 Blender）：

```
账本 vs 首屏（12 件）：账更乐观 12 ｜ 一致 0 ｜ 账更保守 0
```

| 资产 | 账（asset.json） | 屏（今天重算） |
| --- | --- | --- |
| 丛雨 | `PASS_WITH_LIMITS` | `SPLIT_BLOCKED` |
| 芳乃 | `PASS_WITH_LIMITS` | `SPLIT_BLOCKED` |
| 芦花 | `PASS_WITH_LIMITS` | `SPLIT_BLOCKED` |
| 莲 | `PASS_WITH_LIMITS` | `SPLIT_BLOCKED` |
| 茉子 | `PASS_WITH_LIMITS` | `DEFORM_FAIL_KNOWN` |
| 小春 | `PASS_WITH_LIMITS` | `DEFORM_FAIL_KNOWN` |
| 战舰独角兽 | `PASS_WITH_LIMITS` | `DEFORM_FAIL_KNOWN` |
| 碧蓝独角兽 | `PASS_WITH_LIMITS` | `DEFORM_FAIL_KNOWN` |
| 蕾娜 / 所长 / 百可花 / 静羽 | `PASS` | `PASS_NO_DEFORM` |

四个 `SPLIT_BLOCKED` 全部来自 12-05 23:55 那份旧 `reports/split/*.json`，四个 `DEFORM_FAIL_KNOWN` 来自今天重算的形变读数，四个素材件是分类问题（`bind="-"` 走不到 `NOT_DELIVERED`）。

## 三、机制：verdict 是"交付时的一次性断言"

`tools/asset/manifest.py` 只在 `deliver` 跑完时写 `verdict`。之后发生的任何事——拆件复测 FAIL、形变超线、GLB 重导、贴图重接——**都不会回写这个字段**。

于是账本天然只能记住"最后一次成功交付那一刻的判断"。它记录的是**曾经最好过**，不是**现在**。

这不是谁偷懒，是数据模型缺一条：`verdict` 没有"失效/降级"状态，只有 `known_limits` 用来登记缺陷，但登记缺陷不会改 verdict。

## 四、能修的三处（按便宜到贵）

1. **只报（已做）**：`ledgerdrift` 每次交付前跑一遍，rc=1 就说明这批账不能直接引用。零风险。
2. **加黄旗**：在 `status` 每个资产上挂 `LEDGER_AHEAD`（账比屏松就黄），让首屏自己说出来。要注意并行会话在改首屏，别抢。
3. **回写通道**：`manifest --downgrade <verdict> --reason`，把"账要降"做成显式动作，带理由与时间。这样"降级"和"伪造"能区分开——降级必须留原因。

第 3 条是真解，但它改的是账本写入语义，需要先定一件事：**同一件资产的 verdict 允不允许随时间变差**。
现在的隐含答案是不允许（所以只能靠 `known_limits` 侧写），这才是"账与事实不符"的根。

## 五、和"绑定稀烂"分开看

这两件事经常被混成一句抱怨，但代价完全不同：

| 层 | 现状 | 能不能修 |
| --- | --- | --- |
| 资产质量 | 4 件拆件 FAIL、4 件形变超线、4 件素材 | 能，但要一件一件重做，慢 |
| 账本可信度 | 12/12 单向乐观 | 能，改数据模型，快 |
| 首屏可信度 | 读 12-05 的旧 split 文件 | 能，接通道，中等 |

账本不可信会让"质量修复"变成无底洞：修了不知道有没有修好，因为账不会变。所以**先修账本，再修资产**——这是我建议的顺序。
