# 大模型从零到一学习计划 (LLM Learning Plan)

[![Gemini Powered](https://img.shields.io/badge/AI-Gemini%203%20Flash-blue)](https://deepmind.google/technologies/gemini/)
[![Status](https://img.shields.io/badge/Status-Updating-green)](https://github.com/)

> **本项目旨在建立一套完整的、面向工业级实战的大语言模型（LLM）学习路径。从最底层的数学原理到最前沿的部署技术，通过“理论导读 + 手写代码”的方式，真正拆解 LLM 的黑盒。**

---

## 🚀 项目声明
- **内容生成**：本项目的大部分核心代码实现、原理说明及结构规划由 **Gemini 3 Flash (Preview)** 协作完成。旨在通过 AI 辅助的方式更高效地梳理 LLM 复杂的知识体系。
- **初衷与目的**：本项目最初是为本人学习大模型使用，旨在通过复现 GPT/LLaMA 等核心组件来加深对模型底层逻辑的理解。
- **欢迎参观**：如果您也正在准备面试、或是想深入钻研 LLM 工程化，欢迎随时参观了解、交流讨论。
- **持续更新**：内容仍在持续优化更新中，更多实战 Notebook 正在路上。。

---

## 🛠️ 项目特色
1. **拒绝“调包”**：不只是调包 `transformers`，重点在于手动复现 RoPE、Flash Attention、LoRA 等核心算子。
2. **工业模拟**：针对 KV Cache、Speculative Decoding 等由于硬件限制难以直接运行的技术，提供了精妙且真实的 Python 逻辑模拟展示。
3. **全链路覆盖**：涵盖预训练、微调（SFT/DPO）、RLHF、量化、RAG、Agent 直至 API 部署。

---

## 📂 项目路线图 (目录概要)

```markdown
大模型学习计划/
├── 第0章_数学基础/          # 矩阵分解、信息论、数值稳定性
├── 第1章_模型架构/          # 手写 Attention, RoPE, GQA, BPE 等
├── 第2章_经典模型/          # 从零复现 BERT, GPT, LLaMA, ViT
├── 第3章_MoE架构/           # Mixture of Experts 层实现
├── 第4章_新型架构/           # Mamba/SSM 原理与实现
├── 第5章_预训练/             # 数据清洗流水线（MinHash）、混合精度
├── 第6章_微调技术/           # 手写 LoRA 与 QLoRA 实践
├── 第7-8章_强度学习与对齐/    # PPO, DPO 算法剖析与手写实现
├── 第9-11章_性能优化/        # ZeRO 实践, KV Cache, Flash Attention, 投机采样, 量化
├── 第12-14章_多模态与安全/    # CLIP, 扩散模型, RAG, ReAct Agent, 提示词安全
└── 第16-17章_综合实战与部署/  # 完整 SFT/PPO 流程, vLLM, FastAPI & Gradio 部署
```

---

## 📖 详细文件结构

```markdown
大模型学习计划/
├── README.md # 本文件
│
├── 第0章_数学基础/
│ ├── 第0章_数学基础.md
│ └── 代码/
│   ├── 1. 矩阵分解可视化.ipynb
│   ├── 2. 概率分布采样.ipynb
│   ├── 3. 信息量计算.ipynb
│   └── 4. 优化器对比实验.ipynb
│
├── 第1章_模型架构/
│ ├── 1.1_Tokenization.md
│ ├── 1.2_Embedding.md
│ ├── 1.3_Attention.md
│ ├── 1.4_位置编码.md
│ ├── 1.5_归一化层.md
│ ├── 1.6_激活函数.md
│ ├── 1.7_FFN与Dropout.md
│ ├── 1.8_残差连接.md
│ ├── 1.9_架构变体与闭环整合.md
│ └── 代码/
│   ├── 1. 手写BPE分词器.ipynb
│   ├── 2. Word2Vec训练.ipynb
│   ├── 4. 手写GQA.ipynb
│   ├── 5. 手写RoPE.ipynb
│   ├── 6. 数值对比实验.ipynb
│   ├── 7. 激活函数对比.ipynb
│   ├── 8. Dropout效果验证.ipynb
│   └── 9. 手写完整Transformer.ipynb
│
├── 第2章_经典模型/
│ ├── 第2章_经典模型.md
│ └── 代码/
│   ├── 手写BERT.ipynb
│   ├── 手写GPT.ipynb
│   ├── 手写ViT.ipynb
│   ├── 手写CLIP.ipynb
│   └── 手写LLaMA.ipynb
│
├── 第3章_MoE架构/
│ ├── 第3章_MoE架构.md
│ └── 代码/
│   └── 手写MoE层.ipynb
│
├── 第4章_新型架构/
│ ├── 第4章_新型架构.md
│ └── 代码/
│   └── 1. 手写Mamba.ipynb
│
├── 第5章_预训练/
│ ├── 第5章_预训练.md
│ └── 代码/
│   ├── 1. 损失函数实现.ipynb
│   ├── 2. 混合精度训练.ipynb
│   └── 3. 工业级数据清洗流水线.ipynb
│
├── 第6章_微调技术/
│ ├── 第6章_微调技术.md
│ └── 代码/
│   ├── 1. 手写LoRA.ipynb
│   └── 2. QLoRA实践.ipynb
│
├── 第7章_强化学习基础/
│ ├── 7.1_强化学习框架.md
│ ├── 7.2_价值函数.md
│ ├── 7.3_策略梯度方法.md
│ ├── 7.4_Actor-Critic框架.md
│ ├── 7.5_TRPO.md
│ ├── 7.6_闭环整合.md
│ └── 代码/
│   ├── 1. REINFORCE实现.ipynb
│   └── 2. Actor-Critic实现.ipynb
│
├── 第8章_RLHF与对齐/
│ ├── 8.1_RLHF流程概述.md
│ ├── 8.2_Reward_Model训练.md
│ ├── 8.3_PPO算法完整剖析.md
│ ├── 8.4_DPO直接偏好优化.md
│ ├── 8.5_最新对齐算法.md
│ ├── 8.6_LLaMA2_RLHF.md
│ ├── 8.7_闭环整合.md
│ └── 代码/
│   ├── 1. 手写PPO.ipynb
│   └── 2. 手写DPO.ipynb
│
├── 第9章_训练优化/
│ ├── 第9章_训练优化.md
│ └── 代码/
│   └── ZeRO实践.ipynb
│
├── 第10章_推理优化/
│ ├── 第10章_推理优化.md
│ └── 代码/
│   ├── 1. 解码策略对比.ipynb
│   ├── 2. KV_Cache原理与实现.ipynb
│   ├── 3. Flash_Attention原理模拟.ipynb
│   └── 4. 投机采样模拟实现.ipynb
│
├── 第11章_模型压缩/
│ ├── 第11章_模型压缩.md
│ └── 代码/
│   └── 量化实验.ipynb
│
├── 第12章_多模态/
│ ├── 第12章_多模态.md
│ └── 代码/
│   ├── 1. CLIP跨模态检索实验.ipynb
│   ├── 2. 手写多模态Projection层.ipynb
│   └── 3. 扩散模型采样过程模拟.ipynb
│
├── 第13章_Agent与应用/
│ ├── 第13章_Agent与应用.md
│ └── 代码/
│   ├── 1. RAG实现.ipynb
│   └── 2. ReAct_Agent实现.ipynb
│
├── 第14章_评估与安全/
│ └── 第14章_评估与安全.md
│ └── 代码/
│   └── 1. 提示词攻击与防御演示.ipynb
│
├── 第15章_研究方法/
│ └── 第15章_研究方法.md
│
├── 第16章_综合实战/
│ └── 代码/
│   ├── 1. 完整预训练流程.ipynb
│   ├── 2. SFT实践.ipynb
│   ├── 3. PPO+DPO训练.ipynb
│   └── 4. vLLM部署.ipynb
│
└── 第17章_私有化部署实战/
    ├── 第17章_私有化部署实战.md
    └── 代码/
        ├── 1. FastAPI流式接口开发.ipynb
        └── 2. Gradio对话网页搭建.ipynb
```

---
感谢参与学习，如果对您有帮助，欢迎给个 Star ⭐！