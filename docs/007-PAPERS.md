# papers — 参考文献清单（PDF 在 `_rigcheck/papers/`）

> 一句话：论文怎么读、读哪几篇、为什么论文给不了 gate 答案
> 服役：现役
> 来源：本机读 PDF
> 状态：11-28 迁入

PDF 本体放在 `..\_rigcheck\papers\`（二进制，跟着工具目录走），**清单和读法在本文**（经验类文档一律进 `docs/`）。
这里只记「哪篇对应哪条判据」，不复述论文内容。

## 已下载（真 PDF，已验证 %PDF 头）

| 文件 | 论文 | 来源 | 对应 _rigcheck 哪条判据 |
|---|---|---|---|
| `RigNet.pdf` | RigNet: Neural Rigging for Articulated Characters (SIGGRAPH 2020) | arxiv 2005.00559 | 「骨骼绑定纯算法」的当代标杆；端到端预测骨架+权重 |
| `HeatMethod_Crane2013.pdf` | The Heat Method for Distance Computation (CACM 2013) | CMU Crane 主页 | `probe_deform` 骨轴取样量「到网格表面距离」要上 geodesic 就是这条路 |
| `PhysSkinPlus_NeuralSkinning_2026.pdf` | PhysSkin++: Generalizable Self-Supervised Neural Skinning (2026) | arxiv 2610.26067 | 神经蒙皮现役；正面对比纯算法权重 vs 手调权重 |
| `SelfPenetrationRepair_Skinned_2026.pdf` | Real-Time Self-Penetration Repair for Skinned Characters (2026) | arxiv 2611.09693 | 你 README 解读注意 #4「探针只量边长不量自穿插」— 这篇就是补自穿插的 |
| `SkinnedMotionRetargeting_ArtifactPrior_SIGGRAPHAsia2026.pdf` | Skinned Motion Retargeting via Artifact-driven Kinematic Prior Refinement (SIGGRAPH Asia 2026) | arxiv 2609.06517 | 直接以「artifact 驱动」修动作，对应你 anim_probe 报的超线动作 |

## 云端另有 6 篇（2026-12-06 拉，HTML 全文）

`_rigcheck/papers/` 下存的是 arXiv LaTeXML 的 **HTML 全文**（PDF 在 18 KB/s 的链路上拉不动；
`papers/*.html` 与 `*.pdf` 一样不进仓）。清单、算力门槛与「本机能不能跑」的逐篇判词见
`docs/1060-papers_and_feasibility_2026-12-06.md`：PartField / Robust Biharmonic / RigAnything /
UniRig / ASMR / SkinTokens。GVB（Geodesic Voxel Binding）仍缺——Semantic Scholar 标 CLOSED，
同作者 TVCG 版预印本域名已失效。

## 没下到（ACM 付费墙，开放版不存在）

- **Pinocchio**（Baran & Popović, SIGGRAPH 2007）DOI `10.1145/1276377.1276467`。
  自动算权重 + 骨架嵌入开山作。MIT/Stanford/Princeton/Toronto/CMU/GaTech/Columbia 镜像全 404/403；
  Semantic Scholar 没收录，OpenAlex 无开放 PDF。要读走 ACM DL 或 Google Scholar 找作者主页副本。
- **Dual Quaternion Skinning**（Kavan et al., I3D 2008）DOI `10.1145/344779.344862`（crossref 查到的近似 DOI）。
  LBS 拉爆的替代方案奠基作。Toronto/Chalmers/Utah/TUDelft 镜像全 404。

## 怎么用（对你那句话「骨骼绑定纯算法你打不过」）

这 5 篇不是拿来「打过」算法，是拿来**验证你的闸门**：

1. RigNet / PhysSkin++ 证明：算法能算出「合理的权重」，但算不出「你 0.9% gate 之下过不过」。
   gate 是美术取舍，算法不背这口锅。
2. 丛雨 Wave 973 mm 那条：算法只会告诉你「手骨带 1.8 万顶点」，修法（判头骨还是胸骨）是美术决策。
3. SelfPenetrationRepair 那篇正好补你探针的盲区（自穿插）—— 想加强闸门可以从这篇下手。

原始探针读数在 `_rigcheck/reports/`，每资产权威状态在成品区 `rigcheck-dist/<资产>/asset.json`（`docs/740`）。

## 其他环节的论文侧

本文档只管「绑骨」环节的 5 篇 PDF。全流程各环节（生成侧 / 表情物理重定向 / 质检交付）
的论文 landscape 见 `docs/741`；UV 生成专题见 `docs/727`；自动绑定调研范式见 `docs/185`。
