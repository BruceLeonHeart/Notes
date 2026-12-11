# 如何写好 AGENTS.md / GEMINI.md / CLAUDE.md

> 类型：concept
> 一句话：这类文件是每次对话全量加载的行为契约，不是知识库，只放高信噪比指令

## 是什么

`AGENTS.md`、`GEMINI.md`、`CLAUDE.md` 这类文件是 **Agent 每次对话都会全量加载进 System Prompt** 的项目级指令。它的角色是《工程规范手册》，不是《百科全书》。

**核心原则：只放"行为契约"，不放"知识内容"。**

应该放的四类内容：

| 类别 | 说明 | 例子 |
| --- | --- | --- |
| 项目架构与目录地图 | 一句话定位 + 核心目录索引 | "Next.js 15 + TypeScript"、`backend/app/api/` 是路由 |
| 常用命令与工作流 | 构建/测试/Lint 命令 + 完成标准 | `npm run test:unit`、改完必须跑单测 |
| 代码规范与红线 | 命名约定、禁忌 | 禁止 `any`、禁止改 `migrations/` |
| 踩坑记录 | 项目特有的反直觉设计 | "时区统一 UTC，不要调本地时间函数" |

**最佳长度：100~300 行。**

## 为什么

这类文件每次对话、每个 turn 都会全量加载。塞冗余内容有两个副作用：

1. **Token 浪费**：每轮对话都重新计费几千行，直接吃掉上下文窗口。
2. **注意力分散（Context Rot）**：无关信息太多导致模型注意力被稀释，执行简单的改文件、排查构建错误时反而降低准确率。

**深度文档应该用"二级检索架构"按需加载**：

- **一级索引（AGENTS.md）**：常驻上下文，只留一句指针——"算法推导见 `docs/algorithm.md`"。
- **二级文档（docs/*.md）**：Agent 遇到相关任务时才主动 `read_file` 去读，平时不占上下文。

## 例子

### 标准模板

```markdown
# Project Context
基于 Python (FastAPI) + React 的内部数据分析平台。

## Directory Structure
- `backend/app/api/`：路由与接口定义
- `backend/app/services/`：核心业务逻辑
- `frontend/src/components/`：通用 UI 组件
- `docs/`：架构设计与技术笔记（按需查阅）

## Commands
- 后端测试：`pytest backend/tests`
- 前端检查：`cd frontend && npm run lint && npm run build`

## Coding Standards
- Python 函数必须有完整 Type Hints；TypeScript 禁用 `any`
- 所有数据库 I/O 必须 `async/await`
- 改后端逻辑后必须跑对应 pytest 验证
- 禁区：未经授权不修改 `.env.example` 或生产配置

## Knowledge Index
- SQL 调优策略：`docs/sql-tuning-notes.md`
- 坐标系与几何映射：`docs/architecture/coordinate_systems.md`
```

### 内容边界对比

| 维度 | AGENTS.md / GEMINI.md / CLAUDE.md | 独立技术文档 |
| --- | --- | --- |
| 角色 | 行动指南 / 操作备忘 | 设计白皮书 / 深度源码拆解 |
| 加载机制 | 每次全量加载（常驻） | 按需查找（用到才读） |
| 篇幅 | 100~300 行，高信噪比 | 不限篇幅，公式/图表全收 |
| 典型内容 | 编译命令、路径避坑、代码规约 | 差分查找表推导、8 邻域算法、LMA 矩阵构造 |

### 深度笔记放哪里

把长篇技术拆解放到独立文件，在 AGENTS.md 里只留指针：

```markdown
## Knowledge Index
- 鸟瞰图生成、差分查找表、块匹配算法的数学推导：`CODE_WALKTHROUGH.md`
- 坐标系与几何映射：`docs/architecture/coordinate_systems.md`
```

当 Agent 被问到"帮我改块匹配的二次抛物线拟合公式"时，它会主动去读 `CODE_WALKTHROUGH.md` 的对应章节，既精准又省 Token。

## 坑

- **把教程/逐行代码拆解塞进去**：这是最常见的错误。教程类内容应该独立成文，AGENTS.md 只留索引指针。
- **红线写得太抽象**："注意代码质量"没用，要写"禁止使用 `any`"、"禁止修改 `migrations/` 下的历史文件"这种可执行的约束。
- **命令写了但没写完成标准**：只写 `npm test` 不够，要写"修改逻辑后必须运行单测并确保通过"，Agent 才知道什么时候算完。
- **目录索引只列目录不列入口文件**：Agent 知道 `services/` 是业务逻辑，但不知道入口函数叫什么，还是会瞎找。关键文件路径要写全。
- **每次对话都全量加载意味着不能放敏感信息**：API key、内网地址、密码不能出现在这类文件里——它会被每轮对话发给模型 API。
- **不同 Agent 工具文件不互通**：`AGENTS.md` 是跨工具通用标准，`GEMINI.md` 是 Gemini 专用，`CLAUDE.md` 是 Claude Code 专用。同一项目如果混用多种 Agent，建议写 `AGENTS.md` 作为主文件，其他工具的文件只放工具特有配置。
