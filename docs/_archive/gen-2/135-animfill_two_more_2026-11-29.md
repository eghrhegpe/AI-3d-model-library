# 135 · 补齐 `131` 库缺的动作面：战舰 / 碧蓝 / 莲 / 小春

> 一句话：八件动作面收口（全齐 5 段）+ 两条旧账（rig.animations 漏更 / 有材质零贴图）
> 服役：证据
> 来源：本机实跑（无头）
> 状态：11-29

日期：2026-11-29
前置：`131`（动画库）、`133`（常量动作闸门）、`134`（死动画修复 + 四件补到 5 段）
范围：`134` 之后剩下两件只有 `angry_01` 的（战舰少女-独角兽 / 碧蓝航线-独角兽）、只有情绪动作的莲，
以及**小春**（`134` 里刻意留白的最后一件，理由见 §六）。

---

## 一、结果：8 件全部齐 5 段

| 资产 | 骨架 | 装的动作 | 5 段形变（afraid / agree / angry / idle / walk，mm） |
|---|---|---|---|
| 战舰少女-独角兽 | `SU_Rig` | +afraid +agree | 36.10 / 33.55 / 34.97 / 2.44 / 28.37 |
| 碧蓝航线-独角兽 | `Uni_Rig` | +afraid +agree | 20.32 / 20.06 / 25.44 / 2.05 / 18.96 |
| 莲 | `Lian_Rig` | +idle +walk | 23.86 / 22.63 / 24.84 / 7.60 / 47.06 |
| 鞍马小春 | `Koharu_Sym_Rig` | **afraid 修活** +agree +angry_01 | 31.90 / 34.76 / 38.55 / 0.96 / 3.85 |

`angry_01` 一列在三件里是**旧件复测**：逐字相同（34.97 / 25.44 / 24.84），说明装新片段没碰到它，改名也没碰到它。
小春的 `idle`/`walk` 也是旧件原样（0.96 / 3.85，逐字相同），只有 `afraid` 从 **0.00 → 31.90**。

几何逐项对账（新件 vs 旧指针）：`vertices / triangles / materials / images / joints` 四件全等——
战舰 `33218 / 45824 / 1 / 1 / 73`、碧蓝 `34248 / 51239 / 1 / 2 / 73`、莲 `54577 / 48248 / 103 / 103 / 73`、
小春 `179874 / 59968 / 1 / 0 / 73`（小春包围盒 min/max 也逐位相同）。

`flowcheck` 四件的 `S4` 全过（5 段 / 死 0）；战舰/碧蓝/莲 `S2` 也过，小春 `S2` 仍 2 条 `EMPTY_CHAIN`（§五#1）。

---

## 二、`idle`/`walk` 不是抽库：库里三条全是情绪动作

`_animlib` 里只有 `afraid` / `angry_01` / `agree`。基础位移得用 `redo_idlewalk.py` **程序化生成**
（idle 120 帧呼吸、walk 60 帧步态，30 fps），它打的是 Rigify **FK 控制骨**（`chest`/`hips`/`head`/
`thigh_fk.L`/`shin_fk.L`/`upper_arm_fk.L`/`torso`），因此必须先 `IK_FK=1.0`
（`docs/102` 铁律：IK 模式下 FK 键被约束吞掉，GLB 里只剩 1~2° 假动画）。

这解释了为什么装 clip 与打 idle/walk 的顺序不能反：`animlib_apply` 的映射**只认 `DEF-` 骨**
（`build_map` 取 `bones = [... if b.name.startswith("DEF-")]`），与 IK_FK 无关；而 `redo_idlewalk`
打的是 FK 控制骨，且它末尾会把 `animation_data.action` 置空、把 NLA 叠好再导出——
先装 clip 再打 idle/walk，三条 retarget 才会被一起叠进 NLA。

实测这三件的主骨架 `rotation_mode` 本来就是全 `QUATERNION`（501/501），所以 `134` 那个
「一根不匹配就整段降级」的坑没有在这里复现。

---

## 三、三个坑，都是闸门先发现、我再回头定位

### 1. `Armature|angry_01.001` 被当第 6 段导出，222 通道全 2 帧

`redo_idlewalk` 跑完第一次，闸门直接 FAIL：

```
anim [('afraid_retarget',63), ('agree_retarget',97), ('angry_01.001_retarget',85),
      ('Armature|angry_01.001', 2), ('idle',121), ('walk_cycle',61)]
FAIL ANIM_CONSTANT - Armature|angry_01.001（222 通道全 ≤2 帧）
```

`Armature|angry_01.001` 是 Tripo 动作 zip 里带进来的**原始 FBX 动作**，键的是源骨架的名字，
在本骨架一条都对不上。它有 `fake_user=True`，glTF 导出器按「活动动作 + NLA 轨道 + 有 fake_user 的动作」
取动画，于是把它当独立一段导出——形状完全合法（有 animation / sampler / 时长 2.83s），
引擎里播起来不动。**这正是 `133` 那条闸门存在的理由：它在交付前逮住了。**

### 2. `--clean-fbx` 会删掉要保留的那条

`redo_idlewalk --clean-fbx` 按 `a.name.startswith("Armature|")` 删动作。而 Tripo 线交付件的动作名
恰好就是 `Armature|angry_01.001_retarget`——**按前缀删，把唯一要留的那条也删了**，
`pre = [a for a in actions if "retarget" in a.name]` 再取就是空。所以不能用它，得精确删。
已固化成 `anim/anim_prep.py`（删未重定向的原始动作 + 动作名归一），两只实测复现、在莲上正确空操作。

### 3. 碧蓝 blend 5.5 → 48.2 MB：贴图被 pack 进来

`animlib_export` / `redo_idlewalk` 都会把未 pack 的图 pack 进 blend（`133` 纪律：外部临时目录一清，
导出就静默丢贴图）。碧蓝两张 8K（`uni_bake_n` 21.8 MB + `uni_bake_d` 20.1 MB）原本是外链，pack 后
blend 从 5.5 涨到 48.2 MB。**验证贴图没被改**：新旧 GLB 里两张图的字节数（21826720 / 20122307）
与 md5 完全相同。战舰 2.6→5.8 MB 同理。

---

## 四、顺带修掉的台账失真

`asset.json` 的 `rig.animations` 在 `134` 补动作时漏更新——芳乃/丛雨/茉子/芦花四件还写着 3 段，
和指针 GLB 里实际的 5 段不符。这类字段一旦漂了，下一个会话就会照着错清单干活。这次改成
**以指针 GLB 为准整表同步**（读 GLB 的 `animations[].name`，与 `rig.animations` 比对后写回），
四件各 3→5；战舰/碧蓝的 `reasons` 里旧动作名 `Armature|angry_01.001_retarget` 也一并改为
`angry_01_retarget`。

---

## 五、留下的

1. **小春的 `forearm`/`hand` 整族 0 权重仍在**（闸门 FAIL `EMPTY_CHAIN` ×2，`132` 已记）。
   这是重绑层面的债（`129`/`503` 的域），动画侧改不动——本次只把它的死动作修活、补到 5 段，
   权重一个字节没碰。
2. **小春交付件没有贴图**（`materials=1 / images=0`，材质里 `baseColorTexture` 为 `None`）。
   这个缺陷**旧件就有**，不是本次引入：blend 里 4 张贴图指向 `.work/tripo_redo/refit/`
   （相对路径 `//../../../../千恋万花-鞍马小春/.work/tripo_redo/refit/texture_pbr_20250901*.png`），
   而那个目录已被清空，`animlib_export` 报 `PACK_FAIL|missing ×4`、`packed=0`。
   旧指针件同样是 `images=0`——也就是说小春从 17:39 那版起就是**白模交付**，只是四条闸门
   没有一条把「有材质但零贴图」当红项。要修得先找回 refit 贴图（或从 `obj再贴图模型` 重新烘焙），
   属于资源找回，不是流程能补的。
   **已补闸门**：`flowcheck` 新增 `S3 材质带贴图（materials>0 时 images 应 >0）`，小春 WARN、
   其余七件 PASS。没放进全树 `glb_gate`：全树 62 件里 14 件命中，大半是 upstream 示例与
   `congyu_animated`/`*_rigged_v2` 这类已废弃中间版本，整树报会把真问题重新淹掉（`132` 教训）。
3. `walk_cycle` 的超线边：战舰 109 / 碧蓝 35 / 莲 177（gate 9 mm）。三件都是 Tripo 网格 + 程序化步态，
   是 S2 的债（茉子 `walk` 170 mm / 2688 边同源），不是本次引入。
4. 莲的 blend 里 `Armature`（42 骨 Tripo 源骨）、`Metarig`（158 骨）与 132 个 `WGT-*`/`tripo_part_*`
   仍在文件里，靠导出只选 `LianBody`+`Lian_Rig` 保证不进交付件（`116` 坑）。未清理，因为清理
   会改动 sibling 正在核的骨架结构。

---

## 六、为什么最后才动小春

`134` 里写「小春不在内」，理由是兄弟会话正在改它的 `129`/`503`。这次动它之前先确认了三件事，
不是「等久了就上手」：

1. **它已经没人写了**：`绑定成品/` 两份文件最后写入 17:39，`asset.json`/`说明.md` 最后写入 18:15，
   之后 40 分钟无变化；兄弟会话 18:53 的提交是文档（根 README / 72 条清单链接化），不是资产。
2. **我的改动与 `503` 不重叠**：`503` 修的是网格帧错位（几何/坐标系），我只做
   `fix_anim_modes`（88 根骨 `rotation_mode`）+ 两条 clip，产出件几何与旧件逐位相同
   （verts/tris/min/max 全等）——`503` 的修复被完整保留。
3. **改完立刻用闸门自证**：`S4` 从「3 段 / 死 1」变「5 段 / 死 0」，shape 层零变化。

如果兄弟会话下一轮要重绑小春，我这版会被覆盖，代价为零——但至少在那之前，它不是「交付了一个
播起来定格的动作」。

