# 优化盘点：操作面比命令表宽，台账比脚本少

> 一句话：58 条命令技能包只提 34 条；更关键的是技能包**还直接调 14 种脚本**（不走 `run.py`），其中 9 种没有 `TOOLS` 台账——「仓库不知道这是谁，但技能包天天教人跑它」。已补 7 条纯 Python 台账；剩下最该补的是 `long_shell_chain` 的测试，它改 DEF- 链骨却没有一条测试。
> 服役：现役
> 来源：用户「继续分析如何优化」；本机实测（命令/脚本/测试/文档四维统计）
> 状态：已落地（台账部分）

## 一、四个维度的现状

| 维度 | 数 | 判读 |
|---|---|---|
| 命令 | 58 条，技能包提 34，未提 24 | 24 里 12 条治理类不提属正常，12 条生产类是缺口 |
| 技能包直调脚本 | 14 种，其中 9 种不在 `TOOLS` | **操作面比命令表宽一倍**，台账跟不上 |
| 测试 | 63 工具 / 50 有测试 / 13 无 | 无测试里含两个关键件 |
| 文档 | 292 篇 / 212 被技能包引用 / 80 纯历史 | 正常，历史沉淀不算债 |

## 二、最大的结构问题：操作面不止 `run.py`

一直以为「技能包说的 = `run.py` 子命令」，实测不是：

```
run.py <cmd>              34 条命令（技能包在用）
python _rigcheck\<脚本>.py  14 种脚本（技能包直接调，不走 run.py）
  ├─ 在 TOOLS 台账         5 种
  └─ 不在 TOOLS            9 种  ← 问题在这
```

9 种未登记的：`part_peek`（5 处）、`obj_peek`（3）、`glb_uv_peek`（3）、`uv_area_budget`（3）、`uv_peek`（2）、`glb_texture_peek`、`ref_audit`、`docs_lint`、`asset_facing_sheets`。

后果不是「跑不了」——它们能跑；是**没有统一执行器、没有 digest 摘要、没有 `doc` 权威指向**。`guard`/`spec`/`archive` 这一层看不到它们，等于技能包在用的东西在治理层是隐形的。

### 已补 7 条

`part_peek`、`obj_peek`、`glb_uv_peek`、`uv_peek`、`uv_area_budget`、`glb_texture_peek`、`ref_audit` 登记进 `TOOLS`（`runner="python"`，纯 stdlib 直跑）。

两个没补：
- `docs_lint` 是 `run.py docslint` 的实现体，属库不是工具；
- `asset_facing_sheets` 是 `bpy` 且无 `__main__`，被 import 调用。

工具数 59 → **66**，独立 90 → **83**。

## 三、12 条生产类“技能包没提”的命令

| 命令 | 属阶段 | 判断 |
|---|---|---|
| `gate` `texture` `morph` `material` `layout` `eyeprobe` | S1/S2 入场闸 | 技能包 s3-inspection 走的是 `s3gate` 一条链，**这些是被它聚合掉的**，不该重复教 |
| `audit` `where` `forensics` | S3/S4 排障 | 该进「排障卡」，目前只在教程里出现 |
| `glb_export` `vrm` | S6 交付 | **该进 s6**，现在交付卡只说 `deliver`，没说这两个 |
| `loops` `magnitude` `symbols` | 工具类 | 可不动 |

所以真正的缺口只有两个：**排障卡**（audit/where/forensics）和 **s6 补两条交付命令**。不是 12 条全要写。

## 四、13 个无测试工具里最危险的两个

| 工具 | 为什么危险 |
|---|---|
| `long_shell_chain` | 改 DEF- 链骨（长裙摆/大袖手术），错一次所有长壳绑废，且**技能包 u2 在教** |
| `glb_export` | 交付必经，导错等于交付坏件，没有字节级/节点级兑底 |

其余（`weight_audit` `texture_transfer` `smart_joints` `pack_textures` `dupe_audit` `hot_sidecar_backfill` `ref_overlay` `glb_to_obj` `gen3d_drive` `ikfk_wire` `skill_cmd_check`）属次要。

## 五、优先级

| 级 | 事项 | 成本 | 理由 |
|---|---|---|---|
| **P0** | `long_shell_chain` 最小测试：给定一个已知长壳，断言「建出 2 级链、DEF- 前缀、use_deform=True、父骨挂对」 | 半天 | 改骨架 + 技能包在用 + 零测试 |
| **P1** | 技能包补「排障卡」：`audit`/`where`/`forensics` 三件，各一句什么时候用 | 1 小时 | 现在排障全靠翻 tutorial |
| **P1** | `s6-delivery` 补 `glb_export`/`vrm` 两条 | 半小时 | 交付卡漏了实际导出的两条命令 |
| **P2** | `glb_export` 最小测试：导出后断言节点数/材质数/关节数与输入一致 | 半天 | 交付必经 |
| **不做** | 80 篇历史文档归档 | 高 | 它们不进操作路径，不害人 |

## 六、边界

- 「技能包没提」不等于「该提」。治理类 12 条（`guard`/`spec`/`toollint`/`doctor`…）面向维护者，写进生产技能包只会稀释重点。
- 「不在 TOOLS」也不等于「该登记」。像 `docs_lint` 是实现体，硬塞台账会让 `TOOLS` 变成文件清单。
- 这四个维度都是**静态**的。真正决定优化价值的还是「这件资产卡在哪」——`status`/`task` 的输出仍然是第一现场，本文只解决「工具层看不见操作面」的问题。
