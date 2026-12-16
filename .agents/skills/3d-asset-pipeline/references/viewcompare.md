# viewcompare · 对照图渲染（唯一维护处）

定位：一条命令，三种用途——S3a 白模体检、S3 选版、S5 贴图改前后。区别只在 `--models` 和 `--mode/--views`。
**参数与产物只在本文件维护**；各卡的用法只写「拿它干什么」，块不复制（同 s5b 对五项清单的做法）。

图注与汇报写法按 [report-layout](report-layout.md) 和 [voice](voice.md)：对照 grid 必展，同内容的单视角图只存档。

它**只出对照图，不出变更指标**（变更指标归 [visual-regression-probe](visual-regression-probe.md)）。

## 骨架

```powershell
python _rigcheck\run.py viewcompare ^
  --models <版1>.obj <版2>.obj ^
  --ref-front 参考图\views\front.png [--ref-back 参考图\views\back.png] ^
  --mode <gray|tex> --views <视角列表> --outdir <资产>\.work\viewcompare
```

| 参数 | 取值 | 说明 |
|---|---|---|
| `--models` | 空格分隔，按版数给 | 多版纵向堆叠，每版一行 |
| `--ref-front/-back` | 参考图 `views/` 下的正/背图 | 置顶一行；缺参考图就少这一行 |
| `--mode` | `gray` 白模 / `tex` 带材质 | 白模判形态，贴图判观感 |
| `--views` | `front,back,side` 或加 `q34` | 贴图复核用四视角 |
| `--outdir` | 固定 `<资产>\.work\viewcompare` | 与 `shots` 的 outdir 分开 |

## 两种现用形态

白模（选版 / 体检，三视角灰模）：

```powershell
python _rigcheck\run.py viewcompare ^
  --models v1.obj v2.obj v3.obj v4.obj ^
  --ref-front 参考图\views\front.png --ref-back 参考图\views\back.png ^
  --mode gray --views front,back,side --outdir <资产>\.work\viewcompare
```

贴图（改前后 / 多档，四视角带材质）：

```powershell
python _rigcheck\run.py viewcompare ^
  --models v4-2k.glb v4-精修.glb ^
  --ref-front 参考图\views\front.png ^
  --mode tex --views front,back,side,q34 --outdir <资产>\.work\viewcompare    # 只渲不判
```

## 产物

- 总拼图 `<outdir>\view_compare_grid.png`：参考图顶行 + 每版一行——**白模对照必展这一张**（单视角已含在 grid 内，只存档）。
- 每版每视角 `{tag}_{view}.png`：被 grid 覆盖，仅存档；要看某处放大另跑特写图，按 report-layout §3「展示分级」作为推荐图展示。
- 出图后 `dir <outdir>` 确认 grid 落盘再让用户看；缺 grid = 没跑成功，旧目录里的图不算。

## 边界

- 控制台 `compare-shots` 是**另一口径**：走 `mesh_render.py` 单版三视角（front/back/left）落 `reports/compare/<资产>/`，不出 grid、不收多版（`docs/110`）。
- 单版标准三视图用 `run.py shots`，与 `viewcompare` 各出一张、并排给用户看。
- 渲图只提供事实，判词归用户：三态记录与写回见各卡的「四视图观感复核」（`fv_*` 清单只在 [s5a-texture-first](s5a-texture-first.md) 那一处维护）。
