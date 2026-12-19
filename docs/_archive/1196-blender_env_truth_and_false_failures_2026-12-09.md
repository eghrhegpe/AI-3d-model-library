# 1196 · 「有 Blender 的设备锁没了」查因 + 本机 Blender 真相 + 两个假失败 bug（2026-12-09）

> 状态：status 增 BLENDER 行；pose_hash 不再用 SystemExit；measure_dir 不再依赖目录名；2026-12-09 落档（头部 2026-12-09 补）
> 一句话：**设备没丢，也没被锁**——这个会话的 ENV 集合从头到尾只有一台（云主机，online），第二个设备从未出现在列表里；而"本机没 Blender"是 `which blender` 造成的错判，`~/opt/blender-5.2.5-linux-x64/blender` 一直在、能跑，本轮第一次把 `run.py shots` 端到端跑通（13.1s、四视图、selfcheck PASS）。
> 服役：证据
> 来源：用户「第五次遇到把有 blender 的设备锁没有了，搞清楚原因」

## 一、ENV 侧：只有一台，且从未变过

| 证据 | 读数 |
|---|---|
| `manage_environment list` | 1 个 ENV：`vm`（云主机，online） |
| 会话 trajectory 里的环境调用 | 只有 1 次 `list`；**零次 switch、零次出现第二个 env_id** |
| 会话首条消息 | 「分析本机项目的战况」——由 Cloud 端发起 |
| 容器 | `vefaas-…-sandbox`，uptime **11 min**，overlay 9.8G 仅用 68M（每会话新建） |
| 持久盘 | `/home/user` 是独立卷 `fs-43c8a9e15a9ce1f9`，10T / 已用 15G |

结论：`/home/user` 的数据跨会话保留（Blender 就在里面），**换掉的是容器不是数据**。所谓"设备锁没了"，在本会话里的客观表现是"ENV 列表里没有那台设备"——因为从 Cloud 端发起的任务只挂云主机；本地电脑那台属于客户端侧绑定，不在本会话的 ENV 集合里，`switch` 也无处可切。这不是 Blender 被删、也不是锁失效。

## 二、真正的病灶：把「PATH 里没有」当成「机器上没有」

```
$ which blender            → 空
$ ls -l ~/dev/_tools/…/blender → 174 MB, 2026-11-24（原 ~/opt，12-09 迁位，旧路径现为软链）
$ ~/opt/…/blender -b --version → Blender 5.2.5 LTS，rc=0
$ python3 -c "import blender_path;print(try_find())"
  → /home/user/opt/blender-5.2.5-linux-x64/blender
```

`infrastructure/registry/blender_path.py` 从 2026-12-06 起就专门加了 `~/opt` 探测（注释原文：本机明明有 `/home/user/opt/blender-5.2.5-linux-x64/blender`，却被报「找不到 blender」）。也就是说**能力早就修好了，结论没跟着改**：docs/1003、1193、1195 连续写"本机无 Blender / 跑不起来 / 等出图机"，五轮把这个错判当事实继承。

现在 `run.py status` 会打一行：

```
BLENDER /home/user/opt/blender-5.2.5-linux-x64/blender
```

下次任何会话体检一眼可核对，不必再靠 `which`。

## 三、第一次端到端真跑 shots（13.1s）

```
run.py shots --glb 朝武芳乃-私服-v4-4k.glb --outdir /tmp/… --fast
→ 四视图 4 张 + contact_sheet + contact_index
→ SIDECAR_NOARM 该件无骨架，pose 不适用（env 用 no_armature 占位）
→ ENV_HASH 1437d66c53b85bef view_sig=d3b4fab6f4a848e3 engine=BLENDER_WORKBENCH blender=5.2
→ SELFCHECK PASS（C0–C6 全 pass，C3 镜像 IoU 0.988）
→ CLAY 画高 87.0%｜透光洞 14（0.64%）｜连通块 19｜灰度 154.5
```

CLAY 四个数与 1195 的离线回填**一字不差**（87.0 / 14 / 0.64 / 19 / 154.5）——渲染与读数都可复现，钩子不是"只在单测里活"。

## 四、顺手抓到两个真 bug：都是「图全在、返回失败」

### 4.1 `measure_dir` 拿目录名当 stem

`--outdir /tmp/shots_probe` 时目录名 ≠ 文件 stem，`measure_dir` 拼 `<目录名>_front.png` 找不到 → `views={}`、CLAY 全 `None`，**不报错**。
修：目录名对不上就扫 `*_front.png` 反推 stem。`test_clayqa` 增 1 项（`shots_probe_*` 目录 + `asset_front.png`）。

### 4.2 `pose_hash` 用 SystemExit 表达「没有骨架」

`pose/pose_hash.py` 原来是 `raise SystemExit("没有 armature")`。`shot_turnaround` 用 `except Exception` 兜——SystemExit 属 BaseException，捕不到 → **整只 Blender 在四视图渲完后直接退出**：rc=1、无 `POSE_SIDECAR`、无 `SHOTS_DONE`，日志看起来像渲染失败，实际 PNG 全在。
修完第一层又撞第二层：`env_from_sidecar` 以"pose 空"再次拒绝（`raise SystemExit`）。

修法（区分"事实性没有"与"信息缺失"）：

- `NoArmature(RuntimeError)` 取代 SystemExit，调用方可捕获；
- sidecar 写 `pose_state`：`hashed` / `no_armature` / `unavailable`；
- `env_from_sidecar` 只在 `no_armature` 时用固定占位 `no_armature`（env_hash 公式不变，16 位 hex 姿势指纹不可能与它碰撞，已有基线不受影响）；`unavailable` 与缺字段仍拒绝；
- `cmd_shots` 打印 `SIDECAR_NOARM` 而不是 `SIDECAR_BAD`。

修后同一条命令 rc=0、selfcheck PASS。影响面：**所有无骨架的 GLB（tripo 直出的贴图件）此前走 shots 必然 rc=1 假失败**，有骨架件不触发。

## 五、口径（写给下一轮）

1. 判断"有没有 Blender"禁止用 `which`；用 `run.py status` 的 `BLENDER` 行或 `blender_path.try_find()`。
2. 无骨架件在 shots 链上是合法输入（验收四视图不需要姿势），env 记 `no_armature`，不进姿势基线比对。
3. 「目录名 = 资产 stem」不是约定，只是默认；任何按目录名拼文件名的读数都要有反推分支。
4. ENV 只有一台时，"设备没了"先查会话轨迹里的 env 变化，再谈机器——本会话零次 switch。

## 六、位置迁移：从 `~/opt` 到 `~/dev/_tools`（2026-12-09，用户提议）

理由不是机器需求，是**发现成本**：云电脑的新会话很少读全文档，但会 `ls ~/dev`、`find ~/dev -maxdepth 3 -name blender`。`~/opt` 在 `ls ~` 里只显示一个 `opt`，容易被跳过；`which blender` 又是空。

- 物理移动：`~/opt/blender-5.2.5-linux-x64` → `~/dev/_tools/blender-5.2.5-linux-x64`（同盘 rename，秒级，不占额外空间）。
- 兼容：`~/opt/blender-5.2.5-linux-x64` 留软链指向新目录，旧文档/旧脚本路径仍然有效。
- 探测：`infrastructure/registry/blender_path.py` 增 `~/dev/_tools/blender*/blender`、`~/dev/blender*/blender`，且**排在 `~/opt` 之前**——显眼位置即当前版本。
- 自解释：`~/dev/_tools/README.md` 写明版本、为什么在这、旧软链、别复制第二份、怎么确认。
- 入口：`AGENTS.md` 路由表加一行「Blender 可执行文件在哪」（54→56 行，仍在 70 行闸内）；`run.py status` 打实际路径。
- 验证：`try_find()` 与 `run.py status` 都返回新路径；`blender -b --version` → 5.2.5 LTS；`shots --fast` 用新路径跑通（见下）。

    BLENDER /home/user/dev/_tools/blender-5.2.5-linux-x64/blender
