# 155 — 查看器运行时暗失败审计 + 后端操作日记（2026-11-30）

> 摘要：**运行时暗失败审计 + 后端操作日记**：后端 5 高危假绿灯（旧图/旧读数冒充成功、status 静默 stale、whitelist KeyError）+ 前端选择器漂移/剪贴板假成功；`serve --log` 三层日记（subproc 耗时 rc / 错误原因 / 落盘 reports/serve.log）
> 服役：证据
> 来源：本机实跑（重启 serve 三类请求日志齐全）
> 状态：11-30

> 主问题：**运行时（前端 `app.js` + 后端 `viewer/viewer_serve.py`）还有哪些「失败无感知」路径；后端需要不需要实时操作日记。**
> 方法：三个子代理并行分片（前端 / 后端 / 日志实测取证），主代理逐条复核——子代理 2 条误报被剔除
> （`btnRefArt` 其实有 try/catch 只是没进 `__vlog`；取证代理把旧进程日志当成了当前实例的）。

## 一、暗失败清单（复核后修掉的）

### 后端假绿灯（P0，全部已修）

| # | 位置 | 失败场景 | 修法 |
|---|---|---|---|
| B1 | `viewer/viewer_serve.py` render-variant | `_run` 不看 returncode + `glob` 抓持久目录旧 PNG → blender 崩了仍回 `ok:True, total_parts=旧图数`，用户看到上一版分色图 | rc≠0 → 500 + log tail；**跑前删本次 tag 旧 PNG** |
| B2 | defect / animdefect | 同款：重跑命中同一文件名，exporter 不清旧件，blender 崩在写盘前 → 旧读数判成功（「半截防误判」只防半截不防整份旧文件） | `_clear_stale_out(out)` 跑前删；rc≠0 → 500 |
| B3 | `/api/status` 刷新 | `run.py status` rc 不查、超时 `pass` → 顶栏转完圈回旧读数 200，看着像刚刷过 | 回读数带 `status_stale:true` + stderr 一行 |
| B4 | `_whitelist_obj` | `md["dir"]` 硬索引（全文唯一不用 `.get` 处）：status.json 缺键 → KeyError → 请求无 HTTP 响应被砍、前端按钮永久卡 busy | 全 `.get`，缺键跳过 |
| B5 | `_status_asset` | status.json 坏文件与「资产不存在」合并成 None → 404 提示「跑 run.py status」重跑救不了坏文件 | （识别出，未改：坏文件时 `/api/status` 本身已 500 报 `status.json 不可用`，可交叉定位） |

### 后端其他（P1，已修）

- **`do_POST` 无总兜底**：路由分支抛非预期异常 → 客户端 `RemoteDisconnected`（实测确认），前端按钮永久卡 busy → 包总兜底 500 + `{"error"}` + 日志行。
- **`ref-art` 非原子写 asset.json**（全文唯一）：写一半断电 → 半截 JSON → 8 处读侧 except 静默降级成「资产无立绘」→ 改 `tmp + os.replace`（与 status.json 同口径）；失败路径补 `_oplog`。
- **`/api/analyze` 等不查 rc**：intake_watch 抛错时 traceback 文本被当报告回给前端（returncode 全文只查过 1 处）。

### 前端（P2，已修）

| # | 位置 | 失败场景 | 修法 |
|---|---|---|---|
| F1 | `app.js` 分件页 | **选择器漂移**：生成 `class="chipbtn"`、选 `.pbtn` → 版本切换按钮彻底失效，点了没反应、无报错无日志 | 选 `.chipbtn[data-n]` |
| F2 | 变体卡 / 任务卡 | `clipboard?.writeText()` 不 await 不 catch / `catch {}` → **复制失败也 toast「已复制」** | 成功才 toast 成功；失败 vlog + ⚠ 文案 |
| F4 | `loadIntake()` | 全文唯一无 try 的 await 链；`btnQuick` 路径下 /api/intake 500 → 静默留白 | try/catch + vlog + grid 报错 |
| F5 | `promoteRef` 等 | 200+`{error}` 时 `r.note||r.error||r.rel` 皆缺 → 「⚠ undefined」；不查 HTTP 码 | 缺字段显式写「看 serve 日志」+ vlog |

识别但未修（低危）：`max_mm` 缺失显示 0.0 mm（假数据）、图片 onerror 只隐藏、vendor three.js 缺失时 `__vlog` 本身建立不起来（index.html 需同步兜底脚本）、长任务无进度心跳。

## 二、后端操作日记（回答：需要，已落地）

**此前现状**：有请求行（`log_message` 只打 GET 且路径含 `/api/`），没有耗时、没有错误原因
（400/500 的 error body 是日志黑盒——实测页面点「▶ 渲这版」失败，日志里只有一行 `POST /api/render-variant 400`）、
没有业务摘要、没有落盘（serve.cmd 不重定向，控制台一关证据就没）。animdefect 可跑 30 分钟，期间后端零输出。

**本轮新增（三层，全部走 `[serve] HH:MM:SS` 前缀）**：

1. **subproc 层**：`_run()` 内置计时——`subproc start/end/TIMEOUT`，带 rc、耗时、stdout/stderr 字节数。8 个调用点一次性获得，不用逐点插桩。
2. **响应层**：`_json()` 对 code≥400 打「method path → code error摘要」；`log_message` 改「/api/ 全打 + 非 api 只打 4xx/5xx」；POST 未匹配 404 显式打行。
3. **落盘层**：`run.py serve --log PATH`（默认 `reports/serve.log`，UTF-8 追加 + 行缓冲；`--log none` 关闭；gitignore 排除）。Tee 双写 stderr。

实测样本（重启后真实请求）：

```
[serve] 18:47:48 subproc start python.exe run.py status
[serve] 18:47:49 subproc end python.exe run.py status rc=0 1.5s out=8886B err=0B
[serve] "GET /api/status HTTP/1.1" 200 -
[serve] 18:47:49 GET /api/obj-three?dir=bad%2F..%2Fetc → 400 非法资产目录名
```

**为什么必须落盘**：本轮 5 个后端高危项全部只在服务端可观测（前端和 HTTP 码都看不到）；
且 serve 常由双击 `serve.cmd` / detached 进程起，stdout 无落点。2026-11-30 当天就实测两次
「进程被外部中断（exit 0xC000013A）、日志随控制台一起消失」。

## 三、验证

- `viewer/viewer_serve.py` / `run.py` ast 语法通过；`app.js` node --check 通过。
- 重启 serve 实测：200/404/400 三类请求，serve.log 三层日记齐全（见上）。
- doctor 的 table/toollint/contract 红项为**并行会话半成品**（它加 `variant/variant_redesign_check.py` 未登记、
  改 testid 未同步契约），本轮回填对齐一次；若再红以它最终提交为准（拉锯无益，等它收口）。

## 四、边界与下一轮

- ~~`_run()` 的 8 个调用点里 `/api/analyze`、new-asset 的 status 刷新仍不查 rc~~ → **R160 已收敛**（`docs/160`）：analyze 查 rc + 扩展名白名单；new-asset 回 `status_refresh` 标志并写 `_oplog`；另 `/api/defect` mode 加 deform/anim 白名单。
- `_load_json_checked` 不校验类型（list/null 会炸下游 `.get`）；status.json 缓存退回 stale 无标记。
- 前端长任务（animdefect 30 分钟）无进度心跳；vendor 缺失白屏无兜底。
- 前端审计出的中低危（max_mm 假 0、图片 onerror）清单在对话记录，未逐一修。
