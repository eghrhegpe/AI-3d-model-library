# 713 · 服装层内生成源支持（B 方案：多服饰资产的模型归属）

> 一句话：**服装层内生成源支持（B 方案，多服饰模型归属）**：`status_scan` 三处（_mesh_files 进服装层只收生成源子树 / _has_mesh_dirs 归组键=最后一级生成源 / _dimensions_for 递归扫+outfit 字段+完整路径计数防同名串）+ `app.js` visibleGens 双维过滤。同名 `生成源（tripo3d-p2）` 在顶层与服装层可共存不撞名；存量所有源 `outfit:null` 零行为差
> 服役：现役
> 来源：本机实跑（合成 fixture + 17 项回归 + dimension_check 9/9 + status.json 12 资产零读数漂移）
> 状态：12-01 建

日期：2026-12-01　范围：`_rigcheck/` 独立仓（status_scan / app.js / test_regression）+ 本文档
前置：138（refs.outfits schema）、148（生成源命名）、159（服装×生成源二维）、710（参考图 SOP）

## 一、问题（用户观察）

> `千恋万花-朝武芳乃/生成源（tripo3d-p2）` 是单服饰模式下存放校服模型的文件夹，
> 一旦引入第二个模型（私服）就必然失效。项目支持多服饰的考验到了。

代码层验证属实（`docs/159` 只做对了 refs 侧，模型侧仍是单服饰假设）：

| 代码点 | 行为 | 后果 |
|---|---|---|
| `status_scan._mesh_files` | 遍历资产根一级子目录，服装层（含 `参考图/`/`绑定成品/`/`生成源*`）整棵 `continue` | 模型放进 `私服/生成源（…）/` → **变体页/obj_count 完全看不见** |
| `status_scan._dimensions_for` | generations 只 `iterdir()` 扫资产根一层的生成源 | 服装层里的生成源**不进「生成源」下拉**，二维归属塌回一维 |
| `run.py layout._is_outfit_dir` | 含标准件的一级子目录整目录豁免 | layout 不报错 → 工具链"瞎了"但不告警，最难查 |

`docs/138` 那句「模型目录可进服装层」在此前代码下是**空头支票**：只对 layout 闸门成立，
对变体页和维度下拉不成立。

## 二、三方案裁定（用户选 B）

| 方案 | 做法 | 裁定 |
|---|---|---|
| A 服装编进生成源名 | 顶层建 `生成源（tripo3d-p2-私服）/` | 零代码改动，但轻微违反 148 命名，是权宜 |
| **B 改代码支持服装层内生成源（正解）** | 模型放 `私服/生成源（tripo3d-p2）/`，改扫描+维度+前端 | **用户选定**；语义正（服装×生成源二维正交），符合 138 原意 |
| C 物理平铺+变体号前缀 | `校服-v1..v4/`、`私服-v1..v4/` | 变体页混显、无法按服装过滤 = 没解决 |

## 三、实现（4 处）

**后端 `status_scan.py`**
1. `_mesh_files`：服装层不再整棵跳过——进入其中名为 `生成源*`（或裸 `生成源`）的子树收集模型件；
   参考图/绑定成品/服装层根散落分件仍排除。`_split/` 排除口径不变。
2. `_has_mesh_dirs`：归组键 = 路径中**最后一级** `生成源*` 目录。存量生成源在根下一 → 与旧 `parts[0]` 完全等价；
   服装层内 `私服/生成源（tripo3d-p2）/智能网格/v1/x.obj` → 归到 `私服/生成源（tripo3d-p2）`，
   与 `generations.dir` 同键（前端 `v.dir === gen.dir` 才成立）。
3. `_dimensions_for`：递归一层扫服装层内生成源；顶层源 `name` 原样、`outfit: null`（存量深链不破）；
   服装层内源 `name = 「<服装>·<源名>」`、`outfit: <服装名>`；
   obj_count 按**完整相对路径**匹配 `model_dirs.dir`（不再按末段），否则顶层与服装层同名源串计数。

**前端 `app.js`**
4. `visibleGens()` = 顶层通用源（`outfit` 空）+ 当前服装专属源。下拉只列可见源；切服装时若 `curGen`
   不在新可见集里，回退到第一个可见源并清 3D 缓存；深链 `?outfit=X&gen=Y` 按可见集校验。
   存量资产所有源 `outfit=null` → 全部可见，**零行为差**。

## 四、关键坑（实测）

- **同名生成源**：顶层 `生成源（tripo3d-p2）`（校服）与服装层内 `生成源（tripo3d-p2）`（私服）同名。
  若 name 不加服装前缀 → 下拉两项同名、`find(g => g.name === curGen)` 无法区分；
  若 obj_count 按末段匹配 → 两源串计数。两处都修了，合成 fixture 覆盖（见下）。
- **回归基线失败**：`test_regression.test_ledger_evidence_is_shippable` 在改动前就 FAIL
  （`_rigcheck/reports/koharu_chirality_4view/front_posY.png` 落在 .gitignore 内，另一会话产物），与本次无关。
- **dimension_check 端口**：默认 8211/9231 有 TIME_WAIT 残留时会报"页面未就绪"（静态 200 但 Edge 取不到）。
  换 `--serve-port 8241 --cdp-port 9241` 后 9 项断言全 PASS。
- **`manifest.py --ref-view` 洗交付件**已在 `9cebfbc` 修复（改 metadata-only + 闸门），本轮不必再手工规避登记。

## 五、验证

| 闸门 | 结果 |
|---|---|
| `tests/test_regression.py` 新增用例 `test_outfit_layer_gen_src_collected_and_dimensions` | PASS（obj 收 2 件、dir 同键、同名不撞、outfit 归属正确、分件不误收） |
| `tests/test_regression.py` 全量 | 17 PASS + 1 既有基线失败（见上） |
| `tests/test_layout_names.py` | 25/25 PASS |
| `tests/test_variant_scan.py` | S4 策略 6/6 PASS（口径未动） |
| `toollint.py` | 本次相关项全绿；2 项存量告警（docs-work-refs / stdio-guard）与本次无关 |
| `dimension_check.py --serve-port 8241 --cdp-port 9241` | VERDICT PASS，9 项断言全 true |
| `status.json` 回归 | 12 资产 obj_count/dir/name 一字未变，仅新增 `outfit: null` 字段 |
| `py_compile` + `node --check` | 通过 |

## 六、落地：芳乃私服四版归档

`千恋万花-朝武芳乃/私服/生成源（tripo3d-p2）/智能网格/v1..v4/`，每版 obj+mtl+fbx 三件，
从 Downloads 解压/复制（原件保留）。实测工具链识别：芳乃 `obj_count=9`（私服 4 + 校服 4 + 混元 1），
`generations` 出现 `私服·tripo3d-p2`（4 件）与顶层 `tripo3d-p2`（4 件）并存、不撞名。
四版读数（顶点/面型/无 UV）见该目录 `对照记录.md`。

**问题⑯（已修）**：用户删 `私服/.work/` 后，`refs.outfits.私服.views.tpose/sheet` 指向的文件丢失；
已精确 merge 改指 `views/t-pose.png`（元宝正面 Core）与 `views/三视图2.png`（元宝原始拼图），
六槽位全 EXIST，`bind=ok`，语义 diff 仅这两行。

## 七、红线

- 不改 asset.json 的交付事实（本轮 refs 修复是 metadata-only 精确 merge，语义 diff 只 2 行）；
  不改任何探针数值口径、不新增指标；生成源归属从目录名只读派生（沿用 159）。
- 服装层内生成源目录名仍用规范名 `生成源（…）`（148），不加服装后缀（那是 A 方案）；
  区分靠路径层级 + `outfit` 字段，将来若改 B→物理迁移，目录名不用再动。
- 切服装/切源只改归属上下文 + 变体过滤，不改读数、不碰交付件。
- `_rigcheck/` 独立仓提交 `f8d8216`；每次跑 `dimension_check.py` 会在端口留 TIME_WAIT，
  连续跑要换端口（`--serve-port/--cdp-port`），否则误报"页面未就绪"。

## 七、双目录形状对照（2026-12-01 深夜补：第二例实测出的歧义）

同资产两套服装的生成源落成了**两种形状**，扫描器都吃，但照文档抄路径会找错：

| 形状 | 实例 | 来源 |
|---|---|---|
| **版本子目录制** | `私服/生成源（tripo3d-p2）/智能网格/v1..v4/朝武芳乃-私服-vN.obj` | 手工解包归档（对照记录.md「目录形状」即此） |
| **平铺制** | `居家服/生成源（tripo3d-p2）/智能网格/朝武芳乃-居家服-v1..v4.obj` | `genintake` 自动落地（主资产 `.work/variants/intake.json` 的 `dst` 记录；现势快照**已清理**，同批逐件读数见 `reports/part/千恋万花-朝武芳乃/`） |

歧义实例：接手者按私服对照记录猜居家服路径，得出「目录里只有三样、没登记」的误判——实际登记
在主资产 `.work/variants/intake.json`（现势快照，**已清理**，2026-12-08 核查；原记 `dst: …/居家服/生成源（tripo3d-p2）/智能网格`），
4 件 obj 全在、part_peek 全跑过，逐件读数仍在 `reports/part/千恋万花-朝武芳乃/`。

**判据（一行）**：服装层生成源的**真实形状认 `intake.json` 的 `dst` 字段**（现势快照清理后改认
`reports/part/<资产>/` 的逐件读数），不认任何手写文档的目录示例。
扫描器归组键 = 路径最后一级 `生成源*` 目录（§二.2），对两种形状等价——所以工具不报错、
只有「照抄路径找不到文件」这一种症状。已回写 AGENTS.md 多服饰行触发器。
