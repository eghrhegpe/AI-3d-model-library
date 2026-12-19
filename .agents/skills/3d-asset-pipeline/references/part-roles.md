# 件角色与分件命名·单一真源清单（横切）

> 一句话：件角色名以 `_rigcheck/part/part_roles.py::_ROLE_FAMILIES` 为准，本卡解释每个角色的语义、硬边与命名，其余卡只引用本卡。
> 服役：现役
> 来源：`part_roles.py`（机器真源）+ `part_map.py::ALLOWED_ROLES`（镜像）+ 绑骨侧 zone 命名段（2026-12-19 收敛成卡）
> 状态：现役

## 这张卡解决什么

「件叫什么」在三处各有一份：绑骨侧按 zone 前缀分件与重命名、生成侧按几何 zone 圈边界、
交付侧在 `part_map` 映射表里按 role 选件。三份各自演进，角色名与几何区间已经漂过一次
（`part_roles.py` 文件头记着：同一件在权重表与形变表里被判成不同东西）。

这张卡把三处合成一处：**机器角色名以代码为准，卡里只写语义、硬边规则与几何判据。**

## 真源在哪（改动顺序）

| 内容 | 位置 | 改动规矩 |
|---|---|---|
| 机器 role 名集合（13 个） | `_rigcheck/part/part_roles.py::_ROLE_FAMILIES` | 改 role 集合先改这里 |
| role → 骨族（zone 归属） | 同文件 `zone_for()` / `_BOTH_TAGS` | 与权重判据同源 |
| 件名前缀提示 | 同文件 `_NAME_HINTS` | 名称只当提示，命中后仍走几何校验 |
| 映射表允许的 role 镜像 | `_rigcheck/part/part_map.py::ALLOWED_ROLES` | `tests/test_part_map.py` 钉住与真源集合相等 |
| 角色判定（几何 + 权重） | 同文件 `propose()` | 输出 role + conf + why |
| 几何 zone 判据 | 同文件 `_ZONE_RULES` / `_ZONE_PRIORITY`，`zone_of()` / `zones_for()` | 文档 zone 表的 token 与代码逐字对齐 |

核对当前集合（机器读数）：

```cmd
python -c "import sys;sys.path.insert(0,'_rigcheck');from part.part_roles import _ROLE_FAMILIES as R;print(len(R));print('\n'.join(sorted(R)))"
```

## 角色表（语义 + 硬边 + 命名）

| role | 语义 | 硬边（该切的地方） | 件名规范 | 骨族 |
|---|---|---|---|---|
| `skin_shell` | 皮肤壳（整身/躯干） | 与衣、发、鞋分离 | `body` | ALL |
| `skin_head` | 头面（含眉/嘴/眼睑碎片） | 眼件左右各一件 | `head_*`、`eye_L`/`eye_R` | head、spine_4 |
| `hair` | 头发 | 头↔发、发↔脸 | `hair_long_*`、`hair_*` | hair |
| `cloth_upper` | 上衣 | 身↔衣 | `cloth_top_*` | spine_noroot、spine_5、pelvis、breast、shoulder、upper_arm |
| `cloth_coat` | 长外套/连衣裙 | 身↔衣 | `coat_*` | spine_noroot、spine_5、pelvis、breast、thigh、shoulder、upper_arm、forearm |
| `cloth_skirt` | 裙 | 裙↔腿 | `skirt` | spine_low、pelvis、thigh |
| `accessory_waist` | 腰饰/腰带 | 衣↔腰饰 | `obi_*` | spine_12、pelvis |
| `accessory_sleeve` | 袖口/袖饰 | 臂↔袖 | `sleeve_trim_*` | spine_345、shoulder、upper_arm、forearm |
| `shoe` | 鞋 | 腿↔鞋 | `shoe_*` | foot、shin |
| `skin_arm` | 臂与手 | 身↔臂 | `arm_L_*`/`arm_R_*` | shoulder、upper_arm、forearm、hand、finger、spine_34 |
| `skin_leg` | 腿与脚 | 身↔腿 | `foot_*` | thigh、shin、foot、pelvis |
| `control` | 控件件（WGT 命名或无权重小件） | 与几何件分离 | `wgt_*` | 无 |
| `unknown` | 判定不出 | — | 待定 | 无 |

- **置信度**：`high` / `mid` / `low`，低置信要由资产清单显式声明，不靠静默猜。
- **两侧都给**：`cloth_coat`、`cloth_skirt`、`accessory_waist`、`accessory_sleeve` 由 `_BOTH_TAGS` 处理
  （合并成一件的布件必须给两侧）；`cloth_upper` 的臂骨只给本侧，理由见 `part_roles.py` 内注释。

## 几何 zone 圈定（T-pose 归一化坐标，经验值）

坐标口径与 `part_features.py` 一致：**x = 左右、y = 前后、z = 上下**；z 按模型 z 跨度归一。
判定规则在 `_rigcheck/part/part_roles.py::_ZONE_RULES`，优先级
`eye > foot > arm > hair_long > head > skirt > cloth_top`，都不命中返回空串（不硬套）。
下表「判据 token」与代码逐字对应，同步闸按 token 校对。

| zone | 判据 token | 说明 |
|---|---|---|
| `eye` | `z=(0.82,0.91)`、`x≥0.04`、`y≤0.08`、`verts≤64` | 眼区，左右各一件；G4「眼件左右齐」的入口 |
| `foot` | `z=(0.00,0.15)` | 脚与鞋 |
| `arm` | `z=(0.65,0.80)`、`x≥0.30`、`zspan≤0.45` | 手臂向左右张开，横轴是 x |
| `hair_long` | `z=(0.50,0.99)`、`zmax≥0.90`、`xspan≤0.20` | 双马尾、发片 |
| `head` | `z=(0.80,1.00)` | 上部其余 |
| `skirt` | `z=(0.45,0.60)`、`zmin≥0.30` | 裙与荷叶边 |
| `cloth_top` | `z=(0.60,0.85)`、`zmin≥0.45` | 荷叶领上衣 |

> 旧版把手臂判据写成 `|y|>0.30`（2026-12-19 按 `part_features.py` 的坐标改正：横轴是 x，y 是前后）。
> 这正是「文档抄一份、代码另有一份」会出的错，现在由同步闸盯住。

命名与初判用这些区间；最终 role 仍以 `propose()` 的几何 + 权重判定为准，名称只当提示。
整批件做归一时，传入的件集要覆盖全身，否则 bounds 算出来会偏：

```cmd
python -c "import sys,json;sys.path.insert(0,'_rigcheck');from part.part_roles import zones_for;print(json.dumps(zones_for(json.load(open('feats.json'))),ensure_ascii=False,indent=1))"
```

`feats.json` 是 `part_features.py` 的导出（每个件的 bbox/zspan/verts/top_bones）。

## 硬边判定规则（三条）

1. role 需要**独立选件或独立换色** → 该处取硬边；
2. role 只做**归属标记** → 边界留在同一件；
3. 顶点很少的独立小壳（五官贴片一类）**单独成件**，保留原壳供贴图分 UV 岛；其余碎壳并到最近大件。

## 两套名字，用途不同

| 场景 | 用哪套 | 例 |
|---|---|---|
| 分件、命名、绑骨脚本参数 | zone 前缀 + 侧 + 序号 | `hair_long_R_01`、`cloth_top_17`、`eye_L` |
| 交付映射表 `part_map.json` 的 `roles` 字段 | 机器 role 名 | `{"role": "cloth_skirt", "side": "M", "conf": "high"}` |

两套混用会让 `part_map.py check` 判 `MAP_ROLE_BAD`；映射表只填 role 名，不填 zone 前缀。

## 维护规矩

- role 集合、骨族归属、名称提示以代码为准，本卡与 `part_roles.py` 冲突时以代码为准，随后回改本卡；
- 其它卡（`g2-split-decision.md`、`g2-cloud-split.md`、绑骨侧 `u2-weights.md`）只引用本卡，不重复抄表；
- 本卡与代码的一致性由 `_rigcheck/tests/test_part_roles.py` 第 5 节校验（文档角色表 = 真源集合 = `part_map.ALLOWED_ROLES`，
  文档删一行即判红）；改 role 集合后跑该测试与 part 相关测试即可。
- zone 表同样在校验范围内（第 5 节末段）：判据 token 与 `_ZONE_RULES` 逐字对齐，改代码里的数就同步改本卡的 token。

## 相关卡

- [g2-split-decision](g2-split-decision.md)：G2 路线决策，用本卡的 role 与硬边规则做输入。
- [g2-cloud-split](g2-cloud-split.md)：拆分→补全，含分离后重命名的实测坑。
- 绑骨侧 [u2-weights](../../rig-binding/references/u2-weights.md)：分件与权重的先后顺序。
