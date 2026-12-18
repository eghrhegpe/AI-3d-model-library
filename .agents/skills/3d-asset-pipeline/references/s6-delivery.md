# G4 选版入库·交付（工具卡 s6）· 交付出库 / 验收指针 / 多服饰 / 控制台

## 入口（一条命令）

```
python _rigcheck\run.py deliver --asset X --blend x.blend --glb x.glb --out rigcheck-dist\X\asset.json --poses
```

`--poses` **必带**；重跑 deliver 记得 `--note` 带 known_limits，否则被洗掉（docs/003，历史 S2 节）。
`--s3gate reports\s3gate\<件名>.json` 可选透传：把 G1 出口体检判定随交付冻结进 `checks.s3gate`（R41-F2，见 G2 入口卡 s4a-smart-uv）。
交付件 `.blend/.glb` 放成品区 `rigcheck-dist/<资产>/<服装>/绑定工作区（<生成线>）/`（落点 `deliver_layout.py` 算），
`asset.json` 同址，`files` 指成品区仓内相对路径（docs/740）。

## asset.json 指针（别被洗掉）

- `files.blend/glb` + sha：交付本体；`known_limits`：已知限制（重跑会洗，必须 `--note` 带）。
- `files.gen_version/gen_obj/gen_outfit`：生成源基准版指针（docs/714/717）；`gen_fbx` 只在有最终 FBX 时补，不指智能网格白模。
  `status_scan` 验存在（`GEN_SRC_MISSING` 红旗）并拦「gen_obj 仍指智能网格」的旧指针（`GEN_PTR_STALE` 黄旗）；`manifest` 整份重建时保留 `gen_*` 键。
- `refs.outfits.<服装>`：每套服装的 character_art + views 五槽位；主服装在顶层 `refs.character_art`。
- **状态词规范**：选版写「基准版」不写「最优/最终」（docs/148/717）。


## 多件交付件的 `geometry` 块只描述最大网格（2026-12-08 实测）

`deliver` 的 glb_probe 对多 mesh 的 glb 只取顶点最多的那一件算 `geometry`：甜品店服 62 件交付后
`files.outfits.甜品店服.geometry` 写成 `vertices 9014 / triangles 14366 / height_m 0.6627`，
而整身实际 26,580 顶点 / 1.166 m。**别拿这个 height_m 当角色身高**（形变 gate、骨长判定都按它算会错一半），
看整体尺寸用 blend 侧 bbox 或 `run.py budget`。单网格资产不受影响。

**更严重的那层（2026-12-09 更正）：glb 本身就是残的**。`glb_export` 默认只导顶点最多的一件，
多件资产不加 `--all` 时产出的 glb 只有 1 个网格——甜品店服 62 件里 61 件从未进入交付件，
而 `geometry` 的 9014/14366/0.6627 正是那一件的读数。判据：`json chunk` 里 `len(meshes)`；
62 件应为 `62`、约 3.0MB，单件版是 1.5MB/1 个 mesh。
后果不只是记账：`deliver` 的动作探针只量 glb 里有的件，于是**交付数字比真实读数小**——
本资产残 glb 报 walk_cycle 帧 12 = 14.59mm，全件版重跑为 **18.69mm（gate 10.47mm，28 边超线）**，
坏姿态也从「106 个单骨」变成「134 条 / 44 个」。多件资产一律 `glb_export <blend> --all --force` 再 `deliver`。

## 多服饰（第二套进门）

同角色第二套服装撞五个单服装假设——断点矩阵 docs/715：

| 链 | 修法 |
|---|---|
| 参考图/叠加 | `overlay --outfit` 取服装基准；`--ref-art` 只写顶层、第二套走 `--ref-view` |
| 变体读数/Δ | 跨生成源同名件加源前缀（`「服装·源名」`），变体页显示资产相对路径 |
| 状态/闸门 | 服装层内 `生成源（…）` 在 glb_gate 仍是 `zone=source`，不计交付 |
| 交付指针 | 资产卡/G0·接手（s0-intake）顶层主指针优先、`refs.outfits` 兜底（旧逻辑把旁套当主服装） |
| 参考图串台 | `implicit_main_outfit` 补隐式 tab，推测图归属认「注册过 or 含参考图/」（docs/716） |

第二套立绘：`manifest.py --ref-view 服装.character_art=REL`（docs/715）。

## 重导与导出（独立入口，不走 deliver）

- 改完骨架/权重重导 GLB：`python _rigcheck\run.py glb_export x.blend [--out x.glb]`
  默认取顶点最多网格 + `DEF-` 骨最多骨架；同名 glb 已存在要 `--force`（防误覆盖交付件）。
  重导只换 glb，`asset.json` 的 sha 要再跑一次 `deliver` 才更新。
- VRM：`python _rigcheck\run.py vrm x.glb --out x_vrm.glb [--name 角色名 --author 作者]`
  输入必须是已含 `DEF-*` 骨架的交付件 GLB，不是 `.blend`。

## 验收与观感

- 数字出门：`docs/001` 判据 + `_rigcheck/reports/*.json` 读数。
- 观感固定图：`python _rigcheck\run.py shots --glb x.glb`（docs/110，用法与渲染坑；产物 `<outdir>\<glb文件名>_grid.png` 三联拼图，不带 `--outdir` 默认落 `_rigcheck\reports\shots_<glb文件名>\`）。
- 缺陷定位：`docs/105` defect_export 三条命令 + 三叠加页，X 光看超线边挂哪根骨。
- 控制台：`python _rigcheck\run.py serve` → http://127.0.0.1:8123。

## 停止条件

- 指针全部 `exists=True`、零 `GEN_SRC_MISSING`/`DELIVERABLE_MISSING`、
  形变双口径过闸、`run.py status` 全树正常 → 交付完成。
- `known_limits` 非空必须如实写进交付说明，逐条写进（用户要第一时间知道问题）。

## 详读指针

`docs/003` 状态机 · `docs/001` 验收判据 · `docs/110` shots · `docs/105` 查看器 ·
`docs/138` 存储 v2 · `docs/713/715/716` 多服饰 · `docs/714/717` 生成源指针与选版表述。

## 交付前置：骨-网格兼容性体检（非阻塞）

```bash
blender -b <blend> --python _rigcheck/fit_probe.py -- --out <diag>/fit_probe.json
```

只作预警：`EMPTY`（空骨）与 `FAR`（骨位不匹配）需要人判断是否接受为 known_limit；`DRAPE` / `HULL` 是宽袍噪声，记录不处置。

## 对用户怎么说（口径句）

- 交付时把三件事说清：交到了哪、还缺什么（`known_limits` 逐条讲）、现在能不能用（形变和闸门读数）。
- 已知问题放在最前面讲，不等用户自己发现。

措辞按 [voice](voice.md)。
