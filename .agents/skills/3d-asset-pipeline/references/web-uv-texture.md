# S3.5 · 网页 UV / 贴图：两条路线（整模 UV / 拆分件直接贴图）

## 这张卡解决什么

S3.5 不是一条「UV 然后贴图」的单线，而是**两条互斥的前置路线，贴图是共同下游**：

```
S3 白模（本地 s3gate 过闸 + 同件归档 + 局部重试决定）
  │
  ├─ A 整模 / 单网格
  │    S4a 展 UV ─ Save ─ 导出 UV-only 件 ─ 本地 uv_peek/glb_uv_peek 过闸
  │         │  不过 → 回网页 Retry（仍在 UV 阶段）
  │         └─ 过
  │    S5a 贴图 / PBR ─ 导出 ─ 本地复读 → S5
  │
  └─ B 拆分 / 多部件
       S4b Segment + Fill Parts（部件清单/封闭检查）
       → S5a 贴图 / PBR（直接贴，不展 UV）─ 导出 ─ 本地复读 → S5
```

**为什么 A 要分段**：本地 UV 验收工具只吃**已下载的文件**。UV 和贴图写在同一张卡里，用户 Save 后
很容易被一句「继续生成 PBR」带走，UV 件从不落盘 → 布局错了没有任何本地读数拦截，贴图出来才发现串色，
UV Retry 窗口已关、积分已烧。

**为什么 B 不走 UV**：网页版 Smart UV 面向单网格；模型拆成多部件后 UV 入口不可用/易灰
（用户 2026-12-02 实测，[docs/730](../../../../docs/730-split_skip_uv_2026-12-02.md)）。
拆分件直接贴图；部件拆分本身已提供「连通域 chart 分解」的部分效果，但不是 UV 坐标/打包。

## 两条路线

| 路线 | 卡 | 前置 | 出口 |
|---|---|---|---|
| **A 整模** | [s4a-smart-uv](s4a-smart-uv.md) → [s5a-texture-first](s5a-texture-first.md) | 单网格；白模出口硬闸 5 条 | UV 读数过闸 + UV 件落盘 → 贴图落盘 |
| **B 拆分** | [s4b-cloud-split](s4b-cloud-split.md) → [s5a-texture-first](s5a-texture-first.md) | 部件清单/边界/封闭检查过 | 贴图落盘；**不要求 UV 读数** |

共用：[s3.5-export-naming](s3.5-export-naming.md)（归档命名四同步）。
上游：[s3-white-model-check](s3-white-model-check.md)（白模出口硬闸）。
本地精修 / 图集 / 反投 / 减面：[s5b-texture-patch](s5b-texture-patch.md)。

## 三道硬闸（违反即停）

1. **白模 → 任一路线**：送网页的版本必须**本地落盘 + 同件 `run.py s3gate` 读数过闸 + 原始件归档 + 局部重试决定已做**。
   网页历史里「看着像」不算；测过的字节才算。第 0 条（自带 UV+PBR 短路）在分支决定前先判，见 [s3-white-model-check](s3-white-model-check.md) §出口硬闸。
2. **A 整模 UV → 贴图**：UV Save 后必须**先导出 UV-only 件**并跑 `uv_peek` / `glb_uv_peek`；
   没有读数 → 禁止点 Texture / PBR；不过 → 回 Retry。详见 [s4a-smart-uv](s4a-smart-uv.md) §禁止句。
3. **B 拆分 → 贴图**：不要给多部件模型展 Smart UV（入口不可用/易灰，docs/730）；拆分补全后直接贴图。
   只有要「整模单图集 UV」时才在 DCC 合并回整模、重走 S3a→S4a——这是例外，不是默认。

## AI 说话红线

- A：收到 UV-only 落盘件并跑出读数**之前**，不得说「可以继续生成贴图 / PBR / 直接出图」。
- A：用户只发 uv-layout 截图 → 截图无 UV 坐标，不能当验收；请用户导出模型。
- B：**不要**让用户「先展个 UV 再过闸」——多部件模型网页版不给 UV；直接按 S4b 完成件进贴图。
- B：若贴图模块页面要求 UV，按页面的逐部件提示处理，不要回到整模 Smart UV 重走一遍。

## 原长卡内容去哪了

| 原节 | 现在位置 |
|---|---|
| 上游/下游/禁止旁路 | 本页 + 两张卡开头 |
| AI×用户分工 | 按段拆进 [s4a-smart-uv](s4a-smart-uv.md) / [s5a-texture-first](s5a-texture-first.md) |
| 硬前提 | 按段拆；UV 级在 UV 卡，贴图级在贴图卡 |
| 逐步操作 | 按段拆 |
| 多版 UV 包对比 / 截图回复口径 | [s4a-smart-uv](s4a-smart-uv.md) |
| 下载归档命名闸门 | [s3.5-export-naming](s3.5-export-naming.md) |
| 局部重试窗口与四次实验 | 证据下沉 [docs/729](../../../../docs/729-local_retry_evidence_2026-12-02.md)；操作决定在 [s3-white-model-check](s3-white-model-check.md) |
| 分辨率决策 / Remove Lighting / 成本 / 官方来源 | [s5a-texture-first](s5a-texture-first.md) |
| 拆分件与 UV 的关系 | [docs/730](../../../../docs/730-split_skip_uv_2026-12-02.md) + [s4b-cloud-split](s4b-cloud-split.md) |

## 编号说明

项目不重排 S0–S6：S3.5 仍是 S3 与 S4 之间的桥，内部再分 **a 展 UV（仅整模）/ b 出贴图（两路共用）**。
本地精修、图集、反投、减面仍回 S5（`docs/204` §一）。
