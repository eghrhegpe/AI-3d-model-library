# 192 · UV 检查到底验证什么：三问拆轨、错尺子修正与 UV 页重排（2026-12-01）

> 一句话：**UV 检查验证什么：三问拆轨 + 错尺子修正 + UV 页重排**：Tripo 四张 PBR 进 GLB 只剩三张（metallic/roughness 打包同图两通道），「必须应用才能导出」不丢原图、丢的是单通道可调；检查分三问互不覆盖——①方法（岛数 vs 200，只决定能否本地采样取色）②观感（低密度岛**合计占表面面积**与大岛最糊，决定扩 UV/写 known_limits）③成本（材质数 draw call / texel→显存 / 2 的幂）。旧 verdict 由岛数单条件决定 → 16/16 同一句红字（含对已带生成端贴图件喊「禁采样」），页面等于零信息；改面积口径后全树低密度岛最多占表面 0.081%，「N 个会糊岛」从未对应可见裂口；极差 6.9~11.7× 人人都有，故意不进主判词防常量病复发。新主判词分档 9 PASS/5 BLUR_MINOR/1 DRAWCALL_BAD。尺子修正与普查表见 `139` 四/五轮
> 服役：现役
> 来源：工具仓 `b4b94e3`+`98888f8`+R3；test_image_size 12/12、test_uv_verdict 13/13、uv_hot 6/6、contract 16/16、a11y 13/13、doctor 全绿（2 红为并行会话未登记脚本）
> 状态：12-01

> 缘起：用户两问——「tripo 给 4 张贴图但必须应用后才能导出，不知道 UV 贴图与实际贴上角色的区别」
> 与「UV 图的检查看啥呢，查看器界面让人一头雾水，不知道验证什么」。
> 第二问查下去发现**页面本身在给错数**，所以这轮实际做了三件事：修尺子 → 重定判据 → 重排页面。
> 数据链细节在 `docs/139` §四轮/§五轮，本文只记「看什么、每问决定什么、页面怎么落」。

## 一、UV 贴图 ≠ 角色上的效果（第一问的答案）

Tripo `--enable-pbr` 出 diffuse/metallic/normal/roughness 四张（`docs/004` §22），
但**进 GLB 只剩三张**：小春交付件实测 image 名 `texture_pbr_20250901_normal` /
`texture_pbr_20250901` / `koharu_metallic_pbr-koharu_roughness_pbr`——metallic 与 roughness
被打包进一张图的两个通道（glTF 约定 B=metallic、G=roughness）。所以「必须应用后才能导出」
不是丢图：三张 JPEG 4096² 就内嵌在 BIN chunk 里，可解包重接（`ADR-004` 小春 PBR 直用路线即此实证）；
真正失去的是**单独调 roughness 曲线**的自由度。

「图上对」与「角色上对」之间隔着五层，仓库里每层都有过实测：通道语义（normal/metallicRoughness 不是颜色）、
UV 岛密度不均（同一张图各部位清晰度差 20 倍，`139` §二/§三轮）、岛边界 margin 串色（`006` 茉子 stageI 竖纹）、
光照与色调映射（`014`「GLB ≠ 引擎渲染」、`015` Remove Lighting）、岛数→draw call（`139` 莲 103 材质）。
第六层是本轮新量的成本：**GLB 里角点零共享**——小春 `POSITION/NORMAL/TEXCOORD` 各 179,690 条 = 59,906 面 × 3，
12.1 MB 文件里贴图只占 1.85 MB，其余是逐角点的网格与蒙皮数据。展 UV 的代价主要不在图，在接缝把顶点复制了。

## 二、UV 检查验证三件事（互不覆盖）

| 问 | 看的字段 | 决定的动作 | 判据出处 |
|---|---|---|---|
| **① 方法** | `vt`、`uv_islands` vs 200 | 进不进得了贴图阶段；本地能不能做采样型取色 | AGENTS 岛数闸门、`602` 四条取色路线全灭 |
| **② 观感** | 低密度岛**合计占表面面积**、大岛（≥0.5% 面积）最糊 px/m、极差 | 要不要给该部位扩 UV / 写不写 `known_limits` | `rigcheck_util` 阈值（屏幕 px/m 推导）、`165` 热区 |
| **③ 成本** | 材质数（≈draw call）、总 texel→显存(RGBA8)、2 的幂 | 回生成端合图集 / 重出 2 的幂尺寸 | AGENTS 单图集口径、`139` §首轮 |

> **①轨的岛数口径（2026-12-02 补）**：OBJ 侧 `uv_peek` rev3 起同时报 `uv_islands`（原始导出）
> 与 `uv_islands_welded`（0.1mm 虚拟焊后）。跨版比较**只认焊后口径**：原始数会被同坐标重复顶点
> 切碎虚高（茉子私服 v2/v3/v4 原始 2,257/2,207/2,039 → 焊后 562/630/629，排序会翻）。
> GLB 交付件（`glb_uv_peek`）无 weld 概念，仍是单一 `uv_islands`；不要把 OBJ 焊后数与 GLB 数并排比。

三条纪律性结论：

1. **岛数不是质量分**。16 份存量读数 100% 超 200 闸门，旧 verdict 又只由它决定 → 页面上一句人人相同的红字，
   等于零信息，还对已带生成端贴图的交付件喊「禁采样取色」（我们不做这事）。现在岛数只出现在①轨，
   不进主判词。
2. **「会糊」必须带面积**。改成面积口径后，16 份读数的低密度岛合计占表面**最多 0.081%**（莲 113 岛 /
   芦花 51 岛 / 芳乃 10 岛）——过去文档里那些「N 个会糊岛」从未对应可见裂口。`BLUR_MAJOR` 在真树上零命中，
   只由合成用例锁分支（`test_uv_verdict.py`）。
3. **极差不进红线**。16 份极差全在 6.9~11.7×，一旦当红线就是常量病复发；只在②轨留一句「反投不可」。

主判词只由观感+成本两轨取最严重（`NO_UV` 作为结构阻断例外）：
`NO_UV > BLUR_MAJOR > NON_POT > DRAWCALL_BAD > DRAWCALL_WARN > BLUR_MINOR`。
分档**不在此抄数**，认 `139` 的 `uv-census` 生成块最后一列（`run.py table --write` 随读数刷新）。
> 订正（`docs/195` §五）：本行原写「9 件 PASS / 5 件 BLUR_MINOR / 1 件 DRAWCALL_BAD」，三者相加 15 ≠ 16 份读数，
> 与机器对不上——手抄分档漂移，`139` §五轮同款已一起改。2026-12-01 再订一次：改成只留指针。
> 理由是同类漂移第三次发生——`table --write` 重出后块已 17 行（新增芳乃 私服-v4-uv = PASS），上一轮订正写的 7/8/1 当场过期。

## 三、工具侧落点（证据在 139）

- `glb_uv_peek.py`：`image_size()` 修 JPEG SOF 偏移（旧读法把「分量数<<8|首分量id」当宽 = 769）；
  `grade()` 纯函数出三轨码；`--uvmap 图.png` 逐岛按密度档平涂出**真岛分色图**（纯 stdlib zlib PNG，
  16 件合计 0.59 MB）；读数带 `rev` + `glb_sha256` 指纹。
- `rigcheck_util.py`：`UV_BLUR_PX_PER_M` / `UV_AMPLE_PX_PER_M` / `UV_MAJOR_ISLAND_AREA_PCT` /
  `UV_SPREAD_X_WARN` / `UV_DRAWCALL_WARN|BAD` 单源，锚点推导写在注释里（屏幕像素需求，不是贴图分辨率）。
- `docgen.py`：新增 `uv-census` 生成块 → 139 的普查表不再手抄，`rev` 不符自动标 ⚠。
- 回归：`test_image_size.py`（11 合成 + 小春真件）、`test_uv_verdict.py`（8 用例含合成 BLUR_MAJOR）。

## 四、页面侧落点

UV 页从「9 列一行表 + 一句固定判词」改成：**顶部主判词条（含 rev 陈旧标注）→ 三问块 → 逐件对照表（决策列）**。
每块固定三行：这一问在看什么 / 结论句 + 码 / 关键数，再给一句「下一步」（`UV_DISPOSE[code]`，纯数据在 `js/configs.js`）。

- ②观感块的主画面换成**岛分色图**（`vw-uv-map`，红=低于会糊线、橙=临界、蓝=富余、绿=过密）。
  多材质件必带 caveat：每个材质各有独立 0~1 空间，图上重叠≠UV 重叠（`uvmap_note`）。
- 原来那张大预览（贴图底 + 网格连通块着色）保留在页面底部，但文案改口：它回答「网格分几块」，
  **不回答 UV 岛**——旧文案只写「连通块≠UV岛」却没给替代画面，是「一头雾水」的直接来源。
- 逐件表行可点选/Enter 切换三问块的选中读数，默认选**指针 GLB 同名**那份（认 `files.glb.raw`，不认文件名）。
- 岛分色图**不进库**（工具仓 `.gitignore:*.png`，2026-11-30 证据图瘦身既定）：本机 16 张 0.59 MB 可随要随重生成。
  页面因此必须优雅降级——`img.onerror` 把图收起来、露出「`--uvmap` 出图命令」那条文案；
  运行时检查两分支都验过（图在盘 `naturalWidth>0` / 图不在盘必须给命令，把 PNG 临时改名实测走第二分支后还原）。
- 契约：`vw-uv-verdict`/`vw-uv-map`/`vw-uv-table`/`vw-uv-row` 登记为动态，三块 `vw-uv-q-*` 走
  「生成式静态」（字面量在 `UV_Q` spec，与 `V_TAB_SPECS` 同机制）。
- 运行时：`viewer_contract_check.py` 新增第 6 条——导航到 `?tab=uv` 查三块在 DOM、岛图 `naturalWidth>0`
  （图真取得到）、点行真换读数。三块是进页才渲染的生成式 DOM，所以从 defect 页的静态并集里摘出单独查，
  不算缺失也不放过。
- `uv_hot_check.py` 的 C 项关键词跟着处置文案改（判据不变：必须同时给部位与处置）。
  另记一条既有缺口：**该脚本自己不起 serve**，`--serve-port` 默认 9000 上没有服务时会以「pts=0」假失败，
  跑它要么先起 `run.py serve`，要么指 `--serve-port 8123`。

## 五、验证

`test_image_size` 12/12、`test_uv_verdict` 13/13、`run.py doctor` 的 table/docslint/viewer_js_syntax/
viewer_ai_contract/viewer_a11y_contract 全绿（唯二红项 `hy31_bind_lab` 未挂索引 + Blender 路径旁路，
属并行会话的未登记脚本，非本轮改动）；`uv_hot_check` 6/6、`viewer_contract_check` 16/16、
`viewer_a11y_check` 13/13。截图 `_rigcheck/reports/uv_hot.png`（丛雨 UV 页，该机读截图已随 `docs/219` 出库、不再在库——可重跑 `python _rigcheck/uv_hot_check.py --asset 千恋万花-丛雨` 复核）目检三块与岛图渲染正常。

## 六、边界与余项

- 岛分色图目前是**进门即出**（16 件 0.59 MB 进工具仓）。若以后按变体扩到几十件，应改成像 `151` 那样
  按需触发（`/api/uvmap`），别把仓库当图片缓存。
- 表行选择器用的是 `<tr tabindex aria-label>`，键盘可达但没做成 `role`/listbox 语义；
  与 `vw-defect-pose-row` 的 listbox 口径不一致，属可改进项，不影响契约与 a11y 现检。
- 「Tripo 应用贴图前后 UV/拓扑是否被改动」仍未实测（`139` 只覆盖到网版 Texture 的蜂窝马赛克）。
  要跑就是一次对照：同件分别取「无贴图网格 + 独立贴图」与「应用后带贴图件」，比 `glb_uv_peek` 岛数、
  `objdiff` 顶点/索引、贴图文件 sha。
- 蕾娜等无 UV 读数资产走空态引导（面板隐藏 + 给登记命令），本轮实测通过。
