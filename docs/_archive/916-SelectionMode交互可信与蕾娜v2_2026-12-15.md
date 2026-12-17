# 916 · Selection Mode 交互可信与蕾娜 v2（C1/C2）

> 一句话：C1 用 Playwright 真实点击回放把交互层补齐（UI-01…UI-06 + 空白点击 + Review 回归，连续 10 轮稳定），过程中抓到两个真 bug（Shift 被当成减选、测试点被底部按钮遮住）；C2 产出蕾娜 v2 鞋体 Override 1040 面（pending），六视图对照后判定 **needs_review**——不是选区漏选，而是该资产鞋面左右不对称：右脚只有平台鞋底，鞋面只存在于左足。
> 服役：证据
> 来源：`part/part_viewer.py`（只读钩子 + reference/preselect）、`tests/part_viewer/test_selection_interaction.py`、`reports/part/overrides/`
> 状态：C1 通过；C2 未签，`confirmed` 仍为 0

## 一、C1：交互层证据（Playwright + 系统 Chromium）

不用「调 `add_face()`」代替点击，走真实事件链：`mousedown → mousemove → mouseup → pick()`。

固定项：viewport 1280×900、DSF=1、相机点「−Z」视角按钮、夹具坐标由页面自身 `__gsd.pickClient` 网格扫描确定（步长 24px），并排除 `#hud/#modes/#views` 遮挡区。夹具记录源 SHA，SHA 不符直接判夹具过期。

| 用例 | 结果 |
| --- | --- |
| UI-01 单击 A | 选中 = [A] |
| UI-02 Shift 点 B | 选中 = {A,B} |
| UI-03 Alt 点 B | 回到 [A] |
| UI-04 只看选中 | 可见面集 == {A}；还原后 >1 |
| 空白点击 | 选择不变（且面板显式清空） |
| UI-05 Esc | 选择空 + 回到 Review 模式 |
| UI-06 Review 回归 | Review 点击仍出面号，模式不串 |
| 稳定性 | 10 轮连续全通过 |

测试抓到的两个真问题（这就是「不能只测集合逻辑」的价值）：

1. **Shift 被实现成减选**：原代码 `drop = shiftKey || altKey`，Shift 点击等于删面，UI-02 直接失败 → 改成 `drop = altKey`（Shift=加选、Alt=减选），面板提示同步。
2. **点击点落在底部按钮条上**：B 点坐标在 `#modes` 覆盖区，点击被按钮吃掉，选择不变 → 夹具扫描排除三个覆盖层。

## 二、C2：蕾娜 v2 与「不对称鞋面」这一资产事实

v2 文件：`overrides/蕾娜_鞋体_v2_195b4cc9bc84.json`，1040 面（cand_0003 518 + cand_0004 270 + cand_0005 188 + cand_0006 64），hash `f4a8adc44b7f`，`boundary_confidence=pending`、`review_status=needs_review`。

入选/剩余对照（`overrides/蕾娜_v2_入选与剩余_四宫格.png`）：

- **左足**：鞋底 + 鞋帮/面带连续，未见腿部污染。
- **右足**：只有平台鞋底；把「右足 6–45mm 未选面」单独渲染，得到的是脚趾与足背皮肤，不是鞋面。
- 因此这不是选区漏选，而是**生成源本身鞋面左右不对称**：右足赤足踩在平台底上。

推论（必须写进当前判据）：

- 「鞋口」在蕾娜身上**不是一条闭合环**，边界只在左足成立；
- 任何「按高度切一圈」的鞋口算法在这套资产上必然自相矛盾；
- 若追求双足鞋面一致，只能回到资产重生成，不能靠选区补造。

## 三、停止条件命中

按用户 12-15 的停止条件「面集跨越多个结构但没有可解释的边界证据 / 不完整」：v2 标 `needs_review`，不进入签署，也不影响其他对象继续。

## 四、C1/C2 的工程增量

- Viewer 新增 `--reference`（参考叠加，蓝）与 `--preselect`（初始选择，橙），两者都过 `part_override.validate`（SHA/面号不符直接拒），对应「载入 v1 作参考，不视为真值」。
- 新增只读钩子 `window.__gsd = {mode, selection, visibleFaces, project, pickClient, canvasRect}`：无任何改状态入口。
- Override 审查记录单独成文件（`蕾娜_鞋体_v2_审查记录.json`），带 hash、检查项、发现与开放项，不并入 Override 本体。

## 五、未做 / 下一轮

- 芳乃三件、百可花靴口与花瓣、战舰鞋体与飘带：按裁决不抢跑。
- 头部候选重跑（当前仍在 `INVALIDATED_AXIS_ERROR`）。
- INDEX 等并行会话收口后再统一补。