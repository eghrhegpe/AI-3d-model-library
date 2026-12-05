> 一句话：**把散在 60+ 命令、20+ 判据里的绑定流程收成六阶段一张表**：每阶段给入口条件、唯一命令、判词、产物、失败回退；`run.py task` 一条命令出任务卡，`run.py task --all` 出进度总览
> 服役：现役
> 来源：本轮实测（四件拆件一律 FAIL、骨长 3.7 倍、隔离后 n=0）+ 既有 `status`/`deliver`/`splitgate`
> 状态：12-06 建

# 792 · 绑骨流水线 SOP（阶段、门禁、任务卡）

日期：2026-12-06
配套：`docs/791`（识图）、`docs/1003`（拆件）、`docs/1018`（splitgate 六判据）、`docs/789`（拆件读数）

## 一、六阶段

| 阶段 | 入口条件 | 唯一命令 | 判词 | 产物 | 失败回退 |
|---|---|---|---|---|---|
| **S1 素材** | 有 tripo 生成件 | `run.py where <path>` / `run.py gate` | 有无 asset.json | 素材清单 | 回生成端 |
| **U1 拆件验收** | 已有 asset.json | `run.py splitgate <blend>` | `SPLIT_PASS` / `SPLIT_FAIL` | 分件 blend | 按 1003 两条理由重拆（材质分区、长壳自建骨链） |
| **U2 绑骨** | S2 通过 | `run.py rigfit`（绑前）+ 绑 | 面骨比/焊接/UV 通过 | 骨架 + 权重 | 回 S2（拓扑错，绑了也白绑） |
| **U2 绑权** | S3 完成 | `run.py cover --radius 40 --isolate <区间>` → `run.py weights` | 隔离后 n>0 且 cover≥0.9；LEAK<10% | 权重 | 骨偏 → 重排骨；真缺 → 回生成端 |
| **U3/U4 动作** | S4 通过 | `run.py walkgen` → `run.py playback` → `run.py limits` | 膝/肘在限位内、落盘误差 ≤1mm | walk_cycle | 骨长改过就必须重做落地 |
| **S6 交付** | S5 通过 | `run.py deliver --poses` + `run.py shots` | glb_gate PASS + 图能看（791） | GLB + 连拍 | 图不过回到 S4/S5 |

**不许跳阶段。** 本轮三次教训都来自跳阶段：拆件没过就绑（权重只能跨骨分食）、骨长错了就做动作（脚插地）、权重没隔离就判缺件（镜像出第三条腿）。

## 二、派活：任务卡

```
python3 _rigcheck/run.py task rigcheck-dist/千恋万花-丛雨
python3 _rigcheck/run.py task --all
```

输出：

```
■ 千恋万花-丛雨  →  U1 拆件验收
  卡在：拆件门禁 SPLIT_FAIL：只读了 split 读数（未跑 splitgate）
  下一步：python3 _rigcheck/run.py splitgate <blend>   # 六条判据 G1–G6
  验收：splitgate → SPLIT_PASS 后再进绑骨
  现状：blend 5 / glb 2 / joints 73 / 材质 1 / 拆件 SPLIT_FAIL
  识图：正面/侧面/45°/背面 rest 四视 + walk 12 帧侧面连拍（docs/791）
```

判阶段只用盘上事实（asset.json、reports、文件存在性），不起 Blender，一秒出结果。

## 三、两个视角的进度

- **交付视角**：`run.py status` —— 指纹、指针、`SPLIT_BLOCKED`/`DEFORM_FAIL_KNOWN`，回答「能不能发」。
- **工序视角**：`run.py task --all` —— 每个资产当前在哪一阶段、卡在哪，回答「先干谁」。

两者不许互相替代：status 全绿不等于工序到 S6，task 在 S6 也不等于能发。

## 四、每阶段的「不许」

| 阶段 | 不许 |
|---|---|
| S2 | 不许为「看起来精致」拆成 100+ 件（1003 已明确反对） |
| S3 | 不许在已绑资产上焊拓扑（会把不同骨同步变形，撕） |
| S4 | 不许全网格判缺件（必须 `--isolate`，隐藏件不参与） |
| S4 | 不许用骨长×0.6 当半径判细肢体（355mm 骨会顶到 110mm 上限） |
| S5 | 不许在骨长改动后复用旧动作 |
| S6 | 不许只看 `PASS` 不看图（791 六项判定） |

## 五、已知缺口（下一轮补）

- 骨架对称、骨长/尺度比还没做成命令（本轮实测：芦花 31 对骨超 2mm、丛雨 hand 198.7mm vs 35.1mm）；
- `split`（读数）与 `splitgate`（门禁）职责重叠，应收敛为前者调后者；
- `reports/split` 是快照，`STALE_FREEZE` 未覆盖；
- 识图还没自动判定，靠人眼过 791 六项。
