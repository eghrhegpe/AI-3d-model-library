# 姿态列表的纯计算边界：P3 试点的第一步（2026-12-06）

> 一句话：`renderPoseList` 里「排序 / 分档 / 行字段」是纯算术，却混在 innerHTML 与事件绑定之间——改一个阈值就得开浏览器肉眼对齐；把这三件事外移到 `js/pose_rows.js`，阈值边界由 node 单测钉住，DOM 装配原地不动。
> 服役：证据
> 来源：本机实测（`pose_rows.test.mjs` 16 条 + `viewer/viewer_contract_check.py --fixture` 全通过）
> 状态：已落地

## 一、为什么是它（P3 的第一刀）

`docs/773 §三` 给 P3 排的顺序是「先给 app.js 里每个 tab 渲染函数建『输入 status → 输出 DOM 片段』的纯函数边界，抽一个 tab 试点」。试点件要满足三条，`renderPoseList` 都满足：

1. **口径已经在注释里写明但不可执行**：746 说「按 max_mm 降序、显示顺序不改 `data-pose-index`」；分档 `2 / 4 / 8` 与四档底色写在三元链里。这些全是判据，却只能靠读代码确认。
2. **依赖面窄**：只用 `D.poses`、`gate`、`SEV_HEX`、`poseLabel/fmtMm/boneName/esc`——前三个是数据，后四个是 app.js 的文案域，正好可以「纯计算外提、格式化留原地」。
3. **没有既成测试**：`js/` 里 6 个 `.test.mjs` 覆盖 match / multipart_join / outfit_scope / pose_chart / sev / uv_kind，姿态列表是唯一一块「有明确阈值、零单测」的渲染核。

## 二、抽了什么、没抽什么

`js/pose_rows.js`（新，纯函数，不碰 DOM、不读模块外状态）：

- `poseOrder(poses)` → `[{p, i}]`：max_mm 降序，缺值当 0，同值稳定（`i` 始终是 `D.poses` 原始下标）。
- `poseBandIndex(r)` / `poseBandBg(i)`：`2 / 4 / 8` 左闭右开四档 + 四档暗色底（暗色底是主题变体、非 STOPS 派生，仍手写，与原注释一致）。
- `poseRowView(p, gate)`：一行所需的 `ratio / ratioText / bandIndex / bg / over / seamN / topBone`。

留在 `app.js` 的：`document.createElement`、九条属性/`data-*`、`innerHTML` 模板、`onclick`/`onkeydown`、`markSel()`。也就是说 **DOM 契约（`data-testid`、`data-pose-index`、`role=option`、漫游 tabindex）一个字节没动**，改的只是「这些值从哪算出来」。

## 三、等价性怎么证明（三道锁）

1. **单测 16 条**（`js/pose_rows.test.mjs`，`node` 直跑）：降序 + 原始下标 + 同值稳定（`2,0,1`）；边界逐格 `1.99→0 / 2→1 / 3.99→1 / 4→2 / 7.99→2 / 8→3`；正好 `1.0×` 落第 0 档（与三元链 `< 2` 同义）；缺 `seam`/`bones` 给空值而不是 `undefined` 串进文案。
2. **真浏览器契约**：`python3 _rigcheck/viewer/viewer_contract_check.py --fixture` → 全通过（含 24 项页面断言、UV 页 286 个 testid、锐评 412 行）。姿态列表在缺陷页，`vw-pose-item` 与「姿态」相关断言 8 处都在这一跑里。
3. **文案逐字对照**：模板改为 `${row.ratioText}×`、`${row.over} 边`、`${row.seamN}`、`esc(topBone)` 后，输出字符串与改前逐字符一致（`esc(\` · 主骨 …\`)` 的前缀拼接顺序保持原样）。

## 四、下一步与余量

- **下一个试点候选**：`renderStats`（3549 起，纯数字汇总，最像 pose_list）→ 再是 `renderDefectOverview`（1874）。`renderAssetLevel`（1985，约 1000 行）放最后——它同时绑 3D 视口与 URL 状态，边界不在这一层。
- **没动的**：`markSel()`、`selectPose()`、`D` 的加载与缓存；本轮只切计算，不切状态。
- **局限**：只切了「一个 tab 的一块渲染核」，`app.js` 仍有 4008 行、105 个函数；P3 的「js 测试从 6 件到 N 件」只是开了头。若后续把阈值挪进 `configs.js`，`POSE_BAND_EDGES` 应改成引用那处，而不是两边各留一份。
