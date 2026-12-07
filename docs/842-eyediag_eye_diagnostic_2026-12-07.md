# 842 · `eyediag`：眼部闭合件诊断（深度 / 骨通道 / 标注图）

> 一句话：**睑卡片这类"贴在已成型的脸上"的补件，靠看图看不出三件事**——它在脸壳内还是外、挂的骨到底推不推得动、行程够不够露出来。本工具把这三件做成读数 + 一张带描边/色标/数值的图。
> 服役：现役
> 来源：战舰少女-独角兽（常服）4K 重绑 · blink 方案返工
> 状态：2026-12-07 建

## 为什么会有这个工具

B 方案（睑卡片 + `eye.L/eye.R`）第一次"看着盖上了"，但换口径一测全是假绿：

- 我读的是 `ob.data.vertices` 的**原始顶点**，armature 形变只存在于 evaluated 结果里 → 恒 0 位移，于是判了"骨通道死了"。
  实际骨是通的：转 20° 位移 29.03px / 6.53mm（L）、80.24px / 18.21mm（R）。
- 我用"对象级前移 3.6mm 后屏上变了多少 px"当行程判据，但正交正面相机沿 +Y 看，**沿视轴的平移在屏上恒 0px** → 也是假 0。

两条都是"口径错，读数看着像结论"。工具存在的意义就是把口径写死在一个地方，别再靠手写临时脚本各自为政。

## 三个量（同口径）

| 量 | 怎么测 | 单位 | 能回答 |
|---|---|---|---|
| 深度 | 件顶点 → **所有非眼件壳的最近面**（面级 BVH，不是最近顶点、不是"名叫 head 的那件"）的有符号距离，符号取件自身面积加权法线方向；同时统计每件"最近面落在哪个壳" | mm（负=埋在壳内） | 静止时藏得够不够深、会不会露边、到底谁在挡 |
| 骨通道·旋转 | 驱动骨转 `--pose-deg` 度，evaluated 顶点最大位移 | px / mm | 骨到底有没有在驱动这件 |
| 骨通道·平移 | 驱动骨沿世界 +Y 推 `--shift-mm`，evaluated 顶点最大位移 | mm | 闭眼那一下推不推得动、行程够不够 |
| 可见变化 | 两版渲染做差（`base`=无卡 / `parts`=卡按行程推出），在件投影凸包内数 diff>6 的像素 | 比例 + px | 推出去后画面上到底变了多少（不判"变的是不是眼睛"） |

**口径红线**（写在这里，别再踩）：

1. 一切形变读数只能取 `obj.evaluated_get(depsgraph)`，`obj.data.vertices` 永远是 rest。
2. 平移只认 mm，不认 px：正交正面沿视轴运动在屏上 0px。旋转才用 px。
3. 深度只能按**面**量（顶点口径会偏保守 0.4–1.6mm：本件实测旧口径 −2.5/−1.62、面口径 −2.02/−0.04），且目标必须是**所有壳**——眼像素可能长在内层脸壳上，只量 head 会量错对象。
4. 可见变化的分母是件自己的投影凸包，**不等于"盖住眼睛的比例"**：卡片落在皮肤色区时几乎不做差，读数天然偏低；判"盖没盖住眼睛"仍归目视。

## 判据码

| 码 | 级别 | 含义 |
|---|---|---|
| `EYE_PARTS_NONE` | FAIL | 没找到 `eye*`/`eyelid*` 前缀件 |
| `BONE_UNRESOLVED` | WARN | 件没有可解析的驱动骨（纯静态摆放） |
| `BONE_CHANNEL_DEAD` | FAIL | 转得动 >0.5px 但…… |
| `BONE_TRANSLATE_LOCKED` | FAIL | 转得动但推不动（`use_connect=True` 锁 location 通道等） |
| `TRAVEL_SHORT` | FAIL | `gap_max + shift < 0.3mm`：设定行程仍露不出来 |
| `PART_BURIED_REST` | INFO | 静止全埋在脸壳内——靠骨前移露出，**属设计**，不是缺陷 |

退出码：0 = 无 FAIL；1 = 有 FAIL；2 = 用法错误 / 没跑成。

## 命令

```bash
python _rigcheck/run.py eyediag --blend <工作件.blend> \
       --out <读数.json> --sheet <标注图.png>
# 选件 / 换骨 / 改行程
python _rigcheck/run.py eyediag --blend x.blend --parts eyelid_L,eyelid_R \
       --pose-deg 20 --shift-mm 4.5 --head head
# 口径自检（不起场景）
python _rigcheck/run.py eyediag --selftest
```

产出：
- `<读数.json>`：`stats`（头件/骨架/相机口径）+ `readings`（逐件的深度 min/max/均、旋转 px/mm、平移 mm、逐点屏坐标）
- `<标注图.png>`：左半 EEVEE 底图 + 件轮廓黑描边 + 逐点深度色标（蓝=内、红=外）+ 右栏数值/判据/待人工三态清单
- `<标注图>.shot.png`：底图（无标注，供二次排版）

## 本轮实测（2026-12-07，示例只作口径样板）

`02C_eyelid_open.blend`（17 件 / 骨 `独角兽_Rig` / 相机 0.28·900×700）：

```
eyelid_L 35v/43f 深度 min -2.02 max -0.04 均 -1.25mm | 转 20° 29.03px 推 4.5mm | 可见变化 0.45（4318/9601px）
         最近面命中：head 1.0
eyelid_R 52v/67f 深度 min -1.72 max +0.65 均 -0.98mm | 转 20° 80.24px 推 4.5mm | 可见变化 0.299（3805/12724px）
         最近面命中：head 0.962 / hair_long_L 0.038
判读 EYEDIAG_OK（PART_BURIED_REST 仅 L，属设计）
```

三点读得出的事实：

- **R 侧静止就有 +0.65mm 的顶点在壳外** —— 这不是"藏得好"，是露边风险；之前只看渲染没抓到。
- **最近面主要是 head（96–100%）**，内层脸壳只占 3.8%，所以"量错对象"的担心在这件上不成立（但工具现在会自己报，换资产不用重新猜）。
- 面口径比顶点口径紧 0.4–1.6mm：旧读数把"刚好贴面"读成了"还差一点"，这是同一件东西两套数差这么多的原因。

## 局限（写清楚比藏着好）

- 深度是**最近面**距离，但仍在"件顶点"采样（顶点密度决定分辨率）：件稀疏时面内起伏看不到。
- 可见变化受贴图色差影响：卡与皮肤同色时 diff 不显著，读数偏低，不能反推"没盖上"。
- 只测"件相对头壳"，不测眼窝阴影、睫毛朝向、色差——那些归目视三态（`docs/1007`）。
- 渲染用自带两盏面光，只保证"看得见"，不替代 `run.py shots` 的标准验收光。
- 不判"好不好看"：`EYEDIAG_OK` 只表示三个量都算出来且没撞 FAIL 判据；观感仍要人工三态。

## 测试方式（`test_eyediag_core.py` / `test_eyediag_snapshot.py`）

判据不靠"跑一遍看看"，分两层钉：

**1. 注入矩阵（纯 stdlib，20 用例，进 `run.py selftest`）**

把 `readings` 当输入契约，手工构造缺陷读数，断言**恰好**该出的码、**不该**出的码：

| 注入 | 期望 | 为什么这条重要 |
|---|---|---|
| 正常件（move 29px / shift 4.5 / gap −1.6） | 只有 INFO + `EYEDIAG_OK` | 正常件不能出现 FAIL，否则工具没人敢用 |
| `move_px=0` | 只有 `BONE_CHANNEL_DEAD` | 写测试时抓到过它同时吐 `TRAVEL_SHORT`：根因被第二条码盖住 |
| `shift=0`（move 正常） | 只有 `BONE_TRANSLATE_LOCKED` | 区分"骨死了"和"骨被锁" |
| `gap_max=−0.6 / shift=0.6` | `TRAVEL_SHORT` | 露不出来要单独报，别混进深度 |
| 无件 / 无骨 | `EYE_PARTS_NONE` / `BONE_UNRESOLVED`（WARN 不 FAIL） | 缺件与缺骨处置不同 |

顺手立的两条规矩：**骨通道不健康时不再叠 `TRAVEL_SHORT`**（同一症状的复述），
**阈值压线按 `>=` 不算缺陷**（0.5px / 0.5mm 边界有专门用例）。

**2. 真件快照回归（默认跳过，起 Blender 约 40s）**

```bash
# 生成/更新 golden（口径有意变更时才更新，并在 docs 记理由）
python _rigcheck/run.py eyediag --blend <blend> --out <golden.json>
# 回归
EYEDIAG_BLEND=<blend> EYEDIAG_GOLDEN=<golden.json> python _rigcheck/test_eyediag_snapshot.py
```

容差写死：深度 ±0.5mm、旋转 ±2px（≈0.6mm）、平移 ±0.1mm、可见变化 ±0.02；**件集合 / 骨架名 / 判词必须逐字相同**，变了就是结构变了。
实测：正常跑 rc=0；把 golden 的 `gap_max` 改 1.78mm、判词改 FAIL → rc=1 并逐条报 Δ。

## 下一步

- U2 出口条款已把本工具挂上（`rig-binding` SKILL）；`splitgate` 之后跑一次 `eyediag`，把读数与标注图一起进报告。
- 若后续有第二类补件（睫毛、眉卡），`--parts` 直接扩，不需要新脚本。
