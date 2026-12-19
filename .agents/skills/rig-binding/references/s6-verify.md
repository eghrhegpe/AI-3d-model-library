# S6 交付验收：数字 + 图，两样都过才算过

## 两段验收

1. **机器**：`status` 的 verdict 不是 `PASS` 就不算过；`PASS` 也分三种（见下）。
2. **人眼**：`shots` 出图，按 [docs/791](../../../../docs/_archive/2026-12-05-bind_diagnostics_and_walk_cycle.md) 六项逐条看。

## verdict 对照

| verdict | 含义 | 能不能交 |
|---|---|---|
| `PASS` | 拆件过 + 形变全绿（`fixed_outfit` 档不要求拆件形态时判 `PASS_TIER_NA`/`SPLIT_NA_TIER`，不是「拆件合格」，同样可以交但不承诺拆件） | 可以 |
| `PASS_WITH_LIMITS` | 有已登记限制 | 要逐条念限制 |
| `PASS_NO_DEFORM` | 没测形变 | 未测，先测 |
| `DEFORM_FAIL_KNOWN` | 单骨姿态超线 | 修好再交 |
| `STAGE_UNKNOWN` | 有 `asset.json` 但 `deform_probe` 指针缺（阶段读数没落账） | 先补阶段读数 |
| `SPLIT_BLOCKED` | 拆件未过 | 先补结构再交 |
| `SPLIT_UNKNOWN` | 拆件没测 | 未测，先测 |
| `SPLIT_PARTIAL` | 旧 `split_audit` 口径的 PARTIAL | 重拆或登记限制后再交 |
| `S3_PASS` / `S3_PASS_WITH_LIMITS` | 指针 <U2：只过白模闸，没绑 | 不算交付 |
| `NOT_DELIVERED` | 没 `asset.json`（素材件） | 不算资产 |

**素材件也会显示 `PASS_NO_DEFORM`**：`bind="-"` 的件有 `asset.json` 和 `status` 字段，
`_verdict` 走不到 `NOT_DELIVERED` 分支，于是没进绑定线的件被标成「已交付但没测形变」。
读首屏时先看 `bind` 列，`-` 的 `PASS_NO_DEFORM` 不是缺陷，是分类问题（docs/818 §三）。

## 拆件闸已进交付链（2026-12-06 晚）

`deliver` 的链是 **5 步**：`1/5 拆件闸 → 2/5 结构闸 → 3/5 绑定检查 → 4/5 形变 → 5/5 动作 → 固化`（`DELIVER_CHAIN` 四项 + 单列的 bind 检查），拆件排第一：

- `SPLIT_FAIL` 当场拒绝交付：`rc=1`、不产 `asset.json`、后面的结构闸不跑（无豁免）。
- 报告落 `reports/legacy/<资产>_split.json`，`asset.json` 里记 `checks.split`。
- 首屏 `SPLIT_BLOCKED` 先读 `checks.split`，缺了才回落 `reports/split/<资产>.json`。
  后者剩下 4 份 12-05 的旧读数（`tool_rev=2`，全是 `SPLIT_FAIL`），没有命令会再更新它们，只作背景。

自查：`python3 _rigcheck/run.py skillxref`。

## S6-0 形变开关前置检查（2026-12-07，docs/1115）

**先查链有没有接上，再谈权重。** 一个 MESH 有顶点组但骨架不驱动它时，
越区/覆盖率/形变读数全部没有观感意义——读数是对的一张表，人眼看到的却是静止件。

两个红旗，任一命中就先停：

- 有 `ARMATURE` 修改器，但 `show_viewport` 和 `show_render` **都关** → 这件是静态装饰，不跟骨架；
- 有顶点组、但**没有** `ARMATURE` 修改器 → 孤权重，同样不跟。

检查命令（任意 `.blend`，无头跑，几秒）：

```bash
blender -b <blend> -P - <<'PY' 2>&1 | grep -E "OFF|ORPHAN"
import bpy
for ob in bpy.data.objects:
    if ob.type!="MESH": continue
    ms=[m for m in ob.modifiers if m.type=="ARMATURE"]
    if ms and all(not m.show_viewport and not m.show_render for m in ms):
        print("OFF", ob.name, len(ob.data.vertices), [m.name for m in ms])
    elif ob.vertex_groups and not ms:
        print("ORPHAN", ob.name, len(ob.data.vertices), len(ob.vertex_groups))
PY
```

处置口径：

- **验收/出图在副本里把开关打开**（`show_viewport=show_render=True`），源件不动，验收表注明「副本已开」；
- 开关必须保持关的件（纯装饰），验收表写 `static`，不计入形变判词；
- 打开后按件看形变是否合理：头发按 `docs/1113` 的 `hn`；裙子若整条挂 Hips，抬腿会穿帮，
  下摆按 `docs/1115` 补侧向大腿权重（**保守默认 α=0.5**，α=0.7 更防穿帮但更损裙形）。

已普查：DeepSeek 娘 7 件全关（Hair 4,600 / Hair_Front 528 / Skirt_Vellum 3,694 / 四个 SkirtBow 75），
丛雨、茉子、芳乃、小春的 Tripo 绑定件 0 命中——这个坑目前只出现在"上游 RESET 成品牌摆件"的资产里。

## 变形两道闸（G6/G7，2026-12-07）

交付链里 `bindgate` 是 U2b 的判词，不是可选项：

- **G6 `deform_live`**：2 骨 × 5 格小扫，按件分 skin/hair/cloth 取 **p99.9 边长比**，
  阈值 skin 2.0 / hair 3.0 / cloth 3.0。抓「同一件被拉开」。
- **G7 `deform_penetration`**：rest 贴合面（≤1.5mm）摆姿势后**有向距离变号**，
  **hair 类变号 >3 对 → FAIL**。抓「整件被搬进别人身体」，是 G6 的盲区。
- G7 前提不成立时打 **SKIP 不是 OK**：件间无贴合面（没拆件）、无 hair 类件。
- 两闸都可关（`--deform-check 0` / `--pen-check 0`），交付前必须开着。
- 判词 `FAIL G6` / `FAIL G7` 出现在汇总行时，先修前提（G1/G2），别先去调权重。

## 截图编排流（出图不是可选项，按问题选工具）

四个出图工具都吃**任意 `.blend`**，不绑芦花，改动资产的件名/骨名也不用改脚本：

| 要回答什么 | 工具 | 一句话 |
|---|---|---|
| 是哪一件在动/在崩 | `papers/part_sweep.py` | 逐件隔离出图，件名+p95 打在格子上 |
| 「这真是 T 吗」 | `bind_views.py --preset tpose`（原 `papers/tpose_shot.py`，12-07 并入） | 清 basis + 全约束静音 + 整链对齐 ±X（半通用：认 `shoulder/upper_arm/forearm/hand` 骨名） |
| 「还像不像生成源」 | `papers/silhouette_regress.py` | 同机位白模剪影，源 OBJ 绕自身 bbox 四向自对齐，出 IoU |
| 一轮全过/到底卡哪 | `postbind_suite.py` | 10 阶段一把跑，致命红了退出码 1，出 `suite.md` |
| 图是哪份 blend/哪版工具渲的 | `shot_audit.py` | 体检 `manifest.json`（覆盖/像素指纹/blend 血缘/机位），`--compare` 分清「几何变了」与「机位变了」 |

排序：**先 `postbind_suite` 定位阶段，再按 FAIL 的那一格去调单件工具**，按定位结果改单件工具，不逐张手出。

```bash
python3 _rigcheck/postbind_suite.py --blend <blend> --obj-a <A源.obj> --obj-t <T源.obj>
blender -b <blend> -P _rigcheck/papers/part_sweep.py -- --out <dir> --from-json <bindgate.json>
blender -b <blend> -P _rigcheck/bind/bind_views.py -- --outdir <dir> --preset tpose --views front,side
blender -b <blend> -P _rigcheck/papers/silhouette_regress.py -- --obj-a <A源.obj> --obj-t <T源.obj> --out <dir>
```

读图规矩：读数必须能对上格子上的件名；只给数字不给图不算过（本轮两次「数值全绿、图上三条腿」）。

## 识图六项（缺一不可）

1. 肢体数对（多一条腿、多一条手臂都算错）
2. 没有脱体（镜像件、补件在运动时不浮出）
3. 没有穿模（手穿裙、腿穿裙、袖口穿臂）
4. 手形还像手（骨长没失控）
5. 脚掌压在同一平面
6. 长壳没被别处骨头拖走（双马尾、裙摆）

## 出图标准（摘要，全文见 791）

- rest 四视：正面 −Y / 侧面 +X / 45° / 背面 +Y，正交，`ortho_scale = 身高×1.15`，深灰底。
- 连拍：12 帧等距，侧面，260×430，拼 6×2。
- 骨管空间：rest 取 `data.bones`，pose 取 `pose_bone`，两者按各自来源重建。

## 交付前检查表

- [ ] `splitgate` 通过（不是 `split` 读数；台账 `files.use_tier=fixed_outfit` 时 `SPLIT_NA_TIER` 也算过，拆件形态只记录）
- [ ] `cover --isolate` 各区间无 `n=0`
- [ ] `weights` LEAK <10%
- [ ] `deform_probe` 失败归零或已登记
- [ ] `walkgen` 落盘误差 ≤1mm
- [ ] 连拍六项全过
- [ ] `asset.json` 的 `known_limits` 与现状一致
- [ ] `status` 的 verdict 可解释

## 交付动作

- 重导 GLB / 出 VRM：见 `3d-asset-pipeline/references/g4-delivery.md` §重导与导出（`run.py glb_export` / `run.py vrm`）。
- **自写导出脚本先放隐藏骨架**：`.blend` 里 armature 的 `hide_get()` 为 True 时，`export_scene.gltf(use_selection=True)` 只写网格，GLB 里 `skins=0`（文件从 2.9 MB 掉到 2.26 MB 是征兆，引擎里角色会整体塌到原点）。导前逐个 `o.hide_set(False)`、清 `rotation/location/scale` 三样，导后读 GLB JSON 复核 `skins=1` 与 `joints` 数（实测 34）。
- 数字绿了但看不对 / 想知道哪根骨在拖：见 [troubleshoot](troubleshoot.md)。

## 三条口径

- `PASS_WITH_LIMITS` 读作「缺陷已登记」；「通过」只留给 `PASS`。
- 数字和图一起看：本轮两次「数值全绿、图上三条腿/巨手」。
- 未测就写「未测」：`SPLIT_UNKNOWN`、`PASS_NO_DEFORM` 都记为未测。
