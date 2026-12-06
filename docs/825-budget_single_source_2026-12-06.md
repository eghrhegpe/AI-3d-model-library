# 825 · 预算阈值三处抄写 → 单源：包内只写档名，数值只住 `BUDGET_TIERS`

> 一句话：**同一组数字写在三个文件里，就是三次「调档只改两处」的机会**——本轮把技能包里的面数/骨数抄写清零，加 E13 守卫。
> 服役：现役
> 来源：用户「继续」（接 `docs/824` §三「阈值三处单源化」）
> 状态：2026-12-06 落地

## 一、问题

`rigcheck_util.BUDGET_TIERS` 是真源（`pc: tri 80000 / bones 150`、`mobile: 35000/90`、`vrchat-pc: 32000/75`、`quest: 7500/75`）。但同一组数被抄进了三处说明文字：

| 文件 | 抄法 |
|---|---|
| `3d-asset-pipeline/SKILL.md` §八条硬闸 3 | 「PC ≤8 万面；骨数按 BUDGET_TIERS（PC 150 / 移动 90 / VRChat-PC·Quest 75）」 |
| `3d-asset-pipeline/references/hard-rules.md` 闸门速查 | 同上，格式略有差异 |
| `rig-binding/references/u2-bind-core.md` 预算段 | 同上，且带一句「不过门禁不许开绑」 |

漂移场景很具体：某天把 pc 档从 150 调到 140，改常量 + 改 `docs/`，技能包三处照旧显示 150——读者按包里的数准备资产，进门被 `rigfit` 拦下，然后开始怀疑是工具错了。

## 二、改法

包内只保留**档名**与指针，数值不落地：

> 面数与骨数按 `rigcheck_util.BUDGET_TIERS` 四档（pc / mobile / vrchat-pc / quest，含手指链；数值只在该常量里改）

三处全改，抄写数 3 → 0。顺带把 `u2-bind-core` 那句「不过门禁不许开绑」改成「过门禁才开绑」，该份引用层基线 3 → 2。

**没动 `BUDGET_TIERS` 本身，所以不需要 `BUDGET_REV +1`**——那是「判据变化」的计数器，本轮只改文档表述。

## 三、E13 守卫（rev 6）

判据：`.agents/skills/**/*.md` 里不得出现预算阈值的已知抄写形态——`PC 150`、`≤8 万面`、`150/移动 90`、`Quest 75`；含 `--bones` 的命令行示例豁免（那是 CLI 用法，不是阈值声明）。

`--selftest` 已验证：描述里塞「面数 PC ≤8 万面」→ E13 单独红，其余六条不误报。

改后 `entrycheck` 18/18 绿，`docslint` 0 问题，`skillcmdcheck` OK，单测 11/11。

## 四、故意没动的

- **`s4a-smart-uv` 的「≤80,000 三角面 / ≤40,000 四边面」保留**：那是 Tripo 网页 Smart UV 的服务上限，不是本项目的预算档，改它的时机由服务商决定。把它塞进 `BUDGET_TIERS` 会让两套东西被迫同进退。
- **没合并 `hard-rules` 的闸门速查表**。它和 SKILL.md「八条硬闸」仍重叠 7 行（`docs/824` §三），本轮只解决数值重复；表结构合并要动 `tutorial-map` 的 5 处指向，单开一轮。
- `rig-binding/SKILL.md` 里的 `--bones 150 --tier pc` 命令示例保留：那是「怎么用」，跟着 CLI 走。

## 五、局限 / 置信度 / 失败预案

- E13 是**已知形态**匹配：把阈值写成「150 根骨 / 8 万面」就能绕过去。它防的是复制粘贴，不是语义重复；要防语义得做数字-常量对拍，成本更高。
- 阈值从包里消失后，读者要多一步才看到数。补偿是那句话本身给了常量名与档名，`run.py rigfit` 的输出里也带现值。
- 置信度：三处抄写是硬事实（高）；「以后调档不会再漂」取决于是否有人绕过 E13（中）。
- 失败预案：若有人抱怨「看不到具体数」，先给一条读取命令（`python -c "import sys;sys.path.insert(0,'_rigcheck');import rigcheck_util;print(rigcheck_util.BUDGET_TIERS)"`），再考虑是否让 `run.py brief` 直接打印当前档位——**回写文档是最后选项**。
