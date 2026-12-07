# 视图自洽闸：把「N 张图是不是同一个东西」做成可回归判据（2026-12-07）

> 一句话：截图链此前只回答「同一机位前后差没差」，回答不了「N 视图彼此自洽」；新增 `view_selfcheck.py` 六条几何/颜色判据（正交标定 / 前背剖面 / 左右镜像 / 连通块 / 反重复 / 色域），真图 PASS、四个反例全报，并接到 `shot_base accept|check --selfcheck`。
> 服役：现役
> 来源：本机实跑（芳乃分色四视图 + 合成反例），承接用户「N 视图自洽是最关键一步」的判断
> 状态：2026-12-07 落地；判据首版阈值按真图标定，语义层（VLM）未做

## 一、为什么要独立一条闸

同一机位比对（`shot_diff` / `shot_track` / `shot_base`）能抓住「这一版相对上一版变了」，抓不住：

- back 被换成镜像的 front（像素差为 0，但语义上不是背面）；
- side 取景缩放 10%（同机位比同一张 side 仍然全等）；
- 某视图多一块碎片/穿模（单视图里“看起来都能解释”）；
- 材质朝错、贴图错位（同机位比对时前后都错，所以“没变化”）。

这些都是**跨视角**才暴露的错。此前只能人肉看四视图（`1112` P6、`1120` 均承认“逐件没签字”）。

## 二、判据（`_rigcheck/view_selfcheck.py`，纯 numpy+PIL，不进 bpy）

| 编号 | 判据 | 口径 | 默认阈值 |
|---|---|---|---|
| C0 | 视图齐全 | 必须含 front/back，总张数 ≥3 | 缺 → `untested`（不冒充 pass） |
| C1 | 正交标定 | 正交组前景 bbox 顶/底差 | ≤ max(2px, 0.2% 高) |
| C2 | 前背剖面 | front/back 逐行宽度（重采样 128 段）Pearson | ≥ 0.90 |
| C3 | 左右镜像 | `left` vs `flip(right)` IoU；只给一侧 → `na` | ≥ 0.90 |
| C4 | 连通块 | 各视图前景块数（块≥0.2% 前景像素）一致 | 完全一致 |
| C5 | 反重复 | 非同源视图对：轮廓 IoU ≥0.97 **且**共同区像素均差 ≤6 | 命中即红 |
| C6 | 色域 | 量化色集合（4bit/通道）Jaccard 最低值 | <0.45 红；0.30–0.45 warn |

三级语义分清楚：`fail`（判红）/ `untested`（输入不够或视图歧义未定，rc=2）/ `na`（判据不适用，不算缺检）。空前景直接 `INPUT_ERROR`，不返回“看起来还行”。

C5 特意做成**双条件**：只比轮廓会把「左右对称的白模」正/背同轮廓误判成重复；真图 front/back 轮廓 IoU 0.866，合成同轮廓异发色样本 IoU 1.000 但像素均差大，必须 PASS。

## 三、读数

真图（`reports/visual_proof/group_color_私服/fanai_groups_{front,back,right,q34}.png`，各 1024²）：

```
C0 pass 4 张 · C1 pass 顶差 0 / 底差 1 · C2 pass 1.000
C3 na（只给 right）· C4 pass 四视图都 1 块 · C5 pass IoU 0.866 · C6 pass 0.67
→ PASS，rc=0
```

反例（同一组真图，把 back 换成 front 的拷贝）：`C5 fail 轮廓 IoU 1.000、像素均差 0.0`，`rc=1`；
`shot_base accept --selfcheck` 在这种输入上**拒绝冻结基线**。

合成反例回归（`test_view_selfcheck.py`，13/13 通过）：复制背面 / 整图缩 0.9 / 加碎片 / 左右错位 12px / 只给 front / 纯背景 / 偏色，逐条命中对应判据。

## 四、接入点

- `python3 _rigcheck/run.py viewselfcheck --shots <dir> [--json out] [--strict]`
- `python3 _rigcheck/shot_base.py accept --shots <dir> --name <n> --selfcheck`：**自洽不过就不许冻结**（基线里不该存一份“四视图互相矛盾”的截图）
- `python3 _rigcheck/shot_base.py accept|check --shots <dir> --name <n>`：**默认**先跑跨视角自洽（`fail` → rc=1、`untested`/歧义 → rc=2）；视图不齐或要单机位快判时显式 `--no-selfcheck` 跳过

自动认视角：文件名 `*_front/_back/_left/_right/_side/_q34.png`；`side` 归 `right`。

## 五、边界与下一步

1. **只判几何与颜色，不判语义**：同一个角色换装、配件缺失、手指数目，这套判据看不出——那层要 VLM + 固定 rubric（输出 schema 化，否则又回到自由目视）。
2. **阈值只按一组真图 + 合成反例标定**：多资产跑一轮再定档；不要拿单例阈值当全库口径。
3. **q34 不参与 C1/C2**：透视视图顶底天然不同（真图 q34 顶 71/底 955），只参与 C4/C5/C6。
4. **`C3` 需要左右两侧**：资产只渲 right 时永远是 `na`，这不是“绿”，要在报告里读 `na` 这一行。
5. 下一步（未做）：接进 `shot_track` 的批量目录比对、默认开闸、以及 VLM 语义层。
