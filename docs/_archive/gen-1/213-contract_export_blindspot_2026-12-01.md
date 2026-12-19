# 213 · 镜像闸的盲区：契约没导出的判据值，前端只能手抄（2026-12-01）

> 一句话：**镜像闸为什么抓不到手抄**：`app.js` 的 `UV_GATE_ISLAND=200` / 裸 `80000` / `60` 一路绿，根因是生成件**没导出**这三个值（前端无从 import）+ 守卫按固定名字白名单只扫 `configs.js`。修法按序三步：补 `BONES_MIN` 源 → 契约扩到 12 项 → 守卫改「名字形状 + 值锁」并逐个传文件；`200` 不做值锁是实测 7 处命中有 3 处无关。含反证自测与「打印写死 8 个」假话的清理
> 服役：证据
> 来源：反证塞回手抄必红 + toollint 12 项绿 + js-syntax 7 源 + 真浏览器 UV 页 238 testid 缺[]
> 状态：12-01 建

## 一、问题：闸门是绿的，因为盲区正好罩住要查的东西

`toollint/uv-mirror` 与 `flag-spec-mirror` 长期全绿，而 `defect_viewer/app.js` 里同时存在

- `const UV_GATE_ISLAND = 200;`（后端单源 `rigcheck_util.UV_ISLAND_GATE` 早已在）
- 裸 `80000` × 2（后端 `BUDGET_TIERS["pc"]["tri"]`）
- 裸 `60` / 文案「目标 150」× 2（**后端此前根本没有这个单源**）

三条都不是「闸门口子漏了一次」，而是**结构上抓不到**，两处盲区叠在一起：

1. **生成件没导出**：`render_viewer_contract()` 只发 UV 三阈值 / 面骨比三档 / BAND_* / FLAG_SPEC。
   `UV_ISLAND_GATE`、`BUDGET_TIERS`、`GATE_HEIGHT_RATIO` 不在里面——前端**无从 import**，
   手抄是唯一可写的形态。指望前端「改成 import」之前，得先把源导出去。
2. **守卫按名字写死 + 只扫一个文件**：`_viewer_duplicate_guards()` 的名字表是固定 8 元组，
   且调用方只喂 `configs.js`。换个名字（`UV_GATE_ISLAND`）、换个文件（`app.js`），
   同值同含义的抄写就一路绿。

> 复盘要点：**「检查通过」不等于「检查覆盖了」**。一道按名字白名单工作的镜像闸，
> 天然看不见白名单外的别名——这正是 `AGENTS` 里「认指纹不认文件名」同一条教训的镜像版。

## 二、修法（三步，顺序不能倒）

| 步 | 落点 | 内容 |
|---|---|---|
| ① 补源 | `rigcheck_util.py` | 新增 `BONES_MIN = 60`（合规下限），与 `BUDGET_TIERS[*].bones`（档位**目标**）分开——原先两个数混在文案里，run.py 的提示、rigfit 的预测档、前端徽标各抄一份 |
| ② 导出 | `toollint.render_viewer_contract()` | 生成件从 8 项扩到 **12 项**：`UV_ISLAND_GATE` / `GATE_HEIGHT_RATIO`（按 float 比，别按 int 截断）/ `BONES_MIN` / `BUDGET_TIERS`（按 JSON 原文逐字比） |
| ③ 换锁法 | `toollint._viewer_duplicate_guards()` | 两条通用规则取代名字白名单：**名字形状**（声明名含 `GATE`/`ISLAND`/`BONES_MIN`/`BUDGET`/`RATIO_BAND` 且右边是数字字面量 → 红）+ **值锁**（只对实测无误伤的裸值开：`80000`、`80,000`）；调用方逐个传文件，扫 `app.js` / `configs.js` / `util.js` / `index.html` |

前端接入链按既有范式走：`readout_contract.js` →（import + re-export）→ `configs.js` →（import）→ `app.js`。
`app.js` 的 `UV_GATE_ISLAND` 声明删除，改直接用导入名；预算块新增
`const PC_TRI = BUDGET_TIERS.pc.tri, PC_BONES = BUDGET_TIERS.pc.bones;`，
显示文案里的 `80,000` / `60` / `150` 一并改成模板取值——**判据与它的显示串同源**，
否则改了档位，红字判负却写着旧数，比手抄更坏。

## 三、为什么不对 `200` 做值锁（实测过再定锁法）

`app.js` 里 `\b200\b` 命中 7 处，其中 3 处与岛数无关：`D.top_seam ?? 200`（导出条数默认）、
`5,200 条`（说明文案）、注释里的岛数对照。`index.html` 另有 `maxlength="200"`。
按值锁会误伤一片，于是 `200` 走**名字形状**抓（`UV_GATE_ISLAND` 这种声明名），
`80000` 走**值锁**（全库仅 2 处、都是判据）。锁法由数据的噪声决定，不由对称性决定。

## 四、反证与验证

- **反证**（绿不等于有效）：把 `const UV_GATE_ISLAND = 200; if (tri > 80000) …` 塞回守卫，
  命中 3 条（`app.js.UV_GATE_ISLAND` + 两处裸值）——闸门确实会红。
- `toollint`：`uv-mirror：12 个镜像值一致`、`flag-spec-mirror：5 条类别一致`，退出码 0。
  顺带修掉一条**假话**：该闸打印原先写死「8 个镜像值」，扩容两次后从未更新；
  现由 `_uv_mirror_items()` 的长度算出，比对清单与打印数量同源。
- `toollint/js-syntax`：7 个 JS 源、ESM check 失败 0（`node --check` 按 CommonJS 解析抓不到 ESM 重复绑定，
  故走 `run.py` 的 `viewer_js_syntax`，见 `docs/147` §五 B12）。
- **真浏览器**（`viewer/viewer_contract_check.py`，8123 在版服务）：defect 页 testid 齐全、
  UV 页 **238 个 testid 缺 []**、岛分色图 `naturalWidth>0`、点表行切换选中读数——
  证明 import 链在运行时真链接成功（ESM 少一个导出 = 整模块中断且无报错，静态查不出）。
- 残留红项：贴图页 `vw-tex-*` 缺 5 个 testid + 0 行。属**数据性缺失**，非本轮改动——
  `reports/texture/` 目前只有 `千恋万花-鞍马小春` 一份读数（该目录为 12-01 当时的清理前快照，已随 219 清理、不再在库），被检资产没有贴图读数则该面板本就不渲染
  （`docs/212` 落地时只登记了小春）。校验器应「无读数即跳过」，余项开下一轮。

## 五、后端顺手收的三处

| 位置 | 原状 | 现状 |
|---|---|---|
| `tools/rig/rigfit.py` ②面骨比 | `bl = (bones,) if bones else (150, 60)`、`tri / (bones or 60)` | `(BUDGET_TIERS["pc"]["bones"], BONES_MIN)` / `bones or BONES_MIN` |
| `tools/rig/rigfit.py` 动作文案 | `">10,000 绑不动"` / `">2,000 硬分段必现"` | 从 `RATIO_BAND_HARD_SPLIT` / `_DOABLE` 模板取 |
| `run.py budget` 提示与 `--bones` help | 「pc=150」「≥60」「≤500/2,000/10,000」 | 全部由常量插值 |
| `tools/asset/intake_watch.py:87` | 条件用 `UV_ISLAND_GATE`、文案写死 `> 200` | 文案同插值 |

## 六、残留与边界（有意不做）

- `index.html:296` 的「gate = 身高 × 0.9%」「UV 岛 > 200」是纯说明文字，无判定逻辑，
  未纳入值锁（`0.9%` 是百分数形态，和 `GATE_HEIGHT_RATIO=0.009` 不同形，锁它需先定文案口径）。
- `configs.js` 的 `code: 0 / 6 / 7` 是显示码，`FLAG_STYLE` 按 code 合并色——属显示域，
  不并进判据镜像闸（`docs/211` 已定这条分界）。
- `run.py:91` 的「73 骨 Rigify 件照样 PASS_WITH_LIMITS」是某件资产的实测事实，不是阈值，保留手写。
- 本轮未做、已确认要做的下一片：13 份 CDP 样板抽 `tools/viewer/cdp_harness.py`（同构度已实测：
  差异只有 timeout 2/3 与 a11y 的 window-size）。

## 七、`说明.md` 的手写统计：不加 fact，改标时态（同轮收）

文档层审查报「`说明.md` 里 `table --write` 刷不到的统计行」四处。回现场对一遍，**四处都不是现值镜像**：

| 位置 | 内容 | 判定 |
|---|---|---|
| `朝武芳乃/说明.md:33`、`马庭芦花/说明.md:37` | 「47,783–52,334 三角 / 按 60 骨 ≈872」 | 是**生成阶段四版**的预算快照（60 骨是当时预估骨架规模）。首行机读现状早就是 48,512 / 73 骨 / 665 |
| `百可花/说明.md:15-17` | 逐版 面数/连通块/UV 岛/texel | 进门体检那一轮，源在 `reports/part/`、`reports/uv/` |
| `蕾娜/说明.md:27-32` | 同上 + 「pc 80k / @150骨=399」 | 同上；档位数字现另有单源 |

所以**不该把它们包成 fact**：`FACT_FIELDS` 只有 `tri/joints/status/glb/blend/known_limits_n/morph/face_ratio`
（`infrastructure/docs/docgen.py:414`），既没有区间值也没有 UV 值——包了就是把「一个变体的区间」谎称成「指针件单值」。
改法是就地补一行**时态与来源**：说清这是哪一轮的快照、源在哪个读数目录、`table --write` 不回填、
现值认首行机读现状。四处已加。

审查报的第五处（「静羽 说明.md:70/92 的 13,116 / 16,995」）**归属记错**：那两个数在
`闪耀星骑士-百可花/说明.md`，静羽目录 grep 零命中——又一次印证「子代理给的路径是写作快照」。

## 八、续片（2026-12-02）：判据码表与 REV 也进契约——`toollint/uv-code-tables`

同一盲区在「字符串判据码」上复发且更隐蔽：UV/贴图三问的 code 集合只活在探针的 if/else 里，
前端手抄三处（`configs.js` 的 `UV_DISPOSE`/`UV_CODE_CLASS` 键表 + `app.js` 的两条 REV 字面量），
闸门按名字白名单一条都抓不到。实证三个：

| 手抄点 | 分叉现状 | 收口 |
|---|---|---|
| `app.js` `UV_REV_EXPECT='2026-12-01b'` / `TEX_REV_EXPECT='2026-12-01a'` | 探针升 REV 不重生成契约 → 页面静默误报/漏报「rev 不符」 | 契约导出 `UV_REV`/`TEX_REV`（AST 读探针源码 `REV=` 行），app.js 改引用；值锁 `const (UV|TEX)_REV_EXPECT = '…'` 防裸字面量复发 |
| `UV_CODE_CLASS` 的 `SPREAD` 键 | 探针 2026-12-01b 起不再发该码（`glb/glb_uv_peek.py:222` 注释：极差只作观感轨说明、故意不进判词排序）——死键留了一个版本周期 | 已删；键表由新闸按探针码表比对 |
| `app.js` 两处 `|| DISPOSE.OK` 退档 + `'#ff7bd5'` 顶档色 ×2 | 探针加新码而前端忘补 → 红线渲染成「本轨无红线，不必动」（比报错更坏）；顶档色与 `STOPS`/图例的 `#c81e6e` 分叉，同一条数据热力条与文字表两种颜色 | `uvDispose`/`texDispose` helper 显式警示未知码；`SEV_HEX` 由 `STOPS` 派生（姿态行暗色底是主题变体，非派生值，保留手写并注） |

机制：`toollint._peek_codes()` 用 AST 收集两个探针脚本源码里的大写蛇形字符串字面量
（剔除 glTF 语义名 `POSITION`/`TEXCOORD_0`），**读源文本不 import 探针**（lint 必须秒级零副作用）；
`render_viewer_contract()` 导出 `UV_CODES`(11)/`TEX_CODES`(7)/`UV_REV`/`TEX_REV`；
新闸 `check_uv_code_tables()` 双端比对——契约 vs 探针（新鲜度）+ `configs.js` 四张表键集 vs 契约（完备性）。
**显式豁免一条**：`UV_DISPOSE = UV_CODES − {PASS}`（PASS 只在 verdict 出现、从不作轨内 code），
豁免写死在闸里，不靠「表少一键正好对」的巧合。

验证：三向故障注入必红（契约删码 / REV 过期 / configs 多死键）、还原全绿；
`toollint/uv-code-tables：UV 11 码 / TEX 7 码 / 两 REV 同源`；doctor 全绿（含 `viewer_js_syntax`）。
工具仓提交：Python 侧 collectors+闸被并行会话 `40633ba` 的 `git add -A` 卷入，前端与生成件在 `75441a2`。
