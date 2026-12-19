# Tripo3D 白模质检系统规划（外部输入，存档待评估）

> 一句话：外部输入的 Tripo3D 白模质检规划，**未经本项目验证**；只作需求清单与设计参考，用来和自建判据逐条对照，避免重复造轮子。
> 服役：归档
> 来源：用户于 2026-12-13 提供的 GPT 输出
> 状态：只读参考不参与门禁；存档待评估，评估结论见 `2026-12-13-defect_census.md` §三十一.31

---

## 核心目标

1. 自动发现模型几何问题。
2. 检查模型拓扑、结构和完整性。
3. 检查比例、尺寸、厚度和空间关系。
4. 检查模型是否存在破面、漏面、自交、法线错误。
5. 自动生成检查报告和问题标记。
6. 最终让 AI 参与视觉判断，识别机器规则难以判断的问题。

建议技术栈：Python + Blender + trimesh + Open3D + PyVista。

## 一、整体技术架构

五层，而不是把所有检查逻辑塞进一个 Python 文件。

**输入层：Tripo3D 模型**（GLB / GLTF / OBJ / FBX / STL）

1. **文件解析层**：Blender Python API · trimesh —— 文件读取、Mesh / Object 提取、材质和场景信息
2. **几何检测层**：trimesh · Open3D · NumPy —— 拓扑检测、法线检测、自交检测、破面与非流形检测、尺寸及比例检测
3. **视觉检测层**：Blender Render · OpenCV · AI Vision —— 多视角截图、外观完整性、结构合理性、形体缺失判断
4. **质量评估层**：Python · 规则引擎 —— 自动评分、严重程度分级、问题定位、检查规则配置
5. **输出层**：JSON 结构化报告、HTML 可视化报告、缺陷截图、3D 问题定位、PASS / WARNING / FAIL

## 二、语言选择

以 Python 为主，第一版不建议 C++ / Java。

| 语言 | 用途 | 优先级 |
|---|---|---|
| Python | 检查核心、数据处理、报告 | 必须 |
| Blender Python | 3D 场景解析、渲染、几何操作 | 必须 |
| JavaScript / TypeScript | 后续 Web 检查界面 | 第二阶段 |
| C++ | 高性能几何算法扩展 | 暂不需要 |
| GLSL | GPU 几何处理 | 暂不需要 |

理由：3D 生态成熟、可直接控制 Blender 无界面批量检查、易与 AI 视觉模型结合。

## 三、依赖库设计

**A. 核心 3D 处理**

| 依赖 | 负责内容 | 优先级 |
|---|---|---|
| Blender Python API（bpy） | 场景解析、Mesh 检查、法线、渲染、多视角截图 | 核心 |
| trimesh | 网格拓扑、连通组件、包围盒、体积、面积、网格基本属性 | 核心 |
| Open3D | 点云、采样、距离计算、几何分析 | 推荐 |
| NumPy / SciPy | 向量运算、空间计算、统计分析 | 核心 |

**B. 几何检测**

| 依赖 | 负责内容 |
|---|---|
| PyMeshLab | 网格清理、拓扑分析、网格质量 |
| python-fcl | 碰撞和距离检测（需额外配置） |
| CGAL | 高精度几何算法（后期选用） |
| OpenCV | 截图分析、图像特征检查 |

> 注意：`trimesh.is_watertight` 可以检查网格是否闭合，但不能直接等同于所有破面或自交检测。自交需要专门的三角形相交检测算法。

**C. 报告和数据处理**

- Pydantic：检查结果的数据结构
- Jinja2：HTML 报告生成
- Plotly：检测数据可视化
- Pillow：截图及图片处理
- PyYAML：自定义检查规则

**D. 可选 AI 模块**

- 多模态视觉模型：判断外观缺陷和结构合理性
- SAM 类分割模型：辅助识别局部区域
- PyTorch：后续训练专用 3D 缺陷识别模型

> 不建议第一版就引入大型 AI 模型。先把确定性几何检查做好，再让 AI 补充判断。

## 四、检查项目（六大类）

**1. 拓扑完整性**
非流形边（Non-manifold）· 孤立顶点 · 重复面 · 退化三角面 · 网格连通组件异常

**2. 表面质量**
法线方向错误 · 面片翻转 · 表面异常 · 自相交 · 非预期孔洞

**3. 尺寸与比例**
长宽高比例 · 物体整体尺寸 · 局部结构比例 · 模型中心偏移 · 坐标轴与朝向

**4. 几何完整性**
结构缺失 · 异常断裂 · 不合理薄片 · 悬空结构 · 局部几何塌陷

**5. 结构关系**
部件互相穿插 · 部件间意外分离 · 结构连接不合理 · 内部重叠 · 组件间距异常

**6. 视觉质量**
正面/侧面/背面外观 · 轮廓异常 · 局部形体缺失 · 左右结构不对称 · 视觉上不合理的结构

> **重要区别**：几何正确不代表模型质量合格。一个人物模型可能没有任何拓扑错误，但手指粘连、耳朵缺失、眼睛不对称、衣服与身体融合。这类问题需要视觉分析和语义规则辅助。

## 五、项目结构

```
tripo3d_qa/
├── main.py
├── config/
│   ├── default.yaml
│   └── rules.yaml
├── core/
│   ├── loader.py
│   ├── analyzer.py
│   └── result.py
├── checks/
│   ├── tools/geometry/topology.py
│   ├── normals.py
│   ├── geometry.py
│   ├── dimensions.py
│   ├── intersections.py
│   └── visual.py
├── render/
│   ├── camera.py
│   ├── snapshots.py
│   └── annotations.py
├── reports/
│   ├── json_report.py
│   └── html_report.py
├── assets/ input/ output/
└── requirements.txt
```

执行流程：读取模型 → 识别场景和网格 → 基础数据统计 → 拓扑检查 → 几何检查 → 尺寸比例检查 → 自交与结构检查 → 生成六个方向截图 → AI 视觉复核 → 综合评分 → 输出质检报告

## 六、MVP 示例代码

```python
import trimesh
import numpy as np
import json
from pathlib import Path


def inspect_model(file_path):
    model = trimesh.load(file_path, force="scene", process=False)
    results = {
        "file": str(file_path),
        "objects": [],
        "summary": {"total_vertices": 0, "total_faces": 0, "issues": []}
    }

    for name, mesh in model.geometry.items():
        if not isinstance(mesh, trimesh.Trimesh):
            continue
        issues = []
        vertices = len(mesh.vertices)
        faces = len(mesh.faces)
        if not mesh.is_watertight:
            issues.append("NON_WATERTIGHT")
        if not mesh.is_winding_consistent:
            issues.append("INCONSISTENT_WINDING")
        degenerate = int(np.sum(mesh.area_faces < 1e-10))
        if degenerate > 0:
            issues.append("DEGENERATE_FACES")
        components = mesh.split(only_watertight=False)
        if len(components) > 1:
            issues.append("MULTIPLE_COMPONENTS")
        bounds = mesh.bounds
        dimensions = (bounds[1] - bounds[0]).tolist()

        results["objects"].append({
            "name": name, "vertices": vertices, "faces": faces,
            "watertight": bool(mesh.is_watertight),
            "winding_consistent": bool(mesh.is_winding_consistent),
            "degenerate_faces": degenerate,
            "components": len(components),
            "dimensions": dimensions, "issues": issues,
        })
        results["summary"]["total_vertices"] += vertices
        results["summary"]["total_faces"] += faces
        results["summary"]["issues"].extend(issues)
    return results


if __name__ == "__main__":
    result = inspect_model("input/model.glb")
    Path("output").mkdir(exist_ok=True)
    with open("output/report.json", "w", encoding="utf-8") as f:
        json.dump(result, f, ensure_ascii=False, indent=2)
    print(json.dumps(result, ensure_ascii=False, indent=2))
```

> 这是第一版基础检查器，不是完整质检器。多组件并不一定是错误，开放表面也不一定是缺陷。具体是否 FAIL，需要根据模型用途和检查规则判断。

## 七、载体选择

**方案 A：命令行工具 CLI**（推荐起步）——开发最快、方便批量、易接入 Tripo3D 导出流程、适合自动化测试

**方案 B：桌面端质检软件** —— Python + PySide6 + VTK/PyVista + Blender 后台引擎；拖入模型、实时查看缺陷、点击定位

**方案 C：Web 在线质检平台** —— FastAPI + Three.js + Python 检查引擎 + Blender Headless 渲染；适合团队协作与云端批量

结论：先做 A，算法验证成熟后再说 B / C。

## 八、报告形态

不只输出 PASS/FAIL，还要包含缺陷位置、严重程度和证据。

示例：

| 项目 | 检测结果 | 等级 |
|---|---|---|
| 拓扑完整性 | 存在非流形边 | 严重 |
| 法线方向 | 局部方向异常 | 警告 |
| 模型比例 | 符合设定范围 | 通过 |
| 视觉完整性 | 局部结构缺失疑似 | 待复核 |

附加输出：缺陷位置坐标、缺陷区域截图、原始模型文件、修复建议、HTML / JSON 报告。

## 九、语义质检规则（关键）

不同模型的合格标准完全不同：

| 模型类型 | 重点检查 |
|---|---|
| 人物模型 | 五官、四肢、手指、比例 |
| 动物模型 | 四肢数量、头身结构、对称性 |
| 产品模型 | 外形完整、结构、厚度 |
| 建筑模型 | 墙体、门窗、空间关系 |
| 道具模型 | 轮廓、部件完整性、连接关系 |

> 不能仅凭面数、顶点数和网格闭合情况判断模型好坏。

## 十、GPT 反问的五个问题

1. 主要检查哪种白模？（人物 / 动物 / 产品 / 建筑 / 全部）
2. 质检目的是什么？（判断是否重新生成 / 3D 打印 / 游戏动画 / 是否贴合参考图 / 全部）
3. 以什么形式运行？（本地脚本 / Blender 插件 / Windows 桌面 / Web 平台）
4. Tripo3D 导出什么格式？（GLB / OBJ / FBX / STL / 多种）
5. 达到什么程度？（基础几何 / 几何 + AI 视觉 / 几何 + AI + 修复建议）
