# 1004 — redo_weld 带贴图件崩溃与「焊接清材质」澄清（2026-12-02）

> 摘要：65 行只删空槽，清材质在 finale 单图集回接；110 Icosphere 崩溃已修+双输入复跑数
> 服役：现役
> 来源：本机实跑
> 状态：—
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

触发：用户问「redo_weld.py:65 焊前清材质槽，是不是为了性能」。回源核对后前提要修正，
且实测发现带贴图 GLB 过焊接链**必崩**（已修，工具仓待提交号见文末）。

## 一、前提澄清：65 行不背「全白」的锅

- 旧版 `redo_weld.py`（现入口：[mesh/mesh_redo_weld.py](../_rigcheck/mesh/mesh_redo_weld.py)）中的 `material_slot_remove_unused()` 语义 = **只删没被任何面引用的空槽**；
  散件版注释原话「材质清理: 只留用到的」（`永不枯萎的世界与终焉之花-莲/.work/bind_tripo/weld_clean.py:27-28`）。
- `117` §按部件权重审计已反向锁死口径：**「材质槽=部件身份，焊接不丢」**——部件审计正依赖槽身份。
- 链上真正整槽清空的是**交付尾步** [tripo/tripo_finale.py:75-76](../_rigcheck/tripo/tripo_finale.py)
  （`materials.clear()` → 单材质 `tripo_final` 接图集），属 `120` 链第 6 步「贴图回接」的设计分工。
- **与性能的关系**：heat 的速度/正确性与材质无关（只吃拓扑+骨点距），无文档以性能为由剥材质——
  65 行是毫秒级卫生清理。但 finale 的「多碎材质→单图集」确有性能动机，那是**引擎运行侧**
  （AGENTS 生成侧：逐件小贴图 = 蜂窝 UV + 多 draw call；`702` 实测 103 槽碎图→单张 4096）。
- 私服那次「继承无材质网格→GLB 全白」的直接原因是**输入本即白模裸几何**
  （`600` 实测：无 UV 无贴图，MTL 只是 VAST 占位灰），不是被 65 行剥掉。

## 二、新坑实测：带贴图 GLB 过旧版焊接链必崩

输入 `千恋万花-鞍马小春/生成源（tripo3d-p2）/智能网格/鞍马小春-带贴图.glb`（dangling-ok：件已清理）
（119 个 MESH 对象、glTF 105 材质 / 118 图，另含 `110` 描述的 42v/80f Icosphere）。

旧版崩溃读数（改前，两次复现一致）：

```text
Warning: Active object is not a selected mesh   ← join 静默失效
WELD|after verts=42 faces=80                    ← 只剩 Icosphere
RuntimeError: Operator bpy.ops.object.material_slot_remove_unused.poll() failed, context is incorrect
```

机制：`active=mesh[0]` 按 `bpy.data.objects` 顺序抓到 Icosphere；它**在视图层内但选不中**
（改后读数 `skipped_out_of_layer=0` 证实），`select_set` 对选不中对象静默失败 →
join 只警告不合并、65 行 poll 上下文不合格直接中断。**「按在层内」过滤拦不住这个件，兜底靠 active 改取最大 mesh。**

## 三、修复与复跑（同输入，改后）

改动一处：候选 mesh 先按视图层过滤（防御真·离层件）、再按面数降序，active 取最大件；
读数行加 `skipped_out_of_layer`。

| 输入 | 改前 | 改后 |
|---|---|---|
| 小春-带贴图.glb | 65 行崩溃，materials 没出数 | `in objects=119 skipped_out_of_layer=0` → `after verts=26250 faces=50801` → **`materials=118` 全保**，obj+mtl+blend 落盘（faces 少的 80 = 未被 join 的 Icosphere 恰 80 面） |
| 丛雨-和服1.obj（白模回归） | —（原路线可跑） | `in objects=1 verts=32132 faces=27400` → `after verts=25389 faces=27400` → `materials=1`（占位灰保留），出件正常 |

白模路径数字与焊接纪律（`600`/`400` 的 929–1,073 块→41–56 块量级）不冲突；
带贴图件焊后材质/贴图槽保留，但**交付口径不变**：贴图权威仍走 finale 单图集回接，
焊完直接带碎材质导 GLB 仍会是蜂窝 UV + 多 draw call。

复现命令：

```powershell
blender -b --factory-startup --python _rigcheck\mesh\mesh/mesh_redo_weld.py -- 千恋万花-鞍马小春\生成源（tripo3d-p2）\智能网格\鞍马小春-带贴图.glb <outdir> --name kprobe
blender -b --factory-startup --python _rigcheck\mesh\mesh/mesh_redo_weld.py -- 千恋万花-丛雨\和服\生成源（tripo3d-p2）\智能网格\丛雨-和服1.obj <outdir> --name cyk1
```

产物落 `千恋万花-鞍马小春/.work/weld_mat_probe_20261202/`、`千恋万花-丛雨/.work/weld_mat_probe_20261202/`
（试验中间件，验完清理，不随提交）。
