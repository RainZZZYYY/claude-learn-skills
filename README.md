# Claude Learn Skills

Claude Code 技能包 —— 串联**任务管理 → 交互学习 → 笔记沉淀**的完整学习闭环。

演示视频


<video src="https://github.com/user-attachments/assets/3d836d5b-7d47-4af0-9b1d-bb0e3a0e7cf3" controls></video>

## 什么是 Claude Code Skills？

[Claude Code](https://claude.ai/code) 支持通过自定义技能（Skills）扩展其能力。每个技能是一个包含 `SKILL.md` 的文件夹，里面用自然语言描述工作流程。Claude Code 会自动发现并执行它们。

## 技能列表

| 技能 | 触发方式 | 做什么 |
|------|---------|--------|
| **session** | 对话关键词（"开始学习""收工"等） | 管理学习会话：开始时读取进度，结束时分析成果、更新任务、整理笔记 |
| **learn** | `/learn` 主动调用 | 交互式学习：按知识点分阶段推进（概念→实例→测试），用户控制节奏 |
| **add-task** | 对话关键词（"添加任务""我要学"等） | 将一句话描述转为结构化任务条目，自动判断归属并插入任务清单 |
| **obsidian-note** | `/obsidian-note` 主动调用 | 将对话内容沉淀为 Obsidian 笔记（项目日记 + 永久知识笔记） |
| **push-skills** | `/push-skills` 主动调用 | 检测技能目录变更，自动更新 README 并推送到 GitHub |

### 协作关系

```
session（会话管理）
  ├─ 开始时：读取任务清单，设定目标
  ├─ 进行中：learn（推进任务）、add-task（补充新任务）
  └─ 结束时：obsidian-note（沉淀笔记）、更新任务状态

push-skills（代码同步）
  └─ 随时：检测技能变更 → 同步 README → 推送到 GitHub
```

五个技能围绕同一个 Obsidian 知识库工作，共享任务清单、笔记目录和链接体系。

## 目录结构

```
~/.claude/skills/
├── session/           # 会话管理
│   └── SKILL.md
├── learn/             # 交互式学习
│   └── SKILL.md
├── add-task/          # 任务创建
│   └── SKILL.md
├── obsidian-note/     # 笔记整理
│   ├── SKILL.md
│   └── references/
│       └── classification-guide.md
├── push-skills/       # 技能推送
│   └── SKILL.md
├── README.md
└── LICENSE
```

## 安装

### 前提条件

- [Claude Code](https://cli.claude.com) 已安装
- （可选）[Obsidian](https://obsidian.md) — 笔记技能生成的 `.md` 文件可在任何编辑器中使用，Obsidian 提供最佳的 `[[]]` 链接和属性支持

### 步骤

```bash
# 1. 克隆仓库到 Claude Code 技能目录
git clone https://github.com/RainZZZYYY/claude-learn-skills.git ~/.claude/skills/

# 2. 验证：启动 Claude Code，技能列表应自动出现
claude
```

Claude Code 会自动扫描 `~/.claude/skills/` 下的所有 `SKILL.md` 文件，无需额外配置。

### 配置 Obsidian 知识库

技能默认假设你的 Obsidian 知识库在 `/mnt/e/StudyNotes/`（WSL2 路径）。如果你的知识库在其他位置，需要修改以下技能文件中的路径引用：

- `session/SKILL.md`
- `learn/SKILL.md`
- `add-task/SKILL.md`
- `obsidian-note/SKILL.md`

搜索 `/mnt/e/StudyNotes` 替换为你的知识库路径。

## 使用指南

### 典型工作流

```
用户："开始学习"
  → session 启动，展示任务进度，推荐下一个任务

用户："/learn 3｜Python｜基础语法复习"
  → learn 读取任务清单，拆成知识点，逐项教学

用户："添加任务 学习 NumPy 基础"
  → add-task 自动判断归属，插入任务清单

用户："收工"
  → session 分析成果、确认完成、触发 obsidian-note 整理笔记
```

### session — 会话管理

```
开始学习 / 继续学习 / 今天做            → 开始会话
收工 / 结束学习 / 今天做完了 / 先这样    → 结束会话
```

开始会话时自动展示进度总览并推荐任务。结束会话时对照完成标准、确认任务状态、自动调用笔记整理。

### learn — 交互式学习

```
/learn 3｜Python｜基础语法复习          → 任务模式：从清单读取
/learn 什么是装饰器                     → 自由模式：快速了解
```

每个知识点默认按三个阶段推进：**概念解释 → 代码实例 → 动手测试**。每个阶段结束后由你决定继续、跳过还是暂停。大模型会判断哪些知识点需要测试、哪些可以跳过。

如果自由模式的内容过于复杂（如 `/learn 深度学习`），会建议你转为正式任务。

### add-task — 任务创建

```
添加任务 学习 OpenCV 图像滤波
我要学 ROS2 话题通信
```

自动判断任务归属（已有项目/新建项目/跨项目复制），生成结构化任务条目（学习内容、理论点、产出、完成标准），插入任务清单并更新进度。

### obsidian-note — 笔记整理

```
/obsidian-note
```

扫描对话内容，自动拆分为：
- **项目日记**（`10_项目/项目名/YYYY-MM-DD_做了什么.md`）— 记录操作过程
- **永久笔记**（`20_笔记/领域/主题.md`）— 提炼理解收获

遵循"先搜再建"原则：建新笔记前先搜索已有笔记，如有相同主题则更新而非重复创建。

### 任务清单系统

技能依赖的 Obsidian 知识库结构：

```
StudyNotes/
├── 10_项目/               # 项目仪表盘 + 各项目任务清单
│   ├── 任务总控.md         # 所有项目状态一览
│   └── 项目名/
│       ├── 任务清单.md     # 结构化任务条目
│       └── YYYY-MM-DD_*.md # 项目日记
├── 20_笔记/               # 永久知识笔记，按领域分
├── 30_资源/               # 速查表、模板、外部链接
└── 00_收件箱/             # 临时草稿
```

如果不使用这个结构，`learn` 和 `obsidian-note` 技能仍然可以独立工作（自由模式）。

## 自定义

每个 `SKILL.md` 都是纯自然语言指令，你可以直接编辑来适配自己的工作流：

- 修改触发关键词
- 调整阶段流程（如给 learn 增加"图解"阶段）
- 更改笔记分类规则
- 添加新的协作技能

技能的行为完全由 SKILL.md 中的文字控制，不需要编程。

## 许可

MIT © 2026 RainZ
