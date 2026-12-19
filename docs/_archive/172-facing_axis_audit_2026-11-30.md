# 172 · 朝向轴审计：OBJ 那个 90° 与「引擎正面」到底是哪个轴（2026-11-30）

> 摘要：朝向轴审计：Tripo 源本身朝 +X，8/8 交付件实测朝 +Y（=引擎 −Z）；§七 拍板选 A——改判据不改件，tools/geometry/facing.py 的 canonical_facing 认 +Y
> 服役：证据
> 来源：`tools/geometry/facing.py` 批量 + 四向渲图（`.work/arp73/axis_cross/`）
> 状态：11-30 定稿
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

**触发**：用户导入 Tripo 的 OBJ 发现对象带 `旋转 X=90°`，再手补 `Z=−90°` 才"正"，
问「是不是导出就带 90、必须手动 −90 才是引擎正面」。

## 一、90° 是 OBJ 导入器的默认轴转换，不是"导出带的"

`wm.obj_import` 默认 `forward_axis='NEGATIVE_Z', up_axis='Y'`：把 Y-up 源转成 Blender Z-up，
转换矩阵**挂在对象变换上**（不是烘进顶点）。实测 `丛雨-和服1.obj` 导入后：

| 项 | 值 |
|---|---|
| 对象变换 | `rot=(90, 0, 0)`、`scale=1` |
| 包围盒 | (0.367, 0.777, 1.000) → Z 最高 = 站直了 |
| **面朝** | **+X**（从 +X 渲出的是正脸，从 −Y 渲出的是侧脸） |

即：**90° 只解决"站直"，不解决"朝向"**。Tripo 源本身偏航了 90°，两种格式一致：

| 导入 | 对象变换 | 面朝（世界） | 依据 |
|---|---|---|---|
| `丛雨-和服1.obj`（默认） | rot=(90,0,0) | **+X** | 渲图：`from_+X` = 正脸 |
| `丛雨-和服-动作带贴图.fbx` | rot=(0,0,0) | **+X** | `tools/geometry/facing.py`：`toe−foot=(+0.0572,+0.0…)` |
| 交付件 `congyu_sym_animated.glb` | rot=(0,0,0) | **+Y** | `tools/geometry/facing.py`：`toe−foot=(0, +0.0572, −0.0502)` |

FBX 进来变换干净（rot=0）但仍朝 +X，说明**偏航来自 Tripo 导出本身**，不是 Blender 转坏的。

## 二、六种 Forward 设置实测（步长：一个参数换一步到位）

| `forward_axis`(up=Y) | 结果变换 | 面朝 | 判定 |
|---|---|---|---|
| `NEGATIVE_Z`（默认） | (90, 0, 0) | +X | 侧脸 ✗ |
| `X` | (90, 0, 90) | +Y | 背面 ✗ |
| **`NEGATIVE_X`** | **(90, 0, −90)** | **−Y** | **正脸 ✓（= 用户手工两步）** |
| `Y` / `Z` | (90, 0, −180) | −X | 侧脸 ✗ |
| `NEGATIVE_Y` | (90, 0, 0) | +X | 侧脸 ✗ |

> 用户截图里的 `X=90, Z=−90` 与 `forward_axis='NEGATIVE_X'` **完全等价**。做法没错，只是手工两步。
> 残留的 90° 是 Y-up→Z-up 必然产物；绑骨前应 `Ctrl+A` 应用，别带着 90° 进 ARP。

## 三、关键冲突：现有 8 件交付件朝 **+Y**，不是 002 写的 +Z

`tools/geometry/facing.py`（项目自带判据：脚趾骨相对脚骨的水平位移方向）批量跑 8 件登记 GLB：

```
matsuri_tripo / fangnai_sym / koharu_sym / luhua_sym / unicorn_tripo / lian_tri / unicorn :  facing = +Y
congyu_sym                                                                                :  facing = +Y
```

**8/8 全部 +Y**。Blender 的 +Y 经 glTF 导出（Blender→glTF：(x,y,z)→(x,z,−y)）后是引擎的 **−Z**，
即 **VRM 0.x 口径**；而 `002` 第 23 行写的是「朝 **+Z**（VRM 0.x 是 −Z）」。

所以：

| 口径 | Blender 里 | 当前状态 |
|---|---|---|
| VRM 1.0 / glTF / Unity 习惯 | 朝 **−Y**（数字键盘 1 看到脸） | 用户手工修完的结果 |
| VRM 0.x / 现有 8 件实测 | 朝 **+Y** | 全仓一致 |
| Unreal | forward = +X | 另配导出参数，别照搬 Unity |

**两种做法都"能进引擎"，但不能混**：新件按 −Y 绑、旧件全 +Y，等于交付面一半反向。

## 四、结论与纪律

1. **别再手工转两次**：导入就设 `forward_axis='NEGATIVE_X'`（或先按默认导入、再 `Ctrl+A` 应用旋转，
   然后按实际朝向补一次 Z 偏航），绑骨前物件变换必须是 `rot=0, scale=1`。
2. **朝向以 `tools/geometry/facing.py` 为准，不靠肉眼**：`python _rigcheck/tools/geometry/facing.py x.glb --json` → 看 `facing` 字段。
3. **口径待拍板**：`002` 写 +Z、实物 8/8 是 −Z。二选一：
   - 改 `002` 为「朝 −Z（VRM 0.x）」→ 零返工，新件跟随 +Y；
   - 坚持 +Z → 8 件全要补一次 180° 偏航 + 重跑探针（S2 读数会变，因 root 变换变了）。
   **在拍板前，新资产建议先跟随现状（+Y），避免又多一件反向件。**

## 五、复现

```bash
# 朝向（8 件都适用）
python _rigcheck/tools/geometry/facing.py rigcheck-assets/千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb --json
# 导入轴向扫描（六种 forward 组合）
blender -b --python .work/arp73/axis_try.py -- <某个.obj 绝对路径>
# 四向渲图（判"脸在哪边"）
blender -b --python .work/arp73/axis_shot.py -- <文件> <输出目录>
```

渲图落 `.work/arp73/axis_cross/`：`obj_from_+X.png`（正脸）、`fbx_from_-X.png`（背面）、
`glb_from_-Y.png`（背面）、`glb_from_+Y.png`（正脸）——四张互为对照。

## 六、四路互证（2026-11-30 复验，用户要求「先验证朝向」）

同一结论用四条互不依赖的路径各测一遍：

| # | 路径 | 方法 | 结果 |
|---|---|---|---|
| 1 | 交付 GLB → Blender 导入 | `tools/geometry/facing.py` 骨判据（toe−foot 水平分量） | **8/8 `facing=+Y`** |
| 2 | `.blend` 源文件 | 同上 | congyu / koharu 均 **+Y**（与 GLB 一致 → 朝向在骨架侧就定了，不是导出转出来的） |
| 3 | 渲图目检 | 每件 ±Y 各渲一张（`.work/arp73/facing_check/`） | 8/8 的 **+Y 图是正脸**（小春最清楚：+Y 见脸与水手领 V 口，−Y 见后脑勺与领后领结） |
| 4 | **原始 GLB 字节** | 不经过 Blender：解 `inverseBindMatrices`，取 toe−foot 在 glTF 空间的向量 | 8/8 `(x≈0, y≈−0.05~−0.08, z≈−0.056~−0.076)` → 水平朝向 **−Z** |
| 5 | 转换规则单测 | Blender 放标记于 `(0,−1,0)` 导出 GLB 再解包 | 落在 glTF **`(0,0,+1)` = +Z** |

路径 3 与路径 4 相互独立（一个靠导入器 + 渲图，一个纯字节解析 + 矩阵求逆），指向同一结论：

> **现有 8 件交付件在引擎空间朝 −Z（VRM 0.x）**；`002` 写的「朝 +Z（VRM 1.0）」与实物不符。

### 6.1 反面教材：脚部前伸不对称不能当判据

我曾用「脚趾端比脚跟端长 → 长的一侧是正面」做纯几何判据，8 件实测 **6 件给出反号**
（Y 轴前伸差 −6.3 ~ −42.7 mm，仅 congyu(+12.8)、lian(+5.1) 为正）。
噪声源：鞋跟、裙摆下摆、脚踝一并落进最低 6% 的切片。**这条别再用了**，
判朝向只认 `tools/geometry/facing.py`（骨）或渲图/GLB 矩阵。

### 6.2 复现

```bash
# 路径 1/2：骨判据（.glb 与 .blend 都可）
python _rigcheck/tools/geometry/facing.py rigcheck-assets/千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/congyu_sym_animated.glb --json

# 路径 4：纯字节解析（不经过 Blender 导入器，用 Blender 自带 python 跑）
"C:/Program Files/Blender Foundation/Blender 5.2/5.2/python/bin/python.exe" \
  .work/arp73/glb_skin_axis.py 千恋万花-*/绑定成品/*.glb

# 路径 5：转换规则单测
blender -b --python .work/arp73/glb_axis_unit.py

# 路径 3：批量渲图（±Y 各一张，落 .work/arp73/facing_check/）
blender -b --python .work/arp73/facing_verify.py
```

## 七、决策落地：2026-11-30 选定 A（改判据，不改件）

用户拍板 A。已落三处：

| 位置 | 改动 |
|---|---|
| `002` 第 23 行 | 「朝 **+Z**（VRM 0.x 是 −Z）」→「朝 **−Z**（VRM 0.x 口径 = Blender 里朝 **+Y**）」，并留删除线记录原判据与改判理由 |
| `_rigcheck/tools/geometry/facing.py` | `canonical_facing` 由 `facing == "-Y"` 改为 **`facing == "+Y"`**；头部注释补基准说明。**2026-12-02 起该字段改名 `facing_spec_ok`**（旧名保留为别名）——它判的是**朝向轴**，与 `docs/125` 的「左右 canonical（`l_side`）」是两个正交量，同名会互搏（R35-F1） |
| `tools/geometry/facing.py` 骨名表 | 补 ARP 的 `toes_01.*` / `toe_01.*`（原来遇到 ARP 件直接判「找不到脚趾骨」，`173` 实测发现） |

改完复验：8 件交付件 `facing=+Y` / `facing_spec_ok=true` 全绿（旧字段 `canonical_facing=true` 同值）；用户手工绑的
`ARP绑骨成品.blend` 实测 `facing=-Y` / `facing_spec_ok=false` → **交付前需偏航 180°**。

> **读法提醒（R35-F1，2026-12-02）**：`facing_spec_ok=true`（朝向轴合规）
> **不等于**「左右标注 canonical」。8 件指针件里 7 件 `l_side` = 非canonical
> （`docs/125` L2）——两个字段都是真值，别当成一个。

> 判据翻转的代价：以后新件若朝 −Y，`tools/geometry/facing.py` 会直接判不合规。这是对的——
> 反向件与存量混放，比"指标差一点"难查得多。
