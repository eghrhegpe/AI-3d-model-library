# G2 贴图 · 网页 UV与拆件（G2 拆分→补全）：两条互斥路线，贴图是共同下游

## 这张卡解决什么

这一步不是一条「UV 然后贴图」的单线，而是**两条互斥的前置路线，贴图是共同下游**：

```
G1 出口体检过的白模（本地 g1gate 过闸 + 同件归档 + 局部重试决定）
  │
  ├─ A 整模 / 单网格
  │    网页 UV─ Save ─ 导出 UV-only 件 ─ 本地 uv_peek/glb_uv_peek 过闸
  │         │  不过 → 回网页 Retry（仍在 UV 阶段）
  │         └─ 过
  │    网页贴图 / PBR（G2 网页贴图）─ 导出 ─ 本地复读 → G2 本地精修（G2 本地修补）
  │
  └─ B 拆分 / 多部件
       拆分→补全（G2 拆分→补全：Segment + Fill Parts，部件清单/封闭检查）
       → 网页贴图 / PBR（G2 网页贴图；单文件多 part：贴图给每件出 UV）─ 导出 ─ 本地复读 → G2 本地精修（G2 本地修补）
```

**为什么 A 要分段**：本地 UV 验收工具只吃**已下载的文件**。UV 和贴图写在同一张卡里，用户 Save 后
很容易被一句「继续生成 PBR」带走，UV 件从不落盘 → 布局错了没有任何本地读数拦截，贴图出来才发现串色，
UV Retry 窗口已关、积分已烧。

**为什么 B 里有一支直接贴图**：2026-12-02 实测的形态是「**一个模型内部装多个 part**」——
这种整体点 Smart UV 时入口不可用/易灰（[docs/730](../../../../docs/_archive/2026-12-07-hair_uv_and_springbone.md)）。
这类件走贴图模块：莲 103 件实测，贴图件 **103/103 件带 UV**、6,569 个 UV 岛、103 张图（[docs/700](../../../../docs/_archive/700-lian_triangle_pipeline_review_2026-11-28.md)）——
UV 由贴图模块逐件生成，UV 接缝质量按单件计。

**形态差别（2026-12-06 补）**：把件**导出成 N 个独立文件、每件一个网格**之后，上传形态就是单网格，
每件按单网格规则走：带原生 UV（`grep -c "^vt "` >0）的直接进网页贴图，没有 UV 的先走网页 UV。
判据取**上传时的文件形态**（几个文件、每文件几个网格）。

## 两条路线

| 路线 | 卡 | 前置 | 出口 |
|---|---|---|---|
| **A 整模** | [g2-smart-uv](g2-smart-uv.md) → [g2-texture-first](g2-texture-first.md) | 单网格；白模出口硬闸 5 条 | UV 读数过闸 + UV 件落盘 → 贴图落盘 |
| **B 拆分** | [g2-cloud-split](g2-cloud-split.md) → [g2-texture-first](g2-texture-first.md) | 部件清单/边界/封闭检查过 | 贴图落盘；**不要求 UV 读数** |

共用：[export-naming](export-naming.md)（归档命名四同步）。
上游：[g1-white-model-check](g1-white-model-check.md)（白模出口硬闸）。
本地精修 / 图集 / 反投 / 减面：[g2-texture-patch](g2-texture-patch.md)。

## 三道硬闸（违反即停）

1. **白模 → 任一路线**：送网页的版本必须**本地落盘 + 同件 `run.py g1gate` 读数过闸 + 原始件归档 + 局部重试决定已做**。
   网页历史里「看着像」不算；测过的字节才算。第 0 条（自带 UV+PBR 短路）在分支决定前先判，见 [g1-white-model-check](g1-white-model-check.md) §出口硬闸。
2. **A 整模 UV → 贴图**：UV Save 后必须**先导出 UV-only 件**并跑 `uv_peek` / `glb_uv_peek`；
   没有读数 → Texture / PBR 入口不开放；不过 → 回 Retry。详见 [g2-smart-uv](g2-smart-uv.md) §口径句。
3. **B 拆分 → 贴图**：单文件多 part 的件直接进贴图（Smart UV 入口对该形态不可用，实测见 docs/730；贴图会给每件出 UV，见 docs/700）；
   N 个独立单网格件按单网格规则走（带原生 UV 的直接进网页贴图 G2 网页贴图）。
   只有要「整模单图集 UV」时才在 DCC 合并回整模、重走 G1 出口体检→网页 UV——这是例外，不是默认。

## 对用户怎么说（口径句，措辞按 [voice](voice.md)）

- A 线：在收到 UV-only 导出件并跑出读数之前，回话只到「先导出 UV-only 件，我跑完读数再贴图」。
- A 线：用户只发了 uv-layout 截图时，直说「截图里没有 UV 坐标，不能当验收，麻烦导出模型我来跑读数」。
- B 线：拆分件可以直接进贴图——多部件模型在网页版拿不到整体 UV，没有「先展 UV」这一步。
- B 线：如果贴图页面要求 UV，按页面逐部件的提示处理；整模 Smart UV 只给单网格件用。

## 原长卡内容去哪了

| 原节 | 现在位置 |
|---|---|
| 上游/下游/旁路 | 本页 + 两张卡开头 |
| AI×用户分工 | 按段拆进 [g2-smart-uv](g2-smart-uv.md) / [g2-texture-first](g2-texture-first.md) |
| 硬前提 | 按段拆；UV 级在 UV 卡，贴图级在贴图卡 |
| 逐步操作 | 按段拆 |
| 多版 UV 包对比 / 截图回复口径 | [g2-smart-uv](g2-smart-uv.md) |
| 下载归档命名闸门 | [export-naming](export-naming.md) |
| 局部重试窗口与四次实验 | 证据下沉 [docs/729](../../../../docs/_archive/729-local_retry_evidence_2026-12-02.md)；操作决定在 [g1-white-model-check](g1-white-model-check.md) |
| 分辨率决策 / Remove Lighting / 成本 / 官方来源 | [g2-texture-first](g2-texture-first.md) |
| 拆分件与 UV 的关系 | [docs/730](../../../../docs/_archive/2026-12-07-hair_uv_and_springbone.md) + [g2-cloud-split](g2-cloud-split.md) |

## 编号说明

阶段口径（ADR-007）：**G2 贴图内的网页 UV（整模 UV，G2 网页 UV）与拆分→补全（云端拆件，G2 拆分→补全）是同级二选一**，贴图 `G2 网页贴图/本地修补` 是两条分支的共同下游。
本地精修、图集、反投、减面仍回 G2 本地精修（`docs/204` §一）。
