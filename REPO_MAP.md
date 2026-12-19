# REPO_MAP · 六仓仓库地图与工程文件落点（2026-12-04）

> 一句话：六仓是现行结构（取代旧的「三仓分治」；另有一个**不冲突**的说法「工具+账两仓」=`_rigcheck` + `reports`，说的是工具与数据分离，不是仓库总数），**工程源文件是 `.blend`、glb 是派生产物**——云端 AI 生成或改完模型前，先在本页对号入座选仓选目录，别把模型提交到主仓（必被忽略）。
> 服役：现役（任何写模型字节的 AI / 子代理开工第一读）
> 来源：用户拍板（「按六仓库来」「收敛到一个文档专门讲预期的仓库规划」）+ 六仓 `.gitignore` 逐落点 `git check-ignore` 实测 + `docs/740` 成品区定稿 + `docs/742` 跨仓职责
> 状态：12-04 建

## 一、先回答那个致命问题：改 blend 还是 glb

**改 `.blend`，永远别直接改 `.glb`。**

- `.blend` = 工程源（骨架、权重、修改器栈），在成品区仓 `rigcheck-dist/`，clone 即得。
- `.glb` = 派生产物（导出后的渲染/引擎件），**不进任何仓**；要新 glb 就从 blend 重建（`deliver` 链），或按需挂 Release。
- 生成源（Tripo/WorkBuddy 出的未绑 obj/glb）在资源区仓，是**不可变输入**，不在它上面改权重。

同时存在 blend 和 glb 又各改一遍 = 双源分歧，下次从 blend 重建会把 glb 上的改动全部抹掉。12-04 定调见 `docs/740` §一.5。

## 二、六仓落点表（云端 AI 对号入座）

| 你要提交的东西 | 去哪个仓 | 具体目录 | 实测 gitignore |
|---|---|---|---|
| 生成源 obj/glb（未绑、来自 Tripo/混元/WorkBuddy） | `rigcheck-assets/` 资源区 | `<资产>/生成源（<来源>）/…`，目录形状看 `genintake` 的 `dst`，**别猜版本子目录** | 放行 |
| 参考图 / 立绘 / 三视图 | `rigcheck-assets/` 资源区 | `<资产>/参考图/…` | 放行 |
| 绑定工程 `.blend`（骨架/权重/修改器） | `rigcheck-dist/` 成品区 | `<资产>/<服装>/绑定工作区（<生成线>）/` | 放行 |
| 权威台账 `asset.json` / S4–S6 日记 | `rigcheck-dist/` 成品区 | `<资产>/` | 放行 |
| G0–G4 日记 | `rigcheck-assets/` 资源区 | `<资产>/说明.md` | 放行 |
| 方法文档 / 报告 / 决策 | 主仓（本仓） | `docs/*.md` 或根 `*.md` | 放行 |
| 脚本 / 闸门 / `run.py` | `_rigcheck/` 工具仓 | 仓根 `*.py` | 放行；`reports/` 另属账仓 |
| 读数 / 台账 JSON | `_rigcheck/reports/` 账仓 | 按工具产物路径 | 放行（位图/料按 `docs/219` 例外） |
| 绑定试验脚本 / 石山 | `rigcheck-binding/` 石山 | `**/绑定过程石山/**/*.py` 或 `*.md` | 放行；大字节排除 |
| **`.glb` / `.obj` / `.fbx` / `.zip` 派生产物** | **不入库** | 从 blend 重建或挂 Release | 成品区忽略 |
| **任何模型字节放主仓根目录** | **禁止** | 主仓白名单只收 `*.md`/`asset.json`/`素材.json` | **必被忽略** ← 云端 AI 提交消失的头号原因 |
| **`<资产>/绑定成品/` 放资源区** | **禁止** | 成品归成品区 | 资源区 `**/绑定成品/` 忽略 |
| **绑定工程 `.blend` / 带骨骼 `.glb` 放资源区** | **禁止**（§二十.222） | 归成品区 `绑定工作区（<生成线>）/` | 资源区 `.gitignore` 忽略 `*.blend`；pre-commit 跑 `assets_purity_gate` 按**内容**判 skins |

逐落点实测（`git check-ignore`）：主仓 `新模型.blend`/`新模型.glb`/`docs/新模型.glb` 全部忽略；资源区 `<资产>/生成源/x.obj` 放行、`<资产>/绑定成品/x.blend` 忽略；成品区 `x.blend` 放行、`x.glb` 忽略。

### 资源区提交粒度（2026-12-19 口径）

资源仓按「资产 × 服装 × 阶段事件」聚合提交，**一轮实验周期收一条**，别每个重试变体单独提交（`说明.md` 里逐变体记结论即可）。阶段事件指：G0 参考图入库、G1 首批白模入库、G1 出口体检、局部重试一轮、结构签收/选版——同轮实验加体检结论合成一条，跨阶段不混。仓已 1.6GB+ 且二进制历史不可回收，粒度是唯一的量级刹车。

### 表外例外（2026-12-19 收口）

- **主仓 `bind-studio/` 绑定工作室**：只跟踪 `README.md` 与 `SOURCES.json`（`studio_ledger.py` 生成，已进 `.gitignore` 白名单）；工作 `.blend` 是 WIP，不进任何仓。唯一 T-pose 种子参考件已迁至 `rigcheck-dist/_seed/congyu_tpose_p2_bind.blend`，避免落在主仓忽略区丢失；旧 `bind-studio/_seed/` 不再保留副本。
- **成品区 `rigcheck-dist/fetch.py`、`pack_stage.py`**：发布通道脚本，故意留在 dist 仓根（README 直接 `python3 fetch.py` / `pack_stage.py`，`layout_scan.py` 也用 `pack_stage.py` 识别 dist 根）；不迁工具仓。
- **账仓 `_rigcheck/reports` 的分析脚本**：`analysis/`、`uf_scan_*` 等随读数保留的复现脚本（22 个 `.py`）作为「读数出处」例外，不算通用工具代码；通用工具一律进 `_rigcheck`。

## 三、云端 AI 提交前自检（三问）

1. **我手里的是什么？** 未绑生成源 → 资源区；绑定工程 → 成品区 blend；派生产物 glb → 不提交。
2. **我在哪个仓的工作目录？** 主仓只收 md，放模型进去等于没提交；先 `git rev-parse --show-toplevel` 认仓。
3. **这个仓的 `.gitignore` 收不收？** `git check-ignore -v <路径>` 一验便知——有输出就是被吃，`git add` 再多次也进不去。

## 四、云端第一跳：六仓 bootstrap（`--recursive` 无效）

**六仓是六个独立 git，主仓没有 `.gitmodules`、没有 submodule。** `git clone --recursive` 只会拉到主仓，一个附属仓都不会来——这就是"云端拉了 6 次拿不到工程文件"的结构性原因。必须逐仓 clone：

```bash
git clone https://github.com/eghrhegpe/AI-3d-model-library.git
cd AI-3d-model-library
git clone https://github.com/eghrhegpe/rigcheck-tools.git _rigcheck
git clone https://github.com/eghrhegpe/rigcheck-data.git  _rigcheck/reports
# 平级布局 A（公开读者推荐）：业务仓放主仓外
git clone https://github.com/eghrhegpe/rigcheck-assets.git ../rigcheck-assets
git clone https://github.com/eghrhegpe/rigcheck-dist.git   ../rigcheck-dist
git clone https://github.com/eghrhegpe/rigcheck-binding.git ../rigcheck-binding
```

嵌套布局 B（本机开发现用）：把上面后三条的 `../` 去掉、clone 进主仓目录即可；工具仓与账仓位置不变。**同一批仓别一半平级一半嵌套**——工具按仓根探测，混放会漂。

到达自检：`ls rigcheck-dist/*/asset.json` 见台账、`find rigcheck-dist -name '*.blend' | head` 见工程源（17 件 62 MB），两者都在才算拿到完整工程。只读台账不读 blend 就是双源分歧的起点。

完整 clone 说明与各仓职责见 [README「项目组成与本地还原」](README.md#项目组成与本地还原)。

## 五、云端第二跳：拿到 blend 后重建 glb 跑探针

clone 完手里只有 `.blend`，但 `gate` / `glb_probe` / `shots` / `overlay` 全吃 glb。**别去 Release 找、也别重跑 `deliver`**（全链重跑会洗掉 `known_limits`，AGENTS 出库坑清单明写）。用轻导出就地重建：

```bash
python _rigcheck/run.py glb_export "rigcheck-dist/<资产>/<服装>/绑定工作区（<生成线>）/<工程>.blend" \
  --out /tmp/<资产>.glb
```

- `--out` 省略则落在 blend 同目录同名 `.glb`（成品区 ignore，不会误入库）；已有同名件要重建加 `--force`。
- 只导 glb：按 DEF- 骨最多挑骨架、顶点最多挑蒙皮网格，导出参数复用 `riglib.export_glb`；**不写 `asset.json`、不碰 `known_limits`、不跑闸门**。
- 导完即可跑 `run.py gate <glb>` / `shots --glb` / `glb_probe`；要数值验收时按 AGENTS「只认 GLB」口径。
- **需要 Blender**：云端主机先装（`apt install blender` 或 `winget install BlenderFoundation.Blender`），`blender_path.py` 认 `/usr/bin/blender` 和 `RIGCHECK_BLENDER`。没装就全盲——这不是设计缺陷，是环境初始化。
- 换机后能秒跑的只有纯 Python 命令（`status` / `brief` / `gate` / `genintake`）；其余命令离不开 Blender + 本机 glb。

## 六、历史表述退役声明

- **六仓是现行结构**（`docs/740` 成品区定稿 + `docs/742` 职责表），取代此前的三仓分治。**「两仓」不是仓库总数**——它指「工具+账」（`_rigcheck` 代码 / `reports` 数据）这一对，六仓里照样成立。
- 历史文档（`docs/220`、`docs/725`、`docs/739`、`docs/critiques/README`、`ADR-005` 等）里的"三仓分治""Release 挂回"是当时的真实结构，**作为证据保留、不重写**；读它们时按本页口径换算，别当现行规则执行。
- 口径冲突以本页 + `docs/740`（较新）为准；`README.md` 六仓表是仓库清单的权威源。
