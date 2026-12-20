> 摘要：给「贴图生成」立一个统筹文件夹 `_rigcheck/texgen/`：读模型 → 选路线 A–E → 列门禁/产出/验收；新增外部 AI 上色路线 E（先分析确认再上色，默认 7.5 成、2K）；并按 2026-12-19 联网调研吸收了本地生成端路线与多项工作流约束。
> 服役：证据
> 来源：`_rigcheck/texgen/texgen_plan.py`、`texgen/texgen_brief.py`、`texgen/texgen_check.py`、`texgen/texgen_routes.py` 与 `tests/test_texgen.py`。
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
| `texgen/texgen_routes.py` | 路线表 A–F + 选路判据 + 门禁（判据单源） | 不读写盘 |
| `texgen/texgen_plan.py` | 读模型（OBJ 走 `uv_peek`，GLB 走 `glb_uv_peek`+`glb_texture_peek`，`.blend` 给路由）→ 选路 → 列门禁/产出/下一步命令 | 不开 Blender、不重写探针 |
| `texgen/texgen_brief.py` | 生成给外部 AI 桌面代理的《贴图生成任务书》：阶段 0 只分析并等确认 → 阶段 1 方案 → 阶段 2 上色 → 阶段 3 交付自检 | 不替 AI 决定颜色；不改工程 |
| `texgen/texgen_check.py` | 上色/生成后的机器验收闸：BaseColor/PBR 槽位/POT/尺寸/外链/材质数（GLB/OBJ），`--before` 比对拓扑/UV/材质槽数未变，末行 `RESULT` | 不判观感（观感交用户四视图按三维度勾选） |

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
| **Blender Skills**（arjun988/blender-skills，94 个 SKILL.md + 175 参考文件，MIT）：`blender-director` 先规划再分派 `texture-workflow` / `materials` / `uv-workflow` / `lookdev`，交付前 QA | 角色设定为「贴图技术导演：先勘察→出方案→等确认→执行」；分阶段门与交付 QA 清单 | `texgen/texgen_brief.py` 头部角色、阶段 0/1/2/3 结构、三维度自评 |
| **Blender MCP 系**（mcp-for-blender / blendrelay-mcp / blender-mcp-server）：先存检查点、只改选中对象/材质、读场景摘要、多视角截图自检、45 recipes 含烘焙与 PBR | 工具与安全契约：改前存检查点、只改选中对象、每步多视角截图、同一时间只连一个客户端 | `texgen/texgen_brief.py` §1.1 工具与安全契约；E 路线 `needs/caveats` |
| **StableGen**（sakalond/StableGen，GPL-3.0，Blender + ComfyUI）：相机多视图投影、按可见性+法向夹角加权、0.4.0 DPPG 深度/部件护栏防前景串色、覆盖不到用 fallback 色、缓存视图重投影不重生成、Masked Edit 局部重绘 | 视角覆盖表；可见性/夹角加权；深度/部件边界护栏；缓存视角只重烘；遮罩局部重绘 | `texgen/texgen_brief.py` 阶段 1/2；B/E 路线 caveats |
| **ComfyUI UltraTex**（官方模板，FLUX.2 Klein 9B + LoRA，SIGGRAPH Asia 2026，6 向 world-normal 引导，2K 多视图，烘焙回 UV 输出 PBR GLB；权重合计约 13GB，非商用许可）＋ **Hunyuan3D-Paint 2.1**（mesh+参考图直出 PBR，纹理推理约 21GB 显存） | 新增本地生成端路线：显存/许可前置；默认 2K；先 6 标准视图再按需 +4 对角精修 | 新增 `A_LOCAL_PAINT` 路线、`VIEW_PLAN` |
| **Material Anything**（CVPR 2025 Highlight）：三头输出 albedo/roughness-metal/bump；置信度掩码统一切换「估计/生成」；多视角渐进生成以上一视角已知材质初始化；投影后 UV 空间精修填遮挡与接缝 | 参考图未覆盖的部位显式标「推断区（低置信）」；投影后要填遮挡/接缝，不能假设全覆盖 | `texgen/texgen_brief.py` 阶段 1/2 |
| **评测拆维**（MVPainter arXiv:2505.12635 三维：reference alignment / geometry-texture consistency / local texture quality；AniTex CLIP/FID/LPIPS；CGF 综述 FID/CLIP/TexTile 等） | 不拟合单一「还原度百分比」；用户四视图按三维度勾选；机器只做客观读数 | `QUALITY_RUBRIC`（`texgen/texgen_routes.py`）、`texgen/texgen_plan.py` 渲染、`texgen/texgen_brief.py` 阶段 3 |
| **Comfy Tatami**（Comfy Org 2026-12-16，Apache-2.0，图→BaseColor/Normal/Height/Roughness/AO 五图） | 候选补 PBR 通道工具（后续若要自动补通道可接） | 仅记录，未接（避免新增依赖） |

补充来源：Blender Skills 说明 <https://thegrowthengine.net/connect-claude-code-to-blender>、<https://agentmods.dev/skills/arjun988/blender-skills/blender-director>；StableGen 0.4.0 <https://comfyui-wiki.com/zh/news/2026-10-28-stablegen-0-4-0>、<https://aiwiki.ai/wiki/stablegen>；UltraTex <https://freakyjolly.com/comfyui-ultratex-texture-3d-model/>；Material Anything <https://xhuangcv.github.io/MaterialAnything/>；Tatami <https://gamemakers.jp/article/2026_12_17_154371/>；评测 <https://arxiv.org/pdf/2505.12635>、<https://onlinelibrary.wiley.com/doi/10.1111/cgf.70392>。

## 四、验证与边界

- `tests/test_texgen.py`：19 项单测覆盖选路（可用 UV / 零 UV / UV 岛 >200 / 缺参考 / 已有贴图 / AI 程序化 vs 贴图 / 本地生成端）、规划输出（含三维度/6 标准视图）、任务书四阶段与红线/工具契约/视角覆盖表、GLB/OBJ 验收 pass/fail/warn、`--before` 结构不变/改动拦截、CLI `RESULT` 末行。
- 未解决：AI 上色没有自动相似度判据（不拟合「还原度百分比」）；`.blend` 的结构读数依赖既有探针或外部 AI；`texgen_check` 只验机器可证部分，不能代替用户四视图目检；本地生成端路线只写了工具/显存/许可前置，尚未接自动调用。
- 边界：不替代 G2 贴图卡与 `tex/` 审计族；`tex/` 管「贴图库存/链路/修补」，`texgen/` 管「选路/上色任务书/上色后验收」。
## 五、全库试跑与 UV 影响实验（2026-12-19 云主机，证据）

云主机（无 GPU / 4 核 / 8GB）对 `rigcheck-assets`、`rigcheck-dist`、`rigcheck-binding` 下全部活跃模型（排除 `.work`/隐藏目录）跑 `texgen_plan --route auto` + `texgen_check --expect basecolor --res 2048`：**248 个（181 OBJ / 54 GLB / 13 BLEND），0 报错**。

| 指标 | 结果 |
|---|---|
| 路线分布 | `D_ZERO_UV_BAKE` 145 · `A_TRIPO_PBR` 74 · `PATCH_EXISTING` 16 · `E_AI_TEXTURE` 11（全是未实测 UV 的 `.blend`）· `NEEDS_INPUT` 2 |
| UV 现状 | 有 UV 90（OBJ 44 / GLB 46）· 零 UV 145（137 OBJ + 8 空 GLB）· `.blend` 未测 13 |
| UV 岛 | 焊后 UV 岛 p50=753、p90=6613、max=10010；≤200 仅 4 个（全是 1 UV 岛小补丁 GLB）；**67 个有贴图模型最少 236 UV 岛，无一件过 200 UV 岛闸门** |
| 精确 UV 重叠（44 OBJ + 36 GLB；10 个 GLB 超 `uv_overlap` 上限判 TOO_BIG） | 面积重叠 p50=0.02%（OBJ）/0.11%（GLB），max=3.08%（OBJ）/1.88%（GLB）；**>50% 为 0，>10% 为 0，>5% 为 0** |
| 贴图验收（67 个已有贴图） | pass 32 · conditional pass 28（4K/8K 与 2K 档位差）· fail 7（莲 103 材质绑链 6 件 + 1 件 split 缺 BaseColor） |

**发现并修复：`uv_peek.uv_overlap` 在高密网格上假阳性**——它是 64×64 栅格重心采样「命中 >1 次的格子比例」，2.8 万面网格几乎每格多次命中，丛雨-校服-v4 读 0.9995，而精确 SAT 面积重叠仅 **0.000495**；全库 44 个有 UV 的 OBJ 100% 读成 0.99~1.0、全部被重叠门禁误杀。已在 `texgen_plan.inspect_model` 的 OBJ 分支改用 `uv_injectivity.audit_faces` 精确面积重叠（旧采样值保留为 `uv_overlap_sampled`），新增 16×16 密集不重叠网格回归测试（采样 >0.5、精确 <0.01）。修后重叠闸门在现库 0 件真失败；但**路线不变**：UV 岛数闸门（≤200）才是卡死 B/C/E_AI_TEXTURE 的约束。

**UV 影响受控实验（丛雨-校服-v4，几何/源 4K basecolor 不变，只改 UV；2K 单底色重采样，`uv/uv_swap.py --res 2048` + `uv/uv_tex_check.py`）**：

| UV 方案 | UV 岛数 | 缝密度 | 2K 烘焙覆盖率 | 逐面 Δ p50 | p95 | >0.10 面 | >0.25 面 | >0.50 面 |
|---|---|---|---|---|---|---|---|---|
| 原 Tripo UV（恒等对照） | 573 | 24.13 | 93.6% | 0.0022 | 0.0170 | 0.52% | 0.15% | 0.02% |
| xatlas 重展 | 4673 | 109.97 | 58.2% | 0.0213 | 0.2626 | 17.52% | 5.55% | 1.66% |
| xatlas 重展 @4K 对照 | 4673 | 109.97 | 58.6% | 0.0160 | 0.2002 | 13.88% | 2.77% | 0.48% |
| Blender Smart UV（66°） | 6738 | 127.59 | 54.2% | 0.0298 | 0.5199 | 26.39% | 12.59% | 5.31% |

- 几何不变、源贴图不变，仅 UV 重排就让 p95 面误差放大 **12–30 倍**、>0.10 坏面从 0.5% 升到 17.5–26.4%；把重展结果提到 4K 也只能收回到 p95 0.20 / >0.10 13.9%，仍远差于原 UV 的 2K（0.017 / 0.52%）——UV 岛越碎、打包效率越低，分辨率补不回来。
- 渲染层面（同为 2K 单底色、768px 三视角）差异比逐面温和：前景 MAE 0.4–0.9%、p95 1.6–3.1%、Δ>0.1 像素仅 0.06–0.34%；逐面重灾区集中在发丝/鞋带/裙边等高频小 UV 岛，全身缩放后被平均，验收需加特写。
- 对 AI 上色的含义：**UV 影响分路线**——视角投影/程序化上色（E_AI_PROCEDURAL、StableGen 类投影烘焙）基本不吃 UV 岛数，UV 只决定烘焙/接缝质量；**UV 空间生成/采样（E_AI_TEXTURE、B/C、UltraTex 类）被 200 UV 岛闸门卡死，且盲目重展（xatlas/Smart）会把保真拉低一个量级**。现状库没有一件有贴图模型能过 200 UV 岛闸门，需在「放宽/重定 UV 岛数闸门口径」与「改用投影/程序化路线」之间做产品决策。

## 六、UV 展后调优补查（2026-12-19 云主机，证据）

前面只用了 `uv_regen/uv_peek/uv_swap/uv_tex_check/uv_injectivity/uv_overlap`，漏了 `_rigcheck/uv/` 其余 40+ 脚本中的展后调优族。补查结论：

| 类别 | 代表工具 | 实测/定位 |
|---|---|---|
| 减 UV 岛/合并 chart | `uv_chart_merge`、`uv_merge_engine`、`uv_island_coarsen`、`uv_island_retry` | v4 原始 40,569 顶点、36.5% 同坐标重复，未焊时 1,947 charts 且 0 候选对；0.1mm 焊后 573 charts/558 对共享边，`merge_atlas_charts` 默认门 2,249 次尝试接受 10 次（573→563，163s），拒绝主因 local_audit 2,472 / scale_gate 1,156 / quality_dist 388；雪菜发壳历史 16 轮 1,012→788 仍 `FAIL_GEOM`。**减 UV 岛工具救不到 200** |
| UV 岛数结构 | `uv_island_size`、`uv_chart_shape` | v4 573 UV 岛中 152 个 1–2 面小型 UV 岛（26.5% 数量 / 0.27% 面积）；xatlas 1,358 UV 岛中 267 小型 UV 岛；Smart 2,716 UV 岛中 1,310 小型 UV 岛（48.2% / 1.16% 面积）→ 闸门建议补「小型 UV 岛占比/大 UV 岛面积份额」口径 |
| 合法化/回正 | `uv_legalize`、`uv_injectivity`、`uv_semantic_check` | **新发现：xatlas 重展镜像 649/1,358 chart（翻面 23,255 面）；只 `canonicalize_whole_negative_charts` 翻面→0 但产生 1,849 对跨 UV 岛重叠（bad_charts 12/whole_pairs 1,890）；再 `relocate_cross_uv_overlaps`（1024/1，10 轮，56 次修复，19.7s）后翻面 0、跨 UV 岛重叠 0、whole_pairs 回到 41、UV 岛数/缝/畸变不变，剩 12 坏 chart/41 同 chart 重叠/1 针状面**。零 UV 自动重展应走 canonicalize+relocate（或 `legalize_atlas_pipeline`）；Smart 0 翻面但 84 坏 chart/5,063 对重叠 |
| 重排/密度 | `uv_global_pack`、`uv_pack_groups`、`uv_weld_pack`、`uv_area_budget`、`uv_texel_metrics`、`uv_verdict` | 零缩放刚体重排（平移/90°旋转）只换摆放不增 UV 面积、不降 UV 岛数：xatlas 1,358 UV 岛重排 27s，覆盖率 31.98%→31.93%（无收益），翻面/重叠读数不变；`uv_area_budget`：v4 4K 中位 17.53 px/cm vs xatlas 12.61（0.72×，各壳仍均匀）；`uv_verdict`：v4 573 UV 岛/p95 1.599/p99 3.072/翻面 38（semantic_check 焊后 86 坏 chart/512 对微小重叠，精确面积约 0.05%） |
| 语义缝/方向 | `uv_semantic_*`、`uv_strand_cut`、`uv_auto_plan`、`uv_disk_param` | 纵切发片、方向场 LSCM、缝压折边/可见性；优化缝位置与可见性，不把 UV 岛数压到 200 |

**继续：完整 `legalize_atlas_pipeline` 实测（顺序敏感）**：直接喂原始 xatlas 输出 → 23,255 个镜像单面被逐个单面修复，1,358→24,272 charts（焊后 17,354 UV 岛，1–2 面小型 UV 岛 16,659=96% 数量/41.5% 面积，seam/sqrtA 209.57），不能直接用；**先 canonicalize + relocate 再走流水线**（12s）→ `uv_semantic_check` **PASS**（bad/whole/flip/dormant/needle/越界全 0），焊后 UV 岛 1,951（小型 UV 岛 754=38.6% 数量/0.40% 面积），UV 面积占比 30.55%→**57.34%**（1024 栅格 0.5735、overlap 0），4K 中位密度 12.61→**16.70 px/cm**（v4 17.53 的 0.95×），p95 1.245/p99 2.271、seam/sqrtA 74.53、visible 7.91；`uv_verdict` 仅剩 1,951>200 的 `FAIL_GEOM`。这修正了「零 UV 自动重展覆盖率/密度损失不可救」：**按正确顺序可追回覆盖率与密度且语义合法，但 UV 岛数闸门仍过不了**。

**结论修正**：①「200 UV 岛闸门卡死全库」补充为「现有调优工具也到不了 200，且 UV 岛数被小型 UV 岛撑高」；②零 UV 纯脚本上色结论不变（`tex_transfer` 仅粗迁移，7.5 成不成立），xatlas 流程应固定走 **canonicalize + relocate + legalize_atlas_pipeline**（顺序不能反；只 canonicalize 会造 1,849 对跨 UV 岛重叠；裸 xatlas 直喂流水线会 24k 碎 UV 岛）；③调优工具定位是合法化/回正/重排保覆盖/密度预算/缝位置，不替代「保留原 UV」或「改投影路线」决策；原 v4 UV 也在 semantic_check 下非零缺陷（86 坏 chart/512 对微小同 chart 重叠）。证据：`uv_tuning/report.md`（会话目录，含 JSON/OBJ 产物）。

## 七、联网原理对照（2026-12-19）

检索 xatlas/参数化/UV 合并/纹素密度/小型 UV 岛处理资料，对前面实验做交叉判断：

- **xatlas UV 岛多是算法本性**：PartUV（SIGGRAPH Asia 2025）在 Trellis AI 网格上 xatlas 平均 1,541.6 / 中位 895 charts（Blender 平均 3,352.9 / 中位 1,957，PartUV 538.8 / 221.5）；Common Shapes xatlas 中位 301；Objaverse Tiny 中位 491.5。本库 v4 原 Tripo 573、xatlas 1,358（焊后）、Smart 2,716 属 xatlas 正常区间；200 UV 岛闸门低于 xatlas 常规输出，更接近语义/人工级（MeshQuery 50 形状：人工参考 19.5、PartUV 56.8、Blender Smart 162.6）。靠展后合并压 7× 不现实，需部件级重分片或改闸门口径。
- **合并原理**：Texture Defragmentation / Unity Island Merging 都是「小片刚体对齐→缝合边界→重展→畸变/重叠门回滚」，与 `uv_merge_engine` 一致，激进合并会提高畸变（Unity 文档明确警告）。Houdini `Labs Merge Small Islands` 专门做「小型 UV 岛迭代并回最近大邻岛」；本库小型 UV 岛占数量 20%–48%、面积 0.3%–1.2%，下一步减 UV 岛应优先小型 UV 岛吸收而非全局两两合并。
- **纹素密度公式**：`density = resolution × sqrt(UV_area / 3D_area)`；覆盖率 30.55%→57.34% 理论密度 ×1.37，实测 12.61→16.70（×1.32）吻合。xatlas `PackOptions` 有 `texels_per_unit/resolution/padding`，`uv_regen` 末尾额外跑 Blender `pack_islands(margin=0.002)` 后覆盖率仅 32%，而 `xatlas_pack_existing` 用 xatlas 原生 packer 重定密度并重排→57.34%，解释了「零缩放重排无效 vs xatlas 重排能涨回 95% 密度」。
- **重复顶点/口径**：Unity 文档指出硬边/导入复制顶点会产生假 UV 岛、且不共享顶点的边无法 stitch；v4 有 36.5% 重复顶点（40,569→25,748），未焊数出 1,947 charts 且合并引擎 0 候选对。UV 岛数闸门/统计必须先 0.1mm 焊（`uv_peek`/`uv_island_size`/`uv_verdict` 已焊，`uv_semantic_check`/`uv_chart_shape` 未焊，需注意口径）。
- **判断**：200 UV 岛不是行业通用合格线，建议分路线设闸门——投影/程序化上色不吃 UV 岛数，主看重叠/翻面/覆盖率/密度/可见缝；UV 空间生成/按 UV 岛操作需低 UV 岛数，但应分档（≤200 语义/人工级、≤1,000 xatlas 自动级）并补小型 UV 岛面积占比/大 UV 岛面积份额；必须过 200 则需 PartUV 类部件级分片或人工重切。

## 八、PMX 人工基线、入口契约修复与原 UV 修复实验（2026-12-19 续）

**PMX 人工参考**（`_cleanup_archive_2026-12-17/main-work/pmx_ref_2026-12-11/`，纯 Python 解析，完整报告 `uv_tuning/pmx_reference.md`）：

- 7 份 PMX 的 UV 岛 201–578（中位 526）：芭芭拉 30 材质/15 贴图 → **207 UV 岛**（面/UV 岛中位 56，1–2 面小型 UV 岛仅 4 个）；丛雨 RiceTan 25 材质/24 贴图 → **201 UV 岛**（33 个小型 UV 岛主要来自 Expression 表情卡 39 UV 岛/81 面）；丛雨 月鸢 5 材质/4 张 2K 贴图 → **247 UV 岛**（clothes 151 UV 岛、平均 132 面/UV 岛）；空/凌波/大肥鱼 526–578 UV 岛。人工低 UV 岛数靠**多材质/按部件独立贴图**，不是单图集。
- 默认 2K 分件贴图的衣服/发/体原图密度 13–31 px/cm（月鸢 clothes 13.6 / hair 16.7 / face 58.8；芭芭拉 body 4K 27.6、发 2K ~31、上衣 17.9；RiceTan 体 16.1 / 后发 18.0、裙 4K 39.6），高于当前单图集 4K 17.53 / 2K 8.77。
- 人工 UV 有意镜像/堆叠：月鸢 clothes UV 面积和 1.139、覆盖 0.79、重叠 0.34、max stack 8；hair 重叠 0.13；芭芭拉头发重叠 0.19。**零重叠不是通用闸门**：投影/烘焙记录 stack policy 即可，UV 空间生成才要求独占纹素；`audit_legal`/`semantic_check` 需区分「有意整 UV 岛镜像堆叠」与「事故性跨 UV 岛重叠」。
- 200 UV 岛只能作语义级/分体量目标：高模 PMX 526–534 UV 岛；单图集全角色 200 UV 岛比多材质人工架构更难。P1 小型 UV 岛吸收应跳过表情/眼高光/透明片等设计内碎片，优先主表面小型 UV 岛→共享拓扑边大邻接 UV 岛；P2 应把「部件/材质级 atlas group + 2K per-part」作为主线候选。

**P0 入口契约修复**（commit `23939b32`）：`legalize_atlas_pipeline` 在 repair 前自动跑 `canonicalize_whole_negative_charts`，日志新增 `pre_canonicalize.mirrored_charts`；`tests/test_uv_legalize.py` 新增 3 项回归（整 UV 岛镜像不逐面拆、局部混合翻面仍修复、回正引入跨 UV 岛重叠由 pack/relocate 清除且重复执行不膨胀），40 项 + `test_uv_merge_engine` 全过。真实裸 xatlas（1,358 charts / 649 整 UV 岛镜像 / 23,255 翻面）单次调用 12.2s：`pre_canonicalize=649`、`repair.bad_in=12`、`fixed_single_faces=0`（旧入口 23,255）、最终 charts **1,953** / 焊后 UV 岛 **1,947**、小型 UV 岛 752（38.6% / 0.40% 面积）、`uv_semantic_check PASS`、覆盖 57.34%、4K 密度 16.70 px/cm——不再依赖调用方先 canon+reloc。

**原 UV 完整修复实验**：对 `v4_welded_tri.obj`（50,269 tris，573 charts）直接跑完整流水线，严格审计仅因 0.05% 微小重叠判 86 坏 chart，却触发 520 子 chart 拆分：最终 charts **2,048** / 焊后 UV 岛 1,699、1–2 面小型 UV 岛 **1,037（61.0% / 0.53% 面积）**、覆盖 0.7425→**0.6479**、4K 密度 17.53→**16.91 px/cm**，`audit_legal=True` 但 `semantic_check WARN`（1 对休眠重叠 0.125×tol）。结论：高覆盖原 UV 不能零容忍整图重跑；P0 剩余应先做容差分级 + 局部修坏面并保留原打包，再评估是否重排。证据：`uv_tuning/report.md` 第 10 节、`uv_tuning/pmx_reference.md`、`uv_tuning/v4_welded_legalized.obj/json` 等。

## 九、Atlas Group / 等纹素预算 / 三层 UV 契约 / 最小干预修复（2026-12-19 续 2）

- **统一焊接拓扑视图** `uv/uv_weld_view.py`：焊接三维坐标（0.1mm）+ 共享网格边 + 两端 UV 连续，与 `uv_peek` rev5 同口径；返回 `Vw/Fw/FT_orig/groups/n_charts/dup_vert_pct`，审计只用原始精度 `VT` 与 `FT_orig`（仅虚拟焊三维顶点，不合并 UV 角点）。v4 原始 OBJ：40,569→25,748 顶点（重复 36.5%），**573 charts**，与 `uv_peek` 一致。
- **三层 UV 契约** `uv/uv_policy.py`：`measure_uv_facts → classify_uv_relations → evaluate_uv_policy`，三套策略 `bake_projection`（允许已验证镜像/重复堆叠，未知重叠容差 4px/对、64px 总，自交 16px）、`uv_space_generation`（要求独占纹素、堆叠 FAIL，预算 0.25/8/4px）、`existing_uv_repair`（允许堆叠，未知 16/256px，自交 64px）。关系分类按三维点集 Chamfer+bbox（tol_frac 0.02）识别平移重复/轴向镜像并检查材质兼容；只支持平移/镜像，旋转与多层同 UV 复用暂归 unknown。8 项单测全过（clean PASS、未知重叠 FAIL conflict、镜像堆叠 bake PASS / generation FAIL、重复件识别、分辨率缩放容差、局部翻面/零面积、整 UV 岛负向+越界、焊接视图统一）。PMX 月鸢 OBJ 初测：247 charts、934 flips、90 neg charts、70 mirror_stack、2 duplicate、801 unknown（需校准 PMX 导出绕序与旋转堆叠）。
- **原 UV 最小干预修复** `uv/uv_minimal_repair.py`：整 UV 岛负向由 `canonicalize_whole_negative_charts` 处理，局部翻面/零面积坏面脱离为独立 chart 回正（支持三角/多边形；凹多边形循环旋转扇区起点并同步旋转 F/FT，保持 V→UV 对应），不整图重排、不拆合法 chart、重叠保留为风险区域。v4 原 UV（`existing_uv_repair` + self 预算 2000px）：charts **573→589**（完整合法化是 2,048）、flips 13→**0**、zero 6→**0**、neg charts 18→**0**、栅格覆盖 **0.7425→0.7424**、4K 密度 **17.53 不变**；残余 self overlap 1115px（WARN within 2000）+ 1 对未知跨 UV 岛 24.66px（FAIL 风险）。5 项单测全过。
- **Atlas Group 规划与等纹素预算** `texgen/texgen_atlas.py`：`simulate_budget` 验证 3×2K+4×1K = 16,777,216 texels、base 64.0 MiB、mipmap 85.33 MiB；`plan_atlas_groups` 用精确 DP 在固定总纹素预算下按 `area3×priority×log2(res/min_res)` 分配分辨率（512/1024/2048/4096）。5 部件示例（脸5/发20/衣40/体30/配饰10）→ 1024/2048/2048/2048/1024，用 87.5% 预算；`infer_kind` 支持中英文并让 accessories 优先（避免“神之眼”误判 face_features）。5 项单测全过。
- 本轮 `infrastructure/ci/testrun.py`：`tests/test_uv_policy.py` + `tests/test_uv_minimal_repair.py` + `tests/test_texgen_atlas.py` + `tests/test_uv_legalize.py` + `tests/test_uv_merge_engine.py` PASS=5。未完成：Atlas Group 接入 `texgen/texgen_plan.py` / 实际按部件网格分组与多图集回烘 A/B、P1 小型 UV 岛吸收、P2 部件级方向场分片、PMX 绕序校准、`uv_policy` 新键登记入 `uv_terms`。证据：`uv_tuning/report.md` 第 11 节、`v4_minrepair.obj/json`、`area_budget_v4_minrepair.json`。

## 十、最小干预第二阶段 / Atlas Group 真实闭环 / 等价组 / 绕序 / 小型 UV 岛吸收（2026-12-19 续 3）

- **最小干预第二阶段** `uv/uv_minimal_repair.py`：新增 `fix_cross_overlaps=True`（默认）+ `max_nudge_px=16`。只挑 `unknown_overlap + resolve_conflict` 的 chart 对，先无损像素平移（bbox 限制 [0,1]、SAT 避碰全图），再局部微缩；v4 原 UV 唯一超容差对 19↔118 由 chart 118 左移 3px 解决，`overlap_fixes=1, unresolved=0`；charts 仍 589、flips/zero/neg=0；残余 self 1115.44px（WARN within 2000）、cross 7.48px（容差内），最终 verdict **WARN**（严格 64px 预算仍 FAIL）。单测 6 项全过。
- **Atlas Group 真实生产闭环** 新增 `texgen/texgen_atlas_pipeline.py`（纯 Python）：OBJ → UV 路线（min_repair/preserve/xatlas）→ 部件分组（多材质按材质+infer_kind；单材质回退 0.1mm 3D 连通壳，小壳按高度 small_lower/small_upper）→ 等纹素 DP → xatlas_pack_existing 组内重排独立图集 → 单图集 basecolor 烘各组贴图 → 导出 multi_atlas.obj/mtl + textures → 回烘单图集对比。v4 真实结果：
  - 2K 等预算（1024×3+512×2=3.67M texels, 87.5%）：base 14.0 MiB / mip 18.67 MiB；回烘单 2048 图 MAE 0.944 / RMSE 4.019 / p99 11.282（255），56.8s。
  - 4K 等预算（2048×3+1024×2=14.68M texels, 87.5%）：base 56.0 MiB / mip **74.67 MiB**（低于单 4K 的 85.33 MiB）；回烘单 2048 图 **MAE 0.329 / RMSE 2.282 / p99 3.170**，81.3s；各组 xatlas 利用 .703/.712/.713/.876/.865、覆盖 .674/.660/.696/.664/.597。
  - 验证了“生产多图集、部署回烘单图集”在真实模型可跑通且采样误差低；限制：v4 单材质，分组为几何壳启发式而非真实语义部件，材质槽/估算 draw call 1→5，未测渲染质量/法线切线/mipmap 污染。单测 3 项全过。
- **三拓扑视图** `uv/uv_weld_view.py:topology_views`：原始索引拓扑 / 几何焊接拓扑 / 语义约束拓扑（材质边界+可选法线角屏障）同时输出 charts 计数；统计可焊接口径，但修改几何必须走语义视图。2 项单测全过。
- **对应关系升级** `uv/uv_policy.py`：`_geometry_relation` 增 PCA 帧+轴置换/符号枚举旋转/反射+尺度相似；新增 `build_equivalence_groups` 输出 instances/max_stack_depth/shared_uv_area/relation_counts。月鸢 PMX 初测 72 mirror+4 duplicate+797 unknown，等价组 71、最大深度 4（charts [25,26,30,31]）。单测 9 项全过。
- **PMX 绕序校准** 新增 `uv/uv_winding.py`：Newell 几何法线、与存储法线一致性、逐面同步反转 F/FT。月鸢 PMX 数组 230 面反向，局部翻面 2019→1393、whole_negative 83→84、overlap_pairs 不变；与导出 OBJ 读数 934/90/247 来源差异未解释，剩余负面积可能含有意镜像子区域。1 项单测通过。
- **小型 UV 岛吸收原型** 新增 `uv/uv_micro_absorb.py`：保护表情/眼高光/透明/特殊材质，在焊接邻接上对 ≤max_faces 的小 chart 调 `uv_merge_engine.evaluate_pair`。合成单测 1 项通过；真实 v1 合法化 1953 charts（max_faces=2, max_merges=30）仅吸收 **4** 个（1953→1949），拒绝 no_shared_edges 1316 / all_failed 3 / scale_gate 2 / local_audit 3 / quality_dist 1，说明严格门+现 stitch_pair 成功率低，应先查 stitch_pair 失败原因与源头分片，而非放宽合法性门。
- **状态**：本轮新模块/补丁本地提交（工具仓与文档仓均未 push）；`uv_tuning/report.md` 第 12 节记录数值与复现命令；未解决：v4 残余自交 1115px、PMX 绕序/坐标系口径、797 unknown、语义部件分组、回烘法线/渲染/显存实测、小型 UV 岛吸收、`uv_terms` 新键登记。

## 十一、契约收敛 / 失败归因 / 真实 PBR A/B（2026-12-19 续 4）

- **stitch_pair 失败归因 + 小型 UV 岛吸收修正**：`uv_chart_merge.stitch_pair_diag` 把候选生成退出路径拆成 8 类源码真实原因并带边/分量计数；`uv_merge_engine.evaluate_pair` 失败返回 `stitch_failed/stage=candidate_generation` 或 `all_failed/stage=gate + attempts[]`。修掉 `uv_micro_absorb` 合并后旧索引缓存 bug（按面集合 key 重建邻接）后，v1 完整合法化模型 1953→**1312 charts、吸收 641**；初始小型 UV 岛漏斗 752（几何邻接 752 / 更大邻接 UV 岛 720 / 语义允许 720 / semantic_blocked 32），过程 850 对、stitch 失败 0、gate 拒绝 209（scale_gate 158、local_audit 178、quality_dist 45、uvarea 11、canvas_bounds 4、cross_overlap 22）、吸收 641；`uv_policy` PASS。上一轮“只吸收 4 个”结论作废。
- **`uv_terms` 契约**：指标 53→86 条，新增重叠 px/位移/缝合/漏斗字段与单位；新增 `DIAGNOSTIC_KEYS`（8 组）锁定新结构化输出形状；修掉 `max_move_px` 顶层预算 vs chart 实际位移同名异义（改为 `max_move_px_budget` / `max_displacement_px`）；`auto:uv-terms` 表重生成；`tests/test_uv_metric_terms.py` 全过。
- **PMX 往返校准**：`uv_winding.roundtrip_compare_meshes` + `pmx_roundtrip_audit.py`；月鸢 PMX vs OBJ 22449/31682/5 材质逐面一致，V/UV 最大差 5e-7、有向 UV 面积差 3.86e-8、材质段一致、法线一致 31629/相反 53。`uv_policy` 整 UV 岛负向加 `1e-9*abs_area` 容差后 direct float32/round6/OBJ 三份均 247 charts / flips 2019 / neg 83；overlap_pairs 158733 vs 158420（313 对为 1e-12 阈值附近 6 位舍入噪声）。
- **v4 局部自交松弛**：`relax_self_overlaps` ring 0/1/2/3 结果 204.73/204.56/204.56/1113.46 px（R3 边界全锁导致 35/37 chart 回滚）；R1 16px/32 sweeps + 严格 64px 预算 → 0.156 px，再跑一遍 → **0.042 px（4K 折算 0.17 px）**，charts 589 不变，99.99% 消除；verdict WARN（非零自交记风险，无 FAIL），产物 `v4_relax_pass2.obj/json`。
- **Atlas Group 接入 `texgen_plan`**：`build_atlas_plan` 真实读取 OBJ 分组面映射并调等纹素 DP；plan JSON/渲染/next_commands 均带 Atlas 组；v4 `--res 2048` 5 组 1024×3+512×2 图集利用率 0.875；CLI `--no-atlas/--atlas-budget-res/--atlas-max-groups`；单测覆盖双材质分组与面数。
- **等预算 PBR A/B**：`uv_swap_core.bake_tangent_normal_by_faces`（切线基底世界空间变换，测试含 90° 旋转）+ `run_pbr_ab.py` 四通道矩阵（695s）。公平对照 F（单4K→2K）vs G（多4K→2K）：F 全胜——basecolor MAE 0.038 vs 0.279、normal 平均角 0.405° vs 0.459°（p95 1.26 vs 2.103）、roughness 0.019 vs 0.149、metallic 0.015 vs 0.155。多图集 4K 单通道 mip 74.67 MiB vs 单 4K 85.33 MiB（−12.5%），4 通道约 298.67 vs 341.33 MiB，draw call 1→5。结论：当前 Atlas Group 省资源但不赢画质。v4 源图无 alpha，透明边缘未实测；法线存在少量 90–126° 离群像素待定位。
- **骨骼语义探针 & 源码审计**：月鸢 PMX 534 骨→face_head 6270 / arm_hand 3868 / hair 4787 / skirt 2955 / torso 1996 / leg_foot 1620 / other 953，clothes 横跨 7 类；仅探针未接入生产（v4 OBJ 无骨骼）。uv+texgen 63 文件 19,460 行，重复重点 `load_obj`×4、`measure`×3、`read_obj`×2、`boundary_loops`×2；单源锁定覆盖率/重叠检测/Atlas 预算/法线重烘。
- **测试与状态**：`infrastructure/ci/testrun.py` 12 文件 PASS，`tests/test_uv_swap.py` 11/11；工具仓与文档仓改动待本地提交（未 push）。未解决：Atlas 预算目标函数未升级为可见质量收益、透明 alpha 未测、法线离群像素、骨骼先验未接入、PMX 阈值舍入敏感、R3 不可用。

### 生产默认与实验功能标注（阶段基线）

- **生产默认路线**：单图集纹理生产。原 UV 输入默认走最小干预修复 + 局部自交松弛（`uv/uv_minimal_repair.py`，结果仍记 WARN 时需人工复核）；零 UV 输入走 xatlas 合法化 + 小型 UV 岛吸收（`uv/uv_legalize.py` → `uv/uv_micro_absorb.py`）。
- **实验/候选功能（不得自动当默认）**：Atlas Group 多图集生产与回烘（`texgen/texgen_atlas_pipeline.py`、`texgen/texgen_plan.py --atlas-budget-res` 仅产出计划；等预算 4K 实测画质落后单 4K 回烘对照）、nontrivial 方向场重建/部件级分片、骨骼语义先验（仅 PMX 探针，未接入生产分组）、L2/L3 区域级重参数化（尚未实现）。
- **画质默认结论**：单 4K → 回烘 2K（F）在 basecolor/normal/roughness/metallic 全通道优于多图集 4K → 回烘 2K（G）；Atlas Group 当前只作为可选部署/显存实验路线，不在 `texgen_plan` 中默认启用。

## 十二、下一阶段 P0：基线冻结、微型 UV 岛全量审计、UV 保真、法线溯源与四层质量账本（2026-12-20）

- **基线冻结**：会话 `uv_tuning/baseline_manifest.json` 记录 tools `00496edd` / docs `cdf1105a` 与 15 个关键输入/产物 SHA256；本地 tag `baseline/2026-12-19-texgen-master`。
- **微型 UV 岛吸收全量审计**（`micro_full_audit.py/json`）：统一焊接口径 1947→1307 charts（−640，−32.87%；吸收日志 1953→1312、吸收 641）；微型 UV 岛 752→96；覆盖率 0.5734→0.5733；面积加权密度 1.2146→1.2144 px/mm；但片内畸变 p99 2.271→2.758、最大 3114.99（3 个 3D 面积 ~7e-10 极小面）；semantic_audit PASS、needle>100 0→5（>1000=0）、dormant=0。结论：无基础合法性回退，但需把畸变尾部与极小面带入渲染对照。
- **原 UV 修复纹理保真**（`uv_fidelity_audit.py/json`）：v4 原 OBJ vs `v4_relax_pass2` 28,433 面全匹配；仅 861 个角点位移 >0.01px（最大 17.8125px@2K）；受影响 469 面、1.701% 3D 面积；受影响面 4K basecolor 重采样 MAE 1.53/255、p99 23.24、max 127.23；其余 98.3% 面积零位移。
- **TBN 合成测试与法线溯源**：`tests/test_uv_swap.py` 增至 15/15（平面旋转/镜像、极小/退化 UV、硬边隔离、跨 UV 岛边界无污染）；`bake_tangent_normal_by_faces(return_diag=True)` 新增 face/bary/src_xy/TBN/handedness/uv_area 诊断。F 路线 >30° 167 像素全在 core 且全部距边界≤1px（133 近边、21 零法线，max 90°）；G 路线 >30° 1865 像素（core 1852、边界≤1px 1828、近边 1633、负手性 77、UV 面积<1px² 165；max 126.24° 在 part00_body 0.49px² 小面边界）。离群主因是边界/极小面采样与中性零法线，不是均匀的 TBN 数学错误。
- **统一四层质量报告与变更成本**（`quality_report.py` + `quality_report.json/md`）：7 条路线输出 L0/L1/L2/L3 + change_cost；4 项操作收益账本；显式标注未测量项（透明 alpha、引擎实测、Atlas H1–H5 消融、骨骼语义生产接入等）；未测量不按通过处理。
- **阶段状态**：P0 五项完成；P1（重复实现收敛 / 真实 alpha 与引擎实测 / `texgen_plan` 自动选路最小闭环）与 P2（质量驱动 Atlas 预算、区域重参数化、语义分组、目录归位）仍待做。

## 十三、收敛试验 P1-S2/S3：OBJ UV 解析与纹理采样单源化（2026-12-20，工具仓 `91f75bfa`）

- **解析收敛**：`core.mesh_io.load_obj_uv_tri` 成为唯一 UV 三角化解析入口（扇三角化、负索引按读取行计数归一、缺 vt 记 None）；`uv_regen.read_obj` / `uv_swap_core.read_obj` / `uv_seam_metrics.load_obj` / `uv_chart_shape.load_obj` 变为薄兼容包装。`uv_from_2kpbr.load_obj` 按 Blender 多边形匹配需保留角序，改走 `core.mesh_io.load_obj_vt` 不三角化。
- **修复静默漏面**：v4 原 OBJ 上 `uv_swap_core.read_obj` / `uv_chart_shape.load_obj` 旧版仅收 6,597 个三角面（丢四边形），收敛后为 50,269 面，与 `uv_seam_metrics` / `uv_regen` 一致；V/VT 哈希不变。`uv_chart_shape.measure` 改为 0.1mm 焊接顶点视图 + `uv_peek` 唯一 UV 岛口径，v4 全量焊后 568 charts（573 减 5 个零面积跳过；未焊原始 2,550），旧 `chart_shape_v4.json` 1,998 charts 属 6,597 面子集读数需重算。
- **采样收敛**：`uv_swap_core._rasterize_uv_tri` / `_bilinear_uv` / `_barycentric_sample` 单源，`bake_by_faces`、`bake_tangent_normal_by_faces` 与 `seam_step` 共用；合成场景 9 组输出哈希收敛前后逐字节一致。
- **差分与测试**：`uv_seam_metrics` 四数组与 measure 读数零漂移；`uv_regen` 读数零漂移；新增 `tests/test_uv_parser_convergence.py` 6 项；`testrun` 20 文件 PASS=20，`uv_terms --check` 86/16/0。源码规模 19,460 → 19,416 行（−44）。
- **残留**：`load_obj ×4` / `read_obj ×2` 现为薄包装（非重复算法）；`measure ×3` 属不同测量面不强行合并；`uv_from_2kpbr` 未跑 Blender 端到端；`uv_tex_check.sample` 图像行原点约定未统一；`uv_swap_blend` 的 Blender 多边形匹配需单独验证。

## 十四、P1 续：`texgen_plan` 自动路线最小闭环与 Alpha/mipmap 边界（2026-12-20）

- **自动路线闭环**：`texgen/texgen_plan.py` 新增 `decide_auto_route()`，经 `--auto-route/--auto-out` 接入（无独立 CLI）。OBJ 输入无 FAIL→`retain`（不写文件）；有 FAIL→`minimal_repair`，仅剩 `self_overlap` 硬缺陷时再尝试 `minimal_repair+relax`。候选须满足硬约束（0 FAIL）+ 零面积/翻面/越界不退化 + UV 岛数涨幅≤10%；拒绝回滚（不覆盖已有输出/原输入），接受后临时文件原子写出，后续命令指向候选。输出 `texgen_auto_route/1` 含 quality_before/after、delta、change_cost（VT 位移/受影响面/VT 增量/UV 岛数）、attempts、budget、unmeasured。
- **v4 真实模型**：输入 FAIL 3 缺陷（zero_area 6、flip 13、self_overlap 1542.15px@2K）→ `minimal_repair` 仍剩 self_overlap 1115.44px 被拒 → `minimal_repair+relax` 接受：WARN、0 FAIL、self_overlap 0.1558px、charts 573→589（+2.79%）、VT 位移>0.01px 361 个（max 12px）、受影响面 490（1.723%）、geometry unchanged；4K basecolor 受影响面重采样 MAE 1.5159/255、p99 23.0153、受影响 3D 面积 1.701%。与 P0 `v4_relax_pass2`（0.042px、max 17.81px）为不同松弛结果，均 WARN/0 FAIL。证据：`uv_tuning/p1_auto_route_report.md`、`auto_route_v4_plan.json`、`auto_route_v4_ledger.json/md`、`v4_auto_route.obj`。
- **Alpha / mipmap / 引擎边界**：资产库 1,607 图 / 484 非不透明 RGBA，但生产贴图语义级 alpha 0 张；31 GLB/GLTF 非 OPAQUE 材质 0 个 → 真实透明 Alpha 不可测，不伪造。v4 2K `mip_bleed_stats` 焊接 573 charts：原 UV r=8/16 79,963/585,697 对，自动候选 79,935/585,066 对，基本持平；r=1/2 由 0 新增 180/226 对微小邻域接触（chart 邻接代理，非像素颜色采样）。VM 无 GPU/引擎，真实 draw call/显存/帧时间仍未测（`alpha_mip_experiment.json`）。
- **测试/状态**：`tests/test_texgen.py` 新增 6 项 → 26/26；`testrun` 20 文件 PASS=20；`uv_terms --check` 86/16/0。P1 剩余：真实 alpha/引擎实验仍受样本与硬件限制；P2（质量驱动 Atlas 预算/区域重参数化/语义分组/目录归位）未开始。

## 十五、P2 试验：质量驱动 Atlas 预算与区域重参数化（2026-12-20）

- **计划器最小契约**：`texgen_atlas.plan_atlas_groups` 新增可选 `quality_weights` / `min_res_by_name`（部件内联 `quality_weight` / `min_res` 同样生效）；`weight=priority×area3×quality_weight`，`min_res_by_name` 为 DP 硬约束（不可行/非法抛 `ValueError`），默认配置分配不变；`tests/test_texgen_atlas.py` 7/7；未新增独立 CLI、未改默认生产路线。
- **v4 真实模型同预算枚举**（`v4_auto_route.obj`，4K basecolor→单图集 2K，5 槽）：4K 预算默认计划（part00/part01/part02=2048，small=1024；14,680,064 texels）MAE 0.2747/RMSE 1.9309/p95 0.9481/p99 3.1576，在 10 种同预算分配中已最优；2K 预算默认计划 MAE 0.9288/RMSE 4.1019 非最优，最优为 small_lower 1024、part02_body 512（0.9107/4.0591，−1.95%/−1.04%），`quality_weights={"small_lower":3.2}` 可由计划器自动得到（同 5 槽同 3,670,016 texels），作为接受候选记录。
- **瓶颈与区域重参数化**：4K 默认计划 basecolor 误差 85.8% 来自 `part00_body`（60.9% 像素，MAE 0.3869）；按 UV chart 连通分量把 body（part00+part02）重分 2 个 2048 组（同 5 槽/14,680,064 texels、无新增内部缝）MAE 0.2184（−20.50%）、p95 0.6578、p99 2.4069、max 252.5 不变，但 RMSE 2.0672（+7.06%）退化 → 按无退化硬约束暂停，需逐像素大误差归因；split part00+merge small 的 RMSE +20.35% 被拒；split part00+part01 降 1024 的 6 槽候选 RMSE +12% 且 +1 槽/15.73M texels，被支配。
- **未测/未完成**：仅测 basecolor；normal/roughness/metallic/alpha、真实引擎、大误差归因、非 2 的幂布局、跨模型泛化未测（未测≠通过）。P2 语义分组生产接入、目录归位（`uv/`、`texgen/` 仍未声明层）未开始。证据：`uv_tuning/p2_atlas_budget_report.md`、`p2_atlas_budget_ledger.json/md` 及 4 份实验 JSON。

## 十六、P0 归因与 P1 收敛：规划器显式 importance/visibility、通道预算账本（2026-12-20，工具仓 `79fe28b4`）

- **P0 逐像素归因**（`atlas_rmse_attribution.py/json`）：`v4_auto_route` 4K basecolor→单图集 2K，5 槽同 14.68M texels；`region_body_merge_split` 旧口径 RMSE 2.0672 vs 基线 1.9309（+7.06%）的根因：direct-core 3,111,272 px 中候选 25,668 px 被后写组 padding 覆盖（core-core 重叠仅 5 px），贡献约 +6.92M SSE；未覆盖 core 同 face 3,085,602 px 上候选 RMSE 0.9413/MAE 0.1626 vs 基线 1.1024/0.2392（−14.6%/−32.0%）。**core-priority 合成**（padding 先写、core 后写，消除跨组 padding 覆盖 core 的评估假象）后完整 direct-core：候选 MAE 0.1645（−31.63%）/RMSE 0.9843（−10.95%）/p95 0.5503/p99 1.8429；基线 0.2406/1.1053/0.8638/2.8967；全 common 1.9309→1.9080（−1.19%）。残留回归：UV 面积 <1 px² 的 2,292 px 上 RMSE 26.53→28.24（delta SSE +0.644M），典型 1–2 像素误差 240+（亚像素三角形漏采/别名）。候选解除“未知 RMSE 退化”暂停，转为有条件候选；修极小三角形采样/评估口径前不改默认。
- **Padding 扫描**（`atlas_padding_sweep.py/json`，pad=2/4/8/16）：direct mask 3.37M/3.62M/3.93M/4.14M；all-common 基线 RMSE 1.93/3.77/11.71/24.15、候选 2.07/4.13/12.77/26.16；both-core 候选 0.9502/0.8803/0.8066/1.1288 均优于基线 1.1053/1.1007/1.1471/1.4668；候选 core 被 padding 覆盖 25,668/48,751/103,127/338,657（基线 0/2/10,192/145,024）。加大 padding 不修复旧口径，反而扩大覆盖；应改评估口径与极小三角形采样。
- **`bake_by_faces` 诊断字段**：`return_diag=True` 新增 `face_id`/`bary`/`src_xy`，`tests/test_uv_swap.py` 16/16（新增 1 项）。
- **规划器显式输入**：`plan_atlas_groups` 新增可选 `importance`/`visibility`（映射或部件内联均可；有限正数校验、未知部件抛 ValueError）；权重 `priority×area3×quality_weight×importance×visibility`；输出回显 `importance_weighted`/`importance_by_name`/`visibility_by_name` 与每组值；默认不变；`tests/test_texgen_atlas.py` 8/8。v4 2K 预算接口演示：默认 small_lower=512/part02=1024；`importance small_lower=1.6 × visibility=2.0` 得 small_lower=1024/part02=512（同 3,670,016 texels），与 P2 `quality_weights=3.2` 候选一致；数值仅演示非标定。
- **通道级预算账本**（复用 `run_pbr_ab.py`，`pbr_ab_matrix_auto.json`，`p2_channel_budget_ledger.json/md`）：2K 预算 vs 4K 预算→回烘 2K：basecolor MAE/255 0.929 vs 0.275（3.38×）；normal 平均角 0.986° vs 0.461°（2.14×；p95 5.802° vs 2.112°，max 125.37° vs 90.0°）；roughness 0.470 vs 0.147（3.20×）；metallic 0.448 vs 0.154（2.91×）。四通道均对预算敏感，没有免费降配通道；4 通道合计显存（RGBA8+mip 4/3）：全2K 74.67、仅basecolor 4K 130.67、basecolor+normal 4K 186.67、全4K 298.67 MiB（单通道 4K 74.67 MiB；更正 P2 报告 72.67 笔误）。alpha 无源样本保持 unmeasured（不按通过），引擎实测未测。
- **P2 条件项**：非正方形/UDIM/区域级分配对照未全面推进；区域重分体保留有条件候选，未改默认生产路线。语义分组生产接入与目录归位仍未开始。证据：`p0_p1_round_report.md` 及本轮 JSON/log。

## 十七、脚本质量审计与高风险项修复（2026-12-20）

- **新增静态审计器** `uv_tuning/script_quality_audit.py`（stdlib AST + pyflakes，不导入被审计文件，不压单一总分）：`uv_tuning` 28 文件/3656 行，`texgen` 7 文件/2466 行，`uv` 56 文件/17295 行；`uv_tuning` 无 main guard 5、无 argparse 19、硬编码绝对路径 69、非原子写点 26、import 期 I/O 15、宽 except 7、pyflakes 13、>80 行函数 10；`texgen` pyflakes 降至 1；`uv` 仍有 58 条 pyflakes、26 处宽 except、44 个长函数。
- **已修（不改实验数值）**：`atlas_rmse_attribution.py` 去 pandas 改 numpy、删 3 个死变量和未用参数、原子写，全量重跑 136.68 s，总体指标与 top-k 键/顺序一致（仅浮点舍入 ≤~0.06 SSE 内差）；`make_channel_budget_ledger.py` 加 argparse/缺通道与预算校验/`p4==0` 保护/原子写，真实 raw 输出除时间戳外一致；`make_p2_atlas_ledger.py` 包 `main()` + argparse + 原子写，输出除时间戳外一致并同步 `importance/visibility` 契约说明；`atlas_padding_sweep.py`、`atlas_region_core_priority_check.py`、`run_pbr_ab.py`、`atlas_quality_budget_experiment.py`、`atlas_split_merge_experiment.py` 清死代码/闭包可变变量/改原子写；`texgen/texgen_atlas_pipeline.py` 清 4 条 pyflakes；`uv_swap_core.bake_by_faces` docstring 补 `face_id/bary/src_xy` 与 padding 语义。
- **验证**：修复脚本 pyflakes 全 0；`tests/test_uv_swap.py` 16/16、`tests/test_texgen_atlas.py` 8/8、`testrun` 20 文件 PASS=20、`uv_terms --check` 86/16/0；账本合成坏输入测试通过（缺通道退出 1；4K 主指标为 0 → `ratio=None`）。完整报告 `uv_tuning/script_quality_report.md` + `script_quality_audit.json/md`。
- **未修/风险**：19/28 个 `uv_tuning` 脚本仍无 argparse、69 处绝对路径，5 个脚本 import 期执行/打印/写盘；`summarize_pixels` 仍为 235 行大函数；`uv/*.py` 长期债未动；长耗时 `padding_sweep`/`core_priority`/`run_pbr_ab` 本轮未端到端重跑，仅静态与账本回归；静态审计不能证明数值正确性，未测项不按通过。

## 十八、全仓脚本质量摸排与 undefined-name 修复（2026-12-20）

- **全仓结果**（`uv_tuning/repo_quality_sweep.py` 复用 `script_quality_audit.audit_file` + `pyflakes`，约 60s；`infrastructure/lint/style_census.py --tree .` 交叉）：2,138 文件 / 389,042 行 / 15,813 函数；真 import I/O 仅 `skirt/skirt_rule_eval.py` 2 处读（`_MAIN=False` 条件表达式下实际不执行）；无被 import 模块顶层写盘；裸 except 0；宽 except 613；直接写点 1,518 / 原子写点 767（tests 占直接写 1,302，多为 fixture）；硬编码路径正则命中 69（含注释/正则误报）；pyflakes 1,756 → 1,721（undefined name 14 → 0，余 1 条为 `shot/__init__.py` star import 提示；剩 1,341 unused import / 264 unused var / 77 redefinition / 27 f-string）。
- **修复 9 文件真实缺陷**：`workflows/binding/bindchain.py` split 分支 `_resolve_script` 未定义 → `rt._resolve_script`；`tools/glb/export_assert.py` `_argv/SUSPECT_BONE_SHARE/LIM` 在底部才导入且 `LIM` int/module 冲突 → 导入上移 + `INFLUENCE_LIM`；`tools/viewer/overlay_cmd.py` 补 `sha256_of` 导入；`diagnostics/probes/probe_glb.py::read_accessor` 补 `path` 参数；`scripts/archive_work.py` `p` 先赋值再用；`tests/test_regression.py:349` 列表推导 `f` 改 `row`；`tests/test_seam_metric_real_roc.py` 去掉 `del tex`；`tests/test_comment_budget.py` 去掉未定义 `emit_rc`；`archive/dead_tools/.../bone_segment_param_transfer.py` 删死语句。
- **验证**：改动文件无 undefined pyflakes；`TestRigFamilies` 11/11、`tests/test_comment_budget.py` 57 项 PASS、`tests/test_bindchain_contract.py` 6/6、`tests/test_gate_rules.py` 3/3；合成 GLB 测 `probe_glb.read_accessor` 通过；`tools/glb/export_assert.py` Blender 空场景走到预期 arm IndexError、`limits.over` 验证；`tests/test_seam_metric_real_roc.py` 缺真实 GLB 样本 skipped；`tests/test_regression.py` 全量 393 tests 有 5 fail/1 error，均落在 worktree 名 `rigcheck` vs `_rigcheck` 的 golden/路径、viewer fixture 前缀、缺 `reports/critique/ledger.json`，与本次改动文件无关但未跑改前基线。
- **未修/风险**：`skirt/skirt_rule_eval.py` 顶层读取为条件保护下的潜在命中；`run.py` 48 / `rigcheck_util.py` 47 条 pyflakes 可能含再导出不能盲删；宽 except 613、tests 直接写 1,302 未批改；undefined-name/import 期写盘尚未接 CI 硬门禁。报告：`uv_tuning/repo_quality_report.md`、`repo_quality_sweep.json/md`。工具仓提交 `5c7b5816`。

## 十九、undefined name 门禁盲区收口（2026-12-20）

- **盲区定位**：全仓摸排修掉的 14 处 undefined name 全在子目录且全部绕过既有闸：① `check_unbound_names` 只在 full 层、且用文件级并集近似（跨函数同名局部变量会掩盖未定义名）；② `run_fast` 的 `_diff_py` 只收根级 `.py`，无根级改动直接「跳」并 rc=0；③ `precommit_paths._script_in_scope` 只放行根级 + `architecture.json` 声明层；④ fast 层仅 `check_family_health` 对族目录跑 F821。
- **改动**：`toollint.py` 新增 `_flake8_f821` 批量 F821、`check_unbound_names` 升级为作用域感知的 flake8 F821（flake8 不可用回退旧扫描）、全量 `run()` 传 `scope="all"`、新增 `_diff_py_all` / `_staged_undefined_hits` 并让 `run_fast` 对子目录 staged 改动不再空转（只判新增行，存量不连坐）；`precommit_paths._script_in_scope` 放宽到任一 `.py`（`__init__.py` 除外）；`rule_contract.check_unbound_names` 依赖面改为全树、耗时 3.71→13.70s（仍 full 层，fast 预算 16.66s 不变）；`skirt/skirt_rule_eval.py` 顶层 read 改为 `_read_lines()` 惰性函数（import 无 I/O）并下调 `open_ww_baseline`。
- **测试**：新增 `tests/test_undefined_name_gate.py` 8 用例；更新 `tests/test_docs_lint_staged.py` 非根级触发用例；两个测试文件的 `_git` 清洗 `GIT_*` 泄漏变量（提交钩子环境中曾把临时仓 commit 写到真实分支头、把 `core.hooksPath` 写成 `/dev/null`；已 `git reset --mixed 5c7b5816` 恢复并还原 `.githooks`，重新提交 `90365be0` 并推送）。单测：新测 8/8、`test_unbound_scan` 4/4、`test_unbound_hotspots` 4/4、`test_foreign_tree` 8/8、`test_rules_hostile_input` 3/3、`test_docs_lint_staged` 9/9、`test_toollint_stock_rules` 3 项、`test_hooks_guard` 9/9、`test_ci_gate_chain` PASS 9、`test_precommit_path_scope` 30/30、`TestRuleContract` 5/5；真实 staging 探针子目录未定义名 rc=1、根级+子目录两处均报出；`--since HEAD~1` 0 命中 rc=0；`--tier fast` 只剩既有 `anim_defect_protocol` 未收编失败。
- **未解决**：`run_fast` 其余根级规则仍未覆盖子目录；全量 `check_unbound_names` 增耗约 10s（仅全量/日 CI）；flake8 缺失回退仍是近似扫描；其它测试是否也未清洗 `GIT_*` 未全量排查。报告：`uv_tuning/gate_gap_report.md`。工具仓提交 `90365be0`。

## 二十、`toollint --fast` 行级规则扩到全层级 staged `.py`（2026-12-20）

- **问题**：上一轮接通全层级 F821 后，`run_fast` 其余 16 条行级规则仍用 `only=fileset`（根级 basename），且 `_scan` 按 basename 在全树 glob，子目录同名文件会串味；子目录里的死兜底 / 静默吞异常 / 无 with 的 open 等新增违规不被拦截。
- **改动**（工具仓提交 `ac12ac1f`，已推送 `quality/p1-convergence`）：`toollint_rules._scan` 对含 `/` 的 only 直接按相对路径解析，新增 `_rel()`；7 条规则命中坐标改相对路径；`check_exit_code_contract` 兼容相对路径/basename；`run_fast` 统一用 `staged_only = set(all_py)` 并只报本次新增行（`scripts-increment`/`stdio-guard` 仍限新增根级脚本），删除“只有子目录改动提前返回”分支。
- **测试**：新增 `tests/test_fast_gate_all_py.py` 5/5；关联 15 套单测全过（含 `test_precommit_path_scope` 30/30、`test_docs_lint_staged` 9/9、`TestRuleContract` 5/5）。真实探针：子目录新文件触发 test-exit/dead-fallback/silent-broad-except/except-pass 并 rc=1；存量违规文件仅追加注释行 rc=0。`toollint --tier fast` 16.73s，仅剩上游既有 `anim_defect_protocol` 未收编。
- **遗留**：子目录新入口脚本未纳入 `scripts-increment`/`stdio-guard`；baseline 规则按文件内序号豁免，同提交删旧加新时可能偏移一条；`tests/conftest.py` 等非 test_ 辅助文件会过 asset-name 等规则，待真实提交观察；全量 F821 增耗约 10s 仍在 full/日 CI。

## 二十一、fast 层 baseline 规则改按新增行 + stdio-guard 扩到子目录新件（2026-12-20）

- **修漏报**：6 条 baseline 规则（open-ww / json-atomic / except-pass / open-encoding / mixed-return / exit-in-library）新增 `raw=False`；`run_fast` 传 `raw=True` 拿全量命中后按「行号 ∈ 本次新增行」过滤，不再先 `sorted[allow:]` 切片（否则新违规写在存量上方会被切掉，旧违规反被报出后又被过滤 → 整体漏报）。全量 `run()` 默认行为不变。
- **stdio-guard**：`check_stdio_guard(..., only=...)` 支持指定相对路径；新增 `_new_py_all()` 收集任意层级新增 `.py`，`run_fast` 对子目录新 `__main__` 脚本同样检查 GBK 外字符兜底。
- **exit_in_library**：`only` 模式用轻量正则从全树补全 imported 集合，修「只改库模块没改 importer」漏判。
- **验证**（工具仓 `d6fa24ce`，已推送）：`tests/test_fast_gate_all_py.py` 11/11 及 8 套关联单测全过；`toollint --since HEAD~1` rc=0；`--tier fast` 12.68s 仅剩既有 `anim_defect_protocol` 未收编。报告 `gate_gap_report.md` 第八节。
- **遗留**：子目录新增入口脚本未纳入 `scripts-increment`；imported 补全用按行正则（只会偏严）；其余同第二十节。
