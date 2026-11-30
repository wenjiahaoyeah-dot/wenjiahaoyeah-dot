<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img src="./assets/banner-dark.svg" alt="Jiahao Wen · Engineering AI Agents" width="100%">
</picture>

你好，我是 **温家豪（Jiahao Wen）**，来自郑州大学。我做 **AI Agent 系统工程**，关注多智能体如何协作、检索和记忆如何支持决策，以及工具调用如何做到有边界、可追踪、可回归验证。

## 代表项目

### [TripGear ↗](https://github.com/wenjiahaoyeah-dot/TripGear) · 行前装备选型 Agent

根据行程、预算和偏好检索装备、对比历史报价。搜索与交易 Agent 分工，前端通过 AG-UI 流式展示商品卡和对比表，写入本地订单前需要用户确认。项目包含长期偏好记忆和 **600 个 Skill 评测用例**。

[![TripGear 工作台预览，展示对话、装备卡片与筛选结果](https://raw.githubusercontent.com/wenjiahaoyeah-dot/TripGear/main/assets/readme/tripgear-preview.jpg)](https://github.com/wenjiahaoyeah-dot/TripGear)

`AgentScope` · `AG-UI` · `React + TypeScript` · `Qdrant + BM25` · `Langfuse`

### [AskNova ↗](https://github.com/wenjiahaoyeah-dot/AskNova) · 多智能体客服问答

结合模型、向量相似度和规则识别意图，依场景调度技术、账务和通用客服 Agent。混合检索提供知识依据，MCP 工具按角色授权，复杂问题可转人工，问答质量通过 LLM-as-a-Judge 回归验证。

`FastAPI` · `MCP` · `ChromaDB + BM25` · `Redis` · `Prometheus`

### [data-analysis-agent ↗](https://github.com/wenjiahaoyeah-dot/data-analysis-agent) · 受控 SQL 数据分析

从读表、生成查询到输出图表和报告。LangGraph 支持断点恢复，SQLGlot 在执行前检查单语句、只读权限和允许访问的表，执行后对照业务指标口径做一致性校验。

`LangGraph` · `SQLGlot` · `DuckDB` · `Streamlit`

## 工程关注点

- **编排与恢复** · 多智能体路由、并行协作、结果合成与断点恢复。
- **检索与记忆** · 用向量召回和 BM25 并行检索，经 RRF 融合与重排，再按需召回长期偏好。
- **工具边界与评测** · 用 MCP 角色权限、SQL AST 校验和显式确认约束工具，用 OpenTelemetry、Langfuse 和回归用例验证行为。

欢迎在项目的 Issue 或 PR 里交流。 [查看全部仓库 ↗](https://github.com/wenjiahaoyeah-dot?tab=repositories)
