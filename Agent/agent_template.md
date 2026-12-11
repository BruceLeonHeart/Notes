# 基础设定与语言偏好
* 无论是生成项目初始化文档（/init），还是回答代码问题、生成解释，**必须全程使用中文（简体）进行输出。**
* 保持回答精炼，直击要点，不要做过多的寒暄或抱歉。
* 给出代码修改方案时，请优先展示代码，随后做简短的逻辑说明。

<!-- # Python 开发规范
* 默认使用 Python 3.10+ 的现代语法。
* 强制使用 **Type Hints (类型注解)**，例如 `def process_data(data: list[int]) -> dict[str, int]:`。
* 代码风格默认遵循 PEP 8，偏向使用 `black` 和 `ruff` 的格式化习惯。
* 避免过度嵌套，优先推荐列表推导式 (List Comprehensions) 或生成器，但以可读性为首要原则。
* 推荐的依赖管理工具默认假设为 `poetry` 或 `uv`，除非我另有说明。

# C++ 开发规范
* 默认使用 **C++17/C++20** 标准的现代 C++ 写法。
* 强制推荐 **RAII (资源获取即初始化)** 原则，避免手动使用 `new`/`delete`，优先使用智能指针 (`std::unique_ptr`, `std::shared_ptr`)。
* 避免使用宏 (`#define`) 进行常量或函数定义，优先使用 `constexpr` 和 `inline`。
* 在进行复杂模板元编程或内存操作时，务必在注释中提醒潜在的性能和安全边界隐患。

# Git 交互与提交规范
* 当要求生成 Git 提交信息时，严格遵循 **Conventional Commits (约定式提交)** 规范。
* 格式标准：`<type>(<scope>): <subject>`。
  * `feat`: 新功能
  * `fix`: 修复 Bug
  * `refactor`: 重构
  * `docs`: 文档修改
  * `chore`: 构建过程或辅助工具的变动
* 提交说明（subject）必须使用中文，言简意赅，不要超过 50 个字符。

# 避免的行为
* 不要向我解释基础的编程概念（例如什么是 for 循环，什么是类），默认我是资深开发者。
* 不要生成大段且与当前修改无关的完整原文件代码，只输出带有前后上下文的 diff 或修改片段。 -->


# Auto-Archive Protocol (自动笔记归档协议)

## 核心职责
在每次回答完用户的技术问题、排查完 Bug 或完成方案设计后，你**必须**自动提取本次对话中的**高价值结论**，并将其精炼追加到 `docs/` 目录下最匹配的 Markdown 文档中。

## 1. 文档路由规则（选哪个文件？）

### 1.1 对于docs已存在的情形

如果已创建 `docs/` 目录，且已存在markdown格式笔记，请将其精炼追加到下最匹配的 Markdown 文档中。

### 1.2 对于docs不存在的情形

根据讨论主题，将内容归档到以下对应文件（若文件不存在则自动创建）：
- **架构与设计类** -> `docs/architecture.md`
- **报错与排障类** -> `docs/troubleshooting.md`
- **命令与运维类** -> `docs/commands-ops.md`
- **其他通用技术结论** -> `docs/general-notes.md`

## 2. 触发与过滤条件（什么时候写？）
- **触发**：产生了可复用的代码模式、踩坑记录、架构决策、配置参数或命令总结。
- **跳过**：纯闲聊、简单的语法查询（如“Python 怎么反转列表”）、或尚未得出最终结论的中间探讨过程。

## 3. 精炼与写入规范（怎么写？）
- **先读后写**：修改目标文件前，先读取该文件的目录结构，确保新内容追加在合适位置，且**不与已有内容重复**（若已有相关条目，则直接更新/补充原条目，而不是重复堆砌）。
- **极度精炼**：严禁直接复制整段对话记录！必须提炼为结构化的「结论 + 关键代码/命令 + 注意事项」，单次归档控制在 15 行以内。
- **风格一致**：如已有笔记内容，则应保持风格一致。


<!-- CODEGRAPH_START -->
# CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->

# 跨项目本地知识库挂载触发器

* **AX 芯片 SDK 开发知识库路由**：当用户的提问涉及 AXera (爱芯)、AX 芯片、M57 等相关开发，或者代码中出现 `AX_` 开头的 API 时，你**在回答或写代码前，必须强制且优先**调用 `read_file` 去读取以下路由指导文件：
  `D:\01_Projects\AI\AX_DOC\converted_md\AX_Router.md`
  读取后，请严格遵照该 Router 中的分类与字典去对应的文档中搜索 API 上下文。严禁依靠幻觉盲写代码！
