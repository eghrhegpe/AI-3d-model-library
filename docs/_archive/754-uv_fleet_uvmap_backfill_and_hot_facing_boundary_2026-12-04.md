# 754 · UV 判读页分色图批量补齐 + 热区 facing 口径边界（12-04）

> 一句话：把 docs/749 遗留的 9 条缺图三问件补齐岛分色图（带图率 8/17→15/17），并实测确认热区底图不能盲目补——facing 非 ±Z 的件投影会横轴错位
> 服役：证据
> 来源：本机实跑（9 件补图 + API/three/CDP 验证 + 5 件 facing 判定）
> 状态：2026-12-04

# 背景

docs/749 全模型扫描留下两类缺口：17 条能出几何的三问件里，9 条当年只写了 JSON 没出 uvmap（3D 呈白剪影），12 条缺热区正视图底图。本轮处理前一类，并摸清后一类的边界。

# 一、分色图批量补齐（已修）

## 工具

`_rigcheck/tools/uv/uvmap_backfill.py`——可重跑，默认 dry-run：

```bash
python _rigcheck/tools/uv/uvmap_backfill.py                          # 列待补件
python _rigcheck/tools/uv/uvmap_backfill.py --apply                  # 生成 1024 PNG
python _rigcheck/tools/uv/uvmap_backfill.py --apply --asset 千恋万花-朝武芳乃
```

判据（与判读页同口径）：三问产物字段（同 `uvReadKind`）→ 同源 GLB 几何可读（`_uv_mesh`）→ **有贴图可算密度**（`textures>0`）→ 缺同 stem uvmap。生成走 `glb_uv_peek.main`，按后端 `_uv_map_fallback` 的 JSON stem 命名落 `reports/uv/<资产>/`，不写读数 JSON、不覆盖已有图。

两条防呆：
- `textures=0` 的无贴图白模按设计不出分色图（`glb_uv_peek` 无 `isl_rows` 静默跳绘），不算缺口——否则脚本把"成功但没出图"误报成已补。
- `--apply` 生成后查 PNG 存在且非空才算成功，堵住上面那类静默假成功。

## 结果

| 资产 | 补图件 |
|---|---|
| 千恋万花-常陆茉子 | `uv_peek_delivered_20261202`（matsuri 同源，按各自 JSON 名出图） |
| 千恋万花-朝武芳乃 | `fangnai_sifu_v4`（私服 S5a 智能 UV） |
| 千恋万花-鞍马小春 | `koharu_sym_animated`、`鞍马小春-带贴图` |
| 战舰少女-独角兽 | `unicorn_girl` |
| 永不枯萎的世界与终焉之花-莲 | `莲-水手服三角面_带动作`、`莲-水手服三角面_贴图` |
| 碧蓝航线-独角兽 | `独角兽_幸福乐章` |
| 闪耀星骑士-百可花 | `百可花-v2-拆件-贴图-动作` |

带图率：几何 OK 的 17 条里从 8 条升至 15 条（88%）；余 2 条（芳乃私服 v4-uv、小春 sym）是 `textures=0` 白模，白剪影属预期。脚本幂等：补完再跑输出"无待补件"。

## 验证

- API：`/api/uv` 四个资产的新读数均带 `uvmap`；缺图的两条正是白模，符合预期。
- three：`/api/uvmesh` 抽 3 件（芳乃 4k 33,263 顶点、独角兽 120,000、百可花 65,675）全部出几何。
- 实机 CDP 1024×768：补图件切到判读行后 uvmap `<img>` 从 null 变 1024×1024 已加载；截图确认 3D 彩色模型 + 岛号圆点正常渲染。截图属料不进库（docs/219）：原落点 `_rigcheck/reports/legacy/outfit_scope/uv_fill_verify.png`（12-04 根级散件冻结时移入 legacy），现已出库。

# 二、热区底图不能盲目补（边界，未改代码）

12 条缺热区视图的件里 10 条有 `worst_islands_world` 数据，表面看"补张 front.png 就能出圆点"。实测**不行**：

| 件 | facing 判定 | `_uv_hot_view` 投影口径 |
|---|---|---|
| 丛雨 / 茉子 / 芦花 sym | -Z | 一致（相机沿 Z 看，屏幕 x = 世界 x） |
| 芳乃 sym | +Z | 一致但左右镜像风险 |
| `unicorn_girl` | **+X**（MEDIUM） | **不一致**——底图正面朝 X，投影仍用 x/y 平面，圆点横轴错位 |

`shot/shot_turnaround.py` 按 `obj_facing` 自动选 front 轴（独角兽判 +X，`FRONT_DIR (1,0,0)`），而 `_uv_hot_view` 硬编码用 glTF x/y 平面投影（假定正面朝 ±Z）。给 +X 件补底图会得到"底图是对的、圆点是错的"——比当前"退化为 2D 身高带"更误导。试点渲染的 `shots_unicorn_girl` 已删除，确认 `_uv_hot_view` 返回 None、退回原身高带。

> **12-04 晚更新（facing-aware 已收口）**：本节写的"未改代码、待另立课题"已由并行会话落地——`_uv_hot_view` 现已按逐件 facing sidecar 选投影平面（±Z 用 x、±X 用 z，含镜像系数），`shot/shot_turnaround.py` 渲图时自动落 `<stem>_facing.json`。缺 sidecar 时才退回 2D 身高带，不再硬套 x/y。回归测试 `tests/test_uv_hot_view.py` 钉住四向 facing。数据侧补齐见 §三。

结论（12-04 上半，已被上面更新取代）：**热区底图不进本轮补图范围**。要补必须先让 `_uv_hot_view` 按逐件 facing 选投影平面（±Z 用 x/y，±X 用 z/y 并处理镜像），这是独立课题，另立任务。现有 5 条热区（±Z 件）保持不动。

# 三、热区底图数据侧补齐（12-05，facing-aware 收口的料）

§二 的投影逻辑落地后，缺口只剩纯数据侧：哪些件缺 `shots_<stem>/<stem>_front.png` 底图 + `<stem>_facing.json` sidecar。盘点 25 件热区读数（有 `worst_islands_world` 的 GLB 件）分三类：

| 状态 | 件数 | 处置 |
|---|---|---|
| 已完整（front+sidecar，可投影） | 5（并行会话存量） | 不动 |
| 有 front 缺 sidecar | 3 | `hot_sidecar_backfill.py`，但 GLB 已不在盘 → 死读数，无法补 |
| 缺 front 底图 | 17 | 其中 9 件 GLB 在盘可渲，8 件 GLB 已消失 |

## 工具

`batch_shots_backfill.py`（可重跑，默认 dry-run，`--apply` 才渲）：批量调 `shot/shot_turnaround.py` 出 front/side/back/grid + facing sidecar，渲完按读数 stem 重命名输出（应对 GLB 文件名≠读数 stem，如 `朝武芳乃-私服-v4-2k` vs GLB `-v4_2K`）。

## 两个渲染坑（实测踩过）

1. **相对 `--outdir` 被 Blender 解析到 C: 盘根**：`blender -b` 的 cwd 不在 D:，`--outdir reports/shots_X` 会写到 `C:\reports\...`。必须传绝对路径。
2. **`obj_facing` 对白模/简单材质件系统性误判**：9 件里 4 件（独角兽_幸福乐章、鞍马小春、莲×2、百可花）`obj_facing` 判 LOW/AMBIGUOUS（镜像 IoU<0.3）→ 脚本静默沿用 `-Y` 惯例 → front.png 实为侧视图 → 圆点错位（正是 §二 警告的"比没图更误导"）。目检真值全是 +X，用 `--front-axis +X` 重渲纠正。**教训**：`obj_facing` 的矢状面 IoU 判据对无骨架/简单件不可靠，批量补 facing sidecar 后必须目检 front.png 是正脸还是侧/背。

## 结果

热区可投影件 **5 → 14**（本轮补 9）。11 件死读数（GLB 已从盘消失：8 缺 front + 3 缺 sidecar）永久退回 2D 身高带——符合"GLB 不在盘就无法定位"的物理边界，不硬补。

验证链路（in-process + HTTP，权威口径）：`_uv_hot_view` 对 14 件全返回非 None，圆点全落画布内（px/py ∈ [0,100]）。`unicorn_girl`/`独角兽_幸福乐章`/`鞍马小春`/`莲`/`百可花` 等走 `proj_axis=z`（±X facing），sym 系列走 `proj_axis=x`（±Z），四向投影口径各自正确。12-05 起 HTTP `/api/uv` 抽验两资产：战舰独角兽 `unicorn_girl` 出 `hot_view`（proj=z mirror=-1 inb=5/5）、丛雨 `congyu_sym_animated` 出 `hot_view`（proj=x mirror=-1 inb=5/5），与 in-process 一致。

## 镜像纠错回归（12-05，本轮发现）

投影表落地的过程中钉死一个**存量件的错向 bug**：`_uv_hot_view` 旧代码对 sym 系列（blender +Y = glTF −Z）用无镜像的 `x` 轴投影，而正确推导（相机在 facing 对侧朝内看、视向量 v、屏幕右 r=v×u）是 **r=(−1,0,0) → x 轴需镜像**。即存量 5 件里 4 件 +Y（丛雨/芳乃/芦花/茉子）的圆点此前一直左右颠倒，只是无非对称岛比对所以没暴露。新投影表 `{(0,1):(0,-1), (0,-1):(0,1), (1,0):(2,-1), (-1,0):(2,1)}` 已纠，`tests/test_uv_hot_view.py` 四向用例 + 符号断言钉死。

> 数学口径（glTF Y-up，blender/glTF 绕 X 互换 y-z、x 同向）：blender +Y(=glTF −Z) v=(0,0,1) r=v×u=(−1,0,0) → 投影 x、mirror=−1；blender −Y(=glTF +Z) r=(+1,0,0) → x、mirror=+1；blender ±X → 投影 z、mirror=∓1。

# 边界与后续

- uvmap PNG 是账仓明确排除的"料"（`reports/.gitignore:16`），不进 git；可重跑脚本 `tools/uv/uvmap_backfill.py` 已入库，换机器跑一次即恢复。facing sidecar 同理是料（`reports/shots_*/`），可由 `shot/shot_turnaround.py`/`hot_sidecar_backfill.py` 重跑恢复。
- 低置信 facing（LOW/MEDIUM）本身不可当尺子；热区投影的 `scale_note` 现披露逐件正面轴与投影轴/镜像，仍只作「糊岛在身体哪里」的目视定位，不作像素尺。
- 后续任务：① ~~`_uv_hot_view` 支持按 facing 选投影平面 + 镜像纠正~~（12-04 收口，§二/§三）；② 补图脚本纳入 `flowcheck`/`doctor` 覆盖率检查，防止新三问件再缺图；③ `obj_facing` 对白模的系统性误判（§三 坑 2）值得单独审——矢状面 IoU 判据对无骨架/简单件不可靠，可能影响所有依赖自动 facing 的下游（三视图/overlay）。
