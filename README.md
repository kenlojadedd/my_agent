# 一个基础的供应链助手agent长啥样
## agent需要在给定目标下，自己根据context（tool，rag，exec_result，memory，history）输出llm结果，直到达到目标。
## agent在独立构建其个体的时候，需要注意可复现，鲁棒性地交付任务（还不设计到agent编排，多agent协同情况下）
## 这涉及到了怎么在limited context里最大程度的约束LLM幻觉，从而输出为用户想要的结果

---

## 核心能力

本项目不是又一个“RAG问答Demo”，而是一个**完整、可治理、可追溯、生产就绪的 Agentic 系统原型**，直接体现我对以下关键能力的深度掌握：

- **Agentic 架构设计**：实现感知（RAG）→ 决策（LLM + 工具选择）→ 行动（Sandbox 执行）→ 反思（日志/引用）的闭环  
- **RAG 工程化与治理**：混合检索（BM25 + HNSW + IVF-PQ）+ RRF 融合 + 每条结果带 `source_id`/`table`/`row_id` 引用  
- **Context Engineering**：渐进式披露（Progressive Disclosure）+ Manus-like 内存 offload + 三层记忆分离  
- **安全工具调用**：所有工具以脚本形式存在，在 Docker Sandbox 中执行（无网络、只读、超时）  
- **长对话状态管理**：支持 100+ 轮对话，短期（内存）、长期（SQLite）、永久（知识库）记忆分层存储  
- **透明性与可解释性**：Web UI 双模式 + 内嵌 Terminal 日志，实时展示 Context 组装、工具调用、引用来源  
- **工程落地思维**：代码无过度封装、依赖明确（uv + Python 3.11）、macOS 一键启动（zsh）

> 💡 **总结**：一个**可信、可控、可扩展的 AI Agent 系统**——

---

## 🔍 为什么这些技术选择至关重要？

| 技术 | 为什么选它？ | 替代方案为何不足？ |
|------|-------------|------------------|
| **BM25 + Dense (HNSW/IVF-PQ) + RRF** | 供应链查询既有关键词（如 SKU 编号），也有语义（如“延迟风险”）。单一检索会漏召回或降相关性。RRF 无需校准分数即可融合排名。 | 单纯向量搜索 → 丢失精确匹配；单纯关键词 → 无法理解意图 |
| **渐进式披露（Progressive Disclosure）** | LLM 上下文窗口有限（如 32K）。若一次性注入所有工具文档，会挤占用户 query 和历史记忆，导致幻觉或信息丢失。按需加载是 Agentic 系统的必备设计。 | 全量注入工具文档 → 上下文爆炸，性能下降，可靠性降低 |
| **Docker Sandbox 执行** | Agent 可能被诱导执行危险操作。脚本式调用 + 容器隔离确保：无网络、无文件写入、超时终止，符合最小权限原则。 | 直接让 LLM 生成 JSON 并执行 → 无审计、不可控、高风险 |
| **Manus-like Memory Offload** | 真实业务场景需支持百轮对话。简单截断历史会丢失上下文。智能摘要后持久化（offload to disk）保留关键信息，同时控制 token 消耗。 | 仅用 in-context memory → 无法支持长对话；无 offload → 成本飙升 |
| **双模式 Web UI** | 产品必须可观察。轮次模式用于调试/审计，查询模式用于日常使用。两者结合，既满足开发者也满足运营人员需求。 | 仅提供聊天界面 → 黑盒，无法建立信任 |


---

## 🏗️ 技术架构图

```mermaid
graph TD
    A[User Query] --> B{Intent Classification}
    B --> C[RAG Engine]
    C --> D[Hybrid Retrieval]
    D --> D1[BM25: Keyword Match]
    D --> D2[HNSW/IVF-PQ: Semantic Search]
    D1 & D2 --> D3[RRF Fusion]
    D3 --> E[Context Builder]
    E --> F[Progressive Disclosure]
    F --> G{LLM Decides: Use Tool?}
    G -- Yes --> H[Docker Sandbox]
    H --> I[Skill Script Execution]
    I --> J[Structured Output]
    G -- No --> K[Direct LLM Response]
    J & K --> L[Memory Manager]
    L --> L1[Short-term: In-memory]
    L --> L2[Long-term: SQLite]
    L --> L3[Permanent: Knowledge Base]
    L --> M[Web UI]
    M --> N[Round Mode: Per-turn Audit]
    M --> O[Query Mode: Real-time Prompt View]
    M --> P[Terminal: Live Logs]
```

---
## 🏗️ 流程图
```mermaid
sequenceDiagram
    participant User as "User"
    participant UI as "Web UI"
    participant Agent as "Agentic Core"
    participant RAG as "RAG Engine"
    participant Memory as "Memory Manager"
    participant Sandbox as "Docker Sandbox"

    User->>UI: 输入查询（如“检查A001签收率”）
    UI->>Agent: 发送请求
    Agent->>RAG: 检索相关数据（BM25 + HNSW + RRF）
    RAG-->>Agent: 返回带引用的 chunks
    Agent->>Memory: 获取短期/长期记忆
    Agent->>Agent: 组装 Context（渐进式披露：仅注入必要工具描述）
    Agent->>Agent: LLM 决策是否调用工具
    alt 需要工具
        Agent->>Sandbox: 启动 Docker 容器执行 skill 脚本
        Sandbox-->>Agent: 返回结构化结果
        Agent->>Memory: 更新长期记忆（如“用户关注A001”）
    end
    Agent-->>UI: 返回响应 + 引用 + 执行日志
    UI->>User: 展示结果 + Terminal 日志 + 可追溯引用
```
