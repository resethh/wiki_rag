---
title: 亚马逊广告 AI 助手 — RAG 开发技术方案（可落地实现蓝图）
tags: [project, rag, development, implementation, langgraph, fastapi, pgvector, lightrag]
sources:
  - wiki/亚马逊广告AI助手-RAG方案.md
  - wiki/亚马逊广告AI助手-RAG增强方案v2.md
  - wiki/亚马逊广告AI助手-策略知识图谱设计.md
updated: 2026-07-14
---

# 亚马逊广告 AI 助手 — RAG 开发技术方案

> **本文档定位**：把已锁定的架构落成**可开工的工程蓝图**。
> - **决策依据**全部回指三份设计文档 → raw：[[亚马逊广告AI助手-RAG方案]]（v1 基线）、[[亚马逊广告AI助手-RAG增强方案v2]]（v2 增强）、[[亚马逊广告AI助手-策略知识图谱设计]]（图谱）。本文不重新论证选型。
> - 本文中的 **DDL / 代码 / API / 目录** 属**工程实现〔推断〕**——是落地这些决策的一种具体写法，可在不违背锁定项的前提下调整。架构性结论引用对应文档章节。
> - **范围**：完整模块架构 + **第一阶段（能用）全量可建**；第二/三阶段留好接口，标 `// PhaseN`。阶段划分见 v2 §11。

---

## 1. 技术栈与版本（选型锁定表）

| 层 | 选型 | 版本〔推断，可升级〕 | 锁定级别 | 依据 |
|---|---|---|---|---|
| 语言 | Python | 3.11+ | 选型 | raw 代码均 Python |
| Web 框架 | FastAPI + Uvicorn | 0.11x | 工程选型〔推断〕 | SaaS API |
| 编排 | LangGraph | 0.2x | **锁定** | v1 §9.5 |
| LLM | Claude（路由/生成）/ GPT-4o-mini（标注） | API | 可切换 | v1 §5 |
| 嵌入 | **bge-m3（1024 维）** | — | **强锁定**（改需全量重嵌） | v2 §5；图谱 §12.3 |
| 精排 | bge-reranker-v2-m3 | — | 可切换（含 Cohere Rerank 3） | v2 §5.2 |
| 主库 | PostgreSQL | 16+ | **锁定** | v1 §5 |
| 向量 | pgvector（HNSW） | 0.7+ | **锁定** | v1 §6 |
| 文档检索 | PageIndex | — | 锁定 | v1 §7 |
| 关键词 | BM25（`rank_bm25` / PG `ts_rank`） | — | 选型 | v1 §5 |
| 图谱 | **LightRAG**（PG/AGE 后端） | 最新稳定版 | 锁定 | v2 §7；图谱 §12 |
| 缓存 | Redis | 7+ | 锁定 | v1 §5 |
| 可观测 | Langfuse | — | 锁定 | v2 §9.2 |
| 文档解析 | pymupdf + python-docx | — | 选型 | v1 §5 |
| 评估 | RAGAS | — | 锁定 | v1 §12 |
| DB 驱动/ORM | asyncpg + SQLAlchemy 2.0（async） | — | 工程选型〔推断〕 | — |
| 数据校验 | Pydantic v2 | — | 工程选型〔推断〕 | — |

> **强锁定项只有一个要记死**：embedding = bge-m3/1024 维，选型阶段一次定死，后续不可换（图谱 §12.3，LightRAG 索引锁 embedding）。reranker / LLM 走配置可热切。

---

## 2. 系统架构与模块划分

### 2.1 服务拆分〔推断〕

```
┌────────────┐   ┌─────────────────────────────────────┐   ┌──────────────┐
│  前端/网关  │──▶│  api-service (FastAPI)              │──▶│  PostgreSQL  │
│ (JWT 鉴权) │   │   ├─ agent (LangGraph)             │   │  +pgvector   │
└────────────┘   │   ├─ retrieval / tools / strategies│   │  +AGE(图)    │
                 │   └─ ingest (离线，可拆 worker)     │   └──────────────┘
                 └──────────┬──────────────┬───────────┘   ┌──────────────┐
                            │              │               │    Redis     │
                       ┌────▼────┐   ┌─────▼─────┐         └──────────────┘
                       │ bge-m3  │   │ reranker  │          ┌──────────────┐
                       │ 推理服务 │   │ 推理服务   │          │   Langfuse   │
                       └─────────┘   └───────────┘          └──────────────┘
```

- 起步**单体**（api-service 内含 agent/retrieval/tools），ingest 用同代码的离线脚本/worker。规模上来后再拆 ingest-worker、模型推理服务。
- bge-m3 / reranker 用独立推理服务（HTTP），便于 GPU 复用与配置切换。

### 2.2 目录结构〔推断〕

```
app/
├── api/                 # FastAPI 路由层
│   ├── chat.py          #   POST /api/chat（主入口）
│   ├── strategies.py    #   策略 CRUD
│   └── execution.py     #   策略执行确认 (Phase2)
├── agent/               # LangGraph 编排
│   ├── graph.py         #   图装配
│   ├── state.py         #   AgentState
│   └── nodes/           #   router / constraint / retriever / rerank / graph_expand / generator / reflector
├── retrieval/
│   ├── hybrid.py        #   向量+BM25+RRF
│   ├── rerank.py        #   Cross-Encoder
│   ├── pageindex.py     #   知识库树检索 (Phase2)
│   └── graph.py         #   LightRAG 查询 + 关联扩展 (Phase3)
├── tools/               # @tool 工具函数（全带 ctx）
│   ├── base.py          #   BaseQueryTool（RLS 连接注入）
│   ├── perf.py / strategy.py / execution.py
├── ingest/
│   ├── doc_pipeline.py  #   解析→分块→metadata→embedding→入库
│   ├── strategy_mapper.py  # 策略JSON→PG边表 + custom_kg
│   └── labeler.py       #   LLM 离线批量标注
├── strategies/
│   ├── schema.py        #   Strategy/Condition/Action Pydantic 模型
│   └── evaluator.py     #   条件评估引擎（执行诊断）
├── db/
│   ├── models.py        #   SQLAlchemy 表
│   ├── session.py       #   连接池 + RLS set_config
│   └── ddl/             #   建表/RLS/索引 SQL
├── core/
│   ├── config.py        #   Pydantic Settings（env）
│   ├── context.py       #   QueryContext
│   ├── cache.py         #   Redis + prompt 前缀治理
│   └── observability.py #   Langfuse
└── eval/                # RAGAS + Golden Dataset
tests/   docker/   pyproject.toml
```

---

## 3. 数据层 DDL（第一阶段建表）

> 字段口径严格对齐 v2 §6.4 元数据 Schema、v1 §6.2/§8.1、图谱 §12.2。

### 3.1 知识库

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE knowledge_chunks (
    id          bigserial PRIMARY KEY,
    content     text NOT NULL,
    embedding   vector(1024) NOT NULL,        -- bge-m3，锁定
    source      text,
    doc_type    text,                          -- official_doc/SOP/FAQ（规则推断）
    page_num    int,
    parent_id   bigint REFERENCES knowledge_chunks(id),
    chunk_index int,
    title_path  text,
    ad_type     text,                          -- LLM 离线标注
    involve_bid boolean,                        -- LLM 离线标注
    topic       text,                           -- LLM 离线标注
    is_system   boolean DEFAULT false,          -- 官方文档=true，对所有租户可见
    tenant_id   uuid,                           -- SOP 按租户隔离
    updated_at  timestamptz DEFAULT now()
);
CREATE INDEX ON knowledge_chunks USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON knowledge_chunks (doc_type, ad_type, involve_bid);
```

### 3.2 策略库（结构化 + 向量 + 关系边）

```sql
CREATE TABLE strategies (
    strategy_id     text PRIMARY KEY,
    name            text NOT NULL,
    ad_type         text, level text, action_type text,
    category        text,                       -- 策略分类（出价优化/预算管理/挖词否词/低效清理/防御）
    involve_bid     boolean,                    -- 规则推断: action_type ∈ {bid_up,bid_down,adjust_bid}
    signal_type     text[],                     -- 规则推断（映射 conditions）
    labels          text[],
    conditions      jsonb NOT NULL,             -- [{metric,operator,value,window,continuous}]
    condition_logic text DEFAULT 'AND',
    guards          jsonb,                      -- 数据护栏 {skip_days,min_clicks,lookback_days}（真实工具标配，防误触发，v2 §8.3）
    action          jsonb NOT NULL,             -- {type,target,value,notify}
    priority        int DEFAULT 5,
    status          text DEFAULT 'active',
    owner_scope     text NOT NULL,              -- system/tenant/personal〔多租户字段，2026-07-14 决策单租户下可移除〕
    paired_strategy_id text,                    -- pause↔resume 配对（图谱 §13）
    execution_count int DEFAULT 0,              -- PageRank 边权重
    created_by      uuid, tenant_id uuid,
    created_at timestamptz DEFAULT now(), updated_at timestamptz DEFAULT now()
);

-- 向量表（语义召回，含去规范化过滤列，支持 Metadata Filter）
CREATE TABLE strategy_vectors (
    id          bigserial PRIMARY KEY,
    strategy_id text REFERENCES strategies(strategy_id) ON DELETE CASCADE,
    description text,
    embedding   vector(1024),
    ad_type text, level text, action_type text, category text, involve_bid boolean,
    signal_type text[], owner_scope text, tenant_id uuid
);
CREATE INDEX ON strategy_vectors USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON strategy_vectors (involve_bid, ad_type, action_type);

-- 精确类型化边表（冲突/依赖/引用 + PageRank），图谱 §12.2
CREATE TABLE strategy_relations (
    id          bigserial PRIMARY KEY,
    src_strategy_id text REFERENCES strategies(strategy_id) ON DELETE CASCADE,
    tgt_strategy_id text REFERENCES strategies(strategy_id) ON DELETE CASCADE,
    relation_type text NOT NULL,                -- conflicts_with/depends_on/references
    attrs       jsonb,                          -- {shared_object,opposite_field,reason,...}
    weight      int DEFAULT 0,
    tenant_id   uuid,
    UNIQUE (src_strategy_id, tgt_strategy_id, relation_type)
);
```

### 3.3 权限、执行审计、业务表

```sql
CREATE TABLE user_permissions (
    user_id uuid, tenant_id uuid, role text,    -- admin/operator/viewer
    allowed_accounts uuid[], PRIMARY KEY (user_id, tenant_id));
CREATE TABLE tenant_admins (user_id uuid, tenant_id uuid, PRIMARY KEY (user_id, tenant_id));

CREATE TABLE strategy_executions (             -- v1 §8.4 审计
    execution_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    strategy_id text, user_id uuid, tenant_id uuid,
    action jsonb, targets jsonb, result jsonb, status text,
    created_at timestamptz DEFAULT now());

-- 业务表（示意，实际由数仓同步）
CREATE TABLE ad_campaigns (campaign_id text, account_id uuid, tenant_id uuid, ...);
CREATE TABLE ad_performance (date date, campaign_id text, account_id uuid,
    spend numeric, orders int, acos numeric, impressions bigint, clicks int, ...);
```

### 3.4 RLS（多租户隔离，v1 §10）

```sql
-- 业绩表：运营只看分配的 account；管理员看全租户
ALTER TABLE ad_campaigns ENABLE ROW LEVEL SECURITY;
CREATE POLICY campaign_isolation ON ad_campaigns USING (
  account_id = ANY (SELECT unnest(allowed_accounts) FROM user_permissions
    WHERE user_id = current_setting('app.current_user_id')::uuid
      AND tenant_id = current_setting('app.tenant_id')::uuid));

-- 策略表：内置(所有人) / 租户级 / 个人
ALTER TABLE strategies ENABLE ROW LEVEL SECURITY;
CREATE POLICY strategy_isolation ON strategies USING (
  owner_scope='system'
  OR (tenant_id=current_setting('app.tenant_id')::uuid AND owner_scope='tenant')
  OR (created_by=current_setting('app.current_user_id')::uuid AND owner_scope='personal'));
-- strategy_vectors / strategy_relations / knowledge_chunks 同理加 RLS（v2 §6.4）
```

---

## 4. 入库 Pipeline（离线）

### 4.1 文档入库（knowledge_chunks）

```
解析(pymupdf/python-docx) → 分块(Parent-Child, v1 §7.3)
  → 自动/规则 metadata(source/doc_type/page/title_path)
  → LLM 离线批量标注(ad_type/involve_bid/topic)  ← labeler.py，不进实时链路
  → bge-m3 embedding → 入 knowledge_chunks
PageIndex 树：官方文档/SOP 周级整体重建 (Phase2)
```

### 4.2 策略入库（双写 PG + LightRAG，图谱 §12.2）

```python
# ingest/strategy_mapper.py — 策略 JSON 落地（确定性，增量）
def ingest_strategy(s: StrategyModel, rag, ctx):
    # 1) 规则推断
    s.involve_bid = s.action.type in {"bid_up", "bid_down", "adjust_bid"}
    s.signal_type = map_conditions_to_signals(s.conditions)
    # 2) 写结构化表 + 向量表
    upsert_strategy_row(s)                              # strategies
    upsert_vector(s.strategy_id, strategy_to_text(s),   # strategy_vectors
                  embed_bge_m3(strategy_to_text(s)))
    # 3) 写精确边表（确定性冲突/依赖，仅重算受影响子图）
    recompute_relations(s)                              # strategy_relations（§5 规则）
    # 4) 注入 LightRAG 语义图（关系类型写进 keywords，图谱 §12.2）
    rag.insert_custom_kg(build_custom_kg(s))            # workspace=tenant 或 system
```

---

## 5. 检索与生成链路（核心）

整体顺序（v2 §3 架构）：**约束解析 → 带 Filter 混合检索 → Cross-Encoder 精排 →（策略）图谱扩展 → 融合生成**。

```python
# retrieval/hybrid.py
async def hybrid_search(query: str, constraints: Constraints, ctx: QueryContext,
                        collection: str, top_k: int = 50) -> list[Cand]:
    """向量(bge-m3)+BM25 并行 → RRF(k=60, 7:3)。Metadata Filter 由 constraints 生成 WHERE。"""

# retrieval/rerank.py
async def rerank(query: str, cands: list[Cand], top_n: int = 5) -> list[Cand]:
    """bge-reranker-v2-m3 对 Top-50 重打分取 Top-5（v2 §5.2）。"""

# retrieval/graph.py (Phase3)
async def expand_strategies(strategy_ids: list[str], ctx) -> GraphExpansion:
    """PG strategy_relations 查 conflicts_with/depends_on（精确）；
       LightRAG hybrid 模式查影响链/关联（语义）。返回冲突提示 + 关联策略。"""
```

约束解析（v2 §4 / §6，解决否定语义）：

```python
# agent/nodes/constraint.py
class Constraints(BaseModel):
    involve_bid: bool | None = None
    action_type: str | None = None
    ad_type: str | None = None
    level: str | None = None
# LLM 抽取 → 作为 hybrid_search 的 metadata filter（"不调整竞价"→involve_bid=False）
```

---

## 6. Agent 编排（LangGraph）

```python
# agent/state.py
class AgentState(TypedDict):
    messages: list           # 近 5–10 轮（v1 §9.4）
    ctx: QueryContext
    intent: str
    constraints: Constraints
    candidates: list
    reranked: list
    tool_results: dict
    strategy_template: dict | None
    answer: str
    citations: list

# agent/graph.py — 节点与条件边
graph.add_node("router", route)            # knowledge/data/strategy_qa/strategy_check/hybrid/reject
graph.add_node("constraint", extract_constraints)
graph.add_node("retriever", retrieve)      # 按 intent 选 知识/策略/数据 路
graph.add_node("reranker", rerank_node)
graph.add_node("graph_expand", expand_node)   # Phase3，仅 strategy_*
graph.add_node("tool_caller", call_tools)  # 执行诊断/数据查询
graph.add_node("generator", generate)      # Faithfulness 自检 + 引用溯源
graph.add_node("reflector", reflect)       # top-1 分 < 阈值 → 改写重试（v1 §9.5）

graph.set_entry_point("router")
graph.add_conditional_edges("router", lambda s: "reject" if s["intent"]=="reject" else "constraint")
# reflector 条件回边 retriever；strategy_check → tool_caller → generator
```

**身份注入**（v1 §10）：构图时 `tools = [t.bind(ctx=ctx) for t in TOOLS]`，每次取连接 `SET LOCAL` + `set_config` 让 RLS 生效。

---

## 7. 工具函数层（全带 ctx，RLS 生效）

> **RLS + 连接池的头号坑**：RLS policy 读的是事务/会话变量，连接池复用**物理连接**——身份变量的生命周期只要管错，就会 fail-closed（查询报错）或**静默串租户**（越权）。两条铁律：**① 只用 `SET LOCAL`（事务级），禁用 session 级 `SET`；② `set_config(...,true)` 必须和查询在同一个显式事务里**——否则 autocommit 下这条 local 设置的隐式事务一提交就当场失效。

```python
# tools/base.py — 正确用法：身份注入与查询同事务，连接只经此出口
from contextlib import asynccontextmanager

class BaseQueryTool:
    @asynccontextmanager
    async def scoped_conn(self, ctx: QueryContext):
        async with pool.acquire() as c:          # 归还时 asyncpg 会 reset，session GUC 不残留（但别依赖它兜底）
            async with c.transaction():           # 关键：显式事务，SET LOCAL 才不会当场失效
                await c.execute("SELECT set_config('app.tenant_id', $1, true)", ctx.tenant_id)
                await c.execute("SELECT set_config('app.current_user_id', $1, true)", ctx.user_id)
                yield c                            # 调用方在同一事务内查询；SQL 无需写 WHERE tenant_id，RLS 自动过滤
            # 出 transaction → COMMIT，事务级变量自动清；出 acquire → 干净归还池子

# ❌ 反例（原示例的坑）：
#   1) set_config(...,true) 未包事务 → autocommit 下当场失效 → 查询读到空身份 → policy 报错（坏但安全）
#   2) 见坏就改 session 级 SET 规避 → 连接池复用把上一租户身份带给下一请求 → 静默越权（多租户灾难）
```

> **前置 PgBouncer 时**：transaction 模式下**只有 `SET LOCAL` 安全**（事务结束即清）；statement 模式不保证事务边界，**不可用**。`SET LOCAL role` 若用字符串拼接有注入风险，role 不能参数化 → 走白名单 + `quote_ident`。验收只信**跨租户用例**：设 A 身份查 B 数据必须为空（§11 单测重点）。

工具清单（v1 §9.2；执行类 Phase2）：
- 业绩：`get_campaign_performance` / `get_keyword_performance` / `get_budget_status` / `get_asin_performance` / `get_trend_analysis`
- 策略：`check_strategy_triggers` / `get_targeting_metrics_window` / `get_category_avg_acos` / `get_all_triggered_strategies`
- 执行(Phase2)：`execute_strategy_template(template, confirmation_token)` / `rollback_execution` / `get_execution_history`

执行诊断（v1 §8.4）：`strategies/evaluator.py` 取策略 conditions → 并行调数据工具 → 遍历对象判定 → 产出**策略模板 JSON**（不调 API）。

---

## 8. API 契约

```
POST /api/chat                  # 主入口
  req:  {message, conversation_id}
  resp: {answer, intent, citations[], strategy_template?, conflicts?[]}   # SSE 流式
POST /api/strategies            # CRUD（owner_scope 决定可见性，RLS）
GET  /api/strategies?ad_type=&action_type=
POST /api/strategies/execute    # Phase2：人工确认后执行
  req:  {template, confirmation_token}     # token 防绕过诊断直接执行
  resp: {execution_id, status, result}
POST /api/strategies/{id}/rollback   # Phase3
```

鉴权：JWT → `resolve_context(token)` → `QueryContext{tenant_id,user_id,role,allowed_accounts}`，注入 agent 与所有工具。

---

## 9. 多租户 / 缓存 / 可观测

| 关注点 | 落地 | 依据 |
|---|---|---|
| PG 隔离 | RLS + `set_config`（§3.4） | v1 §10 |
| 图谱隔离 | **workspace-per-tenant**（每租户独立 LightRAG 图）+ 内置策略共享图；落地前复核 Issue #1927 | 图谱 §12.4 |
| 缓存 | Redis 缓存高频答案；**Prompt 前缀固化**（system+工具描述前置，动态内容后置）提升前缀缓存命中 | v2 §9.1 |
| 可观测 | Langfuse Trace；监控**意图分类准确率 / 工具调用成功率 / RAG 召回质量** | v2 §9.2 |

---

## 10. 配置管理（可切换 vs 锁定）

```python
# core/config.py (Pydantic Settings, 读 env)
EMBEDDING_MODEL = "bge-m3"      # ⚠️ 锁定，改需全量重嵌（图谱 §12.3）
EMBEDDING_DIM   = 1024          # ⚠️ 建表即固定
RERANKER_MODEL  = "bge-reranker-v2-m3"   # 可切换（或 cohere）
ROUTER_LLM / GENERATOR_LLM / LABELER_LLM # 可切换
RRF_K=60; VEC_BM25_RATIO=(0.7,0.3); RERANK_TOP_N=5; CANDIDATE_TOP_K=50
RELEVANCE_THRESHOLD=...         # reflector 触发改写
EXEC_RATE_LIMIT="24h"           # 同策略同对象限频（v1 §8.4）
```

---

## 11. 评估与测试

- **RAGAS**（v1 §12）：Faithfulness>0.85 / Answer Relevance>0.80 / Context Recall>0.75 / Context Precision>0.70。
- **Golden Dataset**：100–200 条「问题-标准答案-相关文档」，覆盖 6 类意图，每次迭代重跑。
- **单测重点**：约束解析（否定语义用例）、RLS 隔离（跨租户必须查不到）、冲突检测规则、执行确认 token 校验、限频。
- **集成测**：完整 /api/chat 各意图链路 + 策略执行诊断端到端。

---

## 12. 部署（docker-compose 起步）〔推断〕

```
services: api  postgres(pgvector+AGE)  redis  langfuse
          bge-m3-server  reranker-server  [ingest-worker]
```
PG 需装 `vector` + `age` 扩展。模型推理服务可 GPU。

---

## 13. 开发里程碑与任务拆解（第一阶段，可转 issue）

> 对齐 v2 §11 第一阶段「能用」。

**M1 地基（1 周）**
- [ ] 仓库骨架（§2.2）+ config + docker-compose + PG/Redis 起服务
- [ ] DDL 全建（§3）+ RLS + 连接池 set_config（§7）
- [ ] QueryContext + JWT 鉴权

**M2 检索与策略（1.5 周）**
- [ ] bge-m3 推理服务 + embedding 封装
- [ ] 文档入库 pipeline（解析→Parent-Child→规则 metadata→入库）
- [ ] 策略 schema + 入库 mapper（规则推断 involve_bid/signal_type，写三表）
- [ ] 向量 + Metadata Filter 召回（hybrid 先做向量路，BM25 Phase2）

**M3 Agent 主链路（1.5 周）**
- [ ] LangGraph：router + 约束解析 + retriever + generator（引用溯源）
- [ ] 3–5 个核心查询工具（带 ctx）
- [ ] reject 操作类 + 执行诊断 → **策略模板 JSON（不调 API）**
- [ ] /api/chat 串通 + Langfuse 接入

**M4 验收（0.5 周）**
- [ ] 否定语义/RLS 隔离/执行诊断 用例测试
- [ ] Golden Dataset 雏形（≥30 条）跑通 RAGAS

**第二阶段**：BM25+RRF、Cross-Encoder 精排、PageIndex、执行能力+审计+限频、prompt 前缀治理。
**第三阶段**：LightRAG 图（冲突/影响链）、PageRank、HyDE/Multi-Query、回滚。

---

## 14. 关键风险与开工前必决

| 项 | 风险 | 处理 |
|---|---|---|
| **embedding 锁定** | 选错要全量重嵌 | 开工前定死 bge-m3/1024（图谱 §12.3）；与 v1 §15「embedding 可切换」冲突，**取后者作废** |
| **LightRAG 多租户 #1927** | workspace 单例 bug | 复核所用版本是否修复；否则 workspace-per-tenant（图谱 §12.4），图谱整体在 Phase3 才上，不阻塞 P1 |
| **RLS + 连接池** | `set_config(...,true)` 未包事务当场失效；session 级 `SET` 经池复用**静默串租户** | 统一封装 `scoped_conn`：显式事务 + `SET LOCAL`（§7）；跨租户用例必测 |
| **执行写操作安全** | AI 绕过确认直接调 Ads API | confirmation_token 卡点 + 限频 + 审计表；P1 只生成模板不调 API |
| **PG+AGE 运维** | AGE 扩展成熟度 | P1 不依赖图谱；P3 上线前做 AGE vs Neo4j 压测〔推断〕 |
| **数仓→PG 业绩同步** | 数据新鲜度/量级 | 同步链路另行设计（本文未覆盖，留 gap） |

> [!gap] 业绩数据从数仓同步到 PG 的链路（频率、增量、口径）raw 未覆盖，需单独设计。

---

## 来源索引

- [[亚马逊广告AI助手-RAG方案]]（v1）— 架构、工具清单、RLS、执行诊断、RAGAS、阶段
- [[亚马逊广告AI助手-RAG增强方案v2]]（v2）— 检索全景、Cross-Encoder、否定语义、元数据 Schema、缓存/可观测、阶段调整
- [[亚马逊广告AI助手-策略知识图谱设计]]（图谱）— LightRAG 核实结论、PG/图双轨、embedding 锁定、多租户 workspace
- 三份文档的 raw 来源见各自「来源索引」；本文为工程实现层，不新增 raw 引用。

> **本文是实现蓝图**：DDL/代码/API/目录为工程落地〔推断〕，可在不违背§1 锁定项与三份设计文档决策的前提下调整。
