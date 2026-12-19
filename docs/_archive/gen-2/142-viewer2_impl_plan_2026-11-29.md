# 142 — 资产控制台 2.0 施工计划书（各环节）

> 一句话：**控制台 2.0 施工计划与记录**：E1–E6 环节 + D1–D5 决策点；R13 修复补记
> 服役：证据
> 来源：子代理调研×3 + 汇总
> 状态：11-30 已实施

> **哈希失效注（2026-12-02 实测）**：本文引用的工具仓提交 `51d0ca7` / `9179474` / `5faf82e` / `f7f058b` / `8965771` / `2db897b` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-11-30 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

- **状态**：**已实施**（2026-11-30 E1–E5 全落；E4 工具仓 `8965771`+热修 `2db897b`，E5 走查收口进 141 §七）；施工顺序 **E1→E2→E3→E6→E4→E5**（E6 前端并入 E4 一次提交）
- **上游**：[`141`](141-viewer2_stage_console_2026-11-29.md)（预定功能 F1–F9）；**调研输入**：布局/接线/供给三路子代理调研（2026-11-29，结论浓缩在 §一）
- **本文模型**：magpie/modelscope/Qwen/Qwen3.8-Flash-Next

## 一、调研结论浓缩（三路）

**① 布局**：Tripo/Meshy/混元三家参考工作台全部是「打开即单资产」——窄左 rail（阶段轴）+ 中央画布恒在 + 右栏缩略网格（全库唯一合法残留位）+ 底栏命令条。`variants/` 下 A/B/C 三份草稿均为「全库台账优先」时代产物，不作主方案，C 的画布恒在/Ctrl+K 留作日后沉浸模式基底。变体切换交互照抄 Meshy「我的生成」缩略点选 + Tripo「生成数量 1/2/4」徽章。「无 UV」正确呈现参考 = Tripo UV 页的**黄条引导**（说明+下一步链接），非红灯。

**② 接线**：六件事中 rail 重排/台账合并/UV 页独立/阶段置灰均**纯前端**；置灰用 `/api/status` 已有的 `a.pointer`（语义=已达 S 阶段，`infrastructure/registry/status_scan.py:303-308`），零新接口。唯一后端增量 = 只读 GET 端点，样板照抄 `/api/refimgs`（`viewer/viewer_serve.py:367-369`）。前端零构建、全逻辑在 `app.js`（140 事故后已无内联 module），**改完必过 `node --check`**；回归网 `tests/test_regression.py` 只测后端，前端靠 node 自检 + 人工走查。

**③ 供给（最扎手）**：

| 读数 | 工具 | 盘上现状 |
|---|---|---|
| 逐件体检 | `part/part_peek.py`（有 `--json` 旗） | **0 份 JSON**，从未跑过落盘 |
| 两版 Δ | `tools/geometry/obj_diff.py`（run.py `objdiff`，纯文本无 JSON） | **0 份** |
| UV 读数 | `glb/glb_uv_peek.py`/`uv/uv_peek.py`（仅 stdout 无 `--json`） | **0 份** |
| 逐件渲染 | `part/part_color.py`（PNG×13 原在 `reports/honami_parts/`、`koharu_tripo_parts/`，均已出库，按 docs/219） | 有图**无 meta JSON** |
| 阶段链 | `status.json`（12 资产，含 pointer/files/versions） | **`refs` 恒 null**（`infrastructure/registry/status_scan.py` 全文不读 refs——一行缺口）；白模目录只有计数 `obj_count` 无路径 |
| 变体登记 | `119` §五规范 | **零资产执行**；芳乃 4 版平铺 `obj智能拓扑模型（tripo3d-p2）/`，非规范目录 |

→ 结论：**先补供给（E1/E2），再谈界面**。界面本身接的全是只读 JSON。

## 二、目标布局定稿（rail = 阶段轴）

```
顶栏 40px：品牌 | S0…S6 步进器(=a.pointer 高亮) | 当前资产 | 状态灯 | 抽屉开关
左 rail 56px（自上而下）：
  ▣ 素材        F1  S0     —— /api/refimgs ✅（挪首位，默认 active）
  ▤ 变体        F2  S1     —— 新 /api/partmap（九宫格+Δ表）
  ▥ 分件        F3  S1→S2  —— 同一 /api/partmap（件表+PNG）
  ◇ 形变        F4  S2–S3  —— 现 defect 页（条件进入）
  ▶ 动作        F5  S4     —— defect 页载 animdefect_*.json（归位）
  ◈ 贴图UV      F6  S5     —— drawUV+uvpanel 迁出 + /api/uv
  ≡ 台账        F7  全程    —— src+help+intake 合并（按资产分组）
  ⟳ 刷新（rail 底部，沿用 A 稿 rfoot）
右栏 268px 抽屉：资产库缩略网格（全库唯一入口，点选=切资产）+ 顶部「＋新建」（F10/E6）
底栏 34px：当前资产 · 指针人话 · 下一步命令复制
```

**置灰规则（F8）**：`rail页起始阶段 > a.pointer` → 置灰 + tooltip「为什么灰 + 下一步命令」（体素/白模对形变页**显示原因不报错**，红线⑤）。F4 额外条件：`files.glb.exists=false` 也灰。

## 三、施工环节 E1–E5

> E1/E2 在**工具仓 `_rigcheck/`**（独立 commit+push），E3/E4 同仓，E5 主仓库文档。每环节结束即提交，红了也交、红项进汇报（提交纪律）。

### E1 · 供给补丁（纯 Python，秒级，零 Blender）

| # | 改动 | 位置 | 量 |
|---|---|---|---|
| E1a | `rec["refs"] = (data or {}).get("refs")` 一行，status.json 带出 refs | `infrastructure/registry/status_scan.py`（scan_asset 读 asset.json 后） | 1 行 |
| E1b | 白模目录路径登记：`_has_mesh_dirs` 结果记 `rec["model_dirs"]=[{dir,objs[]}]` | `infrastructure/registry/status_scan.py` ~L272-278 | ~5 行 |
| E1c | `glb/glb_uv_peek.py`/`uv/uv_peek.py` 加 `--json out.json`（字段名=现有变量名，含岛级密度 worst5 世界坐标） | 两脚本 main | 各 ~10 行 |
| E1d | `tools/geometry/obj_diff.py` 加 `--json`（序列化 `_METRICS` 差值 `[{key,label,a,b,delta,dir}]`），run.py `objdiff` 透传 | `tools/geometry/obj_diff.py`+`run.py` | ~15 行 |
| E1e | `part/part_color.py` 加 `--meta`：`{tag,total_parts,part_sizes,views,outdir}` 落 `<outdir>/<tag>_meta.json` | ~L190 | ~5 行 |
| E1f | `tools/asset/intake_watch.py` 把「⚠ 无 UV」从 flags 挪到独立 **neutral 行**「✓ 白模形态（无 UV，贴图由生成端给，602）」；探针自身「禁止进贴图阶段」措辞**不动**（那是 uv_peek 的闸门语义，控制台只消费 intake 分类）。**2026-12-04 口径**：该 neutral 行记录 2026-11-29 的控制台文案；零 UV 单网格现行走 S4a 网页 Smart UV（Save 后导出，skill `g2-smart-uv`） | ~L55-67 | ~8 行 |

**验收**：`python _rigcheck/tests/test_regression.py -v`（13/13）+ 单文件冒烟（各脚本 `--json` 出一条可读 JSON）+ `run.py status` 重跑后 status.json 出现 refs/model_dirs。

### E2 · 批量登记执行（新脚本 + 首跑）

新脚本 `variant/variant_scan.py`（~50 行，纯 Python 复用 part_peek/obj_diff 函数；或挂 `run.py variants` 子命令）：
- 遍历 `status.json` 的 `model_dirs` → 每 OBJ 跑 `part_peek --json` → 落 `reports/part/<asset>/<stem>_parts.json`；
- 同目录 ≥2 版 → 两两 objdiff JSON → `reports/part/<asset>/_diff_<A>_<B>.json`；
- 每资产指针 GLB → `glb_uv_peek --json` → `reports/uv/<asset>/<stem>_uv.json`。

**落盘约定（写进本档，即契约）**：`reports/part/<资产目录名>/`、`reports/uv/<资产目录名>/`。控制台只 glob 这两处，不猜别处。
**注**：`119` §五要求搬 `obj原始模型/v1..v4`/`.work/variants/` ——**本期不搬文件**（现实目录平铺也能扫），登记数据先落盘优先；搬目录另立 ADR。
**验收**：全树跑通、芳乃 4 版 12 份 Δ+4 份 parts JSON 在盘、`doctor` 不新增红。

### E3 · 后端接线（viewer/viewer_serve.py，只读 GET ×2，样板照 `/api/refimgs`）

| 端点 | 返回 | 消费 |
|---|---|---|
| `GET /api/partmap?dir=<资产目录>` | `{variants:[{file,parts_json 摘要,png[],meta}], diffs:[...], uv_null_hint}`——扫 model_dirs + glob reports/part/<asset>/ | F2+F3 |
| `GET /api/uv?dir=<资产目录>` | reports/uv/<asset>/*.json 列表 | F6 |
| `/api/intake` 返回值补 `flags[]/neutral[]` 解析（不改 txt 格式） | F7 分组 | P2 |

不加缓存（文件秒读）；PNG 走既有静态兜底路由。**验收**：curl 三端点出 JSON、错误 dir 返回空结构不 500。

### E4 · 前端重排（index.html + app.js，一次提交内完成）

1. rail 8 键按 §二重排，默认 active=素材（`index.html:181-188` + `app.js:35` PANESET）——**治 P1**。
2. `setAsset` 加灰态判定（读 `a.pointer`+`files.glb.exists`），rail 按钮 disabled + data-tip 换「原因+命令」——**治 P2 死锁**（配合 E1f 中性行）。
3. 新 pane「变体」：九宫格（PNG 有则缩略图，无则文件名+part_peek 三数徽章，缺图给 `part_color` 复制命令）；选两版 → Δ 表（读 E2 diff JSON）；vt=0 显示中性行——**治 P3**。
4. 新 pane「分件」：parts 表（件/顶点/面/边界边/可疑标记/高度带）+ part_color PNG 对照 + 绑骨口径速查行（`119` §四原文摘录，**页面不自动判路线**，红线①）+ 任务卡文本复制——**治 P4**。
5. defect 页加「本资产动作段」入口（kind=anim 的 datasources 项导航到 `?data=`，同页换数据，506 已证 schema 通用）；UV 面板+`drawUV` 迁出成独立「贴图UV」pane（迁移动机=阶段主屏语义，**豁免 `140` 旧拒绝项**，见 §四）。
6. 「台账」合并 src+help+进门（进门按资产分组，flags/neutral 分色）；URL 参数保留 `?data=&asset=`，新增切 tab 不丢状态（`138` 教训：`_riLastDir` 同类手法）。

**验收**：`node --check app.js` 过 + 浏览器走查截图（三家参考图同款的单资产首屏）+ 旧 `?data=` 深链不 404。

### E5 · 试点走查 + 文档收口

- 试点资产 = **朝武芳乃**（全树唯一「4 白模 + 9 张 part_color PNG + 已绑交付件」三样齐的件，走查覆盖 S0→S5 全程）。
- 走查脚本：新角色五问（素材全吗/变体哪版好/分件怎么绑/形变哪坏了/贴图糊在哪）全部**在页面内得到答案或得到下一步命令**，不许出现「该页无数据且无原因」。
- 堵点回写 141 表尾 + 本档 §六；`run.py table --write` + `doctor` 收尾；README 两行状态改「已实施」；两仓各自 commit+push。

### E6 · 一键建资产（F10，出生权）

- 新脚本 `tools/asset/new_asset.py`（放 `_rigcheck` 工具仓；纯 Python，~60 行）：`run.py` 无此子命令，直跑 `tools/asset/new_asset.py 千恋万花-蕾娜 [--series 千恋万花] [--outfit 和服]`
  - 落点=**仓库根**（位置定案见 §四 D6），校验目录名格式 `<系列>-<角色>`，已存在则拒绝不覆盖；
  - **12-04 口径更新**：默认落点已改资源区仓 `rigcheck-assets`（`default_asset_root()` 自动探测嵌套 B / 平级 A，不用手传 `--root`），`run.py` 已挂 `new-asset` 子命令；「仓库根」为历史定案，当前权威见 `docs/740` / `REPO_MAP`。
  - 骨架=138 槽位目录（`参考图/{原始立绘,views/{front,left,right,back,tpose},手办图}/`，`--outfit` 走服装层）+ `obj原始模型（待命名-按124）/` + `绑定成品/` + `.work/`；
  - 生成 `说明.md` 模板（S0 指针 + 目录表骨架，供 docslint 目录表检查认账）与空 `asset.json` 种子（仅 `status:"INTAKE"` 占位，真状态仍由 manifest 推导——测量不可写）。
- 后端：`POST /api/new-asset {name, series, outfit}` 薄包装调脚本（样板照 `/api/analyze`），返回 `{ok,dir}`；目录名非法/已存在返回 400 不 500。
- 前端：右栏抽屉顶部「＋新建」小表单 → 成功后 `setAsset(dir,'reload')` 直跳素材页（F1 缺槽虚线立刻显示要补什么图）。
- **验收**：建一件测试件→layout/status 认它→走查后删除测试目录；非法名（含路径分隔符、`_rigcheck` 等保留前缀）全拒。

## 四、决策点与豁免（评审时请逐条过目）

| # | 事项 | 建议 |
|---|---|---|
| D1 | **F6 与 `140` 拒绝项冲突**：140 曾拒「UV 面板独立（与缺陷定位同视角，平铺反而藏）」 | 豁免：F6 语义已从「缺陷页辅助」变为「贴图阶段主屏」（141 定位变更）；defect 页保留一行 UV 计数+跳转链接，不双份渲染。若评审否决 → F6 降级为 defect 页内锚点，E4-5 缩水 |
| D2 | 白模目录**不搬规范位**（119 §五 vs 现实平铺） | 本期只登记不搬家；搬目录是文件动作、影响 asset.json 指针链，另立 ADR |
| D3 | 分件页**不自动出绑定路线判词** | 页面只呈现 suspect 标记 + 119 §四规则原文 + 可复制任务卡；「件→骨域」判定留给脚本与人工（红线① viewer 不算指标） |
| D4 | 置灰只认 `a.pointer`（不引入新 stage 字段） | status_scan 的 pointer 解析已区分「已达/下一个」，够用 |
| D5 | 变体九宫格缩略图缺件时**不自动开 Blender 渲** | 显示复制命令，按需渲（上荧幕原则 + 秒级打开体验不被 2min 渲染拖死） |
| D6 | **资产库位置**（2026-11-29 用户拍板「暂时按你的改」）：查看器获得**出生权**（E6 脚手架）而非搬家；`tools/asset/new_asset.py` 放工具仓 `_rigcheck/`，产物进主仓库根——两仓分治不破 | 参考项目「资产塞进 app 目录」是 App 独占资产形态；本仓指挥链=路径参数+`directory=ROOT`，嵌套零收益。红线④同步精确化为「结构可写、测量不可写」（见 141）。**12-04 更新**：D6 落点已被六仓口径覆盖（产物进资源区 `rigcheck-assets`），见 `docs/740` / `REPO_MAP`；原决策留痕不改 |

## 五、风险登记

- **前端无回归网**：app.js 改动只能 node --check + 人工走查 → E4 一次提交、走查截图留档。
- **`/api/status` 60s 缓存**：E2 重跑后页面短窗内看不到新 refs → 走查用 `?force=1`。
- **E1a 改 status.json 结构**：docgen/doctor/table 消费该文件——test_regression 覆盖 status_scan，先跑后交。
- 两仓纪律：E1–E4 全在 `_rigcheck/`（工具仓单独 commit+push），主仓库只收 E5 文档改动。

## 六、施工记录（随进度回填）

- [x] **E1 供给补丁**（2026-11-30，工具仓 `51d0ca7`）：六处全落。实测——py_compile ×7、test_regression 13/13、芳乃 v1 零UV OBJ `uv_peek --json` 出中性判词 JSON、v1↔v2 `objdiff --json` 12 指标、`fangnai_sym_animated.glb` 岛级密度 JSON（4295 岛+worst5 世界坐标）、intake 零UV 件报「0 风险 + · 白模形态正常」；`run.py status` 重跑后 **refs 非 null 8/12 资产、model_dirs 非空 11/12**。
  - 插曲①：docslint 拦住 142 里对未建脚本 `tools/asset/new_asset.py` 的路径式引用（lint 按设计工作，措辞改裸名，E6 建文件后自然解禁）。
  - 插曲②：本次工具仓提交按「全量交」纪律**顺带装进了并行会话的改动**（`check_bind.py`/`infrastructure/reports/critique_log.py`/`normalize/normalize_asset_paths.py` 修改 + `reports/_before/` 快照（该快照按 `docs/219` 已清理，料不进库）+ `reports/_verify.py`，非本线产物，特此留痕）。
  - 遗留小项：`part/part_color.py:3` docstring 反斜杠转义 SyntaxWarning（旧病，与本次无关，E6 时顺手修）。
- [x] **E2 批量登记**（2026-11-30，工具仓 `9179474`）：`variant/variant_scan.py` 全树首跑 parts=26/diffs=31/uv=7，12 资产无 error；幂等验证（芳乃二次跑 skip=12）。落盘契约 `reports/part|uv/<资产>/` 已生效。
- [x] **E3 后端接线**（2026-11-30，工具仓 `5faf82e`）：`/api/partmap`（芳乃 5 变体全 registered、6 diffs、旧图无 meta 不关联）、`/api/uv`（4295 岛+worst5）、`/api/intake` 结构化（读时现算 risk_lines——历史 ⚠无UV 报告归 0、岛数超标真风险保留、asset 归属 3/13）。非法 dir 回 error 不 500；status/refimgs 回归无恙。踩坑记录：Windows 同端口多实例并存截胡请求（须 netstat 找全 PID 杀干净再测）；curl --data-urlencode 在 Git Bash 按 GBK 编码中文（改 urllib 直测）。
- [x] **E6 出生权**（2026-11-30，工具仓 `f7f058b`）：`tools/asset/new_asset.py` 脚手架（138 槽位+服装层+124 占位名+说明.md S0 模板，不建 asset.json）+ `POST /api/new-asset`。实测：新建→status force 立见 pointer=S0→layout 0 硬违规→docslint 绿→删除还原；非法名/重复名回 400 透传拒因。
- [x] **E4 前端重排**（2026-11-30，工具仓 `8965771`）：`index.html`+`app.js` 一次到位。rail=阶段轴 7 键（素材▣/变体▤/分件▥/形变◇/动作▶/贴图UV◈/台账≡）＋顶栏 S0–S6 步进器＋抽屉「＋新建」F10 表单。
  - 治 P1：首屏默认素材页（`?tab=` 深链恢复，缺省 refimg）。
  - 治 P2：置灰只认 `a.pointer`＋`files.glb.exists`（`STAGE_MIN={variant:1,part:1,defect:2,anim:4,uv:5}`），灰页 tooltip 给「为什么+下一步命令」不报错（红线⑤）；实测 S4 芳乃 → uv 页灰＋黄条原因。
  - 治 P3：变体页九宫格（件/可疑/焊后块/v/f 徽章，无图给 part_color 复制命令）＋勾选两版出 objdiff Δ 表（无现成 Δ 黄条给补跑命令）；分件页件表（件/顶点/面/边界/非流形/绕向/高度带/可疑标记）＋part_color PNG（有 meta 才关联，D5 不猜名）＋119 §四口径速查（页面不自动判路线，D3）＋绑骨任务卡可复制。
  - 治 P4：分件预期页独立（F3）；动作页（F5）段数/最坏 mm 从 `asset.json.anim_probe` 现读＋animdefect 逐帧入口（`gotoDefect` 换数据）；贴图UV 页（F6）`/api/uv` 岛级读数表（UV 岛/texel 中位/最糊岛/2 的幂/判词）＋UV 预览画布迁出 defect（D1 豁免：语义从「defect 辅助」变「贴图主屏」，defect 页去掉 `tUv` 浮层，只留表+画布）。
  - F7 台账合并：总览/进门/数据源/口径 4 子页（ltabs），进门按 `asset` 字段分组（未归属兜底「（未归属资产）」）＋flags/neutral 分色。
  - F10 抽屉「＋新建」：填目录名→`POST /api/new-asset`→`/api/status?force=1`→`?asset=新目录&tab=refimg` 重载直跳素材页（缺槽虚线立刻显示要补什么图）。
  - `node --check app.js` 过；浏览器走查截图 4 张（素材首屏/变体Δ/分件件表/台账进门分组，`_rigcheck/reports/e4_walkthrough/`（已出库，按 docs/219 料不进库））；回归 17/17、doctor（仓库根）docslint/table 0 硬。
  - 踩坑：① 模块函数没挂 window，走查时只能走真实 rail 点击（`renderUVPane` 直接调会 ReferenceError）；② 中文 URL 手敲 percent-encoding 必翻车，统一 Python urllib 直测；③ part 页路径曾误用资产目录当白模目录，OBJ 实际落 `v.dir`（model_dirs 子目录），已改 `v.dir\\v.name`。
- [x] **E5 芳乃试点五问走查 + 收口**（2026-11-30）：芳乃 S4 走 S0→S5 全程，五问逐条在页面内得答案或命令（详见 141 §七）。**走查出真堵点**：资产↔defect 匹配断链——芳乃/小春 `asset_id` 是中文目录名（千恋万花-朝武芳乃），与拼音 defect 文件名（`fangnai_*`）互不含 → 旧 `asset_id` 匹配永远落空 → 点形变/动作时 3D 静默残留默认 congyu 数据、animdefect 入口 0 条。热修（工具仓 `2db897b`）：模块级 `matchAssetDefect` 改认**指针 GLB 文件名首段**（`fangnai_sym_animated`→`fangnai`，全树 12 资产实测=defect 前缀），rail 形变点击走 `setAsset(dir,'defect')` 自动载本资产数据；修后点形变 `srcsel=defect_fangnai_obj`、动作页 animdefect 85 帧出数。收口：`run.py doctor`（仓库根）+ 回归 17/17 全绿；141 加 §七、README 两行改「已实施」、走查截图 4 张进 `_rigcheck/reports/e4_walkthrough/`（已出库，按 docs/219 料不进库）。
- **全环节（E1–E5）完工**：工具仓 `51d0ca7`→`9179474`→`5faf82e`→`f7f058b`→`8965771`→`2db897b`；主仓 141/142/README 收口。四条病症 P1–P4 全消解，红线①（viewer 不算指标）③（认 raw 指针）④（结构可写、测量不可写）⑤（置灰显示原因不报错）均守住。

## 七、R13 代码设计修复补记（2026-11-30）

E1–E5 解决的是「页面有没有、按钮能不能点」；R13 审的是「页面拿到的数对不对、失配会不会静默、
刷新会不会骗人」。本轮采纳后，正式入口统一为 `python _rigcheck\run.py serve`，服务指纹进 `/api/status`，
`run.py doctor` 增加前端 fetch 端点 ⊆ 后端实现端点的契约检查。

- 资产归属：由 defect JSON 的 `glb/source/blend` 路径段判资产；前端只在同资产内按完整指针 GLB stem 精确匹配。
- 探针匹配：由公共前缀启发式改为 GLB skin ↔ probe armature 精确/近似；全零分不再入选。
- gate：资产指针件 `status.json.gate_mm` 优先，JSON gate 仅对照，来源与差异显式显示。
- status：`known_limits/reasons/versions/deform_summary/anim_summary` 下沉给 `infrastructure/registry/status_scan.py`，服务端不重复测量。
- 刷新/缓存：状态与数据源可就地刷新，⟳ 清缓存；各 B 层页面显示读数拉取时刻。
- 残余：defect/animdefect 平铺覆盖、defect 数据源切换整页重载、部分 `innerHTML` 与 `.onclick` 未收敛。

以上是当前契约；具体 API、缓存时效和证据见 `docs/105` 与 `docs/critiques/README.md`。
