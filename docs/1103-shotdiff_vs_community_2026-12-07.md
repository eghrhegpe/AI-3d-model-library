# 1103 · 截图差对标社区工具：AA 豁免救不了细缝，质心读数才挡得住 1px 漂（2026-12-07）

> 一句话：拉了 pixelmatch 8.0.0 与 odiff 三家实跑同一组真图——**抗锯齿豁免只差 3/59 px 和 118/22,624 px，等于没用**；pytest-regressions 默认 0.1% 容差把 59px 细缝当通过；1px 机位漂移改 22k 像素（2%）却被本仓 bbox ±1px 门槛放过 → 补「质心差 ≥0.5px 记疑漂」读数，把平移与形变分开。
> 服役：现役
> 来源：2026-12-07 用户「继续看看如何优化……好奇社区有插件可以拉取看看吗」
> 状态：2026-12-07 落地；`test_shot_diff` 40/40、`test_shot_track` 24/24；三家外部工具只作参考副本（`../_external_repos/`），**不引入为依赖**

## 一、拉了什么

| 仓库 | 版本 / commit | 许可 | 用途 |
|---|---|---|---|
| [`mapbox/pixelmatch`](../../_external_repos/pixelmatch) | 8.0.0 `40558aa`（2026-11-24） | ISC | 事实标准的前端像素差；看它的抗锯齿判定（邻域 4 点近似） |
| [`dmtrKovalenko/odiff`](../../_external_repos/odiff) | `6dd1e96`（2026-10-13） | MIT | 原生二进制差图；看 `--antialiasing` / `--ignore 区域` / 退出码语义 |
| `pytest-regressions`（未落盘，`pip install --target` 临时跑） | 2.x | MIT | 看「基线图 + `--force-regen`」的基线治理模型 |

三者都是**只读参考**，没有进 `_rigcheck` 的 import 图，也没有装进环境（`pytest-regressions` 只装在 `/tmp`）。

## 二、同一组真图的读数（1024×1024，丛雨·制服 front）

| 情形 | shot_diff（本仓） | pixelmatch (AA on/off) | odiff（默认 / `--aa`） | pytest-regressions |
|---|---|---|---|---|
| 同参两轮 | `mean 0 / iou 1.0 / 无 SEAM` | 0 / 0 | 0 / 0 | 通过 |
| 注入 1px×59 缝 | `mean 0.005 / over32 0.01% / **SEAM v59x1@[323,440]**` | 59 / 56 | 59 (0.01%) / 57 | **通过**（0.006% < 默认 0.1%） |
| 整体右移 1px | `over32 1.62% / iou 0.926`，bbox 只差 1 → 旧标签「可比」 | 22,624 / 22,506 | 21,038 (2.01%) / 20,947 | 失败（0.888%） |
| 整体右移 2px | `INVALID_FRAME`（bbox 差 2） | 40,146 / 40,046 | 38,144 (3.64%) | 失败 |

三条结论：

1. **抗锯齿豁免基本无效**：细缝只从 59 降到 56（3 px），1px 漂移从 22,624 降到 22,506（0.5%）。它豁免的是「孤立于边缘的 AA 像素」，而这里差异是整条边缘/整根细线，判定全落在非 AA 侧。**别拿 AA 豁免当「放宽同帧门槛」的理由。**
2. **百分比阈值是错的形状**：59px 缝 = 0.006%，任何 0.1% 级默认容差都放过；本仓的 `SEAM`（连通块 + 长宽比）是唯一能在同一组图上把它点出来的。社区工具的强项是**基线治理**（`*_expected.png` + `--force-regen`、`--update`、HTML 报告），不是细缝。
3. **1px 漂移是 2% 的像素**，可 bbox ±1px 把它整批放行——这是本仓自己的洞，不是社区工具的。

## 三、据此加的读数：质心/面积（已实现）

`shot_diff.report` 新增 `frame_moment`（`dcx/dcy/darea_px/darea_pct`）与 `frame_drift_suspect`：
**任一侧质心位移 ≥0.5px 记「疑漂」**，面积变化只提示、不判漂（改衣摆/发型是真的会改面积，不能当帧漂）。

实测分离度（同一组真图）：

| 情形 | dcx | darea |
|---|---|---|
| 同参两轮 | +0.0000 | 0（0.000%） |
| 1px×59 缝 | −0.0216 | +22（0.012%） |
| 右移 1px | **+1.0000** | 0 |
| 右移 2px | **+2.0000** | 0 |

门槛 0.5px 落在「缝 0.02 / 漂 1.00」之间，相差 50 倍；同参复现是 0，抗锯齿翻转是 1e-4 量级。
终端与目录汇总都会显式写：`MOMENT 质心 dx=+1.000 … 疑似帧漂`、标签 `[疑漂]`，计数单列 `疑漂=n`。

`shot_track` 现在的标签五态：`可比 / 疑漂 / 未测帧 / 无主体 / INVALID_FRAME`。

## 四、值得抄的与不值得抄的

- **值得抄**：`odiff -i x1:y1-x2:y2` 的区域豁免（贴图噪区、UI 角标）；`pytest-regressions` 的基线模型（`基线图 + 显式接受动作`）——正好补本仓「没有验收基线」的洞；odiff 的 `--parsable-stdout` + 退出码 22 是「有差异」而非「判好坏」的正确语义，与本仓口径一致。
- **不值得抄**：AA 豁免（数据见上）；把百分比容差当判据；引入 JS/原生二进制当依赖（本仓 4 张图/轮，numpy 足够，odiff 的 21k px 读数和本仓 16,946 个超线像素是同一量级）。

## 五、边界与下一步

- 质心只测**整体平移**，局部形变仍靠 `SEAM` / 面积 / 热图；一个「整件缩小 2%」的改动会同时改质心与面积，需要人看。
- 0.5px 门槛只在**一件资产 × 两轮**上标定（`1007` §5.3 要求两件资产再固化），先作读数，不进闸门。
- `疑漂` 目前不拦退出码；要不要升级成 `INVALID_FRAME` 等价，等第二件资产的数据。
- 基线模型尚未实现（`shot_track --baseline` / `--accept` 还只是方案）。

## 六、复现

```bash
cd /home/user/dev/AI-3d-model-library
# 真机两轮同参 + 注入缝 + 1px 平移
python3 _rigcheck/run.py shots --blend …/congyu_school_v4.blend --outdir /tmp/e2e/a --fast --size 1024
python3 _rigcheck/run.py shotdiff /tmp/e2e/a/…_front.png /tmp/e2e/shift1.png
# 社区对照（二进制在 _external_repos 与 /tmp/odiffbin）
node /tmp/pm.mjs a.png b.png - 0      # pixelmatch，末位 0=关 AA 检测
/tmp/odiffbin/node_modules/.bin/odiff a.png b.png --aa --parsable-stdout
```
