# 排障卡 · 三条命令什么时候用

数字全绿但看着不对劲、或者想知道"这块肉归哪根骨"，按手上有什么文件分两条路。
三条都只是**读与报**，不改任何东西。

## 有 `.blend`（工作区件）

1. `python _rigcheck\run.py audit --blend x.blend [--out reports\audit\x]`
   一眼看两层：权重纯度（哪个顶点被几根骨分）+ 错绑（欧氏距离最近的骨不是主导骨）。
   `--out` 落两份 `.weight.json` / `.misbind.json`，给后面 `where` 定位用。
   用途：**不知道问题在哪**时先扫一遍，拿到"可疑骨 Top N"。

2. `python _rigcheck\run.py where --blend x.blend --bone DEF-hand.L --deg 20 [--top 20] [--via-controls] [--pure-weights]`
   只转一根骨（默认 20°），逐顶点看位移落在哪。`--via-controls` 走控制骨（模拟动画真实路径），
   `--pure-weights` 屏蔽几何只算权重，`--axis` 换轴。
   用途：**已经怀疑某根骨**时，量化"它带走了多少不属于它的面"。

## 只有 `.glb`（成品/客户看到的形态）

3. `python _rigcheck\run.py forensics --glb x.glb [--bone 子串] [--deg 45] [--rows]`
   多姿态扫，找"哪个姿态炸、炸在哪里"。`--bone` 只测名字含子串的骨，`--rows` 输出逐顶点明细。
   用途：**交付件出问题**、手上只有 GLB 时；`.blend` 已丢或不可信时也用这条。

## 选择树

```
有 blend？
├─ 是 → 不知道哪根骨 → audit 先扫
│       已怀疑某骨   → where 定点
└─ 否 → forensics（多姿态扫）
```

## 别做

- 别把 `audit` 的欧氏结论当"骨在不在皮里"的判据——距离法已降级为参考（见 [false-green](false-green.md)）。
- 别拿 `where --deg` 的大角度结果当"平时会不会穿模"——角度是放大镜，不是播放器。
- 三条都不出图。要看形态仍需 `shots` / `viewcompare`。
