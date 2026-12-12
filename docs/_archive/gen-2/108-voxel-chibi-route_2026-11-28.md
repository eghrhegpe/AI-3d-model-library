# 108 — 体素 Q 版路线试跑（voxel-chibi-character）

> 一句话：体素 Q 版路线实跑（丛雨配色版真跑通）+ 形变闸门对体素风不适用
> 服役：证据
> 来源：本机实跑（Node 24 + Blender 5.2）
> 状态：11-28

- **日期**：2026-11-28
- **来源**：B 站 [BV17mykzjEQq](https://www.bilibili.com/video/BV17mykzjEQq)（Douglath，2:18，2026-11）→ 仓库 `github.com/Douglath/voxel-chibi-character`
- **一句话**：这条路线**本机可跑、零积分、出 GLB 三分钟**，产物是 2,742 三角面 / 43 骨的顶点色体素小人；
  它在本项目**过不了形变闸门也过不了骨数闸门**，但把「UV + 贴图」这一整环从流程里删掉了——这正是我们 11-28 一整天栽进去的地方。

## 预检三行（AGENTS.md 要求，跑之前写的）

1. **工具前提**：给 AI agent 用的**规则包 + 母版 + 脚手架**，不是识图服务。母版是一个已定稿的体素素体（银灰狼耳少女），
   几何由 `model.mjs` 用 voxel Map 写死；agent 的活是「读参考图 → 改 palette/几何 → `node export.mjs`」。
   输出 GLB 走**顶点色**，零 UV 零贴图。
2. **我们的资产差在哪**：我们是 49,692 面 / 73 骨 / 1 张贴图 / 身高 0.9995 m 的平滑网面；它是 2,742 面 / 43 骨 / 0 贴图 / 身高 3.91（无量纲）的体素块。
   两条口径根本不是同一类资产——它**不能救存量资产**，只能作为「新角色、体素画风」的另一条产线。
3. **验证口径**：不看「像不像」先看数字——`glb/glb_gate.py`（结构/面/骨/贴图）+ `run.py budget`（入场预算）+ `glb/glb_probe.py --poses`（±45° 边长方差）。
   像不像用 `render_voxel.py` 四视图肉眼判（Workbench VERTEX 着色，直接读顶点色）。

## 一、这条路线到底是什么（读码结论，不是视频说法）

仓库 33.6 MB / 252 文件 / 6 个 skill 目录，真正用到的是三个：

| 目录 | 干什么 | 依赖 |
|---|---|---|
| `skills/chibi-character-sheet/` | 立绘 → Q 版四视图设定（**出图**，要图像模型） | 出图工具 |
| `skills/voxel-chibi-character/` | 四视图 → 体素 GLB（**建模**，本文件主角） | Node 22+、Three.js（已随包） |
| `skills/character-sheet-to-voxel/` | 上面两步串起来 | 两者 |

**不是「一张图进、模型出」**：`README` 原话是「一套由助手执行的规则、母版和脚手架，不是自动识图建模服务」。真正的建模动作是：

```text
node skills/voxel-chibi-character/scripts/scaffold.mjs <新工程> <slug> <角色名> <端口> [--preview]
→ 复制银灰母版 + Three.js（不联网 npm install）
→ 改 character/model.mjs（体素几何 + palette）、character-spec.json
→ node character/export.mjs         # 静态 GLB
→ node character/rig-export.mjs     # 带骨 GLB（43 骨）
```

母版自带：43 骨 T-pose、8 表情 + 眨眼（`expressions.mjs`，运行时，**不烘进 GLB**）、头发/裙摆弹簧（`hair-physics.mjs`）、Three.js 预览页、离线 HTML 打包脚本。

## 二、实跑：银灰母版 → 丛雨配色版

工程落 `千恋万花-丛雨/.work/voxel/congyu-voxel/`（按沙箱纪律：资产内 `.work/`）。
只做**配色 + 删掉不带入的部件**，没动主干几何——这是「快速预览模式」能接受的最小改动。

### 改动清单（4 处，全在 `character/`）

| 文件 | 改什么 | 为什么 |
|---|---|---|
| `model.mjs` | 整行替换 `palette`：发色薄荷绿、瞳孔紫、里衬暗红、领缘银白、新增 `obi:#a8322f`、`butterfly:#4a2b6b` | 底色源头 |
| `model.mjs` | 删 `Ears` 块（兽耳）与 `Tail` 块（尾巴） | 丛雨没有；README 明写「不要将母版服装、狼耳或配色带入新角色」 |
| `model.mjs` | 腰带 `Shorts` 上沿改 `obi` 红；`Clips` 改 `butterfly` 紫 + 补两格成蝶形 | 丛雨的红色腰带与紫色蝴蝶发饰 |
| `hair-colors.mjs` / `tonal-colors.mjs` | `hairPalette` 九色换薄荷绿、`tonalPalette` 的 bodice/coat/sleeve 换藏青、鞋换褐 | **不改这两个，前面改的 palette 会被覆盖回银灰**（见坑 1） |

产物与渲染：

- `千恋万花-丛雨/.work/voxel/congyu-voxel/character/cong.glb`（静态 275 KB）
- `千恋万花-丛雨/.work/voxel/congyu-voxel/character/cong-rigged.glb`（带骨 448 KB）
- 四视图：`千恋万花-丛雨/.work/voxel/render_color/cong_front.png` 等四张

观感（三视图肉眼判）：薄荷绿长发 + 紫瞳 + 紫蝴蝶发饰 + 藏青宽袖和服 + 红腰带，**认得出是丛雨的配色**；
但**轮廓仍是银灰母版**（头身比、袖型、裙摆都是母版的），要真做丛雨得逐部件改 `model.mjs` 的体素块，那是另一次正经建模。
另外母版胸口那块棋盘格（`ChestRibbon` 的 trim/dark 交替）没有对应物，属于「母版残留」，正式做要删。

### 数字（本机实测）

| 指标 | 体素版（本次） | 我们的丛雨交付（`asset.json`） | 倍数 |
|---|---|---|---|
| 三角面 | **2,742** | 49,692 | 1/18 |
| 顶点 | 5,912 | 37,340 | 1/6.3 |
| 骨（joints） | **43** | 73 | 1/1.7 |
| 贴图 | **0 张（顶点色）** | 1 张 | — |
| 网格件 | 36 | — | — |
| 文件 | 448 KB（带骨） | 4,365 KB | 1/10 |
| 材质 | 1（MeshStandard，vertexColors） | 1 | — |
| 表情/眨眼 | 运行时 JS，**不烘进 GLB** | morph_targets 0 | 同 |

闸门读数（都是本机跑出来的，不是估的）：

- `python _rigcheck/glb/glb_gate.py .../cong-rigged.glb` → **PASS**（`_rigcheck/reports/voxel_congyu_rig_gate.json`，按 docs/219 料不进库已出库、不再在库；可重跑复核：`python _rigcheck\glb/glb_gate.py 千恋万花-丛雨\.work\voxel\congyu-voxel\character\cong-rigged.glb`）
- `python _rigcheck/run.py budget .../budget-input.json` → **BONES_LOW**：2,742 面（≤8 万 ✅）、面骨比 64（顺 ✅）、**43 骨 < 90（mobile）/ 150（pc）** ❌
- `blender -b --python _rigcheck/glb/glb_probe.py -- --poses` → 48 个命名姿态 **19 个超线**；单骨最坏 `coat_L` X+45° **643.74 mm**（p99 578.68，超线边 89）；
  `hair_L_1` 84.27 mm / 77 边；`hand.L` 150.6 mm（`_rigcheck/reports/voxel_congyu_probe.json`，按 docs/219 料不进库已出库、不再在库；可重跑复核：`blender -b --python _rigcheck\glb/glb_probe.py -- --glb 千恋万花-丛雨\.work\voxel\congyu-voxel\character\cong-rigged.glb --out <out.json> --poses`）

## 三、三个坑（都踩了，各花 5–15 分钟）

1. **配色后处理会覆盖基础 palette**（README 提过一句「不只改基础色而保留银灰覆盖规则」）。
   `applyHairColors()` 拿 `palette` 里的银灰去**反查**每个面的来源色，再刷成 `hairPalette` 的银灰；
   `applyTonalColors()` 同理。只改 `model.mjs` 的 `palette` → 头发照样是银灰。
   **修法**：两个 post-process 的输出调色板一起改；且 `tonal-colors.mjs` 是用 `originalCoat=#20242b` 精确匹配的，
   `palette.coat/coatLight` 那两个 hex **不能动**，要换观感只能换 `tonalPalette` 里的输出值。
2. **删体素块要把闭合大括号一起删**：`Tail` 那段是 `for(let t...){ ... }`，只删到 `put(...)` 那一行 → 剩下一个孤立的 `}` →
   `node export.mjs` 报 `SyntaxError: Illegal return statement`。用「起止标记整块删」而不是「按行号删」。
3. **Blender 的 glTF 导入器会自带一个 42 顶点 `Icosphere`**（骨骼显示形状，不在 GLB 里）。
   渲染时不过滤，画面底下会多一个金属大球，**看起来像模型坏了**（我第一次就被骗了）。
   过滤条件：`o.type=='MESH' and not o.name.startswith('Icosphere')`。

## 四、结论：能用在哪、不能用在哪

**能用**：

- **新角色、体素/Q 版画风**的一条独立产线：零积分、零 API、三分钟出 GLB，43 骨 + 8 表情 + 眨眼、头发/裙摆带弹簧。
- **它是「无 UV 无贴图」的活证据**：一条产线把所有颜色塞进顶点色，2,742 面 448 KB 交付。
  我们 11-28 一整天死在「碎岛取色」（`404`/`602` 四条路线全灭）——同一条结论换个说法：**UV 债不是必然的，是你选的网格路线带的**。
- 可借的方法：**母版 + 脚手架 + spec** 这套「agent 只改参数、几何由代码生成」的结构，比「让 AI 直接产网格」稳得多；
  以及它「先稳定外形再上功能」的验收节奏（`references/validation.md` 的渐进检查），跟我们四道闸门的顺序同构。

**不能用**：

- **救不了存量资产**。它不做重拓扑、不做贴图、不做权重迁移；进去的是四视图，出来的是一整套新几何。
- **过不了形变口径，而且不是权重问题**。体素边长 = 0.085 单位，身高 3.91 → 换到 1 m 身高时**一个体素 21.7 mm**，
  而 gate = 9 mm（身高 0.9%）。**任何非刚性形变，只要拉开半个体素就超线**。这跟丛雨 `DEF-spine` 182 mm 是同一类结构性不匹配（`300` 第五节）。
- **骨数不够**：43 骨是「头+躯干+四肢根+发/裙」的量级，没有手指链、没有表情骨（表情走 JS 运行时）。
  `budget` 的 BONES_LOW 是硬判，不是建议。

## 五、其他路线盘点（2026-11-28 一次性验活）

`docs/006` 第四节记过「外部工具救面骨比：4 仓库 2 死链」。这次全部重新 `git ls-remote` 验了一遍——**7 个全部存活**（virea 是最后克隆完的，243 MB，已读 README 定性）：

| 仓库 | 是什么 | 能不能现在跑 | 卡在哪 |
|---|---|---|---|
| `Douglath/voxel-chibi-character` | 体素 Q 版 skill（本文主角） | **✅ 跑通** | 只出体素风；无手指无表情骨 |
| `Douglath/arknights-character-console` | 426 条 / 385 人物的体素同人包 + 浏览控制台 | ⚠️ 可跑（`python roster/serve.py`） | 模型只在 Release ZIP 里，`git clone` 不含 GLB |
| `CXP-2024/cxp-character-forge` | 立绘 → MMD 级角色的全流程 skill（SKILL.md + 20 篇 references + 组件贴图/眼睛/裙发解算脚本） | ❌ 不能 | 走 Tripo **代理 API**，要 key + 积分；依赖 Charakuru |
| `nanocle/Charakuru` | Tripo Smart Mesh 套件（本地应用 + agent skill，出 VRM） | ❌ 不能 | 要 Chrome + Tripo 登录 + 图像生成 agent；**有确认点，是人机交替流程** |
| `Moonweave-AI/virea` | **不是建模工具**：Verifiable Interaction Runtime——把语言/语音/动作模型接到 VRM 与 VRChat 角色上（动作重定向 + 执行契约）。仓库 243 MB / 1,646 文件 / 662 `.py` / 269 `.md`，Python + TS monorepo，自带 GitNexus 代码索引流程 | ❌ 不碰 | 与建模无关；只有 S4 动作播放那一段可能沾边，跑起来要 pnpm + uv 装一大套 |
| `JiGuang283/VRMify` | PMX → VRM | 已判死（`docs/101`：只吃 PMX，只验 schema 不验形变） | 存量资产无 PMX |
| `plusdd234/openagi` | 虚幻茅场工具链（`docs/010`–`014` 已逐篇吃过） | 部分可用 | 与本次无关 |

**顺手实测的两个事实修正**：

- 视频说「400 多个角色打包才 50 兆」。按仓库自带的 `manifests/models.json` 逐条 `bytes` 求和：
  **426 个 GLB 合计 479.1 MB**（均值 1,125 KB / 中位 978 KB / 最大 8,184 KB）。50 MB 大概是**源码侧角色定义**的体积，不是导出 GLB。
  → 体素 GLB **并不小**，因为每个 1 MB 里装的是顶点色 + 8 表情的 morph/骨架数据；「体素 = 省资源」只在**面数**上成立，不在字节上。
- 那 426 个里 385 个是不同人物（426 条是「形态」不是「角色」），官方 README 自己写了这句，别转述成「400 个角色」。

## 六、下一步（要人拍板）

1. **要不要留这条产线**？留的话它服务的是「体素风小游戏资产」，跟我们现有的二次元网面交付是两条并行线，不进同一个 `asset.json` 口径。
2. **想真出丛雨体素版**：得逐部件改 `model.mjs`（头身比、宽袖、短裙、无兽耳），一次正经建模约 1–2 小时；配色这轮已经验证过机制。
3. **想把「顶点色」思路搬回主线**：我们 `104` 的底色烘焙（Smart UV + 顶点色 + AO 2048）其实已经是半条体素思路——
   差别只在「面数够低时顶点色够用」。真正可借的是**它 2,742 面就把一套衣服讲清楚**这件事，
   对 `003` 里「低面数 <4,000 三角网页端可直出可动」那条分流是个正面样本。

## 复现

```powershell
# 1 取包（git clone 卡在 0 字节时改 zip，见下）
curl.exe -sSL --ssl-no-revoke -o $env:TEMP\vx.zip https://codeload.github.com/Douglath/voxel-chibi-character/zip/refs/heads/main

# 2 建工程 + 改配色 + 出 GLB（下面一行是 PowerShell 续行，实际为一条命令）
node upstream\voxel-chibi-character\skills\voxel-chibi-character\scripts\scaffold.mjs "千恋万花-丛雨\.work\voxel\congyu-voxel" cong "yu" 4192 --preview
python 千恋万花-丛雨\.work\voxel\patch_congyu.py
python 千恋万花-丛雨\.work\voxel\patch_congyu_v2.py
python 千恋万花-丛雨\.work\voxel\patch_congyu_v4.py
cd 千恋万花-丛雨\.work\voxel\congyu-voxel; node character\export.mjs; node character\rig-export.mjs

# 3 数字与图
python _rigcheck\glb/glb_gate.py 千恋万花-丛雨\.work\voxel\congyu-voxel\character\cong-rigged.glb
python _rigcheck\run.py budget 千恋万花-丛雨\.work\voxel\budget-input.json
blender -b --factory-startup --python _rigcheck\glb/glb_probe.py -- --glb ...\cong-rigged.glb --out _rigcheck\reports\voxel_congyu_probe.json --poses
blender -b --factory-startup -P 千恋万花-丛雨\.work\voxel\render_voxel.py -- --in ...\cong-rigged.glb --outdir <绝对路径> --tag cong
```

> 注：本机 `git clone` 这个仓库两次都卡在 0 字节（`tmp_pack` 不落地），`codeload` 的 zip 可以下（25.1 MB / 189 s，约 135 KB/s）；
> `Invoke-WebRequest` 慢且不支持 `-C -` 续传（codeload 边生成边发，无 Range），`curl.exe --ssl-no-revoke` 是这台机器的可用下载姿势（schannel 吊销检查会报 `CRYPT_E_NO_REVOCATION_CHECK`）。
