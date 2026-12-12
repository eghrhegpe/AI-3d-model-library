# 1104 · 截图基线落地：accept 冻结 / check 进闸（2026-12-07）

> 一句话：截图链从「日记」变「回归」——`shot/shot_base.py accept` 把一轮截图冻结成带 sha256 指纹的基线，`check` 先验基线没被手改、再走 `shot_track` 同一套判据，**疑漂 / 细缝 / 换帧 / 无主体 / 输入血缘变 / 新帧未入册 一律 rc=1**；同机两轮 0 差 PASS，注入 1px×59 竖缝 rc=1，1px 机位漂移 rc=1。
> 服役：现役
> 来源：2026-12-07 用户「试试看」（1103 结论里的「基线治理才是社区强项」）
> 状态：2026-12-07 落地；`test_shot_base` 19/19、`test_shot_diff` 43/43；两件资产 × 两引擎（Workbench/EEVEE）实跑 0 差

## 一、缺的那一环

`shot_track` 只回答「这次和上次差多少」，不回答三件事：上次是谁、那份图还能不能信、谁批的。
后果（`1101` 已量）：`shot_track` 除 0 对外一律退 0，细缝、漂移、换输入全都不拦——读数再准也进不了闸门。

## 二、形态

```
python3 _rigcheck/shot/shot_base.py accept --shots <本次目录> --name <资产> [--force]
python3 _rigcheck/shot/shot_base.py check  --shots <本次目录> --name <资产> [--json]
```

- 基线 = 冻结副本（PNG + `manifest.json`）+ `baseline.json`（逐帧 sha256、blend sha、冻结时间）→ 落工具仓 reports 下 shots_baseline 目录、按资产名分开；
- `accept` 默认**拒绝**覆盖已有基线（防手滑把坏图冻成基线），要覆盖须显式 `--force`；
- `check` 先比 `baseline.json` 里的 sha256 与副本本体：**基线被手改/丢帧 → rc=2，不进判定**（同 `shot_audit` 的 stale 纪律：宁可不判，不拿脏基线判）；
- 判定不自造口径：`T.compare_dirs(本次, 基线)`，读数与终端文案全部沿用 `shot_diff`。

退出码：

| rc | 含义 |
|---|---|
| 0 | PASS：全部可比且无细缝、无疑漂、血缘一致 |
| 1 | DIFF：需人看（疑漂 / 细缝候选 / 换帧 / 无主体 / 输入血缘变 / 新增帧未 accept） |
| 2 | 基线不可用：不存在，或副本与指纹不符 |
| 4 | 一张都没配上（目录选错） |

## 三、判据口径（为什么这几条进闸）

1. **疑漂**（质心 ≥0.5px）：`1103` 实测 1px 平移改 22,624 px（1.62%），bbox 却只差 1px——不拦就是放行。
2. **细缝候选**（宽≤2px、长≥24px、长宽比≥6）：真机注入 1px×59 缝时 `over32` 只有 0.01%，任何百分比阈值都放过；实测基线闸原本 **PASS rc=0**，加这条后 rc=1——这是本轮唯一一次「先跑出假绿再补判据」。
3. **输入血缘**：blend sha / 机位 / 姿势任一不同即「输入不可比」；像素全等也拒（改了 blend 还全绿，等于没测）。
4. **新帧未入册**：本次比基线多出的图 → DIFF 而不是静默忽略；扩张覆盖范围是一种需要人签字的变更。
5. **基线指纹**：副本被手改 → rc=2。没有这一条，任何「改基线让它变绿」都能绕过闸门。

> 进闸的是「要不要人看」，不是「好不好看」——PASS 只表示「同一输入的同一组帧没有可测变化」，形变质量仍归形变闸门（`1007 §5.3`）。

## 四、真机实跑（丛雨·制服 `--fast` 1024）

| 情形 | 读数 | 基线闸 |
|---|---|---|
| 同参第二轮（`/tmp/e2e/b`） | 3 对全 0 差 / iou 1.0000 | PASS rc=0 |
| 注入 1px×59 竖线（`/tmp/e2e/c`） | mean 0.005 / over32 0.01% / SEAM v 59x1 @[323,440,323,498] | **DIFF rc=1**（细缝 1 处） |
| front 平移 1px（`/tmp/e2e/d`） | mean 2.264 / over32 1.62% / iou 0.9263 / 疑漂 | **DIFF rc=1**（疑漂 1 帧） |
| 改 blend sha、像素不动（合成） | 3 对全 0 差 | **DIFF rc=1**（输入血缘变） |

基线落 `/tmp/e2e/base/e2e_a/`（临时，未入库）；生产基线放工具仓 reports 下的 shots_baseline（本地产物，不随基线副本入库）。

## 五、与社区的分工（承 `1103`）

- 抄 `pytest-regressions` 的**显式接受**（`accept` / `--force`）——但基线不进 git（PNG 二进制，`reports/` 是读数区），冻结时间与 sha 进 `baseline.json`；
- 抄 odiff 的**退出码表结论**——但 odiff 的 `-i` 区域豁免、AA 豁免本轮不抄（`1103` 实测无效）；
- 不抄 reg-cli / lost-pixel 的 HTML 报告：本仓已有 `diff/` 红图与 `shot_track` 终端表。

## 六、边界

- 基线是**逐帧按文件名/清单键**配的：改了导出名（`v3.glb`→`v3_fix.glb`）时靠清单 `(view,pose,机位)` 兜底，清单缺失则整批 missing → rc=1，属于预期。
- 0.5px 疑漂门槛仍只有一件资产 × 两轮标定（`1103` 局限未解），跨资产稳定性未知。
- 引擎覆盖已补：Workbench 与 EEVEE（4K 贴图）两件资产各两轮均 0 差（§4b）。噪声底 0，但只在 1024 + 单机单进程下验过；多进程并发渲染可能引入非确定性，未测。
- 亚像素漂盲区 0~0.5px（§4c）：质心只在「整像素」上被验证，`same_frame_px=1` 的 bbox 缓冲会让 1px 位移进 `INVALID_FRAME` 而不是 `疑漂`——两条路径都拦，但语义不同。
- 未接 `run.py shots`：`run.py` 正被并行会话高频改写，本轮只做独立 CLI，接线留给稳定窗口。

## 七、复现

```
python3 _rigcheck/tests/test_shot_base.py
python3 _rigcheck/shot/shot_base.py accept --shots /tmp/e2e/a --name e2e_a --store /tmp/e2e/base
python3 _rigcheck/shot/shot_base.py check  --shots /tmp/e2e/b --name e2e_a --store /tmp/e2e/base   # rc=0
python3 _rigcheck/shot/shot_base.py check  --shots /tmp/e2e/c --name e2e_a --store /tmp/e2e/base   # rc=1 细缝
python3 _rigcheck/shot/shot_base.py check  --shots /tmp/e2e/d --name e2e_a --store /tmp/e2e/base   # rc=1 疑漂
```
