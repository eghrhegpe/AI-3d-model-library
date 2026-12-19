# 017 术语表取证记录

> 摘要：保留术语表建表样本的计数、复算方法与三处歧义实例。
> 服役：证据
> 来源：017 术语表原附录与 1069 的合卷案例。
> 状态：2026-12-20 从规范正文拆出；历史数据未重算。

规范词与写法以[术语表](017-GLOSSARY.md)为准；以下不新增或改变规范。

**为什么要这张表**：锐评台账里挂着两条同因未结清项——R7-F17「全仓无术语表」、R21-F7
「同一概念四种叫法」。实测口径（`agents.md` + `README.md` + `docs/*.md` 共 138 份规则文档，
含各资产 `说明.md` 则 150 份）：

| 现象 | 计数 |
|---|---|
| 「指针」全部出现 | 205 |
| ├─ 指**交付文件**的叫法：「指针件」 / 当前指针 / 交付指针 / 主指针 | 69 / 15 / 7 / 4 |
| └─ 指**阶段**的叫法：阶段指针 | 18 |
| 「闸门」/ `gate` | 312 / 220 |
| 「台账」（两种东西同名） | 138 |

复算命令（改表后请重跑对账）：

```powershell
python - <<'PY'
import re, glob, io, os
files = ['agents.md', 'README.md'] + glob.glob(os.path.join('docs', '*.md'))
whole = files + glob.glob(os.path.join('*', '说明.md'))
T = {}
for f in set(files + whole):
    try: T[f] = io.open(f, encoding='utf-8', errors='replace').read()
    except OSError: pass
sel = lambda pat, scope: sum(len(re.findall(pat, T.get(f, ''))) for f in scope)
for w in ['指针件', '当前指针', '交付指针', '主指针', '阶段指针', '闸门', r'\bgate\b', '台账']:
    print(w, sel(w, files), sel(w, whole))
PY
```

**三处歧义实例（均可复现）**：① 同一列三种名——`1112` §十三 基线表列头写「壳 | 岛」、§十四 写「UV 岛」、飞书壳清单写「UV岛」，三处数值都是 390；② 壳定义漏掉「顶点连通、不要求共享边」，按边连通同网格算 426 壳 vs 项目口径 355，差 71；③ 质心漏「算术平均、1 位 cm」，面积加权 + 2 位重算后稳定键与清单对不上。
