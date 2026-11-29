# AI 3D 角色资产库（anime 3D asset pipeline）

用 AI（Tripo / 混元 / WorkBuddy）生成二次元角色网格，在本机 Blender 5.2 里重绑骨、过四条形变闸门、
重定向动画、出库成 GLB + `asset.json` 的一整套**资产 + 工具链**。

## ⚠️ 本仓库拆成两个 Git 仓库

模型二进制太大（12 GB `.blend/.glb` 不进任何 git，走备份盘 + sha256 校验），
文档与工具链分仓管理，两边互相引用：

| 仓库 | 装什么 | 地址 |
|---|---|---|
| **本仓库**（`AI-3d-model-library`） | 经验文档 `docs/`、入口宪法 `AGENTS.md`、每资产 `asset.json` + `说明.md` | https://github.com/eghrhegpe/AI-3d-model-library |
| **工具链仓库**（`rigcheck-tools`） | `_rigcheck/` 全部脚本（探针 / 闸门 / `run.py` 编排）+ `reports/` 读数（`*.json` / `*.png`） | https://github.com/eghrhegpe/rigcheck-tools |

> 本地开发时把 `rigcheck-tools` clone 到本仓库根目录下的 `_rigcheck/`，两条命令即还原工作区：
> ```bash
> git clone https://github.com/eghrhegpe/AI-3d-model-library.git
> cd AI-3d-model-library && git clone https://github.com/eghrhegpe/rigcheck-tools.git _rigcheck
> ```
> 根 `.gitignore` 已把 `_rigcheck/` 排除出本仓库，所以它作为嵌套仓库不会被误提交。

## 从哪开始读

1. **[AGENTS.md](AGENTS.md)** — 入口宪法：死路表、四条闸门、入场预算、目录约定。**先读这个，别先读代码。**
2. **[docs/README.md](docs/README.md)** — 项目知识库索引（所有经验 / 试验决策 / 逐资产验收报告）。
3. 工具怎么用 → 工具链仓库的 [`_rigcheck/README.md`](https://github.com/eghrhegpe/rigcheck-tools) 与 [`docs/001-RIGCHECK.md`](docs/001-RIGCHECK.md)。

## 四条闸门（唯一验收口径）

| 检查 | 不通过的含义 |
|---|---|
| 结构 | `RIG_NO_SKIN` = 有权重无骨架，引擎里是静态模型 |
| 绑定 | `weighted` < 顶点数 = 权重是空的 |
| 形变 | 单骨 ±45° 超线姿态数 > 0，必须写进 `asset.json` 的 `known_limits` |
| 动作 | 自带动作本身超线 = 权重或关键帧有错 |

主指标是**边长绝对增量 (mm)**，gate = 身高 × 0.9%。数值只认 `blender -b` 无头探针，交付只认 GLB 侧读数。

## 资产现状

> 下表由 `python _rigcheck/run.py table --write` 从 `status.json` 生成并内嵌
> （`assets-status` 块）。**不要手改这个块**——改了会被 `run.py doctor` 拦下。
> 状态为**快照**，与 `status.json` 冲突时以重跑为准。

<!-- auto:assets-status -->
| 资产 | 状态 | 三角面 | 骨数 | 交付 GLB 指针 |
|---|---|---|---|---|
| 千恋万花-丛雨 | PASS_WITH_LIMITS | 49,777 | 73 | `congyu_sym_animated.glb` |
| 千恋万花-常陆茉子 | PASS_WITH_LIMITS | 49,890 | 73 | `matsuri_tripo_animated.glb` |
| 千恋万花-朝武芳乃 | PASS_WITH_LIMITS | 48,512 | 73 | `fangnai_sym_animated.glb` |
| 千恋万花-蕾娜 | 未出库 | 59,854 | — | — |
| 千恋万花-鞍马小春 | PASS_WITH_LIMITS | 59,968 | 73 | `koharu_sym_animated.glb` |
| 千恋万花-马庭芦花 | PASS_WITH_LIMITS | 52,158 | 73 | `luhua_sym_animated.glb` |
| 战舰少女-独角兽 | PASS_WITH_LIMITS | 45,824 | 73 | `unicorn_tripo_animated.glb` |
| 樱花云-所长 | 未出库 | 59,938 | — | — |
| 永不枯萎的世界与终焉之花-莲 | PASS_WITH_LIMITS | 48,248 | 73 | `lian_tri_animated.glb` |
| 碧蓝航线-独角兽 | PASS_WITH_LIMITS | 51,239 | 73 | `unicorn_animated.glb` |
| 闪耀星骑士-百可花 | 未出库 | 59,996 | — | — |
| 闪耀星骑士-静羽-心愿 | 未出库 | 59,832 | — | — |
<!-- /auto -->

`PASS_WITH_LIMITS` = 过闸门但存在写进 `asset.json.known_limits` 的已知形变限制（多为躯干骨 ±45° 的几何必然）。
「未出库」= 有生成件但尚未过闸门 / 未生成 `asset.json`。

## 目录约定

```
AI-3d-model-library/          ← 本仓库（文档 + 每资产 asset.json + 说明.md）
├─ AGENTS.md                  ← 入口宪法
├─ README.md                  ← 本文件
├─ docs/                      ← 项目知识库（索引 docs/README.md）
├─ <资产名>/                  ← 每资产：asset.json + 说明.md + 模型输出/ + obj原始模型/ + .work/
└─ _rigcheck/                 ← 嵌套仓库（clone 自 rigcheck-tools）：脚本 + reports/ 读数

rigcheck-tools/               ← 工具链仓库（独立）
├─ run.py                     ← 出库 / 闸门 / 预算 / brief / shots / overlay / docslint 编排入口
├─ *.py                       ← 探针与工具（见 docs/016-tool_index）
└─ reports/                   ← *.json 读数 + *.png 渲染（不进主仓库）
```

`_rigcheck/` 下共 <!--auto:tool-count-short-->101<!--/auto--> 个探针与工具（清单见 `docs/016-tool_index`）。

## 一条命令出库

```bash
python _rigcheck/run.py deliver --asset ch_x --blend x.blend --glb x.glb --out 资产目录/asset.json --poses
```

`--poses` **必带**（否则形变步只跑 `.blend` 侧、Rigify 约束挡住时空跑判过，正是「`.blend` ≠ GLB」要防的事）。
不合格但不知原因：`run.py audit` / `run.py where`；全树状态刷新：`run.py status`；提交前体检：`run.py doctor`。
