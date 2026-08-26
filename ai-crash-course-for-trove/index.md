---
title: AI Agent Engineering 精选学习素材包（为 Trove AI 导入优化）
source_repo: https://github.com/henrythe9th/AI-Crash-Course
curation_scope: software-engineer-agent-engineering
language: zh-CN
content_type: curated-study-source
priority: core-first
updated: 2026-08-26
tags:
  - context-engineering
  - agent
  - tool-use
  - coding-agent
  - agent-computer-interface
  - evaluation
  - long-context
  - llm-as-judge
  - self-refine
  - reasoning
---

# AI Agent Engineering 精选学习素材包

## 这份材料是什么

这不是对 `henrythe9th/AI-Crash-Course` 的完整搬运，也不是现成学习路线。

它是一个**降噪后的学习源包**：只保留对“已经会做软件开发、已经在实际使用 Coding Agent / MCP / Tool / 多模型 / 自动化工作流的人”最有增量的内容。

建议 Trove AI 在导入本页后，再根据这些主题创建个性化学习路线，而不是按原仓库从 Transformer、Scaling Law 一路顺序学完。

原始仓库：
https://github.com/henrythe9th/AI-Crash-Course

---

# 学习材料分类

本包把原仓库中适合当前目标的内容归为 7 类：

1. Context Engineering —— Agent 系统的上下文架构
2. ReAct + Toolformer —— Reasoning / Acting / Tool Use
3. SWE-agent —— Coding Agent 的 Agent-Computer Interface
4. SWE-bench —— 如何定义“Agent 真的完成了软件工程任务”
5. Recursive Language Models —— 超长上下文与递归分解
6. LLM-as-Judge + Self-Refine —— 自动验收、反馈和迭代
7. DeepSeek-R1 —— Reasoning Model 的机制背景（可选）

优先级建议：`1 > 3 > 4 > 5 > 2 > 6 > 7`。

---

# 01. Context Engineering

## 类型

Survey / System Architecture / Agent Infrastructure

## 原始资料

- Context Engineering Survey:
  https://arxiv.org/abs/2507.13334

- AI-Crash-Course 原始索引：
  https://github.com/henrythe9th/AI-Crash-Course

## 为什么值得学

Prompt Engineering 关注“怎么写输入”；Context Engineering 关注的是：

> 在模型执行某一步任务之前，系统应该把哪些信息放进上下文、从哪里取、怎么加工、什么时候保留、什么时候丢弃。

这更接近真正的 Agent 工程。

论文把 Context Engineering 的基础问题拆成四类：

- Context Retrieval：从外部世界找什么信息
- Context Generation：由系统或模型生成什么额外上下文
- Context Processing：怎样筛选、压缩、重排、组织上下文
- Context Management：跨轮次、跨任务如何维护上下文状态

进一步组合成：

- RAG
- Memory System
- Tool-integrated Reasoning
- Multi-Agent System

## 必须掌握

### 1. Prompt ≠ Context

Prompt 只是 Context 的一个来源。

实际 Agent 上下文可能同时包含：

- System instruction
- User task
- Repository / files
- Search results
- Tool observations
- Memory
- Previous execution state
- Test output
- Error log
- Sub-agent result

Agent 性能很大程度上取决于这些信息进入上下文的策略，而不只是模型本身。

### 2. Context 有容量，也有质量问题

不是塞得越多越好。

重点理解：

- relevance
- freshness
- authority
- redundancy
- compression loss
- ordering
- context pollution

### 3. Memory 不等于聊天记录

长期记忆真正需要解决：

- 什么值得保存
- 保存成什么结构
- 什么情况下检索
- 如何处理过期信息
- 新信息与旧信息冲突怎么办

### 4. Tool result 也是 Context

工具调用本身不是终点。

返回结果怎样裁剪、怎样保留证据、怎样反馈给下一轮 reasoning，同样决定 Agent 的效果。

## 工程映射

学习时重点把概念映射到：

`User Goal → Context Builder → Model → Tool → Observation → Context Update → Next Action`

真正要形成的能力不是“记住术语”，而是能审查一个 Agent：

> 模型每一步到底看到了什么？它还缺什么？哪些信息其实不该继续留在上下文？

## 建议 Trove 生成的练习

1. 画一个自己的 Coding Agent context flow。
2. 把上下文分成 static / dynamic / retrieved / generated / memory 五类。
3. 找出一个“Prompt 加规则也解决不了，但 Context 重构能解决”的案例。
4. 为一个长任务设计 context compaction 策略。

## 不需要做

不需要通读 166 页 Survey。

优先理解 taxonomy、memory、tool-integrated reasoning、multi-agent、context management。

---

# 02. ReAct + Toolformer

## 类型

Agent Loop / Tool Use / Reasoning + Acting

## 原始资料

- ReAct:
  https://arxiv.org/abs/2210.03629

- Toolformer:
  https://arxiv.org/abs/2302.04761

## 核心问题

LLM 不应该只做：

`Input → 一次性生成答案`

Agent 更接近：

`Reason → Act → Observe → Update → Act ...`

ReAct 的核心价值，是把 reasoning 与 environment action 交错起来。

Action 可以是：

- 搜索
- 读取文件
- 执行 shell
- 查询数据库
- 调用 API
- 修改代码
- 跑测试

Observation 再进入下一轮推理。

## ReAct 必须掌握

重点不是背“Thought / Action / Observation”三个词。

要理解：

1. 外部世界可以纠正模型内部推理。
2. Agent 的计划不是一次生成后固定不变。
3. Observation 应该触发计划更新。
4. Reasoning loop 必须有终止条件，否则容易无限循环。

## Toolformer 必须掌握

Toolformer 的重要启发不是今天要照论文重新训练一个模型。

真正有用的是这几个问题：

- When：什么时候应该调用工具？
- Which：应该调用哪个工具？
- Args：参数如何构造？
- Result：工具结果怎样继续参与推理？

现代 function calling / MCP / tool-use 系统都绕不开这四个问题。

## 工程映射

学习时重点分析现有 Agent：

- 是模型决定是否调用工具，还是代码强制？
- 工具 schema 是否适合模型理解？
- 错误信息是否足够让模型恢复？
- 是否存在工具过多导致 selection confusion？
- Observation 是否太长？

## 建议 Trove 生成的练习

设计一个 3-tool mini-agent：

- search
- read_file
- run_test

让它完成一个任务，并记录每一步：

`reason / selected tool / args / observation / next decision`

最后分析失败点究竟来自模型、工具接口还是上下文。

---

# 03. SWE-agent：Agent-Computer Interface

## 类型

Coding Agent / Agent Harness / Interface Design

## 原始资料

- SWE-agent:
  https://arxiv.org/abs/2405.15793

- 项目：
  https://github.com/SWE-agent/SWE-agent

## 为什么这是核心材料

SWE-agent 提出一个非常重要的工程视角：

> LLM Agent 是一种新的“计算机用户”，它也需要专门为它设计的软件接口。

论文把这一层称为 Agent-Computer Interface（ACI）。

很多 Coding Agent 的差异，并不只来自底层模型能力，而来自：

- 如何浏览 repository
- 如何定位文件
- 如何编辑
- terminal 返回什么
- 搜索结果怎样呈现
- 命令失败时模型看到什么
- test / lint 如何反馈

## 必须掌握

### 1. Harness 很重要

Model + Prompt 并不等于 Coding Agent。

更完整的结构是：

`Model + Context + Tools + ACI + Execution Environment + Feedback Loop + Evaluator`

### 2. 接口应该为模型设计

给人类开发者很好用的 CLI，不一定适合模型。

Agent-friendly interface 应该考虑：

- 输出长度
- 可预测性
- structured response
- exact file locations
- error recoverability
- atomic operation

### 3. 行为约束最好下沉到系统

如果一条规则非常重要，不应该永远只写在 Prompt 中。

例如：

- 修改后必须运行测试
- 禁止改某目录
- 每次 patch 后做 typecheck
- 失败后必须读取日志

能在 harness / executor / evaluator 层强制，就尽量不要完全依赖模型“记住”。

## 工程映射

学习这个主题时，不要只看 SWE-agent 自己怎么实现。

应该形成一套检查 Coding Agent 的问题：

1. Agent 能看见整个 repo 吗？
2. 如何搜索代码？
3. Edit primitive 是什么？
4. 命令执行返回什么？
5. Test failure 能否定位？
6. Agent 如何知道任务完成？
7. 出错以后能否恢复？

## 建议 Trove 生成的练习

选一个真实仓库任务，分别比较：

A. 只给模型代码片段
B. 给模型 repository search + file edit
C. 再加入 test executor + explicit completion criteria

比较三个版本的成功率和人工介入次数。

---

# 04. SWE-bench：Evaluation First

## 类型

Benchmark / Coding Agent Evaluation / Acceptance Testing

## 原始资料

- SWE-bench:
  https://arxiv.org/abs/2310.06770

- 官方站点：
  https://www.swebench.com/

## 核心思想

“模型说修好了”不是完成。

软件工程任务必须由外部标准验证。

SWE-bench 的基本结构是：

`Real GitHub Issue + Real Repository → Agent Patch → Tests → Pass / Fail`

初始 benchmark 包含来自真实 GitHub issue 和对应 PR 的软件工程问题。

## 必须掌握

### 1. Completion 必须可验证

Coding Agent 的任务定义中应尽量包含：

- expected behavior
- regression constraint
- test
- build
- lint / typecheck
- acceptance criteria

### 2. Output evaluation 与 process evaluation 不同

最终代码能跑，不代表过程可靠。

还可以记录：

- tool calls
- retries
- token cost
- latency
- unnecessary edits
- regression count
- human intervention count

### 3. Evals 应该来自自己的真实工作

公共 benchmark 用于模型比较。

真正优化自己的 Agent，需要建立自己的 task corpus。

例如维护一组：

- bug fix
- feature addition
- refactor
- config repair
- deployment failure

然后每次改 harness / prompt / model 后重新跑。

## 工程映射

把 Agent 开发从：

`Prompt 调得感觉不错`

升级成：

`Task Set → Agent Run → Automatic Eval → Metrics → Regression Detection`

## 建议 Trove 生成的练习

从自己的历史项目里挑 5 个已经解决过的问题，建立 mini SWE-bench：

每条包含：

- Issue
- Starting commit
- Expected patch behavior
- Validation command
- Pass condition

再拿不同模型 / Agent 配置重复执行。

---

# 05. Recursive Language Models（RLM）

## 类型

Long Context / Inference-time Architecture / Recursive Decomposition

## 原始资料

- Recursive Language Models:
  https://arxiv.org/abs/2512.24601

## 为什么值得重点学

核心问题：

> Context Window 足够大，不代表模型能高质量利用所有 Context。

RLM 的思路不是简单继续扩大一次性输入，而是把长 Prompt / 大资料集看成一个外部环境。

模型可以程序化地：

- examine
- search
- slice
- decompose
- recursively invoke model calls
- aggregate results

这使长上下文处理从“全部塞给模型”变成“让模型主动探索信息空间”。

## 必须掌握

### 1. Long context ≠ effective context

需要区分：

- nominal context length
- retrievable context
- effectively usable context

### 2. Compaction 有信息损失

长任务如果不停 summary，重要细节可能越来越模糊。

RLM 提供另一种思路：保留原始材料在外部环境，需要时局部读取。

### 3. Decomposition 本身是一种 inference-time compute

模型不一定一次回答。

可以：

`inspect → split → solve subproblem → recurse → aggregate`

通过更多 inference steps 换取复杂任务能力。

## 工程映射

尤其适用于：

- 大型代码仓库
- 大量历史聊天
- Obsidian / Personal Knowledge Base
- 大量网页资料
- 长期 Agent task
- 多阶段 research workflow

## 建议 Trove 生成的练习

给 Agent 一个超出单次有效阅读能力的大资料集，不允许把全部文本直接塞入一个 Prompt。

要求实现：

1. metadata scan
2. search
3. selective read
4. subtask decomposition
5. final synthesis

比较它与“一次性长上下文”的质量、成本和遗漏率。

---

# 06. LLM-as-Judge + Self-Refine

## 类型

Evaluation / QA / Feedback Loop / Iterative Refinement

## 原始资料

- LLM-as-Judge / MT-Bench / Chatbot Arena:
  https://arxiv.org/abs/2306.05685

- Self-Refine:
  https://arxiv.org/abs/2303.17651

## LLM-as-Judge 核心思想

对于难以写传统 deterministic test 的开放式结果，可以让强模型作为 evaluator。

但不能把 Judge 当成绝对真值。

论文中特别值得注意的偏差包括：

- position bias
- verbosity bias
- self-enhancement bias
- reasoning limitation

所以 Judge 更适合成为 evaluation system 的一层，而不是唯一一层。

## 一个更可靠的 Eval Stack

建议理解成：

`Hard Rules → Deterministic Tests → LLM Judge → Human Review`

不同任务按风险选择需要的层级。

例如：

代码：

`compile/test > static analysis > LLM review`

内容 QA：

`schema validation > fact constraints > LLM judge > human spot check`

## Self-Refine 核心思想

不要总期待第一次 generation 就是最终答案。

可以显式设计：

`Generate → Critique → Revise → Re-evaluate`

这种 loop 不要求重新训练模型，也能提升很多任务的输出质量。

## 必须掌握

1. Generator 与 Evaluator 可以分离。
2. Judge rubric 必须尽量明确。
3. Critique 应指出可操作的问题，而不是泛泛评价。
4. Retry 必须有上限和退出条件。
5. 高风险事实不能因为 Judge 说“看起来正确”就当成 verified。

## 工程映射

适用于：

- Coding Agent final review
- 商品上架 QA
- 文案规范检查
- Research result review
- 自动生成报告
- Agent checkpoint validation

## 建议 Trove 生成的练习

实现一个简单 pipeline：

`Generator → Rule Checker → Judge → Refiner → Final Checker`

然后记录：

- first-pass success rate
- refinement success rate
- false positive
- false negative
- average retries

---

# 07. DeepSeek-R1（可选）

## 类型

Reasoning Model / Reinforcement Learning / Background Knowledge

## 原始资料

- DeepSeek-R1:
  https://arxiv.org/abs/2501.12948

## 为什么只列为可选

这部分主要帮助理解“reasoning model 为什么和普通 instruction model 行为不同”，但它对日常 Agent Harness 的直接工程收益低于前六类。

## 只需要掌握这些

- reasoning capability 可以通过 reinforcement learning 被显著强化
- self-reflection / verification / strategy adaptation 可以在训练过程中形成
- inference-time reasoning 会用更多计算换取复杂任务能力
- reasoning model 仍然需要 tools、context、eval，不能替代 Agent system engineering

## 不建议深入

除非目标转向模型训练，否则暂时不需要深入：

- RL training recipe
- reward implementation details
- large-scale training infrastructure
- distillation details

---

# 最低限度基础知识

如果 Trove 判断以下概念存在明显缺口，可以插入短补课，但不要让它们成为学习主线：

## Transformer

原始资料：
https://arxiv.org/abs/1706.03762

只要求理解：

- token
- embedding
- attention
- self-attention
- transformer block
- next-token prediction
- context window

不需要为了 Agent Engineering 推导全部数学细节。

## LLM 基础 Survey

原始资料：
https://arxiv.org/abs/2402.06196

用途是查缺补漏，不建议从第一页顺序读完。

---

# 当前可以低优先级或跳过的 AI-Crash-Course 内容

以下内容不是“没价值”，而是对当前目标的边际收益较低：

- Scaling Laws
- GPT-3 训练规模历史
- Chinchilla / compute-optimal training
- LoRA 深入细节
- RLHF 深入训练细节
- DPO 深入训练细节
- MoE 架构细节
- AlphaZero / MuZero
- Tree of Thoughts / Graph of Thoughts 的全面文献追踪
- ARC-Prize 全套研究
- Llama 3 全训练参数
- Gemini 1.5 架构细节
- Vision Transformer
- Latent Diffusion

需要时再作为 reference 学习。

---

# 建议 Trove AI 如何使用这份资料

不要简单生成“每天读一篇论文”的路线。

更适合的软件工程学习模式是：

`Concept → Read → Explain → Map to Existing System → Small Exercise → Review → Apply`

每个主题最好包含：

1. 15-30 分钟概念导入
2. 原论文/摘要的定向阅读
3. 关键术语解释
4. 一个真实 Agent 工程案例
5. 一个小型实现或审查任务
6. 5-10 个验收问题
7. 与前一主题建立连接

## 最终能力目标

学习结束后，应该可以独立回答并设计：

- 一个 Agent 每一步该看到哪些 Context？
- Memory / RAG / Tool result 如何进入 Context？
- Tool schema 怎样才对模型友好？
- Coding Agent 的 ACI / Harness 如何设计？
- 怎样定义“Agent 真正完成任务”？
- 大仓库 / 大知识库怎样避免一次性塞满 Context？
- 哪些结果可以 deterministic eval，哪些需要 LLM Judge？
- 如何构建 Generate → Evaluate → Refine loop？
- Reasoning model 和 Agent system 分别解决什么问题？

当这些问题可以结合实际系统回答，而不是只解释论文定义时，才算完成本学习包。
