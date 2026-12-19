# 146 — 查看器代码设计优化（R13 轮落地，2026-11-30）

> 一句话：**查看器代码设计优化（R13 落地）**：归属/匹配链/gate 单源/探针按骨架名选/富化下沉/前端可重入渲染 + `run.py serve` 与 doctor 契约闸；★否掉「骨名重叠认资产」（八件恒 0.97 无判别力）、★缓存 dict 被 pop → 归属首请求后恒 None
> 服役：证据
> 来源：真机起服务 + 匹配链复刻
> 状态：11-30

> **哈希失效注（2026-12-02 实测）**：本文引用的工具仓提交 `ac938b8` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-11-30 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

> 对象：`_rigcheck/viewer/viewer_serve.py`（后端 10 端点）+ `defect_viewer/app.js`（前端 1,100+ 行）+ `index.html`。
> 起因：锐评 R13 轮（`docs/critiques/README.md` 台账 R13）指出「前三轮修的都是症状，这轮修结构根因」。本轮动的是工具与界面，**不碰任何交付件与 asset.json**。
> 数值全部来自探针产物与真机起服务的读数，非手抄。

## 一、预检三行（AGENTS「试验前预检」规矩）

1. **工具前提**：查看器假设「一份 defect 读数 ≈ 一个资产的指针件」，且 status.json 的字段与前端读的字段同名。
2. **实际差在哪**：读数落盘名只有 GLB basename（无资产归属）、字段由 viewer 现场注入（三层隐式契约）、
   探针挑选只看文件名公共前缀 —— 三条前提全不成立。
3. **验证口径**：起 `run.py serve` 后用 Python 复刻前端匹配链跑八件指针，比对「卡上 mm ↔ 3D 侧 mm ↔ 归属」是否同源。

## 二、改了什么（结构层，不是显示层）

| R13 | 根因 | 落点 |
|---|---|---|
| F1 | 头注宣称 status 端点加锁，实际 `_STATUS_LOCK` 全文件 0 引用；`run.py status` 直接覆写 status.json | `viewer/viewer_serve.py` force 分支包进锁并锁内复检；`run.py cmd_status` 改临时文件 + `os.replace` 原子写；头注与代码对齐 |
| F2 | defect 读数平铺且无资产归属（与 part/uv 的分目录契约并存） | `defect_meta` 带出 `glb/source/mode/probe_ref/poses_selected/skips`；`/api/datasources` 每条加 `asset`（按路径**段**命中资产目录）+ `src_name` + `probe_name` |
| F3 | `matchAssetDefect` 把 asset_id 词元喂进「精确」档 | 两级判据重写：**先按资产归属过滤，再只认完整指针 GLB stem**；同资产无精确件 → 退最新一版并标 `older`；连同资产都没有 → 落空态给补跑命令。标签从三态扩到六态（`MATCH_NOTE`） |
| F4 | 同屏两个 gate 真值源（`D.gate_mm` 上色 vs `a.gate_mm` 卡片） | gate 单源 = 当前资产指针件（status_scan 带出）；json 自带 gate 只作对照，不一致时 stats 里显式打「口径差」行 |
| F5 | 探针自动匹配用公共前缀，全 0 分时 `max()` 返回候选首个 → 静默选错骨架 | 改认「GLB `skins[0].name` == 探针 `armature`」（纯 Python 读 GLB JSON chunk，不开 Blender）；命中不了回 `无匹配探针` 且不传 `--probe`；`defect_export` 把 `probe_poses/poses_selected/skips` 写进读数，响应与数据源卡片一起露出 |
| F6 | 前后端字段三层隐式契约（`status_scan` → viewer 注入 → app.js）零机器检查 | 富化下沉 `status_scan.scan_asset`（known_limits/deform_summary 含 over/anim_summary/reasons/versions 兜底）；viewer 只留界面专属件（art 启发式 + shots_dirs）；资产卡补显**超线边数**（成对读） |
| F7 | `DATA/D/gate/stat` 全是模块级 const → 换数据只能整页重载；`/api/ref-art` 把 force 响应丢掉 | 概览块改成可重入 `renderOverview()/renderSources()/renderStats()/refreshStat()`；登记立绘、⟳ 均就地重画；`btnNewGo` 删掉「导航后又 reload」的竞态 |
| F8 | 四份手写缓存三种失效策略，且页面不露数据时点 | 统一 `_CACHES`（记录拉取时刻）+ `clearCaches()`；变体/分件/UV/参考图页头显「读数 @ 时刻」；数据源卡显读数 mtime |
| F9 | innerHTML 拼串 + 7 个 `window.*` 全局 RPC + 两份 KIND_TAG + 布局魔数抄两遍 | 单点 `esc()`；KIND_TAG 合一；卡片按钮改 `data-*` + 事件绑定；`show()` 按行建节点（探针原文不再当 HTML 解析）；`resize()` 量真实 DOM 并对负视口钳位 |
| F10 | 查看器不在编排里也不在任何机器闸内 | 新增 `run.py serve`；`/api/status` 带 `viewer:{sha,started,port}` 并上屏；`run.py doctor` 新增 **viewer 契约检查**（前端 fetch 的 `/api/*` ⊆ 后端实现，实测 10/10 对齐） |

## 三、被实测否掉/证实的两条（留下证据）

- **骨名集合重叠不能用来认资产**：设想用「GLB 关节名 ∩ 探针 `bones_filter`」选探针。实测八件指针件
  对全部 31 份探针的重叠度**恒 ≈0.97**（同 Rigify metarig 模板、73 形变骨），`max()` 退化成排序偶然。
  → 该方案作废，改用骨架名（下表逐资产唯一）。数据：`_rigcheck/reports/` 现件 + 只读脚本复刻。
- **骨架名逐资产唯一、可用**：GLB `skins[0].name` vs 探针 json `armature`：
  丛雨 `Congyu_Rig`↔`Congyu_Rig_V1`、茉子 `RIG-Matsuri_Tripo_Rig`、芳乃 `RIG-Fangnai_Sym_Rig`、
  小春 `Koharu_Sym_Rig`、芦花 `Luhua_Rig`↔`RIG-Luhua_Rig_*`、战舰 `SU_Rig`、莲 `Lian_Rig`、碧蓝 `Uni_Rig`
  —— 精确相等 6 件，互相包含 2 件（丛雨/芦花），无一对串到别的资产。

## 四、改的过程中新撞到的三条（一并入台账 R13-F11..F13）

1. **缓存 dict 被 `pop` 走字段**：`/api/datasources` 里 `meta.pop("src")` 改的是 `_META_CACHE` 里的那个对象——
   第一次请求归属正常，之后恒 `None`。这就是「明明加了归属，页面却说未知」的成因。改成复制剔除，不动缓存。
2. **子进程管道按 locale 解码**：`subprocess.run(text=True)` 在 GBK 机器上解码含中文的 stdout，
   读线程直接 `UnicodeDecodeError` 且异常被吞 → 表现为「status 跑了但没刷」。统一 `_run()` 显式 `encoding="utf-8"`。
   顺带实测：本机 `PYTHONUTF8/PYTHONIOENCODING` 已为空、`sys.stdout.encoding=gbk`（`143` 里「本机设了」的前提不再成立），
   且 `_rigcheck/*.py` 里 68 个脚本会打印 `✓/⚠/→` 却没有 `ensure_utf8_stdio` 兜底。
   **兜底已铺开**：26 个纯 Python 直跑件在 `__main__`（无入口的 3 件放模块头）加了兜底；Blender 侧件不入名单
   （另有两件 `import bpy` 只出现在字符串里，属误判已排除）；并给 `toollint.py` 加**规则 6 stdio-guard**
   （有 `__main__`、打印 GBK 外符号、无兜底 → 红），实测「缺兜底 0」，`doctor` 连带把关。
   - 铺的时候自己踩了一刀：第一版只写 `from rigcheck_util import ...`，认定「直跑时 `sys.path[0]` 就是脚本目录」——
     但 **`python -I` 会连脚本目录一并摘掉**（`-I` 隐含 `-P`，`docs/143` 早写过，我没信自己的文档），
     `-I` 复测三件当场 `ModuleNotFoundError: rigcheck_util`。兜底因此自带路径锚点（三行）。
   - 清点时也踩一刀：用全文 `'import bpy'` 子串判「Blender 侧脚本」，把 `workflows/binding/arp_headless_patch.py`（`import bpy as _bpy` 在注入字符串里）
     和 `tools/asset/intake_watch.py`（`--python-expr "import bpy;…"` 在命令模板串里）错当 Blender 件漏掉；规则 6 改用行首正则后把它们抓了回来。
   - **`docs/143` 的编码前提已更正**（2026-11-30 晚，同一轮收尾）：该文写「开发机设了 `PYTHONUTF8=1`、本机把坑掩盖住了」，
     实测两变量为空、`stdout.encoding=gbk` → 坑本机管道即可复现，不必借 `-I` 造场景。修法与验收结论不变，只推翻那句前提；
     更正全文见 `143` 文末「更正」一节。
     教训：**「环境恰好能跑」不是判据**，恶劣环境要按文档亲手复现一遍。
3. **深链 `?tab=` 只切显隐不渲染**：`?asset=X&tab=anim` 打开是「有壳没内容」，要点一次 rail 才有表。

## 五、启动脚本与端口占用（同轮追加）

问「有没有防乱码的启动脚本」——此前**没有**（仓库自有入口全是裸 `python _rigcheck\run.py …`；
`upstream/` 那两个第三方 `Start-*.cmd` 也不设编码）。防线原本只在代码里
（`rigcheck_util.ensure_utf8_stdio()` + `run.py` 的 `run()` 给子进程管道强制 utf-8）。现补两条腿：

- `_rigcheck\serve.cmd`（Windows）/ `_rigcheck/serve.sh`（POSIX）：`chcp 65001` + `PYTHONUTF8=1`
  + `PYTHONIOENCODING=utf-8` → 回仓库根 → `python _rigcheck/run.py serve`。
- **`.cmd` 必须纯 ASCII + CRLF**：cmd 是**先按 OEM 码页（本机 936）逐行解析脚本、后执行 `chcp`**，
  所以 `chcp` 之前的中文注释照样是废字节；再叠加 LF 行尾会把 `if (...)` 块切断
  （实测报 `'&python' 不是内部或内部命令`、`'-8"' 不是…`）。第一版因此重写为 ASCII+CRLF，
  中文理由挪到本文；`file` 验收：`DOS batch file, ASCII text, with CRLF line terminators`。

顺带挖出一条端口坑（台账 R13-F14）：Windows 下 `socketserver.allow_reuse_address=1`
让**第二个 viewer_serve 也能绑定同端口成功**，两个进程随机分走请求——本轮排查「归属字段有时是 None」时
实测 `netstat` 上 8126 挂着两个不同 PID。表现就是「新代码在跑、请求被旧进程答了」，
比 R12-F5 那种「没重启」更难查。已在 `main()` 里加 `_port_busy()` 预检：占用即拒绝启动并提示换端口；
同时两处启动 print 补 `flush=True`（重定向到日志时原先一直空着，看不出服务起没起）。

## 六、还没做的（R13 里仍挂起）

- **F2 的读盘布局 —— 已收尾（2026-11-30 同日下一提交）**：defect/animdefect 读数迁到
  `reports/defect/<资产目录名>/`，与 `reports/part/<资产>/`、`reports/uv/<资产>/` 的 E2 契约同构。
  - 写入侧：`viewer/viewer_serve.py` 新增 `defect_out_path(src, prefix, stem)`（归属认 `_asset_of`，
    认不到落 `_unsorted/`）+ `reports_url(fp)`（URL 保留子目录，平铺时代 `reports/`+basename 的写法在这会断链）；
    `/api/defect` 两个模式（deform / anim）都改走它。
  - 读取侧：`/api/datasources` 的 patterns 加 `defect/*/defect_*.json`、`defect/*/animdefect_*.json`，
    去重键从 basename 改成**相对路径**（basename 去重会把跨资产同名两份并成一份），
    平铺与子目录同名时剔掉平铺那份；`asset` 字段退回「所在目录」再退回 `None`。
  - 前端：`srcNoteFor` 的判据由 `file.startsWith('/_rigcheck/reports/defect_')` 改成**认 basename**
    （子目录版前缀不再出现在第二级）；`anim` 命令提示同步新路径。
  - 存量搬迁：8 件 `git mv` 进各自资产目录，**逐件 sha256 前后一致**（`animdefect_fangnai` /
    `defect_congyu_quad` / `defect_congyu_textured` / `defect_fangnai_obj` /
    `defect_unicorn{,_animated}`→碧蓝航线-独角兽 / `defect_unicorn_tripo{,_posed}`→战舰少女-独角兽），
    剩余平铺 0 件。碧蓝与战舰两件 `unicorn` 同名族从此各在各的目录里——这正是平铺会踩的实证。
  - 验收：新实例（8127）`/api/datasources` 8 件 `http=200`；前端加载子目录读数无控制台报错
    （`defect data: /_rigcheck/reports/defect/碧蓝航线-独角兽/defect_unicorn_animated.json`）；
    逐指针件匹配链与搬迁前**逐条同判**（丛雨 older / 芳乃 older / 战舰 older / 碧蓝 exact / 茉子·小春·芦花·莲 none）。
    **未跑端到端重导**：`/api/defect` 写侧只做了 `defect_out_path()` 单元级验证（三例：两资产 + 仓外件→`_unsorted`），
    没为验证目录而重跑 Blender 出新一份读数（会覆盖既有 gate/probe 记录）；下次自然出数时即为端到端复核。
  - 顺带补的一条隐坑：`toollint` 的 `*.py` glob **会把点开头的一次性补丁件算进工具数**
    （我落盘搬迁脚本时实测 105→107，「未挂 2」+ table 生成块一起红）。已把 `.x.py` 归入「临时脚本」报出
    （stdio-guard 仍照查——隐藏文件不是豁免理由）；用完即删仍是正解，本轮 5 个补丁脚本全部删净。
- **F2 的另一半（deliver 链读数路径）**：`run.py deliver` 不产 defect 读数（只产 gate/probe/anim），
  本轮实测确认后无需改动；写读数的是 CLI 里的 `defect/defect_export.py` 与 viewer 按钮，两侧 usage 已更新。
- **F9 的呈现层收尾**：已收敛探针报告、重复标签与部分全局 RPC；当前仍有 `innerHTML`、`.onclick`
  与调试入口 `window.__V`，不能把「局部已落地」写成「全量完成」。后续以静态转义检查 + 事件绑定清单验收。

## 六之二、3D 数据热替换（F7 收尾，2026-11-30 同轮下一提交）

分层原则：**场景层只建一次，数据层随读数重建。**

| 层 | 内容 | 何时建 |
|---|---|---|
| 场景层 | `renderer/scene/camera/controls/灯光/grid/材质` | 模块顶层，一次 |
| 数据层 | `pos/geo/heatAttr/compAttr/mesh/wire/posed/defLines/seamLines/allRecords/姿态列表/UV 画布/拾取球半径` | `applyData()`，每次换读数或换口径 |
| 状态 | `DATA/D/gate` 由 `const` → `let`；`q` 跟着 `history.replaceState` 重建 | `switchData()` / `syncUrl()` |

- 入口 `switchData(url, {tab, fresh, dir})`：`fresh` 先重取 `/api/datasources`（刚跑完深检，新文件要先进列表），
  再 `loadJson → recomputeGate → applyData → renderStats → renderSourcesHook → syncUrl`；同一份读数重复点只切页不重拉数 MB。
- 原先 8 处 `location.search = ...` 全部改成就地刷新（数据源卡片 / 下拉 / defect 出数 / animdefect 出数 /
  `setAsset(jump='defect')` / `setAsset(jump='reload')` / `gotoDefect` / 新建资产）。
- **切资产也要重铺**：`jump='reload'` 走 `recomputeGate(); applyData();` —— gate 是资产指针件的口径（R13-F4），
  换资产不换读数时热力色与 `mm/gate` 比值全变，只重画统计不够。
- **块作用域这一刀**：`renderSources` 定义在 `if (apiOK) { … }` 里，顶层 `switchData` 调它是 `ReferenceError`
  （实测首屏 URL 里没写进 `?data=`，就是 `syncUrl` 前一步抛了）。沿用本轮已有的 `refreshStatHook` 模式补 `renderSourcesHook`。
- **顺带修掉的失效开关（新发现 R13-F15）**：`tDef`/`tSeam` 勾选从不控制图层——基线 `ac938b8` 的
  `git show ac938b8:defect_viewer/app.js` 第 1100-1101 行是 `if (defLines) scene.add(defLines);`（无任何 `.visible=` 赋值），
  第 1191 行两个 onchange 只重跑 `rebuildOverlay()`，而自检字段 `__V.counts().defVisible` 因此恒 `true`。
  现在 `rebuildOverlay()` 建线后按勾选置 visible，实测 `tDef` 取消 → `defVisible=false`、勾回 → `true`。
  归因：图层生命周期散在一次性顶层代码里时，「谁管这条线的可见性」没有落点——热替换把建线收进 `applyData/rebuildOverlay` 后才有地方管。

## 七、验收口径（本轮实测）

- `run.py doctor` ✅ 全部通过（含新增 `doctor/viewer` 10/10 对齐）；`tests/test_regression.py` 17 tests OK。
- 真机起服务复刻匹配链（八件指针件）：
  战舰少女不再命中碧蓝的 `defect_unicorn.json`（原卡 93.81 vs 3D 127.93）；
  丛雨命中自身旧线件并标「非指针件」+ 显式「口径差 9 ≠ 9.11mm」；
  茉子/小春/芦花/莲 落空态并给 `deliver --poses` 命令（原先静默留别人的读数在 3D 里）。
- 浏览器侧：控制台无报错（原 `glViewport: negative width/height` 随 resize 修掉）。
- 热替换实测（8128 实例，浏览器注入）：
  - 深链 `?asset=碧蓝航线-独角兽&tab=defect` 自动载入本资产读数（6,139 记录 / 34,248 顶点 / gate 9），
    并回写 `?data=` 到 URL；
  - `switchData` 换到芳乃 animdefect：**`window.__sentinel` 前后同值 = 页面没重载**，
    记录 6,139→7,292、顶点 34,248→50,040、接缝 2,600→0，统计条同时打「归属 千恋万花-朝武芳乃 ⚠ 与当前资产不一致」；
  - 切资产（下拉 gasset 碧蓝→丛雨，读数不变）：gate 9→9.11 并按新口径重铺热力；
  - `⟳` 刷新：records 不变、status 徽章时间更新（不再整页重载）；
  - 非缺陷读数（`ref_overlay_all.json`）与坏 URL（手打错的中文目录名 → 404）都走空态文案，不白屏、不留上一件的形；
  - 结构模式读数（`defect_congyu_quad.json`）：25,574 顶点、连通块开关自动启用、gate 回落「当前 defect json 9.14mm」；
  - `__V.renderCalls()` 换数据后 > 0 → 渲染循环仍在跑（黑屏只看 DOM 是看不出来的）。
