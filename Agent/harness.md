# 记录下harness 工程一些宝藏


## SKILL / MCP

### 1. `thedotmack/claude-mem`

* **一句话总结**：**长时记忆与上下文压缩系统（Persistent Memory）**
* **核心功能**：专门解决 AI 助手（如 Claude Code、Gemini CLI）“会话断开就失忆”的痛点。它在本地后台运行，自动捕获终端会话、工具调用与执行结果，通过 AI 智能压缩为结构化的“观察记录（Observations）”并存入本地 SQLite。在新会话或切换会话时，通过 MCP 协议和检索机制，渐进式将相关历史和上下文“唤醒”注入给 AI，实现跨会话、跨天开发记忆无缝衔接。

---

### 2. `colbymchenry/codegraph`

* **一句话总结**：**代码库语义图谱与依赖关系分析器（Code Graph & Context Navigator）**
* **核心功能**：为 AI 代理提供代码库的“全局透视地图”。它深度解析多语言项目源码，提取 AST（抽象语法树）、函数调用关系、类型定义和模块依赖，构建出统一的语义图谱（Code Graph）。AI 助手在处理复杂重构或跨文件 Bug 时，无需逐个盲读文件，通过 `codegraph` 就能一键查询“某个函数被谁调用、改动它会影响哪些上下游模块”，大幅提升 AI 复杂工程理解力。

---

### 3. `mattpocock/skills`

* **一句话总结**：**可复用的 AI 代理技能包管理器与运行框架（Composable Agent Skills）**
* **核心功能**：由著名 TS 专家 Matt Pocock 开发，旨在将 AI 代理的零散能力打包为**高内聚、可组合的“技能（Skills）”**。它不仅仅是简单的 MCP 工具定义，还封装了业务逻辑、提示词模板、状态管理、错误重试机制以及类型安全（TS 强类型约束）。它让开发者可以像安装 npm 包一样，为 Claude Code 或定制 AI Agent 快速装配“搜索代码、操作 Git、运行测试、重构”等一整套封装好的模块化专业技能。


---------

除了前面提到的 `claude-mem`、`codegraph` 和 `skills`，在当前的 AI 编程 Agent 生态中，针对 **MCP (Model Context Protocol)**、终端 Agent 以及 **Harness（工具底座 / 上下文优化层）** 领域，还有几款非常流行且备受开发者欢迎的 Harness 及核心组件推荐。

我们可以把它们按功能和定位分为三类：

---

### 一、 上下文压缩与“Token 节流” Harness (Progressive Disclosure)

AI 编程助手最大的痛点除了“失忆”，就是 **“Token 烧得太快”**（海量终端日志、测试输出或依赖树塞爆上下文）。这类 Harness 专注于在工具输出到达 LLM 之前进行智能拦截、过滤和渐进式披露。

#### 1. Headroom (`Headroom`) —— 工具输出与 RAG 智能压缩器

* **定位**：智能内容压缩层（Content-Aware Compression Harness）
* **核心功能**：
在 AI 运行编译、测试、巨型 `git diff` 或 `bash` 命令时，普通 AI 会一次性读入几万行冗余文本。Headroom 作为 **HTTP 代理、库或 MCP 服务** 挂载在 Agent 前面：
* **语义化截断**：提取堆栈核心、报错关键行、JSON 冗余结构压缩，过滤掉大量无效进度条和重复日志。
* **降本增效**：号称能帮 AI 编程 Agent **降低 20%~60% 的 Token 消耗**，同时保持 AI 的代码修复准确率。


* **适用场景**：AI 频繁运行复杂 CI/CD、跑巨型测试套件、操作大规模文件时，作为底座节约 Token。

#### 2. context-mode (`context-mode`) —— 跨平台沙箱与上下文优化层

* **定位**：沙箱过滤与会话记忆持久化 Harness
* **核心功能**：
* **输出沙箱化（Sandboxing）**：将工具运行结果先在本地沙箱拦截，利用其专属过滤规则，声称可将传递给模型的工具输出体积减少高达 **98%**。
* **跨平台会话共享**：支持通过 MCP 和 hooks，在 Cursor、Claude Code、VS Code 等 17 个不同的 AI Agent 客户端之间，跨平台持久化和流转会话记忆与状态。



---

### 二、 规则与知识引导 Harness (Repo Briefing & Prompting)

如何让 AI 助手一进项目就知道“这属于哪个微服务、应该遵守什么规范、不应该乱改什么”？

#### 3. `agents.md` 规范 (Open Format) —— 仓库级 Agent 简报与引导底座

* **定位**：轻量级、多层级 Agent 引导协议 (Repository-Scoped Agent Briefings)
* **核心功能**：
* **目录级上下文隔离**：允许你在项目根目录及子目录中嵌套放置 `AGENTS.md` 配置文件（类似于更现代、结构化的 `.cursorrules`）。
* **按需加载**：当 AI 助理在 `/src/auth` 目录工作时，只会读取该目录下的 `AGENTS.md` 规则；跨越到 `/src/db` 时，再按需加载该模块规则。
* **跨工具原生支持**：已被 Codex、Cursor、Claude Code、Copilot 等主流 Agent 广泛解析，是目前管理大型代码库指令的标准 Harness 格式。



#### 4. `awesome-cursorrules` (及规则自动化套件) —— 代码风格与最佳实践库

* **定位**：面向 IDE / Agent 的规则与技能框架
* **核心功能**：
* 不仅是单纯的提示词集合，它通过结构化、模块化的 `.cursorrules` 文件，为 Agent 提供特定技术栈（如 PyTorch、Next.js、Rust、Go）的专属指令、架构禁忌与 API 陷阱。
* 配合自动化工具，可以让 Agent 在新建或重构任务时，强制对齐团队技术规范。



---

### 三、 核心 MCP 基础能力组件 (Tool & Capability Harness)

AI Agent 需要真正“长手长脚”去操作环境。

#### 5. `Sequential Thinking` (思维序列化组件)

* **定位**：推理与步进式规划 MCP
* **核心功能**：
* 这是 Anthropic 官方及社区极力推荐的推理增强 Harness。它给 AI 提供了一个“显式思考过程”的工具。
* 当面对复杂重构时，AI 不再“拍脑门直接改”，而是强迫模型通过 `thought_sequence`（分析现状 -> 评估副作用 -> 验证假设 -> 确定执行），极大降低了代码 Agent 产生幻觉和越改越乱的概率。



#### 6. `Puppeteer / Browserbase MCP` —— 浏览器交互与本地渲染 Harness

* **定位**：端到端 Web 测试与运行底座
* **核心功能**：
* 给 AI 编程助手配上一双“眼睛”和“手”。
* Agent 写完前端代码或修复了 Web Bug 之后，通过该 MCP 启动无头浏览器，打开本地 localhost 页面、点击按钮、截图并验证 UI 是否正常。



---

### 总结：如何组合使用这些 Harness 组件？

在搭建或定制开发环境时，主流的“神装”搭配思路：

1. **大脑与记忆底座**：用 **`thedotmack/claude-mem`** 让 AI 记住前天和跨会话的讨论决策。
2. **代码图谱透视**：用 **`colbymchenry/codegraph`** 让 AI 秒懂庞大代码库的调用拓扑关系。
3. **架构规则守卫**：用 **`agents.md`** 分级约束 AI 不要违背项目规范。
4. **Token 瘦身器**：用 **`Headroom`** 过滤终端冗长日志和测试报错，防止上下文瞬间爆掉。
5. **行为动作集**：用 **`mattpocock/skills`** 或 **官方 MCP 集合** 赋予 AI 精准控制 Git、测试和 Docker 的能力。