# 1100 · 截图链与读数对账：视觉回归能不能证明数据（2026-12-07）

> 一句话：按顺序跑 `shots`/`views`/`limbprobe`/`viewcompare`/`shotdiff`/`overlay` 对账，截图先抓出 `views` 的 rest 基线错与私服2 贴图全丢；并记下 `cloth 6.94× vs 1.56×` 在 thigh60 热区上只差 1.4 倍，面积级不支持「严重四倍」的叙述。
> 服役：现役
> 来源：2026-12-07 用户「用所有截图工具依次证明视觉回归契合数据」
> 状态：2026-12-07 落地；`bind_views` rev2，`test_bind_views` 24 项过；私服2 接图版留在 `.work`，未回写交付 blend

> 用户要求：不要只给数字结论，用项目已有的所有截图工具依次证明「视觉回归与读数契合」。
> 本文只记录这一轮真跑出来的图、读数、以及**图与数不一致的地方**。产物都在
> `_rigcheck/reports/visual_proof/`（不入库）。

## 一、跑了哪六件、各证明什么

| 工具 | 命令要点 | 本次用途 | 产物 |
|---|---|---|---|
| `shots` | `--blend … --outdir …` | 静帧三视图：静息状态到底正不正常 | `shots_制服/`、`shots_私服2/`、`gray_制服/`、`gray_私服2/` |
| `views` | `--preset arms --heat --heat-max 200` | 姿态矩阵 × 位移热力：哪块被拽走 | `views2_arms_制服/`、`views2_arms_私服2/` |
| `limbprobe` | `--bone thigh.L --deg 60 --axis X` | 裙摆特写：静息/摆后/差异三联 | `limb_制服/`、`limb_私服2/` |
| `viewcompare` | `--models <glb> --ref-front <三视图>` | 模型与设定图并排 | `viewcompare_制服/`、`viewcompare_茉子/` |
| `shotdiff` | `a b --json …` | 同机位两图逐像素差（均值/p95/超线面积/IoU） | `diff_texrelink_私服2.json` |
| `overlay` | `--glb <glb> --ref <立绘>` | 模型剪影与立绘轮廓叠合 | `overlay_制服/ref_overlay_*.png` |
| `eyediag` | `--blend <blend>` | 眼部闭合件特写 | **未产出**：整模没有独立头壳，工具拒绝（rc=2） |

## 二、截图先抓出两个「数据本身是错的」

### 1. `views` 的 rest 基线选错（rev1 → rev2）

第一轮 `views` 出来的 rest 格是破布：裙摆撕裂、手臂消失、鞋和腿错位；双臂 90° 读数是
**max 160.6 mm / 25,640 v**，几乎整件都在动。

查 blend：Tripo 捆好的件保存着一整套对齐姿态（`DEF-spine` 等 25 根骨 quaternion 非单位，
例如 spine 绕 Y 约 90°）。`bind/bind_views.py` 摆骨前清 `matrix_basis`，等于把这套对齐姿态也清掉，
网格按错误静息评估——图才会碎，热力才会把「清姿态」的 90° 位移算进每一格。

改法（`VIEWS_REV = 2`）：

- 读文件时快照 `base = {bone: matrix_basis.copy()}`，rest = 文件保存姿态；
- 每格先恢复 base，再在 base 上叠加 `Rx(ax)·Rz(az)` 增量；
- 结束时恢复 base，不再 identity；
- 多骨架文件（Metarig + RIG-*）按「带网格子件」挑骨架，不再抓 `data.objects` 第一根。

修后同一件、同一姿势：

| 件 | rev1 读数（清 basis） | rev2 读数（保姿态） |
|---|---|---|
| 茉子·制服 | 160.6 mm / 25,640 v | **132.3 mm / 2,682 v** |
| 茉子·私服2 | 94.6 mm / 7,086 v（本来就是 T-pose 存盘，未受此错影响） | **94.6 mm / 2,827 v** |

rest 格也从碎布恢复成正常站姿。**这条是截图否掉读数**：不是模型突然变好，是原读数基线错。

### 2. 私服2 的四张贴图全丢

`shots` 出来整件是洋红。`texprobe`：4 张 `常陆茉子-休闲服-v1_副本_副本_*.jpg` 全部
`packed=False / 0x0 / MISSING`（exit 2）。也就是说这件此前的「数值干净」从来没有任何视觉依据——
它根本渲不出贴图。

`texlink` 找到同角色 `贴图生成（4Kpbr-v1su）` 四通道（basecolor/normal/rough/metal），
`--apply --out` 写到 `_rigcheck/.work/trials/matsuri_私服2_tex.blend`（不动原 blend），
`texprobe` 4/4 packed OK；重渲 `shots` 恢复正常。

同机位 `shotdiff`（缺图版 vs 接图版，1024×1024）：

```
BBOX a=[175,66,848,957] b=[175,66,848,957] dmax=0 OK
DIFF mean=7.186 p95=122.000 over32=11.79% iou=0.8287
```

同帧门槛 0 px、IoU 0.83、超线面积 11.79%——差异确实来自贴图，不是构图漂移。

## 三、图与数对得上的部分

- **静帧正常**：`shots` 三视图与 `viewcompare` 并排，比例、发束、裙长、袜口与设定图一致；
  `overlay` 制服剪影 IoU **0.7405**，长宽比 1.0285，躯干带宽度误差均 22.1% / 峰 60.3%
  （峰差在裙摆外扩与发束，不在骨架比例）。
- **缺陷只在摆姿后出现**：rest 格干净，`views` 双臂 90° 起裙摆/袖口开始被拽，
  `limbprobe` thigh 60° 把裙摆下缘拖成尖刺；两件都如此。
- **贴图修复可量化**：见上 11.79% 超线面积。

## 四、图与数对不上的部分（这一轮最该记住的）

### `cloth 6.94× vs 1.56×` 不等于「面积差 4.4 倍」

`limbprobe` 同一姿势（thigh.L 60°）的差异热区：

| 件 | front 热区 | side 热区 |
|---|---|---|
| 制服（bindgate cloth 6.94×） | 50,954 px | 37,894 px |
| 私服2（bindgate cloth 1.56×） | 53,180 px | 27,280 px |

front 面积几乎一样，side 只差 1.4 倍。说明 6.94× 是**峰值边拉伸比**（少数裙褶边被拉到极限），
不是「整条裙子动得更厉害」。截图支持「两件裙摆都被腿拖带」，不支持「制服比私服2 严重 4 倍」这种面积级叙述。
此前「短裙不决定成败、私服2 最接近绿」的结论，在视觉上只成立到「rest 干净、裙摆未撕裂」，
不成立到「私服2 的裙摆受力小一个量级」。

### 跨件「同一把尺子」并不严格

制服 blend 保存的是 A-pose（臂下垂），私服2 是 T-pose；两副骨架的 rest 朝向也不同。
同一个 `thigh.L X +60°` 在私服2 上表现为侧向劈腿、在制服上是前抬——轴语义不可跨件直译。
bindgate 的 cloth 比是「各件相对自己 rest 的边比」，可以横向排序，但不能当同一姿态下的绝对量。

### 眼睛：工具直接拒绝

`eyediag` 找不到头/脸壳（整模只有一件 Body），与 `eyeprobe` 的 `EYE_PAINTED_NO_ISLAND` 一致：
眼睛是画在脸贴图上的像素，没有可开合的独立件。截图这一环无输出，本身就是结论。

## 五、复现

```bash
cd /home/user/dev/AI-3d-model-library
python3 _rigcheck/run.py shots --blend <blend> --outdir _rigcheck/reports/visual_proof/shots_x
python3 _rigcheck/run.py views --blend <blend> --outdir … --preset arms --heat --heat-max 200
python3 _rigcheck/run.py limbprobe <blend> --bone thigh.L --deg 60 --axis X --outdir … --tag skirt
python3 _rigcheck/run.py viewcompare --models <glb> --ref-front <ref.png> --outdir … --views front,side
python3 _rigcheck/run.py shotdiff a.png b.png --json …
python3 _rigcheck/run.py overlay --glb <glb> --ref <立绘.png> --outdir …
```

## 六、边界

- `views` rev2 只改基线语义，不重算历史读数；旧 `views` 目录里的热力数字不要再引用。
- 私服2 只有 4K 贴图包，没有 2K 版；接图版仅用于视觉对账，**未回写交付 blend**（4K 超出「2K 默认」口径，见 docs/809）。
- `limbprobe` 判词 `LIMB_OK` 不覆盖裙摆布料拉伸，只覆盖肢体框选与差异图生成；不能用它替代 cloth 闸。
- `shotdiff` 只在同机位同构图下有效；rest vs 摆姿会因 bbox 变化判 `INVALID_FRAME`，这是正确行为。
