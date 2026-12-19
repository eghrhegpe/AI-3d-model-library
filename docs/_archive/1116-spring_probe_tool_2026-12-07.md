# 1116 · SpringBone 探针转正：`run.py spring` 与默认 SKIP 的离线回归（2026-12-07）

> 一句话：把 T5 的 node 侧验证收编成 `run.py spring`——纯 Python 解析（humanoid/链/参数/collider）+ `--run` 才调 node 无头测垂落/超调/收敛，配 2,716 B 仓内 fixture 与默认 SKIP 的离线回归；实测读数与 `docs/1114` 基线逐位吻合。
> 服役：证据
> 来源：承接 `docs/1114` T5 收口；本机实跑（2026-12-07）
> 状态：2026-12-07 落地；工具与 fixture 已在工具仓提交 `f14897d`，`docs/016` 已登记

## 一、工具形态

| 文件（`_rigcheck/`） | 职责 |
|---|---|
| `spring/spring_probe.py` | 工具体：纯 Python 解析层 + node 运行时层；公开 `read_glb_doc / parse_vrm / resolve_node_modules / run_runtime / build_report / main`；退出码 0 正常 / 1 node 失败 / 2 用法或依赖错误 |
| `spring_node/measure.mjs` | 无头测量：three + @pixiv/three-vrm，不建 renderer、不引 GPU；argv `--glb --modules --tip --drive-bone --static-frames --step-frames --step-deg --dt`，stdout 单 JSON，日志走 stderr |
| `fixtures/spring/min_hair_4j.vrm.glb` | 入库 fixture，2,716 B，与 `docs/1114` 手写件字节一致 |
| `fixtures/spring/baseline.json` | 基线读数 + 配置 + 容差段与依据 + 版本 + 来源（`docs/1114`、`.work/t5_springbone_node_2026-12-07/summary.json`） |（读数已转述；`.work` 是临时区，按 docs/219 料不进库）
| `tests/test_spring_probe.py` | stdlib unittest：4 条解析断言常开；5 条运行时断言由 `RIGCHECK_SPRING=1` 门控 |

`rigcheck_tools.py` 新增一条（`entry=spring`），`run.py` 新增 `cmd_spring` 与 `spring` 子命令；`docs/016` 由 `table --write` 生成两行（探针 + 测试），**不手改**。

## 二、用法

```bash
cd /home/user/dev/AI-3d-model-library
# 只解析（不开 node）
python _rigcheck/run.py spring _rigcheck/fixtures/spring/min_hair_4j.vrm.glb
# 解析 + 运行时（默认 180 帧 = 静止 60 + 阶跃 120，dt=1/60，阶跃 20°）
python _rigcheck/run.py spring _rigcheck/fixtures/spring/min_hair_4j.vrm.glb \
  --run --tip hair_3 --drive-bone hips --out /tmp/spring.json
```

- 依赖解析顺序：`--node-modules` → `RIGCHECK_SPRING_NODE_MODULES` → 默认 `<repo>/.work/spring_node_deps/node_modules`；缺失时抛 `SpringProbeError` 并打印安装命令，不静默失败。
- 依赖安装（node_modules 不入库）：
  `mkdir -p .work/spring_node_deps && npm --prefix .work/spring_node_deps install three@0.187.0 @pixiv/three-vrm@3.6.1`

## 三、登记与回归自检

| 命令 | 结果 |
|---|---|
| `python _rigcheck/run.py spring --help` | RC=0，参数与安装 epilog 齐全 |
| `python _rigcheck/run.py toollint .` | RC=0，`toollint：OK`（index-coverage 422/422、stdio-guard 0 缺） |
| `python -m unittest test_spring_probe`（cwd=`_rigcheck`） | RC=0，`Ran 9 tests … OK (skipped=5)`——未依赖 node |
| `RIGCHECK_SPRING=1 python -m unittest test_spring_probe` | RC=0，9/9 OK（解析一致 + 垂落/位移/超调/帧数容差） |
| `docs/016` 校验 | 工具索引块自身一致；外层 `table --check` 仍报 3 条**基线既有** README 漂移（并行任务未收录，不是本次引入） |

端到端实测（180 帧 / dt=1/60 / 阶跃 20° / drive=hips / tip=hair_3）：垂落 **158.26 mm**（Y **118.22**）、阶跃最大位移 **115.53 mm @f69**、超 rigid **11.34 mm**、稳定 f70 / 收敛 f72——与 `docs/1114` 基线逐位吻合。

## 四、容差口径（写入 `baseline.json`，测试常量同源）

| 指标 | 容差 | 依据 |
|---|---|---|
| 垂落 3D / Y 向 | 相对 ±20% + 绝对地板 15 mm（取 `max(15, 基线×20%)`） | 求解确定，但跨 node/平台/three-vrm 小版本有浮点漂移；小值用绝对地板兜底 |
| 阶跃最大位移 | 相对 ±20% + 绝对地板 15 mm | 同上 |
| 超 rigid | ±5 mm 绝对带 | 基线仅 11.34 mm，相对带过窄 |
| 峰值帧 / 收敛帧 | ±10 帧 / ±15 帧 | 离散步长与阻尼敏感，不做硬相等 |

## 五、为什么默认 SKIP

运行时断言需要 node + three + three-vrm，新克隆机器上没有 `node_modules`；无条件跑会让「没装依赖」被误报成回归。门控规则：不置 `RIGCHECK_SPRING=1` 时只验纯 Python 解析（joint 名/链节数），置了才拉起 node；依赖缺失时 `skipTest` 并附安装命令，而不是 FAIL。

## 六、局限

1. fixture 只有单链 4 节、collider=0——**未覆盖多链与 collider**（那两类读数在 `docs/1117` 的 `.work` 试验里，未进回归网）。
2. 读数基于骨节点世界坐标，不含顶点级形变；引擎内不采蒙皮顶点。
3. `node_modules` 不入库，默认路径靠 `.work/` 实体或符号链接；换机器要先跑安装命令。
4. `table --check` 的 README 漂移属并行任务账（`docs/1109` 等），本次未回填以免把他人的索引行带进提交。

## 七、下一步

- 把 `docs/1117` 的多链 + collider 样本做成第二个 fixture，覆盖 collider 解析与 inside 读数。
- 若要进 CI：在 CI 里缓存 `node_modules` 后置 `RIGCHECK_SPRING=1`，否则保持默认 SKIP。
