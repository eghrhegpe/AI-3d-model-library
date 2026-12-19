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
| role 名集合、role→类、stem→role | `_rigcheck/core/part_vocab.py` | 词表下沉到 core：闸门分类（core）与角色白名单（part/）都从它取 |
| 机器 role 名集合（13 个） | `_rigcheck/part/part_roles.py::_ROLE_FAMILIES` | 改 role 集合先改这里 |
| role → 骨族（zone 归属） | 同文件 `zone_for()` / `_BOTH_TAGS` | 与权重判据同源 |
| 件名前缀提示 | 同文件 `_NAME_HINTS` | 名称只当提示，命中后仍走几何校验 |
| 映射表允许的 role 镜像 | `_rigcheck/part/part_map.py::ALLOWED_ROLES` | `tests/test_part_map.py` 钉住与真源集合相等 |
| 角色判定（几何 + 权重） | 同文件 `propose()` | 输出 role + conf + why |
| 几何 zone 判据 | 同文件 `_ZONE_RULES` / `_ZONE_PRIORITY`，`zone_of()` / `zones_for()` | 文档 zone 表的 token 与代码逐字对齐 |
| 硬边规则 | 同文件 `_SEAM_RULES`，`required_seams()` / `seam_tokens()` | 文档硬边表的 token 与代码逐字对齐 |
| 件名 stem 规范 | 同文件 `_STEM_TO_ROLE`，`stem_of()` / `check_names()` / `suggest_names()` | 文档 stem 表逐行对齐；改 stem 表要同步改拆分侧 |
| stem 的资产名前缀容忍 | `core/part_vocab.py::stem_of()`（前缀整身壳 → `body`）、`asset_prefix_of()` | 落地提交 `a1ab408f`（改动说明 `26b8953`） |
| role → 形变桶 | `core/part_vocab.py::ROLE_CLASS`（闸门分类 `core/partclass.py` 与 `klass_for()` 共用） | 文档 class 表逐行对齐 |
| 闸门分类的两套口径（按名 / 按几何 role） | `part_roles.classify_parts()` / `classify_diff()`，bpy 侧装配 `part_features.role_classes()` | 开关 `--roles`，默认走按名 |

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

### 硬边表（`_SEAM_RULES`，机器可校对）

| 缝 | 判据 token | 含义 |
|---|---|---|
| `head_hair` | `mode=cut`、`skin_head↔hair` | 头↔发、发↔脸 |
| `eye_pair` | `mode=cut`、`zone=eye` | 左右眼各一件 |
| `body_cloth` | `mode=cut`、`skin_shell↔cloth_upper` | 身↔衣 |
| `body_skirt` | `mode=cut`、`skin_shell↔cloth_skirt` | 身↔裙 |
| `body_arm` | `mode=cut`、`skin_shell↔skin_arm` | 身↔臂 |
| `body_leg` | `mode=cut`、`skin_shell↔skin_leg` | 身↔腿 |
| `arm_sleeve` | `mode=cut`、`skin_arm↔accessory_sleeve` | 臂↔袖 |
| `leg_shoe` | `mode=cut`、`skin_leg↔shoe` | 脚↔鞋 |
| `head_body` | `mode=keep`、`skin_head↔skin_shell` | 头身默认同件，靠发与衣遮挡 |

`required_seams(parts)` 按这批件的 role/zone 报命中项：`cut` 排在前面（该切），`keep` 记着别多切。

### 拆分侧的件名 stem ↔ role（本来就是同源的）

拆分工具（`part_split.py`）与权重白名单（`weight/weight_rebind.py::_ZONE_BONES`）用的件名 stem：
`head` / `body` / `hip` / `cloth_top` / `coat` / `cloth_long` / `skirt` / `arm` / `hand` / `leg` / `foot` /
`hair_long` / `hair_cap` / `neck_body`。

它们到 role 的映射**不是另抄一张表**，而是走 `_NAME_HINTS` 的前缀提示，所以两边天生同源：
`arm`/`hand` → `skin_arm`，`leg`/`foot` → `skin_leg`，`cloth_top` → `cloth_upper`，
`cloth_long`/`skirt` → `cloth_skirt`，`coat` → `cloth_coat`，`hair_long`/`hair_cap` → `hair`，
`head` → `skin_head`，`body`/`hip`/`neck_body` → `skin_shell`。

分件后的建议件名由 `suggest_names(features)` 出（zone 前缀 + 侧 + 序号，眼件按左右固定名），
最终由人审定。

## 两套名字，用途不同

| 场景 | 用哪套 | 例 |
|---|---|---|
| 分件、命名、绑骨脚本参数 | zone 前缀 + 侧 + 序号 | `hair_long_R_01`、`cloth_top_17`、`eye_L` |
| 交付映射表 `part_map.json` 的 `roles` 字段 | 机器 role 名 | `{"role": "cloth_skirt", "side": "M", "conf": "high"}` |

两套混用会让 `part_map.py check` 判 `MAP_ROLE_BAD`；映射表只填 role 名，不填 zone 前缀。

### role → 形变桶（`_ROLE_CLASS`，机器可校对）

闸门按类取阈值（G6/G6t 的 p99.9 上限、尖刺上限、`bind_audit` 拉伸阈值），类判错阈值就错。

| role | 桶 |
|---|---|
| `skin_shell` / `skin_head` / `skin_arm` / `skin_leg` | `skin` |
| `hair` | `hair` |
| `cloth_upper` / `cloth_coat` / `cloth_skirt` / `accessory_waist` / `accessory_sleeve` / `shoe` | `cloth` |
| `control` | `control` |
| `unknown` | `cloth`（与旧名表兜底一致：按类取阈值要有定义） |

`core/partclass.py::classify(name)` 先走这张表（件名 → stem → role → 桶），认不出的名字再落旧名表
覆盖层（`face` / `brow` / `lash` / `iris` / `glint` / `WGT-*` 这类没有 role 的名字）；
两套口径的差异用 `core.partclass.diff(names)` 查。

切换到词表口径后有 **3 处旧名表的判定被修正**（其余件名两套口径完全一致）：
`hair_01` 由 cloth 改 hair、`hip_01` 与 `neck_body_01` 由 cloth 改 skin——
旧名表没有这些前缀，胯部与发被当布料取阈值。这三处差异被测试钉成「已知修正集」，
再多一处差异即判红（漂移检测）。

### 闸门分类的两套口径（按名 / 按几何 role）

闸门（`pose_sweep` / `bind_audit`）按形变桶取阈值，桶的来源有两条路：

| 口径 | 入口 | 用在 |
|---|---|---|
| 按件名 | `core/partclass.classify(name)`（stem→role→桶，认不出落旧名表） | 默认；读数与历史可比 |
| 按几何 role | `part_roles.classify_parts(names, features, use_roles=True)`（`propose()` 的 role→桶） | `--roles` 开关打开时 |

开关用法：

```cmd
blender -b x.blend -P _rigcheck/pose/pose_sweep.py -- --roles
blender -b x.blend -P _rigcheck/bind/bind_audit.py -- --roles
```

开关打开后先打印差异清单（`ROLECLASS` 行：件名 / role / conf / 按名桶 / 按 role 桶），
读数 JSON 里带 `role_class.diff`；判不出（role=unknown 或 conf=low）时回落按名分类，
回落逐条列在清单里。

实测（真实资产特征导出夹具，17 件）：两套口径差异 2 件——`Matsuri_Body`（cloth→skin）、
`lid_L`（cloth→skin）。带资产前缀或碎片名的件，按名会落进 cloth 桶、阈值更宽；
按 role 判落 skin 桶（阈值更严）。其余 15 件两套一致。

真资产 A/B（`bind_audit`，三个已绑好的 blend，证据
`_rigcheck/reports/gate-klass/ab_real_assets.json`）：

| 资产 | 件名 | 按名 | 按 role | 读数变化 |
|---|---|---|---|---|
| `fangnai_afraid.blend` | `Fangnai_Sym_Body` | cloth | skin | 同一读数 59.29×，判词 `STRETCH_CLOTH` → `STRETCH_SKIN` |
| `congyu_angry.blend` | `Body` | skin | skin | 无变化 |
| `arp73/src_sym.blend` | `Body` | skin | skin | 无变化 |

阈值差是实质性的：skin 2.0、cloth 3.0（`rig/rig_profile.py`）——落错桶等于宽 1.5 倍，
2.0–3.0 之间的皮肤形变按 cloth 判会放过。带资产前缀的整身壳是当时的唯一错判来源。

**收口（词表方向）**：前缀整身壳的错判已由 `core/part_vocab.py::stem_of()` 的**资产名前缀
容忍**修掉——`Fangnai_Sym_Body` / `Matsuri_Body` / `congyu_body` 的 stem 都规范化成 `body`，
按名这条路本身就落 skin 桶，与 `--roles` 一致。规范化后三个真资产上「按名」与「按 role」
两套口径**读数与判词完全一致**（`fangnai_afraid` 两侧都是 `STRETCH_SKIN` 59.29×，
证据 `_rigcheck/reports/gate-klass/ab_real_assets_after_vocab_fix.json`）。

前缀容忍的两条边界（钉在测试里）：

- 丢前缀时，**丢掉的段落本身不是规范 stem**——`Body_hair` 是语义拼接件（body+hair），
  不是「带前缀的 body」，保持整串，仍按 skin 判；
- 认不出的名字保留整串（小写化），交旧名表覆盖层判（`lid_L` 仍是 cloth，
  只有 `--roles` 能把它判成 skin——这类碎片件留给几何口径）。

代码：`part_roles.classify_parts()` / `classify_diff()` / `role_of_feature()`；
bpy 侧装配在 `part_features.role_classes()`。

### 件名 stem 规范表（`_STEM_TO_ROLE`，机器可校对）

| stem | role | 说明 |
|---|---|---|
| `hair` | `hair` | 发 |
| `hair_long` | `hair` | 长发、双马尾 |
| `hair_tail` | `hair` | 发尾 |
| `hair_bun` | `hair` | 发髻 |
| `hair_cap` | `hair` | 头顶发帽 |
| `head` | `skin_head` | 头面 |
| `eye` | `skin_head` | 眼件（左右各一件） |
| `cloth_top` | `cloth_upper` | 上衣 |
| `coat` | `cloth_coat` | 长外套 |
| `cloth_long` | `cloth_skirt` | 裙、长衣 |
| `skirt` | `cloth_skirt` | 裙 |
| `body` | `skin_shell` | 身体壳 |
| `hip` | `skin_shell` | 胯 |
| `neck_body` | `skin_shell` | 颈身一体件 |
| `arm` | `skin_arm` | 臂 |
| `hand` | `skin_arm` | 手 |
| `leg` | `skin_leg` | 腿 |
| `foot` | `skin_leg` | 脚 |
| `shoe` | `shoe` | 鞋 |
| `other` | 判不出 | 兜底名，语义留给人工 |

工具：

- `suggest_names(features)`：按 zone + 侧 + 序号出建议件名（分件后重命名的建议来源，最终人工审定）；
- `check_names(names)`：件名表合规闸——stem 在表内、stem 对得到 role、侧别写大写 L/R/M，返回问题清单；
- `stem_of(name)` / `stem_role(stem)`：拆名与查 role。`stem_of` 带**资产名前缀容忍**：
  `Fangnai_Sym_Body` → `body`（逐段丢前缀，取第一个命中规范表的后缀）；
  丢掉的段落本身是规范 stem 时（`Body_hair`）保留整串；
- `asset_prefix_of(name)`：报告件名被丢了哪段前缀（`fangnai_sym`），让读数可追溯。

> **同名不同义**：拆分工具 `part_split.py` 里也有一个 `zone_of()`，那是「骨名 + 高度带 → 部位名」；
> 本卡的 `zone_of()` 是「bbox/zspan → 几何 zone」。两个函数都叫 `zone_of`，读代码时看模块前缀。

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
