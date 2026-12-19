# 1193 · 先把「口径」钉住：framing_rev、读数分组、剪影图（2026-12-08）

> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：按 critique 的顺序先做**版本标记与列注释**，再谈取景。做的过程中发现上一轮我自己报的「主体只占画幅 11%」是**面积占比**，而画高占比其实是 **86.9%**——取景没有病，病在指标口径。取景因此不动，但版本冻结和分组照做。
> 服役：证据
> 来源：用户 critique（取景先冻结版本、剪影图并列、校准前只进旁路、判词并列落地）

## 一、先纠一个自己的错

| 指标 | 旧报法 | 实况 |
|---|---|---|
| 「画幅占比 11%」 | 剪影面积 / 画幅面积 | 人体是窄条，面积占比天然低 |
| 画高占比 | 没报 | **86.9%**（正交框 = 最大跨度 ×1.15，正是 `shot_turnaround` 的设定） |

所以「把取景从 11% 提到 40%」这个前提不成立：按画高算已经 87%，再提就是贴边裁切。这轮不改取景参数，只把指标改成 `fill_height_pct`，并把 `area_pct` 明确标注为「旧口径，不能判大小」。

## 二、framing_rev 单源

新增 `_rigcheck/tools/viewer/framing_rev.py`：

```
FRAMING_REV = "v1-ortho-1.15"
ORTHO_MARGIN = 1.15        # 正交框 = 最大跨度 × 该系数 → 画高 ≈86.9%
```

- `shot_turnaround` 的 stamp `extra` 与 `pose_sidecar.json` 都写 `framing_rev` / `ortho_margin`；
- `clayqa` 的每条读数都带 `framing_rev`，跨 rev 不许横比；
- 旧图一律算 `v1-ortho-1.15`（未重渲，legacy）；
- 换 margin、改正交/透视、改画布比例 = 新 rev。改参数必须同时改这个文件，否则读数会静默混口径。

顺带：`toollint` 在本轮抓到 `shot/shot_turnaround.py:334 读到从未绑定的名字 framing_rev`——import 漏了。这是语法检查看不见、跑到才炸的那类，已补 `import framing_rev`。

## 三、读数分组 + 列注释

`clayqa` 输出改成两组，永不混进同一判词：

- `gray_*`：灰度均值、过曝像素比、细节能量 —— 只答「受光/体积转折读不读得出」。
- `silhouette_*`：剪影面积、**画高占比**、连通块、镜像 IoU —— 只答「外轮廓完不完整」。
- `aux`：镜像 IoU、连通块标 `aux=True`，校准前只做同件前后对比。

每条读数在 json 里带 `columns` 注释：`measures`（测什么）/ `cannot`（不能判什么）/ `rev`。例如：

```
silhouette.mirror_iou: 测「正面左右镜像重叠率」，
                       不能判「未校准：不对称姿势/单侧道具/碎发都会压低，只做同件对比」
silhouette.components: 测「剪影像图有几个分离块」，
                       不能判「网格碎不碎——碎壳归 defect_inv.fragmentation」
```

## 四、剪影图作为新增产出

`clayqa --write-silhouette DIR` 从灰模图按背景阈值直接导出黑形白底剪影（不依赖 Blender）。灰模不动，剪影并列；灰模答受光与体积，剪影答外轮廓与破洞。

真·渲染剪影（纯黑材质）仍需 Blender。~~当前环境无 Blender~~ **（2026-12-09 更正：错判。本机 `~/opt/blender-5.2.5-linux-x64/blender` 可执行、`try_find()` 命中，只是不在 PATH；见 docs/1196）**，遗留项改为"在本地实跑一次纯黑剪影"。

## 五、校准基准件排查（关键发现）

`pose_std_congyu_uniform`（一直被当标准件）导出剪影后人工看：**她有一根单侧长辫拖到左下方**，是设计上的不对称。镜像 IoU 0.441 不是阈值错，是形状真的不对称。拿它当校准基准会把阈值校到错误位置。

校准基准的硬条件：T-pose（或 A-pose）+ 无单侧长饰物 + 无碎发遮挡 + 已知对称。库里符合的候选还要筛，这轮先不硬调阈值。

## 六、边界（不做的）

- 不用剪影连通块推断 shells / fragmentation：两者相关但不等价，join 看相关性可以，换算不行。
- 取景参数不动（见 §一）。
- 镜像 IoU / 连通块不进判词、不进 top-k。

## 七、落地清单

| 项 | 状态 |
|---|---|
| `framing_rev` 单源 + stamp/sidecar 写入 | 已完成（~~渲染端未实跑，无 Blender~~ 12-09 已本地实跑：shots 13.1s、4 视图、selfcheck PASS） |
| `clayqa` 分组 + `columns` 注释 + `fill_height_pct` | 已完成 |
| 剪影图导出 `--write-silhouette` | 已完成（灰模派生） |
| `tests/test_clayqa.py` 3 项（画高 86.9%、对称 IoU=1.0、列注释齐） | 通过 |
| docs/016 收编 clayqa（589 覆盖 589） | 已完成 |
| 校准基准件筛选 | 未做（先找到对称件再谈阈值） |
