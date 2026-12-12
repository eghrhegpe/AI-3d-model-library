# 视图自洽闸：把「N 张图是不是同一个东西」做成可回归判据（2026-12-07）

> 一句话：截图链此前只回答「同一机位前后差没差」，回答不了「N 视图彼此自洽」；新增 `view_selfcheck.py` 六条几何/颜色判据（正交标定 / 前背剖面 / 左右镜像 / 连通块 / 反重复 / 色域），真图 PASS、四个反例全报，并接到 `shot_base accept|check --selfcheck`。
> 服役：现役
> 来源：本机实跑（芳乃分色四视图 + 合成反例），承接用户「N 视图自洽是最关键一步」的判断
> 状态：2026-12-07 落地；判据首版阈值按真图标定，语义层（VLM）未做

## 一、为什么要独立一条闸

同一机位比对（`shot_diff` / `shot_track` / `shot_base`）能抓住「这一版相对上一版变了」，抓不住：

- back 被换成镜像的 front（像素差为 0，但语义上不是背面）；
- side 取景缩放 10%（同机位比同一张 side 仍然全等）；
- 某视图多一块碎片/穿模（单视图里“看起来都能解释”）；
- 材质朝错、贴图错位（同机位比对时前后都错，所以“没变化”）。

这些都是**跨视角**才暴露的错。此前只能人肉看四视图（`1112` P6、`1120` 均承认“逐件没签字”）。

## 二、判据（`_rigcheck/view_selfcheck.py`，纯 numpy+PIL，不进 bpy）

| 编号 | 判据 | 口径 | 默认阈值 |
|---|---|---|---|
| C0 | 视图齐全 | 必须含 front/back，总张数 ≥3 | 缺 → `untested`（不冒充 pass） |
| C1 | 正交标定 | 正交组前景 bbox 顶/底差 | ≤ max(2px, 0.2% 高) |
| C2 | 前背剖面 | front/back 逐行宽度（重采样 128 段）Pearson | ≥ 0.90 |
| C3 | 左右镜像 | `left` vs `flip(right)` IoU；只给一侧 → `na` | ≥ 0.90 |
| C4 | 连通块 | 各视图前景块数（块≥0.2% 前景像素）一致 | 完全一致 |
| C5 | 反重复 | 非同源视图对：轮廓 IoU ≥0.97 **且**共同区像素均差 ≤6 | 命中即红 |
| C6 | 色域 | 量化色集合（4bit/通道）Jaccard 最低值 | <0.45 红；0.30–0.45 warn |

三级语义分清楚：`fail`（判红）/ `untested`（输入不够或视图歧义未定，rc=2）/ `na`（判据不适用，不算缺检）。空前景直接 `INPUT_ERROR`，不返回“看起来还行”。

C5 特意做成**双条件**：只比轮廓会把「左右对称的白模」正/背同轮廓误判成重复；真图 front/back 轮廓 IoU 0.866，合成同轮廓异发色样本 IoU 1.000 但像素均差大，必须 PASS。

## 三、读数

真图（`reports/visual_proof/group_color_私服/fanai_groups_{front,back,right,q34}.png`，各 1024²）：

```
C0 pass 4 张 · C1 pass 顶差 0 / 底差 1 · C2 pass 1.000
C3 na（只给 right）· C4 pass 四视图都 1 块 · C5 pass IoU 0.866 · C6 pass 0.67
→ PASS，rc=0
```

反例（同一组真图，把 back 换成 front 的拷贝）：`C5 fail 轮廓 IoU 1.000、像素均差 0.0`，`rc=1`；
`shot_base accept --selfcheck` 在这种输入上**拒绝冻结基线**。

合成反例回归（`tests/test_view_selfcheck.py`，13/13 通过）：复制背面 / 整图缩 0.9 / 加碎片 / 左右错位 12px / 只给 front / 纯背景 / 偏色，逐条命中对应判据。

## 四、接入点

- `python3 _rigcheck/run.py viewselfcheck --shots <dir> [--json out] [--strict]`：`--strict` 只升级**结构性** warn（C4 散件），C6 色域 warn 永不升级（docs/1126 §二）
- `python3 _rigcheck/shot/shot_base.py accept --shots <dir> --name <n> --selfcheck`：**自洽不过就不许冻结**（基线里不该存一份“四视图互相矛盾”的截图）
- `python3 _rigcheck/shot/shot_base.py accept|check --shots <dir> --name <n>`：**默认**先跑跨视角自洽（`fail` → rc=1、`untested`/歧义 → rc=2）；视图不齐或要单机位快判时显式 `--no-selfcheck` 跳过

自动认视角：文件名 `*_front/_back/_left/_right/_side/_q34.png`；`side` 归 `right`。

## 六、补测：剪影层抓不到"深度偏移"（2026-12-07）

用 DeepSeek_Reset 真件渲 4 张正交图（front/back/left/right，640×900，同一 bbox 标定），
再把两只裙前蝴蝶结沿 Y 平移 30mm 重渲一遍：**两组图 `view_selfcheck` 都 PASS，C1–C6 全绿**。
原因不是阈值松，而是**正交剪影对深度偏移是恒等映射**：视觉外壳回投影一定与输入剪影一致，
所以"四视图正交投影能检出悬浮"在纯剪影里不成立——行业里那类检出靠的是变换残余/枢轴/深度渲染，
或者件间接触关系，而不是轮廓本身。

补的第一块 3D 证据闸：`_rigcheck/part/part_gap.py`（不渲染，直接量每个件到其它件的最小距离）。

- 合成反例（立方体 + 球，球离立方体 100mm）：`脱离=2`、`rc=1`，机制成立；
- 真件（40 个件，tol=20mm）：静止 `脱离=0`，最远三件 `SkirtBow_BL 12.4mm / BR 12.2mm / FL 4.3mm`
  ——阈值必须按件类给（蝴蝶结本来就悬 12mm），一刀切会误报。

所以三层顺序应是：**L0 3D 契约（变换/枢轴/零面积/缺材质/件间距）→ L1 图像自洽 C0–C6 → L2 VLM 语义复核**。逐级“为什么选它、结论该写哪一档、边界交给谁”的完整选型依据见 `1157-tiered_test_conclusion_rationale_2026-12-08.md`。

落位（2026-12-07 改进）：

- `shot_base accept|check` 的自洽检查已是**默认开**（`--no-selfcheck` 才跳过），不再是选配；
- `part_gap` 升为 `postbind_suite` 的第三环 **critical**（默认 `--part-gap-tol 25`，可按件名前缀
  `--part-gap-class-tol "SkirtBow=15"` 放宽），`--quick` 也会跑：真件 OK（7.5s），
  合成悬浮件让整轮 `SUITE FAIL`——L0 从此能挡住交付；
- 阈值标定（校服类真件）：DeepSeek_Reset 40 件 tol=25 → 脱离 0（最远 `SkirtBow_BL 12.4mm`）；
  丛雨制服 v4 是**单 Body + 132 个 Rigify `WGT-` 控形件**，控件件默认豁免后只剩 1 件 → 打 `SKIP`
  （件间距离对单件无意义，须先在拆件环节分手套/裙/鞋再跑）；
- 当前缺口：L0 其余五项（变换已应用 / 枢轴在 bbox 内 / 零面积面 / 面缺材质 / 微小孤岛）仍未落工具；
  L2 语义层未做。

## 五、边界与下一步

1. **只判几何与颜色，不判语义**：同一个角色换装、配件缺失、手指数目，这套判据看不出——那层要 VLM + 固定 rubric（输出 schema 化，否则又回到自由目视）。
2. **阈值只按一组真图 + 合成反例标定**：多资产跑一轮再定档；不要拿单例阈值当全库口径。
3. **q34 不参与 C1/C2**：透视视图顶底天然不同（真图 q34 顶 71/底 955），只参与 C4/C5/C6。
4. **`C3` 需要左右两侧**：资产只渲 right 时永远是 `na`，这不是“绿”，要在报告里读 `na` 这一行。
5. 下一步（未做）：接进 `shot_track` 的批量目录比对、默认开闸、以及 VLM 语义层。

## L0 五项契约：分级与四件标定（2026-12-07）

`_rigcheck/asset_contract.py` 已落工具，五项一次全出、一个退出码。按"先标定再锁级"的口径，先以只报告模式跑四件（丛雨私服 / 茉子私服2 / 芳乃私服 / 小春私服 refit），拿到原始数字后再定级。

### 四件读数（`--report-only`）

| 项 | 丛雨（46 件） | 茉子（合并 1 件） | 芳乃（合并 1 件） | 小春（合并 1 件） | 结论 |
|---|---|---|---|---|---|
| transforms | 0 | 0 | 0 | 0 | **四件全 0 → 锁 critical** |
| material | 0 | 0 | 0 | 0 | **四件全 0 → 锁 critical** |
| zero_area | **3 件各 1 面**（arm_L_01 / arm_R_01 / foot_L_01） | 0 | 0 | 0 | 非零 → 保 critical，待查真伪 |
| pivot | 候选 **0**（枢轴/骨架父级全覆盖） | 0 | 0 | 0 | 绑定态恒空 → 保 warning |
| islands | 3 件多岛，最小 **0.337 mm²**（head_09，diag 2.0 mm） | 51 岛，最小 3.86 mm² | 84 岛，最小 2.30 mm² | 0 多岛 | 按 1 mm²/2 mm 硬线只命中 1 件 → 保 warning |

### 两条标定结论（比读数本身更重要）

1. **绑定态资产大多是"合并单体"**（茉子/芳乃/小春都是 1 个 mesh），四项里三项天然为 0，契约几乎没有区分力。真正有区分力的是**拆件阶段**（丛雨那份 46 件的 blend）。所以契约应挂在"拆件完成 → 绑定前"这一步跑，而不是只跑成品。
2. **枢轴在绑定态 0 候选**：所有网格都已父级到骨架或带 ARMATURE 修改器，脚本的 `pivot_candidates()` 会全部跳过。这不是漏检，是设计上"枢轴只对要独立旋转的件有意义"；也正因如此它只能留在 warning 档。

### 分级落定

| 项 | 级别 | 依据 |
|---|---|---|
| transforms | critical | 四件全 0，数学无歧义 |
| material | critical | 同上 |
| zero_area | critical（`--zero-area 1e-10`） | 丛雨 3 面命中，属真退化 warrant 查 |
| pivot | warning（`--pivot-mode critical` 可升级） | 绑定态 0 候选；合法外置枢轴需白名单 `--pivot-allow` |
| islands | warning（`--tiny-mode warn`，默认） | 1 mm²/2 mm 硬线仅命中 1 件，需人看一眼再决定 strict |

### 退出码契约（实测）

- 脚本内 `SystemExit(1)` 只在 critical 计数 > 0 时触发；`--report-only` 恒 0。
- **调用侧必须带 `--python-exit-code 1`，且必须排在 `-P` 之前**：实测 `blender -b x.blend -P s.py --python-exit-code 1`（flag 在后）抛异常仍 rc=0，把 flag 挪到 `-P` 前面才 rc=1。Blender 按命令行顺序解析，写在 `-P` 后等于没写。
- 实测：丛雨（zero_area + strict 岛）→ **exit 1**；芳乃 → **exit 0**。

    blender -b x.blend --python-exit-code 1 -P _rigcheck/asset_contract.py -- --json r.json

### 待办

- 丛雨 3 个零面积面的来源（切件时产生还是导入自带）；确认后决定是否加"零面积面必须 0"的硬闸。
- head_09 那个 0.337 mm² 岛是什么（碎屑 or 合法小件），确认后才好把 islands 升 strict。

### 挂载与两条诊断（2026-12-07 续）

按"挂载优先、查证并行"执行：契约已挂到 `bind_flow` 的**拆件出口**（`01_parts.blend` 产出后、绑定前），以 `--report-only` 跑，不阻断。

**挂载点**：`_rigcheck/bind/bind_flow.py` 段 1.2 `_run_split_contract()` → 调 `_rigcheck/split/split_contract.py`（五项复用 `asset_contract.py`，多两条诊断），产物 `01_parts_contract.json`，manifest 记 `split_contract` 阶段。实测回传 `{'rc':0,'verdict':'FAIL zero_area（只报告）','critical':['zero_area']}`。

**D1 零面积面来源（丛雨 · 拆件态 46 件，件名 other_04/05/10）**

| 件 | dissolve 前 | 1e-6 后 | 源 blend（丛雨-和服3，27,703 面） |
|---|---|---|---|
| other_04 | **2** | 1 | 合计 **3 面** |
| other_05 | 1 | 0 | （同上，未拆分对象） |
| other_10 | 1 | 0 | |

- 拆件态合计 **4 面**，源件合计 **3 面** ⇒ **3 面是导入自带（+1 由切件产生）**，不是绑定流程引入的；
- 在源件上 `dissolve_degenerate(dist=1e-6)` 三段扫描：`1e-6 → 0 面`、`1e-5 → 0 面`、`1e-4 → 0 面（少 5 面）`、`1e-3 → 0 面（少 2,002 面）`。**1e-6 就能清零且不掉面**，代价为零。
- 结论：zero_area 维持 critical 是对的（切件真会多造 1 个），但应在拆件入口加一道 `dissolve_degenerate(1e-6)` 清掉导入自带的 3 个，让 critical 只对"流程新产生"报警。

**D2 微小孤岛隔离度（绑定态）**

| 件 | 最小岛 | 距其余几何 | 判读 |
|---|---|---|---|
| head_09 | 0.337 mm² | **1.23 mm** | 落在"贴着表面"的 1–2 mm 带内 → **大概率是合法小件**（睫毛/毛边） |
| head_05 | 1.333 mm² | 0.46 mm | 明确依附，合法 |

- 判据按"是否是该件应有的结构"而非绝对面积：head_09 贴面 1.23 mm，无拓扑连接但距离在视觉特征范围内 → 判合法。
- ⇒ **islands 保持 warn 不动**，不升 strict。孤岛阈值 1 mm²/2 mm 保留作提示线。

**D2 的一个实现坑（已修）**：初版岛检测按"共享顶点"并查集，会把相邻岛并掉（head_09 报 0 件）；必须按**共享边**连通才与 `asset_contract.islands_of` 同口径。改后 head_09 才露出来。

**壳口径必须写死（2026-12-08）**：同资产用两种口径会得到两套数字——茉子 face 51 壳 / vertex 26 壳，芳乃 84 / 63，芦花 136 / 72。原因是 vertex 口径把只共一个顶点的贴面（纽扣、领带、荷叶边）焊进主体壳：茉子实测 4 组混合，最大组 11,891+522+285+192+184+182。因此：

- `_rigcheck/topology.py` 是唯一实现，`SHELL_DEF = "face"`（面-边连通，与 `asset_contract.islands_of` 同口径）；
- 契约 JSON 固定写 `shell_def`，`test_gate_regression.t_clean_green` 断言它等于 `face`；
- **壳数只在 `shell_def=face` 下可比**；引用历史读数（26/63/72）时必须标注口径，不得与 51/84/136 直接对比。

**下一步**（按数据收口）

1. 拆件入口加 `dissolve_degenerate(1e-6)`（只清导入自带那 3 个，不动别的）；
2. 那个"切件新造"的零面积面（other_04 剩下的 1 个）单独查是哪一步产生（`part_split` 的哪个算子）；
3. 契约从 `--report-only` 切成"critical 拦住"，先只拦 zero_area，跑一轮看看会不会误拦。

### ①入口清理上线 + ②来源订正（2026-12-07 续）

**先订正一条错结论**：上一节说"拆件态 4 面、源 3 面，切件新造 1 面"——**不成立**。把 flow_t 各阶段摊开看：

| 阶段 | 面数 | 零面积面 |
|---|---|---|
| `00_src` | 27,706 | 3 |
| `00_src_tex`（三角化后） | **50,956** | **4** |
| `01_parts` | **50,956** | **4** |

`01_parts` 由 `00_src_tex`（三角化版）而来，面数一致、零面积面 **1:1 继承** ⇒ **拆件新造 0 个**；那多出的 1 个是 **tex 阶段三角化**把一个退化四边形拆成三角形时产生的。前后面数都不是同一版，不能直接比 4 与 3。

**① 入口清理（已上线 `_rigcheck/part/part_split.py`）**

- 第一道 `dissolve_degenerate(dist=1e-6)`：`4 → 1`；
- 第二道针对残留：那条是 **3 个共线顶点组成的薄片**（边长 0.49/0.98/1.46 mm），边长远大于 1e-6，dissolve 根本碰不到；改用 `bmesh.ops.collapse` 把它的边并成一个点 → `1 → 0`。
- 两道合计：`clean degenerate 4 → 0`，46 件不变，顶点 26,344 → 26,342（并掉 2 个重复点），`maxdelta 0.0 mm`，顶点守恒通过。

**复检**（清理后重拆 → 契约只报告）：`zero_area 0 件`，只剩 `WARN islands`——就是那两块贴面的小件（1.33 mm² @0.46 mm、0.337 mm² @1.23 mm），判定不变。

**结论**：zero_area 的红线现在建在干净基线上——入口清掉了继承来的退化，拆件本身不造新面；此后任何零面积面出现都是真回归，可以放心从 `--report-only` 切到拦截。

### 切线：zero_area 首次真正阻断（负向用例在前）

**本轮只拦 `zero_area`**（`--block zero_area`）：transforms / material 虽然在四件上全 0，但这轮只验证"拦截路径通不通"，两项仍留 report 档，下一轮再开。已在 `bind_flow` 段 1.2 写死 `--block zero_area`，避免以后有人以为它们已经在拦。

**负向用例（红线带电的证据）**

在清理后的 `01_parts` 副本里注入一个三共线顶点面（`(0.100,0.5,1.0)/(0.101,…)/(0.102,…)`，零面积），跑契约：

| 用例 | 退出码 | 判词 |
|---|---|---|
| **注入退化面 + critical** | **1** | `FAIL zero_area`（点名 other_01） |
| 注入退化面 + `--report-only` | **0** | `FAIL zero_area（只报告）` |
| 丛雨（入口清理后重拆） | **0** | `WARN islands` |
| 芳乃（合并单体） | **0** | `OK` |

第二行是关键语义：**report-only 下判词可以是 FAIL 但 rc=0**。下游若解析 verdict，必须以 rc 为准，别把 report-only 的 FAIL 当阻断，也别把 rc=0 当"检测通过"。

**调用侧确认**：`bind_flow._run_split_contract()` 走 `bpy.app.binary_path -b … --python-exit-code 1`，异常兜底与脚本内 `SystemExit(1)` 双保险。实测挂载点：`BAD → rc 1 / critical ['zero_area']`、`OK → rc 0 / WARN islands`；`bind_flow` 在 rc≠0 时打印"拒绝进绑定"并 `return 1`。

**缓存确认**：契约读的是本轮刚产出的 `parts_path`（同一 `work` 目录、manifest 里带 `sha256` 与 `01_parts_contract.json` 路径），不是旧产物。

### 全量开：transforms / material 负向用例 + 分步切（2026-12-07 收尾）

**负向用例（一次注入，两线同验）**：在清理后的 `01_parts` 副本里给 `other_01` 设 `location=(0.01,0,0)`、`rotation=(0,0,0.1 rad)`、`scale=(1.1,1.0,1.0)`（**非均匀缩放**，绑定阶段最危险的残留，会引入剪切），同时清空 `other_02` 的材质槽（每个面的 `material_index` 都越界）：

| block | 退出码 | 判词 | 点名 |
|---|---|---|---|
| `transforms` | **1** | `FAIL transforms` | other_01 `[1.1, 1.0, 1.0]` |
| `material` | **1** | `FAIL material` | other_02 `None` |
| `zero_area`（对照） | **0** | `WARN transforms,material,islands` | 两项仍被检出，只是不拦 |

说明拦截路径是"每项独立带电"，不是靠某个隐式的合并单体豁免。

**分步切（一次只加一个变量）**

| 步 | block | 丛雨（46 件） | 茉子 | 芳乃 | 小春 |
|---|---|---|---|---|---|
| A | zero_area,transforms | 0（WARN islands） | 0 | 0 | 0 |
| B | zero_area,transforms,material | 0（WARN islands） | 0 | 0 | 0 |

`bind_flow` 已改为 `--block zero_area,transforms,material`，阻断信息改为打印具体 `critical` 列表。

**门禁分三类（写进 L0 口径，后续新增 check 先问归属）**

| 类 | critical | 失败模式 | 修复策略 |
|---|---|---|---|
| 拓扑退化 | `zero_area` | 零面积面 → NaN 法线 / 物理/LOD 静默失败 | 入口 dissolve+collapse（已上线） |
| 结构变换 | `transforms`（+`pivot` 归此类但需人工判读，warning） | 未应用缩放/旋转 → 引擎里尺度错、绑定剪切 | 应用变换；pivot 合法外置走白名单 |
| 材质绑定 | `material` | 槽空 / index 越界 → 导出后无贴图 | 补槽或重指 index |

`islands` 属"结构类但需人工判读"的附注档：0.337 mm² 贴面 1.23 mm 的那块判合法小件，故留 warning。

### 三条护栏型小补（2026-12-07）

**① 单位尺度挂进 transforms（同一 critical 档的第二条子检查）**
`abs(scene.unit_settings.scale_length - 1.0) > 1e-6` 即报 `UNIT_SCALE`。动机：obj.scale 全 1 但 scene 带 0.01（厘米存成米）时，`remove_doubles` 间距、dist 阈值、碰撞壳尺寸全在错空间执行，且脚本静默 exit 0 —— 与"恒 0 假阴性"同类风险。负向：`parts_unit.blend`（只改 scale_length=0.01）→ rc=**1**、`FAIL UNIT_SCALE scene.scale_length=0.01`；obj.scale 仍全 1，证明它是独立捕获路径。

**② 阻断日志区分均匀/非均匀缩放**
TRANSFORMS 行末尾加 `【均匀】/【非均匀】`（判据：三轴 |s| 的 (max−min)/max > 1e-3）。非均匀附注"apply 后还需复查骨骼继承链剪切"——Blender 骨骼 Inherit Scale=Full 下，非均匀缩放 + 子骨骼局部旋转会重新引入剪切，Fix Shear 只能处理一部分；VRM 对 Root 旋转/缩放有默认值硬要求。实测 `scale=[1.1,1.0,1.0]` 标【非均匀】，修复成本与均匀缩放不同，日志直接可判。

**③ islands 从"全量列出"改"基线增量"**
`--baseline <json>`：首次运行写基线（按件 `islands` + `min_area_mm2`），之后只在**岛数变多**或**最小岛面积缩小 20%+** 时报 `NEW`。`bind_flow` 自动传 `work/01_parts_islands_baseline.json`，并把新增数写进 manifest 的 `new_islands`。**不改 rc 语义**：新增孤岛仍只记 WARN 计数，不阻断。
验证：`parts_clean.blend` 建基线（3 件有岛）→ 注入一个悬空 4.5 mm² 三角 → 同一基线跑出 `NEW other_01 岛数变多：岛 4（基线 3）`，manifest `new_islands=1`、rc 仍 0。

**四件回归（新逻辑下）**

| 资产 | 跑的文件 | rc | 判词 | new_islands |
|---|---|---|---|---|
| 丛雨 | 清理后 `01_parts`（46 件） | 0 | WARN islands | 0 |
| 丛雨 | 原始 `congyu_tpose_p2_bind.blend` | **1** | FAIL zero_area（arm_L_01/arm_R_01/foot_L_01 各 1 面） | 0 |
| 茉子 | 绑定态合并单体 | 0 | OK | 0 |
| 芳乃 | 绑定态合并单体 | 0 | OK | 0 |
| 小春 | 绑定态合并单体 | 0 | OK | 0 |

原始 blend 那行 rc=1 不是误判：入口清理在 `part_split` 里，原始绑定产物本就带 `00_src` 遗留的 3 个零面积面；契约挂在**拆件出口**，看到的是清理后的 46 件。若有人把契约直接指向原始绑定 blend，它正确地拦下来——这正好是"红线带电"的一个真实样本。

### 护栏加固（三条，2026-12-07 收口）

**① 原始 blend 的 rc=1 固化为回归断言**（`_rigcheck/tests/test_gate_regression.py`）
双向回归，4 项：

| 用例 | 断言 |
|---|---|
| `t_mount_point`（秒级，静态） | `bind_flow` 仍挂 `01_parts`、落盘 `01_parts_contract.json`、`--block zero_area,transforms,material` |
| `t_raw_red`（真跑） | 原始 `congyu_tpose_p2_bind.blend` **rc=1**，且点名 arm_L_01 / arm_R_01 / foot_L_01 |
| `t_clean_green`（真跑） | 清理后 46 件 **rc=0** |
| `t_crash_fail_closed`（真跑） | 注入 RuntimeException 后 **rc=97** |

意图：若谁把挂载点从"拆件出口"改回"原始 blend"，`t_raw_red` 会从 1 变 0，测试立刻红——把"这个文件本来就会红"从人记忆变成断言。`python3 _rigcheck/tests/test_gate_regression.py --blender` 4/4 PASS。

**② 孤岛基线加 `lost_islands`，防"回落再回升"误读**
基线 JSON 加 `_meta{ts,count}`；岛数变少记 `LOST` 并回写基线，manifest 加 `lost_islands`。实测序列 4→3→4：先 `回落 1 件 / LOST other_01 岛 3（基线 4）`，再 `新增 1 件 / NEW other_01 岛数变多：岛 4（基线 3）`。人能看到"回落再回升"，不会误判成持续增长。rc 语义不变。

**③ 非均匀缩放的复查动作写进日志**
TRANSFORMS【非均匀】行下方直接打印可粘贴片段：

```python
for pb in arm.pose.bones:
    m = pb.bone.matrix_local.to_3x3()
    err = (m.transposed() @ m - Matrix.Identity(3)).determinant()
    # |err| > 1e-4 即该骨骼带剪切
```

**④ 顺带发现的真实坑：脚本崩溃时 Blender 返回 0**
给 `split/split_contract.py` 加 `raise RuntimeError` 验证，在 `--python-exit-code 1` 下 Blender **仍返回 0**（异常只打印不传播）——这就是"恒 0 假阴性"的又一条通道。已在 `__main__` 加 try/except BaseException → `os._exit(97)`（SystemExit 原样透传），实测崩溃 rc=97。今后任何 critical 脚本都应按此 fail-closed，别依赖 `--python-exit-code` 兜底异常。

### 退出码三分表（不要混用）

| rc | 含义 | 下游动作 |
|---|---|---|
| 0 | 契约通过（可带 WARN islands 等非阻断项） | 放行 |
| 1 | critical 触发，**资产不达标** | 拒绝进绑定；`bind_flow` 直接 return 1 |
| 97 | **脚本自身崩溃**（infrastructure failure） | 同样拒绝，但按"基础设施异常"告警，别计入资产不达标统计 |

97 由 `split/split_contract.py` 的 `__main__` 兜底产生：`except BaseException → traceback.print_exc() → flush → os._exit(97)`；`SystemExit` 原样透传，所以正常的 0/1 不受影响。

**参数顺序实证（5/5 通过，`tests/test_gate_regression.py`）**

| 写法 | 未捕获异常退出码 |
|---|---|
| `-b x.blend -P s.py --python-exit-code 1` | **0**（flag 被忽略） |
| `-b x.blend --python-exit-code 1 -P s.py` | **1** |
| `-b x.blend -P s.py` | 0 |

这条顺序规则已写进断言（`t_flag_order`），并且在 `t_mount_point` 里静态检查 `bind_flow` 的 flag 位置，防止回退。

### 调用点全量审计（2026-07 收口）

静态审计脚本 `t_all_callers_flag` 扫 `_rigcheck/**/*.py` 里所有真实 subprocess Blender 调用（列表字面量含 `-P` 或 `--python`），断言两件事：**带 `--python-exit-code`**、**排在 `-P`/`--python` 之前**。当前 20 个调用点全部合规。

本轮补上 flag 的独立调用点（此前崩溃会静默返回 0）：

| 文件 | 处数 | 用途 |
|---|---|---|
| `postbind_suite.py` | 4（绑后出图/剪影回归/逐件隔离/优先级） | 绑后全量跑图评分 |
| `viewer_serve.py` | 4（part_color/mesh_render/anim_defect_export/defect_export） | 网页预览与缺陷导出 |
| `e1_gate.py` | 1（part_color 全模型正面图） | E1 手部主判据 |
| `batch_shots_backfill.py` | 1（shot_turnaround） | 六视图补渲 |
| `hy31_bind_lab.py` | 1（glb_probe --poses） | Hy3D 实验 |
| `piece_texture.py` | 2（pack/render） | 分件贴图 |
| `tests/test_piece_snapshot.py` | 1（_bpy_piece probe） | 19 项快照 |

顺序结论：flag 放最前（`blender --python-exit-code 2 -b …`）与放 blend 之后（`blender -b x.blend --python-exit-code 2 -P …`）实测都生效；**唯一不能放的是 `-P` 之后**。另注意 `-b` 会吞下一个参数当 blend 路径，所以 `-b --python-exit-code 2 x.blend` 这种写法会让 Blender 认不出场景（run.py 12-06 已实测）。

**测试定位说明**：`t_flag_order` 断言的是当前 CLI 解析行为的快照；若 Blender 将来允许 flag 出现在 `-P` 之后，该断言会失败并提示复核，属预期。`t_mount_point`/`t_all_callers_flag` 防的是仓内回退，不是 Blender 行为变化。

**清理样本 fixture**：`rigcheck-dist/…/.work/fixtures/01_parts_clean.blend`（46 件、入口清理 4→0）不落 git；缺失时 `ensure_clean()` 用 `tests/make_clean_fixture.py` 从 `flow_t/01_parts.blend` 重建，保证回归可在任意机器自愈。

### rc=2 的语义收窄 + fixture 哈希 + canary（2026-12-07）

**rc=2 同时有两个来源**：脚本未捕获异常、argparse 拒绝参数（命令拼错）。两者消费方式不同，所以判定规则固化成 `_rigcheck/gate_rc.py`：

| rc | classify | 判别方式 | 消费 |
|---|---|---|---|
| 0 | `ok` | — | 放行 |
| 1 | `asset_fail` | — | 拒绝，资产不达标 |
| 2 | `infra_crash` / `usage_error` | stderr 有 `Traceback (most recent call last)` → 崩溃；没有 → 调用错误 | 崩溃看日志；调用错误改命令重跑 |
| 97 | `infra_crash` | 契约脚本 `os._exit(97)` | 基础设施失败 |
| 124 | `timeout` | 包装层超时 | 重跑或调时限 |

`postbind_suite.verdict_of(rc, txt)` 已改为走这个分类器：rc=2 且有 Traceback 显示 `CRASH`，否则 `USAGE`，不再一律 `USAGE`。6 个分类断言在 `t_rc_classify` 里。

**fixture 来源哈希**：`tests/make_clean_fixture.py` 生成 `<fixture>.manifest.json`，记 `src_sha256` / `out_sha256` / 清理计数。测试对 `_rigcheck/tests/fixture_contract.json`（入库）做比对：`flow_t/01_parts.blend` 被改动则直接红，而不是等契约读数变了才发现源被动过。现登记源 sha `951a278797ed…`、46 件、4→0。

**canary**（`_rigcheck/tests/canary_raise.py`）：只 raise，不依赖业务代码；跑 `--python-exit-code 2` 断言 rc=2 且消息可见。与 `t_flag_order` 互补：后者防"位置写错"，前者防"Blender 版本升级后 flag 语义变了"。21 个调用点里新增的就是它。

**两层回归（按启动成本切分）**

| 层 | 命令 | 项数 | 耗时 | 建议 |
|---|---|---|---|---|
| 静态/纯 Python | `python3 _rigcheck/tests/test_gate_regression.py` | 4 | 秒级 | 每次提交跑 |
| Blender 真机 | `… --blender` | 9 | 约 2–3 分钟 | 发布前 / 按需 |

静态层包含：挂载点+flag 位置、21 个调用点 flag 审计、fixture 源哈希、rc 分类。Blender 层再加：原始 rc=1、清理后 rc=0、崩溃 rc=97、canary rc=2、flag 顺序 A/B。

### 分类器兜底 + 派生摘要 + canary 档位（2026-12-07 收口）

**rc 分类器的保守兜底**（`gate_rc.py`）

| 输入 | 判定 |
|---|---|
| 0 / 1 / 97 / 124 | ok / asset_fail / infra_crash / timeout |
| 2 + `Traceback` / `Segmentation fault` / `Killed` / `MemoryError` / `Fatal Python error` | infra_crash |
| 2 + 其它 | usage_error |
| 137 / 139 / −9 / −11 | infra_crash（信号杀，stderr 常无 traceback） |
| **其它未知非零** | **infra_crash**（保守侧：宁可看日志，也不让人以为改参数就能过） |

11 个断言在 `t_rc_classify`；`postbind_suite.verdict_of` 直接复用 `gate_rc.label()`（保留 rc=3 → FAIL 的历史特例）。

**fixture 派生摘要：字节不可比，几何可比**

实测同一源连续两次构建：blend 字节 sha 不同（`ef45266e…` vs `d7526089…`，blend 内含会话 UUID/时间戳），但**几何摘要相同**（`3f2af472…`）。因此 `tests/make_clean_fixture.py` 增算 `geom_sha256`（按件名排序的顶点坐标 + 面索引），登记进 `fixture_contract.json`：

- `src_sha256` 变 → 源被改（先红在 fixture 层）；
- `src` 不变而 `geom_sha256` 变 → 派生过程非确定性（修派生，不要更新登记值）。

**canary 的运行档位**（明写进脚本 docstring）
- 每次 Blender 版本升级后手动跑一次；
- 发布前的 `--blender` 层自动带跑；
- 不进每次提交的静态层。

**manifest 直接带分类结果**：`01_parts_contract.json` 增 `rc_class`（`ok` / `asset_fail` / `ok_report_only`），`bind_flow` 的 gate 段增 `rc_class`（`ok` / `asset_fail` / `infra_crash`）。下游读字段即可决定"拒绝"还是"拒绝并单独告警"，不必再解析 stderr。

**让"字段化"真正闭环（2026-07 收口补丁）**

- `bind_flow` 的 gate manifest 不再自己写 `"infra_crash" if rc==97 else …`（那是在复制分类逻辑，且漏掉 rc=2 的崩溃/用法二分）；改为**读 `01_parts_contract.json` 的 `rc_class` 字段**，字段缺失时才回退 `gate_rc.classify(rc, stdout+stderr)`（带日志，才能区分 2 的两种来源）。
- 实测：清理后 `rc_class=ok`；原始 blend `rc_class=asset_fail`。
- stderr 解析现在只存在于 `gate_rc.classify()` 内部（这一个函数），下游一律读字段：`verdict_of` 走 `gate_rc.label()`，绑流读 `rc_class`，manifest 落 `rc_class`。
- `geom_sha256` 的确定性前提已写进函数 docstring：6 位小数舍入与件名排序在当前 Blender 版本内稳定；跨大版本摘要漂移时先核这两条，再判"派生不确定"。

### rc_class 字段的合法值护栏 + 回退路径带电（2026-07 收尾）

**合法值集合**（`gate_rc.LEGAL`）：`ok` / `asset_fail` / `infra_crash` / `usage_error` / `timeout` / `ok_report_only`。

`gate_rc.resolve(manifest, rc, log)` 的三条路径：
1. 字段存在且在 LEGAL 内 → 直接用；
2. 字段缺失 → 回退 `classify(rc, log)`（**必须带日志**，否则 rc=2 会被判成 usage_error）；
3. 字段存在但值非法 → 抛 `ValueError`，**不透传**（防旧代码/并行会话写入的污染字符串被下游当成真值）。

`bind_flow` 已改走 `resolve()`，不再自己拼 rc_class。

**回退路径的负向用例**（`t_rc_resolve`，7 条 + 4 条非法值）：
- `{}` + rc=2 + Traceback → `infra_crash`（回退判崩溃）
- `{}` + rc=2 + `usage:` → `usage_error`（回退判用法错误）
- `{}` + rc=97 / 137 → `infra_crash`
- `{"rc_class": "ok/timeout/ok_report_only"}` → 原样采用
- `{"rc_class": "FAIL"/""/"crash"/"ok "}` → `ValueError`

这条用例的意义和 zero_area 的负向用例一致：字段永远都在时，回退分支就是死代码；只有构造"字段被删"的 manifest，才能证明回退真的带电。静态层现为 5 项，5/5 PASS。

**实跑复核**：清理后 `rc_class=ok`、原始 blend `rc_class=asset_fail`，字段贯通未破。

### 退出码语义总表（冻结，单一事实源 = `_rigcheck/gate_rc.py`）

| rc | 标签 | 下游动作 | 判别 |
|---|---|---|---|
| 0 | `ok` | 放行 | 固定 |
| 1 | `asset_fail` | 拒绝（资产不达标） | 固定 |
| 2 | `infra_crash` | 拒绝并告警（脚本崩溃） | stderr 有 Traceback / Segmentation fault / Killed / MemoryError / Fatal Python error |
| 2 | `usage_error` | 拒绝（改命令重跑） | 上面关键词都没有 |
| 97 | `infra_crash` | 拒绝并单独告警 | 契约脚本 `os._exit(97)` |
| 124 | `timeout` | 拒绝（重跑/调时限） | 包装层超时 |
| 137 / 139 / −9 / −11 | `infra_crash` | 拒绝并告警（OOM / SIGSEGV） | 信号退出，常无 traceback |
| 其它非零 | `infra_crash` | 保守归工具错误 | 默认分支 |

`ok_report_only` 是 manifest 专用标签（report-only 时 verdict 可为 FAIL 但 rc=0），不参与 rc 映射。

**维护约定（写进 gate_rc docstring 与本节）**：新增 rc 或标签时同步改三处 —— `RC_FIXED`（可确定的 rc→标签）、`LEGAL`（合法标签集）、这张表。`classify` / `resolve` / `label` 全部从 `RC_FIXED`/`LEGAL` 派生，不允许出现第二份映射。

**交叉校验**：字段存在且合法时，若 rc 属于 `RC_FIXED` 且标签与之不符 → `ValueError`（与非法值同一条拒绝路径）。`ok_report_only` 豁免。实测 4 条矛盾组合（`ok`+rc1、`asset_fail`+rc0、`timeout`+rc0、`infra_crash`+rc0）全部被拒。

`postbind_suite` 的 rc=3 → `FAIL` 是历史特例，在 `verdict_of` 里显式分支，不归入 gate_rc。
