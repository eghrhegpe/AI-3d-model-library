# 168 — 权重源 A/B：把「骨架固定、只换权重」这件事在 73 骨交付骨架上跑完（2026-11-30）

> 一句话：**权重源 A/B（骨架固定）**：ARP 权重搬 73 骨 → 峰值 −32% 是假象（超线边 +35%、手指 30 骨 0 权重）；骨热 → 超线边 −11% 但手指弥散 205mm。结论：不换权重源，Rigify 现权重三臂最平衡
> 服役：证据
> 来源：本机实跑（三臂 GLB 探针 + 手指活性判据；基线复现 asset.json 85.98mm）
> 状态：11-30
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

**为什么要跑**：`100` §十 证明过「换权重比换骨架划算」（92.70→46.79 mm），但那次落点是自建 24 骨；
**ARP 权重从没被搬到 73 骨交付骨架上试过**。`179` §七 记下这张没打的牌后，本轮把它打完。

**方法（骨架固定、单变量）**：从登记交付件 `千恋万花-丛雨/绑定成品/congyu_sym_animated.blend` 剪出（dangling-ok：绑定成品已清理）
只含 73 根 `DEF-*` 的纯 FK 骨架（去 Rigify 控制层 / 约束 / 84 条数据层驱动），网格与贴图不动；
三臂都**导出 GLB 再量**（`glb_probe --poses`，量交付物而不是工程），gate 9.11 mm、438 姿态。
基线由本轮重测复现，与 `asset.json` 登记的 85.98 mm 一分不差。

## 一、三臂读数（成对读：峰值 + 超线边）

| 臂 | 权重来源 | S2 最坏 | 最坏骨 | TOP15 超线边 | >2× 线 | 失败姿态 | 手指骨 45° 位移 | 判定 |
|---|---|---|---|---|---|---|---|---|
| A0（基线） | Rigify 现权重 | 85.98 | `DEF-upper_arm.L` Z | 14,859 | 4,765 | 268/438 | **14.5 mm** / 484 点 | 参照 |
| A1 | ARP 自动权重 → 73 骨（`arp_graft`） | **58.49**（−32%） | `DEF-spine` X | **20,035**（+35%） | 6,083（+28%） | 149/438 | **0.00 mm / 0 点** | **否决：手指链死** |
| A2 | 骨热 `ARMATURE_AUTO`（73 骨上直接算） | 86.65（+0.8%） | `DEF-upper_arm.L` Z | 13,194（−11%） | 5,130（+8%） | 302/444 | 205 mm / 618 点 | **否决：权重弥散** |

**手指活性检查**（新增判据，本轮补的）：单独把 `DEF-f_index.01.L` 转 45°，量网格位移。手指长约 20 mm，
45° 应当在 15 mm 量级——Rigify 14.5 mm 正常；ARP 0.00 mm = 有骨无权重；骨热 205 mm = 权重漏到手臂上。

## 二、结论

1. **不换权重源。** Rigify 现权重是三臂里唯一「峰值 / 超线边 / 手指」三项都不塌的。
2. **A1 的「峰值 −32%」是典型假象**：它不是把形变做好了，而是把手臂的压力挪到脊柱
   （超线边 +35%、>2× 线 +28%，最坏骨从手臂换成 `DEF-spine`），同时 30 根手指骨拿到 0 权重。
   有骨无权重 = 死链，直接违反 `002` 的「≥60 骨且含手指链」——ARP 在这一步不是指标差，是不合规。
3. **A2 的「超线边 −11%」也不能采信**：手指 205 mm 说明骨热把手指权重弥散进了手/前臂，
   读数好看是被摊薄，且 >2× 线反而 +8%。这与 `200` 记的「全绑 spine 峰值就掉」是同一类作弊路径。
4. 若还要压 S2，方向不是换权重源：跨关节长壳要**中继骨链**、硬分段要**分件**（`200` 末节），
   或回生成端减面。

## 三、副产品：两套同源件并存，最容易量错

`绑定成品/` 里同时躺着 `congyu_animated.*` 与 `congyu_sym_animated.*`：前者 S2 最坏 **129.93 mm**、
后者 **85.98 mm**；`asset.json` 登记的是**后者**（sym 骨架）。本轮第一遍就锚错到前者，
若不自查会把整个 A/B 基线带偏 44 mm。

> **读数锚定纪律**：S2 数字必须先看 `asset.json` 的 `files.glb`，再拿那个文件重测一次基线，
> 两者对上才继续——别凭文件名里的「animated」猜。

## 四、复现

```bash
# 0) 剪 73 骨纯 FK 骨架（交付件副本，不碰原件）
blender -b 千恋万花-丛雨/绑定成品/congyu_sym_animated.blend --python .work/arp73/mk73.py -- --out .work/arp73/sym73_clean.blend  # dangling-ok：绑定成品已清理，读数留档
# 1) 基线（交付 GLB）
blender -b --python _rigcheck/glb/glb_probe.py -- --glb 千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb --out .work/arp73/base_sym_glb.json --poses
# 2) A1：ARP 绑定 → 搬权重 → 量
blender -b --python .work/arp73/arp73_bind.py -- --blend .work/arp73/sym73_clean.blend --out-blend .work/arp73/arp73_bound.blend
blender -b --python _rigcheck/arp_graft.py -- --arp .work/arp73/arp73_bound.blend --base .work/arp73/sym73_clean.blend --out-blend .work/arp73/graft73.blend --out-glb .work/arp73/graft73.glb
blender -b --python _rigcheck/glb/glb_probe.py -- --glb .work/arp73/graft73.glb --out .work/arp73/graft73_deform.json --poses
# 3) A2：骨热
blender -b .work/arp73/sym73_clean.blend --python .work/arp73/heat_bind.py -- --out-blend .work/arp73/heat73.blend --out-glb .work/arp73/heat73.glb
# 4) 手指活性（三臂通用）
blender -b .work/arp73/<arm>.blend --python .work/arp73/finger_check.py
```

ARP 无头两处坑本轮实测确认（`overlay` / `reset_all_controllers`），补丁落 `.work/arp73/patch_arp.py`
（等价 `_rigcheck/workflows/binding/arp_headless_patch.py`，适配本机 `auto_rig_pro-master` 目录名）。
ARP 本机 human 预设**只有 `spine_01/02` 两根参考骨、没有 `spine_03`**，且带权重的只有 29 根（无手指）——
后者是 A1 手指链死的直接原因。

## 五、为什么不走 FBX 口径（2026-11-30 补测）

用户问「为啥不用 fbx 版」。查证分两块：**仓库里根本没有交付件的 FBX**，以及**FBX 往返会改边计数**。

### 5.1 仓库里的 16 个 FBX 都不是「交付件的 FBX」

| 位置 | 是什么 | 为什么不能当 A/B 的底座 |
|---|---|---|
| `_animlib/src/*.fbx`（6 个） | 动作库源，retarget 输入 | 骨集/网格都不是交付件，换它=同时动骨架与网格 |
| `*/生成源（tripo3d-p2)/智能网格/*.fbx` | 生成端**自带绑定** | `AGENTS` 明令剥掉它自带坏绑定；用它=测 Tripo 的权重，不是测 Rigify vs ARP |

交付件本身只有 `.blend` + `.glb`（`002` 的「格式三腿分治」：交付腿 = GLB + `.blend`）。

### 5.2 实测：FBX 往返保峰值，但边计数漂 6.6%

把 `sym73_clean.blend`（73 骨 / 25,901 顶点）导出 FBX 再回导，同参数量一次：

| 项 | 直读 `.blend` | FBX 往返 | 差 |
|---|---|---|---|
| 顶点 / 边 / 面 | 25,901 / 75,802 / 49,777 | 25,901 / 75,802 / 49,777 | **一字不差** |
| 骨 / 带权重骨 | 73 / 53 | 73 / 53 | 同 |
| 顶点组 | 73（含 20 个空组） | 53 | 空组被导出器修剪 |
| S2 峰值 | 85.98 mm（`DEF-upper_arm.L` Z−45） | **85.98 mm** | 同 |
| 超线边合计 | 14,859（GLB 口径） | 13,881 | **−6.6%** |

即：**峰值可以拿 FBX 复现，判决指标「超线边数」不能跨格式比**。原因是超线边落在「哪些边」上受
顶点合并/UV 缝处理影响，GLB 与 FBX 两条导出链的缝合策略不同（GLB 会按 UV/法线缝拆点）。

### 5.3 结论（口径纪律）

- 手工复现峰值：FBX 或 `.blend` 都行（`.work/arp73/sym73_clean.fbx` 已备好）。
- **A/B 判决只认一个口径**：`.blend` 直读（权重真身，无 export 损失）+ 交付 GLB（`glb_probe`）。
  混格式会让 −6.6% 的格式税混进「+35% 超线边」的判决里。
- `002` 已写死 FBX 的定位：只当目标引擎要求时转，**转完必须重跑 GLB 口径探针复核**。
