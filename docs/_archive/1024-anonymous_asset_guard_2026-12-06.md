# 匿名资产条目：根下散件冒充资产（2026-12-06）

> 一句话：主仓根冒出一个未跟踪的 `work/`（三只临时 `.blend`），`_is_asset_dir` 见顶层有模型文件就判成资产，于是账里多了一条 `{dir:'work', asset_id:'-', status:null}`——它同时弄红 schema 快照两条，并把短名 `work` 塞进规则 25 名字表，让 `.work` 这类路径字面量一行未改就假红。
> 服役：证据
> 来源：本机实测（`run.py status .` 复现 + `test_snapshot_has_no_anonymous_asset` 守卫 + 回归 239 条）
> 状态：已落地

## 一、事故怎么发生的

1. 并行会话在仓根跑了 Blender，产物落在 `work/`（`koharu_split_drive.blend`、`koharu_split_ikfk.blend`、`.blend1`），没加进 `.gitignore`，也没挪进 `.work/`。
2. `status_scan._is_asset_dir()` 的兜底判据是「顶层有 `.obj/.blend/.glb` 文件 → 是资产目录」（为「只有一坨 glb 的平铺资产」准备的）。
3. 于是 `work/` 进了 `assets[]`：没有 `asset.json` → `asset_id` 退回 `'-'`、`status` 为 `null`。
4. 连锁两处红：
   - **schema 快照**：`TestStatusSchema` 两条（drift / fully-conforms）都报「assets[0].status 期望 str 实得 null」。
   - **规则 25**：名字表从 `status.json` 派生，`dir` 末段 `work` 成了「资产短名」；`joints/joints_symcheck.py` 的 `*/.work/*/joints.json`、`tripo/tripo_anim_apply.py` 的 `.work` 路径字面量**一行没改**被判成硬编码资产名。

## 二、处置

- 散件挪到 `.work/koharu_split_scratch/`（`.gitignore` 已覆盖 `.work/`），删掉仓根 `work/`。
- `run.py status .` 重跑 → `assets[]` 回到 12 件，`work` 条目消失；账仓 `status.json` 单独提交（`489241d`）。
- 新增守卫 `TestStatusSchema.test_snapshot_has_no_anonymous_asset`：`assets[]` 里 `asset_id` 为空或 `'-'` 就红——**身份字段是 `asset_id`，不是 `asset`**（第一版写错过，测试当场抓出所有条目都有 `asset_id`）。

## 三、为什么值得单独一篇

这条事故把 `docs/773` 的前两个不变量一次踩穿：

- 「改名可跑」：数据侧多了一个名字，脚本侧零改动却红——名字表该只收**有身份的资产**，不该收任何长得像目录的东西。
- 「新资产零改动可入」的反面：**非资产**也该零成本不进账。现在的兜底判据没有区分「平铺资产」与「临时目录」。

## 四、余量与建议（未做）

- `status_scan` 可以把「像资产但无账本、无 `asset_id`」的目录单列成 `others`（黄条 + 名字），而不是塞进 `assets[]`。这样即使有人再往根下丢 `.blend`，账也不会被污染，守卫从「测试事后抓」变成「扫描当场分流」。本轮没动 `status_scan` 的主循环（并行会话正在该文件上工作），只落了测试。
- 仓根应有一条通用规则：**临时产物一律进 `.work/`**，`.gitignore` 已有 `.work/`，缺的是「别在根上新建目录」的提醒——适合写进 AGENTS 的入口层三行，不在本轮范围。
