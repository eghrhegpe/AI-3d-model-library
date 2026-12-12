# 112 — 权威基线 Seed-san 实测 + Tripo 自带绑定的探针判词

> 一句话：权威形变基线 Seed-san（探针口径被校准）+ Tripo 自带绑定判词
> 服役：现役
> 来源：本机实跑（Blender 5.2）
> 状态：11-28

- **日期**：2026-11-28
- **背景**：莲走「Tripo 三角面 → 部件拆分 → 逐件贴图」重生成，产物 `_带动作.glb` 自带 42 骨 + 3 条动画。
  用户问「绑权重会不会对着错误的数据狂奔，有没有权威模型做参考」→ 引入 VRM 联盟官方 CC0 样本
  **Seed-san** 作形变闸门基线，与 Tripo 自带绑定同口径实测对比。

## 样本

| | 来源 | 许可 | 骨 |
|---|---|---|---|
| Seed-san | `vrm-c/vrm-specification` 官方样本（`samples/Seed-san/vrm/Seed-san.vrm`） | **CC0** | 主皮肤 80 骨：全手指链 ×2、头发/裙摆/绳索弹簧链、Rigify 风格命名（thigh.L/shin.L/chest） |
| 莲带动作 | WorkBuddy/Tripo 直出 | — | 42 骨：UE 风格 twist 命名，无手指无表情骨 |

落盘：`_rigcheck/reference/Seed-san.vrm`。结构闸门 `glb/glb_gate.py` → **PASS**。

## 探针对比（`glb/glb_probe.py --poses`，同一探针同一口径）

读数：`_rigcheck/reports/seedsan_baseline_probe.json`（按 docs/219 料不进库已出库、不再在库；可重跑复核：`blender -b --factory-startup --python _rigcheck\glb/glb_probe.py -- --glb _rigcheck\reference\Seed-san.vrm --out <out.json> --poses`）、`lian_tri_anim_probe_v2.json`。

| 指标 | Seed-san（1.58 m，gate 14.2 mm） | 莲 Tripo（1.0 m，gate 9.0 mm） |
|---|---|---|
| 单骨姿态超线率 | 119/792 = **15%** | 202/252 = **80%** |
| 最坏单骨 | 85 mm（toe.L） | **700 mm（Root）** |
| 最坏超线边数 | 310 条（chest） | 869 条（CalfTwist01） |
| walk 复合 | 63 mm / 258 条 | 176 mm / 2,230 条 |
| knee_bend 复合 | 已跑（shin 命中） | 160 mm / 2,012 条 |

Seed-san 落在 `001` 商用基线（最坏几十–四百 mm / 141–355 条）内 → **探针与口径被权威样本校准为可信**。
Tripo 绑定最坏 mm 差 8×、超线边差 3–15× → **真的坏，不是口径冤枉它**。

## Tripo 42 骨的权重解剖（GLB 直读）

- **44.3%（60,010 顶点）权重落 `Root`**——躯干四肢整片糊死在根骨，Root 转 45° 全身跟随 = 700 mm。
- **四肢主骨近乎空骨**：L_Forearm 5 顶点、R_Calf 4、L_Thigh 4；反倒是 twist 骨背了几千
  （UpperarmTwist01 6,271）→ 肘/膝没有铰链，knee_bend 160 mm 与此完全对账。
- `neutral_bone` 5 顶点（`601` 坏信号再现）；另有 512 个越界权重引用（JOINTS_0 索引越界，导出器瑕疵）。
- 自带 3 条动画（agree/afraid/angry_01）四元数幅度 ±1 = 真动画轨道，但轨道下面是这套坏权重。

## 结论（路线定调的边界）

1. **Tripo 直出可用**：网格（48,273 面 gate PASS）、逐件贴图（103 张 2 的幂、生成端 PBR）、动画轨道。
2. **Tripo 自带绑定不可用**：结构像样（twist 命名规范）但权重分配是坏的——
   与 `100` ARP 的死法同款（骨架好看、权重才是值；这次连权重也没有）。
3. **修复目标用 Seed-san 定标**：最坏 mm 回到三位数以内（1 m 身高 ≈ ≤100 mm）、超线边回到几百，
   不是超线归零（权威模型也有 15%）。
4. 路径：剥掉 Tripo 的 42 骨与权重，网格走自家 Rigify+heat（面骨比 48,273/160≈300 达标）；
   或读它的动画轨道重定向。**不要在坏权重上做增量修补**（`200` 的教训）。

## 工具修正（本次顺手修）

- `probe_deform.py` NAMED_POSES 词表补同义词：knee_bend +calf/lowerleg、elbow_bend +lowerarm、
  leg_raise +upperleg、walk +upperleg。莲的 knee_bend 由此补跑成功。
- 修前莲 v1 探针里 arm_raise/walk/torso_twist 其实**在跑**（部分关键词未命中会打印但姿态不跳过），
  只有 knee_bend 整个跳过——stdout 的 UNMATCHED 段是「部分未命中」不是「整姿态跳过」，读数时别被骗第二次。

## 复现

```powershell
curl.exe -sSL --ssl-no-revoke -o _rigcheck\reference\Seed-san.vrm https://raw.githubusercontent.com/vrm-c/vrm-specification/master/samples/Seed-san/vrm/Seed-san.vrm
python _rigcheck\glb/glb_gate.py _rigcheck\reference\Seed-san.vrm
& 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe' -b --factory-startup --python _rigcheck\glb/glb_probe.py -- --glb _rigcheck\reference\Seed-san.vrm --out _rigcheck\reports\seedsan_baseline_probe.json --poses
& 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe' -b --factory-startup --python _rigcheck\glb/glb_probe.py -- --glb 三角面原始模型\莲-水手服三角面_带动作.glb --out _rigcheck\reports\lian_tri_anim_probe_v2.json --poses
```
