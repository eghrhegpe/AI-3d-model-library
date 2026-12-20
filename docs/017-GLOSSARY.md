# 017 — 术语表（全仓唯一规范词表，2026-12-01 建）

> 摘要：**术语表**：交付指针 vs 阶段指针、闸门 vs gate、两个台账、四个形变数、五种新鲜度、朝向轴 vs 左右标注——规范词 + 别名映射（附各词全仓实测次数与复算命令）
> 服役：现役
> 来源：本机实测（R7-F17/R21-F7 结清件；2026-12-02 加 §七 R35-F1 消歧）
> 状态：12-01 建 / 12-02 补 §七 / 12-16 补 §十一（机检） / 12-18 补 §一 G/S 旧别名映射 / 12-19 补 §十三（翻面/接缝/块/指纹）、§十四（1069 合卷）
> 读旧文档时的白话版速查见 [`_archive/HOW_TO_READ_OLD_DOCS.md`](_archive/HOW_TO_READ_OLD_DOCS.md)；本表是唯一规范词源。

**为什么要这张表**：锐评台账里挂着两条同因未结清项——R7-F17「全仓无术语表」、R21-F7
「同一概念四种叫法」。实测口径（`agents.md` + `README.md` + `docs/*.md` 共 138 份规则文档，
含各资产 `说明.md` 则 150 份）：

| 现象 | 计数 |
|---|---|
| 「指针」全部出现 | 205 |
| ├─ 指**交付文件**的叫法：指针件 / 当前指针 / 交付指针 / 主指针 | 69 / 15 / 7 / 4 |
| └─ 指**阶段**的叫法：阶段指针 | 18 |
| 「闸门」/ `gate` | 312 / 220 |
| 「台账」（两种东西同名） | 138 |

复算命令（改表后请重跑对账）：

```powershell
python - <<'PY'
import re, glob, io, os
files = ['agents.md', 'README.md'] + glob.glob(os.path.join('docs', '*.md'))
whole = files + glob.glob(os.path.join('*', '说明.md'))
T = {}
for f in set(files + whole):
    try: T[f] = io.open(f, encoding='utf-8', errors='replace').read()
    except OSError: pass
sel = lambda pat, scope: sum(len(re.findall(pat, T.get(f, ''))) for f in scope)
for w in ['指针件', '当前指针', '交付指针', '主指针', '阶段指针', '闸门', r'\bgate\b', '台账']:
    print(w, sel(w, files), sel(w, whole))
PY
```

**用法**：本表只定**新写的东西该用哪个词**；历史文档里的别名不改（它们是当时的事实快照，
改写等于毁证据）。读到旧别名时按本表映射到规范词，别按字面另立概念。

---

## 一、指针族：**两个概念，四种叫法**（最容易出事的一处）

| 规范词 | 定义真源 | 别名（读到按它映射） | 坑 |
|---|---|---|---|
| **交付指针** | `asset.json` 的 `files.glb` / `files.blend`（`run.py status` 里是 `files.*.raw/path`） | 主指针、当前指针、指针件 | 「文件名不等于指针」——同目录并存 `*_sym_animated.glb` 与 `*_tripo_animated.glb`，拿错文件读数全废（AGENTS 硬规矩） |
| **阶段指针** | 该资产 `说明.md` 里手写的「当前处于 S 几」 | 说明指针、「指针 S5」 | 与交付指针**同名异义**：`说明.md 声称 S5 完` 与 `交付指针在 S4 件` 不矛盾，`status_scan` 的 `POINTER_MISMATCH` 就是抓这对失配（R12-F3） |

一句话记法：**交付指针是事实（机器读），阶段指针是进度（人写）**。

**G-阶段 vs S-阶段**（ADR-007，2026-12-04；2026-12-18 统一命名）：生成侧状态叫 **G-阶段**（G0 参考图/G1 白模/G2 贴图/G3 焊死/G4 选版入库，真源资源区台账 `files.stage_gen`）；绑定侧状态叫 **S-阶段**（S4–S6，真源成品区台账 `files.stage`）。两条线独立推进、分行显示；旧生成侧编号已全部退役，不再维护旧别名，新写一律用 G0–G4。

> 撞名提醒：`splitgate` 的 G1–G6（件数/最大件/UV 跨件重叠/眼件左右/逐件绑定/最大件面数）是**结构闸门子项编号**，不是 G-阶段；`g1gate` 判据键里的 G1/G2/G3/G4/G6 同。指代阶段时写「G1 白模」「G2 贴图」等带阶段名，避免裸写 G1。

## 二、闸门与 gate

| 规范词 | 含义 | 别混 |
|---|---|---|
| **四条闸门** | 结构 / 绑定 / 形变 / 动作，唯一 pass/fail 口径 | 「预算」（`run.py budget`）是**入场门禁**，不是闸门 |
| **gate**（小写） | 形变阈值 mm = 身高 × 0.9%（`checks.deform_probe.gate_mm`） | 不是「闸门」的英文缩写；说闸门请写「闸门」，说阈值请写 `gate` |
| `gate.json` | **结构闸门**读数文件（`glb/glb_gate.py` 产物），含素材分区 `counted=False` | 与 `gate_mm` 无关，别看文件名以为同族 |

## 三、台账：**两个东西同名**

| 规范词 | 真源 | 人读 | 界面 |
|---|---|---|---|
| **资产与读数台账** | `_rigcheck/reports/status.json`（`run.py status`） | `rigcheck-assets` 仓 README 现状表（2026-12-03 起，原 `README.md` 的 `auto:assets-status` 块随资产迁出而退役，表体留为历史快照） | 控制台「台账 → 资产总览」 |
| ↳ 别名 | **「状态台账」**（`AGENTS.md` 用） | 指同一东西 | 说「状态台账」= 本行「资产与读数台账」，别另造 |
| **锐评结论台账** | `_rigcheck/reports/critique/ledger.json` | `docs/critiques/README.md`（`auto:critique-*`） | 控制台「台账 → 锐评台账」（**只读**，`/api/critique`） |

写路径只有 `infrastructure/reports/critique_log.py --add-round/--add-finding/--set-status`；界面与脚本一律不许写台账。

## 四、形变读数：**四个数别互相冒充**

| 规范词 | 字段 | 是什么 | 不是什么 |
|---|---|---|---|
| **峰值 mm** | `checks.deform_probe.peak_mm` | 全量姿态里 `max_mm` 最大那条 | 不是 `worst[0]`（8 件复算 7 件低报，芳乃 64.87 vs 139.31） |
| **撕边最多姿态** | `worst[0]`（按 `gt_edge` 排序截断的首条） | 超线边最多的那个姿态 | 不是峰值；`failed_poses` 也不是「跑失败」 |
| **超线边（全量）** | `over_total` = Σ 全量姿态 `gt_edge` | 真值 | `over_worst5` / 导出样本 / `worst[:5]` 之和是**子集和**，低报 3.6~16 倍 |
| **超线姿态 N/M** | `over_line_poses`（源字段名 `failed_poses`） | `gt_edge>0` 的姿态数 ÷ 跑成的姿态数 | 不是探针失败数；实测 141~333 / 438 |

## 五、新鲜度：**五种状态各有含义**

| 值 | 判据 | 怎么读 |
|---|---|---|
| `copy_only` | 内容 == 冻结指纹（`files.*_sha`），mtime 晚于固化 | 只是被拷贝过，读数仍对得上所测那份 |
| `content_changed` | 内容 ≠ 冻结指纹 | **读数过期**，探针测的不是现在这份交付件 |
| `unverified` | 无冻结指纹、备份清单也无此文件 | 只有 mtime 证据，判据最弱 |
| `STALE_NO_FROZEN_SHA`（黄） | 无冻结指纹，只能比 `backup_manifest` | 清单被 `doctor` 全树重算 → 判据自证，别当清白 |
| `STAMPED_BASELINE`（黄） | 指纹是 `--stamp-sha` 事后补的（`sha_src=stamped`） | 只覆盖补写以来；要真自证得重跑 `deliver` |

## 六、网格侧：**件 / 壳 / UV 岛 / 段**

| 规范词 | 判据 | 坑 |
|---|---|---|
| **连通壳** | 顶点连通分量（`diagnostics/probes/obj_peek.py` / `part/part_peek.py`） | 「孤岛」指壳，不指 UV 岛；英文代码 `island` 两义（见 §十三） |
| **UV 岛** | UV 展开连通块（`uv/uv_peek.py` / `glb/glb_uv_peek.py`） | UV 岛数 >200 只卡**采样型取色**，不卡结构型分色 |
| **分件** | 交付层面的部件拆分（裙摆/袖子/发束） | 与壳、UV 岛都不是一回事，数量互不相等 |
| **变体** | 同一次生成的多个候选（Tripo 一次 4 版） | 全保留全登记，别挑一版走人 |
| **素材 / 生成源 / 交付件** | 素材 = 生成侧输入（`counted=False` 不计判定）；交付件 = 交付指针指的件 | 结构闸门只扫交付区，素材读数仍进 `gate.json` |

## 七、朝向与左右：**三个同名量，别叫同一个名字**（2026-12-02 加，R35-F1；2026-12-19 补第三义「绕序归一」）

| 规范词 | 指什么 | 机读字段 | 坑 |
|---|---|---|---|
| **朝向轴合规** | 角色面朝方向对不对（本仓基准：Blender +Y = 引擎 −Z = VRM 0.x） | `tools/geometry/facing.py` 的 `facing_spec_ok`（旧名 `canonical_facing`，保留为别名） | 朝向错 = 偏航问题，转 90°/180° 能修 |
| **左右标注 canonical** | `.L` 骨是否落在解剖左手侧（`L = up × f`） | `tools/geometry/facing.py` 的 `l_side` | **左右标签错 ≠ 角色被镜像**；修法是对调骨名 + 镜像权重，转朝向没用 |
| **绕序归一（winding）** | 只出现在 UV 指标层：对 3D 绕序相对邻面反置的面（`winding_reversed`）把 UV 有向面积取负号，再计翻面 | `uv/uv_injectivity.py` 的 `canonical_flipped_faces` / `canonical_mixed_sign_faces` 等，见 §十二 `uv_terms` ⚠ 同名异义 | **不是朝向、也不是左右**；写文档一律写「绕序归一」，别写裸 `canonical`（`term_lint` 对该前缀的标识符豁免，管不到） |

> **为什么单开一节**：前两个量过去都叫 `canonical`，于是同一批 8 件交付件在 `docs/125`（左右标注）
> 标「非canonical」、在 `docs/172`（朝向轴）标「`canonical_facing=true` 全绿」——
> **两处都不算错，但同读会读到两个相反答案**。同理「非 canonical = 绕 Y 差 90°」是误读：
> 90° 偏航是**轴向成族**那件事（Tripo ±X / 混元 ±Z，`docs/184`），与左右标签无关。
>
> 复算：`python _rigcheck/tools/geometry/facing.py <指针件>.glb --json` → 看 `facing_spec_ok` 与 `l_side` 两字段。
> **第三义**（2026-12-19）：`_rigcheck/uv/uv_terms.py` 里 `canonical_flipped_faces` 等一族的 `canonical` 前缀指「3D 绕序归一」，与上面两个量都无关；它藏在代码标识符里、`term_lint` 对标识符豁免，只能在 §十二 指标表靠 ⚠ 同名异义注记拦。**改名前写文档一律写「绕序归一」。**

## 八、锐评台账内部：**三档四态八域**

- 八域（`TAXONOMY`）：结构 / 绑定 / 形变 / 动作 / 贴图 / 文档 / 工具 / 流程。
- 三档（`TIERS`，证据强度）：**已复核**（必挂证据路径）/ 待复核 / 线索。
- 四态（`STATUSES`，处置）：**采纳**（必写 `landed`）/ 拒绝 / 证伪（必写 `falsified_by`）/ 挂起。
- 「未结清」= `is_open()`：挂起，或（待复核/线索 且 采纳）。**拒绝与证伪是终态，不欠账。**

## 九、资产状态（`asset.json` 的 `status`，由事实推导）

`PASS`（全绿）/ `PASS_WITH_LIMITS`（闸门过但有超线姿态，须写进 `known_limits`）/
`BLOCKED`（闸门 FAIL 或绑定不成立）/ `MISSING`（成品或输入丢失）。
`status` 不手填；与 `run.py status` 冲突时以机读为准（`docs/003` 推进规则 4）。

## 十、已知仍不统一、但本轮不动的

- 「读数」vs「探针读数」vs「报告」：`reports/` 下三种文件混称，判据在 `docs/001`，暂不合并命名。
- 「绑定成品」是历史目录名（搬家前布局）；现行交付目录为 `<服装>/绑定工作区（<生成线>）/`（`docs/740`），「交付件」指指针指向的 `.blend/.glb`。
- 台账里 205 处「指针」不做批量替换：按 §一 映射读即可，改写历史文档 = 毁证据快照。
- `.agents/skills/3d-asset-pipeline` 的阶段卡已全部改为 G-前缀文件名（`g0-intake`…`g4-delivery`），工具 `g1gate` / `g1_pick`，贴图观感表 `G2贴图观感.json`；**指代阶段一律写 G-编号**，历史文档里的旧记号只作档案映射。

## 十一、术语歧义机检（2026-12-16 加）

本表与 §十四 的写作规则过去只能靠人记；`_rigcheck/infrastructure/lint/term_lint.py` 把其中
**五条能用上下文判定的高危规则**做成了机检（不改历史，只拦新增）：

| 规则 | 命中 | 应写 |
|---|---|---|
| 裸「岛」 | 未带 `UV` 限定、不在孤岛/半岛/岛屿等复合词里、也不在引号内 | **UV 岛**（UV 单位）或 **壳**（几何单位，见 §六 / §十四） |
| 裸 `canonical` | 未构成标识符（`canonical_facing` 等不算），也不在引号内 | **朝向轴合规**、**左右标注** 或 **绕序归一**（见 §七） |
| 「指针件」 | 旧别名，未在引号/反引号内 | **交付指针**（见 §一；`阶段指针` 不受影响） |
| 裸「利用率」 | 未带 `UV`／`图集`／`信息`／`xatlas` 限定、不在引号内 | **UV 利用率**、**图集利用率**、**面板 Utilization** 或 **xatlas 利用率**（见 §十二） |
| 「UV 块」 | 带 `UV` 限定的 `UV 块` / `UV 块数`，未在引号/反引号内 | **UV 岛**（见 §六 / §十三；裸「块」不单独拦） |

口径与 §十四 一致：围栏代码块、行内反引号、引号内引用不判（引用旧词不是复用旧词）；`--staged` 已接进 pre-commit（只判新增行，`TERM_GATE=off` 可整体关）。**没做成词形机检的三个**是 `覆盖率`、`密度`、`合法`：2026-12-19 实测它们跨义项太散（现役 51 / 69 / 61 处，分布 37 / 30 / 26 个文件：测试覆盖率、索引覆盖率、骨密度、信息密度、URL 合法……），限定词是开放集合，词形规则会变误报机；UV 指标语境下的口径仍由 §十二 `uv_terms` 别名表约束（覆盖率→`covered_frac`、密度→`density_area`、合法→`audit_legal`）。同理 `块`、`翻面`、`接缝`、`指纹` 也不做整词机检（跨义项或开放搭配：可疑块/色块/代码块、网格翻面/形变翻面、UV 接缝/装配缝、文件指纹/缓存指纹），只拦 `UV 块` 这个高置信短语，其余按 §十三 限定写法。

```bash
python _rigcheck/infrastructure/lint/term_lint.py . --staged        # 提交前：只判本次 + 行，有命中 rc=1
python _rigcheck/infrastructure/lint/term_lint.py .                 # 全量：按「文件×规则」对比 termlint_baseline.json，只拦新增
python _rigcheck/infrastructure/lint/term_lint.py . --write-baseline # 清理后重新冻结（基线只应随清理变小）
```

存量（2026-12-16 冻结、12-19 重冻，数字以 `_rigcheck/termlint_baseline.json` 为准）按项目既有棘轮口径冻结——
历史文档不改写，同一文件该类写法变多即红、少了提示下调。

## 十二、UV 指标术语（2026-12-18 加，单源在 `_rigcheck/uv/uv_terms.py`）

UV 链上的数有一类特殊坑：**同一个词算着不同的量**，而且都在「[0,1] 占比」这个区间里，
拿两个不同口径的数字并排一放，看起来像回归、其实是换尺子。2026-12-18 实测：同一个
`cake_v1_packed_legal.obj`，「覆盖率」能读出四个值——

| 口径 | 值 | 备注 |
|---|---|---|
| 解析 UV 面积占比 `uv_area_frac` | 0.4299 | 与 `target_uvarea` 精确吻合，唯一能直接和预算比 |
| 格心栅格 `covered_frac`（`uv_raster_coverage`） | 0.4300 | 与解析差 0.0001 |
| PIL 填充 `coverage_fill`（旧） | 0.5073 | 碎片边界整格计入，虚高 18% |
| 报告里记的 `coverage_1024` | 0.4982 | 2.32× 单 chart 放大之前的值，附在了最终件旁边 |

规律：填充口径的虚高随 chart 碎片化上升（道具 6 chart +1.1%、莲 376 chart +3.5%、
春琉 2,407 chart +10.9%、蛋糕 2,887 chart +18.0%）。**碎片化资产上不能用填充口径（`coverage_fill`）当 UV 面积占比。**

本轮自查出的实际混用（已按本表改正）：

1. 「覆盖 0.4982」→ 该文件是 `uv_area_frac` 0.4299 / `covered_frac` 0.4300。
2. 把 xatlas 的 `utilization` 0.871 与覆盖并列 → 外部算法口径，只能写 `utilization`，禁止跨口径比较。
3. 「occ 799,308」→ `occupied_cells`（含 1px padding 的 3×3 膨胀）；比例是 `occupancy_dilated` 0.762。
4. 「膨胀率 1.2397」→ 实为 chart 数比 `chart_count_ratio`；面积膨胀看 `uvarea_after/uvarea_before`。
5. 「纹素预算 −19%」→ 面积 −19%、线性 −10%（k=0.90），别说成一个数。
6. 「零缩放排料」→ 须写「相对标定后图集的零缩放」；相对原始资产是 k=0.90。

单源与机检：`uv/uv_terms.py` 登记 86 个指标 + 16 条别名，本节表格是生成块 `auto:uv-terms`（`run.py table --write` 重写，`--check` 判漂），`--check`
自检（别名必须指向已登记名、必填字段、同名异义）。`tests/test_uv_metric_terms.py` 把 10 个
公开 API 的**运行时返回键**与词表逐键对账，并对 8 组结构化诊断/漏斗/往返比较契约（`DIAGNOSTIC_KEYS`）逐键检查——新增/改名一个指标却没进词表，测试直接红。
另有一条守卫：全库只允许 `uv/uv_raster_coverage.py` 一处覆盖栅格实现（禁止再写第二套 `_coverage`）。

```bash
python _rigcheck/uv/uv_terms.py --doc     # 打印本节表格（改表请重跑）
python _rigcheck/uv/uv_terms.py --check   # 词表自检
```

<!-- auto:uv-terms -->
| 规范名 | 中文 | 单位 | 阶段 | 公式 / 口径 | 代码位置 | 坑 |
|---|---|---|---|---|---|---|
| `uv_area_frac` | UV 面积占比（解析） | 比值（可 >1，重叠按面累加） | any | Σ 面 UV 面积 / 画布面积；不栅格化、不含 padding | `解析计算（基准脚本 uvarea / calibrate 的 uvarea_after），与 covered_frac 互为对照` | 唯一能直接和 target_uvarea 比的口径 |
| `covered_frac` | 格心覆盖率（栅格） | 比值 0–1 | any | G×G 格心采样，有任意三角覆盖的格 / G²；重叠只计 1 次 | `uv/uv_raster_coverage.py::raster_coverage` | 与解析面积占比差 <0.3% |
| `coverage_fill` | 覆盖面占比（PIL 填充，已弃用） | 比值 0–1 | any | PIL polygon 填充，res-1 缩放，边界整格计入 | `基准脚本 _coverage()（历史口径）` | 碎片 chart 多时虚高：蛋糕 0.5073 vs 格心 0.4300（+18%） |
| `overlap_cells_over_covered` | 覆盖格内重叠格比例 | 比值 0–1 | any | counts>1 的格 / covered 格 | `uv/uv_raster_coverage.py::raster_coverage` | 同 UV 岛自重叠也计入 |
| `max_stack` | 单格最大覆盖层数 | 层 | any | counts.max() | `uv/uv_raster_coverage.py::raster_coverage` | 合法图集应为 1 |
| `occ` | 膨胀掩膜占用格数 | px（1024² 画布） | pack | 排料掩膜按 padding 膨胀后的非零格计数 | `uv/uv_global_pack.py::pack_charts_global → stats.occupied_cells` | 含 padding，不能当覆盖率用；比例看 occupancy_dilated |
| `occupancy_dilated` | 膨胀占用率 | 比值 0–1 | pack | occupied_cells / resolution² | `uv/uv_global_pack.py::pack_charts_global → stats.occupancy_dilated` | 蛋糕 0.762（pad=1，3×3 膨胀）；与 covered_frac 差一个 padding 量级 |
| `density_area` | 面积密度 | unit²/UV² | any | Σ 3D 面积 / Σ UV 面积（逐 chart） | `uv/uv_global_pack.py::calibrate_chart_density → densities_before/after` | 越小 = 单位 UV 承载的 3D 面积越少 = UV 给得越足 |
| `rho_area_px_per_mm` | 纹素密度（面积向） | px/mm | any | (res/unit_to_mm)·sqrt(A_UV/A_3D) | `uv/uv_texel_metrics.py::atlas_texel_stats` | 与 density_area 互为倒数式，别混叫「密度」 |
| `rho_min_px_per_mm` | 最差方向纹素密度 | px/mm | any | (res/unit_to_mm)·σ_min(J)，J=UV 对 3D 的雅可比 | `uv/uv_texel_metrics.py::atlas_texel_stats` |  |
| `min_altitude_px` | 面边最小高度（等效） | px | any | 按面：min_e(2·A_uv/(n·L_e))·res，跨面取 5/50/95 分位（面按 1/n 分摊面积） | `uv/uv_texel_metrics.py::chart_texel_stats` | 最窄面边高代理，不是 chart 物理有效宽度；<1px 即采样会漏 |
| `min_altitude_px_per_face_p95` | 每 chart 最小边高再取低端 5 分位 | px | any | 取各 chart 的 min_altitude_px['5'] 后再做 5 分位：np.percentile(alt_px, 5) | `uv/uv_texel_metrics.py::atlas_texel_stats` | ⚠ 键名写 p95 但实现是 5 分位低尾（95% 的 chart 高于此值），新代码勿按字面理解 |
| `target_density` | 标定目标面积密度 | unit²/UV² | pre_pack | 由 target_uvarea 反解，可带 density_weights 分区加倍 | `uv/uv_global_pack.py::calibrate_chart_density` |  |
| `density_scale_k` | 标定线性缩放 k | 倍数 | pre_pack | k = sqrt(target_uvarea / 当前 uvarea) | `调用侧（基准脚本 k 逐档下探）` | 面积与纹素密度按 k² 变；k=0.90 ⇒ 面积 0.81（−19%），线性 −10% |
| `degenerate_triangles` | 退化三角数 | 个 | any | \|area2\| ≤ zero_tol_eff（默认 1e-12，或 zero_tol_rel×chart UV 面积） | `uv/uv_injectivity.py::audit_faces` | 绝对/相对两套阈值，报告须写用了哪套；绝对 1e-12 与 1e-6 网格 UV 的最小非零 area2 同量级，贴阈值三角在 12 位落盘后可能翻成退化（蛋糕 final 记录 0 非法、回读 4 chart） |
| `flipped_faces` | 翻面数 | 个 | any | signed area2 < 0 的面数 | `uv/uv_injectivity.py::audit_faces` |  |
| `canonical_flipped_faces` | 绕序归一翻面数 | 个 | any | 对 3D 绕序相对邻面反置的面（winding_reversed）把 UV 有向面积取负号（抵消 3D 绕序局部反置），再计 signed area2 < −zero_tol 的面数 | `uv/uv_injectivity.py::audit_faces` | ⚠ 同名异义：这里的 `canonical` 前缀=3D 绕序归一（winding-normalized），不是 017 §七 的「朝向轴合规 / 左右标注」；§七 2026-12-19 已把本义登记为第三义「绕序归一」，写文档一律写「绕序归一」 |
| `overlap_pairs` | 重叠三角对数 | 对 | any | 2D 正面积相交三角对（精确裁剪，非采样） | `uv/uv_injectivity.py::audit_faces` |  |
| `whole_pairs` | 全图重叠对数（含跨 chart） | 对 | any | 全图精确 2D 相交三角对；跨 chart 的另计入 cross_chart_pairs | `uv/uv_legalize.py::whole_atlas_audit` | 合法图集必须为 0；⚠ max_pairs 截断上限（whole_atlas_audit 默认 200000）：值等于 200000 表示「≥200000（已截断）」不是精确对数，cross_chart_pairs 同限，whole_area 只累计已收对；全图扫描跳过 \|area2\| ≤ 2·area_tol 的三角（自身面积 ≤ area_tol，不可能成对），whole_atlas_audit.triangles 是扫描数不是总三角数（蛋糕合法图集 46651 面只扫 46646） |
| `dormant_pairs` | 灰区重叠对（休眠重叠） | 对 | any | 0 < 精确 2D 相交面积 ≤ area_tol 的三角对（被绝对容忍阈值放行的正重叠） | `uv/uv_legalize.py::subthreshold_overlap_audit` | whole_atlas_audit 只把 >area_tol 的对计入 whole_pairs，这类对仍判「合法」但确有重叠；实测蛋糕合法图集 49 对（全在同 chart 内，最大 0.98×tol；chart 2119 的 17402×2009=0.66×tol，17402 一半面积埋在 2009 里，放大 1.24× 即翻非法；修复 SAT/clip_area 浅重叠漏判前 39 对）；⚠ truncated=True 时是枚举到 max_pairs 的下界不是全量 |
| `dormant_cross_chart` | 跨 chart 灰区重叠对 | 对 | any | dormant_pairs 中 chart_a != chart_b 的对数 | `uv/uv_legalize.py::subthreshold_overlap_audit` | 同 chart 折叠 vs 跨 chart 贴边；蛋糕合法图集 49 对全为同 chart（0 跨 chart） |
| `dormant_max_area` | 最大灰区重叠面积 | UV² | any | max(area) over 0 < area ≤ area_tol 的相交对；无则 0 | `uv/uv_legalize.py::subthreshold_overlap_audit` | 与 area_tol 比：越接近 1 越易在缩放/重摊/舍入后翻成 whole_pairs |
| `dormant_flagged` | 高危灰区重叠对数 | 对 | any | area > flag_frac·area_tol 的休眠重叠对数（默认 flag_frac=0.25，离翻线不足 4×） | `uv/uv_legalize.py::subthreshold_overlap_audit` | 0 才说明灰区余量充足；>0 的 chart 属于「合法但不稳」（蛋糕合法图集 5 对） |
| `overlap_faces` | 参与重叠的面数 | 个 | any | 至少命中一对重叠三角的面去重计数 | `uv/uv_injectivity.py::audit_faces` |  |
| `whole_island_mirrored` | 整 chart 镜像 | 布尔 | any | chart 内 signed area 求和 < 0 | `uv/uv_injectivity.py::audit_faces` |  |
| `audit_legal` | 合法（精确） | 布尔 | any | 退化=0 且 翻面=0 且 重叠对=0（whole_atlas_audit 含跨 chart） | `uv/uv_legalize.py::whole_atlas_audit / uv_injectivity.exact_legal` | 只说「合法」不写这三个分项，等于没给口径；内存判定后须对落盘 OBJ 重读复算（重算 legal 才算数） |
| `legal_stable` | 回读合法一致性 | 布尔 | any | 内存 audit_legal == write_uv_obj(12 位)→load_obj 重读后的 audit_legal | `uv/uv_legalize.py::roundtrip_audit` | False = 落盘舍入把合法性判定翻了；交付须 reload_legal=True 且 legal_stable=True |
| `min_abs_area2` | 最小 \|area2\| | UV²（area2 口径） | any | min over triangles \|signed UV area2\| | `uv/uv_legalize.py::roundtrip_audit` | 对照退化阈值 1e-12：≈1× 即刀锋（1e-6 网格 UV 的最小非零 area2 就是 1e-12） |
| `critical_triangles` | 临界三角数（刀锋区） | 个 | any | 0 < \|area2\| ≤ margin_mult·area_tol 的三角数（默认 4×1e-12，含已退化 ≤area_tol 的） | `uv/uv_legalize.py::roundtrip_audit` | >0 表示有三角离退化阈值不足 margin_mult 倍，再导出/舍入可能翻非法 |
| `bad_charts` | 非法 chart 数 | 个 | any | 按 UV 连通域分组后 audit_legal=false 的组数 | `uv/uv_legalize.py::whole_atlas_audit` | 拆点网格上连通域=面，这个数会等于面数，禁用于拆点件 |
| `charts_in` | 输入 chart 数 | 个 | repair | 按 UV 连通域计的输入组数 | `uv/uv_legalize.py::repair_illegal_charts → stats` |  |
| `actual_charts` | 输出 chart 数 | 个 | repair | 修复后 chart 数（拆片后） | `uv/uv_legalize.py::repair_illegal_charts → stats` |  |
| `chart_count_ratio` | chart 数比 | 倍数 | repair | actual_charts / charts_in | `基准脚本（旧键 expansion_rate，命名有误已弃用）` | 不是面积膨胀率；面积膨胀看 uvarea_after/uvarea_before |
| `subcharts` | 拆出子片数 | 个 | repair | Σ 非法 chart 切出的子片 | `uv/uv_legalize.py::repair_illegal_charts → stats` |  |
| `fixed_single_faces` | 单面就地修复数 | 个 | repair | 负面积/退化单面用 make_positive_face_uv 修好的个数 | `uv/uv_legalize.py::repair_illegal_charts → stats` |  |
| `padding` | chart 间距 | px（1024 画布） | pack | 掩膜膨胀半径，两 chart 至少隔 2·padding | `uv/uv_global_pack.py::pack_charts_global` | ≠ margin |
| `margin` | 画布边缘留白 | px | pack | 画布四周保留带 | `uv/uv_global_pack.py::pack_charts_global` | ≠ padding |
| `dilation_ratio` | 掩膜膨胀面积比 | 倍数 | pre_pack | 膨胀后掩膜面积 / 原 UV 面积 | `uv/uv_global_pack.py::estimate_pack_target_range` |  |
| `scale_all` | 统一排料缩放 | 倍数 | pack | shrink_count=0 时为 1.0，否则取最小 chart 缩放 | `uv/uv_global_pack.py::pack_charts_global → stats` |  |
| `shrink_count` | 被缩小的 chart 数 | 个 | pack | scale < 1 的 chart 数 | `uv/uv_global_pack.py::pack_charts_global → stats` |  |
| `zero_scale` | 零缩放排料 | 布尔 | pack | shrink_count=0（scale 全 1）——只相对**标定后图集**成立 | `uv/uv_global_pack.py::pack_charts_global → stats` | 相对原始资产是 k，不是 1 |
| `interior_ratio_pad` | 有效内部像素率 | 比值 0–1 | post_pack | 扣除 pad 环后的内部像素 / 填充像素（按 pad 分别给键 pad1/pad2…） | `uv/uv_texel_metrics.py::atlas_texel_stats → interior_ratio_padN` | 这才是「能不能被采到」的口径，比 covered_frac 小一个 padding 量级 |
| `effective_uv_area_pad` | 有效 UV 面积 | 比值 0–1 | post_pack | interior_px / res²（按 pad 分别给键） | `uv/uv_texel_metrics.py::atlas_texel_stats → effective_uv_area_padN` |  |
| `fraction_rho_min_below` | 纹素密度不足三角占比（未加权） | 比值 0–1 | any | rho_min < 阈值（0.5 / 1.0 px/mm）的三角数 / 全部三角数（np.mean，未加权） | `uv/uv_texel_metrics.py::atlas_texel_stats → fraction_rho_min_below_0_5 / _1` | 三角数占比，不是 3D 面积加权；与 rho_min 分位（3D 面积加权）不是同一口径 |
| `utilization` | xatlas 自报利用率 | 比值 0–1 | pack | xatlas 内部口径（排料后 chart 面积/画布） | `uv/uv_legalize.py::xatlas_pack_existing → meta.utilization` | 外部算法口径，禁与 covered_frac / occupancy_dilated 并列比较 |
| `needle_faces` | 针状面数（按 aspect 分级） | 面 | any | 逐面 aspect = 最长 UV 边² / \|UV 面积²\|（面积²=2·面积）；键后缀 _gt_<L> 为 aspect>L 的面数（默认 100/1000/10000），退化面另计 collapsed_faces | `uv/uv_semantic_check.py::needle_stats` | 上游 xatlas repack 退化三角债：蛋糕输入 616 个>10000 → 链条 225 个；春琉/道具 0 个，莲 1 个(4px) |
| `needle_max_aspect` | 最大面长宽比 | 比值（无量纲） | any | max over 面 (最长 UV 边² / \|UV 面积²\|) | `uv/uv_semantic_check.py::needle_stats` |  |
| `needle_max_edge_px` | 最长 UV 边 | px（图集边长 res） | any | max over 面 max_edge_uv × res | `uv/uv_semantic_check.py::needle_stats` | 蛋糕 guard4 1060px（上游 1419px）；跨整张画布=1060+ |
| `needle_uv_area_frac` | 针状面 UV 面积占比 | 比值 0–1 | any | aspect>最小阈值(默认100)的面 UV 面积 / 全部面 UV 面积（解析，重叠累加） | `uv/uv_semantic_check.py::needle_stats` | 蛋糕上游 7.2e-2 → 链条 5.4e-3；面积占比小但会拖出休眠重叠 |
| `collapsed_faces` | 零面积 UV 面数 | 面 | any | \|UV 面积²\| <= 0 的面数 | `uv/uv_semantic_check.py::needle_stats` | 不计入 aspect 分级 |
| `rescalable_max_scale` | 翻线倍率 | 倍 | any | sqrt(area_tol / 最大休眠重叠面积) = sqrt(1 / dormant_max_frac)；无休眠重叠为 null | `uv/uv_semantic_check.py::semantic_audit` | chart 均匀放大到该倍率即越过 area_tol（蛋糕 1.010，chart 2715）；<1.25 禁止再变换 |
| `out_of_canvas_faces` | UV 越界面数 | 面 | any | 任一 UV 角点 < -eps 或 > 1+eps 的面数（eps 默认 1e-12） | `uv/uv_semantic_check.py::semantic_audit` | 不是合法性问题，但贴图/采样直接不成立 → FAIL |
| `semantic_verdict` | 语义档位 | 枚举 PASS/WARN/FAIL | any | FAIL=硬非法\|回读不稳\|越界；WARN=休眠重叠>0\|枚举截断\|aspect>1000 针状面>0；否则 PASS | `uv/uv_semantic_check.py::semantic_audit` | audit_legal=True 不等于 PASS；交付请报 semantic_verdict + reasons |
| `self_overlap_px` | 同 chart 自交重叠（面积等效纹素） | px（面积等效：UV 重叠面积 × res²） | repair | Σ 精确裁剪的同 chart 重叠三角对交集面积（UV²）× res²；按面积等效纹素计，非栅格计数 | `uv/uv_minimal_repair.py::minimal_repair_uv / relax_self_overlaps` | 同一几何重叠在 4K 下是 2K 的 4 倍；跨分辨率比较用 overlap_pair_area_frac_of_uv / 归一化 UV 面积 |
| `cross_overlap_px` | 跨 chart 超容差重叠（面积等效纹素） | px（面积等效：UV 重叠面积 × res²） | repair | Σ 精确裁剪的跨 chart 重叠三角对交集面积（仅计 > area_tol 的对，UV²）× res² | `uv/uv_minimal_repair.py::minimal_repair_uv` | 与 self_overlap_px 分开统计，不许合并成一个「重叠 px」 |
| `overlap_budget_px` | 重叠预算（面积等效纹素） | px（面积等效） | repair | 调用方传入的 self-overlap-budget-px；仅决定 WARN/FAIL 风险档位，不改变几何事实 | `uv/uv_minimal_repair.py / uv_policy.py 参数` | 预算只能改风险标签，不能当放宽闸门；跨分辨率结论须看归一化重叠面积 |
| `overlap_reduction_pct` | 重叠减少百分比 | % | repair | 100 × (1 − overlap_px_after / overlap_px_before) | `uv/uv_minimal_repair.py::relax_self_overlaps 日志` | 同 res 下比较；4K/2K 同几何的百分比不变但绝对 px 变 4 倍 |
| `overlap_px_before` | 松弛前重叠面积（面积等效纹素） | px（面积等效：UV 面积 × res²） | repair | 逐 chart：松弛前该 chart 同 chart 重叠交集面积 × res²；顶层为各 chart 求和 | `uv/uv_minimal_repair.py::relax_self_overlaps` | 与 overlap_px_after 同口径 |
| `overlap_px_after` | 松弛后重叠面积（面积等效纹素） | px（面积等效：UV 面积 × res²） | repair | 逐 chart：接受/回滚后的同 chart 重叠交集面积 × res²；顶层为各 chart 求和 | `uv/uv_minimal_repair.py::relax_self_overlaps` |  |
| `max_displacement_px` | 局部松弛最大节点位移 | px（res 下） | repair | max over 可动节点 \|\|pos − pos_orig\|\|₂ × res；chart 级为实际位移，顶层预算键为 max_move_px_budget | `uv/uv_minimal_repair.py::relax_self_overlaps` | 与顶层预算 max_move_px_budget 分开命名，避免同名异义 |
| `movable_nodes` | 可动 UV 节点数 | 个 | repair | 按 ring 邻域选取且非锁定边界的节点数 | `uv/uv_minimal_repair.py::relax_self_overlaps` |  |
| `moved_nodes` | 实际移动的 UV 节点数 | 个 | repair | 最终位移 > 1e-15 的可动节点数 | `uv/uv_minimal_repair.py::relax_self_overlaps` |  |
| `charts_attempted` | 尝试松弛的 chart 数 | 个 | repair | 含自交重叠的 chart 数（有重叠才会进入松弛） | `uv/uv_minimal_repair.py::relax_self_overlaps` |  |
| `charts_accepted` | 松弛被接受的 chart 数 | 个 | repair | 严格重叠下降且无翻面/无退化、位移在预算与 bbox 内 | `uv/uv_minimal_repair.py::relax_self_overlaps` |  |
| `charts_rejected` | 松弛被回滚的 chart 数 | 个 | repair | charts_attempted − charts_accepted | `uv/uv_minimal_repair.py::relax_self_overlaps` | 失败自动回滚原 chart，不改变 UV 岛数 |
| `shared_edges` | 共享网格边数 | 条 | repair | 两个 chart 面集合间共享的无向 3D 边数（按顶点索引对） | `uv/uv_chart_merge.py::stitch_pair_diag` |  |
| `chain_edges` | 边界链边数 | 条 | repair | 最大共享边连通分量内、角点收集后进入链的边数 | `uv/uv_chart_merge.py::stitch_pair_diag` |  |
| `same_direction_edges` | 共享边同向数 | 条 | repair | 共享边在两 chart 面绕序中遍历方向相同的条数 | `uv/uv_chart_merge.py::stitch_pair_diag` | 镜像/翻面对称的早期信号，暂不设门 |
| `shared_components` | 共享边连通分量数 | 个 | repair | 共享边按 chart 内连通性分组的组数 | `uv/uv_chart_merge.py::stitch_pair_diag` |  |
| `components_dropped` | 未纳入主链的共享边数 | 条 | repair | shared_edges − chain_edges（只取最大分量） | `uv/uv_chart_merge.py::stitch_pair_diag` |  |
| `skipped_corner_missing` | 缺角点而跳过的链边数 | 条 | repair | 共享边端点不在对应面角点表里的条数 | `uv/uv_chart_merge.py::stitch_pair_diag` |  |
| `skipped_corner_inconsistent` | 角点不一致而跳过的链边数 | 条 | repair | 同一 3D 顶点在 A/B 边界链内对应多个不同 VT 角点 | `uv/uv_chart_merge.py::stitch_pair_diag` |  |
| `before_charts` | 输入 chart 数（小型 UV 岛吸收） | 个 | repair | 吸收前按 UV 连通域计的 chart 数 | `uv/uv_micro_absorb.py::absorb_micro_charts` | 同 charts_in |
| `after_charts` | 输出 chart 数（小型 UV 岛吸收） | 个 | repair | 吸收后 chart 数 | `uv/uv_micro_absorb.py::absorb_micro_charts` | 同 actual_charts |
| `absorbed` | 吸收小型 UV 岛数 | 个 chart | repair | 成功并入邻接 UV 岛并计入 log.accepted 的合并次数 | `uv/uv_micro_absorb.py::absorb_micro_charts` | log.accepted 为前 50 条明细，长度为 absorbed 但截断存储 |
| `micro_charts_total` | 初始小型 UV 岛 chart 总数 | 个 | repair | 初始 groups 中面数 ≤ max_faces 的 chart 数（固定漏斗分母） | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` |  |
| `with_geometric_adjacency` | 有几何邻接的初始小型 UV 岛数 | 个 | repair | 初始拓扑上存在共享焊接 3D 边的邻 chart 的小型 UV 岛数 | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` | 在初始拓扑一次性分类 |
| `with_larger_neighbor` | 有更大邻接 UV 岛的初始小型 UV 岛数 | 个 | repair | 初始邻接 UV 岛中面数严格大于自身的小型 UV 岛数 | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` |  |
| `semantic_allowed` | 语义/材质允许的初始小型 UV 岛数 | 个 | repair | 未被保护规则命中、且存在非保护且材质一致的更大邻接 UV 岛的小型 UV 岛数 | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` |  |
| `semantic_blocked` | 语义/材质被拒的初始小型 UV 岛数 | 个 | repair | 无更大邻接 UV 岛，或目标/全部更大邻接 UV 岛被保护规则或材质不一致拦下 | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` |  |
| `evaluated_pairs` | 进入 merge_engine 的候选对数 | 次/对 | repair | 实际调用 evaluate_pair 的 (小型 UV 岛, 邻接 UV 岛) 对次数（过程计数） | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` | 可与固定分母小型 UV 岛数不同 |
| `stitch_candidates` | 通过缝合生成进入 gate 的候选数 | 次 | repair | absorbed + gate_failed（stitch_failed 不计入） | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` |  |
| `stitch_failed` | 候选生成失败次数 | 次 | repair | evaluate_pair 返回 reason=stitch_failed 的评估次数 | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` | 按原因拆到 stitch_causes |
| `gate_failed` | 质量门拒绝次数 | 次 | repair | 候选生成成功但全部被 gate 拒绝（reason=all_failed）的评估次数 | `uv/uv_micro_absorb.py::absorb_micro_charts → log.funnel` | 按原因拆到 gate_causes |
| `skipped_protected` | 保护规则跳过次数 | 次 | repair | 目标或邻 island 命中保护正则（表情/眼高光/透明/特殊材质）而跳过的计数 | `uv/uv_micro_absorb.py::absorb_micro_charts` | 按邻接 UV 岛候选尝试计次，不是去重 chart 数 |
| `skipped_material` | 材质不一致跳过次数 | 次 | repair | 候选邻接 UV 岛材质集合与目标不一致的跳过计数 | `uv/uv_micro_absorb.py::absorb_micro_charts` | 按候选对计次 |

**禁用/易混别名**

| 别写 | 改写为 | 理由 |
|---|---|---|
| 「膨胀率」 | `chart_count_ratio` | 旧基准键 expansion_rate 实为 chart 数比；面积膨胀须用 uvarea_after/uvarea_before |
| 「expansion_rate」 | `chart_count_ratio` | 命名不副实，历史 JSON 保留，新代码用 chart_count_ratio |
| 「覆盖率」 | `covered_frac` | 必须限定口径：解析面积占比 uv_area_frac / 格心 covered_frac / 已弃用 coverage_fill |
| 「占用率」 | `occupancy_dilated` | 含 padding 膨胀；不含 padding 的是 covered_frac |
| 「利用率」 | `utilization` | xatlas 专用，禁跨口径比较 |
| 「util」 | `utilization` | 同上 |
| 「occ」 | `occ` | stats.occupied_cells 的简称，写报告时用 occupied_cells 或 occupancy_dilated |
| 「密度」 | `density_area` | 必须限定：面积密度 density_area / 纹素密度 rho_area_px_per_mm |
| 「合法」 | `audit_legal` | 须同时给出退化/翻面/重叠三项计数 |
| 「退化」 | `degenerate_triangles` | 阈值口径（绝对 1e-12 或 zero_tol_rel）必须写明 |
| 「零缩放」 | `zero_scale` | 必须带「相对标定后图集」；相对原始资产是 k |
| 「padding」 | `padding` | 与 margin 不同：padding=chart 间距，margin=画布边缘 |
| 「灰区重叠」 | `dormant_pairs` | 被 area_tol 放行的 (0,tol] 正重叠；须与 whole_pairs 分开写 |
| 「休眠重叠」 | `dormant_pairs` | 同「灰区重叠」 |
| 「针状面」 | `needle_faces` | 须写 aspect 阈值（>100/>1000/>10000），否则三个数混叫 |
| 「针状三角」 | `needle_faces` | 同「针状面」；按面计，aspect=最长边²/面积² |
<!-- src: _rigcheck/uv/uv_terms.py=1 -->
<!-- /auto -->

## 十三、2026-12-19 补登记的同名异义对象（翻面 / 接缝 / 块 / 指纹 / 孤岛）

> 触发：清完裸「岛」后做了一次全仓歧义源普查（非归档 tracked md 252 篇）。这几个词各自跨两条业务线，字面读不出取哪一义；除带 `UV` 限定的「UV 块」外都不适合词形机检，只在这里钉写法。实测：翻面 40 处/24 文件，接缝 124 处/44 文件，`块数` 31 处/15 文件，指纹 115 处/41 文件，孤岛 27 处/9 文件。

| 词 | 并存的义 | 怎么写 | 别混 |
|---|---|---|---|
| **翻面** | ① UV 翻面（`flipped_faces`，signed area2<0）② 网格翻面（法线反、布片朝里，`normals_audit`）③ 形变翻面（肘/膝塌陷，局部翻面让 `sd` 符号失效） | 写「UV 翻面」「网格翻面」「形变翻面」 | 裸「翻面」不写进结论 |
| **接缝 / 缝** | ① UV 接缝（chart 边界、选缝、贴图可见性）② 装配/形变缝（头身错位 mm、「接缝归零」「接缝 0mm」） | UV 侧写「UV 接缝」；长度侧写「接缝差（mm）」 | 接缝差单位是 mm，不是图集量 |
| **块 / 块数** | ① 壳（连通块：`components` 返回的「块数」）② UV 岛（旧写 `UV 块` / `焊后 UV 块数`，12-19 起 `term_lint` 拦 `UV 块`）③ 诊断图块（可疑块/色块） | 壳写「壳/连通壳」；UV 写「UV 岛」；诊断图写「可疑块」 | 「块数」必须带限定，不单写 |
| **指纹** | ① 壳稳定键指纹：`(面数, 质心X, 质心Y, 质心Z)` / `shell_slice.fp` ② 文件/像素 sha 指纹（冻结指纹、`backup_manifest`、贴图 REV）③ 读数/缓存指纹（`reports` 白名单、`gate_cache`） | 写「稳定键」「文件 sha 指纹」「缓存指纹」 | 稳定键口径见 §十四 |
| **孤岛 / island** | 中文「孤岛」一律指壳；代码英文 `island` 两义：`uv_island_labels`/`core/uv_island.py` 是 UV 岛，`add_island_bones.py`/`fix_tiny_islands.py`/`core/bmesh_islands.py`（「面连通岛」）是几何孤岛 | 新文写「壳」；英文标识符按模块实义读 | `term_lint` 放过复合词「孤岛」（§十一）；读代码别按名字猜 |

## 十四、壳 / UV 岛 / 稳定键定义（2026-12-19 由 `1069` 合卷）

> 原 `1069` 的三处歧义实例与定义表并入本节；原件入 `_archive/` 保号。写文档或建表只用下表的名称，历史「岛」「UV 块」只作旧称引用。

| 术语 | 定义 | 唯一实现 | 常见误读 → 后果 |
|---|---|---|---|
| 焊 | round4 坐标量化（四舍五入到 4 位小数当键，同键即焊）；**不是距离阈值合并** | `rigcheck_util.weld_key` / `load_obj_faces` | 用 `bmesh.remove_doubles(0.1mm)` → 距离口径，壳数不同 |
| 壳 shell | 0.1mm 焊后 **3D 顶点连通块**：面内相邻顶点建边、union 顶点；**共享顶点即同壳，不要求共享边** | `mesh_topo.component_labels` + `shell_slice.shell_stats` | 按边连通 → 独角兽 426 壳（正确 355），差 71 |
| UV 岛 | loop 邻接：①同面相邻角合并；②**同一网格顶点上 UV(round4) 相同**的角跨面合并；坐标不同=缝 | `uv_peek.uv_island_labels` | 只用 UV 坐标键、不带顶点 → 独角兽 773 UV 岛（正确 749） |
| `岛` / `UV 块`（旧称） | 1112 历史文本与飞书旧列头里的 `岛`，以及旧读数里的 `UV 块` / `UV 块数`，一律指 **UV 岛**，不指几何壳 | — | 读成几何壳 → 把 390 当 390 个 3D 块 |
| 一壳多 UV 岛 | UV 缝的正常结果，不是缺陷 | `uv_peek` 模块文档 | 当成脏数据 → 误判「切坏了」 |
| 开边 | 只被 1 个面使用的边；按边首顶点归到所在壳 | `shell_stats`（`edge_count==1`） | 当「壳的轮廓」或缺陷 → 本模不水密，会误杀全部壳 |
| 非流形边 | 被 >2 个面使用的边 | `shell_stats`（`edge_count>2`） | 当切坏判据 → 1112 已定口径：只判「增量是否只出现在切口带」 |
| 质心 | 焊后代表顶点坐标的**算术平均**，cm，**1 位小数** | `shell_stats` `cx/cy/cz` | 面积加权或留 2 位 → 稳定键对不上，按序号切片必切错 |
| 稳定键 | `面数\|质心X\|质心Y\|质心Z`（1 位 cm） | `shell_slice.fp` | 只用面数 → 并列时不可引用（芳乃 22/65，独角兽 297/355） |

**三处歧义实例（均可复现）**：① 同一列三种名——`1112` §十三 基线表列头写「壳 | 岛」、§十四 写「UV 岛」、飞书壳清单写「UV岛」，三处数值都是 390；② 壳定义漏掉「顶点连通、不要求共享边」，按边连通同网格算 426 壳 vs 项目口径 355，差 71；③ 质心漏「算术平均、1 位 cm」，面积加权 + 2 位重算后稳定键与清单对不上。

**写作规则**：几何单位只写「壳」，UV 单位只写「UV 岛」，不复用单字旧称或 `UV 块`；提到壳须带「顶点连通」，提到质心须带「算术平均、1 位 cm」；面数并列引用壳一律用稳定键，不只用 Sxx；`hair` 是多 UV 岛集合，引用写「N UV 岛 / M 面」。可检索符号：`weld_key`、`component_labels`、`shell_stats`、`uv_island_labels`、`shell_slice.fp`、`稳定键`。
