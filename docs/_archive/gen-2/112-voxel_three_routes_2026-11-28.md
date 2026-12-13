# 110 — 体素化三条路线实测（丛雨：降级 / 挤出 / 手工）

> 一句话：体素化三条路线实测：只有手工逐格码能产出真正的体素角色
> 服役：证据
> 来源：本机实跑（Node 24 + Blender 5.2）
> 状态：11-28
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

- **日期**：2026-11-28
- **一句话**：从「体素化咋折腾」出发，把丛雨分别走了**存量模型降级**、**立绘轮廓挤出**、**手工逐格码**三条路线。**只有手工逐格码能产出真正的体素角色**——8786 体素 / 20 部件 / 738 面 / 81 KB，gate PASS，银发红夹紫瞳藏青和服红腰带白足袋全齐。降级路线产「体素化资产」（3cm 档 2218 面/89KB，形状保真但无骨无色），挤出路线**失败**。
  **结论：体素角色 = 手工艺活，算法替代不了。**

## 预检三行

1. **工具前提**：体素角色需要**逐格占用 + 平涂配色 + Q 比例设计**，前提是「有人手写 `box()` 定义每个部件」；
2. **我们的资产差在哪**：丛雨立绘是艺术画（描边+阴影+开放轮廓），不是正交图；存量 GLB 是 49,692 面水密前不可体素化的网面；
3. **预期产物与验证口径**：gate PASS + 三视图肉眼判「是不是丛雨」。**不是看面数/体积**——那些是降级路线的指标。

## 三条路线对照

| 路线 | 做法 | 产物 | verdict |
|---|---|---|---|
| **A 存量模型降级** | GLB → Voxel Remesh 封口 → Z 射线填充 → 边界面出 mesh | 5 档体素（25-395 KB） | **成功但无骨无色**：形状保真，静态道具档 |
| **B 立绘轮廓挤出** | 立绘 mask → 逐行采样 → 厚度带 y 挤出 → 顶点色采样 | `congyu_handvoxel.glb` 147 KB | **失败**：形状倒错（腿在上头在下）、颜色是描边阴影杂色、身体是 1-5 格空心壳 |
| **C 手工逐格码** | `box()` 逐部件定义 + palette 平涂 + 贪心出 mesh | `congyu_v2.glb` 81 KB | **成功**：丛雨特征齐全，Q 比例头大身小 |

### A 存量模型降级（详细见 `docs/109`）

丛雨交付件 49,692 面 / 4.3 MB / 1 贴图 → Voxel Remesh 封口（`voxel_size=目标/2`）→ Z 射线填充 → 边界面出 mesh。5 档体素尺寸全 gate PASS：

| 体素 | 面 | 体积 | gate |
|---|---|---|---|
| 5 cm | 582 | 25 KB | PASS |
| 3 cm | 2,218 | 89 KB | PASS |
| 2 cm | 5,208 | 203 KB | PASS |
| 1.5 cm | 10,300 | 395 KB | PASS |

两个硬前提：① 网格必须先封口（1,237 个开放洞，`fill_holes` 无效，**Voxel Remesh 是唯一可行的封口器**）；② 颜色必须靠投影重取（本文未做）。

**定位**：不是「体素角色」是「体素化资产」——用于减面降档、静态道具/剪影/远景，形状保真但没骨没色没表情。

### B 立绘轮廓挤出（失败）

脚本 `千恋万花-丛雨/.work/voxel/handvoxel.py`：立绘 `congyu.png` → 非白像素做 mask → 逐行采样 → 9 个高度带的 1-5 格 y 厚度挤出 → 顶点色按立绘像素采样 → Python 直出 GLB（2569 顶点/4756 面）。

**失败的根本原因**：

1. **立绘是艺术画不是正交图**——头发飘带、水印、和服开襟的开放轮廓，逐行采样全是噪声；
2. **颜色是描边+阴影不是平涂**——直接采样立绘像素会把描边、腮红、布料褶皱全烘进体素；
3. **前视轮廓没有深度信息**——9 个高度带硬凑的厚度带，出来是纸片不是人；
4. **Q 比例是设计的**——手调的审美决策（头 17×17×13、身体只 8 格高），算法给不出。

**教训**：立绘只能当**颜色和比例的对照表**，不能当**几何输入**。

### C 手工逐格码（成功）

脚本 `千恋万花-丛雨/.work/voxel/congyu-voxel/character/congyu-model.mjs`：照 skill `Douglath/voxel-chibi-character` 的做法，用 `box(x0,x1,y0,y1,z0,z1,color,part)` 逐部件定义。导出 `congyu-export.mjs` 复用 skill 的 GLB writer。

```js
// 头：chamfer 方块，脸朝 +z
for(let x=-8;x<=8;x++)for(let y=25;y<=36;y++)for(let z=-6;z<=6;z++)
  if(Math.abs(x)+Math.abs(z)<=12)put(x,y,z,'skin','Head');

// 后发：垂到背的长发，越往下越窄
for(let x=-9;x<=9;x++)for(let y=9;y<=38;y++)for(let z=-10;z<=-4;z++){
  const half=9-Math.floor(Math.abs(y-24)/9);
  if(Math.abs(x)<=half)put(x,y,z, z===-10?'hairDeep':z===-9?'hairShade':y>=33?'hairLight':'hair','HairBack');
}

// 红蝴蝶结发夹
box(4,7,35,36,7,7,'clip','Clip_R'); box(5,6,36,37,7,7,'clip','Clip_R');

// 藏青和服外套 + 内衬红
box(-5,5,9,22,-3,3,'coat','Bodice');
for(let y=10;y<=22;y++){ put(-1,y,3,'lining','Lining'); put(0,y,3,'lining','Lining'); }

// 红腰带 + 紫蝴蝶结（背后）
box(-5,5,14,15,-4,4,'obi','Obi');
box(-2,2,14,16,-5,-5,'butterfly','Obi');

// 腿 + 白足袋
for(const sg of [-1,1]){
  box(sg>0?1:-3, sg>0?3:-1, 0,9, -1,1, 'leg','Leg_');
  box(sg>0?1:-3, sg>0?3:-1, 0,1, -2,2, 'tabi','Foot_');
}
```

**palette**（照丛雨立绘配色）：

```js
export const palette={
 skin:'#f8e6da', hair:'#cfe3cd', hairLight:'#eaf3e6', hairShade:'#a9c6a8',
 iris:'#8b5aa8', irisUpper:'#6d3f8f', irisLower:'#a071bd',
 clip:'#d43a4a',                    // 红蝴蝶结发夹
 coat:'#383a58', coatLight:'#4a4c72', lining:'#a8322f',   // 藏青和服 + 内衬红
 obi:'#a8322f', butterfly:'#4a2b6b',                       // 红腰带 + 紫蝴蝶结
 tabi:'#f2ede4',                                     // 白足袋
};
```

**产出**：8786 体素 / 20 部件（Head/HairBack/Fringe/SideHair_L+R/Clip_R/Face/Neck/Bodice/Collar/Lining/Obi/Sleeve_L+R/Hand_L+R/Leg_L+R/Foot_L+R）/ 1476 顶点 / 738 面 / 81 KB，gate PASS（STATIC_ONLY）。

**渲染三视图**：`千恋万花-丛雨/.work/voxel/render_v2/v2_three.png`——银发+红蝴蝶结发夹+紫瞳+藏青和服+红腰带+白足袋，Q 比例头大身小，**丛雨特征齐全**。

## 三条硬结论

1. **体素角色 = 手工艺活，算法替代不了**。skill 那套的真功夫在手工 `box()` + 平涂配色 + Q 比例设计，不是什么算法。立绘只能当对照表。
2. **「体素角色」和「体素化资产」是两个物种**：前者是手工搭的 Q 版小人（有部件/配色/设计感），后者是存量模型减面降档（形状保真但没骨没色没表情）。
3. **体素件的形变闸门不适用**：1 体素 ≈ 21-52 mm > gate 9 mm（身高 0.9%），`108` 已实测（`coat_L` 643 mm）。体素角色走静态/低配/道具档，**别绑骨**。

## 可改点（手工艺调参，非方向性失败）

- 刘海/侧发太宽（x -9..9），把脸埋了——丛雨脸该更露，侧发收到 x -8..8 且靠后 z -3..2；
- 袖子没做出和服宽袖的「垂袖」感（现在是贴身直筒 x 6..8）——该外扩到 x 7..10 且底部 y 10 垂坠；
- 身体略窄（x -5..5），整体有点「幽灵」感——该收到 x -4..4 但加宽裙摆 x -6..6。

这些都是改几个 `box()` 边界的事，**不是路线错了**。

## 改良版 v3（当前最优）

v2 渲染图暴露三个问题（刘海埋脸/袖子直筒/裙摆没展开），v3 逐项改：

| 部位 | v2 | v3 |
|---|---|---|
| 刘海 | x -8..8 盖满额头 | 收窄 x -6..6，底边抬高露出眉毛/眼上方 |
| 眼 | 3 格宽 | **4 格宽大眼**（丛雨特征），瞳孔窄于眼白 + 高光 |
| 腮红 | 无 | 两颊 `blush` #f0b8b0 |
| 袖 | 贴身直筒 x 6..8 | **垂袖**外扩 x 6..10，越往下越收（taper），袖口内衬红 |
| 腰带 | 只一圈 z≤4 | 正面 z=5 突出 + 正面小蝴蝶结 z=6 |
| 裙摆 | 无（bodice 直落） | **A 字展开** y 6..13，half 5→7，正面开襟 |

产物：`congyu_v3.glb` **8219 体素 / 22 部件 / 1056 面 / 110 KB**，gate PASS。正视图中大眼+腮红+红夹+藏青和服+红腰带+A 字裙摆+白足袋，**Q 版丛雨味道对了**。

脚本：`千恋万花-丛雨/.work/voxel/congyu-voxel/character/congyu-model.mjs`（v3）+ `congyu-export.mjs`。渲染：`render_v3/v3_*.png`。

**手工艺调参的直观感受**：从 v2 到 v3 只改了十几个 `box()` 的边界数字（刘海 x 范围、眼宽、袖 taper、裙 half 公式），没动架构——这就是体素角色的迭代方式，**调边界 = 调造型**，跟捏黏土一个道理。

## 复现

```powershell
# C 手工逐格码
cd 千恋万花-丛雨\.work\voxel\congyu-voxel\character
node congyu-export.mjs   # 出 congyu_v2.glb
cd ..\..\..\..

# A 存量模型降级
$bl='C:\Program Files\Blender Foundation\Blender 5.2\blender.exe'
& $bl -b --factory-startup -P '千恋万花-丛雨\.work\voxel\voxelize_remesh.py' -- 0.03

# 验 gate
python _rigcheck\glb/glb_gate.py 千恋万花-丛雨\.work\voxel\congyu-voxel\character\congyu_v2.glb
```

产物：
- C 手工：`千恋万花-丛雨/.work/voxel/congyu-voxel/character/congyu_v2.glb` + `render_v2/v2_*.png`
- A 降级：`千恋万花-丛雨/.work/voxel/congyu_vxremesh_{050,040,030,020,015}.glb` + `render_vx_*/vx*_three.png`
- B 挤出（失败留档）：`千恋万花-丛雨/.work/voxel/congyu_handvoxel.glb` + `render_handvoxel/hv_*.png`
