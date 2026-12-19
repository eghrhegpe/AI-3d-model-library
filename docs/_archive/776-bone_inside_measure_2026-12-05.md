> ⚠️ **2026-12-05 修订**：本文的「最近表面有符号距离」判定在单层/开口壳上是**假绿**——
> 丛雨 `DEF-hand.L` 报 bare=−231.4mm → OK，而同一根骨半径 50mm 内 0 顶点、26 向射线 19 向打空。
> 判定请改用 `run.py cover`（方位覆盖率），见 `docs/782`。本文的读数仍可作「离表面多远」的参考。

# 骨在不在皮里，怎么量——以及为什么「拆件后不难算」这个直觉是反的

> 一句话：这份资产**一个闭合壳都没有**（48 个壳全带边界边：领口/袖口/踝口/裙摆），所以在合并体上做射线奇偶会穿 6 层、在单壳上直接失效——拆件后反而**不能**用经典的「点在体内」测试。退到距离口径后四件实测 73 根 DEF 骨全部在内，最浅 49mm（芳乃 `DEF-shoulder.R`），所以穿模不是「骨跑出皮」造成的。
> 服役：证据
> 来源：本机实测（Blender 5.2.5 headless；`run.py inside` 四件读数落 `reports/weights/*_inside.json`（`weights/` 料不进库，可重跑再生）；工具 `_rigcheck/bone/bone_inside.py` + `tests/test_bone_inside.py` 18 项）
> 状态：现役
> 2026-12-05

## 一、直觉为什么是反的

「拆件了，每件是独立壳，算骨在不在里面应该不难」——前半句对，后半句不成立：

| 想法 | 实测 |
|---|---|
| 每件是闭合壳，射线奇偶可靠 | **48 个壳全部有边界边**（拆件就是切开的：领口、袖口、踝口、裙摆）。开放曲面上 parity 无定义 |
| 合并体上做一次也行 | 从躯干内部打 ±Z 射线，命中 **6 次**（身体壳 + 内衬 + 外衣 + 里外各一次），偶数 ⇒ 判「在外」。`DEF-spine` 当场翻车 |
| 用权重反推「骨属于哪件皮」 | spine 的权重质量落在**裙片**（`Body#4`）上，hand 的落在裙摆上——权重说的是「谁驱动谁」，不是「谁包着谁」 |

第三条尤其要记住：**权重不是几何归属**。拿「该骨权重最大的壳」当它的皮，四件里 19–32 根骨会被判「跑出自己那件皮」，全是假红。

## 二、最后能算的是什么

只剩两个量是真能算、而且不依赖闭合性：

1. `bare_mm` = 骨段 7 个采样点（t=0.08..0.92，**排除两端**——关节头尾本来就在表面附近）各自到**最近表面**的有符号距离，取其中最大的那个。
   - 负 = 至少在某一层皮的里侧，绝对值 = 埋在皮下多深；
   - 正 = 最近的那层皮也在它外面 ⇒ **露着**。
2. `own_gap_mm` = 到「权重归属壳」的有符号距离，**只作参考不进判定**（理由见上表第三条）。

判定只有两档：`BARE`（`bare_mm > --skin`，默认 2mm）/ `OK`。

## 三、四件实测

| 件 | DEF 骨 | BARE | 最浅的三根 |
|---|---|---|---|
| 丛雨（私服） | 73 | 0 | `spine.006` -67.7mm、`spine.005` -87.6mm、`shoulder.L` -98.7mm |
| 芳乃（制服） | 73 | 0 | `shoulder.R` **-49.3mm**、`spine.002` -50.4mm、`upper_arm.R` -58.2mm |
| 芦花（私服） | 73 | 0 | `spine.006` -70.5mm、`spine.005` -76.4mm、`upper_arm.L` -100.1mm |
| 莲（常服） | 73 | 0 | `spine.005` -105.2mm、`spine.006` -122.0mm、`shoulder.R` -139.8mm |

结论：**骨架和网格的「包住」关系是好的**，最浅也有 4.9cm，离 2mm 的风险线差一个数量级。
所以「抬腿穿模」不是骨头露出皮外，而是 `docs/774` 那条：权重把别处的布/腿拽过来了。

## 四、这条量的边界（必须写清）

1. 它是**距离**，不是布尔「在体内」。后者在开口壳上没有定义，别假装有。
2. 「深度 -700mm」这种数会出现在大摆裙里（点确实在裙壳里侧），不代表安全——所以只报 `max`（最薄那层）不报 `min`。
3. 单轴采样 7 点：骨很长时可能漏掉中段的凹陷。`--samples` 目前硬编码在 `SAMPLE_T`，需要时再开 CLI。
4. 它只管「静置姿态」。摆到 90° 之后皮会不会被顶穿，是形变闸门（`deliver` 第 3 步）的事。

## 五、复现

```bash
export RIGCHECK_BLENDER=/home/user/opt/blender-5.2.5-linux-x64/blender
python3 _rigcheck/run.py inside \
  --blend "rigcheck-dist/千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/.work/animfix/congyu_walkik.blend" \
  --out _rigcheck/reports/weights/congyu_inside.json
python3 _rigcheck/tests/test_bone_inside.py
```

## 五点五、链模式 `--bones` + 出图（2026-12-06，`docs/1003` §十六）

`--bones a,b,c [--shot p.png] [--views front,side]`：沿骨段 7 点量到**最近非头发件**的中位间隙，
链级中位 ≤ 60 mm ⇒ `FIT`，否则 `OUTSIDE`（rc=3）；`--shot` 出灰模 X-Ray + 红管叠加图。

实测：丛雨右臂链 71.8 mm `OUTSIDE`（`hand.R` 94.5 mm，源网格手举到头而骨架垂臂），
芦花对照 36.9 mm `FIT`。**逐骨 `verdict` 不动**（距离口径，`bare` 在上述形状里会假绿到
`-386.8 mm → OK`），链模式是另开的一档，别拿它替换 `BARE`。

## 五点六、骨管图的二修：X-Ray 不生效、朝向错、单色（2026-12-08）

本节修的是**图**，判据一条没动。三处实测缺口：

1. **`show_xray` 只在视口生效**：`bone_inside --shot` 渲出来的灰模仍是实心，红管几乎全被布吃掉。
   旧图里彩色像素占比 0.00%（DeepSeek 首跑）～0.34%（小春 `bones_flat_front`），等于没有信息。
   现在改**两趟渲染再合成**：趟 1 灰模（透明底）、趟 2 骨管（透明底），numpy 里骨管压灰模；
   `--shot-xray` 的含义随之变成「灰模残留不透明度」（默认 0.45，chain/status 0.35，0=只看骨）。
2. **front 硬编码 +Y**：脸朝 ±X 的件（DeepSeek 实测）拍出来是侧视。改走 `facing.resolve_front`；
   同时给 `tools/geometry/facing.py` 补了 Mixamo 的 `LeftToeBase/LeftFoot` 模式，现在打印 `rig(+X via ...)`。
3. **单色红**：链、左右、逐骨判词都看不出。新增 `--shot-color red|chain|status`；
   `chain` 按脊柱/左臂/右臂/左腿/右腿着色，`status` 按 `BARE/SKIN/OK` 着色；默认 `red` 不变。
   另加 `--shot-all`（画全部 deform 骨，不只看 `--bones` 链）、`--shot-joints`（关节球）、
   `--shot-size`（默认 640×900）、`--axis`（覆写朝向）。

复现（DeepSeek，67 骨全开）：

```bash
blender -b upstream/DeepSeek_Reset_4K_Lite/.../DeepSeek_Reset_4K_Lite.blend \
  --python _rigcheck/bone/bone_inside.py -- \
  --bones mixamorig:LeftArm,mixamorig:LeftForeArm,mixamorig:LeftHand \
  --shot /tmp/ds_overlay.png --views front,side \
  --shot-color chain --shot-all 1 --shot-joints 1 --shot-size 1024x1024
```

实测 13.8 s；彩像素占比从 0.00% 提到 1.21%（强饱和 0.92%），面朝 +X 正确。
**图的边界**：不出字、不画图例、不标尺度——这些属于说明图，不进流程；
机读信息落在 `chain.shot_meta`（color/views/all_bones/joints/size/xray）。`--shot-all`
只出图时可以不传 `--bones`：`--shot p.png --shot-color chain --shot-joints 1`
自动画全部 deform 骨，JSON 落 `shot` 块（`bones_drawn` / `facing` / `body_alpha` / `size` / `views` / `legend`）；
要链判词才传 `--bones`，此时 `--shot-all` 只影响画什么。左右识别已兼容 `.L.001` / `_R` 这类带序号命名。

证据：`_rigcheck/reports/weights/deepseek_bone_overlay_2026-12-08/readout.json`
（命令/朝向/耗时/链判词/彩像素比例/文件 sha256；PNG 按 `reports/.gitignore` 不入仓）。

## 六、下一步

1. `--skin` 之外再加一档「相对骨长」的门限（手骨 70mm 与大腿 140mm 用同一个 2mm 不合理）；
2. 把这套「开口壳只能测距离」的结论写进 `docs/1003` 的拆分口径，避免下一轮又有人去写 parity；
3. 真要判「皮在骨外」，需要**广义缠绕数**（generalized winding number）——它对开放网格也有定义，代价是要解一次稠密系统；这批 26k 顶点的量级可以先在单件上试。
