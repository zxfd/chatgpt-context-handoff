---
title: Agent Engineering 核心知识包
description: 从 AI-Crash-Course 中提取并重写的自包含知识材料，面向已经具备软件工程经验并希望系统理解 Agent、Coding Agent、Context、Tool Use、Evaluation 与 Long Context 的学习者。
language: zh-CN
content_type: self-contained-knowledge-base
source_collection: henrythe9th/AI-Crash-Course
created: 2026-08-26
notes: 本文中的原始论文链接只用于溯源；正文已经包含学习所需的核心内容，不依赖读者再次打开论文。
tags:
  - agent-engineering
  - context-engineering
  - react
  - tool-use
  - toolformer
  - swe-agent
  - swe-bench
  - evaluation
  - recursive-language-models
  - llm-as-judge
  - self-refine
  - reasoning-model
---

# Agent Engineering 核心知识包

## 使用说明

这份材料不是论文链接目录，而是把几篇对 Agent Engineering 最重要的论文和 Survey 直接提炼为可以进入知识库的知识正文。

每个章节都是相对独立的知识单元。Trove 可以把它们切成 chunk，再根据用户输入的学习主题，例如「Agent Engineering」「Coding Agent」「Context Engineering」「AI 自动化系统」，自行组织学习顺序。

本文不预设固定课程顺序，只描述概念之间的依赖关系。

---

# 知识单元 A：什么是 Agent Engineering

## 1. 从“调用大模型”到“构建 Agent 系统”

一个普通 LLM 应用可以非常简单：

`输入 → 模型 → 输出`

而一个 Agent 系统通常更接近：

`目标 → 上下文构建 → 模型决策 → 工具调用 → 环境反馈 → 状态更新 → 再决策 → 验收 → 结束`

因此，模型只是 Agent 系统中的一个推理组件，而不是整个系统。

一个比较完整的 Agent 可以拆成以下层：

- **Model**：负责语言理解、推理、规划和决策。
- **Context**：模型当前能够看到的信息集合。
- **Tools**：模型影响外部世界、读取外部信息的接口。
- **Environment**：文件系统、代码仓库、网页、数据库、操作系统、业务系统等。
- **Harness / Runtime**：负责把模型、工具、上下文和执行循环连接起来。
- **State / Memory**：保存当前任务状态以及跨任务需要保留的信息。
- **Evaluator**：判断任务是否真正完成。
- **Guardrails**：阻止危险、无效或明显错误的操作继续传播。

Agent Engineering 的核心问题因此不是“Prompt 怎么写得更聪明”，而是：

> 怎样设计一个环境，使模型能够持续获得正确的信息、采取合适动作、从环境反馈中修正自己，并且由外部标准确认任务是否真正完成。

## 2. Agent 的四个基本循环问题

一个实用 Agent 几乎总在循环解决四个问题：

1. **现在知道什么？** —— Context
2. **下一步做什么？** —— Reasoning / Planning
3. **怎样执行？** —— Tool / Action
4. **怎么知道执行对不对？** —— Observation / Evaluation

后面的 ReAct、Toolformer、SWE-agent、SWE-bench、LLM-as-Judge 等工作，本质上是在分别研究这几个问题。

---

# 知识单元 B：Context Engineering

## 1. Prompt Engineering 和 Context Engineering 的区别

Prompt Engineering 主要关注某一次模型调用中的指令措辞，例如：

- 角色怎么写；
- 任务要求怎么描述；
- 是否给 few-shot 示例；
- 输出格式怎么规定。

Context Engineering 的范围更大。

它关注的是：

> 在每一次模型推理发生之前，系统应该向模型提供什么信息、从哪里获得这些信息、怎样加工它们、怎样控制信息量，以及哪些信息应该跨步骤保存。

因此，Prompt 只是 Context 的一个组成部分。

实际 Agent 的 Context 可能包含：

- system instructions；
- 当前用户目标；
- 当前任务计划；
- 已读取的文件；
- repository 搜索结果；
- 网页检索结果；
- 工具定义；
- 工具刚刚返回的 observation；
- terminal 输出；
- test failure；
- 历史决策；
- 长期 memory；
- 当前环境状态；
- 其他 agent 的输出。

Context Engineering Survey 将整个领域归纳为三个基础部分：

1. Context Retrieval and Generation；
2. Context Processing；
3. Context Management。

这些基础能力进一步组合成 RAG、Memory System、Tool-Integrated Reasoning、Multi-Agent System 等完整系统。

## 2. Context Retrieval and Generation：信息从哪里来

### 2.1 Retrieval

Retrieval 是从外部环境获得与当前任务相关的信息。

典型来源包括：

- 文档库；
- 数据库；
- 搜索引擎；
- knowledge graph；
- 文件系统；
- Git repository；
- API；
- 历史 memory。

检索并不等于向量数据库。

在 Coding Agent 中，`grep`、glob、文件名搜索、symbol search、读取特定文件，本质上全部属于 Context Retrieval。

检索的目标不是“找最多资料”，而是找到足以支持下一步决策的高价值信息。

一个检索结果至少应该考虑：

- relevance：与当前问题有多相关；
- authority：来源是否可信；
- freshness：信息是否仍然有效；
- specificity：是否足够具体；
- redundancy：是否和已有上下文重复；
- cost：为了获得这段信息需要多少 token、时间和工具调用。

### 2.2 Context Generation

上下文也可以由模型或系统主动生成。

常见例子：

- 根据用户目标生成任务计划；
- 将一个复杂问题拆成子问题；
- 根据原始日志生成摘要；
- 生成检索 query；
- 为下一个 agent 生成 handoff；
- 从大量资料生成结构化中间表示。

这里需要注意：生成出来的 Context 不是事实本身。

如果模型生成的摘要出现错误，后续步骤可能把错误摘要当作事实继续传播。因此，系统最好保存原始来源或 provenance，使必要时可以回溯原文。

## 3. Context Processing：拿到信息以后怎样处理

Context Processing 解决的问题是：

> 已经取得的信息怎样转换成模型更容易有效利用的形式？

### 3.1 Filtering

不是每条检索结果都应该进入模型。

可以根据相关性、可信度、时效性和重复程度进行筛选。

### 3.2 Ranking

顺序会影响模型注意力。

高价值证据、当前任务约束、关键错误信息应该尽量处于容易被注意的位置，而不是埋在几万 token 的中间。

### 3.3 Compression

当信息量过大时，可以：

- 摘要；
- 去重；
- 提取关键字段；
- 删除已经失效的中间过程；
- 只保留状态和决策结果。

但 Compression 必然存在信息损失。

因此，“不断把聊天记录 summary 成更短 summary”并不是无限可扩展的长期记忆方案。

### 3.4 Structured Context

结构化信息通常比一整块自然语言更容易被可靠使用。

例如：

```text
Task
- goal
- constraints

Current State
- modified_files
- tests_passed
- unresolved_errors

Evidence
- source
- claim
- confidence
```

这种结构比几十轮聊天原文更容易让 Agent 判断当前状态。

### 3.5 Self-Refinement and Adaptation

模型也可以根据反馈重新加工自己的上下文，例如：

- 修改计划；
- 更新 query；
- 修正错误假设；
- 将新的 observation 写回任务状态。

因此 Context 不是静态 prompt，而是动态变化的 working set。

## 4. Context Management：怎样跨步骤维护 Context

长任务真正困难的地方不是单次读取，而是状态持续变化。

Context Management 通常需要解决：

- 哪些信息应该留在 active context；
- 哪些应该写入外部 memory；
- 哪些已经过期；
- 哪些可以压缩；
- 哪些必须原样保留；
- 什么时候重新检索原始来源。

### 4.1 Active Context 与 External Memory

可以把系统理解为两层：

**Active Context**：当前模型调用直接看到的工作集。

**External Memory / Artifact Store**：暂时不放入模型，但可以随时检索的完整资料。

优秀的 Agent 不需要把所有东西一直放在 active context 中。

它更像操作系统管理内存：需要的时候加载，不需要的时候换出。

### 4.2 Short-Term State

保存当前任务中的状态，例如：

- 当前计划；
- 已完成步骤；
- 当前文件；
- 当前错误；
- 尚未验证的假设。

### 4.3 Long-Term Memory

用于跨会话保存较稳定的信息，例如：

- 用户长期偏好；
- 项目架构约定；
- 已验证的事实；
- 经常使用的操作规则。

长期记忆不是简单存储所有聊天记录。

一个 memory system 至少需要：

1. 写入策略：什么值得保存；
2. 检索策略：什么时候应该取回；
3. 更新策略：新旧事实冲突怎么办；
4. 遗忘策略：过时信息什么时候删除或降低权重；
5. provenance：这个事实最初来自哪里。

## 5. Context Engineering 的常见失败模式

### 5.1 Context Insufficiency

模型缺少关键文件、关键事实或关键错误日志。

表现通常是模型开始猜。

### 5.2 Context Overload

把所有东西都塞进去导致真正重要的信息被噪声淹没。

更大 Context Window 并不意味着应该永远填满。

### 5.3 Stale Context

环境已经变化，但 Agent 仍依据旧状态决策。

例如代码已经修改，模型仍引用修改前的文件内容。

### 5.4 Conflicting Context

多个来源给出互相冲突的信息，但系统没有说明哪个更新、哪个可信。

### 5.5 Context Pollution

无关的日志、工具输出、失败尝试和旧计划不断累积，影响后续判断。

### 5.6 Provenance Loss

经过多轮摘要后，只剩一个结论，却不知道它来自哪个来源，也无法重新验证。

## 6. 工程上的核心原则

可以把 Context Engineering 压缩成一个目标：

> 在有限 attention budget 中，持续维护“完成当前下一步所需的最小高信号信息集合”。

因此，设计 Agent 时应该反复问：

- 当前模型真正需要看到什么？
- 哪些 Context 已经没有价值？
- 哪些事实应该重新从原始来源读取，而不是相信旧摘要？
- 哪些数据应该存在模型外部？
- 下一次工具调用会产生什么新 Context？

## 7. 来源

A Survey of Context Engineering for Large Language Models, Mei et al., 2025.
https://arxiv.org/abs/2507.13334

---

# 知识单元 C：ReAct —— Reasoning 与 Acting 的循环

## 1. ReAct 要解决什么问题

早期 LLM 工作往往把两件事分开：

- Reasoning：模型内部推理，例如 Chain-of-Thought；
- Acting：模型调用工具或在环境中执行动作。

ReAct 的核心思想是把二者交错起来：

`Thought → Action → Observation → Thought → Action → Observation ...`

Reasoning 帮助模型：

- 形成计划；
- 追踪当前子目标；
- 判断信息是否足够；
- 在失败后调整策略。

Action 则让模型：

- 查询知识库；
- 搜索外部信息；
- 操作环境；
- 获得新的真实 observation。

两者结合以后，模型不需要完全依赖参数内部记忆，也不需要在开始时一次性生成完整计划。

## 2. Observation 为什么重要

Agent 和普通文本生成模型最大的区别之一，是环境可以纠正它。

例如模型认为某个文件可能包含一个函数：

```text
Thought: authentication logic may be in auth.ts
Action: search repository for validateToken
Observation: function exists in src/security/token.ts
```

下一步模型应该基于新的 observation 修改自己的计划。

因此真正的 Agent Loop 不是：

`先生成完整计划 → 无论发生什么都照做`

而是：

`计划 → 执行 → 观察 → 更新计划`

## 3. ReAct 的实验含义

原论文在四种不同类型任务中测试：

- HotpotQA：多跳知识问答；
- FEVER：事实验证；
- ALFWorld：文字环境中的交互式决策；
- WebShop：模拟网页购物操作。

知识任务中，Action 是 Wikipedia 搜索等外部查询。

交互任务中，Action 是环境命令。

实验结果的重要结论并不是“ReAct 在所有任务永远优于 CoT”。实际上，在部分知识任务中纯 CoT 或 CoT self-consistency 仍可能更好；ReAct 与 CoT 结合的策略常常进一步改善效果。

更稳妥的结论是：

> 当任务需要外部信息、环境交互、状态变化或异常恢复时，把 reasoning 与真实 action 交错通常比只在模型内部思考更有优势。

在 ALFWorld 和 WebShop 等交互式任务中，这种优势尤其明显。

## 4. ReAct 对现代 Agent 的影响

今天很多 Agent Framework 的核心循环仍然可以抽象为 ReAct：

```text
while not done:
    context = build_context(state)
    decision = model(context)
    result = execute(decision.tool_call)
    state = update(state, result)
```

即使产品不再把 `Thought:` 文本直接显示出来，内部逻辑仍然可能遵循 reasoning/action/observation 的结构。

## 5. ReAct 工程设计中的关键问题

### 5.1 Action Space

Agent 能做哪些动作？

工具太少可能无法完成任务；工具太多可能增加选择错误和 schema confusion。

### 5.2 Observation Quality

工具返回结果不是越完整越好。

Agent 需要的是足以判断下一步的反馈。

### 5.3 Step Budget

ReAct 是循环系统，因此必须有：

- 最大步骤数；
- 超时；
- 成本预算；
- 明确终止条件。

否则模型可能无限搜索、重复读取或循环修正。

### 5.4 Failure Recovery

工具失败时，Observation 必须清楚告诉模型：

- 失败原因；
- 是否产生副作用；
- 当前状态；
- 是否允许重试。

否则模型可能错误地以为动作已经完成。

### 5.5 Reasoning Density

不是每个动作前都需要非常长的推理。

简单操作可以快速执行；只有遇到重要分支、未知环境或复杂规划时才需要更多 reasoning。

## 6. 来源

ReAct: Synergizing Reasoning and Acting in Language Models, Yao et al., 2022/ICLR 2023.
https://arxiv.org/abs/2210.03629

---

# 知识单元 D：Toolformer —— 模型如何学习“什么时候使用工具”

## 1. Toolformer 的核心问题

LLM 很擅长语言，但很多简单任务反而不如专用工具可靠：

- 算术；
- 日期查询；
- 搜索事实；
- 翻译；
- 知识检索。

关键问题不是“有没有工具”，而是模型必须自己解决：

1. **什么时候需要调用工具？**
2. **调用哪个工具？**
3. **传什么参数？**
4. **怎样把工具结果继续用于生成？**

Toolformer 的贡献是提出一种自监督方法，让模型从很少的 API 示例出发，自动生成大量工具调用训练数据。

## 2. Toolformer 使用了哪些工具

论文实验包括：

- Calculator；
- Question Answering system；
- Search engine；
- Wikipedia 类检索；
- Machine Translation；
- Calendar。

这些工具都通过文本 API 形式暴露给模型。

## 3. Toolformer 的训练流程

整个方法可以压缩成四步：

`Propose → Execute → Filter → Train`

### 第一步：Propose —— 生成候选 API Call

模型先看到每种工具的少量 demonstration。

然后在普通自然语言文本中判断：

> 在哪些 token 位置插入 API 调用可能有价值？

模型计算产生 API 起始标记的概率，只对概率较高的位置继续生成候选调用。

例如普通文本：

```text
A package contains 17 boxes, each with 23 items, so it contains ...
```

候选调用可能是：

```text
[Calculator(17 * 23)]
```

### 第二步：Execute —— 真正执行工具

系统把候选调用发送给外部 API，得到真实结果。

例如：

```text
[Calculator(17 * 23) -> 391]
```

### 第三步：Filter —— 判断这个工具调用到底有没有帮助

这是 Toolformer 最有价值的思想之一。

不是所有看起来合理的工具调用都值得保留。

作者用模型自身的 next-token prediction loss 来判断一个工具结果是否有价值。

比较两种情况：

- **有 API 返回结果**时，模型预测后续文本的 loss；
- **没有调用，或只有调用但没有返回结果**时的 loss。

如果工具结果让模型明显更容易预测后续 token，也就是 loss 显著下降，这个调用才被保留。

简化理解：

> 不问“人觉得这个工具调用合理吗”，而问“真实工具结果是否确实给模型带来了信息增益”。

这些通过筛选的调用构成新的训练数据集。

### 第四步：Train —— 在增强数据上继续训练

模型最终学习的是一种文本模式：

- 什么时候启动 API；
- 怎么形成参数；
- 怎么等待结果；
- 怎么在后续生成中使用结果。

## 4. Toolformer 的重要思想：Tool Call 应该有 Utility

这篇论文虽然早于今天成熟的 Function Calling 和 MCP，但一个重要原则仍然成立：

> 工具调用不是越多越好，应该只有在外部工具能够提升正确性或信息质量时才调用。

这可以迁移成现代 Agent 的工程指标：

- tool call success rate；
- unnecessary tool call rate；
- tool result utilization；
- cost per useful observation；
- 是否因为错误工具选择导致任务失败。

## 5. Toolformer 与现代 Function Calling 的区别

Toolformer 的目标主要是训练模型形成工具使用能力。

今天的 Agent 系统通常不需要重新训练模型，而是通过：

- Tool schema；
- system instructions；
- function calling；
- MCP；
- runtime validation；

在 inference 阶段实现工具调用。

所以工程师不必复制 Toolformer 的训练方法。

真正需要理解的是它提出的四个长期问题：

`When / Which / Arguments / Result Integration`

## 6. Toolformer 的局限

原始 Toolformer 对复杂工具链支持有限。

例如：

`工具 A 的结果 → 转换参数 → 调用工具 B → 再调用工具 C`

这种多步组合更接近后来的 Agent / ReAct 系统，而不是 Toolformer 最初的主要能力。

此外，工具结果仍然可能错误，因此“调用过工具”不等于“结果可靠”。

## 7. 来源

Toolformer: Language Models Can Teach Themselves to Use Tools, Schick et al., NeurIPS 2023.
https://arxiv.org/abs/2302.04761

---

# 知识单元 E：SWE-agent 与 Agent-Computer Interface（ACI）

## 1. Coding Agent 不只是“会写代码的模型”

SWE-agent 提出了一个非常重要的观点：

> Language Model Agent 是一种新的计算机用户，因此它也需要专门针对自身能力和局限设计的计算机接口。

人类程序员不会只依靠一个裸文本框开发复杂软件，而会使用 IDE、搜索、调试器、terminal、version control。

同样，把一个 LLM 直接扔进 Linux shell，并不代表它自然就能高效修改大型代码仓库。

SWE-agent 把模型与计算机之间这一层称为：

**Agent-Computer Interface，ACI。**

ACI 包含：

- Agent 可以调用哪些 command；
- command 的参数怎样表示；
- 文件怎样查看；
- 搜索结果怎样返回；
- 编辑怎样进行；
- 执行结果怎样反馈；
- 错误怎样阻止和恢复。

## 2. ACI 的四个核心设计原则

论文通过实验和人工分析总结出四条非常实用的原则。

### 原则一：Actions 应该简单、容易理解

传统 shell command 往往有几十个 flag。

对模型而言，复杂 command 增加：

- 参数错误；
- syntax error；
- 记忆负担；
- 不必要的推理。

因此 Agent-facing tool 应该：

- 名字明确；
- 参数少；
- 文档短；
- 行为可预测。

### 原则二：Actions 应该紧凑而高效

“简单”不等于把每个微小操作都拆成一个工具。

如果一个有意义的任务必须连续调用十几个微小工具才能完成，也会浪费 context 和推理步骤。

好的 action 应该让 Agent 一次调用产生明确进展。

例如文件编辑工具直接支持“替换一段行范围”，通常比让模型执行大量字符级操作更有效。

### 原则三：Environment Feedback 应该信息充分但简洁

Agent 必须知道刚刚发生了什么。

例如执行编辑后，返回：

- 是否成功；
- 修改后的关键区域；
- 是否触发 lint error。

但也不应该直接把几万行 terminal output 全部倒回 context。

### 原则四：Guardrails 应阻止错误传播并帮助恢复

LLM 会犯错，而且一次错误动作可能让后续 Context 全部建立在错误状态上。

因此可以在执行层直接加入 guardrail。

例如：

- 编辑 Python 文件后立即 lint；
- syntax error 时拒绝应用 patch；
- 命令输出过长时截断；
- 文件不存在时给出明确错误；
- tool arguments 在执行前做 schema validation。

这比只在 Prompt 里说“请不要犯错”可靠。

## 3. SWE-agent 的具体 ACI 设计案例

### 3.1 专用 File Viewer

SWE-agent 不让模型简单地不断 `cat` 整个文件。

它提供一个 stateful viewer，一次显示有限行数。官方设计经验中，大约 100 行窗口效果较好。

Agent 可以：

- open；
- scroll_up；
- scroll_down；
- goto；
- 在当前文件搜索。

核心思想：

> 控制每次进入 Context 的代码量。

### 3.2 Repository Search

SWE-agent 为 repository 搜索设计了专用 command。

一个很反直觉的发现是：搜索结果如果返回每个命中的大量 surrounding context，反而容易让模型混乱。

更简洁地告诉 Agent“哪些文件存在命中”，再让它主动打开相关文件，效果可能更好。

这正是 Context Engineering 的思想：

**两阶段 retrieval 往往优于一次性塞大量结果。**

### 3.3 Edit Guardrail

编辑动作会触发 lint 检查。

如果新代码存在明显 syntax 问题，系统可以不接受本次 edit，而是立刻告诉 Agent 错误。

这会显著缩短错误传播链。

### 3.4 Silent Success 不是好反馈

在人类 shell 中，一个 command 成功且无输出很正常。

但对模型来说，空 observation 容易产生歧义：

- 是成功了？
- 是 command 没执行？
- 是工具坏了？

因此 SWE-agent 会明确告诉模型：命令成功执行，但没有产生输出。

这体现一个 Agent UI 原则：

> 对人类“显而易见”的隐含状态，对模型最好显式表达。

## 4. ACI 与 API 的区别

传统 API 主要为程序调用者设计：

- 精确；
- 类型严格；
- 机器可解析。

ACI 则必须考虑 LLM 的认知特性：

- 容易理解；
- 不依赖复杂记忆；
- 有明确反馈；
- 容错；
- 能恢复错误；
- 避免一次暴露过多 Context。

因此，给 Agent 增加工具时不能只问：

> 这个函数能不能被调用？

还应该问：

> 模型是否能稳定理解什么时候调用、怎么填参数，以及调用失败后怎么办？

## 5. 从 ACI 到 Agent Harness

现代 Coding Agent 通常还会增加更完整的 Harness：

- repository checkout；
- sandbox；
- shell execution；
- context compaction；
- tool permission；
- test runner；
- retry loop；
- task completion evaluator；
- patch / commit 管理。

因此可以把一个 Coding Agent 理解成：

`Model + ACI + Context System + Execution Environment + Evaluation Harness`

## 6. 设计 Coding Agent 时的检查表

### Repository awareness

- 能否定位文件？
- 能否搜索 symbol？
- 能否看到目录结构？

### Context

- 一次返回多少代码？
- 是否会重复塞相同文件？
- 修改后是否刷新状态？

### Editing

- edit 是否 atomic？
- 是否能明确知道改了什么？
- syntax error 是否立刻阻止？

### Execution

- 命令失败是否有清楚反馈？
- 输出过长怎样处理？
- side effect 是否明确？

### Completion

- 模型自己说“done”就结束吗？
- 还是必须 test / acceptance criteria 通过？

后一项就连接到 SWE-bench。

## 7. 来源

SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering, Yang et al., 2024.
https://arxiv.org/abs/2405.15793

SWE-agent ACI documentation.
https://swe-agent.com/latest/background/

---

# 知识单元 F：SWE-bench —— 怎样判断 Coding Agent 真的完成任务

## 1. 为什么需要 SWE-bench

传统代码生成 benchmark 常见形式是：

`给一个函数描述 → 生成函数 → 跑几个测试`

真实软件工程则完全不同。

一个 GitHub Issue 可能需要：

- 理解已有架构；
- 阅读多个文件；
- 找到真正 bug；
- 修改多个函数；
- 避免 regression；
- 理解测试；
- 在真实 execution environment 中运行。

SWE-bench 的目标就是把这些真实任务变成可执行的 benchmark。

## 2. SWE-bench 怎样构建任务

原始 SWE-bench 收集了：

- 12 个流行 Python repositories；
- 2,294 个真实 software engineering problems；
- 每个问题来自真实 GitHub Issue 与对应 Pull Request。

一个任务大致包含：

- Issue description；
- PR 修改前的 repository 状态；
- 能验证问题的 tests；
- agent 最终生成的 patch。

Agent 得到的是：

`Repository + Issue`

然后必须自行修改代码。

## 3. Fail-to-Pass Tests

SWE-bench 的核心评估信号是 test behavior。

在 Pull Request 合并前：

某些测试应该失败。

应用正确修复以后：

这些测试应该通过。

因此 benchmark 的评价不是：

> 这个 patch 看起来像不像人写的？

而是：

> 把 patch 真正放进环境里执行后，问题是否被解决？

后来的 SWE-bench evaluation harness 进一步采用 Docker，使环境更可复现。

## 4. SWE-bench 的真正工程启示

最重要的一句话：

> Agent 的自我声明不是 Evaluation。

如果 Coding Agent 最后输出：

```text
The issue has been fixed successfully.
```

这句话本身没有任何验收价值。

应该依赖外部 verifier：

- build；
- compiler；
- unit tests；
- integration tests；
- static analysis；
- acceptance script。

## 5. Completion Criteria 应该在任务开始前定义

很多 Agent 项目失败是因为“完成”没有严格定义。

一个更好的任务结构是：

```text
Goal
修复登录 token 过期后无法刷新问题

Acceptance Criteria
1. expired token 可以触发 refresh
2. valid token 行为不变
3. refresh failure 返回明确错误
4. existing tests 全部通过
5. 新增 regression test
```

这样 Evaluator 才知道什么时候允许 Agent 停止。

## 6. Output Evaluation 与 Process Evaluation

最终 patch 是否通过测试是 **Outcome Metric**。

但真实 Agent 系统还需要观察过程指标：

- 总 tool calls；
- 修改文件数；
- retry 次数；
- token cost；
- latency；
- 人工介入次数；
- 是否进行了无关改动；
- 是否多次重复同一个失败动作。

两个 Agent 都解决了问题，其中一个用了 12 次工具调用，另一个用了 180 次，工程价值显然不同。

## 7. SWE-bench Verified 的意义

后续社区推出 SWE-bench Verified：

由真实软件工程师验证其中一部分任务确实清晰、可解决，形成 500 个任务的高质量子集。

这说明 benchmark 本身也需要被验证。

如果测试或 Issue 定义有歧义，Agent 的失败并不一定说明 Agent 能力差。

## 8. 怎样构建自己的 Mini SWE-bench

优化自己的 Coding Agent 时，公共 leaderboard 不如自己的真实历史任务重要。

可以建立一个内部 task corpus。

每条任务保存：

```text
id
repository
starting_commit
issue_description
acceptance_criteria
validation_commands
expected_behavior
forbidden_regressions
```

任务类型可以覆盖：

- bug fix；
- feature addition；
- refactor；
- config repair；
- dependency upgrade；
- deployment failure；
- performance regression。

以后每次更换：

- 模型；
- Prompt；
- Tool schema；
- Context strategy；
- Harness；

都重新跑同一套任务。

这才是真正的 Agent Regression Testing。

## 9. 来源

SWE-bench: Can Language Models Resolve Real-World GitHub Issues?, Jimenez et al., ICLR 2024.
https://arxiv.org/abs/2310.06770

SWE-bench project.
https://www.swebench.com/

---

# 知识单元 G：Recursive Language Models（RLM）—— 把超长 Context 放到模型外部

## 1. Long Context 的根本问题

模型拥有 100K、1M 甚至更大的 context window，并不意味着：

> 模型能够稳定地利用窗口中的每一个信息。

随着输入越来越长，会出现所谓 **context rot**：

- 关键信息检索率下降；
- 多跳关系更容易遗漏；
- attention 被大量无关信息稀释；
- 推理质量在到达硬 context limit 前就开始下降。

传统解决办法包括：

- RAG；
- summarization；
- chunking；
- sliding window；
- long-context model。

RLM 提出了另一种思路。

## 2. RLM 的核心思想

不要把整个超长 Prompt 直接塞进模型。

而是：

> 把完整 Prompt 放在模型外部的可编程环境中，让模型通过代码主动查看、切分和处理它。

例如环境中存在：

```python
context = very_large_document
```

Root LLM 最开始只需要知道：

- context 大小；
- 少量 metadata；
- 可用的 REPL 工具。

然后它可以写代码：

```python
print(context[:5000])
```

或者搜索：

```python
[x for x in chunks if "authentication" in x]
```

甚至调用另一个 LLM 去分析其中一段：

```python
llm_query(context[start:end])
```

因此超长资料从“必须进入神经网络注意力窗口的字符串”变成了：

**可以被程序化访问的外部环境。**

## 3. Recursive 的含义

RLM 不只是 REPL 搜索。

它还允许模型对子问题再次调用模型。

例如：

```text
Root Agent
  ├─ 分析 chunk 1 → sub-LLM
  ├─ 分析 chunk 2 → sub-LLM
  ├─ 分析 chunk 3 → sub-LLM
  └─ 汇总子结果
```

更复杂的任务可以继续递归分解。

这种能力本质上属于 **inference-time scaling**：

不用改变底层模型参数，而通过更多推理步骤和程序化分解换取更强的长上下文处理能力。

## 4. RLM 和普通 Chunk Summary 的区别

普通 Summary Pipeline 常常是：

```text
大文档
→ chunk
→ 每个 chunk 摘要
→ 摘要再摘要
→ final summary
```

问题是每层摘要都会丢信息。

RLM 则可以一直保留完整原文作为外部变量。

模型只在需要的时候查看相关部分。

因此：

- 原始事实不会因为压缩而消失；
- 可以重新访问原文；
- 可以针对新问题选择不同 chunk；
- 处理策略可以根据任务动态变化。

## 5. RLM 的实验任务为什么重要

论文刻意使用不同“信息处理复杂度”的任务。

### S-NIAH

Single Needle in a Haystack。

在大量无关文本中找一个固定信息。

目标信息量几乎不随输入增长。

这主要测试 retrieval。

### BrowseComp-Plus

需要从多达 1,000 个文档中完成 multi-hop reasoning，输入可以达到数百万 token。

这测试：

- 搜索；
- 多文档信息组合；
- selective reading。

### OOLONG

需要对很多 chunk 做语义处理并汇总。

处理量随 context 长度近似线性增加。

### OOLONG-Pairs

需要处理 chunk pair 之间的关系。

任务复杂度可能接近平方增长。

这类任务只有“找到一个 needle”远远不够，必须真正分解计算。

### CodeQA

跨多个 repository files 理解代码。

这使 RLM 思路与 Coding Agent 非常接近。

## 6. 核心实验结论

RLM 论文报告：

- 可以处理比基础模型原生 context window 大约两个数量级的输入；
- 在多个长上下文任务上明显优于直接把 Context 喂给基础模型；
- 成本在许多任务上与常见 long-context scaffold 相当甚至更低。

原因并不神秘：

模型不需要每一次推理都重新读取整个巨大语料，只选择当前需要处理的部分。

## 7. RLM 不等于“无限免费 Context”

递归本身有成本。

后续 2026 年的复现实验显示，更深的 recursion 并不一定更好。

在一些简单 retrieval 任务上，过度递归反而可能：

- 增加 latency；
- 大幅增加 token cost；
- 产生 overthinking；
- 降低结果质量。

因此真正的原则应该是：

> 根据任务复杂度决定是否递归，而不是为了“Agent 感”无限调用子 Agent。

## 8. RLM 与 RAG 的区别

### RAG

通常提前建立 index，然后：

`query → retriever → top-k chunks → model`

适合：

- 大语料检索；
- 目标信息可以通过 similarity 找到。

### RLM

让模型自己用程序探索 Context：

`model → inspect/search/code/sub-call → inspect more → synthesize`

更适合：

- 任务无法提前确定 query；
- 多步分析；
- 需要对整个数据集做 aggregation；
- retrieval 与 reasoning 紧密交错。

二者并非互斥。

RLM 可以在内部调用 retriever；Agent 也可以同时使用 RAG 与 REPL。

## 9. 对知识库和 Coding Agent 的工程启示

不要把“让模型知道所有资料”等同于“把所有资料塞进 Prompt”。

更可扩展的模式是：

```text
完整资料 → Artifact / File / Database
            ↓
        metadata / index
            ↓
       Agent 按需读取
            ↓
     子任务分析 / sub-call
            ↓
       structured result
            ↓
          synthesis
```

这种结构适用于：

- 大型 Git repository；
- Personal Knowledge Base；
- 大量聊天历史；
- Research corpus；
- 日志分析；
- 长期 Agent task。

## 10. 来源

Recursive Language Models, Zhang, Kraska, Khattab, 2025/2026.
https://arxiv.org/abs/2512.24601

---

# 知识单元 H：LLM-as-a-Judge —— 用模型评价模型

## 1. 为什么需要 LLM Judge

很多任务无法只用 exact match 判断质量。

例如：

- 回答是否有帮助；
- 文案是否清晰；
- 摘要是否覆盖重点；
- Agent 的分析是否符合 rubric；
- 两个方案哪个更好。

人工评价成本高，而且难以高频执行。

LLM-as-a-Judge 的思想是：

> 用能力较强的语言模型，根据明确标准对其他模型输出做自动评价。

## 2. MT-Bench 与 Chatbot Arena

论文用两个体系研究这种方法。

### MT-Bench

一组多轮问题，用于测试 Chat Assistant 的开放式回答能力。

### Chatbot Arena

让真实用户同时看到两个匿名模型答案，并选择更好的一个。

这提供了大规模 human preference 数据。

论文发现，当时的强模型 GPT-4 作为 judge，与人类偏好能够达到超过 80% 的一致性，说明 LLM Judge 可以成为一种可扩展的近似评价手段。

但“80% 一致”也意味着它绝不是绝对正确的 oracle。

## 3. LLM Judge 的典型形式

### Pairwise Evaluation

给两个回答 A/B，让 Judge 选择更好者。

优点：比绝对打分容易。

缺点：存在位置偏差。

### Scalar Scoring

例如从 1 到 10 打分。

优点：方便聚合。

缺点：不同 Judge 的评分尺度可能不稳定。

### Rubric-Based Evaluation

把质量拆成多个维度：

```text
correctness
completeness
clarity
constraint compliance
source grounding
```

通常比只问“好不好”更可靠。

## 4. LLM Judge 的主要 Bias

原论文重点分析了以下问题。

### 4.1 Position Bias

Judge 可能倾向 A 或 B 的某个位置，而不是只看内容。

缓解方法：

交换 A/B 顺序再评价一次。

### 4.2 Verbosity Bias

更长、更详细的回答可能被错误认为更好。

因此 rubric 应明确：

> 不因为长度本身加分，只评价是否增加有效信息。

### 4.3 Self-Enhancement Bias

某个模型作为 Judge 时，可能更偏好与自身风格或自身生成结果相近的输出。

### 4.4 Reasoning Limitation

如果 Judge 本身不会解题，它也不可能稳定判断答案是否正确。

因此数学、代码、事实校验不能只依赖语言模型主观评价。

## 5. 最重要的 Eval 原则：Deterministic First

如果一个问题可以被确定性验证，就优先使用确定性验证。

例如代码：

```text
compiler
→ unit tests
→ integration tests
→ static analysis
→ LLM Judge
```

而不是：

```text
LLM Judge: “看起来代码没问题。”
```

对于结构化内容：

```text
JSON schema
→ required fields
→ regex/business rules
→ fact checks
→ LLM Judge
```

LLM Judge 最适合处理传统规则难以描述的“软质量”。

## 6. 怎样让 Judge 更可靠

### 明确 Rubric

不要问：

`请评价这个答案。`

而应该说明：

- 每个维度是什么；
- 哪些是硬性失败条件；
- 什么证据支持评分。

### 要求引用 Evidence

Judge 不只输出分数，还应说明具体哪一段违反规则。

### Blind Evaluation

尽量隐藏模型名称，降低品牌先验。

### Swap Evaluation

Pairwise 比较交换顺序再判断。

### Reference Answer

有标准答案时应该提供。

### Multi-layer Eval

高风险任务可以组合：

`Rules + Tests + Judge + Human Review`

## 7. Agent 系统中的 Judge

一个完整的 Agent Workflow 可以是：

```text
Generator Agent
    ↓
Deterministic Validator
    ↓
LLM Judge
    ↓
pass? ── yes → finish
  │
  no
  ↓
Critique
  ↓
Generator revises
```

这就自然连接到下一篇 Self-Refine。

## 8. 来源

Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, Zheng et al., 2023.
https://arxiv.org/abs/2306.05685

---

# 知识单元 I：Self-Refine —— Generate、Feedback、Refine

## 1. 第一次生成通常不是最优结果

LLM 的普通调用是：

`Prompt → Output`

Self-Refine 把它变成循环：

`Generate → Feedback → Refine → Feedback → Refine ...`

核心假设是：

> 模型虽然第一次可能没有生成最好的答案，但当它重新看到自己的输出并被明确要求找问题时，有能力发现一部分缺陷并改善它。

## 2. Self-Refine 不要求重新训练

原论文的重要特点是：

- 不需要监督训练数据；
- 不需要额外 fine-tuning；
- 不需要 RL；
- 同一个 LLM 就可以同时承担 generator、feedback provider 和 refiner。

这是一种 inference-time improvement 方法。

## 3. 三个阶段

### Generate

产生初始答案 `y0`。

### Feedback

模型分析当前答案的问题，并输出可操作反馈。

好的 feedback 应该类似：

```text
问题 1：第 3 段没有回答用户要求的成本限制。
问题 2：结论使用了一个没有来源支持的事实。
问题 3：代码复杂度仍为 O(n²)，可以用哈希表降为 O(n)。
```

而不是：

```text
可以写得更好。
```

### Refine

模型获得：

- 原任务；
- 当前答案；
- feedback；

再生成改进版本。

历史 feedback 与旧版本也可以继续保留，让模型避免重复犯同样的问题。

## 4. Stop Condition

循环必须有停止条件。

论文实验通常最多进行若干轮，常见上限约 4 次，并根据任务定义停止 criterion。

生产系统可以使用：

- max iterations；
- Judge score threshold；
- deterministic tests pass；
- feedback 返回“无关键问题”；
- improvement 小于阈值；
- token / cost budget。

## 5. Self-Refine 测试了哪些任务

论文覆盖七种不同任务：

- Dialogue Response Generation；
- Code Optimization；
- Code Readability Improvement；
- Math Reasoning；
- Sentiment Reversal；
- Acronym Generation；
- Constrained Generation。

作者报告整体平均有约 20 个百分点的任务表现提升，但不同任务差异很大。

这说明 Self-Refine 是通用技巧，但不是所有问题都同样有效。

## 6. 为什么 Feedback Quality 是关键

如果 feedback 本身错误，Refiner 可能把一个正确答案改坏。

因此：

`Weak Critic → Weak Refinement`

在事实、数学和代码任务中，最好让 Feedback 尽可能依赖外部信号：

- test failure；
- compiler output；
- factual evidence；
- schema validator；
- known constraints。

而不是全部依赖模型“自我感觉”。

## 7. Self-Refine 的典型失败

### Self-confirmation

模型第一次犯错，第二次仍然认可自己的错误假设。

### Vague Feedback

反馈没有具体指出该改哪里。

### Over-refinement

答案已经合格，但模型继续修改，反而引入新错误。

### Context Growth

每次保留全部旧版本和 feedback，会迅速增加 Context。

### No External Ground Truth

模型自己评价自己的事实正确性通常不可靠。

## 8. 更工程化的 Self-Refine

实际系统可以把三个角色分离：

```text
Generator
   ↓
Evaluator / Critic
   ↓
Refiner
```

它们甚至可以使用不同模型。

例如：

- 快模型负责生成；
- deterministic tools 负责硬校验；
- 强 reasoning model 负责 critique；
- 快模型根据 critique 修改。

这样通常比不断让一个大模型完整重跑更节省成本。

## 9. 来源

Self-Refine: Iterative Refinement with Self-Feedback, Madaan et al., NeurIPS 2023.
https://arxiv.org/abs/2303.17651

---

# 知识单元 J：DeepSeek-R1 —— Reasoning Model 能告诉 Agent Engineer 什么

## 1. 为什么把 R1 放进 Agent Engineering 知识库

DeepSeek-R1 主要是一篇 reasoning model 训练论文，而不是 Agent 论文。

它的价值在于帮助理解：

- reasoning capability 可以怎样被强化；
- inference-time 长推理为什么会出现；
- 可验证 reward 为什么重要；
- 强 reasoning model 与 Agent system 的边界在哪里。

## 2. DeepSeek-R1-Zero

DeepSeek-R1-Zero 的核心实验非常激进：

在没有先做 reasoning SFT 的情况下，直接对 base model 进行大规模 Reinforcement Learning。

作者观察到随着 RL 训练进行，模型逐渐出现：

- 更长的 reasoning；
- self-verification；
- reflection；
- 策略调整等行为。

这说明某些复杂 reasoning behavior 不一定需要人为逐条标注 reasoning trace，也可以在“正确结果获得 reward”的压力下逐渐形成。

## 3. Rule-Based Reward

R1-Zero 特别依赖可验证任务。

奖励主要包括：

### Accuracy Reward

例如数学问题最终答案可以程序验证。

代码问题可以通过 compiler / test cases 验证。

### Format Reward

要求 reasoning 和 final answer 使用规定格式。

一个重要思想是：

> 当 outcome 可以用程序可靠判断时，不一定需要训练一个神经网络 Reward Model 来猜“这个答案好不好”。

论文指出神经 Reward Model 在大规模 RL 中可能出现 reward hacking，而且维护成本更高。

这与 SWE-bench 的思想高度一致：

**可确定性验证的结果，优先用 deterministic verifier。**

## 4. GRPO 的直觉

DeepSeek-R1 使用 Group Relative Policy Optimization。

不必掌握完整公式，也可以理解它的核心：

对于同一个问题，让模型生成一组答案。

然后比较这组答案的 reward：

- 高于组平均的答案被强化；
- 低于组平均的答案被抑制。

因此模型逐渐提高产生高 reward reasoning trajectory 的概率。

## 5. R1-Zero 的问题

纯 RL 产生的 reasoning 并不天然适合人类使用。

作者报告的问题包括：

- poor readability；
- language mixing；
- repetition。

这说明：

> “模型会推理”与“模型输出适合作为产品”是两个不同目标。

## 6. DeepSeek-R1 的 Cold Start

正式 R1 在 RL 之前加入少量高质量 cold-start data。

目的包括：

- 让 reasoning 格式更可读；
- 提供人类偏好的输出结构；
- 减少混合语言和难读内容。

之后再进行 reasoning-oriented RL。

这体现一个更一般的工程规律：

> 自由探索有助于能力形成，但生产系统通常仍需要结构、约束和可读性先验。

## 7. Reasoning Model 不等于 Agent

即使模型 reasoning 很强，它仍然不知道外部世界当前真实状态。

例如它不能仅靠“想得更久”知道：

- 某个 Git repository 最新代码是什么；
- terminal command 是否执行成功；
- 网站当前数据是多少；
- test 是否真正通过。

这些问题仍需要：

- Retrieval；
- Tools；
- Environment；
- Context Management；
- Evaluator。

因此：

`Better Reasoning Model ≠ Complete Agent`

更合理的关系是：

`Strong Reasoner + Good Context + Good Tools + Good Harness + Reliable Eval`

## 8. 推理预算也是一种资源

Reasoning model 通常会消耗更多 inference tokens。

因此 Agent Runtime 应根据任务分配 reasoning budget。

例如：

- 简单文件读取：低 reasoning；
- 明确 test failure：中等 reasoning；
- 架构设计或复杂 root-cause analysis：高 reasoning。

不是所有步骤都需要最高推理强度。

## 9. 来源

DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning, DeepSeek-AI, 2025/2026.
https://arxiv.org/abs/2501.12948

---

# 知识单元 K：把这些论文组合成一个现代 Agent 系统

这一节不是额外论文，而是把前面的知识统一成一个工程模型。

## 1. 一个完整任务生命周期

```text
1. User Goal
      ↓
2. Context Builder
      ↓
3. Reasoning Model
      ↓
4. Tool Selection
      ↓
5. ACI / Tool Execution
      ↓
6. Environment Observation
      ↓
7. Context / State Update
      ↓
8. Continue or Finish?
      ↓
9. Deterministic Evaluation
      ↓
10. LLM Judge（需要时）
      ↓
11. Refine / Retry or Complete
```

每一层可以对应前面的研究：

- Context Builder → Context Engineering；
- Reasoning + Acting Loop → ReAct；
- Tool choice → Toolformer；
- Computer interaction → SWE-agent / ACI；
- Completion verification → SWE-bench；
- Huge external corpus → RLM；
- Soft quality evaluation → LLM-as-Judge；
- Retry loop → Self-Refine；
- Deep reasoning capability → DeepSeek-R1。

## 2. 一个常见错误：把所有问题都交给 Prompt

例如：

```text
请仔细读取代码。
请确保测试通过。
请不要修改无关文件。
请检查自己的错误。
请记得之前的信息。
```

这些要求有一部分应该由系统实现，而不是依赖模型记忆。

### “确保测试通过”

→ Harness 自动运行 test。

### “不要修改无关文件”

→ patch diff validator / permission boundary。

### “请记得项目规则”

→ scoped project memory / instruction loader。

### “请检查自己的错误”

→ Eval + Self-Refine loop。

### “读取相关代码”

→ Repository retrieval tools。

这就是从 Prompt Engineering 向 Agent Engineering 的升级。

## 3. 三种 Ground Truth 层级

Agent 的判断来源可以分三层。

### 第一层：Deterministic Truth

可以程序验证：

- compiler；
- test；
- schema；
- checksum；
- database constraint。

可信度最高。

### 第二层：Retrieved Evidence

从可信外部来源获得：

- official docs；
- repository source code；
- database record；
- authoritative webpage。

需要保留 provenance。

### 第三层：Model Judgment

模型推断：

- 这个设计是否清晰；
- 哪个方案更合理；
- 文案是否自然。

最灵活，但不应伪装成确定性事实。

## 4. 一个成熟 Agent 的能力不是“从不犯错”

真正可用的 Agent 应该具备：

- 能发现信息不足；
- 能主动检索；
- 能使用工具；
- 工具失败时知道失败；
- 能修改计划；
- 能在错误后恢复；
- 能用外部 evaluator 验证；
- 无法验证时明确保留不确定性。

也就是：

> Agent Reliability 更多来自 feedback、recovery 和 evaluation，而不是假设模型永远第一次就做对。

---

# 概念词典

## Agent

能够在多步骤任务中根据环境反馈持续决定下一步动作的模型驱动系统。

## Agent Loop

`Reason → Act → Observe → Update` 的循环。

## Context

某次模型推理当前可见的完整信息集合，不仅是用户 Prompt。

## Context Engineering

系统性选择、生成、处理和管理模型推理所需 Context 的工程方法。

## Context Window

模型单次推理能够容纳的 token 上限。更大窗口不等于更高有效利用率。

## Context Rot

输入越来越长后，模型对其中信息的有效检索和推理能力逐渐下降的现象。

## Retrieval

从模型外部数据源找到任务相关信息并送入工作 Context。

## Memory

跨步骤或跨会话保留、检索和更新信息的机制。

## Tool

模型可以调用的外部能力，例如搜索、文件读取、shell、API、数据库。

## Tool Calling

模型选择工具并生成结构化参数，由 runtime 执行工具。

## Observation

环境或工具执行后返回给 Agent 的结果。

## ReAct

把 reasoning 与 action 交错执行，并通过 observation 更新下一步决策的范式。

## ACI

Agent-Computer Interface，专门为模型与计算机环境交互设计的动作和反馈接口。

## Harness

负责 Agent 生命周期、工具执行、上下文、状态、权限、重试和验收的运行时系统。

## Guardrail

阻止常见错误或危险动作继续传播的程序化约束。

## Evaluator

判断 Agent 输出是否满足完成标准的系统。

## Deterministic Eval

由程序、规则、测试等确定性方式进行的评价。

## LLM-as-a-Judge

使用强语言模型，根据 rubric 对开放式输出进行自动评价。

## Self-Refine

通过 Generate → Feedback → Refine 循环提升第一次输出质量的方法。

## RLM

Recursive Language Model，把超长 Context 放在模型外部环境中，让模型程序化读取、拆分，并递归调用模型处理子问题。

## Inference-Time Scaling

不改变模型参数，而是在推理阶段投入更多步骤、搜索或 reasoning compute 来提高能力。

## Reasoning Model

经过专门训练或强化，倾向于在回答前使用更多推理步骤解决复杂问题的模型。

## Provenance

一条知识、结论或 Context 的原始来源信息，用于回溯和重新验证。

---

# 全部原始来源

1. A Survey of Context Engineering for Large Language Models
https://arxiv.org/abs/2507.13334

2. ReAct: Synergizing Reasoning and Acting in Language Models
https://arxiv.org/abs/2210.03629

3. Toolformer: Language Models Can Teach Themselves to Use Tools
https://arxiv.org/abs/2302.04761

4. SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering
https://arxiv.org/abs/2405.15793

5. SWE-bench: Can Language Models Resolve Real-World GitHub Issues?
https://arxiv.org/abs/2310.06770

6. Recursive Language Models
https://arxiv.org/abs/2512.24601

7. Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena
https://arxiv.org/abs/2306.05685

8. Self-Refine: Iterative Refinement with Self-Feedback
https://arxiv.org/abs/2303.17651

9. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning
https://arxiv.org/abs/2501.12948
