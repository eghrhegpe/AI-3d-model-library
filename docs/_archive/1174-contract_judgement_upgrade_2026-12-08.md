# 1174 契约闸判断力升级：从「看位移」到「看期望 vs 实动」

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：历史脚本的判词不可信，因为测量通道本身空转。这一轮把三处假通过修掉：按件按链的 NO_BIND、通道有效性（deform_affected==0 不算过）、Rigify IK_FK 自动切换。

## 1. 三处升级

| # | 问题 | 升级 |
|---|---|---|
| 1 | 只看「动了多少」，看不出「该动没动」 | **NO_BIND**：摆骨 → 用矩阵变化识别受影响骨链 → 某件在这条链上有 >50 顶点权重却整件位移 ≈0 → 判没绑定，输出 `expected/moved` |
| 2 | `covered: 5` 是假覆盖：3 根骨摆下去 0 个形变骨变化 | **SKIP_NO_DEFORM**：`deform_affected == 0` 的通道不算通过，batch 输出 `covered_effective` 与 `no_deform_channels` |
| 3 | Rigify 默认 `IK_FK=0`，FK 骨被 IK 盖死 | 测试前自动把所有 `IK_FK` 置 1、结束恢复 |

## 2. 关键实测：FK 通道本来是死的

| 条件 | 摆 `upper_arm_fk.L` 10° 影响 |
|---|---|
| `IK_FK = 0`（默认） | 4 骨，其中 **形变骨 0** |
| `IK_FK = 1` | **118 骨，形变骨 24** |

这解释了历史 `bind_audit` 的 `xtalk` 为什么 `displacement_mm` 全是 `{}`——摆了骨，什么都没动，然后判「没有串扰」。

## 3. 五骨批次结果

| 骨 | a2 | a3 |
|---|---|---|
| `head` | `FAIL_NO_BIND`：Body_hair 2,778/0，HeadShell 482/0 | `OK` |
| `upper_arm_fk.L` | `FAIL_NO_BIND`：Body_hair 1,991/0 | `OK` |
| `forearm_fk.L` | `FAIL_NO_BIND` | `OK` |
| `thigh_fk.L` | `FAIL_NO_BIND` | `OK` |
| `spine_fk.002` | `FAIL_NO_BIND`：Body_hair 4,794/0 | `OK` |
| covered_effective | 5（IK_FK 修正后） | 5 |

a2 五条链全 NO_BIND，每条都带「期望多少顶点 / 实际动 0」的具体数——比「判词 FAIL」可诊断得多。

## 4. 局限

- NO_BIND 只说明「权重在这条链上但整件没动」，不区分 modifier 丢失 / 骨名不匹配 / 件被 exclude；细分要人工看。
- 契约仍只覆盖被摆的那 5 条链；全身 73 根 DEF 骨未逐一覆盖。
- `IK_FK` 全开只在 Rigify 骨架上成立；其他骨架无此属性时自动跳过。
