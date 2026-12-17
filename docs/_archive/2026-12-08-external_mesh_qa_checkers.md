# 2026-12-08 · 外部网格 QA 检查器对照：同类的边界、精度与落地形态

> 一句话：行业工具的判别力同样卡在"代理统计"的精度天花板上，真正的差距在落地形态——范围声明、CI/DCC 必经路径、warning 必须处置的闭环；本文把这些自陈边界与读数摘出来，作为 s3gate 改造的外部参照。
> 服役：证据
> 来源：2026-12-08 本机联网检索（npm / PyPI / arXiv / 官方文档 / 社区帖），链接逐条落表；名字对不上的三条单列 §五
> 状态：2026-12-08 建；只做对照与算法索引，不改任何判据；未进 `_archive/INDEX.md`，索引待 `table --write`

## 一、结论（三条）

1. **代理统计的精度天花板是行业共性，不是本项目独有。** 官方工具为"跑得动"被迫标注 SLOW，商业工具直接声明不查 UV/法线/材质，检测器只能输出计数。
2. **差距在落地形态，不在判别力。** 强制门禁、warning 处置闭环、"不可自动化项"人工清单——这三件把不完美的检测器变成可用的闸；`s3gate` 缺的正是这三件。
3. **可迁移的算法点有五个**（见 §六），都不需要新判据体系，只需把已有读数接到必经路径上。

## 二、逐项对照

| 工具 | 查什么 | 自陈边界 / 代价 | 读数与算法 | 出处 |
|---|---|---|---|---|
| Khronos glTF Asset Auditor | 文件大小、三角数、材质数、节点/网格/图元数、倒角边、**非流形边**、UV 0-1、UV 反向、**UV 重叠**、**UV gutter 宽度**、texel density | 非流形边与 UV 重叠/gutter 标 **SLOW**：glTF 只存独立三角形，共享边必须逐顶点比 XYZ/UV 重建；两次计算各 ~O(n log n)，全跑可>1 分钟（不跑时<5s） | 阈值写在 requirements JSON；结果三态 Pass/Fail/Not Tested | <https://www.npmjs.com/package/@khronosgroup/gltf-asset-auditor> |
| glTF Validator（Khronos 官方） | 只查规范一致性（accessor/buffer/材质/动画/skin） | 规范正确 ≠ 几何可用：4 个几何差异极大的 GLB 全部 0 error | 逐条 spec 规则 + JSON 报告 | <https://github.khronos.org/glTF-Validator/>、<https://bananaproai.hashnode.dev/validate-ai-generated-glb-files-in-ci> |
| MeshContract | `max_triangles` / `max_vertices` / `allow_ngons` / 包围盒三轴 | 文档明写：**当前不验证 UV、纹理、材质、法线、命名或碰撞网格** | YAML 契约 + CI 退出码 0/1/2 + JSON | <https://pypi.org/project/meshcontract/> |
| 3D-DefectBench 探针族（论文） | 尺寸/边界边/边界环/绕向/非流形/自交/隐藏面/薄壁/粗糙度 | 678 个 GLB 里 **98.4% 本来就 watertight**；watertight 单指标不可靠 | 注入孔洞与漂浮件：AUROC 1.000，阈值 0 时 sens/spec 1.00；自交 specificity 0.79、隐藏面 0.58、薄壁 0.27；30 探针分类器 macro MCC **0.272** | <https://arxiv.org/abs/2607.10826>、<https://www.preprints.org/manuscript/202609.2626> |
| VLM 评判协议（论文） | 24 视角固定渲染 + 双 VLM 家族 + 位置偏置校正 | 几何有效性对"感知质量"只有 **0.62**（目标 0.75），render-CLIP **0.48**（等于随机） | 建议：**不要把几何/CLIP 代理当优化目标**；代理只在"缺陷肉眼可见"的对照上高于随机 | <https://arxiv.org/abs/2606.18451v1> |
| Unreal Data Validation | 命名约定、预算、依赖环、自定义规则 | 默认只跑 C++ 规则；需要扩展才能跑 Blueprint/Python | **资产保存时自动跑 + `-run=DataValidation` 命令行进 CIS** | <https://dev.epicgames.com/documentation/en-us/unreal-engine/data-validation-in-unreal-engine/> |
| Blender Asset Preflight（商业 addon） | 30+ 检查：缺图/空材质槽/命名/负缩放/n-gon/非流形/退化/watertight/三角与材质预算/纹理尺寸/引用 | 自陈"不是外部认证系统"，"没有假的绿色认证按钮"；扫描不改资产，修复要显式确认 | 12+ 工作流 profile（Unity/Unreal/Godot/3D Print/Marketplace） | <https://blenderartists.org/t/blender-asset-preflight-pro-scan-for-unreal-unity-godot-zbrush-3d-print-marketplace-issues/1650764> |
| ellmos Blender Use（MCP，MIT） | FBX 回导后的网格数/材质数/命名前缀；另四视图查未应用旋转、漂浮件、枢轴出界 | 只做结构性回导校验，不能判"看起来对不对" | headless 一次跑、JSON、**GitHub Actions PR 闸** | <https://www.npmjs.com/package/ellmos-blender-use-mcp> |
| Maya qualityAssurance（开源） | 空网格、lamina、锁定法线、n-gon、重叠面、零面积面 | 每类检查独立开关，修复动作写进类文档（锁法线来自 CAD，需人工确认） | 按检查类名组织，便于"关掉某些项" | <https://robertjoosten.github.io/maya-quality-assurance/qualityAssurance.checks.geometry.html> |
| MeshInspector Mesh Healer | 断开件、孔洞、自交、翻法线、零面积三角、小隧道 | 小件默认按"面积 <0.2% 网格面积"；**大孔故意不填**（可能是设计开口） | 计数 + Local/Auto Repair 两档；修复顺序固定 | <https://meshinspector.com/knowledge-base/mesh-repair/mesh-healer-guide-a-comprehensive-tutorial-for-effective-3d-model-inspection-and-repair/> |

## 三、行业共有的四类"抓不到"

1. **面桥 / 内部镂空**：watertight 照样通过；有实测夹具 watertight=True 但 25% 面是隐藏面。
2. **"小 = 垃圾"**：面积/周长的相对阈值是代理，有意的小件（挂件、柏树一类道具）会被误杀；所以成熟工具把"大孔/大件"留给人。
3. **"计数不是位置"**：错误报告说得出"有 42 个碎壳"，说不出"在左袖口内侧"；Tech-Artists 的同类抱怨是"导出器的错误既不指出对象，也不指出位置"。
4. **语义与感知**：连 VLM 评判都低于人类标注者；纹理一致性在噪声标签上骤降——所以视觉质量仍要人签字。

## 四、对 `s3gate` 的四条落地（按收益排序）

1. **冻结 + 接进 `deliver`**：把 `checks.s3gate` 变成交付前必填；`S3GATE_NOT_FROZEN` 由黄转硬（或至少签核）。当前 5 件 U2+ 资产全缺。
2. **warning 必须显式处置**：`PASS_WITH_LIMITS` 的每条提醒要"修复"或"接受并写理由"，不能静默略过——这是行业共识里最便宜的一条。
3. **列出"不可自动化项"清单**：面桥、缺件/缺指头、镜像朝向、空壳眼、感知质量——写进人工复核 checklist 并留签字，而不是假装它们已被闸覆盖。
4. **代理统计只做预警**：锐器留给量级（面数、壳数、焊不动）；岛数、边界占比、体积符号降为"高召回低精度"预警。

> 躯干带横向比值：补到第二、三个正样本前不进闸；按论文口径，它大概率也只能做辅助列。

## 五、名字对不上 / 未溯源（三条）

- **geomcheck**（radio 1 条非流形、bust 2 条非流形、180 面柏树被误杀）：未检索到同名 3D 资产工具；同类实测可由 MeshInspector 的小件阈值与 3D-DefectBench 的 floaters 读数替代。
- **"Blender Asset QA"**：未检索到同名项目；最接近的两个真实件是 Asset Preflight（商业 addon）与 ellmos Blender Use（MCP/CI）。"Roblox 档 ≤20k tris"未在官方文档核实，暂不作为引用。
- **asset-gatekeeper**：未检索到同名 3D 工具；同等机制的真实证据是 Unreal Data Validation（保存即跑 + CIS 命令行）与 p4pilot 的 P4 提交集成。
- **"counts are not positions"** 原句：polycount/tech-artists 未命中原文；同义证据取 2012 年 geometry hash 帖（"neither the objects which caused the problem nor the physical location"）。

## 六、可拉取的算法点（五个）

1. **共享边重建**：glTF/独立三角形格式下按顶点 XYZ（或 UV）做键匹配，O(n log n)；这是所有非流形/边界判据的前置。
2. **UV 重叠 + gutter 栅格**：按目标分辨率（256/512/1024/2048/4096）换算最小 padding 像素，取最严的一档。
3. **小连通分量**：面积 + 周长双阈值，`面积 < 0.2%` 判小件、大孔/大件保留；删除只删面、不并点（与本仓 `1137` 口径同构）。
4. **探针族阈值表**：自交/隐藏面/薄壁的 specificity 分别为 0.79 / 0.58 / 0.27——用来定"预警还是硬闸"，而不是拍脑袋。
5. **VLM 评判**：24 视角固定机位 + 双家族 + 两次呈现顺序只留一致判词；作为"感知质量"的参考尺，不做优化目标。
