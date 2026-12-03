# 138 · 资产素材存储 v2：服装层 + 参考图槽位目录 + refs 权威登记（2026-11-29）

> 一句话：资产素材存储 v2：服装层 + 参考图槽位 + refs 登记三层（丛雨试点全槽命中）
> 服役：现役
> 来源：本机实跑（丛雨试点 + 回归网 13/13）
> 状态：11-29

**触发**：用户裁定「我们的存放确实离谱，重新设计素材存储」。直接病灶：参考图散在
`*-三视图/`、`各立绘原图/`、`.work/` 三处，命名各搞一套；layout 闸门 54 条「无法识别视角」
软项（v2 开工前全树实跑口径；当天上午 REF_TOKENS 词表修补后收敛到 1 条——芦花
`Transform_this_anime_character…`，仍靠文件名猜，v2 后由 refs 登记彻底消解）全是
**按文件名猜**的固有缺陷；Tripo 输入需要「前/左/右/后」四张明确视角图，控制台参考图页
无权威可认。本件页面（`refimg` pane）自 105b 起承担存放职责，权威层必须先于代码层定下来。

## 一、行业对照结论（两个深挖 + 检索）

| 同行 | 做法 | 可借 | 不借 |
|---|---|---|---|
| **Charakuru**（`projects/{uuid}/`） | 固定子目录 schema：`work/tripo/{head,body}/` 四方向图**按路径找图不按文件名**；`character.json` + `image_manifest.json` git 跟踪，角色→图绑定落盘 | 目录即权威（固定槽位名，代码零猜测）；登记层与磁盘解耦 | UUID 命名；「多服装 = 多 project」——我们是一个资产目录多服装双轨 |
| **Blender Studio**（`pro/assets/char/{char}/{type}-{charname}-{task}.blend`） | 角色平铺目录 + 类型前缀命名 | 平铺根（角色是一级目录，工具链发现成本最低） | 类型前缀编码进文件名（与「目录即权威」重复） |
| 通用游戏资产（`Character/Ref\|Model\|Textures\|…`） | 功能分区子目录 | 功能分区语义（参考图/模型/交付分开住） | — |

收敛解法：**目录即权威（Charakuru 式固定槽位）+ refs 登记层兜底（解耦图在哪）**，
平铺根保持工具链发现逻辑不动（`status_scan._is_asset_dir` 认一级目录名，拆两层全链路重写，否决）。

## 二、v2 目录形状

```
千恋万花-丛雨/                    # 资产根 = 角色层（平铺，发现逻辑全不动）
├─ asset.json / 说明.md           # 不动
├─ 常服/                         # 服装层（多服装资产新增；单服装存量豁免）
│  ├─ 参考图/                    # 槽位目录 = 权威层（代码按路径找图不猜名）
│  │  ├─ 原始立绘/<名>.png        # 设定基准图（refs.outfits.<服装>.character_art 指向）
│  │  ├─ views/front.png · left.png · right.png · back.png · tpose.png   # 固定文件名 = Tripo 四框
│  │  └─ 手办图/                  # 贴图投影喂图（405 炼图）
│  ├─ obj智能拓扑模型（tripo3d-p2）/   # 模型目录规则不变，可进服装层
│  └─ 绑定成品/
├─ 和服/ …同构
└─ .work/                        # 不变
```

**服装层目录名 = `refs.outfits` 键 = 旧 `<服装>-三视图` 前缀，三者同一词，不发明新写法**
（全仓已有词表：旧目录前缀即服装标识）。单服装资产可不开服装层，顶层 `refs.character_art`
一条即够；参考图页无服装层时 tab 显示「默认」（特例词，不落目录名）。

**refs schema v2**（权威层落盘，资产目录相对路径，指向任意现有位置——登记层解耦「图在哪」，双轨期不搬文件）：

```json
"refs": {
  "character_art": "常服/参考图/原始立绘/congyu.png",   // 保留：overlay 主服装指针
  "outfits": {
    "常服": {"character_art": "...", "views": {"front": "...", "left": "...", "back": "...", "sheet": "..."}},
    "和服": {"views": {"front": "..."}}
  }
}
```
`views.sheet` = 三视图组合图（横板拼图，如 `views/三视图.png`），生成端比对用，**不进 Tripo 四框**；
与 front/left/right/back 同属权威槽位，但语义独立，别拿它当某一框的替身。

## 三、三层权威度（参考图页必须显式分层，禁止混称）

| 层 | 来源 | 页面颜色 | 语义 |
|---|---|---|---|
| 权威 | `asset.json.refs`（outfits / 顶层） | 绿 | 登记过，按路径找图 |
| 推测 | 目录扫描 + 文件名关键词 | 蓝 + ⇡ | 猜测，点 ⇡ 晋升（拷入槽位 + 写 refs）；每项带 `outfit` 归属，前端按当前服装 tab 过滤，禁止跨服装串台 |
| 缺槽 | Tripo 四框未填 | 虚线框 | 明示缺口，不假装 |
| 失效 | 权威登记路径存在性校验 | 红条告警 | `refs` 指向的文件不在盘上 = 真图静默掉进推测层的根因，页面必须显式报出（`stale`） |

## 四、工具链落地（全在 `_rigcheck/` 独立仓）

| 件 | 改动 |
|---|---|
| `manifest.py` | `--ref-view OUTFIT.KEY=REL`（可重复）写 `refs.outfits`，外科手术式读旧 doc 合并、重跑不洗（与 refs.character_art 同保全策略） |
| `run.py layout` | `参考图/` 进标准白名单；含 `参考图/`/`绑定成品/`/模型目录的直接子目录 = 服装层整目录豁免；旧 `*-三视图/` 从免判降 `[S]` 存量项；`参考图/` 内固定槽位名不走视角词表猜。全树 **0 硬违规** |
| `viewer_serve.py` | `_refimgs` 权威层读 `refs.outfits`（多服装出 tab）；`_art_for` **顶层主服装指针优先、outfits 首套兜底**（2026-12-01 修订：outfits 可能只登记旁套，旧「优先 outfits」会把私服当主服装，见 `715`）；`/api/ref-art` 收 `outfit` 参数——有则服装层固定槽位（`<服装>/参考图/views/front.png`），无则顶层存量行为。**2026-11-30 防呆**：`SLOT_ROLES` 加 `sheet`；扫描改按相对路径判参考图区（修 `views/` 被整段跳过的假空 guess）；推测项带 `outfit`；权威路径失效返回 `stale` |
| `defect_viewer/app.js` | 参考图页服装 tab（outfits>1 才显示）+ 权威绿/推测蓝/缺槽虚线 + 主服装指针行。**2026-11-30 防呆**：`REF_ORDER` 加 `sheet`；推测按 `outfit` 过滤（不跨服装串台）；顶部红条展示 `stale` |
| `status_scan.py` | （同日另一活）阶段指针标签人话化（不再打 `S<NN>` 占位模板）+ 指针/交付失配黄旗 `POINTER_MISMATCH` + 翻指针行动提示；回归网 13/13 |

## 五、丛雨试点读数（双服装、实建服装层 + 图搬入）

- 盘上：`常服/参考图/{原始立绘/congyu.png, views/front,left,back}` + `和服/` 同构；旧夹剩归档件
  （`三视图_合并.png`、`congyu_4k.png`、`2026-10-28 21-51-42.png`）；顶层 `参考图/三视图_front.png`
  残留（推广测试件，与和服 front 同 sha）已删。
- refs：`outfits.常服`/`outfits.和服` 全槽指向新位置，**全部命中现存文件**；顶层 `character_art`
  = 常服（overlay 主指针）；顶层旧 `views.front`（推广残留）已清。
- `/api/refimgs`：`has_outfits=True`、`primary=常服`、两套服装槽位满；2026-11-30 前误报 `guess` 空——
  实为 `os.walk` 用单层 basename 判定把 `参考图/views/` 整段跳过，两张三视图组合图从未被扫到。
  修复后 `guess.sheet` 各带一张（和服 `三视图.png` / 常服 `congyu_三视图.png`），`outfit` 归属正确。
- `/api/status` 丛雨 `art` = 新槽位路径、`art_reg=True`。
- 浏览器参考图页：双服装 tab、切「和服」显原始立绘 + front/left/back + 三视图组合图（新增 `sheet` 槽）。
  2026-11-30 修：旧登记 `congyu1.jpeg` 在盘上不存在，真图是 `丛雨-和服-原始立绘.png`，已改 `refs`；
  当时真图静默掉进推测层并漏到常服 tab（推测层不按服装隔离），现由 `stale` 红条 + `outfit` 过滤双重兜住。
- `run.py layout .` 全树 0 硬违规；丛雨 2 条 `[S] 存量三视图夹`（归档件所在，双轨口径正确）。

途中 bug 留档：①「点服装 tab 不复位」——`_riOutfit` 被 renderRefImg 无条件抹掉（点 tab 与切资产
共用入口），加 `_riLastDir` 区分；②函数名拼写 `Oufit/Outfit` 两侧不一致致点击静默失败，
**教训与 105b 同源：内联/抽出的 JS 改完必过 `node --check`，且按钮 onclick 与函数定义两侧 grep 对齐**。

## 六、补记（同日后续三改）

- **资产卡 / 抽屉加「▣ 参考图页」显式入口**（`openRefImg(dir)`）：立绘缩略图点击 + 卡片按钮
  并进同一入口；抽屉缩略图**不挂**参考图入口（与原有「点选=进缺陷定位」click 冲突，撤回过一版 mousedown hack）。
- **「点了没反应」根因 = ESM 模块缓存**：裸 `SimpleHTTPRequestHandler` 不发 Cache-Control，
  老 tab 里 `app.js` 停在旧版。`viewer_serve.py` 对 `.js/.html/.css` 发 `Cache-Control: no-store`
  （105b 的规矩升级成 server 侧纪律）；改 viewer 后老 tab 仍需硬刷一次才吃到新模块。
- 参考图页按钮实测：小春卡 `缺陷定位/进门分析/▣ 参考图页` 三钮齐全，点之 → 参考图页展开、
  顶层 refs 主服装指针行 + 推测层视图全载。

## 六、双轨规则与不做的事

- 存量 12 件参考图**不强制搬家**：新资产进新形状；旧件 `refs.outfits` 指旧位置即合规（登记层解耦）；
  要搬（如丛雨）走「服装层实建 + 图搬入 + refs 指新位」，旧夹留归档件降 `[S]`。
- 资产根拆 `作品/角色` 两层**已否决**（发现逻辑全链路重写，不值）。
- 外部工具参考截图（tripo 等）住 `_rigcheck/defect_viewer/refs/`，与资产存储无关，不动。
- 其余 11 件（常陆茉子/朝武芳乃/蕾娜/鞍马小春/马庭芦花/战舰独角兽/樱花云-所长/莲/碧蓝独角兽/百可花/静羽-心愿）
  当前维持旧位置 + 后续 `refs.outfits` 指向登记即可，不批量搬。

锐评台账：主题域=存储，结论以本件为准（模型名：本会话存储 v2 线）。
