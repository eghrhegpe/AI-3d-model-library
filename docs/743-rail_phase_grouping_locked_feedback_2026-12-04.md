# 743 · 阶段轴分组标签 + 灰牌点击反馈（生成侧/绑定侧分界可见化）

> 一句话：rail 八个平级 tab 扫过难辨前后半场、灰牌被原生 `disabled` 吞掉点击零反馈——加「生成侧 S0–S3.5 / 绑定侧 S4–S6」分组标签立分界，灰牌改 `aria-disabled`+`.locked` 门控、点击/回车 toast 出灰因+解锁命令；**否决「生成/绑定双 tab」方案**（S3.5 桥页无法归组、阶段指针按服装层可同时在两段干活、`docs/161` 刚把子页从阶段轴收回）。
> 服役：现役
> 来源：用户锐评对话（2026-12-04，magpie/autoclaw）；`docs/149` §一闸门分类表；`docs/195`/`docs/210` 门控认读数不认指针；`docs/161` 导航收缩先例；`docs/163` 改名+副标题治「看不懂」先例；R12-F2 灰牌带解锁命令决定
> 状态：12-04 建

## 一、问题（用户锐评原话的转译）

1. 「生成段 / 绑定段的列表是不是 tab 切换的」——**不是**。控制台只有一条左栏 `#rail`，8 个平级 tab（`PANESET`，configs.js），顺序即阶段轴。阶段归属只靠按钮右下角 `nav-stage` 小字，一屏扫过不建立「我在前半场还是后半场」。
2. 「用户不会在生成段看到绑定段的侧栏吧」——**会看到，但置灰**。`applyGating()` 按 `STAGE_MIN` 置灰+tooltip 写解锁命令（R12-F2）。但灰牌用原生 `disabled`：点击被浏览器整个吞掉，解锁命令只活在 hover tooltip——「点了没反应」正是卡点的第一反馈形态（变体页 224 行同款教训在案）。

## 二、决定：单轴 + 分组标签 + 灰牌反馈；否决双 tab

**为什么否决双 tab（生成段列表/绑定段列表二分切换）**：

- **S3.5 没法归组**：UV/贴图页是「绑骨前的桥」（`docs/195`/`docs/210` 门控语义特意从阶段指针改成「有没有读数」）——团队一直在淡化「阶段」作为 UI 一等概念，双 tab 把它重新立起来，且边界正好卡在最难归组的桥页上。
- **阶段指针按服装层**（`files.outfits.<服装>.stage`）：多服饰资产可 A 套在 S2 生成、B 套在 S4 绑定，同一资产同时在两「段」干活；双 tab 强迫来回切模式，单轴+顶栏服装选择器天然支持穿插。
- **跨段面太多**：概览「下一步命令」经常一句话跨生成→绑定边界；台账页进门分析（生成侧）与形变台账（绑定侧）同页。
- **导航刚收缩过**：`docs/161` 把「分件预期」从阶段轴搬回变体页做子 tab——rail 刚瘦身，再加一层模式切换是反向操作。用户看不懂的历史解法是 `docs/163` 式改名+副标题，不是重构导航。

**为什么「不隐藏、只置灰」保留**：切换制引入「我在哪套里」的迷失成本，砍掉「下一步是什么」的可发现性；灰牌+解锁命令贴合控制台自陈定位（「闸门后质检视角」，index.html 台账页）。

## 三、改动清单（全部在 `_rigcheck/defect_viewer/`）

| 文件 | 改动 |
|---|---|
| `index.html` | rail 三个分组标签：`vw-rail-group-gen`（生成侧 · S0–S3.5）、`vw-rail-group-bind`（绑定侧 · S4–S6）、`vw-rail-group-data`（数据）；原「工作流」标签被前者取代 |
| `viewer.css` | `.nav-label.secondary` 加 `border-top` 分隔线；分组标签着色 `#67c8dc`；灰态 `:disabled` 改 `.locked`（含 `cursor:not-allowed` 与 hover 反馈） |
| `app.js` | `applyGating()`：灰态改 `aria-disabled="true"`+`.locked`+`dataset.locktip`，不再用原生 `disabled`（原生会把 click 整个吞掉）；rail 点击 handler 首行：`locktip` 存在即 `toast('⛔ ' + locktip)` 并 return，不切页 |
| `contract.json` | static 段登记三个新 testid（`viewer_ai_contract` 规则 3：DOM 出现未登记即判红「清单漂移」） |

语义保持：深链 `?tab=` 不经点击 handler，灰态深链仍可直达（原语义不变）；无资产时 rail 不锁（原语义不变）；方向键漫游只走 `button[data-tab]`，分组标签是 div 不参与；a11y 检查对 rail 无 `disabled` 断言（其对 `.vtabs` 的断言不受影响）。

## 四、验证

- `run.py doctor .`：`viewer_ai_contract` / `viewer_a11y_contract` / `viewer_js_syntax` 绿（ARIA/CSS 底座/键盘对齐清单）。
- 残留红项（与本次改动无关）：`status` 红在「战舰少女-独角兽交付缺盘」（跨机已知态，字节挂 Release）；`table` 红是 critique 生成块过期，随本篇落库一并 `table --write` 回填。

## 五、没做与理由

- **没把阶段分组做成可折叠**：8 个按钮一屏放得下，折叠是负收益。
- **没动 `STAGE_MIN` 三种门控口径**（defect 认 GLB 存在、uv/texture 认读数、variant/anim 认指针）：历史演进各有实证（`docs/195`/`docs/210`），rail 上 tooltip 已解释差异。
- **没给灰态深链加拦**：深链是脚本/自动化通道（`docs/152` 契约），拦截属于另一步；页内空态自会给补跑命令。
