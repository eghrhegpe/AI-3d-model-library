# 828 · 命令块收敛：viewcompare 抄 4 份 → 1 份，迁移前言退场

> 一句话：**跨文件重复的 4 行命令块是「看不见的漂移源」**——`viewcompare` 的调用在 4 张 S3/S5 卡里各抄了一份，这次收进 `viewcompare.md` 一处，另加 E14 守卫（多行命令块跨文件重复即红）。
> 服役：证据
> 来源：用户「继续优化」（接 `docs/827` 引用层禁令清零）
> 状态：2026-12-06 落地

## 一、查出来的三类重复

禁令清零后，剩下的重复只剩三种，都不是措辞问题而是**同一份事实写了两处以上**：

| 类型 | 位置 | 份数 |
|---|---|---|
| 多行命令块 | `viewcompare` 调用（`g1-variant-selection` / `g1-white-model-check` / `g2-texture-first` / `g2-texture-patch`） | 4 |
| 单行读数命令 | `glb_uv_peek … --json … --uvmap …`（`s5a` / `s5b`） | 2 |
| 迁移前言 | `route-tripo` / `u2-bind-core` 头部两行；两张指针卡各两行叙事 | 4 处 |

跨文件完全相同行：改前 9 行，改后 1 行（`| 归档 / 命名 / 四同步 |` 分工表行，各卡表格需自洽，接受保留）。

## 二、viewcompare 收成一份

新建 `references/viewcompare.md`（第 37 份），承载：

- 骨架 + 参数表（`--models` / `--ref-front/-back` / `--mode` / `--views` / `--outdir`）；
- 两种现用形态的完整块（灰模三视角 = 选版/体检；`tex` 四视角 = 改前后/多档）；
- 产物（`view_compare_grid.png` + 每版每视角）与「缺 grid = 没跑成功」；
- 边界：`compare-shots` 是另一口径、不出 grid；单版用 `shots`；判词归用户。

四张卡各改为一句话指针，保留本卡特有的「干什么」和期望产物：

| 卡 | 保留 |
|---|---|
| `g1-variant-selection` | 灰模三视角、`--models` 给全部版本 |
| `g1-white-model-check` | 灰模三视角；`compare-shots` 边界段下沉到 `viewcompare.md` |
| `g2-texture-first` | `shots` 单行仍在（本卡观感复核的入口），多档同框指过去 |
| `g2-texture-patch` | 改前/改后同框指过去，`--models` 示例保留在指针句里 |

理由：这两处已经**开始分叉**（`gray` 三视角 / `tex` 四视角），继续抄下去就是同一个 flag 在四份里慢慢变得不一致——`docs/826` 的教训是「摘要表最危险的地方不是长，而是它把判据抄了一遍」，命令块同理。

## 三、迁移前言退场

`route-tripo` / `u2-bind-core` 头部的两行「2026-12-06 自生成侧迁入…生成侧原位置已改为指针」压缩成一行；两张指针卡（`tripo-rig-animation` / `u2-bind-pointer`）的迁入叙事删掉，只留标题 + 一行跳转。

判据：**迁移是一次性动作，迁完它就没有运行期价值**——叙事留在 `docs/793`，reference 里只留「口径在哪」。净减 6 行。

## 四、新增 E14：命令块不跨文件抄写

```python
# 判据：去掉空行与首尾缩进后完全相同，且正文 ≥2 行
```

- **≥2 行**才判：单行调用（`shots --glb …` 出现在 7 份里，但每份 flags 不同）属于用法示例，各卡各写。
- **归一化后完全相同**才判：与 `docs/826` 试过又弃掉的行级 3-gram 不同——那次抓的是「同义改写」，实测假保护；这次抓的是「原样复制」，能对上。
- `--selftest` 第 8 例：两份 reference 放同一段两行命令块 → E14 必红。改前状态（4 份拷贝）也会红，这是它存在的理由。

`ENTRY_REV` 7→8，`entrycheck` 19 行。

## 五、验收

| 检查 | 结果 |
|---|---|
| `run.py entrycheck` | 19 行全绿 `ENTRY_OK`；E14「无重复块」 |
| `infrastructure/docs/entry_check.py --selftest` | 8 例全过，E14 能单独红 |
| `docslint` / `skill_cmd_check` / `skillnum` / `unittest` | 0 问题 / `SKILLCMDS_OK` / 0 处 / 11 tests OK |
| 规模 | references 36 份 3028 行 → **37 份 3058 行**（+1 文件 +30 行） |
| 跨文件完全相同行 | 9 → 1 |

## 六、局限与失败预案

- **多一次跳转**。四张卡执行到「渲染」时要多读一份 `viewcompare.md`。这是用一次读换四处不漂移；若实测四次里有三次都要回读同一份，说明该卡与 `viewcompare` 本就该合并——那时再并，而不是把块抄回去。
- **E14 只防「原样复制」**。同义改写的重复仍然只能靠 `docs/825` 的人工比对（3-gram 实测无效）。这条守卫的置信度是「高但窄」，别当成全面去重。
- **行数净增 30** 是新建文件的结构成本，不是内容膨胀：同义内容减了（4 块 → 1 块 + 4 指针，-6 行前言），差额是 `viewcompare.md` 的参数表与边界段。
- **失败预案**：若 E14 在正常新增里频繁假红（例如两份卡确实需要同一段两行命令），把判据阈值抬到 ≥3 行，并在本文档记下触发的那一对。

## 七、遗留（未做）

- `tripo-rig-animation` ↔ `u2-bind-pointer`：删掉前言后两卡各 3 行，3-gram 相似度仍高，但已不再有重复内容行；合并要改 12 处链接、净收益 ~2 行，判定为**不值得**，结案。
- `run.py doctor` 4 项存量红（`status` / `table` / `critique` / `viewer_types`）仍未处理。
- `g2-smart-uv.md` 208 行是全包最长的一份，是否按「UV 闸门 / 岛处理 / 重展策略」拆成三份，取决于它实际被整读的频率（`visual-regression-probe` 那类低频卡不值得拆）——需要先有读取日志再决定，本轮不动。
