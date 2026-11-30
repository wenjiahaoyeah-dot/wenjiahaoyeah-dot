<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="温家豪 · AI Agent 系统工程师" src="./assets/banner-dark.svg" width="100%" />
  </picture>
</div>

<br />

你好，我是 **温家豪（Jiahao Wen）**，来自 **郑州大学（Zhengzhou University）**。专注于 **AI Agent 系统工程与生产级架构落地**，长期深耕 **Multi-Agent 多智能体编排**、**Hybrid RAG 与长期记忆**、**协议化工具安全（MCP / AG-UI / AST 校验）** 以及 **全链路可观测与自动化评测体系**。

> 专注 AI Agent 系统工程与开源实践 · [GitHub 主页](https://github.com/wenjiahaoyeah-dot) · 欢迎通过 Issue / PR 交流

---

### 核心代表项目

<table>
  <tr>
    <td width="100%" valign="top">
      <strong><a href="https://github.com/wenjiahaoyeah-dot/TripGear">TripGear · 全栈多智能体行前装备选型与交易 Agent</a></strong><br />
      <sub>多智能体调度 · AG-UI 流式结构化交互 · 混合检索与长期偏好记忆 · 600-Case Skill 评测</sub>
      <ul>
        <li><strong>分层编排与洋葱架构</strong>：基于 DDD 洋葱分层与 AgentScope 2.x 构建，<code>MainAgent</code> 统一调度 <code>SearchAgent</code> 与 <code>TradeAgent</code>，支持跨品类选型、多轮筛选、横向对比与历史报价核验。</li>
        <li><strong>结构化交互与确认闭环</strong>：通过 AG-UI 协议驱动 React 18 + TypeScript 前端流式渲染商品卡片、规格对比表、澄清表单，并在本地 SQLite 订单/库存写入前强制触发显式确认卡片。</li>
        <li><strong>记忆、检索与扩展机制</strong>：Qdrant 向量检索 + BM25 + RRF 融合与可选 Rerank；支持用户私有 Markdown Skills（<code>/skill</code>）、审批制正负向长期偏好召回及上下文分层裁剪。</li>
        <li><strong>可观测与评测闭环</strong>：集成 OpenTelemetry（OTLP）与 Langfuse 追踪工具与模型思考流，内置检索评测看板与 600-case Skill 场景评测集。</li>
      </ul>
      <code>Python 3.11+</code> <code>AgentScope 2.x</code> <code>FastAPI</code> <code>AG-UI</code> <code>React 18 / TypeScript</code> <code>Qdrant</code> <code>BM25 + RRF</code> <code>SQLite</code> <code>OTLP / Langfuse</code>
    </td>
  </tr>
  <tr>
    <td width="100%" valign="top">
      <strong><a href="https://github.com/wenjiahaoyeah-dot/AskNova">AskNova · 企业级多智能体客服知识问答系统</a></strong><br />
      <sub>三路意图融合 · 角色化并行协同 · Hybrid RAG + 原生 MCP · LLM-as-a-Judge 回归评测</sub>
      <ul>
        <li><strong>三路加权意图识别</strong>：融合 LLM Few-shot、向量相似度（BGE-M3 / 本地 N-gram 兜底）与规则引擎输出意图、实体与紧急度，精准分流订单、账务售后与技术排查场景。</li>
        <li><strong>多智能体并行协同与兜底</strong>：针对复合问题并行调度 <code>General</code> / <code>Technical</code> / <code>Billing</code> / <code>Escalation</code> 角色 Agent，由 <code>Composer</code> 合成最终回复并支持人工工单兜底流转。</li>
        <li><strong>Hybrid RAG 与标准化 MCP</strong>：查询改写后并行执行 ChromaDB 向量召回与中文字符/二元分词 BM25 检索，经 RRF 融合去重与重排；内置标准 MCP Server/Client，实现工具白名单与角色权限隔离。</li>
        <li><strong>高可用治理与评测</strong>：基于 Redis 实现会话锁、请求幂等与工具超时熔断，支持工具链路追踪、Prometheus 指标暴露及 4 维度 LLM-as-a-Judge 基线回归评测。</li>
      </ul>
      <code>Python 3.12</code> <code>FastAPI</code> <code>MCP</code> <code>ChromaDB</code> <code>BGE-M3 / BM25</code> <code>Redis</code> <code>Prometheus</code> <code>Docker Compose</code>
    </td>
  </tr>
  <tr>
    <td width="100%" valign="top">
      <strong><a href="https://github.com/wenjiahaoyeah-dot/data-analysis-agent">data-analysis-agent · 带五重 SQL 安全护栏的智能数据分析平台</a></strong><br />
      <sub>LangGraph 状态机与断点恢复 · SQLGlot AST 五重只读拦截 · 指标语义层后置校验</sub>
      <ul>
        <li><strong>受控自主分析循环</strong>：基于 LangGraph 与 SQLite Checkpointer 构建有界工具调用环（Schema 探查 → 列画像 → 安全 SQL 执行与报错自修复 → 图表绘制与 Markdown 报告导出），支持任务暂停与恢复。</li>
        <li><strong>五重 AST SQL 安全护栏</strong>：使用 SQLGlot 解析抽象语法树，严格强制单语句执行、只读操作约束、上传表白名单隔离、危险表函数拦截与自动 <code>LIMIT</code> 注入，并在只读 DuckDB 中禁用外部网络访问与设置超时中断。</li>
        <li><strong>指标语义层防幻觉</strong>：将业务指标口径注入上下文，并通过启发式 AST 对比对生成 SQL 进行后置一致性校验（区分 <code>pass</code> / <code>info</code> / <code>deviation</code>），完整记录每次执行的耗时与 Token 消耗。</li>
      </ul>
      <code>Python</code> <code>LangGraph</code> <code>DuckDB</code> <code>SQLGlot</code> <code>FastAPI</code> <code>Streamlit</code> <code>PostgreSQL</code> <code>Docker</code>
    </td>
  </tr>
</table>

---

### 核心工程能力矩阵

| 能力域 | 核心实践与技术栈 |
| :--- | :--- |
| **Agent 编排架构** | LangGraph 状态机与 Checkpointer 断点恢复 · AgentScope 2.x · DDD 分层架构 · 多智能体并行路由与结果合成 · 上下文分层裁剪与预算控制 |
| **检索与记忆系统** | Hybrid RAG（Qdrant / ChromaDB + 中文 BM25 + RRF 融合 + Rerank）· 查询改写 · 审批制长期偏好记忆 · Episodic 摘要与用户画像 |
| **协议、工具与安全** | MCP Server/Client 权限隔离 · AG-UI 流式协议与前端结构化交互 · SQLGlot AST 五重安全护栏 · DuckDB 只读沙箱与超时中断 · Redis 会话锁与熔断 |
| **可观测与评测体系** | OpenTelemetry（OTLP）· Langfuse 链路追踪 · Prometheus 监控指标 · LLM-as-a-Judge 四维自动评测 · 检索看板与 600-case Skill 回归测试 |
| **后端与数据基建** | Python 3.11/3.12 · FastAPI · React 18 / TypeScript · Streamlit · DuckDB · SQLite · PostgreSQL · Redis · Docker Compose |

---

### 工程实践原则

- **安全先于自治**：所有工具调用与高风险操作默认经过白名单、AST 静态校验、预算上限与显式人工确认边界，拒绝无约束的黑盒执行。
- **评测驱动迭代**：把意图路由、Hybrid RAG 召回与 Skill 触发做成可量化、可回归的基线评测集，用数据而非直觉驱动 Prompt 与架构演进。
- **端到端工程交付**：从底层数据与向量检索、服务容错与可观测埋点，到前端流式结构化交互与容器化部署，坚持完整闭环交付。
