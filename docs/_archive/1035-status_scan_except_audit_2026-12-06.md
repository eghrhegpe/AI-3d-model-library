# status_scan 的 14 处兜底：逐个判「降级会不会改判词」（2026-12-06）

> 一句话：把 `infrastructure/registry/status_scan.py` 里 14 处 `except Exception` 逐个分诊成三类——**会翻判词（修）**、**方向安全（不动）**、**只是隐藏读数（补旗标）**；本轮修掉最会骗人的一处：坏接缝读数被当成「没有接缝读数」。
> 服役：证据
> 来源：本机实测（`TestSeamReadingBad` 2 条 + 全量回归）
> 状态：已落地

## 一、分诊表

| 位置 | 兜底动作 | 分诊 | 处置 |
|---|---|---|---|
| L1699 接缝读数解析失败 | `continue` | **隐藏读数**：首屏「形变超线」显示 `—`，读者理解成「没超线」 | **本轮修**：报黄 `SEAM_JSON_BAD`（带文件名与原因） |
| L1665 扫 `reports/*_seam*.json` 整体失败 | `seam_files = []` | 同上，且更彻底（整片读数消失） | **本轮修**：并入同一黄旗（来源标 `<reports 根>`） |
| L364 `_read_json`（素材/统计）解析失败 → `None` | 调用方判「缺件」 | 方向安全：缺件会走各自的黄旗（如 `MATERIAL_JSON_BAD`） | 不动 |
| L825 `asset.json` 解析失败 | 黄旗 `ASSET_JSON_BAD` | 可见 | 不动 |
| L1242 服装层 `asset_*.json` 解析失败 | 黄旗 + `continue` | 可见 | 不动 |
| L1431 `说明.md` 读失败 → `text=""` | 走 `POINTER_MISSING` 黄旗 | 可见（原因略偏，但不会判绿） | 不动 |
| L1468 `说明.md` 读失败（生成侧阶段） | `stage_gen` 留空 | 方向安全：留空不构成 PASS | 不动 |
| L1925 `_split_summary` 解析失败 → `None` | `_verdict` 落 `SPLIT_UNKNOWN` | 方向安全（**任何分支不返回裸 PASS**），但措辞把「读坏了」说成「没测」 | 记债，见 §四 |
| L2011 `_load_archived` 账本解析失败 → `continue` | 搬迁账缺一条 | 方向安全（更容易判红，不会免检） | 不动 |
| L2110 `scan_md_pointers` 单个 md 读失败 → `continue` | 该 md 的悬空引用不报 | **fail-open**：少报 | 记债，见 §四 |
| L421 parts `*_meta.json` 解析失败 | 封面留空 | 纯展示 | 不动 |
| L2232 单资产 `scan_asset` 抛异常 | 黄旗 `SCAN_ERROR` | 可见（这是正例：兜底也要留痕） | 不动 |
| L2269 `guard.status_line` 失败 | `[WARN]` 行 | 可见（ImportError 才静默，可接受） | 不动 |
| L2269 同处 `ImportError: pass` | 少一行抬头 | 可选依赖，不影响判词 | 不动 |

## 二、为什么接缝那一处最要紧

`rec["seam_slip"]` 是形变页「③ 接缝错位」的唯一来源：它 `None` 时页面显示「—」，与「读数说 0.0mm」在界面上长得一样。这不是把红判成绿，而是**把「不知道」画成「没事」**——和 P4 前两批同一个病根：信息消失后，读者的默认解读是「好」。

修法沿用本仓既有的正例（`MATERIAL_JSON_BAD`）：解析失败不改变读数选择逻辑，只多挂一条黄旗，把文件名和异常类型说出来。

## 三、验收

`TestSeamReadingBad`：

- 坏 JSON → 一条 yellow `SEAM_JSON_BAD`，消息含文件名；
- 无读数文件 → 不报（「没有」不是「坏了」）；
- 能解析但 `source` 指向别的资产 → 不报坏（归属过滤不是解析失败）。

## 四、记债（本轮不动）

- `_split_summary` 的 `None` 一码双义（没测 / 读坏）：要区分得让它返回 `("bad", err)`，牵动 `_verdict` 与前端两处；当前落在 `SPLIT_UNKNOWN` 是安全方向，先记。
- `scan_md_pointers` 单文件读失败 `continue` 属 fail-open（少报悬空）。触发条件是权限/编码异常，概率低；若要收，改成「读失败的 md 计入一条 `[SKIP]` 并在 `dead-evidence` 输出里显形」。
- 其余 40 余处分布在 `viewer/viewer_serve.py`（请求期降级，需与启动期失败分开）与 `toollint.py`（已在 docs/1034 处理两处主路径）。

## 五、方法沉淀

判 `except` 该不该动，只问一句：**兜底之后，读者看到的界面会不会变成「没事」？**

- 变成「没事」→ 必须修（补旗标或拒绝执行）；
- 变成「更红」→ 可以不动（fail-closed）；
- 只是少一行展示 → 不动。
