# 研究维度一：开源 Agent 框架全景与能力对比（2025-2026）

## 1.1 主流框架生态位与 Stars 数据（截至 2026 年 Q1）

| 框架 | GitHub Stars | 核心定位 | 许可证 | 最佳场景 |
|------|-------------|---------|--------|---------|
| **AutoGPT** | 179,000+ | 自主探索型 Agent 平台 | Polyform Shield | 快速原型、个人助理 |
| **LangChain + LangGraph** | 95,000+ | 模块化 LLM 应用工具箱 + 状态机编排 | MIT | 复杂生产级 Agent 系统 |
| **LlamaIndex** | 45,000+ | 数据 + RAG 优先的索引与查询 | MIT | 企业知识库、文档智能 |
| **CrewAI** | 39,000+ | 角色驱动多 Agent 协作 | MIT | 团队模拟、任务调度 |
| **MetaGPT** | 60,000+ | 结构化软件开发模拟 | MIT | 代码生成、MVP 原型 |
| **AG2 (原 AutoGen)** | 40,000+ | 对话驱动多 Agent 系统 | Apache 2.0 | 研究、复杂对话编排 |
| **DB-GPT** | 15,000+ | AI 原生数据应用开发框架 | MIT | 数据智能、Text2SQL、GBI |
| **Hermes Agent** | 60,000+（2 个月内） | 24/7 云原生自主 Agent | - | 长期自主运行、持续学习 |

## 1.2 框架能力矩阵对比

### 编排哲学
- **LangGraph**: 显式状态机控制流，开发者定义每个状态转移。适合需要精细控制的生产环境。
- **CrewAI**: 角色定义 + 任务分配 + 动态协作。适合快速原型和企业级多 Agent 工作流。
- **AutoGPT**: 目标驱动自主探索，适合开放域任务但可控性较弱。
- **AG2**: 对话式多 Agent 协作，基于事件总线 MemoryStream，支持并发安全复用。

### 吞吐量与延迟（参考数据）
- LangChain: ~1000+ TPS, 150ms/请求
- CrewAI: ~800 TPS, 200ms/请求
- AutoGen: ~500 TPS, 300ms/请求
- AutoGPT: ~300 TPS, 400ms/请求
- MetaGPT: ~400 TPS, 250ms/请求

### 成本效率（10,000 任务/月，GPT-4o 定价）
- LangChain: $80-310（最低）
- AutoGPT Platform: $50-250
- CrewAI: $140-430

## 1.3 2025-2026 关键趋势

1. **MCP（Model Context Protocol）成为事实标准**：Anthropic 2024 年 11 月开源，2025 年 OpenAI、Google、Microsoft 全面支持。截至 2026 年初，生态已有 7,000+ MCP Servers，市场预计达 $10.3B。
2. **框架融合而非替代**：LangGraph 作为编排骨干，可委派子任务给 CrewAI Agent 或 AutoGen 对话，形成混合架构。
3. **记忆层独立化**：Mem0、Letta、Zep 等记忆系统从框架中抽离，成为可插拔基础设施层。
4. **微软统一 Agent 框架**：2025 年 10 月发布 Microsoft Agent Framework，合并 AutoGen + Semantic Kernel，进入维护模式的原项目需迁移。

## 1.4 DB-GPT 架构深度解析

### v0.7.0 模块化重构（2025 年 3 月）
DB-GPT 将原 `dbgpt` 包拆分为 6 个独立模块：

| 模块 | 职责 | SDK 发布 |
|------|------|---------|
| **dbgpt-core** | AWEL、模型、Agent、RAG、存储、数据源等核心接口定义 | Python SDK |
| **dbgpt-ext** | 数据源扩展、向量/图存储扩展、模型接入扩展 | Python SDK |
| **dbgpt-serve** | 各模块原子化 RESTful 服务 | 无 SDK |
| **dbgpt-app** | ChatData、ChatKnowledge、ChatExcel、Dashboard 等业务场景 | 无 SDK |
| **dbgpt-client** | 统一 Python SDK 客户端 | Python SDK |
| **dbgpt-accelerator** | 模型推理加速（vLLM、llama.cpp、AWQ、GPTQ 等） | 跨平台环境 |

### 核心能力栈
- **RAG 框架**：支持 GraphRAG（图社区摘要 + 混合检索，成本比 MS GraphRAG 低 50%）
- **GBI（生成式 BI）**：自然语言到数据洞察
- **Text2SQL 微调**：Spider 数据集 82.5% 准确率，支持 LLaMA、Qwen、ChatGLM 等
- **AWEL 工作流编排**：Agentic Workflow Expression Language，支持 DAG 编排
- **多模型管理（SMMF）**：统一接口管理多种 LLM
- **数据源集成**：数据库、Excel、数据仓库等

### 与顶级框架的 Gap 分析
| 能力维度 | DB-GPT 现状 | 顶级框架水平 | Gap 等级 |
|---------|------------|------------|---------|
| 记忆系统 | 基础对话轮次/Token 记忆 | Mem0/Letta 多层语义记忆 | **大** |
| 自进化能力 | 数据驱动自演进（声明式） | Hermes/Coral 持续技能学习 | **大** |
| MCP 支持 | 未原生集成 | LangChain/CrewAI 原生支持 | **中** |
| 多 Agent 编排 | AWEL DAG 编排 | LangGraph 状态机 + 人机协同 | **中** |
| 模型接入 | 丰富（100+ 模型） | 同等丰富 | 无 |
| 本地部署 | 支持（Docker/源码） | 同等支持 | 无 |
| 可视化 | GPT-Vis 前端 | 各有特色 | 小 |

