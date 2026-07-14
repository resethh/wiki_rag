---
title: 亚马逊广告 AI 助手 — RAG 方案
tags: [project, rag, agentic-rag, pageindex, pgvector, multi-tenant]
sources:
  - raw/我想做一个知识库检索和数据库接口查询得rag，怎么做，场景是亚马广告投放系统得ai助手.md
  - raw/我的策略比较详细，比如SP广告类型投放品低于类目平均A，cos连续3天不出单，则暂停推广品这样，包括策略对象，策略标签，策略动作.md
  - raw/我选择PG数据库，还有多租户，实现这个数据库查询权限的隔离.md
  - raw/Pageindex可以在这里用吗，还有Graphrag.md
  - raw/Agentic rag是什么.md
  - raw/搜一下一些比较精细化的亚马逊广告投放策略，然后告诉我可以怎么优化整个rag端到段的效果，准确率、召回率、相关性.md
updated: 2026-07-14
---

# 亚马逊广告 AI 助手 — RAG 方案

> 本文档汇总项目的需求、架构与关键决策。所有断言均可回溯到 `raw/` 资料；未在 raw 中明示的判断会标 **〔推断〕**。

> [!important] 2026-07-14 架构决策（尚未传导到下文正文，先记于此）
> 用户确认两点重大范围收敛，**下文多处内容据此作废/降级**，后续统一改正前以本条为准：
> 1. **取消 SaaS 多租户**：策略库只有**单租户**概念（不再有 tenant 层）。
> 2. **系统不提供数据查询**：AI 助手**不查实时业绩数据**，只**根据标签/指标推荐策略**——即"给定标签/指标 → 召回并推荐匹配策略"，不做数据取数与执行诊断的实时条件判定。
>
> **受影响、需后续改正的内容**（本次按"只记决策"未改正文）：
> - **整套多租户 / RLS / 连接池身份注入作废**：§2 权限模型、§10 全节、§9.2 工具签名的 `ctx`、[[亚马逊广告AI助手-RAG开发技术方案]] §3.4/§7/§9、[[亚马逊广告AI助手-策略知识图谱设计]] §12.4（workspace-per-tenant）、[[亚马逊广告AI助手-简历项目描述]] 里"多租户 RLS 隔离"表述——单租户下这些复杂度基本可整体移除（正好消解此前担心的 RLS + 连接池代价）。
> - **数据查询相关降级/移除**：§3 的"数据型/混合型"意图、§9.2 业绩查询工具函数、§9.3 Text2SQL 对比、§8.4 策略执行诊断中"并行查数据判定条件"一步 → 均不再是核心；策略推荐改为**基于标签/指标的召回排序**，不依赖实时取数。
> - **仍成立**：知识库检索（PageIndex）、策略库语义检索 + Metadata Filter + 精排、意图路由（收敛为知识/策略两类为主）、策略知识图谱与冲突检测、RAGAS 评估。
>
> 待用户确认后，再把上述改正传导进各文档正文（现为 gap）。

---

## 1. 项目定位

**亚马逊广告投放系统的 AI 助手**，使用者是亚马逊广告运营人员。系统不只是回答问题，要结合「实时业绩数据 + 结构化策略库」给出**可执行的诊断与建议**。

- **形态**：SaaS，多租户。
- **模式**：**诊断 + 建议 + 策略模板生成 + 人工确认后执行**
  - AI 分析数据、召回策略、生成具体的操作建议（如"暂停以下 3 个投放品"）
  - 生成**策略模板**（包含目标对象、动作类型、参数）
  - 用户在界面上**确认**后，系统调用亚马逊 Ads API 执行写操作（暂停/调价/否定等）
  - 第一阶段可先做只读诊断，执行能力作为第二/三阶段增量上线
- **领域知识源**：亚马逊官方广告文档（PDF/Word）+ 内部 SOP + FAQ + 自建策略库。

来源：raw#3 工具封装方案；raw#4 策略结构与执行诊断流程；用户在本会话中确认「生成策略模板 + 人工确认后执行」。




---

## 2. 用户与权限模型

- **租户**：SaaS 客户公司。
- **SaaS 内部账号**：每个运营一个账号，已与其负责的**亚马逊店铺账号绑定**。
- **隔离粒度**：每人**只能看自己的店铺**（店铺 = 亚马逊广告账号 = `account_id`）。
- **策略可见性**分三档：
  - **平台内置策略**：所有租户可见
  - **租户级策略**：本租户共享
  - **个人策略**：仅创建者可见

来源：raw#5 + 用户在本会话中确认「SaaS 账号绑亚马逊店铺，每人只看自己店铺」。

---

## 3. 核心需求场景（按意图分类）

| 意图          | 示例问题                                          | 路由目标                      |
| ----------- | --------------------------------------------- | ------------------------- |
| **知识型**     | "SP 和 SD 广告的区别" / "ACOS 优化思路"                 | 知识库（官方文档 + SOP）           |
| **数据型**     | "上周 ACOS 最高的 campaign" / "今天哪些 campaign 预算不足" | PG 工具函数                   |
| **策略咨询**    | "SP 投放品 ACOS 高怎么处理"                           | 策略库（向量 + 元数据）             |
| **策略执行诊断**  | "今天有哪些投放品该暂停"                                 | 策略库 + 数据查询联合 → **生成策略模板** |
| **混合型**     | "我上周 ACOS 65%，怎么优化"                           | 知识库 + 数据查询并行融合            |
| **操作型（拒绝）** | "帮我暂停这个广告组"（绕过诊断）                             | 拒绝，引导走诊断流程                |
| **追问**      | 上轮 campaign A → "它的关键词情况"                     | 上下文补全后再分类                 |

来源：raw#3 路由设计；raw#4 策略执行诊断流程；本次更新明确"策略执行诊断 → 生成策略模板"。

---

## 4. 整体架构

```
                     用户问题
                        │
                ┌───────▼────────┐
                │   意图路由      │  ← LLM + 规则
                └───────┬────────┘
        ┌───────────────┼──────────────────┐
        │               │                  │
   ┌────▼────┐    ┌─────▼─────┐    ┌──────▼──────┐
   │ 知识检索 │    │ 策略检索   │    │ 数据查询    │
   │PageIndex│    │向量+BM25  │    │ 工具函数     │
   │(官方/SOP)│    │+元数据过滤│    │ (@tool, PG) │
   └────┬────┘    └─────┬─────┘    └──────┬──────┘
        └───────────────┼──────────────────┘
                        │
                ┌───────▼────────┐
                │  Reranker      │  ← bge-reranker-v2-m3
                └───────┬────────┘
                        │
                ┌───────▼────────┐
                │  融合 & 生成    │  ← Faithfulness 自检 + 引用溯源
                └───────┬────────┘
                        │
                        ▼
                     答案（含来源）

  控制平面：LangGraph（Agentic RAG，含反思与重试）
  存储：PostgreSQL（业务数据 + pgvector + 策略库）
  缓存：Redis
  权限：PG RLS（按 user_id / tenant_id / account_id 自动过滤）
```

来源：raw#1 Agentic RAG 模式；raw#3 整体架构图；raw#4 策略架构；raw#5 RLS 设计。

---

## 5. 技术栈（最终锁定）

| 组件 | 选型 | 备注 |
|---|---|---|
| 主数据库 | **PostgreSQL** | 单库一栈：业务 + 策略 + 向量 |
| 向量库 | **pgvector** | 不引入独立向量库；RLS 自然生效 |
| 数仓 | **PG** | 不引入 Hive |
| 嵌入模型 | **bge-m3** | 开源，本地部署，中英双语 |
| Reranker | **bge-reranker-v2-m3** | 候选；或 Cohere Rerank 3 API |
| 文档检索 | **PageIndex** | 官方文档 + SOP；周级整体重建 |
| 关键词检索 | BM25 | LangChain `BM25Retriever` |
| 融合 | RRF（k=60，初始向量:BM25 = 7:3） | |
| 编排 | **LangGraph** | Agentic RAG |
| LLM | Claude / GPT-4o-mini | 路由 + 标注 + 生成 |
| 缓存 | Redis | 高频查询缓存 |
| 文档解析 | pymupdf + python-docx | |
| 评估 | RAGAS + Golden Dataset（100–200 条） | |

**显式砍掉的方案**：Hive、独立向量库（Qdrant/Milvus）、Neo4j/GraphRAG、PageRank、Text2SQL、写操作链路。详见 §13 决策记录。

来源：raw#3 / raw#6 推荐栈；用户在本会话中逐条裁决冲突。

---

## 6. 数据层

### 6.1 PG 单库职责

```
PostgreSQL
├── ad_performance / ad_campaigns / ...     业绩数据（日/小时维度）
├── strategies                              策略结构化表（JSON 条件 + 动作）
├── strategy_executions                     策略历史触发记录
├── knowledge_chunks                        知识库 chunk + embedding(vector)
├── strategy_vectors                        策略自然语言描述 + embedding
├── user_permissions / tenant_admins        权限元数据
└── pageindex_trees                         PageIndex 树形索引（每周重建）
```

### 6.2 pgvector 用法

```sql
CREATE EXTENSION vector;

CREATE TABLE knowledge_chunks (
    id          bigserial PRIMARY KEY,
    content     text,
    embedding   vector(1024),       -- bge-m3 输出 1024 维
    source      text,
    doc_type    text,                -- official_doc / SOP / FAQ
    page_num    int,
    parent_id   bigint,              -- Parent-Child Chunk 关系
    involve_bid boolean,             -- 元数据示例
    ad_type     text,                -- SP / SB / SD / SBV
    tenant_id   uuid,
    updated_at  timestamptz
);

-- 向量检索 + 元数据过滤 + RLS 一条 SQL
SELECT content, parent_id
FROM knowledge_chunks
WHERE involve_bid = false
  AND ad_type = 'SP'
ORDER BY embedding <=> $1
LIMIT 20;
-- tenant_id / 店铺隔离由 RLS 自动加
```

**选 pgvector 不选独立向量库的理由**：
- 不多引入一个中间件
- RLS 直接覆盖向量检索，多租户权限免维护
- 事务一致性：文档更新与 embedding 同步不会错位
- 数据规模预期百万级以内（企业知识库）

来源：raw#6 末尾对话。

---

## 7. 知识库层

### 7.1 文档来源与更新

| 来源 | 格式 | 更新频率 | 索引方式 |
|---|---|---|---|
| 亚马逊官方广告文档 | PDF / Word | **每周定时更新** | PageIndex（整体重建） |
| 内部 SOP | doc / pdf | **每周定时更新** | PageIndex |
| FAQ | txt / md | 不定期 | 普通向量（问答对作整体 chunk） |

PageIndex 暂不支持增量更新，但**周级整体重建在可接受范围**——用户已确认。

来源：raw#2 PageIndex 限制；用户本会话确认更新节奏。

### 7.2 PageIndex（用在哪 / 不用在哪）

**用在**：官方文档、内部 SOP — 长文档、结构化、章节关系复杂。
**不用在**：策略库（结构化 JSON，PageIndex 优势发挥不出来）、实时数据（走工具函数）。

**工作原理**：
- 建索引：LLM 自底向上为页/章节/全文生成摘要，形成树。
- 检索：LLM 在树上推理遍历（4–6 次 LLM 调用/查询），返回完整页面（不是 chunk）。
- 报告精度：检索 84% / 回答 89%（法律文档基准）。
- 代价：延迟 ~4.8s，单次查询成本约向量 RAG 的 9 倍。

**对策**：
- 不在每条查询上都走 PageIndex；先走意图路由 + 向量粗召回，需要章节级深度推理时才升级到 PageIndex。〔推断〕
- 缓存高频问题答案（Redis）。

来源：raw#2。

### 7.3 分块策略（Parent-Child）

```
官方文档：按标题层级分块 + 父子结构
  Child (chunk_size=512, overlap=50)：用于检索
  Parent (整节)：返回给 LLM 作为上下文
  metadata：title 层级、page_num

SOP：按步骤分块，保留"第 N 步"上下文
FAQ：问答对作整体 chunk，不再拆
```

来源：raw#3 §2.1；raw#6 §阶段 2。

### 7.4 Metadata 设计与标注时机

三类来源：
1. **自动提取**（不要 LLM）：source / doc_type / page_num / updated_at / chunk_index
2. **规则推断**：如 `involve_bid` 可由策略 `action.type ∈ {bid_up, bid_down, adjust_bid}` 推出
3. **LLM 离线批量标注**：语义复杂字段（如 ad_type / 是否涉及竞价 / 触发信号类型）

**强制**：LLM 标注**离线批量**做，不在实时检索链路上。

来源：raw#6 末尾对话。

---

## 8. 策略库层（核心资产）

### 8.1 策略数据模型

```json
{
  "strategy_id": "SP_001",
  "name": "SP 投放品低效暂停策略",
  "ad_type": "SP",                               // ① 广告类型（提到顶层：一级标签 / 高频过滤维度）
  "object": {                                    // ② 策略对象
    "level": "targeting",
    "targeting_type": "product"
  },
  "category": "低效清理",                         // ③ 策略分类（业务归类：出价优化/预算管理/挖词否词/低效清理/防御…）
  "labels": ["低效", "暂停候选", "ACOS 优化"],
  "conditions": [                                // ④ 策略条件（精确判定）
    { "metric": "acos", "operator": "gt", "value": "category_avg" },   // 修正：high_acos 才暂停，与 §8.4 自洽
    { "metric": "orders", "operator": "eq", "value": 0, "window": "3d", "continuous": true }
  ],
  "condition_logic": "AND",
  "signal_type": ["high_acos", "no_orders"],     // ④' 条件标签（检索召回用，四级标签，映射 conditions）
  "guards": {                                    // ⑤ 过滤条件 / 数据护栏（真实工具标配）
    "skip_days": 3,                              //    归因延迟：跳过最近 3 天数据
    "min_clicks": 20,                            //    点击门槛：样本够才判定
    "lookback_days": 14                          //    回看窗口
  },
  "action": { "type": "pause", "target": "targeting", "value": null, "notify": true }, // ⑥ 策略动作
  "involve_bid": false,                          // 规则推断（由 action.type 派生）
  "priority": 2,
  "status": "active",
  "execution_count": 0,
  "owner_scope": "personal"    // 〔多租户字段：按 2026-07-14 决策，单租户下可移除，见文首决策块〕
}
```

> **策略六维度**（对齐真实广告工具的规则引擎结构）：① `ad_type` 广告类型 → ② `object` 策略对象 → ③ `category`/`labels` 策略分类 → ④ `conditions`+`signal_type` 策略条件（**精确判定 + 条件标签双表达**）→ ⑤ `guards` 过滤条件（数据护栏）→ ⑥ `action` 策略动作。

**两个关键区分（易混）**：
- **条件双表达**：`conditions`（精确 `metric/operator/value`，执行诊断跑判定）↔ `signal_type`（`high_acos`/`no_orders` 等标签，自然语言检索召回）。同一条件两副面孔，用 `strategy_id` 对齐（双轨存储见 §8.2）。
- **`guards` 是护栏不是触发条件**：`skip_days`（归因延迟跳过最近 N 天）/ `min_clicks`（样本门槛）/ `lookback_days`（回看窗口）——决定"数据够不够格触发判定"，与"要不要执行动作"的 `conditions` 分开。避免用不完整/噪声数据误触发。「点击」两种角色要分清：作**触发条件**（`clicks>25`）进 `conditions`，作**样本门槛**（`min_clicks`）进 `guards`。

> 联网参考（2026-07-14）：真实广告自动化工具（Pacvue / Optmyzr / SellerMate / Channable / Helium 10）的策略均为 `IF 多条件 AND → THEN 动作` 结构，且都带 skip_days（归因延迟）/ min_clicks（点击门槛）/ lookback（回看）三类护栏。URL 与来源层级见 [[亚马逊广告AI助手-RAG增强方案v2]] §8.3。

### 8.2 双轨存储

- **结构化（PG `strategies` 表）**：用于执行诊断时取条件、跑判定。
- **向量化（`strategy_vectors` 表）**：把策略转成自然语言描述再做 embedding，用于用户用自然语言提问时召回。

```python
def strategy_to_text(strategy):
    return f"""
    策略名称：{strategy['name']}
    适用对象：{strategy['ad_type']} 广告的 {strategy['object']['level']}
    标签：{', '.join(strategy['labels'])}
    触发条件：{format_conditions(strategy['conditions'])}
    执行动作：{strategy['action']['type']}
    """
```

来源：raw#4 §三。

### 8.3 标签分层（4 级）

```
一级（广告类型）：SP / SB / SD / SBV
二级（层级）：    campaign / adgroup / keyword / targeting
三级（动作方向）：暂停 / 恢复 / 提价 / 降价 / 否定 / 扩量
四级（触发信号）：低 ACOS / 高 ACOS / 无出单 / 高曝光低点击 / 预算不足 / 排名下降 / 搜索词异常
```

用户问"哪些策略会暂停广告"——直接按标签过滤，精准度高于纯向量。

来源：raw#4 §七。

### 8.4 策略执行诊断流程

```
用户："今天有哪些投放品需要暂停？"
  │
  ▼
1. 意图识别 → 策略执行诊断
2. 召回相关策略（向量 + 标签过滤）→ SP_001
3. 提取条件：acos < category_avg AND 连续 3 天 orders = 0
4. 并行查数据：
   - get_category_avg_acos(category)
   - get_targeting_metrics_window(all_sp_targetings, 3d)
5. 条件评估：遍历投放品，判断是否同时满足
6. 生成策略模板（带具体数据 + 引用策略 ID）：
   "以下 3 个投放品满足暂停条件：
    - ASIN B001：ACOS 78%（类目均值 45%），连续 4 天 0 单
    - ASIN B002：ACOS 82%，连续 3 天 0 单
    
    策略模板：
    {
      "action": "pause_targeting",
      "targets": ["targeting_id_001", "targeting_id_002"],
      "reason": "触发策略 SP_001（ACOS 超类目均值 + 连续 3 天 0 单）",
      "strategy_id": "SP_001"
    }
    
    请确认是否执行？"
7. 用户点击「确认」→ 调用 Amazon Ads API 批量暂停
8. 记录执行日志到 strategy_executions 表（审计 + 回溯）
```

**关键设计点**：
- **策略模板结构化**：JSON 格式，包含 action / targets / reason / strategy_id，便于前端渲染确认界面。
- **人工确认卡点**：AI 不直接调 API，必须经用户点击确认。
- **审计与回滚**：每次执行记录到 `strategy_executions` 表（user_id / timestamp / action / targets / result），支持"撤销上次操作"。
- **限频保护**：同一策略对同一对象 24 小时内只能执行一次（防止反复暂停-恢复）。〔推断〕
- **干跑模式**：第一阶段可先做"只生成模板不调 API"，等审计体系成熟再开放执行。

来源：raw#4 §五；用户本会话确认"生成策略模板 + 人工确认后执行"。
```

---

## 9. Agent 层

### 9.1 意图路由

```python
ROUTER_PROMPT = """
判断以下问题的意图类型：
- knowledge：广告知识、策略、规则的解释
- data：投放数据、报表、指标查询
- strategy_qa：策略咨询（不带数据判定）
- strategy_check：策略执行诊断（需要 + 数据判定，可能生成策略模板）
- hybrid：既需要知识又需要数据
- reject：不支持的请求（如直接要求"帮我暂停"而不经过诊断流程）

问题：{question}
返回 JSON：{"intent": "...", "reason": "..."}
"""
```

**reject 场景细化**：
- 用户直接说"帮我暂停 campaign A"（绕过诊断）→ 拒绝，引导走诊断流程："我可以帮你分析 campaign A 是否满足暂停条件，请问你想基于什么策略判断？"
- 用户要求批量操作但未提供判定依据 → 拒绝，要求先明确策略或条件。

来源：raw#3 §一；本次更新增加 reject 细化。

### 9.2 工具函数清单

**业绩查询**：
- `get_campaign_performance(date_range, metric, top_n)`
- `get_keyword_performance(campaign_id, date_range, filter_acos_above)`
- `get_budget_status(date)`
- `get_asin_performance(asin, date_range)`
- `get_trend_analysis(metric, period)`

**策略相关**：
- `check_strategy_triggers(strategy_id, date)`
- `get_targeting_metrics_window(targeting_ids, window_days, metrics)`
- `get_category_avg_acos(category_id, date_range)`
- `get_all_triggered_strategies(date)`

**执行相关**（第二/三阶段上线）：
- `execute_strategy_template(template_json, user_confirmation_token)` — 调用 Amazon Ads API 执行策略模板
- `rollback_execution(execution_id)` — 撤销上次执行（如恢复已暂停的对象）
- `get_execution_history(date_range, strategy_id)` — 查询策略执行历史

**所有工具签名都带 `ctx: QueryContext`**（含 tenant_id / user_id / 绑定的 account_id 列表），用于在拿连接时 set 到 PG，让 RLS 生效。

来源：raw#3 §三；raw#4 §四；raw#5 §三；本次更新增加执行相关工具。

### 9.3 不走 Text2SQL 的理由

| 维度 | Text2SQL | 工具封装 |
|---|---|---|
| 安全性 | 风险高（全表扫、注入） | 可控 |
| 性能 | LLM 写的 SQL 难优化 | 预优化 |
| 准确率 | 字段名易错 | 工具描述清晰 |
| 运维 | 高 | 低 |

来源：raw#3 §3.2。

### 9.4 上下文管理（追问）

- 保留最近 **5–10 轮**
- 关键实体在轮次间传递：`campaign_id` / `ASIN` / 时间窗口 / 上次提到的策略 ID
- 追问时自动补全参数（"它的关键词情况"→ 补 `campaign_id = 上次的 A`）

来源：raw#3 §六。

### 9.5 Agentic RAG 能力（第一阶段就要的）

| 能力 | 落地 |
|---|---|
| **查询规划** | 复杂问题 LLM 拆子问题，并行召回，合并回答 |
| **自适应检索** | 简单问题直接答；判断查知识库 / 策略库 / 数据库 / 多源 |
| **反思与重试** | Reranker top-1 相关性分数 < 阈值 → 改写 query 再检索 |
| **多工具协同** | 向量 + BM25 + 工具函数 + 计算 |

LangGraph 实现：图节点 = {router, retriever, tool_caller, reflector, generator}，边 = 条件路由。

来源：raw#1 全文。

---

## 10. 多租户与权限隔离实现

### 10.1 上下文对象

```python
class QueryContext:
    tenant_id: str
    user_id: str
    role: str                    # admin / operator / viewer
    allowed_accounts: list[str]  # 该用户绑定的店铺/广告账号 ID 列表
```

### 10.2 连接时注入

```python
class BaseQueryTool:
    def get_connection(self, ctx: QueryContext):
        conn = pg_pool.getconn()
        conn.execute(f"SET LOCAL role = {ctx.role}")
        conn.execute("SELECT set_config('app.current_user_id', %s, true)", [ctx.user_id])
        conn.execute("SELECT set_config('app.tenant_id', %s, true)", [ctx.tenant_id])
        return conn
```

### 10.3 RLS 策略（业绩表）

```sql
ALTER TABLE ad_campaigns ENABLE ROW LEVEL SECURITY;

CREATE POLICY campaign_isolation ON ad_campaigns
    USING (
        account_id = ANY(
            SELECT unnest(allowed_accounts)
            FROM user_permissions
            WHERE user_id = current_setting('app.current_user_id')::uuid
              AND tenant_id = current_setting('app.tenant_id')::uuid
        )
    );

CREATE POLICY admin_full_access ON ad_campaigns
    USING (
        current_setting('app.current_user_id') IN (
            SELECT user_id::text FROM tenant_admins
            WHERE tenant_id = current_setting('app.tenant_id')::uuid
        )
    );
```

### 10.4 RLS 策略（策略表）

```sql
ALTER TABLE strategies ENABLE ROW LEVEL SECURITY;

CREATE POLICY strategy_isolation ON strategies
    USING (
        is_system = true                                                     -- 平台内置
        OR (tenant_id = current_setting('app.tenant_id')::uuid                -- 租户级
            AND owner_scope = 'tenant')
        OR (created_by = current_setting('app.current_user_id')::uuid         -- 个人
            AND owner_scope = 'personal')
    );
```

### 10.5 关键点

- 工具函数 SQL **不需要**写任何 `WHERE tenant_id = xxx`，PG 自动加。
- pgvector 表的 `tenant_id` 列同样可加 RLS — 一套机制覆盖结构化 + 向量。
- 文档型知识：官方文档对所有人可见（`is_system=true`）；内部 SOP 按 `tenant_id` 隔离。〔推断〕

来源：raw#5 全文。

---

## 11. RAG 端到端优化（六阶段路线）

| 阶段 | 内容 | 影响 |
|---|---|---|
| 1. Query 预处理 | HyDE（LLM 先生成假答案再嵌入）+ Query Rewriting（口语化 → 专业词）+ Multi-Query（3–5 变体并行） | 召回率 +15~30% |
| 2. 索引与分块 | Parent-Child Chunk + PageIndex 层级索引 | 精准度 |
| 3. 混合检索 | 向量（bge-m3）+ BM25 → RRF (k=60, 7:3) | 召回率 |
| 4. **Reranking** | Cross-Encoder 精排（粗召回 Top 50 → Top 5） | **NDCG@5 +10~20%，单点 ROI 最高** |
| 5. 生成质量 | 上下文压缩（LLMLingua）+ Faithfulness 自检 + **引用溯源**（来源：策略 ID-xxx / 文档第 X 页）+ 不确定时拒答 | 降幻觉 |
| 6. 评估 | RAGAS 四指标 + Golden Dataset | 量化迭代 |

**优化优先级**（高 → 低）：意图分类 > Reranking > Parent-Child Chunk > HyDE/Query 改写 > 评估数据集 > 上下文压缩 + 引用溯源。

来源：raw#6 全文。

---

## 12. 评估体系（RAGAS）

| 指标 | 含义 | 目标值 |
|---|---|---|
| Faithfulness | 答案是否忠实于检索内容 | > 0.85 |
| Answer Relevance | 答案是否回答了问题 | > 0.80 |
| Context Recall | 检索是否覆盖了正确信息 | > 0.75 |
| Context Precision | 检索内容有多少相关 | > 0.70 |

**Golden Dataset**：人工标注 100–200 条「问题 — 标准答案 — 相关文档」三元组，覆盖 6 类意图，每次迭代后重跑。

来源：raw#6 §阶段 6。

---

## 13. 落地阶段

### 第一阶段（2–3 周）：能用
- [ ] 文档入库 + 基础向量 RAG 跑通（bge-m3 + pgvector）
- [ ] 3–5 个核心查询工具封装（带 `ctx`）
- [ ] PG RLS 上线（业绩表 + 策略表）
- [ ] 意图路由 + reject 操作类
- [ ] 策略数据模型 + 标签体系建表
- [ ] **策略模板生成**（JSON 格式，不调 API）

### 第二阶段（2–3 周）：好用
- [ ] 混合检索（向量 + BM25 + RRF）替换纯向量
- [ ] Reranker 接入
- [ ] PageIndex 接入官方文档 + SOP（周级定时重建）
- [ ] 策略执行诊断主流程跑通（生成模板 + 前端确认界面）
- [ ] 混合查询融合（知识 + 数据）
- [ ] 上下文管理（5–10 轮 + 实体传递，LLM prompt 抽取）
- [ ] **执行能力上线**：`execute_strategy_template` 调用 Amazon Ads API
- [ ] **审计表 `strategy_executions`**：记录每次执行（user / timestamp / action / targets / result）
- [ ] **限频保护**：同一策略对同一对象 24 小时内只能执行一次

### 第三阶段（持续）：越来越准
- [ ] HyDE / Multi-Query / Query 改写
- [ ] Golden Dataset + RAGAS 持续评估
- [ ] Faithfulness 自检 + 引用溯源 + 不确定拒答
- [ ] 高频查询 Redis 缓存
- [ ] 用户反馈采集 → 召回优化
- [ ] **回滚能力**：`rollback_execution` 撤销上次操作
- [ ] **执行历史查询**：`get_execution_history` 审计与复盘
- [ ] **（候选）** GraphRAG（策略关系图谱、冲突检测）

来源：raw#3 §七 + 项目本身规划；本次更新将执行能力分配到第二阶段，回滚/历史查询放第三阶段。

---

## 14. 关键决策记录（为什么不用 XX）

| 砍掉的 | 原因 |
|---|---|
| **Hive 数仓** | PG 一栈足以；引入 Hive 会让 RLS 失效、需要双查询路径 |
| **独立向量库**（Qdrant/Milvus） | pgvector 百万级足够；RLS 直接覆盖向量检索；少一个组件 |
| **Neo4j / GraphRAG** | 第一阶段策略库规模小，关系查询用 SQL JOIN + 标签即可；GraphRAG 留到第三阶段评估 |
| **PageRank** | 用户问的是 PageIndex；策略召回排序用 Reranker + 标签分层就够 |
| **Text2SQL** | 安全/性能/准确率全输工具函数封装 |

**执行能力的分阶段上线**：
- 第一阶段：只生成策略模板（JSON），不调 API，验证诊断逻辑准确性。
- 第二阶段：接入 Amazon Ads API 执行能力 + 审计表 + 限频保护，人工确认卡点。
- 第三阶段：回滚能力 + 执行历史查询 + 误操作防护成熟后，可考虑部分场景的"自动执行"（需额外风控）。

来源：用户本会话逐条裁决冲突 + 本次更新明确执行能力分阶段策略。

## 15. 待办与未决

- **〔已确认〕** 官方文档对所有租户可见（`is_system=true`）；内部 SOP 按 `tenant_id` 隔离。
- **〔已确认〕** Reranker / Embedding / LLM 等模型选型支持配置化切换（配置文件或环境变量），不硬编码单一模型。
- **〔已确认〕** 上下文管理中"关键实体"（campaign_id / ASIN / 时间窗口 / 策略 ID）的提取规则：LLM 抽取，通过 prompt 指定 JSON schema 返回。
- **〔推断〕** PageIndex 是否对每个租户的 SOP 单独建树（隔离）还是共享建树后用 RLS 过滤页面 — 影响重建成本。
- Golden Dataset 的 100–200 条具体由谁标注、按什么比例覆盖 6 类意图 — 待定。

---

## 来源索引

- **raw#1** `raw/Agentic rag是什么.md` — Agentic RAG 概念、模式、价值
- **raw#2** `raw/Pageindex可以在这里用吗，还有Graphrag.md` — PageIndex 原理与限制、GraphRAG（已暂缓）、PageRank（已砍）
- **raw#3** `raw/我想做一个知识库检索和数据库接口查询得rag，怎么做，场景是亚马广告投放系统得ai助手.md` — 整体架构、意图路由、工具封装、混合查询、技术栈、落地阶段
- **raw#4** `raw/我的策略比较详细，比如SP广告类型投放品低于类目平均A，cos连续3天不出单，则暂停推广品这样，包括策略对象，策略标签，策略动作.md` — 策略数据模型、双轨存储、标签体系、执行诊断流程
- **raw#5** `raw/我选择PG数据库，还有多租户，实现这个数据库查询权限的隔离.md` — RLS、QueryContext、工具函数身份注入、策略表隔离
- **raw#6** `raw/搜一下一些比较精细化的亚马逊广告投放策略，然后告诉我可以怎么优化整个rag端到段的效果，准确率、召回率、相关性.md` — 精细化广告策略 + RAG 六阶段优化 + RAGAS + pgvector / Metadata 讨论
