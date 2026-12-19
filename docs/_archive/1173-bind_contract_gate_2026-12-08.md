# 1173 形变契约闸：用「预测位移 vs 实测位移」替代逐层巡检

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：网格/骨骼/组名/摆骨/权重和，每个视角单独看都能自洽，跨层对不上却看不出来。顶点位移是唯一同时依赖「顶点+权重+骨矩阵+约束链+modifier」的量——拿它做判据，一个顶五个。

## 1. 判据

```
pred = Σ w_i · (M_i^pose · M_rest,i^-1) · p     # 权重声称该走多远
act  = evaluated_mesh(p) − rest(p)              # 实际走了多远
pred ≠ act（> 2 mm）→ 异常，不管问题在哪一层
```

误差 → 病因映射：

| 现象 | 病因 |
|---|---|
| 实测 0、预测 >0 | 没绑定（modifier 缺失） |
| 预测 0、实测 >0 | 权重挂在非形变骨（死组） |
| 方向/幅度不同 | 权重归属错、约束架空 |

## 2. 实测对照

| 用例 | 样本 | mean | max | bad_ratio | dead_hits | 判词 |
|---|---|---|---|---|---|---|
| `stageB_a2`（无 modifier） | 2,702 | **18.954 mm** | 34.06 | 94.0% | 1,551 | `FAIL_CONTRACT` |
| `stageB_a3`（修完） | 4,455 | **0.0 mm** | 0.0 | 0% | 0 | `OK` |
| 生成链路（stageA→stageB） | 7,453 | **0.067 mm** | 1.95 | 0% | 0 | `OK` |

阈值 `tol 2 mm / bad_ratio 5%`：a2 与 a3 差 9.5 倍，不是放水。

## 3. 三个必须踩过的坑（都修了）

1. **rest 不能用 pose 前的 matrix**：改用 `bone.matrix_local`，不依赖 pose 求值状态，否则约束链会让 rest 漂。
2. **死骨必须用「名义矩阵」参与预测**：若把死骨当「不动」，预测=实测=不动，反而放过死组。语义是「权重声称跟谁，就用谁的矩阵」。
3. **预测要按权重和归一**：Blender 的 armature 变形内部归一化；不除 wsum 会产生 27% 假 FAIL（mean 0.619 mm 其实正常）。

## 4. 接线

| 入口 | 位置 | 行为 |
|---|---|---|
| `tripo/tripo_stageb.py` | 生成+heat 后、导出前 | FAIL 即 `RuntimeError`，不导出 |
| `bind/bind_flow.py` | 段 2.9（判词前） | FAIL 即 `_flow_exit(1, …, "contract")`，写 `03_contract.json` |
| 独立 | `blender -b x.blend -P bind/bind_contract.py -- --mesh Body_hair` | 输出 JSON，rc=1 表示 FAIL |

参数：`--bone`（默认 `head`）、`--deg`（默认 10）、`--tol-mm`（2）、`--max-bad-ratio`（5%）。

## 5. 局限

- 只覆盖「被摆动的那根骨链」；未摆的骨不参与判。
- 多骨 LBS 线性近似；若资产开了 `use_deform_preserve_volume`（双四元数），会有系统性偏差，需换 DQ 预测或放宽阈值。
- 不是「权重合不合理」的判据（那是最近骨/分区的事），只判「权重与形变是否一致」。

## 6. 单测

`tests/test_bind_contract.py` 4 条：OK 零误差 / a2 真实读数 FAIL / 无样本 FAIL / 5% 边界两侧。
