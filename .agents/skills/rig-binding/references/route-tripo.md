> 绑定口径以本 skill 为准（`docs/793` 自生成侧迁入）。

# 外线 · Tripo 网页版绑骨与动画技能卡

## 定位

这是 [u2-bind-pointer](../../3d-asset-pipeline/references/u2-bind-pointer.md) 本地绑骨之外的一条网页版路线，用途有三：
**预览绑定效果、产出/提取动画曲线、评估生成端骨架结构**。

> **项目口径（2026-12-09）**：本项目交付**一律自行绑定**（[u2-bind-core](u2-bind-core.md) §默认口径），Tripo Rig 的用途限「看它怎么绑」与「抠动作曲线」，产物不登记进 `asset.json` 交付指针；交付绑定按 u2-bind-core §默认口径走本地。

本项目交付骨架仍走 U2 本地路线。两者按用途分工，不是非此即彼的否定关系；
本卡写清楚「哪部分可拿来用、哪部分不进交付、格式怎么对齐」。

## 上游 / 下游

| 方向 | 指针 | 交接物 |
|---|---|---|
| 上游 | [u2-bind-pointer](../../3d-asset-pipeline/references/u2-bind-pointer.md) 预检 + [s5a-texture-first](../../3d-asset-pipeline/references/s5a-texture-first.md)（G2 贴图，工具卡 `s5a`） | T/A-pose 整模、预算过闸 |
| 本卡 | 外线 网页绑骨/动画 | 预览骨架、动画曲线、候选 FBX/GLB |
| 下游 | 回 U2 形变闸门 → S6 | 重定向到自家骨架的动画；生成端骨架只作参照 |

## 官方可核对的流程

> **证据等级**：本节外部事实来自 2026-12 网页检索，仓内无截图/日志落盘；产品页会改，引用前按官方页面复核当期口径。

1. 打开 **Rig** 模块，选择模型（可上传或直接用工作区里的模型）。
2. 选骨架类型：**Humanoid**（双足）或 **Others**（四足、六足、八足、鸟类、蛇形、鱼类）。
3. 选骨架预设：**ActorCore / Mixamo / UE5 Mannequin / VRM 1.0 Humanoid / Unity Humanoid Compatible**。
4. 点击 **Rig**，自动生成骨架与蒙皮权重；在查看器里旋转关节预览。
5. 切到 **Animate**：动作库、Text-to-Motion（自然语言描述动作）、Multi-Stage Motion（多段组合）；
   官方完整流程给出的动画时长上限为 **10 秒**。
6. 导出：FBX / GLB / OBJ。FBX 与 GLB 可带骨架和动画，OBJ 仅几何；
   勾 **Export Skeleton**，并选择要一起导出的动画数量；可用 **Bottom-center pivot** 对齐地面原点。
7. 成本：绑定消耗 **20 credits**。

官方提示的常见问题区是**肩、髋、手指**，导出前应旋转关节检查；
AI 生成的头发几何按静态处理，不参与模拟。绑定后的模型可与 Mixamo 互通。

## 格式冲突（用之前先看这张表）

| 维度 | 官方口径 | 本项目口径（docs/114 实测） |
|---|---|---|
| 推荐导出 | FBX 能可靠保留骨架层级、权重与动画片段 | 交付/交换一律 GLB；FBX 仅在目标引擎点名时导 |
| PBR | — | FBX 四件套只剩 basecolor + normal；GLB 自动内嵌、零丢项 |
| 动画名 | — | FBX 轨道名带骨架前缀，进引擎需改名；GLB 名字干净 |
| 面数 | 三角/四边均可生成 | GLB 导出必然三角化；四边面件不进交付腿 |
| 素模 | OBJ 支持导出 | OBJ 无蒙皮无动画，只当素模交换腿 |
| 贴图路径 | FBX 外挂 `.fbm/` | 必须 `path_mode='COPY'` + `embed_textures=True`，只给后者无效 |

处理口径：预览与动画源可保留 FBX；交付按项目既定 GLB，或按引擎要求导 FBX 并修导出旗标与动画名。
**官方推荐 FBX 不改变项目交付格式。**

## 项目分工口径（中性表述）

- **生成端骨架**：结构上是一套完整绑定件，但权重分布与本项目交付目标不匹配——
  两批产物（41 骨 / 42 骨）四肢主骨零权重、手指与表情链缺失、单骨姿态超线率 78–80%
  （docs/130）。因此本项目将其定位为**预览与动画源**，不作为交付骨架。
- **动画曲线**：纯旋转轨道与权重无关，可单独取出来重定向。docs/115 的 22 对骨名映射全中，
  多件资产重定向后落在权威基线内；这是本卡最可复用的产出。
- **交付骨架**：走 U2 本地 Rigify/ARP 路线，按预算、形变双口径与观感闸门验收。
- 绑定与模型自身的网格、UV、材质关联，换用时要按「替换整套」评估，半套骨架拼接不作方案。

## 动画曲线取用（最小步骤）

1. 只取旋转轨道，不取生成端权重。
2. 同 rest 前提：源与目标都必须是 T/A-pose。
3. 建骨名映射表；twist、手指、发裙辅助链按需取舍，不强行一对一。
4. 纯旋转增量写进目标骨 parent 空间：`D(f) = L_src(f) @ R_src⁻¹`，`L_tgt(f) = D(f) @ R_tgt`，location 不动。
5. 用 `anim_probe` 双口径读数：**最坏 mm + 超线边数**；验证用 `--step 1` 全帧，
   目标资产按 `asset.json.files.glb` 锚定，别凭文件名猜。
6. 落基线再进 U2 验收；超线就归因到权重接缝或骨架适配，记录 known_limits，不硬塞。

## 停止条件

- 只要动画曲线 → 抽取并重定向完成，进 U2 形变闸门；
- 要交付骨架 → 回 U2 本地路线，生成端骨架仅作参照；
- 只要预览/动作测试 → 本卡产物留在 `.work/`，不登记进 `asset.json` 交付指针；
- 格式冲突未处理（导出旗标、动画名、PBR 降级）→ 不交付。

## 来源

- [骨骼绑定与动画产品文档](https://www.tripo3d.ai/zh/product-doc/module-post-processing/rigging-animation) — 类型/预设/20 credits/导出建议
- [AI 自动绑骨功能页](https://www.tripo3d.ai/zh/features/ai-auto-rigging) — 97 个预制动作、Text-to-Motion、导出格式
- [P2.0 完整角色流程](https://www.tripo3d.ai/zh/tutorials/mesh-game-character-p-2) — Animate 三种动作来源、10 秒上限、FBX Export Skeleton
- [预设动画导出说明](https://www.tripo3d.ai/blog/apply-preset-animations-to-3d-character) — FBX/GLB 带骨骼动画、OBJ 仅几何、Bottom-center pivot
- 本机：`docs/114` 格式往返实测 · `docs/130` 生成端绑定三层判词 · `docs/115` 动画重定向五资产实跑 ·
  [tutorial-binding-routes](../../3d-asset-pipeline/references/tutorial-binding-routes.md) 分工判据
