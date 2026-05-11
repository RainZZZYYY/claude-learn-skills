# 笔记分类参考

## 决策树

```
对话内容
│
├─ 以后会再加工、延伸、深入理解？
│   └─ 是 → 20_笔记/领域/
│       ├─ 工具/环境相关 → 工具与环境/
│       ├─ Python 语言 → Python/
│       ├─ OpenCV → OpenCV/
│       ├─ PyTorch → PyTorch/
│       ├─ 深度学习理论 → 深度学习/
│       ├─ ROS2 → ROS2/
│       ├─ 数学/理论 → 数学基础/
│       └─ 都不匹配 → 新建领域文件夹
│
├─ 仅是今天的操作记录？
│   └─ 是 → 10_项目/项目名/
│
├─ 纯粹用于快速查阅？
│   └─ 是 → 30_资源/
│
└─ 不确定？
    └─ 00_收件箱/
```

## 分类示例

| 对话场景 | 日记产出 | 永久笔记产出 |
|---------|---------|------------|
| 搭建 WSL 环境 | `10_项目/视觉工程学习/2026-05-10_WSL环境搭建.md` | `20_笔记/工具与环境/WSL2原理.md`、`20_笔记/工具与环境/Python虚拟环境.md` |
| 学习装饰器 | `10_项目/视觉工程学习/2026-05-12_Python装饰器.md`（如果只是跟着教程敲了一遍） | `20_笔记/Python/装饰器.md`（如果真正理解了并用自己的话写了） |
| 踩了 Canny 边缘检测的坑 | `10_项目/视觉工程学习/2026-05-15_Canny阈值调试.md` | 更新已有的 `20_笔记/OpenCV/Canny边缘检测.md`，补充踩坑经验 |
| 发现一篇好文章 | — | `30_资源/CNN论文清单.md` |

## Properties 规范

依据 [Obsidian Properties 官方文档](https://help.obsidian.md/Editing+and+formatting/Properties)。

### 内置属性（可用）

| 属性 | 类型 | 用法 |
|------|------|------|
| `tags` | List | 领域标签 + 类型标签，不加 `#` |
| `aliases` | List | 中文别名、英文原名、简称 |
| `cssclasses` | List | 自定义样式（极少用） |

### 废弃属性（不用）

`tag`、`alias`、`cssclass` —— 单数形式已被官方标记为废弃。

### 自定义属性

| 属性 | 类型 | 适用笔记 |
|------|------|---------|
| `created` | Date | 所有笔记 |
| `source` | Text | 有外部来源的笔记 |
| `status` | Text | 项目笔记（`draft` / `done`） |

### 属性规则速查

- 链接必须加引号：`source: "[[某篇笔记]]"`
- 多值用 list：
  ```yaml
  tags:
    - python
    - concept
  ```
- 日期统一 `YYYY-MM-DD`
- 属性名用小写英文，值可用中文
- 标签不超过 3 个

## 标签规范

用两级标签体系：

```
领域标签：python, opencv, pytorch, deep-learning, ros2, tools
类型标签：concept, code, diary, reference, troubleshooting
```

示例：
```yaml
tags:
  - python
  - concept
```

## 命名规范速查

| 笔记类型 | 命名格式 | 例子 |
|---------|---------|------|
| 永久笔记 | `主题.md` | `装饰器.md`、`Canny边缘检测.md`、`WSL2原理.md` |
| 项目日记 | `YYYY-MM-DD_做了什么.md` | `2026-05-10_WSL环境搭建.md` |
| 速查资源 | `XX速查.md` 或 `XX模板.md` | `Git命令速查.md`、`argparse模板.md` |
| 收件箱 | `YYYY-MM-DD_主题.md` | `2026-05-10_一个想法.md` |
