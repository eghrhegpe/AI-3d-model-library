# 未绑定网格立骨与 PMX 参照骨架合卷（1200–1202，2026-12-10）

> 一句话：无骨架可从零立 biped 19 骨但有五个坑；PMX 当参照只可作躯干+腿模板，同角色最稳但权重更硬。
> 服役：证据
> 来源：1200–1202 共 3 篇；原件已入 `_archive/` 保号。
> 状态：2026-12-10 落地；`pmx_fit` 已实测 11 个 PMX / 6 件千恋万花网格 + 丛雨 3 参照 × 3 网格；`--emit-joints` 接 `rig_stub` 为下一步（下一步）。

## 一、三件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1200 | 未绑定网格抓取与基线骨架 | `tools/asset/source_scan.py` 扫 `rigcheck-assets/ .work/ upstream/` 232 个源（obj 132/fbx 67/glb 33），解析 232/0 失败；flag：OPEN_SHELL 121、NO_UV 91、NO_SKIN 31、NO_MTL 16；`rig/rig_stub.py` 从网格量关节（颈=0.72–0.90H 最窄层、裆=两腿分开最上稳定层、膝=0.22–0.34H 最鼓层、臂=横向分箱），`DEF-*` 骨名可接 `vrm_inject/chain_bones/bind_gate`；芳乃 19 骨实测 H 992.2、裆 509.9、颈 803.1、膝 252.0、踝 78.3 |
| 1200 | 五个坑与形变读数 | ①飞点（4 个 ±1000 角点使 H=2000）→ z 0.2–99.8% 分位后 992mm；②轴序/T-pose（手臂沿 Y 张、人朝 ±X）→ 0.66–0.82H 带找左右轴，宽>0.45H 记 ARMS_OUT 改用横向分箱；③开壳上 bone heat 只回 warning、19 组 0 权重点→按实际 weighed 顶点判空骨，覆盖<50% 记 BONE_HEAT_FAILED 退回距离权重（139,800 赋值/34,950 顶点）；④裙摆吸走膝/裆（膝从 0.25H 跳到 0.45H）→ 按本层比例 + 连续 2/3 层稳定 + 膝带 0.22–0.34H + 两侧差>0.04H 镜像；⑤骨局部 Y 沿骨长（转 Y 45° 只 60.9mm，X 45° 331.1mm）→ 读形变必须报轴；p50 恒 0，看 `位移>4mm 占比` 与 max（thigh.L X 45° max 331.1mm/33.4%、upper_arm.L Z 60° 193.4mm/9.0%）；库内全 ACG 无医学件，chain 只是通用兜底 |
| 1201 | PMX 跨角色契合度 | 库内 11 个 PMX 无千恋万花原版；参照质量：芭芭拉 273 骨/单骨 25.7%（有平滑）/T-pose，凌波 410 骨/单骨 88.3% 硬权重/A-pose；`pmx_fit` 口径 FIT≤2%H/NEAR 2–5%H/OFF>5%H，身高归一+躯干带中位对齐+朝向四档择优；6 件合计芭芭拉 mean 2.08%H（FIT 84-114）优于凌波 4.31%H（39-114）；分骨：中轴+腿+肩 0.3–2.4%H 可当模板（颈 0.59/头 0.60/胫 0.75/足 0.90），手臂越末端越差（前臂 3、手 7.5–9%H，臂展比导致）；凌波小腿足 5.3–5.7%H 是系统性偏差；口径：PMX 的 Y 才是上、对齐不用 bbox 中心（刀/长发带偏，2.75→2.08%H）、`inside` 只参考、跨生成器只比 `%H`、必须报 yaw（六件 0/90/180/270 都出现） |
| 1202 | 丛雨两副原版 PMX | 结构：芭芭拉 273 骨/单骨 25.7%/BDEF4 15,299/表情 70；RiceTan90 552 骨/24.4%/16,372/**292 表情**；月鸢 534 骨/36.8%/2,629/22 表情（三者无 SDEF/QDEF）；契合：月鸢校服 v4 **0.72%H/19-19**、最坏 2.86/1.71/2.91%H；Rice 校服 v1 手 5.24%H；主因是 bind pose 同姿（月鸢 T-pose 对齐 tripo；Rice A-pose 30–40° 手臂必偏）；结论：骨位参照用月鸢（T-pose，肘膝先 `blend_band` 再 `weight_prune4`），权重分布参照用 Rice（≈芭芭拉但 A-pose）；下一步 `pmx_fit --emit-joints` 喂 `rig_stub` |

## 二、验证与遗留

- 复现：`tools/asset/source_scan.py`；`rig/rig_stub.py --preset auto|biped|chain --weight none|auto|nearest`；`pmx/pmx_peek.py --tex --json`；`pmx/pmx_fit.py <ref.pmx> <target.obj> --json`。
- 遗留：biped 19 骨为直链、无 twist、标 `stub: true` 不宣称 humanoid 合规；器官正确骨轴需资产自定义（库内无医学件）；PMX 手臂段跨角色 7–12%H 偏大，建议躯干+腿取 PMX、手臂用 `rig_stub` 列追踪；两副丛雨 PMX 无 SDEF/QDEF；「与原版对齐」需原版 PMX 或设定三视图量测，库内没有。

## 三、原件索引（`_archive/`，保号留档）

- [1200-未绑定网格抓取与基线骨架.md](_archive/1200-未绑定网格抓取与基线骨架.md)
- [1201-PMX参照骨架契合度.md](_archive/1201-PMX参照骨架契合度.md)
- [1202-丛雨双风格PMX参照.md](_archive/1202-丛雨双风格PMX参照.md)
