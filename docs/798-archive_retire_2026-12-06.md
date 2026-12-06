# 退役：从「能跑」到「该不该留」

> 一句话：`toollint` 只罚「未挂索引」，不罚「该退役」，于是每轮实验的 probe 只要在 `016` 有一行就永久合法。`run.py archive` 补上后半段：四条判定筛出候选，`--list` 只读，**给了 stem 才动**（`git mv` 到 `legacy/`，并自动在 `016` 那行标「已归档」）。
> 服役：现役
> 来源：用户「继续优化」；本机实测（初始 33 个候选，归档 5 个后 28 个，`toollint/index` 274 全挂）
> 状态：已落地

## 一、判定：四条 + 一条硬门槛

候选必须同时满足：

1. 不在 `rigcheck_tools.TOOLS`（没有台账）；
2. 不被 `run.py` 的 `_script()` 调用（没有子命令入口）；
3. 没被任何其他脚本 `import`（不是库）；
4. 不在 `.agents/skills/**` 出现（不是操作路径——技能包会提到还在用的东西）。

硬门槛：必须有 `__main__`。纯库本来就不该进这份名单。

四条的意思是：**它既不是工具、也不是入口、也不是库、也没人教别人用它**——那它只能是某一轮实验的现场记录。

## 二、两个动作，一个只读

```
python3 _rigcheck/run.py archive --list          # 33 个候选，只读，恒 0
python3 _rigcheck/run.py archive bone_dump       # 真移动
```

移动做三件事：

1. `git mv <stem>.py legacy/<stem>.py`（保留历史，`cwd` 必须是 `_rigcheck` 这个独立仓）；
2. 在 `docs/016` 里该行末尾追加「（已归档 `legacy/`）」；
3. 不删任何文档、不改任何引用。

`legacy/` 是子目录，`toollint._scripts()` 只 glob 根级，所以归档后自动退出计数，也不会被算成「未挂」。

## 三、为什么放在 `guard` 的 info 级

`guard` 原来的两条线是 block / warn。退役候选不该是任何一条——33 个候选常驻会让 `GUARD_WARN` 天天亮，人就不看了。所以加了第三级 `info`：只显示、不参与判词、不影响退出码。

```
retire info PASS  0.3s  归档候选 28 个（非工具/无入口/无人 import/技能包不提）
```

要看详情就 `archive --list`，要动手就点名。**报和动是两件事**，这是这一层和「自动清理」的区别。

## 四、本轮实际归档了哪 5 个

| 脚本 | 朝代 | 为什么安全 |
|---|---|---|
| `tripo_expr_fix` | Tripo 表情真空期 | 机制已被 `134` 落地吸收 |
| `arp_headless_patch` | Auto-Rig Pro 移植期 | 项目已转 Tripo，ARP 不再进链 |
| `expr_render` | 表情出图 | 已被 `shots` 取代 |
| `crop_turnaround` | 三视图裁切 | 已被 `shots` 的三联拼图取代 |
| `bone_dump` | 骨架 dump | 被 `cover`/`solid` 的结构化读数取代 |

共同点：都有一个「后来的正式命令」接替了它。候选里剩下 28 个，凡是没有接替者的（如 `geodesic_bind`、`bend_probe`）就留着——它们是方法，不是垃圾。

## 五、边界

- **不自动删**。`783`–`787` 的教训：产物可以丢，脚本不该丢。`legacy/` 里的东西还能 `git log --follow` 找回来。
- 四条判定会漏掉「还在被 bash 直接调」的件（不 import、不在 `_script`）。所以移动前必须人看一眼候选表，这也是为什么不做全自动。
- 归档不影响 `toollint` 的历史记账：`016` 那行还在，只是标了「已归档」，读者仍能找到它去哪了。
- 计数会继续涨（并发会话在加 `ikfk_wire`、`limb_probe` 等），**涨不涨不是问题，分不分得清才是**——分桶 + 候选表就是这个「分得清」。
