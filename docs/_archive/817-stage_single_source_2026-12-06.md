# docs/817 — 阶段分工为什么会变稀：四个副本，改一个漏三个

2026-12-06 · 关联 `docs/792`（SOP）、`docs/816`（编号迁移）

> 一句话：阶段表原来在 `SKILL.md`、`docs/792`、`rig/rig_task.py`、`infrastructure/registry/status_scan.py` 各写一份，一共 11 个文件提到阶段名。每轮只改其中一两处，剩下的留在旧说法里——分工不是被谁刻意打散的，是被"多份副本 + 只改一份"磨薄的。这轮把定义收成单一来源 `rigcheck_util.BIND_STAGES`，`run.py stages --check` 校验其余各处与它一致。
> 服役：证据
> 来源：用户「各阶段不是有很明确的分工，我干了几轮以后，这个分工就被稀疏了，感觉很离谱」
> 状态：已落地

## 一、先承认：这不是错觉，是机制

今天的物证（grep 直接数的）：

| 位置 | 阶段名出现次数 |
| --- | --- |
| `.agents/skills/rig-binding/SKILL.md` | 11 |
| `docs/792`（SOP） | 12 |
| `_rigcheck/rig/rig_task.py` | 6 |
| `_rigcheck/infrastructure/registry/status_scan.py` | 1 |

再加 `u1-pre-bind-check`、`u3-u4-motion`、`3d-asset-pipeline` 的三份、`hard-rules`、`g1-inspection`、文档 204/816——**11 个文件各写一段**。

同一件事有 11 份说法，任何一次改动只动 1–2 份，剩下 9 份就变成"另一种口径"。三轮下来，读者看到的是三个互相矛盾的版本，于是"分工变稀了"。

具体这三天发生过的：

1. 编号从 S 迁到 U，`SKILL.md` 改了，`rig/rig_task.py` 没改 → 用户跑任务卡看到的是 `S2 拆件`，技能包说 `U1`。
2. U1 从"拆件验收"扩成"绑定前检查"，`u1-*.md` 改了，`792` 的表格列还是"唯一命令 splitgate"。
3. `g1gate` 是生成侧 S3 的门禁，被绑定入口引用；但没人写清这是"借证据"，于是它看起来像绑定侧的命令。

## 二、这轮做的收敛

**单一来源**：`_rigcheck/rigcheck_util.py` 里的 `BIND_STAGES`，六个阶段，每个四列：

```python
{"id": "U1", "name": "U1 绑定前检查",
 "entry": "已有 asset.json，准备进绑定",
 "cmds": ["g1gate", "rigfit", "splitgate", "texprobe"],
 "verdict": "g1gate PASS/PASS_WITH_LIMITS；splitgate SPLIT_PASS；texprobe OK",
 "exit": "g1gate BLOCKED → 回生成端；拆件 FAIL → 按 docs/1003 重拆；贴图 MISSING → 先补贴图"}
```

**谁从这里取**：

- `rig/rig_task.py` 的 `STAGES` 直接 `list(BIND_STAGE_NAMES)`，不再自带一份
- `run.py stages` 打印整张表（入口/命令/判词/回退）
- `run.py stages --check` 校验 `SKILL.md` 与 `792` 是否每个阶段名都在，顺带跑一遍 `skillnum`（旧号残留）

当前：`stages：一致`。

**关键规矩写进注释**：每个阶段的 `cmds` 只放"归它管"的命令；别的阶段的命令要进来，必须在 `entry` 里写"借谁的证据"，**不许把归属挪过来**。`g1gate` 属于生成侧，U1 里写的是「借 g1gate 的出口证据」，不是"U1 的门禁命令"。

## 三、为什么不是再加一份文档

加一份"阶段总纲"只会变成第 12 个副本。所以做法是反过来的：**代码里一份常量，其余全部由它校验**。

- 想知道阶段分工 → `run.py stages`
- 想改阶段定义 → 只改 `BIND_STAGES`，然后 `stages --check` 会指出哪些文档没跟上
- 有人把旧号写回技能包 → `skillnum --strict` 拦

## 四、还没收敛的

1. **`status` 首屏的 `stage: S4/S5` 仍是数据层旧号**（见 816 §四）。它与展示层的 U 号并存，看首屏的人仍会看到 S。彻底解决要让 `manifest` 支持 U 号并兼容旧值，属单独一轮。
2. **`docs/003` 的旧编号映射**还是 S 号体系，那是历史档案，按规矩不改。
3. **生成侧 `3d-asset-pipeline` 的阶段表**仍是自己的一份（S0–S6 加 S4a/S4b/S5a/S5b）。它没被这轮的单源覆盖，因为两条线各自体系独立；跨线引用靠 `entry` 里写"借"来约束。

下一步如果继续收敛，应该先把 `status` 的 `stage` 字段迁到 U 号（一次改账 + manifest 兼容 + status 显示），那是唯一还留在旧号里的"活"字段。
