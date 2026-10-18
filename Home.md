# PDT Geometry Nodes（changes only）

这个 wiki 只放两页**速查**，正文直接来自仓库里的规范文档：

| 页面 | 讲什么 | 源头 |
| --- | --- | --- |
| [选择字符串语法](Selection-Syntax) | `PDT Selection` 的选择语法：求值模型、四则运算、记号、错误与警告、与 Houdini 的差异 | `tools/pdt/docs/manual/reference/selection_syntax.md` |
| [Wrangle 语言与函数](Wrangle-Functions) | `PDT Wrangle` 的类 VEX 语言：类型、属性操作符、数学/索引/拓扑函数、控制流、不支持什么 | `tools/pdt/docs/manual/reference/wrangle_functions.md` |

## 先读这个

* **这里不是完整手册。** 完整手册在仓库的 `tools/pdt/docs/manual/`（还有 Selection Pick 拾取器、
  Node Info、Viewer Overlay、Outliner 拖放、构建标识等页）。
* **wiki 是搬运，不是权威。** 每页顶部有源头路径与 sha256；仓库里那份才是规范
  （`tools/pdt/tests/test_manual_examples.py` 会逐行执行手册里的例子，所以它必须与代码同步）。
  发现不一致就改仓库、再重新生成，别在网页上直接编辑正文。
* **想自己编一个带这两个节点的 Blender**：看[仓库首页](https://github.com/LiuJiuding/PDT-GeoNode)的 README，
  尤其是「预编译库」那一节（源码 zip 里 `lib/windows_x64` 是空的，CMake 会直接拒绝配置）。

## 相关

* [用户手册索引（源码）](https://github.com/LiuJiuding/PDT-GeoNode/blob/main/tools/pdt/docs/manual/index.md)
* [最小规范 L0（源码）](https://github.com/LiuJiuding/PDT-GeoNode/blob/main/tools/pdt/spec/README.md)
* [仓库 README（中文）](https://github.com/LiuJiuding/PDT-GeoNode/blob/main/README.zh-CN.md)

