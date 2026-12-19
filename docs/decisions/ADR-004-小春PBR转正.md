# ADR-004 · 小春：PBR 版是否转正为主指针

| 项 | 值 |
|---|---|
| 状态 | **待拍板** |
| 类别 | 逐资产指针取舍 |
| 出处 | `千恋万花-鞍马小春/说明.md` §阶段指针（2026-11-28 S5 PBR 直用已验证）、`602` 关联 |

## 背景

- 小春当前指针：`绑定成品/koharu_sym_animated.*`（59,968 面 / 73 骨，PASS_WITH_LIMITS）。
- PBR 直用路线**已验证**（`.work/pbr_koharu.py` → `绑定成品/koharu_textured_pbr.*`）：
  原始模型自带真图（basecolor 4096²、95% 非白、771 独立色；metallic / roughness / normal 各一张，
  **4 张非占位**），直接接进 body 材质 Principled BSDF 导 GLB ——
  **零投影、零立绘、零碎岛**，花纹像素级，动画随蒙皮顶点走不撕裂。
- 这是 `docs/602` 论证的**唯一可行贴图路线**在小春身上的实证：贴图由生成端给，
  本地投影/反投四条路线全灭（碎岛马赛克，见 `602` 第三轮）。

## 选项

| | 方案 | 说明 |
|---|---|---|
| **A** | 转正：指针翻到 `koharu_textured_pbr.*` | 交付件带真贴图，观感与引擎表现直接可用 |
| **B** | 不翻：PBR 版留档，指针继续指动画版 | 指针稳定，但交付件观感是灰模 |
| **C** | 翻指针 + 把「自带 PBR」写成资产级结论 | A + 把「有 UV + PBR 就直接用，别走投影链」写进 AGENTS 贴图入口（该条已在 AGENTS 里，但可点名小春为样板） |

## 影响面

- A/B 都不需要重新绑骨或重做动画——**只改指针 + 重新固化**。
- 转正后 `known_limits` 需要重写：原条目里与「无贴图/灰材质」相关的限制作废，
  贴图侧的限制（若有）才保留。

## 验收口径（转正后必跑）

1. `python _rigcheck\glb/glb_gate.py 绑定成品/koharu_textured_pbr.glb --out ...`（纯 Python，别走 blender）
2. `python _rigcheck\glb/glb_probe.py --glb 绑定成品/koharu_textured_pbr.glb --out ... --poses`
   —— 形变数字应与 `koharu_sym_animated` 一致（只换贴图，不动骨与权重）
3. `python _rigcheck\run.py shots --glb 绑定成品/koharu_textured_pbr.glb` —— 目检贴图随蒙皮无撕裂
4. `tools/asset/manifest.py --gate/--probe/--anim --note ...` 固化（`--gate` **必须指向新文件的读数**，
   否则 geometry/rig/glb_gate 三段会静默消失，AGENTS 出库路径节）

## 待决

转不转？转的话 `known_limits` 是否整体重写（重跑 deliver 会洗掉，需 `--note` 带回）。

## 相关

`602-luhua_texture_trials_2026-11-28.md`（四条取色路线全灭）、`603`（缺件台账）、
`115` / `116`（生成端贴图直用路线）。
