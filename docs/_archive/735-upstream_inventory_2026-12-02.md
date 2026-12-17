# 735 · 上游参考项目盘点（`upstream/` 八个目录，2026-12-02）

> 一句话：本库的方法大量来自上游——openagi、Charakuru、cxp-character-forge、virea、voxel-chibi、arknights-console、DeepSeek_Reset、DeepSeek_Blender_Model 八个项目躺在本机 `upstream/`（已被 .gitignore 整目录排除、不随本库分发）；本页逐条记「它是什么 / 许可要点 / 借了什么 / 被哪些文档引用」，外部实测与本项目读数严格分开。
> 服役：证据
> 来源：本机 `upstream/` 只读盘点（README/LICENSE/THIRD_PARTY_NOTICES/SKILL）+ `docs/`、`AGENTS.md`、`.agents/skills/` 全树引用统计（grep）
> 状态：12-02 建

## 一、为什么要有一页

上游是**别人的方法**，不是本项目的产出。此前它们只存在于盘上与零散引用里，
读者（和后续 AI）看不到「本库哪些结论其实抄了谁」——**这既是溯源缺口，也是许可风险**（多数上游没有再分发授权）。
本页把「谁 → 借了什么 → 引用在哪」钉住；根 [README](../README.md) 同步加了摘要表。

## 二、七个上游逐条

| 上游 | 是什么 | 许可要点 | 我们借了什么 |
|---|---|---|---|
| **openagi-tutorials** | OpenAGI 作者（UP「虚幻茅场」）五支演示视频的文字底稿 | 无 LICENSE，仅文字整理稿 | **最深**：「一体生成、分件上色」、UV 岛即部件、「上游错误在下游放大」；已转录为 `docs/010`–`014` 权威版 |
| **Charakuru** | AI 角色建模套件（本地应用 + Agent Skills，立绘 → VRM） | source-available：商用可，**再分发/集成需事先联系作者** | 部件图→Tripo 候选→**部件拆分排序 + UV 恢复**→重贴图→权重迁移→摇摆物理（`docs/734` §二） |
| **cxp-character-forge** | 给编码 Agent 的角色制作 skill（DeepSeek 鲸娘真实项目） | 无根 LICENSE，上游未声明许可 | **分组件贴图方法表**（Tripo / Codex 投影 / 几何生成 / 平涂）、**「头身不要分开生成」**、按三角形重心回写 UV |
| **virea** | 可验证的具身 Agent 运行时（VRM/VRChat retarget） | 代码许可尚未选定 | 骨架 retarget 数学（Rest 帧、关节层级、旋转约定、手部、根运动）、可检查执行契约 |
| **voxel-chibi-character** | Q 版体素角色技能包 | Apache-2.0（代码），**排除角色造型数据** | 直方肢体、通用配件件型、表情模板、离线单文件预览页 |
| **arknights-character-console** | 明日方舟同人模型本地控制台 | 控制台 MIT；**生成模型 CC BY-NC（非商用）** | 「模型条目 / 精确形态 / 人物」三分数据模型、溯源字段、单文件离线 HTML 交付 |
| **DeepSeek_Reset_4K_Lite** | 一个做好的资产实例（`.blend` + `.glb`） | **无任何授权声明**，仅本地参考 | 表情驱动控制器实物样张（`DeepSeek_ExpressionControls` 0–1 全套表情） |
| **DeepSeek_Blender_Model** | 社区开源的 DeepSeek 角色 Blender 源件（rigify 559 骨，`deepseek_pure.blend` 62MB，LFS） | **CC BY-NC-SA 4.0**：改编必须同许可、非商业、署名 | 绑定方案对照——头发 Armature 常开、权重 head/Spine.006 分层、裙子专属裙骨链（`docs/1124`） |

## 三、引用统计（grep：`docs/` + `AGENTS.md` + `.agents/skills/`）

| 上游 | 被引文档 |
|---|---|
| openagi | `AGENTS.md` · `docs/002 006 010 011 012 013 014 106 107 108 119 403 404 405 502 602 708 710 734` · `README.md` · skill 卡 `tutorial-refimg.md` `tutorial-texture-routes.md` |
| Charakuru | `docs/005 006 108 138 734` · `docs/decisions/ADR-005` |
| cxp-character-forge | `docs/006 108 734` |
| virea | `docs/005 108` |
| voxel-chibi | `docs/108 112` · `README.md` |
| arknights | `docs/108` |
| DeepSeek_Reset | `docs/001 132 148 157`（作**基准资产样张**引用，非方法引用） |

两条读法：

1. **openagi 已被「转录」**：本库 `docs/010`–`014` 就是它的权威阅读版，引用时以本库版本为准；
2. **DeepSeek_Reset 属另一类**——它是躺在盘上的成品，被当**对照样张**用，不是方法来源。

## 四、边界与坑

- **外部数字 ≠ 本项目读数**：上游实例里的数字（如 cxp 的「脸放大 3.5×、利用率 72%」）写进结论时必须标明来源；
  本项目的机器数仍只认 `_rigcheck` 探针。
- **多数上游无再分发授权**（Charakuru 需联系作者；cxp/virea/DeepSeek_Reset 未声明）→ **本库只引用方法与结论，
  不搬运其代码、模型、贴图**；真要用它的代码或素材，先各自核许可。
- **`upstream/` 不进版本库**（`.gitignore:18`），换机不会自动同步；本页因此**只写相对 `upstream/<名>` 的指针**，
  不写绝对路径（遵守 `docs/217` 路径规矩）。
- **名称写法统一**：`voxel-chibi`（连字符，仓库里无 `voxel_chibi` 写法）。
- 本页是**盘点**，不是评价；「该不该继续参考某个上游」是另一件事，别混。

## 五、本机现况（2026-12-07）：`upstream/` 不在，公开副本落在 `_external_repos/`

云主机上 `upstream/` 目录**不存在**（它从不进 git，见 §四），AI 直接按本页的 `upstream/<名>` 指针会全部落空。
能拉到公开仓的已补到 `../_external_repos/`（与主仓平级、只读、不入库），元数据与阅读入口见该目录 `README.md`：

| 上游 | 本机可用副本 | 说明 |
|---|---|---|
| Charakuru | `_external_repos/Charakuru/`（v2.0.0 `a031cf8`） | Source-Available，只读；别搬代码/素材 |
| voxel-chibi-character | `_external_repos/voxel-chibi-character/`（v2.1.0 `8535438`） | Apache-2.0（代码），造型数据排除 |
| cxp-character-forge | `_external_repos/cxp-character-forge/`（`db9f7a2`） | 无 LICENSE；`references/charakuru-methods.md` 可替代部分 Charakuru 阅读 |
| virea | `_external_repos/virea/`（`98f4fa5`） | 无 LICENSE |
| arknights-character-console | `_external_repos/arknights-character-console/`（`9ef03e8`） | 代码 MIT / 模型 CC BY-NC，只读不再分发 |
| openagi-tutorials | 无公开仓；用本库 `docs/010`–`014` | 唯一同名公开仓是空壳页，已删 |
| DeepSeek_Reset_4K_Lite | 无公开源 | 只作本地基准样张，缺件时看 `docs/001`/`132`/`148`/`157` 的记述 |
| blue-whale-maid-basketball | `_external_repos/blue-whale-maid-basketball/`（`30a02de`） | **无 LICENSE**，只读；方法见 §六 |

两条读法：①先查 `_external_repos/README.md` 的「阅读入口」，别从仓库根乱翻；②副本是**参考**，不是依赖，
不进 `.agents/skills`、不改上游文件、不把上游数字当本项目读数。

## 六、新增参考（2026-12-07）：blue-whale-maid-basketball

> 来源：<https://github.com/domegoz/blue-whale-maid-basketball>，commit `30a02de`，本地只读副本 `_external_repos/blue-whale-maid-basketball/`。
> **许可**：仓库根无 LICENSE / COPYING，README 未声明授权 → 与本库对 cxp 的处理一致：**只借方法，不搬脚本、不搬素材**。

它是什么：一份 2,871 行纯 Python 的角色动画复刻工程，全程不依赖 Blender / three.js / 生成模型，依赖只有 numpy、scipy、opencv、moderngl、ffmpeg。

- 建模：三视图轮廓标定 → 深度函数（`frontdepth` / `bangdepth` 等）→ 程序化网格；脸、前发、侧发、呆毛、裙摆各自成网格
- 贴图：**把原画直接投影到网格**（`proj(im)` / `cliptex`），没有生成式贴图
- 动画：手写蒙皮 + 关键点重定向（`retarget.py`）+ 口型（`mouth_mesh.py`）+ 发束跟随（`front_hair.py`）+ 裙摆回弹（`garment_dynamics.py`）
- 导出：`struct` 手写 glTF 2.0 二进制（bufferView / accessor 自己拼）
- 渲染：moderngl 离屏 + ffmpeg 管道出 1080p60；查看器是单文件 HTML 内手写 WebGL2 着色器

**可借的四条方法**（对应本库语境）：

1. **投影法在纯代码下成立**：脸/刘海/呆毛这类小件用原画投影，不必送 Tripo——正好是 `docs/1112` §十一 切件后“投影给发/脸”的第二条验证样本（第一是 cxp）。
2. **标定是成本所在**：README 自述换角色要在 `model.py` 重标轮廓/深度/贴图区、在 `rig_animation.py` 重设关节与蒙皮，舞蹈数据可沿用但接球距离与落脚点必须重算 → 印证「投影高精度、但每件都要重标」的取舍。
3. **验收决定成败**：任务书把「0.9 s 抬头、8.1 s music、11 次落地、2958 帧、球底触地、口型轨」写成逐步核对项——与本库 P1–P6 同构，说明这类工程的关键是判据而非代码量。
4. **手写 GLB** 可作为「不装引擎、直接产 GLB」的参考实现，但**代码不搬**（无许可）。

**不借**：它的角色造型、贴图、动画数据、`blue-whale-maid-agent-kit.zip`（8 MB，含音轨与关键点）均为原作者素材，不入本库、不再分发。

**环境边界**：README 只在 Windows / Python 3.14 / OpenGL 3.3 / FFmpeg+libx264 验证；本库云主机无 GPU 上下文，**不在本机复跑**，只作阅读参考。

## 相关

- [docs/734](../734-part_prompt_landscape_2026-12-02.md) — 分件提示词：上游竞品与网络参考项目怎么做
- [docs/108](108-voxel-chibi-route_2026-11-28.md) — 体素路线（上游引用最集中的一篇）
- [docs/006](../_archive/gen-1/006-AI_PIPELINE_NOTES.md) — AI 管线笔记（上游方法来源之一；2026-12-09 随第一代试错记录归档进 `_archive/gen-1/`）
- [docs/010](../010-huanmao-crawler-modeling-uv.md) – [docs/014](../014-huanmao-texture-alignment-ue-deploy.md) — openagi 教程的权威阅读版
