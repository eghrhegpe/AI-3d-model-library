# 1120 · DeepSeek 官方 Blender 模型：上游落盘 + 三件事复现（2026-12-07）

> 一句话：社区开源件 `deepseek_pure.blend` 落进本机 `upstream/DeepSeek_Blender_Model/`（不入库），并按本库链路跑通三件事——配骨盘点（143 件 / rigify 559 骨）、头发跟头（head 转 45° 中位 76.2mm / max 376.1mm）、裙骨链（单骨 25° 中位 0 / max 227.5mm）；它也反证了「头发不跟头」只是发布版把修改器关了，不是技术限制。
> 服役：证据
> 来源：GitHub `xxxxxxur/deepseek-blender-model`（LFS 62,027,726 B，sha256 `573656d2…b80ed`）+ 本机 Blender 5.2.5 无头实跑
> 状态：12-07 建；许可是 CC BY-NC-SA 4.0，只借方法不复制资产

## 一、落盘与校验

- 本地路径：`upstream/DeepSeek_Blender_Model/`（`deepseek_pure.blend` + `README_upstream.md`）。
- `upstream/` 被 `.gitignore` 整目录排除，62MB 不进本库 git；README 里记了 sha256 与 LFS oid，二者一致。
- 工程由 Blender 4.5 保存，5.2.5 无头能开；打开时 `rig_ui.py` 被跳过（工程脚本禁用，属正常）。

## 二、许可边界

CC BY-NC-SA 4.0：署名、非商业、相同方式共享。**任何基于这份 `.blend` 的改编产物都必须同许可**；
本页只记录方法观察（发/裙怎么给权重），不复制网格与贴图，因此不受传染条款约束。

## 三、复现 1：配骨盘点（`weight/weight_inventory.py` 直接跑通）

| 件 | 顶点 | 有权率 | 权重和 mean | 影响骨均 | >4 骨顶点 |
|---|---|---|---|---|---|
| body | 8,065 | 100% | 0.982 | 2.29 | 320 |
| dress1 | 53,956 | 100% | 1.000 | 2.77 | 3,948 |
| dress2 | 15,457 | 100% | 1.000 | 3.61 | 4,098 |
| dress3 | 24,090 | 100% | 1.000 | 2.96 | 2,183 |
| ear | 900 | 100% | 1.000 | 1.62 | 0 |

工具是骨名无关的，rigify 的 `DEF-*` 命名不用改代码就能盘；读数落 `weight_deepseek/pure/inventory.json`。
注意它不是干净件：`body` 权重和最低 0.898、3,948 个顶点挂 4 骨以上，和它的头发里混遮罩组是同一类问题。

## 四、复现 2：头发跟头（head 转 45°）

- 摆 `head` 骨 z=45°（rigify 控制骨，DEF 链跟着走），头发求值位移：**中位 76.2mm，max 376.1mm**。
- 对照 `weight_deepseek/pure/rest.png` 与 `head_yaw45.png`：静止时两侧发对称；转头后整片发随头扫向一侧，发丝没有拉断。
- 权重层面的对应：hair 的骨权重里 `DEF-spine.006` 与 `head` 各约 20%，本质就是本库 `hn`（Spine2 并到 Head、Spine1 并到 Neck）的同款分层；它的实现不干净（`蓝色` 25%、`法线` 23% 是非骨组），所以只借结构不借数值。

## 五、复现 3：裙骨链（单骨 25°）

- 摆 `dress.071` x=25°，`dress3` 位移：**中位 0.0mm，max 227.5mm**——只有该骨覆盖的那一小片动，其余裙面纹丝不动。
- 这正是本库在 `docs/1115` 里讨论的「独立裙骨」路线：裙摆不是整片挂 Hips，而是被一串 `dress.059–083`（单骨 6–7%）分片驱动。
- 副作用也复现出来了：单骨大角度会让围裙前片出现锐利折痕（`dress_bone25.png`），说明裙骨链必须配合角度上限或分段权重，不能当自由关节用。

## 六、踩到的坑（复现用）

- 该工程的输出格式被设成 **FFMPEG（动画）**，直接改 `image_settings.file_format='PNG'` 会静默崩；解法是新建 Scene（`PNG` 合法），再把 `bpy.data.objects` **逐个 link** 进新场景（只 link 顶层 collection 只拿到 15 件，会渲出空图）。
- 新场景要显式 `scene.camera = cam`，否则 Workbench 渲出纯灰底。

## 八、零权重骨真的无用吗：两件资产给出相反答案

`weight/weight_inventory.py` REV2 增加了零权重骨三分类（`ZERO_AUDIT`：LEAF / CONTROL / MECHANISM / MECHANISM_PREFIX），两件资产对照：

| 资产 | 总骨 | 有皮肤权重 | 零权重 | 其中叶骨 | 机构骨（约束目标） | 前缀机构（ORG/MCH） | 控制骨 |
|---|---|---|---|---|---|---|---|
| DeepSeek_Reset（mixamo 单层） | 67 | 54 | 13 | **13** | 0 | 0 | 0 |
| DeepSeek_Blender_Model（rigify） | 559 | 222 | 337 | **9** | 205 | 116 | 7 |

- RESET 的 13 根全是叶骨：`*HandIndex4/Middle4/Pinky4/Ring4/Thumb4`、`Left/RightToe_End`、`HeadTop_End`，
  无子骨、无约束引用、无动画通道。**实测删掉它们：网格顶点位移 0，但 glTF 的 joints 从 67 掉到 54**
  ——形变上无用，导出/重定向契约上有用（Mixamo 命名表里这些是链末端锚点）。
- 参考件的 337 根零权重骨里，**321 根是机构**（205 根被约束当 subtarget：root 12 次、shin/forearm tweak 各 5 次……；
  116 根是 ORG-/MCH- 前缀），真叶骨只有 9 根（IK pole 的 VIS、`thigh_parent`、`eye.144`）。
  删这些不是"瘦身"，是拆 rig。

结论：**"零权重"只说明「不参与蒙皮」，不说明「无功能」**。可裁剪判据应同时满足四件事——
零权重、无子骨、无约束引用、无动画通道——再叠加"非重定向契约骨"这一条人工判断。
本库 mixamo 资产只满足前四条、踩最后一条，因此不建议裁。

## 七、结论

1. 「头发不动」是发布选项：同一角色有两版，一版关修改器（上游 RESET）、一版全开（本件），权重思路一致。
2. 裙子两条路都有实物：Hips + 下摆大腿混合（本库 α 方案）vs 专属裙骨链（本件）；后者的代价是折痕与角度管理。
3. 下一步若要在自家资产试裙骨链，先在这件参考上量「多少度的单骨旋转开始出折痕」，把角度上限当参数带回来。
