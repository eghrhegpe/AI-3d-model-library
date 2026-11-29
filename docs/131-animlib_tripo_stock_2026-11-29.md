# 131 · Tripo 库存动画抽成资产无关库：3 条片段，两套骨架复现（2026-11-29）

**触发**：`130` 判定「Tripo 绑定不可用，但它唯一值钱的是动画曲线」之后，用户点「抽动画库」。
动机是时间敏感：会员已过期，那批曲线**不可再生**。

## 一、库存实况：不是 3–4 条，是 3 条

6 个动作包的命名（「丛雨-和服**3**动作」「茉子-校服**4**动作」）容易被读成条数，
实际是**批次号**。逐个解析后：

| 包 | FBX 内 action | 帧 |
|---|---|---|
| 千恋万花-丛雨 | `angry_01` | 85 |
| 千恋万花-常陆茉子 | `afraid` | 63 |
| 千恋万花-朝武芳乃 | `afraid` | 63 |
| 千恋万花-马庭芦花 | `afraid` | 63 |
| 战舰少女-独角兽 | `angry_01` | 85 |
| 碧蓝航线-独角兽 | `angry_01` | 85 |

**每个 FBX 只有 1 条**（`AnimationStack` 只有 1 个，二进制里 `Take` 45 处是元数据不是轨道）。
`agree` 不在任何 FBX 里——只在莲的 `莲-水手服三角面_带动作.glb`（3 条：agree 4.0s / afraid 2.58s / angry_01 3.5s）。

即：**全集 3 条**（afraid 63f / angry_01 85f / agree 97f @24fps），来源两路。

## 二、抽取层：只存旋转增量，与骨架解耦

`_rigcheck/animlib_extract.py` → `_animlib/clips/*.json`：

```
bones[bone] = [[w,x,y,z] × frames]      # 相对 rest 的局部旋转增量 d = L(f) @ R⁻¹
```

d 与骨架无关（`115` 同源公式），所以应用时**不需要源骨架、不需要源网格**——这是「库」与
「每次重跑 FBX 直转」的分界。片段里 23/41 骨有动作（18 根 twist 骨全程静止），恒等骨已剔除。

## 三、应用层：自动映射，不再靠手工 map.json

`115` 的 map 是按某套 DEF 编号写死（芦花版），12 个资产 DEF 链长不同（spine 7 骨 / 6 骨），
写死即不可复用。`_rigcheck/animlib_apply.py` 改成：

| 族 | 规则 |
|---|---|
| 脊柱（Root/Hip/Waist/Spine\*\*/Neck\*\*/Head） | 源按解剖序 + 数字后缀排，目标按 rest 高度排，按 `i·(n_t−1)/(n_s−1)` 比例对位 |
| 四肢（Clavicle/Upperarm/Forearm/Hand/Thigh/Calf/Foot/Toe） | 族 + 左右侧唯一命中，走别名表（`L_Calf`→`DEF-shin.L`） |
| 多源撞同一目标 | 旋转相乘复合 + 打印 `COLLIDE` |

映射表全量打印（23 对），可肉眼核。两个坑：

- **`NeckTwist01` 被 helper 规则误杀**：Tripo 的颈骨就叫 `NeckTwist`，`classify` 里先判 twist
  再判脊柱 → 颈骨整根丢掉。改成脊柱族先判。
- **`DEF-pelvis.L/R` 混进脊柱链**：脊柱目标必须排除带侧别后缀的骨，否则 `Hip→DEF-pelvis.R`
  这种明显错的映射会静默通过。

## 四、验收：两套骨架、三种片段

| 资产 | 片段 | 库版最坏 | 旧流程（FBX 直转）同名动作 | 判读 |
|---|---|---|---|---|
| 芳乃 `fangnai_sym_animated` | afraid | **19.44 mm** | 19.27 mm | 复现旧结果，差 1% |
| 芳乃 | agree（新片段） | 19.70 mm | —（从未用过） | 落家族区间，无爆点 |
| 丛雨 `congyu_sym_animated` | angry_01 | 98.54 mm | 91.90 mm | 差 7%，与已知侧偏/裙摆极限一致（`103`） |

基线：Seed-san 85 mm；两件 `idle` 分别 1.41 / 1.59 mm。**库版与旧直转同量级，说明抽取→应用的
两次旋转换算是无损的**，不是「换了个算法碰巧能看」。

## 五、一条必须守的规矩：不许混来源

同一条 `afraid` 从 FBX 与从莲的 GLB 各抽一次，逐帧比局部四元数：

```
最大分量差 0.219  @ R_Forearm frame 49
```

世界动作相同、局部表达不同——因为 **Blender 的 FBX 导入器与 glTF 导入器对骨轴的约定不同**。
所以：

- 每条 clip **内部单一来源**；
- 定规：`afraid` / `angry_01` 走 FBX（41 骨，与 `115` 同路），`agree` 只能走莲 GLB；
- 混着用会让同一动作在不同资产上朝不同方向歪，而且探针只会报「有点大」，查不出根因。

## 六、产物与入口

```
_animlib/src/     6 个 FBX + 莲的 GLB（原始生成端件，二进制不进 git）
_animlib/clips/   3 条 clip JSON
_animlib/catalog.md   用法 + 读数 + 两条禁忌
_rigcheck/animlib_extract.py   源 → clip
_rigcheck/animlib_apply.py     clip + 任意绑定件 → action（自动映射）
```

判词：**库成立**。三条片段任意资产可装，代价只有一条命令，且与旧直转读数同量级。
这同时把 `130` 的「只留它的动」落成了可执行资产，而不是一句结论。
