# 第13章 Agent 与应用 (Agent and Applications)

随着大语言模型 (LLM) 能力的提升，我们不再满足于简单的对话，而是希望模型能够利用外部工具和知识来解决复杂问题。

## 1. RAG (Retrieval-Augmented Generation)
**检索增强生成** 是解决 LLM “幻觉”和知识时效性问题的核心技术。
- **原理**：在模型生成回答前，先从非结构化数据库（如 PDF、知识库）中检索相关信息，作为背景上下文（Context）输入给模型。
- **流程**：文档加载 -> 文本分块 (Chunking) -> 向量化 (Embedding) -> 向量检索 -> 提示词构建 -> 生成。

## 2. Agent (智能体)
Agent 是能够自主规划、调用工具并执行任务的系统。
- **推理模型**：常用的有 ReAct (Reasoning + Acting) 架构。
- **核心组件**：
    - **规划 (Planning)**：任务分解、自我反思。
    - **记忆 (Memory)**：短期记忆 (Context)、长期记忆 (Vector DB)。
    - **工具 (Tools)**：搜索、计算器、代码执行、API 调用。

## 3. 函数调用 (Function Calling)
- **原理**：模型不直接执行操作，而是根据用户意图输出符合特定格式（如 JSON）的参数，由外部代码执行后再返回结果。
- **典型应用**：连接实时天气服务、操作数据库。

## 4. 评估 (Evaluation)
如何衡量 RAG 或 Agent 的好坏？
- **RAGAS 框架**：评估忠诚度 (Faithfulness)、相关性 (Relevance) 等指标。
- **AgentBench**：针对复杂任务能力的综合评估。
