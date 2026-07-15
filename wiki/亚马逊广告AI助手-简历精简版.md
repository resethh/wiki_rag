---
title: 亚马逊广告智能客服 — 简历精简版
tags: [resume, project, rag, multi-agent]
sources:
  - raw/rag项目介绍.md
updated: 2026-07-15
---

# 智能客服机器人 — 简历精简版

> 基于 `raw/rag项目介绍.md` 精简，可直接贴简历。与 [[亚马逊广告AI助手-简历项目描述]] 的区别：那版含 RAG 亮点详解和选型说明（面试准备用），这版只保留简历正文。

---

**智能广告投放系统 — 智能客服机器人** | 技术负责人 | 2024.12 - 2025.07

**项目简介**：面向亚马逊广告运营与交付团队，开发基于 RAG + 多 Agent 的智能客服机器人，支持广告策略咨询、执行细节查询、效果统计等场景，降低人工运维压力。

技术栈：LangGraph / Milvus / LangChain / FastAPI / Redis / ClickHouse / Neo4j / LightRAG / Ragas

**核心职责**：

1. **需求分析与方案设计**：归类用户反馈问题（策略咨询 + 数据不一致），确定多 Agent + RAG 知识库的技术路线。

2. **知识库管理**：自研知识库管理平台，实现 FAQ 与知识库同步更新、策略审查、自定义切分；用 NER 抽取知识实体，联合业务专家构建领域术语库、同义词库、本体库；基于 LLM + 本体约束构建领域知识图谱（Neo4j），支持新策略冲突检测。

3. **系统优化**：
   - **意图识别**：意图库检索 + LLM 判断，覆盖单/多意图，低置信异常转人工。
   - **RAG 检索优化**：Query 改写扩展（同义词 + HyDE + Multi-Query）→ 多路召回（知识库 / FAQ / 检索 Agent）→ 混合检索（向量 + BM25 + RRF）→ Cross-Encoder 精排 → Redis 缓存加速。
   - **生成质量**：后校验模块（规则 + 模型双重校验），Faithfulness 自检 + 引用溯源 + 不确定拒答，降低幻觉。
   - **多智能体架构**：基于 LangGraph 构建，节点含 router / constraint / retriever / reranker / tool_caller / generator / reflector，条件边路由。状态设计（AgentState）承载全链路数据流转：对话历史（messages，近 5-10 轮）、用户上下文（QueryContext：user_id / role / 权限账户）、意图分类（intent）、约束条件（constraints）、粗召回候选（candidates）、精排结果（reranked）、工具调用结果（tool_results）、策略模板（strategy_template）、生成答案（answer）、引用溯源（citations）。支持短期/长期记忆管理、上下文过滤与压缩。

4. **数据库查询**：MCP 构建 SQL 查询接口，数据同步 ClickHouse 加速，结合用户信息做权限控制。

5. **效果评估**：建立多任务测试数据集，引入 RAGAS + LLM 评委的自动化评估体系并可视化结果。

6. **持续迭代**：收集用户反馈做问题归因，动态补充意图库、优化提示词、扩展 MCP Tools。

---

## 来源索引

- [[亚马逊广告AI助手-简历项目描述]] — 详细版（含 RAG 亮点表、选型对齐说明、MCP 代码示例）
- `raw/rag项目介绍.md` — 原始项目介绍
