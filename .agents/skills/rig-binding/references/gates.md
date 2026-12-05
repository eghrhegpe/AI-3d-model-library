# 门禁索引：命令 → 判词 → 阈值 → 文档

绑定侧所有「能拦人」的检查都在这张表。没列进来的，就是只报不拦。

## S2 拆件

| 命令 | 判据 | 阈值 | 判词 | 文档 |
|---|---|---|---|---|
| `splitgate <blend\|glb>` | G1 件数 | ≥8 | ERROR | `split_gate.py` |
| | G2 最大件顶点占比 | ≤0.45 | ERROR | |
| | G3 材质数 | ≥3 | ERROR | |
| | G4 眼部件 | 左右各≥1 | ERROR | |
| | G5 逐件绑定（`--strict`） | 每件都带骨架 | ERROR | |
| | G6 单件面数占比 | ≤0.60 | ERROR | |
| `split --blend` | **splitgate 的读数视图**（薄封装） | 无自有阈值 | 转发 SPLIT_PASS / SPLIT_FAIL | `docs/793` |

判据来源：`docs/1003` 只允许两条拆件理由——材质分区/遮盖、跨关节长壳自建骨链；反对 100+ 件乱拆。

## S3 绑骨（骨与皮）

| 命令 | 判据 | 阈值 | 判词 | 文档 |
|---|---|---|---|---|
| `cover --blend --isolate <区间>` | 方位桶有顶点的比例 | <0.60 EXPOSED / <0.90 PARTIAL | 见 SKILL | `docs/782`/`788` |
| 同上 | 该骨周围顶点数 `n` | **0 = 真缺** | 缺件 | `docs/788` |
| 同上 | 半径 | 固定 40mm | 不许 len×0.6 | `docs/788` |
| 截面法（临时脚本） | 骨轴点是否落在同高度肉环内 | 环外 >10mm 即骨偏 | 骨偏 | `docs/787` |
| `inside` | 有符号距离 | **已降级为参考** | 不可作判据 | `docs/778` |
| `solid` | 广义缠绕数 | SOLID≥0.5 / THIN≥0.1 | 包了几层 | `docs/781` |

## S4 权重

| 命令 | 判据 | 阈值 | 判词 | 文档 |
|---|---|---|---|---|
| `weights --deg 20 --thr 2` | 转控制骨后动了的顶点占比 | `PURE_W=0.2` | moved / pure / purity | `docs/774` |
| 同上 | 非本区主导骨占比 | >10% 报 LEAK | LEAK | 同上 |
| `normals --blend` | 翻面/双面 | FLIP_W=-0.5 | FLIPPED / DOUBLE | `docs/780` |
| `controls --blend` | 控制骨口径整轮复测 | 失败率 | 46%–98% | `docs/763` |

## S5 动作

| 命令 | 判据 | 阈值 | 判词 | 文档 |
|---|---|---|---|---|
| `walkgen --blend` | 关节行程 / 落盘误差 | 行程 291.7mm、误差 ≤0.5mm | PASS | `docs/767`–`771` |
| `limits --blend` | 膝/肘角度 | 膝 3..56、肘绝对 25..31 | 超限 | 同上 |
| `playback --blend` | 动作能否播 | 帧率/不炸 | 可播 | 同上 |

## S6 验收

| 命令 | 判据 | 阈值 | 判词 | 文档 |
|---|---|---|---|---|
| `deliver --poses` | glb_gate + 指针 sha | — | PASS / PASS_WITH_LIMITS | `docs/002` |
| `status` | 首屏 verdict | — | SPLIT_BLOCKED / DEFORM_FAIL_KNOWN / PASS_NO_DEFORM | `docs/759`/`790` |
| `shots` | 识图六项 | 人眼 | 能看 / 不能看 | `docs/791` |

## 只报不拦的（不要当成门禁）

`cover`、`solid`、`inside`、`weights`、`normals` 本身都只出读数，退出码不拦。要拦必须：
① `splitgate` 这类带 `ERROR` 判据的；② 或把读数接进 `status_scan`（目前只有拆件接了）。

`split` 不是独立判据了——它转发 `splitgate.judge()`，只有一个真源（docs/793）。
