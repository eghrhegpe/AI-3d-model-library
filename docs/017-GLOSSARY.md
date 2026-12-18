# 017 — 术语表（全仓唯一规范词表，2026-12-01 建）

> 摘要：**术语表**：交付指针 vs 阶段指针、闸门 vs gate、两个台账、四个形变数、五种新鲜度、朝向轴 vs 左右标注——规范词 + 别名映射（附各词全仓实测次数与复算命令）
> 服役：现役
> 来源：本机实测（R7-F17/R21-F7 结清件；2026-12-02 加 §七 R35-F1 消歧）
> 状态：12-01 建 / 12-02 补 §七 / 12-16 补 §十一（机检） / 12-18 补 §一 G/S 旧别名映射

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

写路径只有 `critique_log.py --add-round/--add-finding/--set-status`；界面与脚本一律不许写台账。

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

## 六、网格侧：**件 / 壳 / 岛 / 段**

| 规范词 | 判据 | 坑 |
|---|---|---|
| **连通壳** | 顶点连通分量（`obj_peek.py` / `part/part_peek.py`） | 「孤岛」指壳，不指 UV 岛 |
| **UV 岛** | UV 展开连通块（`uv/uv_peek.py` / `glb/glb_uv_peek.py`） | 岛数 >200 只卡**采样型取色**，不卡结构型分色 |
| **分件** | 交付层面的部件拆分（裙摆/袖子/发束） | 与壳、岛都不是一回事，数量互不相等 |
| **变体** | 同一次生成的多个候选（Tripo 一次 4 版） | 全保留全登记，别挑一版走人 |
| **素材 / 生成源 / 交付件** | 素材 = 生成侧输入（`counted=False` 不计判定）；交付件 = 交付指针指的件 | 结构闸门只扫交付区，素材读数仍进 `gate.json` |

## 七、朝向与左右：**两个正交量，别叫同一个名字**（2026-12-02 加，R35-F1）

| 规范词 | 指什么 | 机读字段 | 坑 |
|---|---|---|---|
| **朝向轴合规** | 角色面朝方向对不对（本仓基准：Blender +Y = 引擎 −Z = VRM 0.x） | `facing.py` 的 `facing_spec_ok`（旧名 `canonical_facing`，保留为别名） | 朝向错 = 偏航问题，转 90°/180° 能修 |
| **左右标注 canonical** | `.L` 骨是否落在解剖左手侧（`L = up × f`） | `facing.py` 的 `l_side` | **左右标签错 ≠ 角色被镜像**；修法是对调骨名 + 镜像权重，转朝向没用 |

> **为什么单开一节**：这两个量过去都叫 canonical，于是同一批 8 件交付件在 `docs/125`（左右标注）
> 标「非canonical」、在 `docs/172`（朝向轴）标「`canonical_facing=true` 全绿」——
> **两处都不算错，但同读会读到两个相反答案**。同理「非 canonical = 绕 Y 差 90°」是误读：
> 90° 偏航是**轴向成族**那件事（Tripo ±X / 混元 ±Z，`docs/184`），与左右标签无关。
>
> 复算：`python _rigcheck/facing.py <指针件>.glb --json` → 看 `facing_spec_ok` 与 `l_side` 两字段。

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

本表与 `docs/1069` 的写作规则过去只能靠人记；`_rigcheck/term_lint.py` 把其中
**三条能用上下文判定的高危规则**做成了机检（不改历史，只拦新增）：

| 规则 | 命中 | 应写 |
|---|---|---|
| 裸「岛」 | 未带 `UV` 限定、不在孤岛/半岛/岛屿等复合词里、也不在引号内 | **UV 岛**（UV 单位）或 **壳**（几何单位，见 `1069` / §六） |
| 裸 `canonical` | 未构成标识符（`canonical_facing` 等不算），也不在引号内 | **朝向轴合规** 或 **左右标注**（见 §七） |
| 「指针件」 | 旧别名，未在引号/反引号内 | **交付指针**（见 §一；`阶段指针` 不受影响） |

口径与 1069 一致：围栏代码块、行内反引号、引号内引用不判（引用旧词不是复用旧词）；`--staged` 已接进 pre-commit（只判新增行，`TERM_GATE=off` 可整体关）。

```bash
python _rigcheck/term_lint.py . --staged        # 提交前：只判本次 + 行，有命中 rc=1
python _rigcheck/term_lint.py .                 # 全量：按「文件×规则」对比 termlint_baseline.json，只拦新增
python _rigcheck/term_lint.py . --write-baseline # 清理后重新冻结（基线只应随清理变小）
```

存量（2026-12-16 冻结，数字以 `_rigcheck/termlint_baseline.json` 为准）按项目既有棘轮口径冻结——
历史文档不改写，同一文件该类写法变多即红、少了提示下调。
