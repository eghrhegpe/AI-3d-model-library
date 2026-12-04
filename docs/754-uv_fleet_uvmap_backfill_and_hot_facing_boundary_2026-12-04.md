# 754 · UV 判读页分色图批量补齐 + 热区 facing 口径边界（12-04）

> 一句话：把 docs/749 遗留的 9 条缺图三问件补齐岛分色图（带图率 8/17→15/17），并实测确认热区底图不能盲目补——facing 非 ±Z 的件投影会横轴错位
> 服役：现役
> 来源：本机实跑（9 件补图 + API/three/CDP 验证 + 5 件 facing 判定）
> 状态：2026-12-04

# 背景

docs/749 全模型扫描留下两类缺口：17 条能出几何的三问件里，9 条当年只写了 JSON 没出 uvmap（3D 呈白剪影），12 条缺热区正视图底图。本轮处理前一类，并摸清后一类的边界。

# 一、分色图批量补齐（已修）

## 工具

`_rigcheck/uvmap_backfill.py`——可重跑，默认 dry-run：

```bash
python _rigcheck/uvmap_backfill.py                          # 列待补件
python _rigcheck/uvmap_backfill.py --apply                  # 生成 1024 PNG
python _rigcheck/uvmap_backfill.py --apply --asset 千恋万花-朝武芳乃
```

判据（与判读页同口径）：三问产物字段（同 `uvReadKind`）→ 同源 GLB 几何可读（`_uv_mesh`）→ **有贴图可算密度**（`textures>0`）→ 缺同 stem uvmap。生成走 `glb_uv_peek.main`，按后端 `_uv_map_fallback` 的 JSON stem 命名落 `reports/uv/<资产>/`，不写读数 JSON、不覆盖已有图。

两条防呆：
- `textures=0` 的无贴图白模按设计不出分色图（`glb_uv_peek` 无 `isl_rows` 静默跳绘），不算缺口——否则脚本把"成功但没出图"误报成已补。
- `--apply` 生成后查 PNG 存在且非空才算成功，堵住上面那类静默假成功。

## 结果

| 资产 | 补图件 |
|---|---|
| 千恋万花-常陆茉子 | `uv_peek_delivered_20261202`（matsuri 同源，按各自 JSON 名出图） |
| 千恋万花-朝武芳乃 | `fangnai_sifu_v4`（私服 S3.5b 智能 UV） |
| 千恋万花-鞍马小春 | `koharu_sym_animated`、`鞍马小春-带贴图` |
| 战舰少女-独角兽 | `unicorn_girl` |
| 永不枯萎的世界与终焉之花-莲 | `莲-水手服三角面_带动作`、`莲-水手服三角面_贴图` |
| 碧蓝航线-独角兽 | `独角兽_幸福乐章` |
| 闪耀星骑士-百可花 | `百可花-v2-拆件-贴图-动作` |

带图率：几何 OK 的 17 条里从 8 条升至 15 条（88%）；余 2 条（芳乃私服 v4-uv、小春 sym）是 `textures=0` 白模，白剪影属预期。脚本幂等：补完再跑输出"无待补件"。

## 验证

- API：`/api/uv` 四个资产的新读数均带 `uvmap`；缺图的两条正是白模，符合预期。
- three：`/api/uvmesh` 抽 3 件（芳乃 4k 33,263 顶点、独角兽 120,000、百可花 65,675）全部出几何。
- 实机 CDP 1024×768：补图件切到判读行后 uvmap `<img>` 从 null 变 1024×1024 已加载；截图确认 3D 彩色模型 + 岛号圆点正常渲染。截图属料不入库（docs/219），现落点 `_rigcheck/reports/legacy/outfit_scope/uv_fill_verify.png`（12-04 根级散件冻结时移入 legacy）。

# 二、热区底图不能盲目补（边界，未改代码）

12 条缺热区视图的件里 10 条有 `worst_islands_world` 数据，表面看"补张 front.png 就能出圆点"。实测**不行**：

| 件 | facing 判定 | `_uv_hot_view` 投影口径 |
|---|---|---|
| 丛雨 / 茉子 / 芦花 sym | -Z | 一致（相机沿 Z 看，屏幕 x = 世界 x） |
| 芳乃 sym | +Z | 一致但左右镜像风险 |
| `unicorn_girl` | **+X**（MEDIUM） | **不一致**——底图正面朝 X，投影仍用 x/y 平面，圆点横轴错位 |

`shot_turnaround.py` 按 `obj_facing` 自动选 front 轴（独角兽判 +X，`FRONT_DIR (1,0,0)`），而 `_uv_hot_view` 硬编码用 glTF x/y 平面投影（假定正面朝 ±Z）。给 +X 件补底图会得到"底图是对的、圆点是错的"——比当前"退化为 2D 身高带"更误导。试点渲染的 `shots_unicorn_girl` 已删除，确认 `_uv_hot_view` 返回 None、退回原身高带。

结论：**热区底图不进本轮补图范围**。要补必须先让 `_uv_hot_view` 按逐件 facing 选投影平面（±Z 用 x/y，±X 用 z/y 并处理镜像），这是独立课题，另立任务。现有 5 条热区（±Z 件）保持不动。

# 边界与后续

- uvmap PNG 是账仓明确排除的"料"（`reports/.gitignore:16`），不进 git；可重跑脚本 `uvmap_backfill.py` 已入库，换机器跑一次即恢复。
- 低置信 facing（LOW/MEDIUM）本身不可当尺子；热区投影的 `scale_note` 已披露"未逐件 facing，仅目视定位"，本轮结论与之一致。
- 后续任务：① `_uv_hot_view` 支持按 facing 选投影平面 + 镜像纠正；② 补图脚本纳入 `flowcheck`/`doctor` 覆盖率检查，防止新三问件再缺图。
