# 116 · Tripo 网格重做线定调 + 芦花全链试点（2026-11-29）

> 摘要：Tripo 网格重做线定调 + 芦花全链试点，当晚五件千恋资产全量入库
> 服役：证据
> 来源：本机实跑（Blender 5.2.3 全链 + deliver）
> 状态：11-29

**触发**：用户拍板「抛弃当前（自建网格）线，直接用 Tripo 的网格+UV+贴图」——
烘在 Tripo 自己展开上的 8192² 贴图与它自己的网格自洽，**只有 41 骨绑定是坏的**（`113`）。
所以路线 = 保网格+UV+贴图 → 剥坏绑定 → 自家 Rigify 重绑 → 动画重定向。芦花全链试点成功。

## 芦花试点全链（`.work/tripo_redo/`）

| 步 | 工具 | 读数 |
|---|---|---|
| 网格抽取 | FBX→`wm.obj_export`（注意 5.2 里 `export_scene.obj` 在 factory-startup 下不存在） | 52,594 tri / 63 真拆件 / UV 35,571 vt / 1 材质 |
| 预检 | `rigfit` | WARN 仅提醒：翻面冲突边 129 / 负体积块 19 / 薄片块 3（裙发单面），0 必修 |
| 摆位 | `smart_render→smart_joints→smart_metarig`（`103` 链，`--drop-face`） | A-pose 可用，joints 反解正常 |
| 绑定 | 茉子 `stageB_rigify.py` 移植（对象名 Body/Metarig） | 73 形变骨 |
| **S2** | `glb_probe --poses` | **单骨最坏 176mm（forearm.R），417/438 姿态 <100mm，零 ≥200mm**；fist 62mm（Tripo 网格自带真五指） |
| 动画 | `anim_luhua.py` 移植 idle/walk + `rtt_tripo.py` 重定向 afraid | idle 3.6mm / walk 123mm/566 条 / afraid 101mm/144 条 |
| 贴图 | 材质随 FBX 进来，交付前 `img.pack()` | `shots` 三视图：碎花/裙褶/五官像素级，**远超 v3–v7 纯色方案** |
| 交付 | `deliver --poses --note` | **PASS_WITH_LIMITS**，指针 `luhua_tripo_animated` |

对比旧线：DEF-spine 751mm → 176mm；贴图立绘投影纯色 → 真花纹。**网格与贴图质量全面胜出，且省掉 S5 整个投影链。**

## 两个差点翻车的坑

1. **rtt 试验带进来的 FBX 残留会混进交付 GLB**：anim 脚本按名字抓网格时抓到 `tripo_node_*`（FBX 残留），
   导出了「Tripo 网格×Tripo 权重」的假交付（GLB 里 2 mesh）。修法：交付前删 FBX 侧网格/骨架/`Armature|` 动作，
   主网格抓 stageA 的 `Body`。**GLB 探针 `meshes` 数=1 是交付前的必查项。**
2. **stageB 脚本的对象名是硬编码的**（Matsuri_Body/Matsuri_Metarig），跨资产移植要连同骨架改名一起改
   （本次连 `Matsuri_Rig` 名都带进了芦花件，靠 anim 步改名补救）。

## 路线定调与推广

- **四个千恋资产全部可走此线**（芳乃/茉子/丛雨各自有 Tripo zip 或可重生成；网格即 502 的 refit 代次产物）。
  每件成本 ≈ 一次 smart 链 + 一次 stageB + anim 移植，熟练后半小时级。
- 独角兽（战舰）24 骨老资产不在推广范围；碧蓝独角兽是未过闸门素材。
- Tripo 动画轨道只有 afraid/angry_01 两条库存动作；idle/walk 仍走自家手写（anim 脚本移植）。
- 小春已有 PBR 直用线（`602`），不必重做；其 refit 网格（`502`）如需动画可并入此线。

## 批量推广（2026-11-29 当晚完成，四件全部入库）

| 资产 | tri | S2 单骨最坏 | idle | walk | Tripo 轨 | 观感 |
|---|---|---|---|---|---|---|
| 芦花 | 52,594 | **176mm** | 3.6mm | 123mm/566 | afraid 101mm/144 | 碎花纹像素级 |
| 芳乃 | 49,833 | 167mm | 3.8mm | **29.5mm/70** | **afraid 16.4mm/27**（旧线 203mm 的头肩接缝随旧网格消失） | 白发水手服/蕾丝/发饰在线 |
| 茉子 | 49,895 | 269mm（upper_arm 松袖口，零 ≥300mm） | 16.7mm/278 | 172mm/2276 | afraid 173mm/939 | 黑长直/耳机/呆毛在线 |
| 丛雨 | 50,956 | **85mm（四件最优）** | 3.1mm | 32.6mm/156 | angry_01 39.7mm/160 | 绿发/菱纹袜/黄腰带在线 |

四件全 `deliver --poses --note` → **PASS_WITH_LIMITS**，asset.json 指针 `*_tripo_animated`，全树 status 0 红 0 黄。
anim 脚本模板化：从 `anim_tripo.py` 换路径/对象名即可（每件 30 秒）；stageB 对象名固定 Body/Metarig，无硬编码问题。
续接 `113` 的判断：**同一套 Tripo 网格质量下，绑定换成自家 Rigify 后全部达标**——Tripo 件救得活，死的只是它自带的绑定。

## 小春收尾（同日晚）：初始模型换 502 refit 件

旧小春网格无手指（`603`），初始模型直接换 `502` 的 refit 件（59,968 tri **单连通块/零边界/零翻面**，全项目网格健康度最优；
五指 467/539 + PBR 4 张直用）。动画轨道取自 `小春动作.glb`——**GLB 源用 GLB→FBX 中转**喂 `rtt_tripo.py`。
S2 单骨最坏 442mm（DEF-thigh 转腿裙摆拉拽，refit 大裙摆几何必然，同芦花 318/芳乃 412 族；knee_bend 30–47mm 膝以下干净）；
afraid 重定向 19.3mm/71 条。**PASS_WITH_LIMITS 入库**，指针 koharu_tripo。

新增两坑：
1. **ARP 侧视不辨左右 + 裙摆遮挡 → thigh 未镜像**（右 thigh x=+0.013 与左腿同侧），joints.json 手修 ±0.05 重跑。
   `103` 的「膝踝误差先目检再信」要加一条：**thigh 镜像也要目检 joints.json**。
2. **GLB 转 FBX 中转会把 118 拆件结构带进 blend**（`tripo_part_*` 网格+材质+失效贴图）——芦花系 zip 单网格无此问题。
   残留不影响交付 GLB（use_selection 只导选中件，meshes=1 已核），但 blend 必须清完再交。

至此**五个千恋资产全部完成 Tripo 重做线入库**。

## 复现（芦花）

```powershell
cd 千恋万花-马庭芦花\.work\tripo_redo
blender -b --factory-startup -P _rigcheck\tools/viewer/smart_render.py -- --in luhua_tripo.obj --outdir views
python _rigcheck\smart_joints.py --views views --out joints.json
blender -b --factory-startup -P _rigcheck\smart_metarig.py -- --in luhua_tripo.obj --joints joints.json --out stageA.blend --drop-face
blender -b --factory-startup -P stageB_luhua.py -- --blend stageA.blend --glb luhua_tripo_rigged.glb --save luhua_tripo_rigged.blend
blender -b --factory-startup luhua_tripo_rigged.blend -P _rigcheck\rtt_tripo.py -- <fbx> luhua_tripo_afraid.blend rig7.json
blender -b --factory-startup --python anim_tripo.py   # idle/walk/afraid 合轨 + 贴图打包 + GLB
python _rigcheck\run.py deliver --asset luhua_tripo --blend ... --glb ... --out asset.json --poses --note ...
```
