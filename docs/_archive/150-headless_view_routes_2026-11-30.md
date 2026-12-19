# 150 — 无头看图路由与本轮弯路复盘（2026-11-30）

> 摘要：**无头看图三条路由**：单模型走 shots、缺陷走探针、控制台首页只能 CDP（`tools/viewer/home_shot.py`，`--screenshot` flag 实测死路）+ 两张首页命名区分 + 立绘启发式归 viewer 勿迁 + 本轮弯路复盘
> 服役：证据
> 来源：本机实跑（CDP 丛雨/莲通过，302 丢参修复双验证）
> 状态：11-30

> **哈希失效注（2026-12-02 实测）**：本文引用的工具仓提交 `e52d50a` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-11-30 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

> 结论先行：**AI 看图有三条路，各管一类问题；控制台首页那条只能走 CDP，`--screenshot` flag 是死路（实测坐实）**。
> 本轮在这上面绕了四段弯路，全部记下来防重撞。模型名：本轮由 Qwen3.8 执行。

## 一、三类"看图"需求的路由表

| 想看什么 | 用什么 | 要不要服务/浏览器 |
|---|---|---|
| 单模型外观（三视图） | `run.py shots --glb <指针件>` → Read PNG | 否，`blender -b` 纯无头 |
| 缺陷/撕裂定位 | `defect/defect_export.py` + 探针 JSON 读数 | 否，数值不看图 |
| **控制台首页**（选中资产的完整工作台画面） | `python _rigcheck\tools/viewer/home_shot.py --asset X` | 临时起 serve，**自动起自动关**，无 GUI |

## 二、两张"首页"是不同东西（命名混淆源）

- `资产总览.html`（仓库根，原 gitignore 生成物）：**2026-12-01 已送回收站移除**。它曾是**流程参考页**（9 张阶段卡硬编码 + 底部活数据表，顶部 `isServed` 守卫使 `file://` 直开时表格"加载中"），从不是资产画廊。流程权威看 `docs/900`，活台账看下面 viewer 的「台账 → 资产总览」，勿再找该文件。
- `_rigcheck/defect_viewer/index.html`（`run.py serve` 默认页）：**真·资产控制台**。
  左侧 8 个是**工作流标签**（素材/变体/分件/形变/动作/贴图UV/台账/概览），不是 8 个资产框；
  纯 API 驱动（`app.js` 顶 `await _statP`），整页 UI 挂在 `/api/status` fetch 之后。
  选中态首页 = 立绘 + gate + 形变/超线边/动作成对读数 + S0–S6 进度 + known_limits 全文。

## 三、SPA 首页无头截图：flag 死路，CDP 正解

**死路（实测 4 连败）**：Edge `--headless --screenshot` 配 `--virtual-time-budget` 15000/30000、
墙钟 `--timeout`、连拍稳定性——全部截到空态。`--dump-dom` 坐实：`congyu` 出现 34 次全来自
卡片网格（`renderOverview` 无条件渲染 12 张卡），hero 区始终"还没有选择资产"。
根因：**virtual-time-budget 快进定时器但不等真实网络**，顶层 await 之后的 UI 构建赶不上截图时刻。
这是 Edge CLI 的硬限制，别再试第五种 flag 组合。

**正解（已实现，`tools/viewer/home_shot.py`）**：headless Edge 带 `--remote-debugging-port`（须独立
`--user-data-dir`，否则接管现有会话），CDP 轮询 `gasset.value == 目标资产`
（= fetch 回 + 深链选中 + renderHome 跑完三条件一次验齐）再 `Page.captureScreenshot`。
丛雨/莲两件实测通过。依赖 `websockets`（本机 13.1 已装）；未装则脚本自报缺依赖退出。

**顺带修掉的真 bug**（`viewer/viewer_serve.py` 537）：`/` 的 302 写死 Location 丢 query →
`/?asset=X` 深链落到无参 index.html → `preDir=null` 退空态。人分享深链同样栽。
已改为保留 query；curl + home_shot 双验证。

## 四、`art` 归属分层——本轮最大的弯路，防重撞

上轮我判断"立绘路径 `art` 是 viewer 动态注入、status.json 没有 → 单一真源漏网 → 应迁进
`status_scan`"。**错了**，两处证据直接否决：

1. `infrastructure/registry/status_scan.py:402` 注释白纸黑字：**"viewer 只管界面专属件（立绘启发式 art / shots 目录名）。
   数值仍只来自探针产物"**——分层是 2026-11-30 有意定的。
2. `_art_for` 未登记时走 `*三视图*` 目录 glob + 文件名打分（docs/148 §九 刚记过"芳乃
   `立绘姿势_正面` 文件名带'立绘'→误判 art"的教训）。把这种**猜测**迁进数值真源
   = 把界面启发式塞进事实层，正是分层要防的。

R13-F6"viewer 不再二次注入"针对的是**数值字段**（deform_summary/versions，确实迁了），`art` 不在其列。
**规矩：立绘启发式归 viewer，勿迁 status_scan。** 登记值走 `refs.character_art`（`tools/asset/manifest.py --ref-art`），
那才是事实层入口。

## 五、弯路复盘：规则本可拦住两段，执行没到位

| 弯路 | 耗时 | 本可被哪条规矩拦住 |
|---|---|---|
| 以为根目录的 `资产总览.html` 是画廊首页、想给它加 file:// 通路（该文件已于 2026-12-01 移除） | 中 | 「先查已撞的墙」——docs/148 §九 已梳理过两页分工 |
| `--screenshot` flag 组合试了 4 次 | 高 | 「试验前预检三行」——第 1 行"工具的前提假设"就该写下"virtual-time-budget 不等网络" |
| 方案 A"迁 art"（前提误读 R13-F6） | 中 | 「先查已撞的墙」——infrastructure/registry/status_scan.py:402 注释就在目标文件里，动手前没读 |
| CDP 一次成功（含 serve 参数、302 丢参两个小坑） | 低 | 无——真探索，值 |

**设计侧改进（本轮落）**：AGENTS「资产控制台」加一行触发器（路由表指针）；本节即证据存放处。
**执行侧教训（给下一轮的自己）**：看图类需求先查本表；上任何 headless 工具前先写预检三行，
第 1 行必须回答"它等什么、不等什么"。

## 六、产物清单

- 工具仓：`tools/viewer/home_shot.py`（新）、`viewer/viewer_serve.py` 302 修复（commit `e52d50a`）
- 本文 + AGENTS 一行触发器 + docs/README 索引行
