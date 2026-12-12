# 形变归因方法的先例普查（我们是不是在造轮子）

> 一句话：形变归因方法的先例普查（是否重复造轮子）
> 服役：现役
> 来源：网络检索（arXiv/ACM/教材/插件发布页）
> 状态：11-29

> 2026-11-29。起因：`docs/103` §形变归因 落地「rest ±45° 形变 × 动作幅度折算」后，用户要求反查学界与开源界是否已有同类做法。
> 结论分三层，彼此不互相掩护：**指标是重复的 / 折算是可疑的 / 「headless 出数并写进交付状态」没有现成件**。

## 一句话结论

单骨旋转 + 边长畸变的组合是**成熟方法族**（三个独立来源），我们撞在标准做法上；
「按动作实际幅度折算 rest 形变」多轮检索**查无同名工作**——但这更可能是因为没必要，
因为我们手上有动作序列，直接逐帧量就是真值，折算是它的廉价近似；
真正没有现成替代的是把这类指标接到「headless 出数 + 身高归一 gate + 写进 `asset.json`」这条交付链上。

## 一、三条先例线（同一族指标，三个独立来源）

### 1. Rest-Post Deformation Error —— 和我们的 rest ±45° 同构

arXiv 2608.11272（*A Geodesic Cut-Cell Prior for Neural Skinning*）：
对每个关节绕一组标准轴旋转**固定角 θ=30°**，用 LBS 变形，逐顶点量「预测权重 vs GT 权重」的位移误差，取所有 (joint, axis) 对的最大值再对顶点求平均。

与我们的差异只有三点：**角度 30° vs 我们的 ±45°**、**逐顶点 vs 我们逐边**、**对比 GT 权重 vs 我们的绝对阈值**。
方法骨架（单骨单轴定角旋转 → 量形变）完全一致。

出处：https://arxiv.org/html/2608.11272

### 2. Edge-length / Motion Loss —— 和我们的「边长增量 mm」同构

- **SkinTokens**（arXiv 2602.04805）的 Motion reward `R_mo`：
  `R_mo = (1 + s·E_{p~P}[max_e (1, l(LBS(e))/l(e))])^-1`
  即随机采样 pose 施加 LBS，量每条边的**长度比**取最大再取期望。这就是「边长比畸变」，且**用 pose 采样而非单骨定角**。
- **DeePSD**（arXiv 2009.02715）的 Edge Length：预测边与 rest 边的**长度差，单位 mm**，配 Bend Angle（邻面法线夹角）。

→ 我们「单位是绝对 mm」在 DeePSD 有先例；「门限取身高 0.9%」是我们的归一化，未见对应做法。

出处：https://arxiv.org/html/2602.04805v1 · https://ar5iv.labs.arxiv.org/html/2009.02715

### 3. 用真实动画序列量 —— 学界默认姿势

- **CageNet**（ACM TOG / SIGGRAPH 2025）：在 **8 段艺术家制作动画**上量顶点距离，同时报平均与最大。
- **DeePSD**：直接用服装动画序列。
- 教材 CSE169（UCSD）：LBS「对**小关节旋转**表现很好，旋转越大质量越低」，`~60°` 内可用，接近 `180°` 会崩。

→ **关键在于姿势来源**：学界默认「拿真实动作跑」，不是「拿 rest 崩 × 幅度折算」。

出处：https://dl.acm.org/doi/full/10.1145/3721238.3730654 · https://cseweb.ucsd.edu/classes/sp16/cse169-a/readings/3-Skin.html

## 二、「折算」这一层怎么定位

多轮检索（skinning quality / amplitude-weighted / motion-weighted / pose-space coverage / per-joint rotation 各类组合）**未见「rest 形变按动作幅度折算」的同类工作**。

但注意这不等于我们领先。更可能是：**这一步没必要**。理由是我们自己就有真值通道——
`anim/anim_probe.py` / `glb/glb_probe.py --poses` 已经在动作上逐帧量形变。既然动作在手上，
**逐帧取「每边跨帧最坏增量」就是真值**，折算只是它的廉价近似（小角度线性外推，>120° 误差显著）。

→ 折算的正确定位：**没有动作序列时的外推工具**（只有 rest、想知道某骨能撑多大角度），**不是判据**。
→ `docs/103` §形变归因 的实测结论仍然成立（idle 摆 4–8° 全安全 / afraid-angry 摆 100–152° 才崩），
但它的价值在**分层**，不在**精度**。这条要在下游引用时讲清楚，别让「折算 8.4mm」被当成实测数。

## 三、折算顺带算出的东西反而更值钱：每骨临界角

折算隐含一个数：`rest_err_per_deg = rest_err / 45`。于是可定义

```
θ_crit = gate / (rest_err / 45)
```

- `θ_crit >` 该骨在动作里的峰值角 → 这个动作不会崩，**别去改绑定**
- `θ_crit <` 峰值角 → 该骨在这个动作里**必崩**

这个量有文献对口，而且量级可校准：

- **教材 60° 经验律**（CSE169）：LBS 在 ~60° 内「works pretty well」，接近 180°「fail badly」。
  这给 θ_crit 一个行业锚点：算出来 60° 上下属于「正常」，几十度以下属于「这根骨本来就撑不住」。
- **Bone links（Weber 2000 / 2002，经 CSE169 转述）**：把单骨的大旋转拆成多根中继骨，
  使**任一骨旋转不超过阈值（例 60°）**，链条数量按关节总行程定（180° 约三根够）。
  → 这正是项目里一直在用的「中继骨链 / 补骨链」，现在**有出处了**；
  也解释了 `docs/200` 为什么「孤岛骨链削 Idle 23% / Wave 17%」有效但有限——
  补链只对 θ_crit 不足的骨有效，跨关节长壳是另一个问题，补链解决不了。
- 另有论文按同一经验律做分支（旋转 <60° 走传统 LBS，>60° 换权重重算）。

出处：https://cseweb.ucsd.edu/classes/sp16/cse169-a/readings/3-Skin.html · https://www.semanticscholar.org/paper/ec475821e0daa6525e9a9dcfb8196aa911b022df

→ **建议：把折算的输出从「折算 mm」改成「θ_crit / 动作峰值角 / 两者比值」三列。**
理由：折算 mm 在 >120° 不可信，而比值是斜率量、不受「用 45° 斜率外推 120°」这件事本身污染到判不了的程度；
更重要的是它**直接指向修法**（θ_crit 不足 → 补中继骨链 / 换动作 / 写 known_limits），
而不是给一个近似 mm 数让人继续猜。

## 四、现成工具盘点：有，但替不了我们的闸门

| 工具 | 能力 | 能不能替 |
|---|---|---|
| **Deform Doctor**（Blender addon v1.3.0，单文件 ~13 KB，Blender 5.1） | 权重审计（无权重/超影响数/未归一）+ distortion heatmap(rest vs pose) + **multi-pose sweep：跨你列出的每个姿势画每顶点最坏拉伸** + 一键修复 + 衣物穿插检测 | **最接近「按动作姿势扫」**，但输出是视口着色不是 JSON，且无身高归一 gate 口径 |
| **Auto Weight Pro**（GPL-3.0，44 KB，自称 58 个 headless 测试） | 8 种绑法 + **Range of Motion test：逐骨弯曲生成动画** + 诊断（无权重/超限/未归一/空组） | 开源、可参考实现；但 ROM 是「生成动画给人看」，不出分 |
| **WeightForge / SmartWeight / Rig Doctor**（商业） | 诊断 + 修复：candy wrapper、volume loss、weight leak、左右不对称、未归一、超影响数 | 都在**权重语义层**判断，不做「形变幅度 × 动作」归因 |
| **UE ART Rigging Tools · Range of Motion Tool**（官方） | 选关节自动生成 rotX/Y/Z ROM 关键帧（可 Solve as One Item），拖时间轴看蒙皮 | 官方把「逐骨旋转」做成了按钮，但**纯目视**，无读数 |
| **Maya 原生** | 无可用的权重质量评分 | — |

出处：https://git.unityailab.com/UnityAILab/blender-deform-doctor/releases · https://frankiepang.com/auto-weight-pro/ ·
https://blenderartists.org/t/weightforge-a-weight-painting-cleanup-diagnostic-toolkit/1649338/2 · https://superhivemarket.com/products/smartweight-smarter-skin-weights ·
https://docs.unrealengine.com/4.27/en-US/AnimatingObjects/MayaRiggingTool/RigTool_Rigging/

→ 判断：**「单骨旋转 + 人眼看」这条路工业已有成熟件，连 UE 官方都内置了；
「headless 出数 + 身高归一 gate + 写进 asset.json 当交付状态」没有现成的。**
缺的不是算法，是把算法接到交付链上的那一段。这部分继续自己做，不算重复。

## 五、该改什么（三条，按性价比排序）

1. **`attribute_deform.py` 补三列**：θ_crit、动作峰值角、比值；标签改由比值派生。
   理由见 §三——比值比折算 mm 更接近判据本质，且直接指修法。
2. **有动作序列时，主判据换成「跨帧每边最坏增量」**（直接量，真值），折算降级为「无动作时的预判」。
   实现成本低：`anim_probe` 已经逐帧，只需在现有循环里多做一次跨帧 max，不用新探针。
3. **不再为折算精度投入**。文献里没有这条线，而我们手上有真值通道——继续磨近似是负收益。

## 六、存疑与未做（别把这几条当已验结论）

- 未见任何工作做「rest 形变 × 动作幅度」加权评估。若确实要立方法，这是个空位；
  但空位的原因也可能是「没必要」（见 §二），不是「没人想到」。**待证。**
- Deform Doctor 的 multi-pose sweep 聚合方式仅从发布说明读到（"worst-case stretch any vertex sees across every pose"），
  **未读源码**，标未校准。
- Auto Weight Pro 的 ROM 结果能否被脚本读取（它宣称 58 个 headless 测试），**未实测**。
- 60° 经验律是教材量级说法，不是实测阈值；我们 ±45° 更保守这一点，与 `docs/113`
  「Seed-san 权威样本在 ±45° 口径下也有 15% 超线」互相印证——**45° 偏严是已知的，不是新发现**。
