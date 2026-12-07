# 1125 · UV 研究下一步执行单：焊口径已收口，第二资产证伪「pack 普遍有益」

> 一句话：上轮四条优先级里，1（统一焊口径）和 2（第二资产复验）已做完：`uv_weld_pack.py` 改为 `1069` 的 round4 焊，9 组输出与旧距离焊逐字节相同；独角兽 0.0% 重复顶点、749 真实 UV 岛，pack 后面积 0.7682→0.5671（×0.74），证伪「pack 普遍涨面积」。剩下 3（S00 2K vs 512 对照）和 4（五官 B1/B2）按下面的闸门跑。
> 服役：现役
> 来源：用户认可 `1123` 的四条优先级，要求完善为执行单
> 状态：2026-12-07 建；W1 已到 1024 验收，W0 降为条件跑，W2 xatlas+brute 已过 cover gate

## 一、已收口（本轮实做）

### 1. 焊口径统一到 round4

`_rigcheck/uv_weld_pack.py` 从 `bmesh.remove_doubles(dist=0.0001)` 改为：

1. 按 `rigcheck_util.weld_key` 对 OBJ 顶点做 `round(coord, 4)` 量化；
2. 按原顶点序号建 `targetmap`，用 `bmesh.ops.weld_verts` 焊；
3. 再 `uv.pack_islands`。

复验：9 组输出 OBJ 与旧距离焊版 **逐字节相同**，岛数/面积全部不变（body 119 / 0.6646，hair 64 / 0.6352，hand 4 / 0.4515）。`1069` 指出的「距离焊不是项目口径」这条冲突关闭。

**反例测试**：新增 `_rigcheck/test_weld_remap.py`（4/4 通过），用两组距离 2e-6 / 5e-5、但跨越 round4 量化格边界的顶点证明两种口径真的会给出不同结果：`round4` 判 2 个、`distance` 判 1 个（覆盖用户指出的“中间尺度 0.00005”）。生产工具已改为共用 `weld_remap.round4_remap_obj`，不再把“碰巧等价”当定义。

### 2. 第二资产：独角兽

样本 `.work/unicorn_bind_4k_2026-12-07/uni_body_m.obj`，只在 `/tmp` 副本上 pack，源件未动：

| 项 | 读数 |
|---|---:|
| 面 / 壳 / UV 岛 | 45,367 / 355 / 749 |
| 重复顶点 | **0.0%** |
| Blender 边连通图块 | 774 |
| pack 后岛数 | 775 |
| pack 后 UV 面积 | **0.7682 → 0.5671（×0.74）** |

结论：`902→119` 是 Tripo 未焊导出的特例，不是普遍规律；原图集占用 >70% 时 pack 是负优化。判定规则改为：

- `dup_vert% ≥ 20%` 且原图集占用 <50% → 焊 + pack；
- `dup_vert% ≈ 0` 或原图集占用 >70% → 保留 Tripo atlas；必须换布局时走 xatlas。

## 二、W0：S00 送 Tripo 2K vs 512 分件图集（下一笔积分）

**目的**：不是比分辨率，是比「Tripo 的相机/内容先验」与「自建 512 分件图集」谁的五官更可读。

**输入**
- S00 送件包：`.work/t3_w0_inputs/s00/朝武芳乃-私服-S00-整身-v1.obj`（10,968 面 / 119 UV 岛；源 `/home/user/Doubao/chats/38458842878137346/T3_S00_送件包/`，已复制并记 sha）。
- 参考图 4 槽：front / back / right / tpose；Tripo 只开 texture-only、2K、Remove Lighting、PBR 四件套。
- 512 脸件图集：`.work/t3_w0_inputs/atlas512/` 的 64.4% / 55 岛版本（`1112` §16 已烘；`face_packed_v2.obj` + `face_atlas_v2.png`，已复制并记 sha）。

**输出**
- Tripo 2K 贴图件 + 同机位 `front`、`q34`、`face_close`（1024²）。
- 512 版同机位三张；两版并排对比图一张（3072×1024）。

**判据（5 分制，双盲 + 两人独立）**
1. 眼：瞳孔/高光/睫毛边是否可辨（0–2）。
2. 眉/嘴：位置是否对、是否糊成色块（0–1）。
3. 肤色：额头/颊/下巴是否连续，无发丝灰渗入（0–1）。
4. 发际线：刘海与脸皮交界是否断色（0–1）。
5. 接缝：鼻侧/耳后是否有可见接缝（0–1）。

**双盲做法**：A/B 两版随机命名（不含 Tripo/512 字样），同机位、同灯光、同 1024²；两名评分人独立打分、互不看对方结果。**第三人须在 W0 开始前指定，且不知道 A/B 映射**；两人对同一项差 >1 分时由第三人裁决，不临时找人。

**三个加固旋钮（2026-12-07 评审后补）**
- **置信度标签**：每项分数旁记高/中/低；只把“高置信”计入均值领先。整体领先但高置信子集落后 → 判 tie。
- **顺序随机到每对图**：front / q34 / face_close 各自掷硬币决定先看 A 还是 B，评分表逐行记“先呈现”；防第二张被系统性打低。
- **第三人前先算一致性**：双路 A/B 用 Cohen's κ；三路 1–3 名次改用**加权 κ（quadratic weights）**，因为名次是有序变量，Cohen's κ 会丢序数信息。**κ 只报点估计，不设 gate**：15 个判断的加权 κ 置信区间可能宽到 0.4–0.8，0.6 在统计上不携带硬信息。触发条件回归具体分歧项：**眼L / 眼R / 嘴任一项两人排序方向相反**（一个把 B1 排第一、另一个排第三）才是硬分歧，先对齐再重评；只是相邻名次互换（都同意 B1 第一，只争第二）直接按两人高置信多数合成，不因 κ<0.6 循环。κ 只用于事后描述，不进决策链。

**第三人锁死**：预指定为**并行会话 owner（22:00 `feat_packed_g366` 提交者）**，姓名/ID 待填；W0 开跑前写进评分表 header，之后不换；第三人只看“两人差 >1 分”的条目，不看两人分数/偏好方向；裁决分单独记一列，不合并重算均值。

**三路同表**：B1 到最低可辨后，另用 `T3_UV_compare/scores_3way.csv` 做 B1 / B2 / Tripo-2K 三图随机排序；只合成“高置信”名次，不把 0–2 与 0–1 原始分直接加权。嘴项固定“参考 2 px、只评位置/断色”；**眼项分左/右两列记录**，不只记一个合并眼分。B1 眼项 header 注明纯 iris **32 / 39 px**、质心差 2.6 px 是纹理取样偏差、壳几何高差 0.1 px，不因左右宽度差扣分；同时注明梯度模式：B1 左 8.65 > 512 左 7.17，但 B1 右 7.37 < 512 右 8.30，不能只凭“眼宽翻倍”判 B1 眼项全面胜出。若最终左眼胜、右眼平，表述降级为“B1 左眼胜出，右眼持平”。

**成本-信息增益闸门（替代结果触发）**：B1 纯 iris ≥30 px、梯度 ≥7.0，且 512 梯度 ≥7.0（当前 8.65 / 7.37 与 7.17 / 8.30 都满足）→ Tripo 2K **全身图集**在五官项降为可选项，不是必跑。2K 标准贴图 10 积分、4K 20、8K 30；2K 全身脸只占约 3.8%，有效脸宽约 77 px，实验设计本身低估 Tripo。若仍要跑，只跑 **face_close 的 texture-only**，不跑 front/q34 全身机位；否则“打平”可能只是没给 Tripo 公平分辨率。

**face_close 输入写死**：`_rigcheck/.work/trials/t3_features/b1_features.obj`，**460 面 / 12 件 / 不含脸皮**，2K 贴图。产物是分件贴图，只回答“Tripo 在 12 个小壳上的先验 vs B1 分件仿射”，不回答“能否直接回贴全身”。**无脸皮上下文是已知条件**：Tripo 看到的是孤立眼/眉/嘴/睑小壳，若输出出现“眼壳方向错乱”或“嘴壳颜色与参考无关”，按**预期失败模式**记，不构成“B1 胜过 Tripo”的先验证据。要公平比较 Tripo 的五官能力，需另跑 head_crop（含脸皮的最小头部网格，路径/UV 兼容待确认），产物不能直接回贴全身，不与这张表混算。

**贴错壳检查**：Tripo 输出先跑 `_rigcheck/shell_bbox_match.py`，按 round4 焊后的 bbox/质心匹配“输入壳 ↔ 输出壳”；若匹配不上（嘴+下巴合并、左眼贴到右眼），直接记“贴错壳/无上下文失败”，不必等 ΔE 或人眼。该脚本在 `b1_features.obj` 自匹配 13/13、源件 65/65；测试 `test_shell_bbox_match.py` 1/1。

**双糊前置（已跑）**：512 版同机位 512² 渲染，iris 宽 **16 / 19 px**、梯度均值 **7.17 / 8.30**；B1 1024² 是纯 iris **32 / 39 px**、**8.65 / 7.37**（66 含蓝发，已作废）。512 不是“已糊到不可辨”，但眼宽明显低于 30 px 线；所以 W0 全身 2K 降为可选项，不提前判双糊；若跑只跑 face_close texture-only。B1 把 iris 宽翻了一倍。

**输入保护**：W0 开跑前把 S00 包与 512 图集复制到本项目 `.work/t3_w0_inputs/`，在本文记「源路径 + 复制路径 + sha256」；跨会话目录一清理，W0 就找不到底料。本轮已复制 5 个 S00 文件 + 4 个 512 文件，清单与 sha256 见 `.work/t3_w0_inputs/inputs_manifest.json`（S00 OBJ `9713a00e…`，`face_packed_v2.obj` `179cd610…`）。

**闸门**
- 只有 **Tripo 在眼或嘴的均值领先 ≥1.0 分，且至少 2/3 评分人同向**，才把后续积分继续买 Tripo；
- 均值领先 <1.0 或评分人分裂 → 判 **tie，不追加积分**；先用现有 512 路线交付一版，换第二个资产/seed 再比一次；
- **双糊判据**：两版在眼/嘴项都 ≤1.0 分（5 分制）→ 判「双糊」，不追加积分，也不投 B1/B2；先查模型眼形与图集分配（眼壳采样窗仅 17×23 px），不要把双糊误读成 512 打平；
- 512 版稳定领先 → 投 B1/B2，不再买 2K 全身图集；
- 预算：Tripo 只在通过成本-信息闸门后才跑；2K 标准 10 积分、4K 20、8K 30；本地渲染/对比 0.5 天；评分 2 人 × 0.5 小时 + 第三人 0.2 小时。

## 三、W1：五官 B1 分件仿射 / B2 裁片

### B1 底料进展（2026-12-07 22:00 兄弟会话 + 本轮复核）

并行会话已把五官从「双眼」扩到 14 个小壳（眼、眉、嘴、鼻，518 面），但 `feat_packed_g366.obj` 是**未焊直接 pack**：`uv_islands=518`、`dup_vert=66.3%`。本轮用 `uv_weld_pack.py`（round4 焊）以 `features_only.obj` 为源重跑：

| 项 | 原 UV | 0.1mm 焊后 pack |
|---|---:|---:|
| 面 / 壳 | 518 / 14 | 518 / 14 |
| UV 岛 | 49（30 真岛） | **30** |
| 图集占用 | **0.12%** | **48.6%** |
| 重复顶点 | 24.2% | 0.0% |

结论：B1 的 14 壳底料可用，但**必须换掉 518 岛那版**；30 岛/48.6% 才是可投影的图集。

**已补到 1024² 验收（2026-12-07 22:25）**：12 个语义件的 source 框已标（`b1_parts12.json`），剔除胸针/碎片后 460 面；`piece_texture.py bake` 出 `b1_atlas.png` + `b1_features.obj`（12 cell / 31.7% 占用），`render` 出 `b1_on_skin_1024.png`。读数：
- 眼**纯 iris** 宽 **32 px**（左）/ **39 px**（右）；61/66 那版是蓝发条带污染，已作废；壳中心高差 **0.1 px**（虹膜纹理质心差 2.6 px）；眼部梯度均值 **8.65 / 7.37**；
- 眉/嘴/眼睑/睫毛的 12 壳全部落位；**鼻没有独立壳**（鼻梁在脸皮上，只能走脸皮底色/B2）；`3:55` 是领口胸针、`13:1` 是碎片，已从 B1 排除；
- 嘴可见但极细——参考图本身只有约 2 px 线，不能按“清晰”扣分。

B1 执行完成度按 **100%**（12 框 + 1024 图 + 读数齐）；但**质量只是最低可辨**：眼上仍有刘海竖条、右眼 mask 受蓝发污染、ΔE 未量，不能算质量胜利。输赢仍等 W0 对 Tripo。

**B1 分件仿射（优先）**
- 对象：14 个小壳（眼、眉、嘴、鼻，518 面）各自独立 bbox → 立绘对应框。
- 验收：1024² 正面，眼宽 ≥30 px、**瞳孔可辨、左右眼高差 ≤1 px**；眉/嘴不越脸框；件间接缝 ΔE ≤8。**不以边缘锐利度为准**——眼壳原本只有 17×23 px 采样窗，放大后边缘必然软。
- 成本：眼球已跑通，扩到眉/嘴约 1 小时 + 渲染。

**B2 裁片平贴（兜底）**
- 从权威立绘裁眼/眉/嘴，按件 bbox 贴平面；不做 3D→2D 投影。
- 验收：正面像画；侧视允许露片，但不得穿出脸皮 >2 mm。
- 成本：0.5 小时；风险是侧视穿帮。

**止损分两层**：
- 短期交付：B1/B2 在本资产不如 Tripo 2K → 本资产五官直接用 Tripo/画眼，不拖交付。
- 长期研发：**不在一次对比上定生死**。只有连续两次独立对比（不同资产或不同 seed）都不如 Tripo，且没有明确改进路径（标定、几何、图集分配都没有可动项），才关闭自研投影；否则保留 B1 作为可控 fallback。

## 四、W2：xatlas 只在「必须换图集布局」时启用

- 触发：换分辨率后单图集仍糊、或要把多件合到一张图集；否则不动四边面 UV。
- 对照基线（`1077`）：Tripo atlas 80.0% / p99 1.88；xatlas 56.7% / p99 1.38 / 0.2% 未解面；自研可见性缝 76.3% / p99 2.69 / 17% 未解面。
- 两种触发分开，避免“压线横跳”：
  - **换布局**（默认目的）：占用 **≥60%**、p99 ≤1.5、未解面 <5% 才换；55–60% 不触发。
  - **畸变救援**（只为降 p99）：占用 ≥55%，且 p99 比当前 atlas 改善 **≥0.3**，并过目视接缝检查；否则不换。
- 独角兽 pack 后 56.7% 只能走“畸变救援”，不能靠 55% 压线触发换布局。

**先纠正一个口径：xatlas 不是 17% 未解面**

`1077` 表里的 xatlas 是 **107 未解面 / 54,465 三角 = 0.2%**，不是 17%；17% 是**自研可见性缝**的未解面。两者混在一起，会把 xatlas 的输入侧问题放大 85 倍，W2 的「17% → 8%」分诊阈值也就不成立。xatlas 源码对零面积面走 `if (area <= kAreaEpsilon) ignore = true`，README 也把“忽略零长边/零面积面”写成设计特性；107 是**设计性跳过**，不是“没焊好”。

本轮实测（同一 `朝武芳乃-私服-v4-uv.obj`，xatlas 0.0.11）：

| 输入 / 打包 | 顶点 | cover | overlap | p95 | p99 | zero_uv |
|---|---:|---:|---:|---:|---:|---:|
| 原始 / default | 40,117 | 56.4% | 11 | 1.16 | 1.39 | 107 |
| 原始 / brute | 40,117 | 63.6% | 12 | 1.16 | 1.39 | 107 |
| round4 / default | 28,089 | 55.4% | 4 | 1.15 | 1.34 | 107 |
| **round4 / brute** | **28,089** | **64.0%** | **5** | **1.15** | **1.34** | **107** |
| round4 / noaxis | 28,089 | 53.7% | 5 | 1.15 | 1.35 | 107 |
| round4 / norot | 28,089 | 58.4% | 7 | 1.15 | 1.34 | 107 |

分工清楚了：**bruteForce 是 cover 杠杆**（55.4→64.0），**硬焊是 p99/overlap 杠杆**（1.39→1.34、11→4），两者叠加后 64.0% / p99 1.34。按 `换布局` 闸门（≥60%、p99≤1.5、未解面<5%），**brute 版已经通过**，不再只是“畸变救援”。剩下的是目视接缝 + 方向语义，不是继续焊。

**107 的分母与落点**：107 个 zero_uv 三角对应 **102 个源面**（5 个同面扇三角）。按三角算 **0.196%**（107/54,465），按源面算 **0.342%**（102/29,807），两者都远低于 5%；以后引用必须写清是三角还是源面。按 3D 连通壳分组，107 落在 62 个壳：最大单壳 12（头/发壳 1,292 面）、五官小壳 **12**（右上睑 2、嘴角/小件 8、feature 8 小件 2）、其余 83 在躯干/腿/脚/鞋。**不能假设全在隐藏身体**；但 zero 是 xatlas 参数化前的 ignore 属性，局部关 axis 不会把这 12 个从 zero 变成非 zero，只会改可见 chart 的方向。局部关 axis 的理由是方向语义，不是救 zero。

**工具封装**：`_rigcheck/xatlas_pack.py` 的 `atlas_generate()` 显式构造 `PackOptions`；`bruteForce` 默认在 ≤80k 三角时开、超过回退，`rotate_charts_to_axis` / `rotate_charts` 显式传入，未知字段直接报错。`test_xatlas_pack.py` 5/5。以后需要 packing 参数的对照不再用 `xatlas.parametrize`。

**5 个 overlap 的壳归属**：default 4 个 = 3 个在 body/merged 壳（19,705 面）+ 1 个在嘴壳（272 面，bbox 与 feature 0 嘴一致）；brute 5 个 = 同样 3 body + 1 嘴 + **新增 1 个在 skirt 壳（1,856 面，bbox 与 skirt 组一致）**。新增的第 5 个不在眼/嘴，brute 的 cover 收益不是用新五官接缝换的。

**两个问题的处理分开**：
- **skirt 新增 overlap** 是 tight packing 的代价项，不是输入侧 bug：cover 55.4→64.0 的同时 gutter 被压，原本不重叠的 skirt 被挤出 1 格。若目视在裙摆内侧/被遮挡，接受；若可见，xatlas 不支持按壳选 packing，只能“brute 全局开 + skirt 壳单独重打包”或接受，不为它把全局 brute 关掉。
- **嘴壳 overlap** 是硬焊后 chart 分割的遗留，default 就有、brute 没恶化；关 brute 不会消除它，只会降 cover。W2 把它当独立接缝风险点查 ΔE；超标先调 chart 分割参数，不是给 `bruteForce` 加五官例外。

**嘴壳调参实测（xatlas 0.0.11）**：`normal_seam_weight` 4 / 50 / 1000 三档输出完全相同（补算法线后也不变），在本机不能作为优先项；`max_cost=1.5` 能消掉嘴壳 overlap，但 overlap 5→6、cover 63.97→65.59；`max_cost=1.3` 也消嘴壳但 overlap 11；`1.0` 嘴壳 overlap 回来。结论：先试 `max_cost=1.5` 的全局谱，不盲信 `normalSeamWeight`。当前 `atlas_generate` 只支持全局 `chart_options`；`per_shell_options` 需两阶段 split + `add_uv_mesh` 合并，尚未实现，不拿它做承诺。

**接缝分两层记**：硬焊层 = chart 边界两侧纹理是否连续（p99 1.39→1.34、overlap 11→4 的来源）；brute 层 = chart 间空白被推到不可见区，还是仍横穿胸口/手臂内侧。brute 不改 chart 边界几何，只改摆放；cover 上升不等于可见空白减少。

**下一步目视**：对象是 round4 + brute 的 UV 岛边界。先按上表定位 5 个 overlap（尤其嘴壳 + skirt 新增）；再在五官组 + 胸口/手臂内侧边界做 ΔE。采样以 UV 边界为轴，沿边界法线在两侧第 2–3 px **成对取对应点**，不是两侧各自找“看起来像嘴唇”的亮点；这样量的是边界两侧的纹理跳跃，不是两张不同贴图的颜色差。若 overlap 落在嘴唇内侧/遮挡区，ΔE 可不按 ≤8 硬卡。五官组 ΔE 和人眼都过 → 不局部关 axis；若 ΔE >8 或眼壳上下颠倒 → 只对五官组跑 `rotate_charts_to_axis=False`，只比五官组 cover/接缝，不拿全身 cover 去换。

**`rotate_charts_to_axis` 不是本机不支持，是快捷函数没传**：`xatlas.PackOptions` 实际暴露该字段，已在同一网格跑通。默认 axis rotate 的 cover 55.4%，关掉降到 53.7%（noaxis），说明**不能全局关**；若眼/嘴小壳必须保持上下方向，只对五官组局部关，不拿全身图集的 cover 去换。

`bruteForce` 代价很小：29,807 面 / 54,465 三角，default 4.8 s，brute 7.2 s（同一台机）。

**自研缝 17% 另开归因**：它才是 `quad_seam` 的未解面；先 round4 硬焊 + 按五官/身体分组，不与 xatlas 的 0.2% 混算。

## 五、任务与预算

| 任务 | 依赖 | 工时 | 外部成本 | 通过后动作 |
|---|---|---|---:|---:|
| W1 B1 眼/眉/嘴分件仿射 | 无外部依赖，先跑 | 1 天 | 0 | 五官走自建 |
| W1 B2 裁片平贴 | B1 接缝不可接受 | 0.5 天 | 0 | 五官走裁片 |
| W0 S00 2K vs 512 | 仅成本-信息闸门通过后；Tripo 积分 + S00 包 + 2 名评分人 | 0.5 天 | 10 积分（2K） | 决定后续积分投向；否则只跑 face_close texture-only |
| W2 xatlas 换布局 | brute 版已过 cover gate；待五官组 ΔE/接缝 | 0.5 天 | 0 | 换图集 |

顺序按最新判断：**W1 质量定位收尾 → W2 硬焊归因 → W0（仅在成本-信息闸门通过后）**。W1 已到最低可辨；W0 全身 2K 的信息增益低，不再默认排在 W2 前面。

## 六、风险与边界

- 焊点只对未绑权重的生成源用；独角兽源件未动，pack 只在 `/tmp` 副本。
- 512 图集已越过 `front.png` 的脸部源分辨率（约 150 px 宽），1K/2K 只是插值；W0 比的是先验，不是像素。
- 眼壳本身只有 17×23 px 的采样窗，B1 放大后可能拉糊；验收以「可辨」不是「清晰」。
- Tripo 2K 全身图集的脸仍只占约 3.8%，有效脸宽约 77 px；拿它对比五官会系统性低估 Tripo。要公平比较，改 face_close 的 texture-only，不跑全身 2K。
- 中间态规则还缺「dup 低、占用 50–70%」的边界验证：skirt 的 dup 11.5% 落在 5–20%，但面积 ×3.96 远超 1.15，只是“远超标验证”，不是边界验证；补测优先找 dup <5%、占用 50–70% 的资产。

## 七、工程债与收编期限

- `part_gap.py`、`shell_method_assign.py` 已在 `docs/016` 有索引（第 553、610 行）；`toollint/scripts-increment` 现为「新增未收编 0 / 名单缺项 0」，这两件不再是红点。
- `piece_texture.py:167` 的两处空值兜底已改成 `(d.get(k) or {}).get(x)` / `(d.get(k) or {}).get(x) or {}`，22:12 `toollint --no-cache` 曾回到 **OK**。
- 但 22:25 并行会话又新增 `_rigcheck/hair_attr.py`（根级未收编）与 `bind_flow.py:61/71`（两处静默吞异常），toollint 再次 **FAIL**。这两个不是本轮工具，文件仍在写，不抢改；SLO 分别保留 **2026-12-08 18:00**。
- `hair_attr.py`：22:25 并行会话新增的根级脚本；owner 需在 **2026-12-08 18:00** 前给出书面结论——要么登记 `docs/016`，要么标“临时文件/不入增量基线”，不能留“下次再看”。
- `bind_flow.py:61/71`：两处 `except Exception` 后仅 pass/continue，属静默吞未知异常；owner 同期限 **2026-12-08 18:00** 修掉或登记基线。
- **签字边界**：toollint FAIL 不拦 W0 跑图/评分采集，只拦最终交付签字。若三路结果是“Tripo 微弱领先”而 12-08 18:00 前工程债未清，按 tie 处理、不追加积分——微弱信号不足以在管道可靠性存疑时做不可逆决策。
- SLO 单独盯，不放进加权完成度；逾期按“新件未收编/新增静默异常”补基线，不让红点常态化。

## 八、产物

- 工具：`_rigcheck/uv_weld_pack.py`（TOOL_REV=2，round4 焊）
- 第二资产读数：本文 §一；源件 `.work/unicorn_bind_4k_2026-12-07/uni_body_m.obj` 未改
- B1 底料：`_rigcheck/.work/trials/t3_features/features_weld_packed.obj`（30 岛 / 48.6%）；来源 `T3_face_atlas/features_only.obj`
- B1 壳表：`_rigcheck/.work/trials/t3_features/features_shells.json`（14 壳面数 / bbox / 质心；眼 56+56 面已对上 `eyes_parts.json`）
- B1 12 件标定：`_rigcheck/.work/trials/t3_features/b1_parts12.json`（12 个 src 框 + cell；胸针/碎片排除）
- B1 图集/网格/验收图：`b1_atlas.png`、`b1_features.obj`、`b1_on_skin_1024.png`、`b1_metrics.json`（均在 `_rigcheck/.work/trials/t3_features/`）
- B1 验收拼板：`_rigcheck/reports/visual_proof/group_color_私服/b1_12parts_1024.png`
- W2 硬焊对照：`_rigcheck/.work/trials/t3_quad_hardweld/xatlas_hardweld_compare.json`（原始 vs round4；zero_uv 均 107）
- W2 打包参数扫描：`_rigcheck/.work/trials/t3_quad_hardweld/xatlas_pack_sweep.json`（brute cover 64.0%）
- W2 目视：`_rigcheck/reports/visual_proof/group_color_私服/xatlas_pack_default_vs_brute.png`
- W2 overlap 定位图：`_rigcheck/reports/visual_proof/group_color_私服/xatlas_brute_overlap_cells.png`
- W2 zero_uv 分组：`_rigcheck/.work/trials/t3_quad_hardweld/zero_uv_shell_groups.json`
- W2 overlap 壳归属：`_rigcheck/.work/trials/t3_quad_hardweld/overlap_shell_groups.json`
- W2 嘴壳调参：`_rigcheck/.work/trials/t3_quad_hardweld/xatlas_chart_sweep.json`
- W0 贴错壳检查：`_rigcheck/shell_bbox_match.py`、`_rigcheck/test_shell_bbox_match.py`（1/1）
- W2 工具封装：`_rigcheck/xatlas_pack.py`、`_rigcheck/test_xatlas_pack.py`（4/4）
- 对照实验包：`/home/user/Doubao/chats/38458854165480450/T3_UV_compare/`（README 协议 + `scores.csv` 双路 + `scores_3way.csv` 三路；`blind/` 图像槽等 Tripo 2K 出图）
