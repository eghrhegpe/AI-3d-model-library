# S3a · 白模体检（几何 QC 与出口闸）

## 这张卡解决什么

只回答一个问题：**这版白模能不能当基准版往下走**。
格式选型见 [s3-format-selection](s3-format-selection.md)，选哪版见 [s3-variant-selection](s3-variant-selection.md)，
分支（UV / 拆分）见本卡出口。**本卡不放行绑骨**。

## 入口（按粒度选一条）

| 目的 | 命令 | 读数 |
|---|---|---|
| **一条链出总判定**（S3 出口 pass/fail 进退出码） | `python _rigcheck\run.py s3gate x.obj\|x.glb [--json]` | 焊接三数 + 逐件 + UV 岛 + 预算合成 verdict |
| 整件焊接健康（三数） | `python _rigcheck\run.py raw obj_peek -- x.obj` | 连通块 / 边界边 / 重合顶点 |
| 逐件体检 | `python _rigcheck\run.py raw part_peek -- x.obj --json out.json` | V/E/F、非流形、绕向、b、χ |
| 两版对比 | `python _rigcheck\run.py raw part_peek -- a.obj --compare b.obj` | 逐件 Δ |
| 接手现状 | `python _rigcheck\run.py brief . --asset X` | 已登记 / 指针 / 阶段 |

## 判据口径（docs/001 / 119 / 712）

- **先焊后判**：三数全不为 0 = 输出端没焊 → 焊 0.1mm；三数全 0（单图 PBR）免焊。
  **已绑权重的资产保持拓扑冻结**。
- **碎≠碎**：`b=1, χ=1` 的细长面片是发丝/裙褶薄壳，不是破洞；`hole_ratio>0.5` 的旧判据会大量误报。
- **b/χ**：χ = V−E+F；b = 边界边按顶点连通分块数。非流形件上 2−b−χ 可能为奇数 → 拓扑不自洽，单独信息位。
- **可疑标记别用绝对阈值**：`bnd>=8` 会 39/46 全误报（某批 46 件实测，docs/222）；按碎裂占比 / 非流形占比判。
- `s3gate` 的**未焊 / 碎件只是提醒，不上闸门**；目视与参考图对照仍是人工出口（docs/704 §八、docs/222）。

## 目检：三视角必须对着参考图比

**只看模型自身渲染 = 漏检**（茉子私服 v4 背板桥误判，docs/223）。**AI 不出观感结论**，按清单逐项问用户、记录三态（完整 / 有嫌疑 / 不确定），写回选版结论。

### 渲染

```cmd
python _rigcheck\run.py viewcompare ^
  --models <各版>.obj（空格分隔，如 v1.obj v2.obj…按本资产实际版数） ^
  --ref-front 参考图\views\front.png --ref-back 参考图\views\back.png ^
  --mode gray --views front,back,side --outdir <资产>\.work\viewcompare
```

一行参考图置顶、各版三视角行内并排、多版纵向堆叠。控制台 `compare-shots` 端点是**另一口径、不能替代**：
走 `mesh_render.py` 单版三视角（front/back/left）落 `reports/compare/<资产>/`，不出 grid、不收多版（`docs/110`）。**只渲不判**——判词归用户。
**期望产物**：总拼图 `<outdir>\view_compare_grid.png`（给用户的就这一张；参考图顶行 + 每版一行）＋ 每版每视角 `{tag}_{view}.png`。出图后先 `dir <outdir>` 确认 grid 落盘再让用户看，缺图 = 没跑成功，别拿旧目录里的图糊弄。

### 可勾选清单（逐项问用户，别跳过）

| # | 检查项 | 判据口径 |
|---|---|---|
| 1 | **背面无空白/镂空缺失** | 对照 `--ref-back` 参考图，背面立绘有镂空/分层时模型对应区域是否实心粘连 → 面桥嫌疑（docs/223） |
| 2 | **肢体/部件齐全** | 正面参考图点名的部件（手指、耳、发饰等）在灰模对应位置有无缺失（docs/704 §八：缺肢缺件才回生成端） |
| 3 | **面桥嫌疑** | 「立绘上镂空/分层、模型上实心/粘连」逐处确认；只对背面与侧面（正面直观、背腹最易藏桥） |
| 4 | **躯干带宽度误差（同批横向比值）** | overlay 读数只认同批横向比值，绝对地板会被姿势差假触发（docs/223 §七）；单独看某个绝对值不算证据 |
| 5 | **形态差异标注** | 发现差异时把现象列给用户，**由用户标注「缺陷」或「设计还原」**（AI 只记录不出分类结论），两类分开写进选版结论，别只写「目视完整」 |

### 回答记录

每项回三态之一：**完整 / 有嫌疑 / 不确定**。「有嫌疑」项记入选版结论与 `known_limits`；「不确定」标出来留给用户或对照其他版再定。

overlay 已接白模：`python _rigcheck\run.py overlay --glb x.obj --ref 参考图/三视图输入源/back.png --view back --front +X`
（Tripo p2 线 = +X；产物 = `_rigcheck\reports\ref_overlay_<stem>.png` 轮廓叠加图 + 同名 `.json` 分带读数）。判桥看**躯干带宽度误差**，别拿整体 IoU 当判别器；只认同批横向比值
（绝对地板会被姿势差假触发，docs/223 §七）。辅助尺子，不进闸门。

**什么时候才真回生成端**：只有缺肢、缺件、背面空白这类**视觉完整性缺失**才是重生成理由；
非流形读数高、边界边多都不是（docs/704 §八）。先目检确认视觉完整，再决定动不动拓扑数字。

## 出口硬闸（第 1–5 条全打勾才许进 S4a/S4b；第 0 条是分支决定前的先判短路，不进打勾）

白模通过只解锁分支，**不解锁绑骨**。逐条打勾：

| # | 条件 | 怎么证 |
|---|---|---|
| 0 | **先判「自带 UV+PBR 短路」**——生成件若已有可用 UV+PBR，根本不进 S4a/S4b 网页链 | `grep -c "^vt " <生成源目录>/*.obj` >0（生成源目录以 status.json model_dirs 为准，如 `生成源（tripo3d-p2）/智能网格`；旧资产可能是 `obj原始模型*/`） 且同目录有 basecolor 真图 → 跳过 A/B，直接走 [s5b-texture-patch](s5b-texture-patch.md) 接 Principled BSDF（小春实锤）。**在决定 A/B 之前判**，别进了 s4a-smart-uv 卡才发现不用进 |
| 1 | **送网页的那一版已落盘本地**（A 送 UV / B 送贴图），版本号与网页版将选的一致 | 本地有同名 `vN.obj/.glb`；不是「网页历史里有」 |
| 2 | **同一文件有本地 QC 读数且过闸** | `run.py s3gate <file>` 退出码 0；未过的项写进 `known_limits` 并经用户确认。**读数冻结进 `checks.s3gate`**（`manifest.py --s3gate`），S4 入口才有机器证据「S3 已过」 |
| 3 | **原始件已归档 + sha256 已记** | 归档在 `智能网格/vN/` 或生成源目录；重试件进 `局部重试实验/`，绝不覆盖原始件。变体页 3D 摘要的「源件 sha」可当场与归档件比对 |
| 4 | **局部重试决定已做**（补 / 不补 / 接受 known_limits） | 见下节；做了重试就重跑第 1–3 条 |
| 5 | **分支已二选一**：A 整模 UV→贴图 / B 拆分→直接贴图（B 不走 UV） | 同一版本不并走；A 见 [s4a-smart-uv](s4a-smart-uv.md)，B 见 [s4b-cloud-split](s4b-cloud-split.md) |

两条路线的总览与三道硬闸汇总见 [web-uv-texture](web-uv-texture.md)（UV/贴图路由卡）。

**缺第 1–2 条 = 停在本地**，补齐再进网页展 UV。网页版里「选中的那版」如果从没下载过，先下载、跑读数、归档，
再回去展 UV；否则你测的和网页改的不是同一份字节。

## 局部重试窗口：在 S3 做决定，拖到 UV 就作废

- 网页版局部重试每个版本 **3 次**（Tripo 2026-12 当期政策，免费档更少，以页面显示为准），只在白模阶段可用；**进入 S4a/S4b（UV 或贴图任一）即作废**，回不去。这是「S3 局部重试」（回生成端改件），与 s4a-smart-uv 里的「UV Retry」（重排布局）是两个概念，分开记。
- **默认不重试**：芳乃私服三组实测全判负（小件修不了、全选非流形 3.8 倍、中等件拆东墙补西墙）。
- 缺件可接受 → 记 `known_limits`，别再写「留作局部重绘出口」；必须补 → 回生成端重做一版，重走 S3。

证据与机会台账：[docs/729](../../../../docs/729-local_retry_evidence_2026-12-02.md)。

## 停止条件

- 三数过关 + 可疑件按口径复核（薄壳不算缺陷）+ 三视角与参考图对照无面桥嫌疑；
- 出口硬闸 5 条全打勾；
- 出「推荐 vN 作为基准版」结论（措辞见 [s3-variant-selection](s3-variant-selection.md)）；
- → A：[s4a-smart-uv](s4a-smart-uv.md)（整模 UV→贴图）；B：[s4b-cloud-split](s4b-cloud-split.md)（拆分→**直接贴图，不展 UV**）。
  **先回 S3 补齐再进 S4**。

## 详读指针

`docs/001` 闸门手册 · `docs/119` §五判据 · `docs/712` b/χ · `docs/714` FBX 等价 ·
`docs/717` 选版表述 · `docs/704` §八 非流形≠重生成理由 · `docs/223` 白模 overlay 标定 ·
`docs/728` 局部重试实测 · `_rigcheck/obj_peek.py`、`part_peek.py`、`s3gate.py`。

## 取景工具坑（mesh_render）

`mesh_render.py --box x0,x1,y0,y1,z0,z1` 的特写框是 **Blender 导入后的世界坐标**（90°X 转 Y-up→Z-up 之后），
而 `part_peek` 的 bbox 是 **OBJ 本地 Y-up 口径**——直接喂本地坐标框落空渲全灰。要看局部时先确认轴向，
或退回全件三视角（壳独立性判读就该用侧视）。
