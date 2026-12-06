# FBX vs OBJ 白模等价性 + 四版拓扑体检（芳乃私服，2026-12-01）

> 一句话：**FBX/OBJ 白模等价 + 四版拓扑体检**：FBX 二进制需 Blender 5.2 headless 解析（工具链只认 OBJ/GLB，`part_peek` 遇 FBX 会静默读垃圾）；四版逐项实测**焊后拓扑完全一致**（面数/tri+quad/尺寸/连通块/边界/非流形），唯一差异是 OBJ 多 6k–8k 未焊重合点、FBX 导出自带焊接。**v4 为本批基准版**（docs/717，非『最优』状态词；可疑件18/非流形622/绕向28），v2 最脏（非流形1417）。防呆规范已落地：FBX 权威源 + `genintake` 自动转焊后 OBJ、`part_peek` 遇 FBX 显式报错、芳乃 `asset.json.files.gen_*` 选版指针（status 验存在 / manifest 重建保留）
> 服役：证据
> 来源：本机实跑（Blender FBX→OBJ ×4 + obj_peek/part_peek ×4 + 灰模三视角目视 ×2 + 接线实跑 + 回归 76 项（75 PASS / 1 既有失败））
> 状态：12-01 建，12-01 补接线

回答两个问题：① FBX 要不要解析？② OBJ/FBX 白模阶段有没有差异、FBX 值不值得当防呆首选？
结论先行：**白模几何完全等价（焊后逐项一致），FBX 还自带焊接**；工具链不认 FBX 是可补的解析缺口，不是格式缺陷。

> **命名变更（2026-12-01）**：本套服装原名「居家服」，同日更名为「私服」。本文、`asset.json` 与磁盘目录/文件名均已用新名；历史文档 `708`/`710`/`711`/`181` 保留当时记录并加更名注记，检索请用「私服」。

## 一、实测方法（本机，2026-12-01）

1. **OBJ 体检**：`obj_peek.py` + `part_peek.py --json` 扫四版归档 OBJ（焊 0.1mm 逐件）。
2. **FBX 解析**：Blender 5.2.3 headless `bpy.ops.import_scene.fbx` → `bpy.ops.wm.obj_export`
   （`export_triangulated_mesh=False` 保四边面、**保留 UV**、关法线/材质；12-07 前误关 UV，已改为 `export_uv=True`），落 `fbx_to_obj.py` 到临时 `.work/toposcan/`。
3. **等价对照**：把 FBX 转出的 OBJ 与原 OBJ 用**同一把** `obj_peek` 量，比顶点/面型/尺寸/焊后拓扑。
4. **目视复核**：`mesh_render.py --flat` 渲 v2（读数最差）/ v4（读数最好）正侧背灰模。

## 二、结论 ①：FBX 需要解析，但解析链现成

| 环节 | 认 FBX 吗 | 证据 |
|---|---|---|
| `status_scan._mesh_files` | ❌ | 只按 `ext` 收集 `.obj`；生成源 obj_count 不计 FBX |
| `part_peek.load_mesh` | ❌ | 按扩展名分派，只 `.glb` 走专用 loader，其余一律当 OBJ 文本读 → FBX 会 `errors=ignore` 读出垃圾 |
| `obj_peek` / `variant_scan` / 变体页 | ❌ | 全部建在 OBJ/GLB 契约上 |
| Blender `bpy.ops.import_scene.fbx` | ✅ | 项目 `rtt_tripo.py`/`tripo_finale.py`/`mesh_render.py` 已在用（S4 绑定链） |

FBX 是 `Kaydara FBX Binary` 二进制头，纯 stdlib 读不了；没有装 `trimesh`/`fbx`/`pyassimp`。
**解析路径**：Blender 5.2 headless（机器上有，`blender_path.find()` 可定位）——本轮实测 4 版全部导入导出成功，
单版约 1–3 秒。**结论**：要进工具链，FBX 必须先转成 OBJ（或给 `part_peek` 加 FBX loader）；
但「切换麻烦」是**一次性预处理**问题，不是格式不可用。

## 三、结论 ②：白模阶段等价，且 FBX 更干净

四版逐版对照（`原OBJ` = Tripo 导出的 obj，`FBX转` = 同版 fbx 经 Blender 导出）：

| 版 | 原OBJ 顶点 | FBX转 顶点 | 面数 | tri/quad | 尺寸(m) | 焊后顶点/连通块/边界边/非流形 |
|---|---|---|---|---|---|---|
| v1 | 35,404 | 27,523 | 29,997 | 6,505 / 23,492 | 0.296×1.0×0.746 | 27,523 / 53 / 2,005 / 288（**两者一致**）|
| v2 | 34,495 | 26,808 | 29,382 | 6,780 / 22,602 | 0.307×1.0×0.747 | 26,808 / 79 / 2,253 / 448（**一致**）|
| v3 | 30,478 | 24,390 | 25,236 | 4,832 / 20,404 | 0.286×1.0×0.732 | 24,390 / 81 / 3,419 / 221（**一致**）|
| v4 | 34,910 | 28,089 | 29,807 | 5,149 / 24,658 | 0.300×1.0×0.745 | 28,089 / 65 / 1,983 / 194（**一致**）|

**差异只有一处**：OBJ 顶点数比 FBX 多 6,088–7,881 个 —— 那是**未焊接的重合顶点**
（同一空间位置的点被拆成多个，`weld_remap` 焊 0.1mm 后数目完全对齐）。FBX 导出时**已焊接**，
所以 FBX 转出的 OBJ 直接就是「焊后白模」，重合顶点 0。

面数、tri/quad 拆分、包围盒尺寸、焊后连通块/边界边/非流形边——**四版全部逐项一致**。
白模几何无实质差异；FBX 反倒省掉一次焊接预处理。

## 四、四版拓扑体检（`part_peek` 焊 0.1mm 逐件）

| 版 | 焊后件 | 可疑件 | 非流形边 | 绕向冲突 | b 合计 | χ 合计 | 目视正/背 |
|---|---|---|---|---|---|---|---|
| v1 | 53 | 15 | 908 | 186 | 170 | −58 | — |
| v2 | 79 | **27** | **1,417** | 144 | 165 | −50 | 完整，领口盘扣花饰 |
| v3 | 81 | **41** | 705 | 26 | 160 | −8 | — |
| **v4** | **65** | **18** | **622** | **28** | **119** | −18 | 完整，交领；袖/裙/马尾无破面 |

- **v4 为本批基准版**（docs/717，非「最优/最终」状态词）：可疑件最少、非流形与绕向冲突最低、边界环最少；最大连通块占 35.9%（结构最集中）。基准版 = 当前四版的加工起点，可替换；未选版本的可用局部（如 v2 领口盘扣）留作局部重绘候选。
- v3 可疑件 41 最多（多为 `碎N%` 薄片/开壳，按 docs/712 多为发丝裙褶的正常薄壳，非真缺陷），
  但其非流形 705、绕向 26 也不错——如果只看「大件健康度」v3 并不差。
- v2 非流形 1,417（含 1 件 98%、1 件 58%），是四版里拓扑最脏的；目视仍完整，说明问题在内部拓扑不在轮廓。
- 目视结论：三版灰模正面/背面都是完整角色，袖子分离清楚、裙摆/马尾无破面；
  **拓扑读数的差异肉眼基本看不出来**——这正说明读数闸门的价值（见 docs/712「碎≠碎」的教训）。

## 五、防呆规范（2026-12-01 定稿，用户拍板采纳）

**定稿：FBX 为权威几何源，工具链入库前统一做一次 FBX→OBJ 预处理。**
依据：第三节实测「白模几何等价 + FBX 自带焊接」，无须人工切 OBJ。

1. **归档**：每版 `v1..v4/` 内 FBX 保留为权威几何源（四边面默认导出，不手工切 OBJ）；
   OBJ 是工具链消费的**派生物**，从 FBX 生成，不手改。
2. **预处理**：入库时跑 `_rigcheck/fbx_to_obj.py`（Blender 5.2 headless，1–3 秒/版），
   产出**焊后** OBJ 落同目录，让 `status_scan`/`part_peek`/变体页照常吃 OBJ，**不改下游代码**。
3. **防呆点**：
   - 防「忘切 OBJ」：FBX 是默认导出，入库自动转，人手不碰；
   - 防「重合顶点污染」：FBX 自带焊接，转出的 OBJ 无 7k 重合点，`comp` 从 917 直降到 53；
   - 防「误读 FBX 当 OBJ」：`part_peek.load_mesh` 遇到 `.fbx` 必须显式报错「请用 Blender 转换」，
     别像现在这样 `errors=ignore` 静默读垃圾（当前真实风险）。
4. **可选正解**（开发初期暂缓）：给 `part_peek` 加 `load_fbx`（Blender 子进程或 `fbx` C 扩展），
   让工具链直接吃 FBX——动核心体检脚本，回归面大，等选版定了再说。

### 落地准备清单（本轮已备 / 待拍板）

| 项 | 状态 | 位置 / 动作 |
|---|---|---|
| 转换工具正式收编 | ✅ 已备 | `_rigcheck/fbx_to_obj.py`（从临时 `.work/toposcan/` 收编，四版实跑通过） |
| 四版拓扑读数 + 目视 | ✅ 已备 | `part_v{1..4}.json` / `render_v{2,4}/`（临时 `.work/toposcan/`） |
| 选版建议 | ✅ 已备 | **v4 为本批基准版**（docs/717）：可疑件18 / 非流形622 / 绕向28 / b119 全最低，目视无破面；非「最优」，可替换，留局部重绘出口 |
| 入库自动转换接线 | ✅ 已落地 | `genintake.py`：`--zip` 认 `.fbx` → 原样归档 → 调 `fbx_to_obj.py` 产焊后 OBJ；同 stem 的原始 OBJ 不入库 |
| `part_peek` 遇 FBX 显式报错 | ✅ 已落地 | `load_mesh` 加 `.fbx` 分支 raise（带 Blender 转换命令）；CLI 非 0 退出无 traceback；回归测试 4 条 |
| `asset.json.files` 指针 | ✅ 已落地 | 芳乃 `files.gen_fbx/gen_obj/gen_outfit/gen_version` 指向 v4；`status_scan` 验存在、`manifest` 重建保留 |

**首轮边界（已过期，留证）**：当时只做文档定稿 + 工具收编与验证；不改 `asset.json`、不动四版归档原件、
不改 `_rigcheck` 核心扫描逻辑。三项落地见下一节，四版归档原件仍未改动（转换实跑在临时目录）。

## 六、落地接线（2026-12-01，用户拍板后）

### 6.1 `genintake` 自动转换（`_rigcheck/genintake.py`）

- 源识别：`SRC_MESH = .obj/.glb/.fbx`，单文件 / 目录 / zip 成员均可；`_tag_and_stem` 同步认 `v4.fbx` 尾巴。
- 入库：FBX 原样归档为权威源；**同 stem 的生成端原始 OBJ 被丢弃**（不作为输入），
  当场调 Blender headless `-P fbx_to_obj.py -- <in.fbx> <out.obj>` 产焊后 OBJ 再进体检链。
- 防呆：先写 `.tmp<pid>` 再比对——同内容 no-op；异内容无 `--force` 拒绝并提示；
  Blender 缺失 / 转换失败显式 SystemExit，不留半个 OBJ；`analyze_one` 再挡一层「FBX 不得进体检」。
- 实跑（临时目录，v4 FBX）：转换 OBJ 顶点 28,089 / 三角 54,465 / 焊后 65 件 / 边界 1,983 / 非流形 194，
  与归档原 OBJ 的**焊后拓扑逐项一致**；原 OBJ 多 6,821 个未焊重合点。二次跑同内容跳过。

### 6.2 `part_peek` FBX 闸门（`_rigcheck/part_peek.py`）

`load_mesh` 遇 `.fbx`（含大写）直接 `ValueError`，消息带 `blender -b --factory-startup -P
_rigcheck\fbx_to_obj.py -- <in.fbx> <out.obj>` 与 docs/714 指引；`analyze` 与 CLI 同样拦住，
CLI 输出干净错误、非 0 退出、无 traceback。回归 4 条在 `test_regression.py::TestFbxGate`；
`genintake` 接线回归 3 条在 `TestGenintakeFbxWiring`（mock 转换，不依赖 Blender）。

### 6.3 `asset.json.files` 生成源指针

```json
"gen_outfit": "私服",
"gen_version": "v4",
"gen_fbx": "千恋万花-朝武芳乃/私服/生成源（tripo3d-p2）/智能网格/v4/朝武芳乃-私服-v4.fbx",
"gen_obj":  "千恋万花-朝武芳乃/私服/生成源（tripo3d-p2）/智能网格/v4/朝武芳乃-私服-v4.obj"
```

- 路径口径同 `files.blend/glb`：仓库根相对、正斜杠；`status_scan` 新增 `GEN_SRC_MISSING` 红旗验存在，
  只在登记了键的资产上生效（存量 7 件零行为差）。
- `manifest` 整份重建时保留 `gen_*` 键（与 refs 同属手工元数据）——防 docs/181「重跑洗掉指针」重演。
- 回归：`test_ledger_metrics.py::GenSourcePointer` 3 条（存在/缺失/重建保全）。
- 当前 `gen_obj` 指向四版归档里 Tripo 原导出的 OBJ（与 FBX 焊后拓扑等价，docs/714 §三）；
  以后按新流程入库时会被 FBX 派生物替换，指针不需改。

### 6.4 验证结果与遗留问题

| 测试 | 结果 |
|---|---|
| `test_regression.py` | 25 项：24 PASS，1 **既有失败**（与本次无关） |
| `test_ledger_metrics.py` | 51 项全 PASS（原 47 + 新增 3 指针 + 1 既有 overlay） |
| 真资产 `status_scan` | 4 个指针（blend/glb/gen_fbx/gen_obj）全部 `exists=True`，零 `GEN_SRC_MISSING` |

**遗留（首轮汇报）**：`test_regression.py::test_ledger_evidence_is_shippable` 失败——
台账证据 `_rigcheck/reports/koharu_chirality_4view/front_posY.png` 被 `_rigcheck/.gitignore` 的 `*.png` 忽略，
公开 clone 会缺图。基线（改动前）同样失败，与本次接线无关；修法二选一：给该证据目录加白名单并补提交 PNG，
或把台账证据改指未被忽略的图。**本轮未动**，待拍板。

## 复现

```powershell
# 体检
python _rigcheck\obj_peek.py "<v4.obj>"
python _rigcheck\part_peek.py "<v4.obj>" --json out.json
# FBX→OBJ（工具已正式收编进 _rigcheck）
& "C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" -b --factory-startup `
  -P "_rigcheck\fbx_to_obj.py" -- "<in.fbx>" "<out.obj>"
# 目视
blender -b --factory-startup -P _rigcheck\mesh_render.py -- --in "<v4.obj>" --outdir <abs> --tag v4 --flat
```
