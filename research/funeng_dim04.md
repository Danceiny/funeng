# 研究维度四：MCP 协议生态与模型接入策略

## 4.1 MCP 协议核心架构

### 设计哲学
MCP（Model Context Protocol）= AI 的 USB-C。标准化 AI 模型与外部工具/数据源之间的通信。

### 技术架构（五层）
1. **数据摄入层**：MCP Server 暴露结构化访问（数据库、API、文件系统）
2. **上下文管理层**：跨多步工作流保持状态
3. **Agent 通信层**：JSON-RPC 2.0 消息标准化
4. **传输层**：STDIO（本地）/ HTTP+SSE（远程）
5. **授权层**：角色级访问控制、OAuth、TLS

### 关键组件
| 组件 | 职责 | 部署模式 |
|------|------|---------|
| **Host** | AI 应用界面（如 Claude Desktop） | 客户端 |
| **MCP Client** | 嵌入 Host，翻译用户请求为 MCP 消息 | 客户端 |
| **MCP Server** | 暴露特定能力（数据库、代码仓库等） | 本地/远程 |
| **Transport** | STDIO（本地）/ HTTP+SSE（远程） | 混合 |

## 4.2 MCP 生态现状（2026 年初）

### 生态规模
- **7,000+ MCP Servers** 覆盖所有主要领域
- 市场预计 $10.3B（2025 年）
- SDK 支持：Python、TypeScript、C#、Java

### 按领域分类的代表性 Server
| 领域 | 代表性 Server | 用途 |
|------|-------------|------|
| 数据库 | PostgreSQL、MySQL、MongoDB、BigQuery | AI 直接查询分析数据 |
| 文件系统 | 本地文件、Google Drive、Dropbox | AI 读写文档 |
| API 集成 | GitHub、Slack、Jira、Linear | AI 操作开发者工具链 |
| 知识管理 | Notion、Obsidian、KnowMine | AI 搜索管理知识 |
| 搜索引擎 | Brave Search、Exa、Tavily | AI 获取实时网络信息 |
| 设计工具 | Figma、Canva | AI 辅助设计工作流 |

### 大厂支持时间线
- 2024.11：Anthropic 开源 MCP
- 2025.03：OpenAI 官方采用（ChatGPT Desktop、Agents SDK、Responses API）
- 2025.04：Google DeepMind CEO 确认 Gemini 支持
- 2025.07：Azure AI Foundry MCP Server、Google Cloud MCP Toolbox for Databases
- 2025.10：Microsoft Agent Framework 内置 MCP

## 4.3 模型接入策略

### 多模型管理架构（参考 DB-GPT SMMF）
```
┌─────────────────────────────────────────┐
│           统一模型接口层                  │
│  (OpenAI API 兼容 / 自定义协议)           │
└─────────────────────────────────────────┘
                    │
    ┌───────────────┼───────────────┐
    ▼               ▼               ▼
┌─────────┐   ┌─────────┐   ┌─────────┐
│ API 模型 │   │ 本地模型 │   │ 边缘模型 │
│ GPT-4o  │   │ Qwen2.5 │   │ 产线专用│
│ Claude  │   │ Llama 3 │   │  TinyML│
│ DeepSeek│   │ SQLCoder│   │        │
└─────────┘   └─────────┘   └─────────┘
```

### 制造业模型选择策略
| 场景 | 推荐模型 | 部署方式 | 理由 |
|------|---------|---------|------|
| 通用推理 | Qwen2.5-72B / DeepSeek-V3 | 本地 vLLM | 中文优化、开源可商用 |
| Text2SQL | SQLCoder-7B / DB-GPT-Hub 微调 | 本地 Ollama | 专业任务小模型足够 |
| 视觉质检 | YOLOv8 + 轻量 VLM | 边缘 GPU | 实时性要求 |
| 代码/配置生成 | CodeQwen / CodeLlama | 本地 | 产线 PLC/SCADA 配置 |
| 嵌入模型 | nomic-embed-text / bge-large | 本地 Ollama | 向量检索 |
| 重排序 | bge-reranker | 本地 | RAG 精排 |

### 推理加速技术栈
- **vLLM**：PagedAttention 高吞吐服务
- **llama.cpp**：CPU 优化，适合无 GPU 环境
- **Ollama**：一键本地模型管理
- **量化方案**：AWQ、GPTQ、bitsandbytes 降低显存需求
- **DB-GPT accelerator**：跨平台（Win/Mac/Linux）、跨硬件（CPU/CUDA/ROCM）统一加速

## 4.4 对 funeng 的模型接入设计建议

### 分层模型网关
```
┌────────────────────────────────────────────┐
│  funeng-model-gateway                      │
│  - 统一 OpenAI-compatible API              │
│  - 负载均衡 / 故障转移                      │
│  - 成本追踪 / Token 审计                    │
│  - 请求路由（按任务类型→最优模型）           │
└────────────────────────────────────────────┘
```

### 关键设计原则
1. **模型无关**：上层应用不感知具体模型，通过网关路由
2. **降级策略**：首选模型不可用时自动降级到备用模型
3. **本地优先**：工厂场景默认路由到本地模型，仅非敏感任务可选云 API
4. **量化自适应**：根据硬件资源自动选择模型精度（FP16/INT8/INT4）
5. **热加载**：新模型版本可不停机更新
