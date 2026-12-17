# 1181 反思：实用性、边界线、兼容性

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：六层判据里，只有三层同时具备「真跑证据 + 真实拦截 + 已知失效史」。语义层成本最高、通用性最低，应明确降级为「资产级定制」。

## 1. 实用性矩阵

| 层 | 真跑证据 | 真实拦截 | 失效/误报史 | 维护成本 | 通用性 |
|---|---|---|---|---|---|
| head_tip（`smart_metarig`） | 仅静态 + 1172 记录 | 原 joints 被拒（167 mm） | — | 低 | **高**（纯几何，不依赖骨架语义） |
| provenance（`rig_audit`） | a2/a3 | a2 `FAIL_DEAD_GROUP` | 曾把 `head/neck` 误判外来骨 | 低 | 中（依赖「可由 metarig 复现」） |
| contract（`bind_contract`） | a2/a3 | a2 `FAIL_NO_BIND` | rest 用错矩阵、死骨当不动、未按 wsum 归一 | 中 | 中（依赖 Rigify 骨名） |
| coverage | a2/a3 | **0**（至今没拦到东西） | 首版通道空转假通过 | 低 | 中 |
| behavior（`bind_audit`） | a2/a3 | a3 仍 `FAIL`（`STRETCH_CLOTH` 40.2，未处置） | `xtalk` 全空（IK_FK=0） | 中 | **低**（件名/区域硬编码） |
| semantic（`bind_audit --semantic`） | a2/a3 | a2 7,840 顶点 | 先假通过（modifier 过滤）、再 127 误报（区域口径） | **高**（白名单靠人工回灌） | **低**（单资产） |

排序：`head_tip` > `provenance` ≈ `contract` > `coverage` > `behavior` > `semantic`。

## 2. 边界线：每条判据在哪里失效

1. **阈值是绝对长度**。`tol_mm=2.0`、5% 只在 a2(18.95 mm)–a3(0.0 mm) 差 9.5 倍的样本上校准。换成 3 cm 手办（全过）或 3 m 巨型角色（全挂）都不成立。相对化写法是 `tol = 身高 × 0.118%`（2 mm / 1.70 m），现有实现没有。
2. **5 条链 ≠ 73 根 DEF 骨**。`bind_contract` 的「通过」只代表被摆的那 5 条链。
3. **NO_BIND 只判「没动」**，不区分 modifier 丢失、骨名不匹配、件被排除——三者症状相同。
4. **coverage 只证明「存在驱动路径」**，不证明任一姿势下全身安全；a2 也是 69/69。
5. **semantic 只在干净区判**。袖口这类几何粘连区不可判；白名单漏一项即误报，且误报会淹没真错。
6. **全部默认 Rigify 语义**：`DEF-` 前缀、`IK_FK` 属性、`spine.006`、metarig 可复现。换 Mixamo / 自定义骨架，只有 `head_tip` 与纯坐标类仍可用，其余判据连骨名都对不上。
7. **单资产单骨架**。多角色同场景（共享骨架、多 metarig）未测。
8. **部件区域仍是近似**。袖口用盒 → 面集，仍不等于「真实部件 ID」；127 误报就是这个偏差的直接代价。

## 3. 兼容性

**向后兼容成立的部分**
- `riglib` 17 个消费者，只新增 `pose_snapshot`/`mat_diff`，无签名与返回值变更。
- `payload` 未加任何字段，旧消费方（`tripo_stageb` 打印、`bind_flow` 写 `03_contract.json`）不受影响。
- CLI 只增不改：`--rules/--coverage/--semantic/--out`，旧参数语义不变。

**真实的兼容性代价**
1. **单文件可移植性下降**。`bind_contract` 现在依赖 `riglib` + `reportlib` + `assetrules` 三个模块。以前拷一个文件就能跑，现在必须整个 `_rigcheck` 目录。这是「并回内核」的隐性成本。
2. **规则表是死代码**。`grep` 确认 `tripo_stageb` / `bind_flow` 都**没有**传 `--rules`。规则外置目前只是能力，不在流水线上。
3. **聚合器靠键名推断层**。`rig_gate` 用 `fails/no_bind`、`used_deform` 这类键识别层；将来某脚本新增同名字段会误分类。稳妥做法是 payload 自带 `layer`，但会破快照，未做。
4. **Rigify 版本敏感**。`rules/unicorn.json` 的 `chains` 写死骨名，Rigify 改骨名时会 `FAIL_BAD_RULES`——保护性失败，但也是迁移负担。
5. **`clear_pose` 会改 `rotation_mode`**。探测场景安全；任何要把结果存回 `.blend` 或播放四元数动画的脚本必须 `keep_mode=True`（`riglib` 文档已警告，但调用方容易忘）。

## 4. 建议：做与不做

**值得做（低成本）**
1. 在 `docs/002 §12` 加「判据适用范围声明」：5 链 ≠ 全身、绝对阈值前提、Rigify 假设、袖口区不可判。
2. 把 `--rules` 接进 `tripo_stageb` / `bind_flow`，让规则表真正生效；不接就是死代码。
3. 阈值相对化（身高比例 + 绝对下限），并重跑 9 条快照确认数字含义不变。

**明确不做**
- 不为兼容非 Rigify 骨架去泛化判据。成本远大于收益，且会把「不可判」包装成「通过」——这正是本任务反复踩的坑。
- 暂不给 payload 加版本字段：当前无结构变更需求，加字段会破等价基准。

## 5. 结论

这套判据的实用价值集中在三件事：**输入关节对（head_tip）、骨架来源可复现（provenance）、件真的绑上了（contract）**。其余三层是补充，语义层只适合单资产定制，不应宣传为通用能力。
