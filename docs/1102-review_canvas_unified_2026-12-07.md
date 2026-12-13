# 1102 · 截图画布统一：单帧 1024²、三联 3×1024、拼表 2×2 分页（2026-12-07）

> 一句话：先把混排尺寸统一到长边 1024；第二轮再收成**单帧 1024×1024**（`views`/`eyediag`/`overlay` 也进方画布），拼表按 2×2 分页（每页约 2084×2238），并把 `views` 的自动拼表修好。
> 服役：现役
> 来源：2026-12-07 用户「截图尺寸统一吗，怎么有时候大有时候小的，很影响模型的视图能力」
> 状态：2026-12-07 落地；`views`/`limbprobe`/`viewcompare`/`overlay`/`eyediag` 默认值已改，实测尺寸见下表

## 一、统一前后的实测尺寸（同一批资产）

| 工具 | 改前 | 改后 | 说明 |
|---|---|---|---|
| `shots` 单视 | 1024×1024 | 1024×1024（不变） | 三视拼图 3072×1024 |
| `views` 单格 | 380×540 | **1024×1024** | 方画布，内容居中 |
| `views` 拼表 | **没有产出**（见 §二） | **2084×2238 / 每页 2×2 格** | 8 状态 × 2 视角 → 4 页，每页同尺寸 |
| `limbprobe` 单格 | 700×700 | **1024×1024** | 三联面板 **3072×1024**（在 1024 边界压 2px 暗线，不插 gap） |
| `viewcompare` 单格 | 800×800 | **1024×1024** | 两行两列拼图 2048×2048 |
| `overlay` | 910×1450 | **1024×1024** | 按高 1024 缩后居中放进方画布，不压扁 |
| `eyediag` | 900×700 | **1024×1024** | 方画布 |

统一的是**单帧 1024²**：所有单帧工具都出 1024×1024；`overlay` 这类双列对照按高 1024 缩后**居中补底**，不拉横。三联按格数×1024（`shots` 与 `limbprobe` 都是 3072×1024）；拼表 2×2 一页，超出分页，每页同尺寸。

## 二、顺带修掉：`views` 的自动拼表一直是坏的

`run.py views` 跑完目录里只有 `tiles/` 和 `index.json`，没有 `_sheet.png`；但 stdout 也不报错。
直跑 `bind/bind_views.py` 才看到 `WARN contact_sheet 失败 rc=1`——拼表子进程落到 Blender 自带解释器，缺 PIL。
runner 的 keep 过滤把这条 WARN 吞了，所以看起来「没做」。

改法：

- `bind_views._sheet_python()` 逐个试 `RIGCHECK_PY` / 自身 python / `python3.12` / `python3`，用 `-c "import PIL"` 验证后才用；
- `contact_sheet.py` 增加 `--max-rows`（默认 4）分页，多页写 `<stem>_p1.png`、`_p2.png`，每页尺寸一致；
- 修掉 `quiet` 模式下 `files` 未定义的隐患；
- 顺带修 `shotlib.stamp`：`source.path` 原来存仓库绝对路径，`toollint/readout-abs-path` 当场拦下；改成 `_rel_paths()` 后换机可读。

## 三、怎么验证

```bash
python3 _rigcheck/run.py views --blend <blend> --outdir /tmp/v --preset arms --heat
python3 - <<'EOF'
from PIL import Image; import glob
for p in glob.glob("/tmp/v/**/*.png", recursive=True): print(p, Image.open(p).size)
EOF
```

期望：单格 1024×1024；拼表每页 2×2 格、约 2084×2238，页与页同尺寸；`overlay` 1024²（居中补底）；`viewcompare` 单格 1024²、两行两列拼图 2048²。

## 四、边界

- 拼表按 2×2 分页（每页约 2084×2238），页数随状态数变；单帧才是固定单位，拼表只作总览。
- 改的是默认值，已有报告目录里的旧图不会重渲；跑 `--no-cache` 才会按新尺寸重出。
- `shots` 的 `--size`、`viewcompare --size`、`views --res` 仍可显式覆盖；覆盖后不保证与联审口径一致。
