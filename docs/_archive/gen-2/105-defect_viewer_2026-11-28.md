# 105 · defect_export + defect_viewer — 把探针读数变成「哪里有问题」

> 一句话：缺陷定位工具（defect_export + three 叠加渲染，X光 + 拾取归因）
> 服役：证据
> 来源：本机实跑
> 状态：11-28

> 2026-11-28。动机：探针 JSON 只落计数与最坏值（多少条超线），视觉工作要的是
> 「哪几条、在模型哪个位置、两端绑的什么骨」。只统计不指出问题，修就没法下手。

## 组成（两个件，分工明确）

- **`_rigcheck/defect/defect_export.py`**（blender -b）——不新算指标：姿态清单直接抄现成
  probe 报告的最坏条目（`gt_edge, max_mm` 排序取 top-N 单骨 + top 复合），
  逐姿态重跑后导出：超线边（端点索引 + mm + **两端主导骨**）+ 接缝对
  （复用 `seam_slip` 的配对逻辑 import 进来，在同一个姿态循环里顺带量滑移，不另起 Blender）。
  输出 defect.json **自带快照网格**（positions/triangles/edges，`space=gltf_yup_world`）。
- **`_rigcheck/defect_viewer/`**——three r161 单页（vendor 本地化，不依赖 CDN），
  读 defect.json 渲染：快照网格 + 形变超线（对数色带 mm/gate：1×黄 2×橙 4×红 8×紫）+
  接缝（同壳红 / 跨件橙）+ 顶点热力 + X 光 + 姿态列表（成对读：峰值 mm + 超线边数）+
  屏幕空间拾取 tooltip（含两端主导骨 = 错绑嫌疑对）。

## 跑法（三条命令）

```powershell
# 形变模式（GLB 交付件）：
blender -b --python _rigcheck/defect/defect_export.py -- --glb <交付.glb> --probe _rigcheck/reports/<asset>_probe.json --out _rigcheck/reports/defect/<资产目录名>/defect_<asset>.json
# 结构模式（.blend / OBJ：真拓扑线框 + 连通块，无姿态）：
blender -b --python _rigcheck/defect/defect_export.py -- --blend <资产.blend> --out _rigcheck/reports/defect/<资产目录名>/defect_<asset>_quad.json
blender -b --python _rigcheck/defect/defect_export.py -- --obj <生成.obj> --out _rigcheck/reports/defect/<资产目录名>/defect_<asset>_obj.json
# 仓库根（正式启动器，含 /api/*；裸 http.server 只能看静态页）：
python _rigcheck\run.py serve
# 浏览器：
# http://127.0.0.1:8123/_rigcheck/defect_viewer/?data=/_rigcheck/reports/defect/<资产目录名>/defect_<asset>.json
```

**读数落点自 2026-11-30 起按资产分目录**（`reports/defect/<资产目录名>/`，锐评 R13-F2 收尾）：
viewer 的「出 defect 数据」按钮同址落盘，存量 8 件已 `git mv` 搬入（sha256 逐件比对一致，见 `146` §六）；
`/api/datasources` 仍读平铺旧路径，同名时以子目录版为准。分目录的必要性实测：
`defect_unicorn_tripo.json`（战舰少女）与 `defect_unicorn.json`（碧蓝航线）平铺时同族名并排，
按名猜归属必然互踩——目录本身即归属，与 `reports/part/<资产>/`、`reports/uv/<资产>/` 同构。

无 probe 报告时用 `--bones DEF-spine,DEF-thigh` 手动点名（每根跑 X/Y/Z ±45）。

## 兼容性（2026-11-28 实测口径）

- **浏览器**：three r161 + WebGL2，现代 Chrome/Edge/Firefox 均可（ZCode 应用内浏览器实测通过）。
  唯一硬要求：必须走 http——`file://` 下 fetch defect.json 被 CORS 拦，所以才有 http.server 这步。
- **资产**：defect.json 与资产无关——任何交付 GLB 出形变模式（姿态抄 probe 报告或 `--bones` 手动点名），
  任何 .blend/OBJ 出结构模式；多网格拼接按偏移处理。旧 JSON 没有 components 字段也能开（连通块开关自动禁用）。
- **边界**：`.blend` 结构模式**不量形变**——Rigify 约束挡摆位是已知墙（`100` §二），形变数字永远走 GLB 探针路径；
  OBJ 无骨架 → poses/seam 为空，viewer 显示「结构模式」提示。蒙皮动画件只渲静息 T-pose。

## 四边面能不能看（2026-11-28 加，能——但只在 blend/obj 源上）

- **glTF 格式不装四边面**：GLB 导出即三角化，所以 GLB 形变模式的源头就没有四边拓扑，这不是 viewer 的锅。
- 四边真身在 `.blend`/OBJ 里 → `--blend`/`--obj` 结构模式读原始拓扑；**`me.edges` 对四边面不含对角线**，
  viewer「线框」开关显示的就是真四边布线（丛雨裙摆/袖口实测全四边形）。
- **连通块着色**（`components`，并查集算）直接把碎块诊断画出来：
  丛雨 `congyu_textured.blend` = 39 块（身体/发束/蝴蝶结各成壳）；芳乃 v4 OBJ = **1,040 块**，
  落在 obj_peek 台账 929–1,073 区间（独立复算互证）；画面上大片青色=少数大连壳，彩色斑点=未焊碎屑——
  「不是碎成千片，是输出端没焊」直接可见。
- 坑：.blend 里混着 Rigify 的 WGT 骨骼小物件（丛雨 133 个网格对象里 132 个是 WGT、0 面），
  结构模式按「有面才收」过滤。

## 丛雨实测（defect_congyu_textured.json，2026-11-28）

- 13 姿态（10 单骨 + 3 复合）；**复算 mm 与交付 probe 报告逐位一致**
  （DEF-spine Z−45 = 129.93mm/1706 边，两边独立跑出的同一个数）。
- 最坏 = 复合姿态 torso_twist Z−45：**242.07mm / 3431 边**；接缝对（静息）30,225，最坏滑移 651.4mm。
- **画面结论**：超线集中在领圈 / 右肩 / 蝴蝶结这些**刚性环带**——静止 2.6cm 的缝合边
  扭腰时被拉开 242mm，硬分件壳病理的直观版；拾取领圈返回「两端主导骨 DEF-spine.005」
  （Rigify 5.2 的 neck 骨，领圈权重挂在脖子上，扭腰硬拉的元凶）。顶点热力一眼读出
  裙腰 / 腋下 / 领口严重度分布，腿 / 脸绿（安全）。

## 三个工程坑（都有截图证据，别再踩）

1. **贴面线必输深度**：叠层线恰好在表面上，实体模式只露剪影。near 平面 0.01→0.05 +
   网格 `polygonOffset 2/2` 只救回一部分；真正解锁靠 **X 光模式**——领子是双层壳，
   缝合边夹在两壳之间，不透看根本不存在。**缺陷审查默认开 X 光**。
2. **坐标空间**：导出在 blender Z-up world 完成，出 JSON 前转 glTF Y-up
   （(x, y, z) → (x, z, −y)），viewer 与 GLTFLoader 同系；快照网格方案让 viewer
   **完全不需要解析 GLB**。
3. **顶点序错位免疫**：Blender 导入 GLB 的顶点序 ≠ glTF 顶点序，所以高亮元素全部按
   **顶点索引指向快照网格**（导出时同一个 rest 快照拼出来的），不按名字或位置猜。

## 边界 / 未做

- 数值只认 blender -b：viewer 是纯渲染器，JS 里一个指标都不算。
- `severity`（顶点热力）只覆盖被导出的 top-N 姿态，不是全姿态包络。
- 下轮可加：GLB 实时摆姿重放（three 直接转 bone，无约束层反而比 Blender 干净）、
  UV/贴图缺陷层（岛框 + 马赛克纹理对照双栏）、OBJ 侧缺陷（obj_peek 的块/边界边叠加）。

## UV+贴图 面板（2026-11-29 加，解决「查看器过期」）

defect_export 新增两块导出（`--glb` 形变模式与 `--blend`/`--obj` 结构模式都带）：

- `uvs`：逐顶点首环 UV（`uvl.data[li].uv`，seen_uv 防重复写）。GLB 导入后 UV 与快照网格顶点同序，无需重映射。
- `textures`：bpy.data.images 里 ≤8MB 的图直接 base64 内嵌（>8MB 留空只出 UV 线框——viewer 保持零外部依赖，不碰磁盘路径）。
  **【2026-12-01 作废】** 内联 base64 改成**贴图外置为读数同目录边文件**，JSON 只留 `name/w/h/img`，viewer 按 JSON 自身 URL 解兄弟路径取图，serve 侧 `tex_dims` 改读 `w/h`。理由：同一张 4K JPEG 被内联两次占掉工具仓 pack 的 9 MB，而像素本是模型件的一部分。规矩与验证见 `183`。

viewer 右上新增「UV+贴图」开关：420px 面板，贴图做底图，UV 三角线框按连通块着色
（golden-ratio hue），退化 UV 三角减细。用途：**岛密度/碎岛/贴图错区一眼读**
（战舰少女 4K 单图集实测：脸部、裙摆花纹像素级可辨，UV 岛布局直接对照原贴图）。

实测数据：

- `defect_unicorn_tripo.json`（战舰少女）：33,218 顶点 UV 全覆盖、1 张 4K 内嵌，浏览器截图通过。
- `defect_unicorn.json`（碧蓝 route C）：13 姿态 / 34,248 UV 全覆盖 / 2 张贴图，3,899 KB。
  坑：碧蓝的 anim 报告 `unicorn_anim.json` 是逐帧读数（frames），不是 probe_deform 的
  all_poses/worst 结构——`--probe` 指它会静默 poses=0。认准 `unicorn_deform.json`。

边界：结构模式（--blend/--obj）依旧无姿态（sev_max=0），要看形变必须 `--glb`；
百可花等未绑定资产没有骨架，等走完重绑链再出 defect 数据。

## 资产控制台正式入口与 API（2026-11-29 起，R13 于 2026-11-30 收口）

```
python _rigcheck\run.py serve              # 默认 127.0.0.1:8123
python _rigcheck\run.py serve --port 9000   # 换端口
```

裸跑 `python _rigcheck\viewer/viewer_serve.py` 仍等价，但 `run.py serve` 是唯一正式入口：
命令表、版本指纹与前后端契约检查都从这里挂。服务只绑定本机回环，静态根目录锁在仓库根内。

API（AI 友好调用，curl/fetch 直用）：

| 端点 | 作用 / 当前契约 |
|---|---|
| `GET /api/status` | 全树状态 + 指针件 gate/height + known_limits/reasons/versions + 形变/动作摘要；60s 缓存，`?force=1` 强刷；带 `viewer.sha/started/port` |
| `GET /api/datasources` | defect/animdefect 与 B 层体检读数清单；每条带 `asset/src_name/probe_name/mode/skips` 等溯源字段 |
| `GET /api/refimgs?dir=` | 素材槽位：权威 `refs` 与文件名推测图分层返回 |
| `GET /api/partmap?dir=` | 变体/分件页供给：`reports/part/<资产>/` 登记、Δ 表、带 meta 的 part_color 图 |
| `GET /api/uv?dir=` | 贴图 UV 页供给：`reports/uv/<资产>/` 岛级/texel/2 的幂读数 |
| `GET /api/intake` | 最近 80 份进门报告；返回 `flags/neutral/asset/text`，按资产分组 |
| `POST /api/analyze {"path"}` | intake_watch 快速层，返回报告尾部与本轮报告文件 |
| `POST /api/ref-art {"dir","path"|"rel","role","outfit"}` | 拷入基准立绘/视图并外科手术式更新 `asset.json.refs` |
| `POST /api/new-asset {"name","series","outfit"}` | 按 138/124 规范建资产脚手架；不建 asset.json，不写测量读数 |
| `POST /api/defect {"path","mode?"}` | GLB 形变或动作逐帧 defect 导出；返回探针来源、姿态数、跳过数、gate 与日志尾部 |

`POST /api/defect` 的形变模式会先读 GLB 的 skin 名，再与探针 JSON 的 `armature` 精确/近似匹配；
都不中且文件名前缀也无判别力时返回「无匹配探针」，不再把 `max()` 的全零分候选当成功。
动作模式走 `anim/anim_defect_export.py`，超时上限 1800s；形变模式超时上限 600s。

坑：**JSON body/路径必须 UTF-8**（GBK 控制台直接 `-d` 中文路径会 bad json，用
`--data-binary @file.json` 或 Python urllib）；blender 退出时 ARP 插件的 traceback 可能是良性噪音。
裸 `http.server` 仍只能看单份静态数据，API 面板会不可用，不能当正式控制台使用。

## R13 代码设计修复与剩余边界（2026-11-30）

锐评台账 `R13-2026-11-30-viewer-codedesign` 已按代码现状回填；当前口径如下：

- **读数归属先于文件名**：`/api/datasources` 从 defect JSON 的 `glb/source/blend` 路径段判资产目录；
  前端只在本资产读数里认「完整指针 GLB stem」。同资产有旧版时明确标「非指针件，先核对版本」，
  跨资产/归属未知不再冒充精确匹配。
- **gate 单源**：3D 色阶、动作倍数与资产卡优先用当前资产指针件的 `gate_mm`；
  当前 JSON 的 gate 只作对照，差异会在 stats 明示。
- **status 字段单一真源**：`known_limits/deform_summary/anim_summary/reasons/versions` 由
  `infrastructure/registry/status_scan.py` 直接写进 `status.json`；`viewer/viewer_serve.py` 只补界面专属的立绘与 shots 目录。
  资产卡同时显示最坏 mm 与超线边数，遵守「成对读」口径。
- **刷新与缓存**：`stat/metas` 可重算，⟳ 会重取状态/数据源/进门报告并清前端缓存；
  参考图、变体、分件、UV 页头显示拉取时刻。立绘登记后卡片就地重渲染。
- **探针失败可见**：导出响应回 `probe/probe_how/poses/poses_selected/skips`；
  「姿态清单非空但零姿态跑成」会明确提示骨架不匹配，空读数不再等于无超线。
- **机器闸**：`run.py doctor` 增加 viewer 契约检查，前端 fetch 的 `/api/*` 必须是后端已实现端点；
  服务启动时把 `viewer/viewer_serve.py` 的 sha 与启动时间写进 `/api/status`，便于识别旧进程。

剩余边界：defect/animdefect 文件仍平铺在 `reports/`，同 basename 跨资产仍有覆盖风险；
切换 defect 数据源仍会整页重载，`DATA/gate` 尚未改为完全可变状态；部分面板仍用 `innerHTML`，
动态字段转义与事件绑定尚未全量收敛。逐条状态与证据以 `docs/critiques/README.md` 生成块为准。

## 官方工作台 UI 参考（2026-11-29，`_rigcheck/defect_viewer/refs/`）

三张官方截图（hunyuan3d_studio / tripo_studio / meshy_workspace）+ 抓取的 HTML/JS/CSS 存档：

- `html_studio.html` Tripo Nuxt SPA、`html_meshy.html` Meshy Next.js（1MB SSR shell）、
  `html_3d.html` 混元（壳小，真身在 CDN bundle）、
  `js/tripo_D8cvR9uA.js`（2MB nuxt chunk）、`js/hunyuan_index.js`（10MB 主 bundle）、
  `css_hunyuan_index.css`（277KB）、`js/meshy_*.js` 4 chunk。
- **纯 UI 手法两条**：Tripo = Tailwind 式原子类直拼（`mt-6 flex gap-4 rounded-full bg-white-10`，
  布局全在 class 里无语义容器）；混元 = **dock 面板系统**（`content-placement-left/right/top/bottom`
  四向停靠，左右面板是「画布上的可停靠浮层」——用户说的「左栏按钮」手感本质是 dock+窄 rail）。
- 三家共同骨架：**窄左 rail（模式图标）+ 中央大画布 + 右栏资产库缩略网格**；
  顶栏放全局态（积分/剩余次数徽章 → 我们可放状态灯/阶段指针）。

三家布局方案（A 左rail接管 / B tab增强+右栏抽屉 / C 画布恒在+浮动面板+Ctrl+K）由子代理
分别产出，取舍记录见当日对话；落地差异只在 index.html。

## 定稿：A+B 融合版控制台（2026-11-29，三原型实测后用户拍板）

三个子代理各落一版可跑原型（`_rigcheck/defect_viewer/variants/`：A_rail / B_tab_enhanced /
C_canvas_dock，全部真调 API），浏览器逐版截图实测后定案 **A+B 融合**，正式 index.html 改造完成：

- **A 骨架**：顶栏细条（34px：徽章 + 全局资产选择器 + 抽屉开关）+ 56px 左图标 rail（tooltip，
  五键：资产总览/进门分析/缺陷定位/数据源/口径速查）+ 底栏（26px：当前资产 + 下一步命令一键复制）。
- **B 三件套**：PASS/超标/红 徽章 pill、右侧资产库抽屉（缩略图网格、点选跳缺陷定位）、
  全局资产选择器（同步底栏/抽屉，有 defect 数据则带 `&asset=` 重载）。
- 资产上下文持久化：`?data=...&asset=资产目录名`，刷新后底栏/选择器/抽屉选中态全恢复。
- 新增 pane：数据源卡片页（复用 metas）、口径速查静态页。

三原型保留在 variants/ 供回溯（C 的 Ctrl+K/画布 dock 未采纳，若日后要沉浸模式可从 C_canvas_dock.html 起）。
官方参考素材（截图+抓取的 HTML/JS/CSS）在 `_rigcheck/defect_viewer/refs/`；
手法结论：Tripo=Tailwind 原子类、混元=dock 停靠（content-placement-*），三家共同骨架 =
窄左 rail + 大画布 + 右栏资产库——本定稿与之一致。

## 信息流三视角审计 + 修复（2026-11-29，三 Explore 子代理并行审计）

**修掉的同步 bug**（融合层引入，审计 #2 全中）：
1. 徽章口径：MISSING 在 status.json 里是 `status=None`，旧 pill 漏计 4 个 → 新增「缺文件」pill（四 pill = PASS/超标/缺文件/红，全按 a.status 归一）。
2. 深检失败不再跳转：`ok===false` 时只显 traceback，杜绝「跳到不存在的 json → 白屏」链。
3. DATA 加载容错：404/坏 json 降级为空数据 + stats 写明原因，rail 五视图仍可用；`D.poses` 缺键归一化。
4. 选中态四处全同步（卡片新增 `.acard.sel`）；`gotoDefect`/深检完成跳转都带 `&asset=`；
   `setAsset` 同步 srcsel 并精确匹配优先（防同前缀串味）；无 defect 资产在 stats 明示「显示的是 <别的文件>」。
5. 坏数据源防误点（点击先提示不跳转）；下拉 option 瘦身（原生 option 不换行会溢出）。

**显示升级**（审计 #1/#3 采纳项）：
- stats 改网格行（label dim / 值白 / 单位 dim），最坏 mm 上四档色阶；
- 姿态列表每项加 `×gate` 色阶 pill（14.2× 紫一眼排序）；图例条改四段硬边界（宣称=实际）；
- 状态徽章本地化加形状（●通过/▲超标/○缺文件）；irep 截断卡「展开▾」两段式点击；
- 深检加不定进度条 + ⏳ 文案态；顶栏徽章旁露 `status @ 时点`；底栏空态引导文案；
- 抽屉资产名中段省略 + title；UV 面板 max-width 防窄窗遮挡。
- 没采纳：#stats 网格行右对齐到极端、toggles 分段控件改造（改动大收益小，留待真用出痛点）。

## 后端审计 + 管线数据缺口接入（2026-11-29 第二轮子代理协作）

**后端（viewer/viewer_serve.py 重写落地，Explore 审计 10 条采纳 8 条）**：
ThreadingHTTPServer（深检期间整站冻结复现路径消除）、同端点 threading.Lock、
subprocess 超时 504 JSON、defect 出文件 json.load 校验防半截误判成功、
status 60s 缓存+?force=1、defect_meta 按 mtime 进程内缓存、stdio utf-8+replace、
with-open/analyze 截尾。未采纳：路径白名单（回环即边界）、Popen 截断、intake 拆分。

**数据缺口（Explore 盘点 15 条，采纳高价值 5 项，全走 /api/status 富化零新端点）**：
读各资产 asset.json 合并进 asset 对象——
1. known_limits 全文（卡片 details 折叠，AGENTS 交付口径人话结论，原只有计数）
2. reasons[]（为什么 PASS_WITH_LIMITS 一句话，琥珀色置顶折叠块）
3. checks.deform_probe 摘要行「形变 438 跑 · 最坏 DEF-upper_arm.R 51.44mm」（不进缺陷页就知道超标概况）
4. checks.anim_probe.by_action → 卡片内 sparkline（柱高=max_mm/gate，最坏帧悬停可见；
   「63 帧全超=持续形变」vs「孤立尖峰=查关键帧」的形状差异终于可见）
5. versions 版本链 + referenced 在链标记 + md_dangling 悬空引用横幅（status.json 侧已有）
未采纳：/api/seam /api/gate /api/deform /api/inventory 独立端点（有价值但等真实使用需求，
数据源 schema 已在本文可随时接）；status= None 归一 MISSING 已在前轮修过。

实测：丛雨卡展开显示 reasons（angry_01 帧 53 达 39mm）+ known_limits 全文（168 字：Tripo 线
口径/S2 最坏 85mm/翻面冲突边 185/负体积块 9）+ 版本链 S2→S5 在链标记；8 卡 deform 行
+ sparkline 全渲染；悬空引用 3 处横幅。md_dangling/known_limits 乱码风险：后端 utf-8 全链。
