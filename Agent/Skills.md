# Agent Skills 库与 SOP 工作流

> 类型：concept
> 一句话：Agent Skills 库与 SOP 工作流

Matt Pocock 的 `mattpocock/skills` 是一个专为真实工程环境设计的 **AI 代理技能库（Agent Skills）**。与那些试图包揽软件开发全流程的 AI 框架（如 GSD、BMAD 或 Spec-Kit）不同，该仓库强调**开发者的绝对控制权**与**工作流的可组合性**。它将人类几十年的传统软件工程经验（如 TDD、DDD）转化为 AI 可以理解和执行的标准操作程序（SOP）。

### 1. 核心设计理念与解决的四大痛点

作者总结了目前开发者在使用 Claude Code、GitHub Copilot 等 AI 编程助手时最常见的四种“失败模式”，并为其量身定制了解决方案：

* **痛点一：需求不对齐（AI 没懂你的意思却开始写代码）**
* **问题**：你认为 AI 懂了，结果它交付了完全偏离预期的代码。
* **应对技能**：提供 `/grill-me` 和 `/grill-with-docs`。调用后，AI 不会立刻写代码，而是转变为“提问者”，对你的需求进行连珠炮式的反问和深挖，直到双方对齐所有边界条件。


* **痛点二：沟通成本过高（AI 过于啰嗦且不懂行话）**
* **问题**：AI 每次进入项目都像个局外人，不懂团队的专业术语，导致消耗大量上下文。
* **应对技能**：借鉴领域驱动设计（DDD）中的“统一语言”。在使用 `/grill-with-docs` 对话时，AI 会自动提炼项目专属术语，并持续更新到 `GLOSSARY.md` 和架构决策记录（ADRs）中。后续交互将极其高效。


* **痛点三：生成的代码跑不通（缺乏反馈盲目生成）**
* **问题**：AI 写代码速度极快，但如果没有反馈循环，很容易产出垃圾代码。
* **应对技能**：提供 `/tdd` 技能，强制 AI 遵循测试驱动开发的“红-绿-重构”循环（先写失败的测试，再写实现，最后重构）。此外，`/diagnosing-bugs` 技能将 Debug 过程规范为严谨的分阶段排查循环，而非盲目尝试。


* **痛点四：加速架构腐化（屎山代码制造机）**
* **问题**：AI 极大地加速了代码堆砌，导致项目迅速变成难以维护的“大泥球”。
* **应对技能**：提供 `/improve-codebase-architecture`。它像一个架构师，定期扫描代码库，寻找可以优化的模块，生成直观的可视化 HTML 报告；而 `/to-spec` 则在动手修改前，强制梳理出技术规范。



### 2. 核心技能 (Skills) 工作流解析

该仓库将技能分为两类：**User-invoked（用户主动调用的编排技能）** 和 **Model-invoked（AI 根据场景自动调用的执行技能）**。以下是开发者日常使用中最核心的几个命令：

* **项目初始化**
* `/setup-matt-pocock-skills`：在新仓库中运行一次，配置 Issue 追踪器（如 GitHub/GitLab）、状态标签以及文档存放位置。


* **需求与规划阶段**
* `/ask-matt`：不知道该用什么工作流时，直接问它，它充当整个技能库的路由向导。
* `/to-spec`：不进行提问，直接将你们刚才聊天的内容总结为一份正式的技术规范（Spec），并推送到 Issue 中。
* `/to-tickets`：将宏大的规划拆解为带有阻塞依赖关系（Blocking edges）的细粒度工单（Tickets）。


* **开发与审查阶段**
* `/implement`：根据 Spec 或工单执行开发。它会自动在合适的接缝处驱动 `/tdd`，并在提交代码前自动调用 `/code-review`。
* `/triage`：通过状态机流转的方式，帮助你快速分类和处理项目中的 Issues。



### 3. 支持的 AI 生态与部署方式

该技能库不绑定单一模型，支持极广，且安装过程只需 30 秒：

1. **原生插件集成**：
* **Claude Code**：`claude plugin install mattpocock-skills@claude-plugins-official`
* **GitHub Copilot (CLI & VS Code)**：通过 `copilot plugin` 命令无缝集成。
* **Codex**：支持通过 marketplace 直接添加。


2. **通用 IDE/编辑器支持**：
* 支持 **Cursor、Windsurf、Devin** 等热门 AI 编辑器，甚至是普通的终端工具。通过命令 `npx skills@latest add mattpocock/skills`，脚本会将这些技能文档以可编辑的本地文件形式（例如存放在 `.agents` 目录中）复制到你的项目中，AI 会自动读取这些 prompt 指令。



### 4. 技能列表和使用
#### 一、已安装的技能列表

#####  1. 工程与架构开发（Engineering）
   * ask-matt：不知道当前任务该用哪个流程时，向其咨询最佳匹配技能
   * code-review：双维度代码审查（规范 Standards + 需求 Spec 双并行评审）
   * codebase-design：深度模块设计与接口打磨词汇库
   * diagnosing-bugs：疑难 Bug 与性能退化的结构化排查诊断
   * domain-modeling：领域模型沉淀、术语词汇表（GLOSSARY）与架构决策记录（ADR）
   * implement / implement-spec：根据 Spec 需求文档或 Tickets 进行落地编码实现
   * improve-codebase-architecture：全库扫描深层优化机会并生成可视化 HTML 报告
   * pr：自动生成结构化、高质量的 Pull Request 描述
   * prototype：快速构建抛弃型原型验证技术可行性
   * research：深入权威来源调研技术方案并沉淀为 Markdown 报告
   * retro：编码会话复盘与总结
   * tdd：测试驱动开发流程（Red-Green-Refactor 循环）
   * to-spec：把当前对话内容沉淀为完整的工程需求规范（Spec）
   * to-tickets：把方案或对话切分成带有依赖关系的追踪任务（Tickets）
   * triage：Issue 与外部 PR 的自动化分拣、标签与校验
   * wayfinder：拆解跨多会话的大型复杂任务
   * wizard：自动生成交互式 Bash 引导脚本（用于人工配置凭证、云资源等场景）
   * setup-matt-pocock-skills：为当前仓库初始化关联的 Issue Tracker 和标签体系

#####  2. 生产力与协作（Productivity）
   * grill-me / grilling：高强度质询面试，极限压力测试你的设计或思路
   * grill-with-docs：在边质询边反思的同时生成 ADR 与术语表
   * handoff：将当前会话状态压缩为标准交接文档，供其他会话或 Agent 继续
   * teach：在当前工作区内向你深入讲解特定技术概念或技巧
   * to-questionnaire：把难以决策的问题转化为结构化问卷
   * wait-what：快速叫停上一步并重新梳理表达思路
   * writing-for-agents：为 AI Agent 编写规则与提示词文档

  ---

#### 二、如何使用

在后续与 Gemini CLI 对话时，你可以直接通过名称或意图调用这些能力，例如：

   -  项目首次初始化：
       帮我运行 setup-matt-pocock-skills
   -  压力测试设计方案：
       用 grill-me 针对我们刚刚设计的架构对我进行质询
   -  排查疑难 Bug：
       帮我用 diagnosing-bugs 诊断这个段错误问题
   - 生成需求 Spec 或分解 Tickets：
       把我们刚才讨论的内容用 to-spec 整理出来

### 总结

`mattpocock/skills` 本质上是一套**写给 AI 看的“高级工程师标准操作流程（SOP）”**。

如果你觉得 AI 编程工具只是“打字机”，经常脱离你的掌控或者破坏项目架构，这个仓库提供了一个极佳的范式：**用传统的软件工程纪律（TDD、DDD、敏捷拆分）来约束大模型**，让你不仅能写得快，还能保证代码可测试、易维护。建议将其整合进主力开发流，特别是 `/grill-with-docs` 和 `/tdd` 技能，能肉眼可见地提升 AI 输出代码的工程质量。
