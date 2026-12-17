# 1168 「脖子没了」：是 HeadShell 扣在颈上，不是拆坏了

> 一句话：成品转台图「脸下直接接胸」的归因——HeadShell 扣在颈部遮挡所致，不是拆件或权重损坏；四张对照给出。
> 服役：证据
> 来源：本机实测 2026-12-08（四视图对照 + 拆层检查）
> 状态：12-08 建

## 1 现象
成品转台图里脸下面直接接胸，看不到脖子；用户判断「成品比原始 obj 差很多」。

## 2 诊断（四张对照）
| 图 | 做法 | 结果 |
|---|---|---|
| `neck_bodyonly` | 只留 Body | 脖子、锁骨、胸线**都在** |
| `neck_withshell` | 加回 HeadShell | 整个头+颈变成一颗**蛋壳**，脸被遮掉大半 |
| `neck_haironly` | 只留 Body_hair | 上半头壳+发饰（z 0.504–1.000） |
| 原 obj | cut085.obj 同机位 | 有脖子（对照基线） |

结论：脖子几何从未丢，是 `HeadShell` 半轴 z=0.100、z 范围 0.768–0.968，
从「藏在头里」变成「扣在脖子上」，且它参与渲染。

## 3 修复
1. `hair/hair_cut.py`：创建 HeadShell 后 `hide_render = True`，`shell_stats` 增加 `render_hidden: true`；
   语义明确为「只服务导出防穿帮，不参与预览渲染」。
2. `stageB_a2.blend`：已把 HeadShell 设为 `hide_render=True` 并保存。
3. 验证：EEVEE 正面颈部特写——颈、白色蕾丝颈饰、锁骨全部回来。

## 4 顺带发现的更严重问题：长直发从未被拆走
数据（同场景实测）：

| 对象 | 面数 | 顶点 z 范围 | z<0.5 的顶点 |
|---|---|---|---|
| `Body_hair` | 9,558 | **0.504 – 1.000** | **0 个** |
| `Body` | 35,809 | 0.000 – 0.986 | 大量 |

9,558 面的口径是「头壳 6,349 + 发饰 6 壳 3,209」，**不含垂到腰/腿的长直发**。
长直发一直留在 `Body` 上，用的是身体原图集、没有 `head` 权重。

后果：头发是两套东西拼的——上半走 A′ 新图集、下半走旧图集；转头时上半跟、下半不跟。
这很可能就是「成品比原始 obj 差很多」的第二个来源。

**验收漏洞（我的责任）**：此前所有「9,558 面账平」都是对 `Body_hair` 自身做账，
从没检查 `Body` 里还剩多少头发面。面账平 ≠ 拆干净。

## 5 下一步（未做，需先定口径）
补拆长直发。难点：长发与肩/胸衣贴合，按 z 阈值切必然带入身体面；
需要「壳 × UV 岛 × 面集」交叉判定，并新增一份 `hair_long` faceset 进 fixtures。
代价不小，先等确认是否值得返工。

## 6 验收规范落地：`--verify-isolated`（隔离渲染）

面账能被「选错对象」骗（本节 §4 那次就是这么误判的），画面不会。`hair/hair_cut.py` blend 模式新增：

```bash
blender -b stageB.blend --python _rigcheck/hair/hair_cut.py -- \
  --blend stageB.blend --faceset fixtures/hair958_faces.json --expect 9558 \
  --shell-inlay --verify-isolated --outdir out
```

- 对 `Body_hair / Body / HeadShell` **逐个单独渲四视图**（其余全隐藏）；
- 每件出 `iso_<件>_{front,left,back,right}.png` + `iso_<件>_sheet.png`；
- 每张过 `assert_sequence_samples`（某方向全空 = 这件没渲出来，直接抛）；
- 临时隐藏状态在 `finally` 里恢复，且**在保存 blend 之后执行**，不会污染交付件；
- 结果路径记进 manifest 的 `verify_isolated`。

实测（stageB.blend 全流程）：

| 件 | 隔离四联 | 结论 |
|---|---|---|
| `Body_hair` | 纯头壳 + 长直发（垂到臀）+ 发饰 | 头发**完整**，拆离无残留 |
| `Body` | 躯干 + 裙 + 腿 + 鞋，**脖子清楚**，无长发 | 拆干净 |
| `HeadShell` | 一颗蛋壳 | 只作导出内衬，`hide_render=True` |

同一命令的面账仍全部通过：`hair=9,558 / body=35,809 / total=45,367`、顶点 `4,875/22,801/27,676`、
权重 `mean/min 1.000`、reroot `1,551 / 3,449`。

## 7 §4 那次误判的复盘
- 我写错隐藏条件（`if o.type != 'MESH' or o.name.startswith('WGT-')` 只隐藏非网格），
  结果整件模型都还在画面里，被我读成「Body 里还有长发」；
- 数据本身没有错（`Body_hair` z 0.504–1.000 是发梢到臀，不是缺一段）；
- 教训写进工具：**涉及「这件到底含什么」的判断，必须走隔离渲染，不看混合画面**。
