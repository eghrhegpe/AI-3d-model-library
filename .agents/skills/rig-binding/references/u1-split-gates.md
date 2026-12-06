# U1 拆件验收 · 门禁索引：命令 → 判据 → 判词 → 权威

绑定侧所有「能拦人」的检查都在这张表。没列进来的，就是只报不拦。

**本表不写数值。** 阈值一律以 `python3 _rigcheck/run.py spec` 的输出为准——那是从脚本 AST 读出来的当前常量，改代码当天就跟着变；手抄在表里的数会在下一个 commit 变成假话（`docs/794` 就是这么发现 `splitgate` 阈值被复述了四遍）。

## U1 拆件验收

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `splitgate <blend\|glb>` | G1 件数 / G2 最大件顶点 / G3 材质 / G4 眼件 / G5 逐件绑定 / G6 单件面数 | 任一 ERROR → `SPLIT_FAIL`，退出码 1 | `docs/793` |
| `split --blend` | 同上读数，薄封装，无自有阈值 | 转发 `SPLIT_PASS` / `SPLIT_FAIL` | `docs/793` |

判据来源：`docs/1003` 只允许两条拆件理由——材质分区/遮盖、跨关节长壳自建骨链；反对 100+ 件乱拆。

**S4a 整模件不是免检，也不是必 FAIL**：先在 DCC 本地拆（连通域 / 按材质，分离保留 UV 层）再跑 `splitgate`。
G1/G2/G6 能不能过取决于源件本身的连通块数与材质数（单体单材质件拆不到 G1 要求的件数）；
G3 材质数、G4 眼件**不因拆件改变**——拆件不新增材质，也不会长出眼球。跑完再判，别预判。

## U2 绑骨（骨与皮）

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `cover --blend --isolate <区间>` | 骨轴圆柱按方位分桶，有顶点的桶占比 | `COVERED` / `PARTIAL` / `EXPOSED` | `docs/782` |
| 同上 | 该骨周围顶点数 `n` | `n=0` → 真缺件 | `docs/788` |
| 同上 | 半径 `R` | 默认随骨长缩放并夹在上下限；细肢体显式 `--radius 40`；**禁止**只为凑数把 `R` 放大 | `docs/788` |
| 截面法（临时脚本） | 骨轴点是否落在同高度肉环内 | 环外即骨偏 | `docs/787`（结论其后被更正） |
| `inside` | 有符号距离 | **已降级为参考**，会假绿，不可作判据 | `docs/776` |
| `solid` | Van Oosterom–Strackee 立体角 | 包住层数（`SOLID`/`THIN`） | `docs/778` |

## U2 绑权

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `weights --deg 20 --thr 2` | 转一根控制骨，看谁真的动了 | `moved` / `pure` / `purity` | `docs/774` |
| 同上 | 非本区主导骨占比 | `LEAK` | `docs/774` |
| `normals --blend` | 法线朝外性 | `FLIPPED` / `DOUBLE` | `docs/780` |
| `controls --blend` | 控制骨口径整轮复测 | 失败率读数（不设阈值） | `docs/763` |

## U3/U4 动作

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `walkgen --blend` | 关节行程 / 落盘误差 | `PASS` / 超线 | `docs/767`–`771` |
| `limits --blend` | 膝/肘角度上下限 | `OK` / 超限 | 同上 |
| `playback --blend` | 动作能否播、有无炸帧 | 可播 / 不可播 | 同上 |

## S6 交付验收

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `deliver --poses` | glb_gate + 指针 sha | `PASS` / `PASS_WITH_LIMITS` | `docs/002` |
| `status` | 首屏 verdict 优先级 | `SPLIT_BLOCKED` > `DEFORM_FAIL_KNOWN` > `PASS_NO_DEFORM` > `PASS` | `docs/790` |
| `shots` | 识图六项 | 能看 / 不能看（人眼） | `docs/791` |

## 只报不拦的（不要当成门禁）

`cover`、`solid`、`inside`、`weights`、`normals` 本身都只出读数，退出码不拦。要拦必须：
① `splitgate` 这类带 `ERROR` 判据的；② 或把读数接进 `status_scan`（目前只有拆件接了）。

`split` 不是独立判据了——它转发 `splitgate.judge()`，只有一个真源（`docs/793`）。

全量「判据 → 权威文档 → 当前阈值」见 `docs/795`，机器可读版是 `run.py spec --md`。
