# GLB 变体进入控制台：`part_peek`/`obj_three` 支持与百可花 v1/v3/v4 实测

> 一句话：**GLB 变体进控制台**：`part_peek`/`obj_three` 纯 stdlib 支持 + `status_scan`/`variant_scan`/`viewer_serve`/变体页接线；百可花 v1/v3/v4 三版 3D/四版同框实测 + 跨源泄漏与取景两修
> 服役：证据
> 来源：本机实跑（8199 GUI 全动线 + 四项回归）
> 状态：12-01 建

**本轮问题（2026-12-01）**：用户下载了百可花 Tripo p2 的 v1/v3/v4 三版智能网格（纯 `.glb`），控制台变体页却提示「该源无 `.obj` 变体（产物是 GLB，不在变体登记口径内）」——GUI 检测器到底能不能正式用于这批 GLB？

**结论**：原来三条链路都只认 OBJ（扫描→登记→API/白名单），现已打通 GLB；三版 GLB 在变体页可登记、可开 3D、可四版同框、可分件预期，且和混元 OBJ 源隔离。GLB 3D 诊断只画几何/连通件/可疑件，不显示 PBR 贴图；贴图交付仍走 S5 的原口径。

## 一、为什么之前看不到 GLB

| 层 | 旧行为 | 后果 |
|---|---|---|
| `status_scan.model_dirs` | 只收 `.obj` | 纯 GLB 生成源的 `model_dirs` 为空，前端无变体可列 |
| `variant_scan` | 只遍历 `objs` | GLB 不生成 `parts.json`，卡片无法显示件数/可疑数 |
| `viewer_serve._partmap` / `_whitelist_obj` | 只收 `objs` | `/api/partmap` 不列 GLB，`/api/obj-three` 拒绝 GLB 路径 |
| `app.js` 变体卡与门控 | `.obj` 文案/占位 | 卡片没有 GLB 入口；纯 GLB 源被判 0 版禁用 |

这是设计而非 bug：`docs/164` 曾明确「纯 GLB 源不在变体登记口径内」。2026-12-01 用户要求正式检验这批 GLB，旧口径按本轮需求反转；实现与读数见下。

## 二、三版 GLB 基线（命令行，不进 GUI）

`glb_gate`（素材口径）：三版全部 PASS（0 WARN / 0 FAIL）。

| 文件 | 三角面 | 顶点 | 骨骼 | UV | `glb_uv_peek` |
|---|---:|---:|---:|---:|---|
| `智能网格/百可花-v1.glb` | 51,037 | 26,220 | 0 | 0 | `BLOCKED [NO_UV]` |
| `智能网格/百可花-v3.glb` | 47,447 | 26,059 | 0 | 0 | `BLOCKED [NO_UV]` |
| `智能网格/百可花-v4.glb` | 49,198 | 26,447 | 0 | 0 | `BLOCKED [NO_UV]` |

共同点：无骨架、无动画、单材质、POSITION+NORMAL，高度约 0.9995 m；`tools/geometry/facing.py` 无骨架判不出，白模朝向用 `tools/geometry/obj_facing.py`（三版判 `front +X`，轴/符号置信度 LOW/MEDIUM）；`rigfit` OK。读数是「白模能否进门」的基线，不等于可交付：零 UV 单网格的下一步是 S4a 网页 Smart UV（Save 后导出 UV-only 件、本地读数过闸）→ 贴图；`602` 闸门的范围是洗白丢 UV 后的本地采样取色。

## 三、实现（工具仓 `rigcheck-tools`）

- `part/part_peek.py` 新增 `load_glb_mesh()`：纯 stdlib，复用 `glbchunk.load/read_accessor/node_world_matrices`；只收 `mode=4` 三角面，多 mesh/primitive 按世界矩阵拼云；sparse POSITION 跳过（与 `glb_gate` 同口径）。`analyze()` 按扩展名分派 `load_mesh()`，OBJ/GLB 同焊接阈值与同指标。
- `tools/part/obj_three.py` 新增 `load_raw_mesh()` 分派；GLB 输出标记 `space='gltf_yup_world'`。schema 与 OBJ 路径完全一致，前端渲染器不需分支。
- `infrastructure/registry/status_scan.py` 的 `model_dirs` 每项新增 `glbs`；同目录同 stem 的 `.obj` 存在时排除同名 `.glb`，避免一份变体重复登记。
- `variant/variant_scan.py` 遍历 `objs + glbs`，汇总新增 `glbs` 计数；GLB 进 `reports/part/<资产>/<件名>_parts.json`。
- `viewer/viewer_serve.py`：`_partmap` 合并 `objs + glbs` 并带 `format` 字段；`_whitelist_obj` 接受两者；`/api/render-variant` 对 GLB 返回 400 + 提示「直接看变体页 3D 诊断」。
- `defect_viewer/app.js`：GLB 卡片用 🧊 占位与「点卡片看 3D 诊断」；门控文案改为「无变体读数（先跑 variant_scan）」；`ensureVariant3D`/`toggleQuad` 按 `curGen` 过滤，切生成源时释放旧四象限并按新源重建。
- 4模同框相机距离 2.9 → 3.75（`camera.position.set(2.2,.55,3.0)`）：2.9 时单位半径人体会贴满单元格，头顶/裙摆被四象限边界裁掉；3.75 约 65% 格高，全身可见。

## 四、GUI 实测（127.0.0.1:8199 临时服务）

- **变体概览**：tripo3d-p2 源列出 4 张 GLB 卡（v1/v3/v4/贴图 v2），读数分别为 `件134 可疑25 26,220v 51,037f` / `件140 可疑67 26,059v 47,447f` / `件105 可疑54 26,447v 49,198f` / `件119 可疑49 65,675v 48,635f`；卡片标 🧊「不走 Blender 分色渲染」。
- **3D 单版**：v1 摘要 `件134 · 可疑25 · 焊后块134 · 顶点26,220 · 面朝 +X（轴 LOW·符号 MEDIUM）`，three.js 画布正常出模；v3/v4/贴图 v2 逐一切换均正常；贴图 v2 显示诊断分色而非贴图（预期，见边界）。
- **4模同框**：四版并排，标签与件数/可疑数齐全；切换生成源到混元后，旧 tripo GLB 场景不再滞留，按混元 2 版重建（修复前会留着旧四版并放大裁切）；切回 tripo 重建 4 版。
- **数据表/分件预期**：矩阵列为 4 个 GLB 变体，格值为 part_peek 现成可疑占比；分件预期首行 v1 `v=26,220 f=51,037 焊后 0.1mm 后 134 块`，逐件表可读。
- **素材页**：`.work/` 四张视图已搬入 `和服/参考图/views/`（`百可花-mv-正面/侧面/背面.png`、`百可花-T姿态-正面.png`）；前三个 mv 图被推测槽位识别并在页面显示（`naturalWidth>0`，6 张图 0 碎链）。T 姿槽位仍按 `百可花-T姿态-三视图.png` 命名匹配，单张 T 姿正面图只存在于磁盘，不单独占槽（素材页启发式见 `docs/138`）。
- **跨源检查**：生成源下拉切「混元3d-3.0」时变体卡只剩 2 个 OBJ；切回 tripo 恢复 4 个 GLB。修复点：`ensureVariant3D`/`toggleQuad` 的 `curGen` 过滤 + 源切换时的旧场景释放。

## 五、回归与证据

| 检查 | 结果 |
|---|---|
| `python _rigcheck/variant/variant_scan.py --asset 闪耀星骑士-百可花 --force` | parts=6（glb=4）、diffs=1、uv=0、skip=0 |
| `node --check _rigcheck/defect_viewer/app.js` | OK |
| `python _rigcheck/run.py doctor` | `viewer_js_syntax` 0 失败、`viewer_ai_contract` ✅、`viewer_a11y_contract` ✅；总体红为既有 docslint/toollint（`.work` 脚本与 docs 工作引用），非本轮改动 |
| `python _rigcheck/viewer/viewer_contract_check.py --serve-port 8199`（默认丛雨） | ✅ 全通过（含 UV 页三问块与点行切换、锐评台账） |
| `python _rigcheck/viewer/viewer_a11y_check.py --asset 永不枯萎的世界与终焉之花-莲 --serve-port 8199` | ✅ 全通过 |
| `python _rigcheck/tools/gate/v3d_check.py --asset 千恋万花-丛雨 --serve-port 8199` | PASS |
| `python _rigcheck/tools/gate/vmode_check.py --asset 千恋万花-丛雨 --serve-port 8199` | PASS |
| `python _rigcheck/tools/gate/vtabs_config_check.py --serve-port 8199` | PASS（D 用例已从「纯 GLB 源禁用」反转为「GLB 源 4 卡启用」） |
| `python _rigcheck/tools/part/parts_tab_check.py --asset 闪耀星骑士-百可花 --serve-port 8199` | PASS |
| `python _rigcheck/tools/gate/tab_insights_check.py --asset 闪耀星骑士-百可花 --serve-port 8199` | 3/5；A/B 红是 S1 无 `asset.json` 指针件，预算汇总条无数据，属资产阶段不适用，不是本轮回归 |

证据截图：`_rigcheck/reports/baihua_glb_variant_cards.png`（已出库，按 docs/219 料不进库）、`_rigcheck/reports/baihua_glb_3d_v1.png`（已出库，按 docs/219 料不进库）、`_rigcheck/reports/baihua_glb_quad_fixed.png`（已出库，按 docs/219 料不进库）、`_rigcheck/reports/baihua_refimg_views.png`（已出库，按 docs/219 料不进库）。

## 六、边界与下一步

- **GLB 3D 诊断不含贴图**：`obj_three` 只输出几何 + 按 part_peek suspect/连通件着色；带贴图的 v2 GLB 也显示诊断色。要看贴图/UV 仍走 `glb_uv_peek`/UV 页；S5 交付口径不变。
- **零 UV 读数只说明这三份 GLB 当前未带 UV**：三版 `glb_uv_peek` 全 `BLOCKED [NO_UV]`；**S4a 可对单网格网页重展 UV**（Save 后导出 UV-only GLB/OBJ 才带当前布局；未 Save 导出带上次已保存/导入默认 UV），本轮未跑。GUI 检查解决「能不能看/诊断」，不替代 UV 闸；拆分件不展 UV、直接贴图（`docs/730`）。
- **旧口径文档同步**：`docs/164` 的「纯 GLB 源禁分件预期」、`docs/159` 的「变体登记只认 obj」均在本轮被推翻，已在原文加「2026-12-01 起见 `704`」注记；`docs/164` 的 `vtabs_config_check` D 用例同步反转。
- 三版 GLB 仍是素材（`[素材]` 不计结构判定），未进 `asset.json`、未绑定；下一阶段仍按 `说明.md` 的 S2 入口走（首选混元 v2 OBJ 或先对 GLB 做 `rigfit` 预检）。

## 七、补：切源/换资产 3D 串数据修复（2026-12-01）

- **现象**：变体 3D tab 上切生成源（或换资产）后，`_vActiveObj` 仍是旧源/旧资产的 obj 名；`setVariantTab('3d')` 的恢复路径拿它 + 新 `dir` 重开 `/api/obj-three`，造成「下拉/URL 显示新源、视口仍渲旧源模型」。
- **修法**（`defect_viewer/app.js`）：gen change 与 `setAsset` 两处清空 `_vActiveObj`；gen change 若当前在单版 3D，`renderVariant` 完成后主动 `ensureVariant3D()` 按新源重建（旧场景不会自动重铺）。
- **验证**：`dimension_check` 9/9 PASS（含此前两条过期断言已改：丛雨现有 2 生成源、tripo 已登记 GLB，不再是「单源/无 .obj 变体」）；`vtabs_config_check` 对已在跑的 8199 PASS。
- `贴图/百可花-v2-拆件-贴图-动作.glb` 确认为 tripo 源真实文件（16.2 MB，`status.json` 已登记），`gen=tripo3d-p2` 配该 `data` 合法，非跨源串数据。

## 八、v1/v3/v4 要不要局部重绘（2026-12-01 复核）

**结论：三版都不需要局部重绘；非流形也不是重生成理由。** v1/v3/v4 是 Tripo p2 的纯 GLB 白模变体，视觉上都是完整角色；它们没有缺肢、缺件、背面空白等「必须回生成端补件」的问题。S2 绑定入口仍按 `说明.md` 用混元 v2 OBJ（自带 UV+PBR、1 连通块 / 0 边界 / 0 非流形），三版 Tripo 只作对照，不承担交付。

| 判据 | v1 | v3 | v4 | 含义 |
|---|---:|---:|---:|---|
| `part_peek` 非流形（按面角计） | 676 | 695 | 1,196 | 这不是唯一边数；GUI 的 `非流形` 列就是这口径 |
| Blender 焊后唯一边数（`link_faces>2`） | **204** | **212** | **377** | `docs/400` 实测 250–879 条仍可绑；`docs/118` 本地删 813 个非流形面即可恢复热权重 |
| 边界边 | 1,248 | 4,686 | 4,016 | 多为独立薄片/开壳，未必缺面；目检见渲染 |
| 视觉完整性（front/right/back） | 完整 | 完整 | 完整 | `_rigcheck/reports/shots_baihua_v{1,3,4}/mr/` |

- **GUI 数字可信，旧建议文案不可全信**：`part_peek` 的件数/边界/非流形与 Blender 复算一致（件数 134/140/105，边界差 ≤2）；旧版「可疑件 → 送生成端局部重建」把「非流形」「小件开壳」都算成需要回炉，已在本轮改成「处置候选 ≠ 必须重生成」，小件碎/开壳先目检。
- **回生成端的条件**：缺顶点（手指/发丝/眼部）、缺件/背面空白、要生成端 PBR 图（`602`/`603`）。零 UV 由 S4a 网页 Smart UV（Save 后导出带 UV 件）+ S5a 贴图处理；拆分件直接 S5a。本资产权威源已有混元 v2，无需重跑 Tripo。
- **非流形不是闸门**：四条交付闸门是结构/绑定/形变/动作；`docs/400` 实测数百条非流形仍可绑（250–879），本件唯一边数 204–377 更少；`docs/118` 的本地删面法可处理。把 `part_peek` 的面角计数当「唯一边数」会高估 3.2–3.3 倍（676/204、695/212、1196/377）。
