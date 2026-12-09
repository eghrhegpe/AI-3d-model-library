# 1170 a3 修补：死组清零 + 发骨链 + 绑定补洞

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：`Body_hair` 补回丢失的 Armature modifier，1,551 个死组顶点迁到 `DEF-spine.006`，长发按 z 分三段（`DEF-spine.006` / `hair_01` / `hair_02`），袖口 420 顶点原权不动。`rig_audit` 判词回到 `OK`。

## 1. 做了什么

| 项 | 数值 |
|---|---|
| 补 Armature modifier | `Body_hair`、`HeadShell` 各 1（拆分时丢失，头发不动的第一因） |
| `Body` 死组迁移 | `head` → `DEF-spine.006`，3,449 顶点 |
| `HeadShell` 死组迁移 | 482 顶点 |
| `Body_hair` 重指 | 4,455 顶点（4,875 − 袖口 420）：z≥0.78→`DEF-spine.006`；0.62–0.78→`hair_01`；<0.62→`hair_02` |
| 袖口保护 | 空间盒 `z 0.53–0.66 且 |x|>0.07` 的 420 顶点保留原权 |
| 新增骨 | `hair_01`/`hair_02`（`head` 子骨，deform=True，仅原型未导出） |

## 2. 校验

- 袖口外头发只出现三个组：`DEF-spine.006` 2,576 / `hair_01` 1,623 / `hair_02` 256（合计 4,455，与总数自洽）
- `head` 组在 `Body_hair` 上剩余权重点 **0**；`Body`/`HeadShell` 同样清零
- 权重和：none 0、bad_sum 0
- `rig_audit`：`VERDICT OK`（`--allow hair_01,hair_02` 显式登记新增发骨）

## 3. 死骨位置的实测（值得深思的点）

| 骨 | head z | tail z | deform |
|---|---|---|---|
| `head`（控骨） | 0.7982 | 0.8329 | False |
| `DEF-spine.006`（形变） | 0.7982 | 0.8329 | True |
| `ORG-spine.006` | 0.7982 | 0.8329 | False |
| 头壳 | 0.785 | 0.965 | — |

`head` 与 `DEF-spine.006` **完全同位同长**（0.000 mm），是影子控骨——所以往 `head` 写权重必然不跟任何骨。

更关键的是长度：头骨尾只到 0.833，而头壳到 0.965。**头骨只覆盖颈到下颌，头顶那 13 cm 没有被头骨覆盖**，只能靠 heat 吸到最近骨。这就是"头转上半段跟、下半段不跟"的几何根源，不是单纯权重问题。

**建议**：metarig 里把 `spine.006` 的 tail 从 0.833 延到 0.88（头心）或 0.94（头顶），只改一根骨，重新 generate 后用「DEF 逐骨 0.00 mm 比对法」确认其余 72 根未漂移。

## 4. 产物

- `stageB_a3.blend`（`.work/unicorn_bind_4k_2026-12-07/`），可直接打开看头转与长发摆动
- 对照图 `_rigcheck/.work/trials/fanai_face_fixture/hair_a3_sheet.png`（静息 / 头转 45° / 摆 `hair_01` 35°）
- 未完成：抬臂通道（`upper_arm_fk.L` 读数仍为 0）；`hair_01/02` 未接入导出
