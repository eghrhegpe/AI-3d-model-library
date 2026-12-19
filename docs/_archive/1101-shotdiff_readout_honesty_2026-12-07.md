# 1101 · 截图差改口径：把「未测」从「通过」里剥出来（2026-12-07）

> 一句话：`shot_diff` / `shot_track` 三处读数会让报告**看起来像判定**——空前景 IoU=1.0、退化帧照出 iou≈1、终端把 `REPORT` 打成 `OK`；本轮把这三处改成 `None` / `NO_SUBJECT` / `可比`，并给 1px 裂缝补了连通块级候选（`seam_candidates`），判据收口到 `pixlib` 一份。
> 服役：证据
> 来源：2026-12-07 用户「锐评本机项目截图回归或截图工具设计」→ 锐评里三条最小复现被测出 → 用户「尝试改进」
> 状态：2026-12-07 落地；`test_shot_diff` 37/37、`test_shot_track` 22/22、`test_pixlib` 16/16、`test_shotlib` 25/25、`test_shot_audit` 8/8；`toollint` 全绿（index-coverage 410/410）；真机两轮同参 0 差、注入 1px 缝被 `SEAM` 命中

## 一、改前的三处「假读数」（均已最小复现）

| 场景 | 改前报告 | 实测 |
|---|---|---|
| 近底色衣料整块离画（bg 204 / 衣料 208，差 4 灰阶） | `same_frame=True`、`iou=1.0`、`fg_px=[0,0]`、verdict `REPORT` | 整只袖子右移 80px，报告看起来是「OK」 |
| 渐变/贴图整幅（前景占比 0.93） | `REPORT_NO_FRAME_CHECK`，但 `iou=0.9991` | 两侧掩膜都近全 True，IoU 必≈1，是假读数 |
| 1024 实拍 + 1px×61 竖裂缝 + 远处一个孤立热点 | `hot_bbox=[65,45,100,110]`（被噪点拉成半幅） | 裂缝定位信号失效；文档此前把 `hot_bbox` 当裂缝唯一自动信号 |

根因两条：① 空并集被 `iou()` 返回 1.0（`shotlib` 那边同一函数返回 0.0，两处语义相反）；② 终端标签 `OK` 与 `docs/1007` §5.4「不许把未测写成通过」直接冲突。

## 二、改了什么（全部已实现并跑过）

1. **`tools/part/pixlib.py`（新，纯 numpy）**：掩膜判据单源。
   - `iou_geom`：几何互比，空并集 = 0.0（`shotlib.iou` 转调它，`mirror_iou`/`geom_diff` 口径不变）；
   - `iou_fg`：前景可信度，任一为空 = **None**；
   - `bbox` / `bbox_delta` / `components`（px、bbox、w、h、fill、长宽比）/ `seam_candidates`；
   - 阈值：宽 ≤2px、长 ≥24px、长宽比 ≥6 才算裂缝候选（描边/睫毛这类短条不入选）。
2. **`shot/shot_diff.py`**：
   - 两侧都检不出前景 → `verdict=NO_SUBJECT`、`same_frame=None`（不再判同帧）；
   - 退化帧（前景占比 >0.9）→ `silhouette_iou=None`（均值/p95/超线面积照报，它们是全幅像素差，仍有效）；
   - 新增 `hot_components_n` / `hot_components`（前 8 块）/ `seam_candidates`；`hot_bbox` 保留（兼容 `shot_diff_pk`）；
   - 超阈值像素 >20 000 时不做连通块，标 `component_note`；
   - 终端新增 `SEAM 细长条 n 处：v 62x1px @[...]`。
3. **`shot/shot_track.py`**：
   - 标签 `OK` → **`可比`**；`NO_SUBJECT` 单列计数并跳过热图（整幅空图没有可看的东西）；
   - 配对改为「文件名优先 + 清单 `(view, pose, 机位)` 兜底」，**键在两侧都唯一才配**——改导出名（`v3.glb`→`v3_fix.glb`）不再整批归零退 4。
4. **`tools/viewer/shotlib.py`**：`iou` / `_mask_bbox` / `_mask_components` 全部转调 `pixlib`，删掉第二份连通块实现。
5. **测试**：`tests/test_pixlib.py`（新，16 项）、`tests/test_shot_diff.py`（+同图有主体 iou=1.0、退化 iou=None、近底色 `NO_SUBJECT`、裂缝候选只挑细长条）、`tests/test_shot_track.py`（+改导出名按清单配对、键不唯一不猜）。
6. **`shot/shot_audit.py`**（试跑中发现）：`compare` 增加前置校验「盘上字节 vs 清单 sha」→ 不符归 `stale`、不进 `same`、计入退 1；补 `tests/test_shot_audit.py`（8 项）。

## 三、验证

单测：`python3 _rigcheck/tests/test_shot_diff.py` → 37/37；`tests/test_shot_track.py` → 22/22；`tests/test_pixlib.py` → 16/16；`tests/test_shotlib.py` → 25/25。`toollint`：OK（index-coverage 410/410，新增未收编 0）。

真实图上一刀（1024×1024 实拍件，注入 1px×62 竖线）：

```
SIZE 1024x1024
BBOX a=[274, 72, 749, 957] b=[274, 72, 749, 957] dmax=0 OK
DIFF mean=0.006 p95=0.000 over32=0.01% iou=1.0000
HOT max=198 px>32=62 bbox=[634, 307, 634, 368]
SEAM 细长条 1 处：v 62x1px @[634, 307, 634, 368]
VERDICT REPORT（只报变化，好坏由用户判；不进闸门）
```

面积 0.01%、均值 0.006、IoU 1.0 全都抓不住这条缝（与 `docs/1007` §5.1 的 PK 结论一致），但现在 `SEAM` 行直接给出轴向、长度与位置——**不必等人看红图才知道「有一条缝」**（红图仍要出，位置复核靠它）。

## 四、边界（本轮**没做**，别当已实现）

- **仍不进闸门**：`shot_diff` / `shot_track` 依旧是报告项，rc 不含「有变化」；`--strict` 与 CI 用法未做。
- **仍没有基线**：比的还是「这次 vs 上次」，不是「vs 已验收基线」；跨轮漂移累积仍看不出来。
- **血缘仍是 blend 文件 sha**：`shot_audit.compare` 的 `changed_geometry` 分支要求「blend 字节没变但像素变了」，任何真实编辑都要存盘改 sha → 该分支实际只能抓渲染不确定性。改用几何摘要（顶点数/包围盒/骨数/顶点哈希）是下一步。
- **分辨率变化仍全红**：`SIZE_MISMATCH` 直接 `INVALID_FRAME`，没有降采样到公共尺寸再比的路径。
- **抠像仍靠边框取中位色**：`shot_turnaround` 默认不开 `film_transparent`，本轮只把「抠不出前景」显式化成 `NO_SUBJECT`，没有从渲染端强制 alpha。
- `seam_candidates` 只是**形状门槛**（细长），不是语义判定；斜向裂缝（45° 阶梯像素）可能不入选，需要时再看红图。

## 五、复现

```bash
cd /home/user/dev/AI-3d-model-library
python3 _rigcheck/tests/test_pixlib.py && python3 _rigcheck/tests/test_shot_diff.py && python3 _rigcheck/tests/test_shot_track.py
python3 _rigcheck/run.py shotdiff <改前.png> <改后.png> --heatmap /tmp/heat.png
python3 _rigcheck/run.py shots --blend <blend> --outdir <新目录> --diff-prev <上次目录>
```

## 六、真机试跑（丛雨·制服 v4，`--fast` 1024，两轮同参）

命令：`run.py shots --blend …/congyu_school_v4.blend --outdir /tmp/e2e/{a,b} --fast --size 1024`，再 `shot_track --new b --prev a`。

- **两轮同参**：3 对全部 `可比`，`mean=0.000 / max=0 / iou=1.0000`，无 SEAM、无 missing、无 `输入不可比`——同机复现 0 差，和 `842` 的结论一致（PNG 哈希不同但像素相同）。
- **注入 1px×59 竖线**（front 左臂内侧 x=323, y=440..498）：`mean=0.005 / over32=0.01% / max=156 / iou=0.9999`——**四个数字全在「没变」的观感区间**，但 `SEAM 1 处：v 59x1 @[323, 440, 323, 498]` 坐标与注入点完全一致。这是本轮改动的目标：细裂缝从「要人看红图」变成「机器先给候选」。
- **顺手抓到旧实现的一个真错**：把 front 图改完不重跑 `stamp`，`shot_audit --compare` 旧版报 `same 4`。原因是 `compare` 比的是**清单里存的 `pix`**，不是盘上重算的像素——两份清单同源于第一轮，所以「图改了」完全看不出来。已补前置校验：盘上字节与清单 `sha` 不符 → 归 `stale`（不进 `same`，退 1）；同时补 `tests/test_shot_audit.py` 8/8（覆盖：漏条目、指纹不符、unchanged→same、未重跑 stamp→stale、清单同步更新→changed_geometry、机位变→changed_camera）。

边界不变：`stale` 只说明「清单过期」，它既不证明图变好也不证明变坏；要看变在哪仍需 `shotdiff` 或红图。

