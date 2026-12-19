> 摘要：给「贴图生成」立一个统筹文件夹 `_rigcheck/texgen/`：读模型 → 选路线 A–E → 列门禁/产出/验收；新增外部 AI 上色路线 E（先分析确认再上色，默认 7.5 成、2K）；并按 2026-12-19 联网调研吸收了本地生成端路线与多项工作流约束。
> 服役：证据
> 来源：`_rigcheck/texgen/texgen_plan.py`、`texgen_brief.py`、`texgen_check.py`、`texgen_routes.py` 与 `tests/test_texgen.py`。
> 状态：生效（texgen=1）。

## 一、先回答：最近是不是只研究 UV 生成？

**是偏科，但不是空白。** 以 2026-12-19 拉取的 `_rigcheck` `origin/master` 计，近 3 天（12-16 起）607 条提交里，主题含 UV / 展开的 101 条；含 tex / 贴图 / texture 的 27 条，逐条看主要是**贴图族归位（ownership）、贴图审计与门禁证据（assetgate / glb_texture_peek）**，没有贴图生成算法或上色研究。UV 侧则新增了自动规划、UV 岛重试与修复、大三角重叠摸排等实验（例：`2026-12-19-uv-auto-plan.md`）。

既有贴图能力（都在，但分散）：

| 已有 | 管什么 | 缺什么 |
|---|---|---|
| G2 贴图卡（g2-texture-first / g2-texture-patch / tutorial-texture-routes） | 路线 A 生成端直出 / B 投影烘焙 / C 立绘对齐 / D 零 UV 底色 | 没有「一件资产先选哪条路线」的统一入口 |
| `_rigcheck/tex/`（tex_audit / tex_link / texnormalize / texprobe / texstamp / tex_render） | 库存审计、补链、命名收敛、读材质球、盖章、渲染 | 全是审计/修补，不管生成 |
| `glb/glb_texture_peek.py` / `glb/glb_uv_peek.py` | 贴图槽位/外链/POT/材质数与 UV 岛读数 | 只报读数，不给生成路线 |
| 手搓/外部 AI 上色（2026-12-19 小黑盒帖的工作流） | 把工程 + 参考图交给 AI，先分析再上色（程序化或贴图） | 没有可复用的任务书与验收闸 |

→ 所以补的是「**统筹**」：不是再写一个贴图生成器，而是把选路、任务书、机器验收收进一个文件夹。

## 二、新文件夹 `_rigcheck/texgen/`（贴图生成统筹族）

| 文件 | 做什么 | 不做什么 |
|---|---|---|
| `texgen_routes.py` | 路线表 A–F + 选路判据 + 门禁（判据单源） | 不读写盘 |
| `texgen_plan.py` | 读模型（OBJ 走 `uv_peek`，GLB 走 `glb_uv_peek`+`glb_texture_peek`，`.blend` 给路由）→ 选路 → 列门禁/产出/下一步命令 | 不开 Blender、不重写探针 |
| `texgen_brief.py` | 生成给外部 AI 桌面代理的《贴图生成任务书》：阶段 0 只分析并等确认 → 阶段 1 方案 → 阶段 2 上色 → 阶段 3 交付自检 | 不替 AI 决定颜色；不改工程 |
| `texgen_check.py` | 上色/生成后的机器验收闸：BaseColor/PBR 槽位/POT/尺寸/外链/材质数（GLB/OBJ），`--before` 比对拓扑/UV/材质槽数未变，末行 `RESULT` | 不判观感（观感交用户四视图按三维度勾选） |

### 路线表（不另起口径，沿用 G2 卡 + 新增 E）

| 路线 | 什么时候选 | 关键门禁 |
|---|---|---|
| `A_TRIPO_PBR` 生成端直出 | 有参考图、首版默认；不受 200 UV 岛限制 | 参考图 |
| `A_LOCAL_PAINT` 本地生成端直出 | 想本地/免额度：Hunyuan3D-Paint 2.1、ComfyUI UltraTex、StableGen（GPL-3.0）；显存与许可先确认 | 参考图（+ 可用 UV；UltraTex 需已有 UV） |
| `B_PROJECT_BAKE` 多视图投影+烘焙 | 有干净 UV 的整模、四视图对齐 | 参考图 + UV 岛 ≤200 + 重叠 ≤0.5 |
| `C_FIGURE_ALIGN` 立绘像素对齐 | 二次元平涂、脸与眼要清楚 | 参考图 + UV 岛 ≤200 |
| `D_ZERO_UV_BAKE` 零 UV 底色烘焙 | 零 UV 白模、只要大面积底色 | 参考图 |
| `E_AI_TEXTURE` AI 上色·烘成贴图 | 有可用 UV、要 AI 按参考图上色 | 参考图 + UV 岛 ≤200 |
| `E_AI_PROCEDURAL` AI 上色·程序化材质 | `.blend` 交付/渲染，或无 UV 先出效果；**GLB/VRM 前必须烘贴图** | 参考图 |
| `PATCH_EXISTING` 已有贴图审计修补 | 已有完整贴图或只补通道 | 已有贴图 |
| `NEEDS_INPUT` 补输入 | 缺参考图/无颜色依据 | 参考图 |

选路要点：`auto` 已有完整贴图 → `PATCH_EXISTING`；零 UV → `D_ZERO_UV_BAKE`（程序化交付才 `E_AI_PROCEDURAL`）；UV 岛 >200 或重叠 >0.5 → 投影/采样不成立 → `A_TRIPO_PBR`；显式 `--route ai` 才走 E；`--deliver procedural` 才给程序化（默认 `texture`，GLB/VRM 必须贴图）。

### AI 上色工作流（对应外部 AI 桌面代理）

1. 先规划：`python _rigcheck/texgen/texgen_plan.py <模型> --ref <参考图或目录> --route ai --json plan.json`
2. 出任务书：`python _rigcheck/texgen/texgen_brief.py <模型> --ref <参考图或目录> --route ai --out 贴图生成任务书.md`
3. 把工程文件 + 参考图 + 任务书交给外部 AI（Codex / ChatGPT / Claude / DeepSeek 桌面）：
   - **阶段 0 只分析不动手**：结构 / UV / 材质球 / 参考图 / 计划，回复并等用户确认；
   - 确认后才上色；可程序化或直接做贴图；
   - 默认 2K、只改颜色不改拓扑/UV/权重/骨架、输出另存不覆盖原件。
4. 落盘后验收：
   `python _rigcheck/texgen/texgen_check.py <上色后.glb> --expect basecolor --res 2048 --before <上色前模型> --json 读数.json`
   ＋ `run.py shots` 出四视图，参考图 vs 上色后并排给用户按三维度勾选（参考图对齐 / 几何-贴图一致 / 局部质量）。
5. 还原度口径：**6–9 成、默认按 7.5 成**；AI 上色不如手动准确，观感只由用户目检，**不写成机器读数**。

### 不变量（违反即回退）

- 贴图默认 **2K**（用户偏好），4K/8K 只走特写或贴图迁移；
- GLB/VRM 交付必须有贴图（程序化节点导出后不存在），贴图打包进工程、2 的幂；
- 已绑权重件 **UV 冻结**，不改拓扑/顶点/权重/骨架，不删面；
- 观感五项清单（接缝错位 / 颜色跑位 / 串色 / 糊 / 四视图一致性）只在 `g2-texture-first.md` 维护，本文件不复制；
- `.blend` 的 UV/材质球读数本规划器不开 Blender：先跑 `run.py texprobe` / `texlink`，或让 AI 在阶段 0 读。

## 三、联网借鉴（2026-12-19 调研，已落到 texgen）

| 参考项目 / skill | 可借鉴的点 | 已落到哪里 |
|---|---|---|
| **Blender Skills**（arjun988/blender-skills，94 个 SKILL.md + 175 参考文件，MIT）：`blender-director` 先规划再分派 `texture-workflow` / `materials` / `uv-workflow` / `lookdev`，交付前 QA | 角色设定为「贴图技术导演：先勘察→出方案→等确认→执行」；分阶段门与交付 QA 清单 | `texgen_brief.py` 头部角色、阶段 0/1/2/3 结构、三维度自评 |
| **Blender MCP 系**（mcp-for-blender / blendrelay-mcp / blender-mcp-server）：先存检查点、只改选中对象/材质、读场景摘要、多视角截图自检、45 recipes 含烘焙与 PBR | 工具与安全契约：改前存检查点、只改选中对象、每步多视角截图、同一时间只连一个客户端 | `texgen_brief.py` §1.1 工具与安全契约；E 路线 `needs/caveats` |
| **StableGen**（sakalond/StableGen，GPL-3.0，Blender + ComfyUI）：相机多视图投影、按可见性+法向夹角加权、0.4.0 DPPG 深度/部件护栏防前景串色、覆盖不到用 fallback 色、缓存视图重投影不重生成、Masked Edit 局部重绘 | 视角覆盖表；可见性/夹角加权；深度/部件边界护栏；缓存视角只重烘；遮罩局部重绘 | `texgen_brief.py` 阶段 1/2；B/E 路线 caveats |
| **ComfyUI UltraTex**（官方模板，FLUX.2 Klein 9B + LoRA，SIGGRAPH Asia 2026，6 向 world-normal 引导，2K 多视图，烘焙回 UV 输出 PBR GLB；权重合计约 13GB，非商用许可）＋ **Hunyuan3D-Paint 2.1**（mesh+参考图直出 PBR，纹理推理约 21GB 显存） | 新增本地生成端路线：显存/许可前置；默认 2K；先 6 标准视图再按需 +4 对角精修 | 新增 `A_LOCAL_PAINT` 路线、`VIEW_PLAN` |
| **Material Anything**（CVPR 2025 Highlight）：三头输出 albedo/roughness-metal/bump；置信度掩码统一切换「估计/生成」；多视角渐进生成以上一视角已知材质初始化；投影后 UV 空间精修填遮挡与接缝 | 参考图未覆盖的部位显式标「推断区（低置信）」；投影后要填遮挡/接缝，不能假设全覆盖 | `texgen_brief.py` 阶段 1/2 |
| **评测拆维**（MVPainter arXiv:2505.12635 三维：reference alignment / geometry-texture consistency / local texture quality；AniTex CLIP/FID/LPIPS；CGF 综述 FID/CLIP/TexTile 等） | 不拟合单一「还原度百分比」；用户四视图按三维度勾选；机器只做客观读数 | `QUALITY_RUBRIC`（`texgen_routes.py`）、`texgen_plan.py` 渲染、`texgen_brief.py` 阶段 3 |
| **Comfy Tatami**（Comfy Org 2026-12-16，Apache-2.0，图→BaseColor/Normal/Height/Roughness/AO 五图） | 候选补 PBR 通道工具（后续若要自动补通道可接） | 仅记录，未接（避免新增依赖） |

补充来源：Blender Skills 说明 <https://thegrowthengine.net/connect-claude-code-to-blender>、<https://agentmods.dev/skills/arjun988/blender-skills/blender-director>；StableGen 0.4.0 <https://comfyui-wiki.com/zh/news/2026-10-28-stablegen-0-4-0>、<https://aiwiki.ai/wiki/stablegen>；UltraTex <https://freakyjolly.com/comfyui-ultratex-texture-3d-model/>；Material Anything <https://xhuangcv.github.io/MaterialAnything/>；Tatami <https://gamemakers.jp/article/2026_12_17_154371/>；评测 <https://arxiv.org/pdf/2505.12635>、<https://onlinelibrary.wiley.com/doi/10.1111/cgf.70392>。

## 四、验证与边界

- `tests/test_texgen.py`：18 项单测覆盖选路（可用 UV / 零 UV / UV 岛 >200 / 缺参考 / 已有贴图 / AI 程序化 vs 贴图 / 本地生成端）、规划输出（含三维度/6 标准视图）、任务书四阶段与红线/工具契约/视角覆盖表、GLB/OBJ 验收 pass/fail/warn、`--before` 结构不变/改动拦截、CLI `RESULT` 末行。
- 未解决：AI 上色没有自动相似度判据（不拟合「还原度百分比」）；`.blend` 的结构读数依赖既有探针或外部 AI；`texgen_check` 只验机器可证部分，不能代替用户四视图目检；本地生成端路线只写了工具/显存/许可前置，尚未接自动调用。
- 边界：不替代 G2 贴图卡与 `tex/` 审计族；`tex/` 管「贴图库存/链路/修补」，`texgen/` 管「选路/上色任务书/上色后验收」。