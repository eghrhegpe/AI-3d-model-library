# 鞍马小春 · 换 T 姿参考图重生成（补缺件试验）2026-11-28

> 一句话：换 T 姿参考图重生成补缺件（提示词两坑 + 重绑待拍板）
> 服役：证据
> 来源：本机实跑
> 状态：11-28
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

## 起因与结论

用户发现 `和服-三视图/` 里 `T姿态_侧面/背面.png` 手臂与脚被裁到画框外，想回 Tripo/生成端重做。
**先查证再动手**：那两张裁坏的图从未进过交付链——底模 `rigcheck-assets/千恋万花-鞍马小春/私服/生成源（混元3d-3.1）/原始/鞍马小春-和服.obj` 来自**单图正面版**
（`docs/004` §拼图=三个小人、多视图接口只收公网 URL）。裁剪异常是历史实验残留，对成品零影响。

用户拍板方向：重出干净图 → 重生成 → 看能否补回缺件。本轮**成功补回手指**。

## 关键教训：提示词里的两个坑（ImageGen 图生图）

| 尝试 | 提示词关键词 | 结果 | 判定 |
|---|---|---|---|
| v1 | `for 3D modeling` + `clean lineart with flat colors` + `A-pose` | 画风被洗成纯色块、姿势 A-pose | ❌ 用户当场打回 |
| v2 | `for 3D modeling` + `reference sheet` + `keep original art style` | 画风变 3D 人偶质感、姿势停在 A-pose | ❌ |
| **v3** | `Hand-drawn 2D anime illustration in the exact same original art style` + `precise T-pose` + `keep original linework, cel-shading, gradient and colors completely unchanged` + `2D illustration, not rendered, not sculpted` | **2D 立绘原画风 + 水平 T 姿 + 四肢完整入框 + 五指清晰** | ✅ |

**规则**：
1. **不要写 `for 3D modeling` / `reference sheet`**——会把立绘画风带成纯色块或 3D 渲染。
2. **别写 flat colors**——用户要的是立绘原样（描边、赛璐璐、渐变都在）。
3. **姿势必须显式写 `precise T-pose`**：用户原话「虽然裙子小，非 T 姿态会有大问题」；
   `A-pose with arms slightly away`（`docs/107` openagi 默认写法）在本项目不成立。
4. **方版 1024×1024 + `entire figure ... fingertip to fingertip fully inside the frame with generous margins`**
   → 解决竖版 512×962 裁手臂/脚的根源（臂展≈身高，竖版宽不够）。
5. ImageGen 输出右下角带 `AI生成 WORKBUDDY` 水印，喂生成端前必须克隆背景覆盖：
   本轮区域 x≥895, y≥958（1024²），取 x-135 同宽背景列克隆，见 `.work/genref_2026-11-28/run_gen3d.py` 同目录产物。

## 生成参数与产物

- 接口：`buddy-multimodal-generation.py 3d --image-base64 <新图> --model 3.0 --generate-type Normal --enable-pbr --face-count 60000`
  （base64 95 万字符，命令行装不下 → `run_gen3d.py` 用 `runpy` 进程内注入 `sys.argv`，token 走环境变量）
- job `1518276746658480128`，2 分 5 秒 DONE，消耗 40 积分（FaceCount 10 + Normal 20 + PBR 10）
- 产物目录：`千恋万花-鞍马小春/.work/genref_2026-11-28/`
  - `koharu_ref_Tpose_2D_clean.png`（干净参考图）
  - `koharu_refit_v1.glb` / `koharu_refit_v1.zip` / `unpacked/*.obj`（新模型）
  - `gate_new.json`、`newortho_left.png`、`newhand2_front.png`（体检证据）

## 新旧对比（同口径）

| 指标 | 旧底模 `鞍马小春-和服.obj` | 新模型 `koharu_refit_v1` | 结论 |
|---|---|---|---|
| 顶点 / 三角面 | 29,923 / 59,906 | 29,912 / 59,968 | 同档 |
| 连通块 / 边界边 / 非流形 | 2 / 0 / 0 | **1 / 0 / 0** | 更干净 |
| UV | 42,633 | 43,137 | 同档 |
| PBR | 4 张真图 | 4 张真图 | 都在 |
| **指尖两端 6cm 顶点数** | **229 / 239** | **467 / 539** | **≈2.2×，五指成形** |
| 手指网格 | 无指球桩、手指骨零权重（`docs/603`） | 五指清晰分开（灰模特写 + 正视图双证） | **缺件修复** |
| 眼窝 | 空洞（贴图面片） | 有球形眼球结构 | **改善** |
| 发丝 | 缺、背面发白 | 独立发丝实体、侧后视有层次 | **改善** |
| GLB 结构闸门 | — | PASS（`glb/glb_gate.py`） | 可进绑骨链 |

## 待拍板：要不要重跑绑定链

补件是真收益，但按 `docs/603` §白模回 Tripo 对照实验第 3 条：**重生成几乎必然改拓扑 → 权重/动画全废，得重绑**。
实测佐证：旧底模连通块 2（99.7% + 81 点小块），新模型 1 块——拓扑确实变了，不能把旧权重拷过来。

重跑代价：Rigify 摆位 → heat 权重 → 形变闸门 → idle/walk 动画（IK_FK=1.0）→ PBR 直用 → 出库 `deliver --poses`。
小春旧版 v1→v2 已有成熟脚本（`.work/rig_koharu_v2.py` / `anim_koharu.py` / `pbr_koharu.py`），
新件同为单图 Normal+PBR、bbox 相近（新 x 宽 0.924m vs 旧 0.684m——**臂展不同，摆位必须重新量，不能直接套旧坐标**）。

**未拍板前不动存量交付件**：`绑定成品/koharu_animated.*` 与 `asset.json` 保持原样。
