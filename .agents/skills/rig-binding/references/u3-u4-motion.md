# U3/U4 动作（局部→全身）：骨骼手术后必须重来

## 一条铁律

**骨长或骨位改过，动作必须重做。** 旋转量不变，但末端的位移 = 骨长 × 角。丛雨 `shin.L` 从 108mm 改到 355mm 后，原有 `walk_cycle_v2` 的落脚点全部错位，播放时脚插地或悬空。

判断方法：`walkgen` 后看落盘误差；>1mm 即说明动作与新骨长不匹配。

## 标准流程

```
python3 _rigcheck/run.py walkgen --blend <blend>    # 生成 walk_cycle_v2
python3 _rigcheck/run.py limits  --blend <blend>    # 膝/肘限位
python3 _rigcheck/run.py playback --blend <blend>   # 能不能播
python3 _rigcheck/run.py shots --blend <blend>      # 12 帧连拍验收
```

## 口径

| 项 | 值 |
|---|---|
| 世界轨迹 | 3 自由度 Gauss-Newton 反解 + 脚掌压平 |
| 共同地面 | `base = (mean(yL,yR), min(zL,zR))` |
| 量法 | 环形找段，`drop = max(...)` |
| 膝 | 3..43 / 8..51 / 4..29 / 7..56（四件） |
| 肘 | 绝对 25..31（rest 已 63°，只能叠 8±6°） |
| 行程 | 291.7mm |
| 落盘误差 | ≤0.5mm |

## 常见失败

| 现象 | 原因 | 处理 |
|---|---|---|
| 脚插地 / 悬空 | 骨长改了没重做 | 重跑 `walkgen` |
| 手放不到身前 | 骨长 198.7mm 的 `hand` 仍按旧动作 | 先重摆手骨，再重做 |
| 裙片被拖走 | 长壳没拆，权重被腿骨分食 | 回 U1 拆件验收 |
| 手穿裙 | 手骨方向偏 61.7° | 重摆手骨 |
| 髋起伏 34mm 偏大 | 反解权重 | 调轨迹，非权重问题 |

## 限制

- 茉子 / 小春没有 `*_fk` 控制骨，套不上当前 `walkgen`（需要先补控制骨）。
- `walk_cycle_v2` 尚未替换 `walk_cycle`、未写 `asset.json`、未重导 GLB。
