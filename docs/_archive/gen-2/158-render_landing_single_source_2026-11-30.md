# 158 · 渲染落点规范与单一事实源（2026-11-30）

> 一句话：**渲染落点规范 + 单一事实源**：S0–S6 一阶段一域；`status_scan` 生成 `renders` 清单（role=cover/design_basis 等）下发，封面主图翻成 S1 分色 3D、立绘降角标；S4/S5 只登记既有读数不新渲图
> 服役：证据
> 来源：本机实跑（CDP 两截图 + 契约闸 + 变体回归 PASS）
> 状态：11-30

## 缘起

用户指出 3D 资产封面用竖版立绘「文不对题」，并进一步要求：先规范各阶段的渲染落点，
再规划界面。查证发现根子不在封面选型，而在**落点没有统一骨架**：

- 产出散三处：资产目录 `refs/` + `基准立绘/`、`reports/shots_*`、`reports/<资产>_parts/`；
  `tools/part/obj_three.py`/`part/part_peek.py` 只出 JSON 不出图（`viewer/viewer_serve.py:550-561`、`run.py:642`）。
- 消费分三套：封面取 `a.art` 回退三视图 grid（`app.js:198-204`）、分色取 `pngs[0]`、
  参考图取 `it.url`；无统一路径函数，全靠硬编码。
- 文档只约定三处：封面显设计意图（`140:161-168`）、形变读数目录（`105:32-36`）、
  分色图 meta 关联（`142`，缺图不猜名）。S4 动作明确「无落点」（`140:97`、`153:47`），
  S5 UV 只有读数目录、没有预览图约定。

封面错配是这套无序的结果，不是独立 bug：规范里根本没给「3D 资产封面」留位置。

## 规范骨架：一个阶段一个域 + 一张统一清单

| 阶段 | 规范落点 | 登记内容 | 消费入口 |
|---|---|---|---|
| S0 素材 | `refs/` + `基准立绘/` | 立绘·四视图·线稿（设计意图） | 封面角标 `design_basis` |
| S1 变体 | `reports/<资产>_parts/` | part_color 分色 front/q34/right/back + meta | 封面主图 `cover`、变体页、分件页 |
| S1–S2 分件 | `reports/part/<资产>/` | `*_parts.json` | 分件页 |
| S2–S3 形变 | `reports/defect/<资产>/` | `defect_*.json` + 超线边 | 形变页 |
| S4 动作 | 无独立落点（不改） | 逐帧读数在 `anim_summary`；序列帧在 `reports/anim_video/`（已出库，按 docs/219 料不进库）（非「最坏形变专图」） | 动作页 |
| S5 贴图 | `reports/uv/<资产>/` | `*_uv.json`；预览为运行时 canvas 绘制，无 PNG | 贴图页 |
| S6 出库 | 资产目录内 | 交付 GLB，不走 reports | 台账指针 |

**红线**：S4/S5 只登记既有产物，缺就留空 + `note`，**不新渲图、不新增探针指标**
（viewer 只组装既有读数，`141` 红线① / `153` 红线①）。

## 单一事实源实现

`status_scan._renders_for()`（`_rigcheck/infrastructure/registry/status_scan.py:216` 起）按上表扫磁盘，
在 `scan_asset()` 的 `rec` 里生成 `renders` 数组，随 `run.py status` 落进
`reports/status.json`，再经 `/api/status` 原样下发（`viewer/viewer_serve.py` 不额外注入该字段）。

每项 schema：`{stage, role, label, path, url, available, note}`
- `path` = 仓库根相对正斜杠；`url` = `/` 前缀供浏览器直取；两者皆空 = 无资源，附 `note` 说明。
- `role=cover` → S1 分色 front（封面主图）；`role=design_basis` → S0 立绘（设计基准角标）。
- `cover` 额外带 `views[]`（各视角 `tag/view/path`），供变体/分件页取图，避免再猜文件名。
- 匹配一律**严格目录名**（AGENTS「目录即归属」），不复用前端 `asset_id` token 模糊匹配
  ——后者在 `shots_congyu_sym_animated` 这类非全名目录上会跨资产误关联。

前端消费（`defect_viewer/app.js`）：
- 新增 `renderOf(a, role)` / `imgTag()`，`assetVisual()` 主图读 `cover`，缺失才退回旧立绘/三视图。
- hero 主图 = 3D 分色，右上加「设计基准」小角标（立绘）——一眼分清「当前资产」vs「设计意图」。
- 台账卡缩略图同读 `cover`（点图跳变体页），无分色图的资产自动退回立绘/三视图。

## 封面裁定翻转（需用户拍板项，已确认）

`140:161` 旧权威口径「封面显设计意图（立绘）而非产出」**在此翻转**为：
主图显当前 3D 状态（S1 分色 front），立绘降为设计基准角标。理由：这是 3D 资产控制台，
封面该代表资产本身；设计基准仍需可见但不该独占主视觉。旧口径对 S0 素材页仍有效——
素材页按设计意图审查立绘/四视图/线稿，只是不再占用全局封面。

## 验证

`tools/viewer/render_registry_check.py`（CDP 端到端，`VERDICT: PASS`）：
- API 下发 7 条 renders，`cover`/`design_basis` 均在；
- 封面 `mainSrc` 与清单 `cover.url` 完全一致且为 `_parts/..._front.png`；
- 角标显示立绘且标注「设计基准」；台账缩略图跟随 cover，且有分色图的卡片点图跳变体页；
- `__vlog()` 无错误；截图 `render_registry_{hero,ledger}.png`。

回归：变体端到端 `variant/variant_redesign_check.py` PASS；前后端契约 0、AI 操作契约 0、
`node --check` / `py_compile` 通过。a11y 12/13，唯一失败是既有 skip link `offscreen` flaky
（本轮未碰 `index.html:28-30,391` 的 skip link）。

## 已知边界

- `renders` 是**展示层清单**，不是质量指标；颜色/图取自既有 part_color 与探针读数，零新增计算。
- S4 未建独立落点目录（沿用 `140:97` / `153:47` 裁定）；若将来要「最坏形变专图」需另开探针层改动。
- S5 UV 预览仍是运行时 canvas，清单只登记 JSON 读数，不伪造 PNG 路径。
- `reports/status.json` 是 `run.py status` 生成物，随服务刷新，不手工编辑。
