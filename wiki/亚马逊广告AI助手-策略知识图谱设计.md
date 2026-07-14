---
title: 亚马逊广告 AI 助手 — 策略知识图谱设计（LightRAG）
tags: [project, graphrag, lightrag, knowledge-graph, strategy, schema]
sources:
  - raw/Pageindex可以在这里用吗，还有Graphrag.md
  - raw/我的策略比较详细，比如SP广告类型投放品低于类目平均A，cos连续3天不出单，则暂停推广品这样，包括策略对象，策略标签，策略动作.md
  - raw/Rag检索策略有哪些.md
  - raw/用户问题是不调整竞价的策略，但是向量检索会查到调整竞价的策略，怎么解决比较好.md
  - raw/昨天关于亚马广告投放系统得ai助手rag的讨论，总结下我的需求场景，难点及解决方案、优化方向.md
  - https://github.com/HKUDS/LightRAG （官方仓库，访问 2026-06-08）
  - https://arxiv.org/html/2410.05779v3 （LightRAG 论文 EMNLP2025，访问 2026-06-08）
updated: 2026-06-08
---

# 亚马逊广告 AI 助手 — 策略知识图谱设计（LightRAG）

> 本文档是 [[亚马逊广告AI助手-RAG增强方案v2]] §7「图谱增强」的展开设计。v2 已锁定用 **LightRAG** 做策略关系图（自动 / 增量 / 省人力），本文定义这张图的**实体、属性、关系、查询、建图与更新**。
>
> 实现层面的 LightRAG 细节（自定义实体注入 API、查询语法）raw 资料未覆盖，本文标 **〔推断〕** 处需用户授权后查 LightRAG 官方仓库验证（见 §11）。

---

## 1. 这张图要回答什么（先定边界）

图谱不是为了「看起来更高级」，而是解决**向量检索和 SQL JOIN 都解决不好的三类关系问题**（raw#2 §二）：

| 查询类型 | 示例 | 为什么需要图 |
|---|---|---|
| **跨实体关联** | 「投放品暂停后怎么判断要不要重开」 | 检索「重新开启」可能找不到；图上沿「暂停策略 →依赖→ 恢复策略」直达 |
| **策略冲突检测** | 「策略 A 降价、策略 B 提价，会不会打架」 | 两条策略作用同一对象、方向相反，SQL 难自动发现 |
| **影响链分析** | 「暂停这个关键词会有什么影响」 | 关键词 → 广告组 → 指标 → 关联策略，是多跳关系链 |

**不该用图的**（划清边界，避免过度设计）：
- ❌ 广告业绩数据查询 → 走工具函数（v1 §9.2）。
- ❌ 策略的精确条件判定（执行诊断）→ 走结构化 `strategies` 表（v1 §8.4）。
- ❌ 多租户海量广告对象**实例**（某个具体 campaign 的层级）→ 留在 PG，图里只放**类型层**（见 §3）。

来源：raw#2 §二；raw#10（冲突/影响链难点）。

---

## 2. 设计原则

1. **混合建图**：结构化策略（JSON）走**确定性映射**（程序直接生成节点 + 边，不调 LLM、精度 100%、可增量）；官方文档/SOP 走 **LightRAG 自动实体/关系抽取**。两者写入同一张图。
2. **类型层而非实例层**：图里的「关键词 / 投放品 / 广告组」是**类型节点**（ontology），不是某个租户的具体对象。实例数据在 PG，按需用工具函数取（如「曝光下降 30%」的 30% 来自数据查询，不来自图）。
3. **增量优先**：策略增删改 → 只重算受影响的子图（这是选 LightRAG 而非 GraphRAG 的根本原因，raw#9）。
4. **冲突边可推断**：`CONFLICTS_WITH` 用**确定性规则**生成（§8），不依赖 LLM 猜，保证可解释、可复现。
5. **边带权重**：策略相关边带 `execution_count`，供 §9 PageRank 计算重要性。

来源：raw#9（LightRAG 增量/双层）；raw#2 §四（策略已是 JSON，建图比自动抽取更准）；v2 §7.2。

---

## 3. 图谱分层

```
┌─────────────────────────────────────────────────────────┐
│ Layer 1  策略本体图（确定性映射，核心）                    │
│   Strategy / Action / Metric / Signal / AdType /          │
│   AdObjectType / Label / Scene                            │
│   ← 由 strategies 表的 JSON 程序化生成，增量 upsert         │
├─────────────────────────────────────────────────────────┤
│ Layer 2  文档概念图（LightRAG 自动抽取）                   │
│   Concept 节点 + RELATED_TO 边                            │
│   ← 官方文档 / SOP 经 LightRAG 实体关系抽取                 │
│   ← 通过 DOCUMENTED_IN 边挂到 Layer 1 的 Strategy/Concept  │
├─────────────────────────────────────────────────────────┤
│ （不入图）实例层：具体 campaign/keyword 的层级与业绩         │
│   ← 留在 PG，影响链查询时用工具函数取数（如曝光下降 30%）    │
└─────────────────────────────────────────────────────────┘
```

> **为什么实例不入图**：实例是多租户、海量、高频变动的；放进图会让图爆炸且 RLS 难覆盖。类型层（"关键词 IMPACTS 曝光"是通用知识）足以支撑关系推理，**定量结果由数据工具补**。〔推断〕

来源：raw#2 §三（图 + 向量融合架构）；raw#9（双层图索引）。

---

## 4. 实体（节点）类型定义

共 9 类节点。属性中标 *PK* 为唯一键，其余为属性。

### 4.1 `Strategy`（策略 — 核心节点）

| 属性 | 类型 | 说明 |
|---|---|---|
| `strategy_id` *PK* | str | 关联 PG `strategies` 表 |
| `name` | str | 策略名 |
| `ad_type` | enum | SP/SB/SD/SBV（冗余，便于过滤） |
| `level` | enum | campaign/adgroup/keyword/targeting |
| `action_type` | enum | pause/resume/bid_up/bid_down/negate/expand |
| `involve_bid` | bool | 规则推断（v2 §6.4） |
| `priority` | int | 冲突时优先级 |
| `status` | enum | active/inactive |
| `owner_scope` | enum | system/tenant/personal |
| `category` | enum | 策略分类（出价优化/预算管理/挖词否词/低效清理/防御…），冗余便于过滤 |
| `execution_count` | int | 历史执行次数 → PageRank 边权重来源 |
| `guards` | jsonb | 数据护栏 `{skip_days, min_clicks, lookback_days}` — **作 Strategy 属性存，不建边**（是判定护栏，非关系） |
| `description` | text | 自然语言描述（与 `strategy_vectors` 同源） |

### 4.2 其余 8 类节点

| 节点 | PK / 取值 | 属性 | 角色 |
|---|---|---|---|
| `AdType` | SP/SB/SD/SBV | name | 一级标签维度 |
| `AdObjectType` | campaign/adgroup/keyword/targeting | level, parent_level | 二级标签维度 + 层级（类型层，非实例） |
| `Action` | pause/resume/bid_up/bid_down/negate/expand | direction(up/down/stop/start/exclude/scale), target_field(bid/status/keyword) | 三级标签维度（动作方向） |
| `Metric` | acos/orders/ctr/cvr/spend/impressions/budget_util | unit, good_direction(lower/higher) | 触发条件 + 影响落点 |
| `Signal` | low_acos/high_acos/no_orders/high_impr_low_ctr/budget_short/rank_drop/search_term_anomaly | description | 四级标签维度（触发信号） |
| `Label` | 自由文本（低效/暂停候选…） | name | 自由标签 |
| `Scene` | 投放品低效/预算不足/排名下降… | name | 业务场景 |
| `Concept` | 文档抽取的实体名 | type, source_chunk, confidence | Layer 2 文档概念（LightRAG 自动） |

> 一级~四级标签（`AdType`/`AdObjectType`/`Action`/`Signal`）对齐 v1 §8.3 / v2 §6.4 的四级标签体系——**标签即图节点**，过滤与图推理共用一套维度。

来源：raw#4 §一（策略对象/标签/动作）、§七（四级标签）；raw#2 §二（实体清单）。

---

## 5. 关系（边）类型定义

方向用 `(源)-[:关系]->(目标)`。带属性的边在 `{}` 内列出。

### 5.1 策略内部结构边（Strategy → 各维度，确定性映射）

| 关系 | 含义 | 边属性 |
|---|---|---|
| `(Strategy)-[:APPLIES_TO]->(AdType)` | 适用广告类型 | — |
| `(Strategy)-[:TARGETS]->(AdObjectType)` | 作用层级/对象 | — |
| `(Strategy)-[:CONDITION_ON]->(Metric)` | 触发条件依赖的指标 | `{operator, value, window, continuous}` |
| `(Strategy)-[:TRIGGERED_BY]->(Signal)` | 触发信号 | — |
| `(Strategy)-[:PERFORMS]->(Action)` | 执行动作 | — |
| `(Strategy)-[:TAGGED]->(Label)` | 自由标签 | — |
| `(Strategy)-[:FOR_SCENE]->(Scene)` | 适用场景 | — |

### 5.2 策略间关系边（支撑关联/冲突查询）

| 关系 | 含义 | 边属性 | 生成方式 |
|---|---|---|---|
| `(Strategy)-[:DEPENDS_ON]->(Strategy)` | 依赖（恢复策略依赖暂停策略） | `{type: resume_after_pause}` | 规则推断 + 人工标注 |
| `(Strategy)-[:CONFLICTS_WITH]->(Strategy)` | 潜在冲突 | `{reason, shared_object, opposite_field}` | **确定性规则**（§8） |
| `(Strategy)-[:REFERENCES]->(Strategy)` | 引用/组合 | `{weight=execution_count}` | 人工 / 使用日志 |

### 5.3 本体知识边（类型层因果，支撑影响链）

| 关系 | 含义 | 边属性 |
|---|---|---|
| `(Action)-[:AFFECTS]->(Metric)` | 动作影响哪个指标及方向 | `{direction: up/down}` |
| `(AdObjectType)-[:BELONGS_TO]->(AdObjectType)` | 层级归属（keyword→adgroup→campaign） | — |
| `(AdObjectType)-[:IMPACTS]->(Metric)` | 对象影响的指标（keyword→impressions/acos） | — |

### 5.4 跨层链接边（Layer 1 ↔ Layer 2）

| 关系 | 含义 |
|---|---|
| `(Strategy)-[:DOCUMENTED_IN]->(Concept)` | 策略对应的官方文档/SOP 解释 |
| `(Concept)-[:RELATED_TO]->(Concept)` | 文档概念间关系（LightRAG 自动抽取，带 `confidence`） |

来源：raw#2 §二（依赖/冲突/影响关系）、§三（图结构）；raw#4（条件/动作结构）。

---

## 6. 完整 Schema 图

```
                    (Scene)              (Label)
                       ▲                    ▲
                  FOR_SCENE              TAGGED
                       │                    │
   (AdType)◄─APPLIES_TO─┤                   │
                       │                    │
 (AdObjectType)◄─TARGETS─(Strategy)─PERFORMS─►(Action)─AFFECTS─►(Metric)
       │ BELONGS_TO       │   │   │              (direction)        ▲
       │ IMPACTS          │   │   └─CONDITION_ON──────────────────┘
       ▼                  │   │      {op,value,window}
   (Metric)               │   └─TRIGGERED_BY─►(Signal)
                          │
        ┌─────DEPENDS_ON──┤
        │  CONFLICTS_WITH │   （策略↔策略，§8）
        │   REFERENCES    │
        ▼                 │
   (Strategy)             └─DOCUMENTED_IN─►(Concept)─RELATED_TO─►(Concept)
                                            └ Layer 2：LightRAG 自动抽取
```

---

## 7. 实例：SP_001 映射成图

把 v1 §8.1 的策略 JSON（SP 投放品低效暂停策略）确定性映射：

```
(SP_001:Strategy {name:"SP投放品低效暂停策略", ad_type:SP, level:targeting,
                  action_type:pause, involve_bid:false, priority:2})
  -[:APPLIES_TO]->        (SP:AdType)
  -[:TARGETS]->           (targeting:AdObjectType)
  -[:CONDITION_ON {operator:"lt", value:"category_avg"}]-> (acos:Metric)
  -[:CONDITION_ON {operator:"eq", value:0, window:"3d", continuous:true}]-> (orders:Metric)
  -[:TRIGGERED_BY]->      (no_orders:Signal)
  -[:PERFORMS]->          (pause:Action {direction:stop, target_field:status})
  -[:TAGGED]->            (低效:Label), (暂停候选:Label), (ACOS优化:Label)
  -[:FOR_SCENE]->         (投放品低效:Scene)

# 本体边（建一次，全策略共用）
(pause:Action)-[:AFFECTS {direction:down}]->(impressions:Metric)
(targeting:AdObjectType)-[:IMPACTS]->(acos:Metric)

# 依赖边（恢复策略 SP_R001 依赖 SP_001）
(SP_R001:Strategy {action_type:resume})-[:DEPENDS_ON {type:resume_after_pause}]->(SP_001)
```

来源：v1 §8.1（SP_001 JSON）；本文 §4–§5 schema。

---

## 8. 冲突检测（确定性规则 + 图）

> **结论**：冲突边不靠 LLM 猜，用**确定性规则**生成，可解释、可复现。LightRAG 的语义能力用于**发现候选**，规则用于**确认**。

**判定规则**：策略 S1、S2 满足以下**全部**条件 → 建 `CONFLICTS_WITH` 边：

1. **作用对象重叠**：`S1.TARGETS ∩ S2.TARGETS ≠ ∅`（同 `AdObjectType`，且 `ad_type` 一致）。
2. **动作方向相反**：两者的 `Action` 经 `AFFECTS` 落到**同一 `Metric`/字段**但 `direction` 相反（如 `bid_up` vs `bid_down` 都作用于 bid）。
3. **触发条件可共存**：`CONDITION_ON` 的指标区间有交集 / `Signal` 可同时发生（如「ACOS>60%」与「排名下降」可同时为真）。

满足则：
```
(S1)-[:CONFLICTS_WITH {reason:"同对象bid反向", shared_object:targeting, opposite_field:bid}]->(S2)
```
→ 检索/诊断时若同时命中 S1、S2，**提示用户按 `priority` 设优先级**。

**经典例**（raw#2）：
```
策略A：ACOS>60% → bid_down          策略B：排名下降 → bid_up
  共享对象 targeting ✅   都作用 bid、方向相反 ✅   可同时触发 ✅
  → CONFLICTS_WITH
```

来源：raw#2 §二（冲突检测）。

---

## 9. PageRank 策略重排

在 **Strategy 子图**上跑 PageRank，得到每条策略的「业务重要性」分，融合进检索排序（v2 §7.4）。

```python
import networkx as nx              # 策略图规模不大，NetworkX 够用
G = nx.DiGraph()
# 节点 = Strategy；边 = REFERENCES / DEPENDS_ON / CONFLICTS_WITH
# 边权重 = execution_count（历史执行次数）
scores = nx.pagerank(G, weight="execution_count")
```

- 被多策略引用 / 覆盖多标签 / 历史高频执行 → 重要性高。
- **用途**：召回排序（分数进 RRF）、策略推荐、冷启动（新租户用平台级 PageRank 兜底）。
- 与 Reranker **互补**：Reranker 管「query↔策略语义相关性」，PageRank 管「策略业务重要性」（v2 §12）。

来源：raw#2 §一、§四；raw#10（执行次数 + 用户反馈反哺权重）。

---

## 10. 建图与增量更新 Pipeline

```
【策略侧 — 确定性，增量】（API 已核实，见 §12.1）
strategies 表 INSERT/UPDATE
   │ 触发器 / 事件
   ▼
策略 JSON → Mapper（程序）
   ├─ PG 侧：写 strategy_relations 边表（精确属性 + CONFLICTS_WITH/DEPENDS_ON 规则，§8/§12.2）
   └─ LightRAG 侧：组 custom_kg dict
        entities=[{entity_name, entity_type, description, source_id}, ...]
        relationships=[{src_id, tgt_id, description,
                        keywords:"<关系类型,如 conflicts_with/depends_on>", weight, source_id}, ...]
   ▼
rag.ainsert_custom_kg(custom_kg)      ← 绕过 LLM 抽取，直接注入
删除/改：rag.delete_by_entity(name) 后重注入
   ▼
LightRAG：Delta Index 只为新增边/实体建局部索引，后台合并，不重建 ★增量

【文档侧 — LightRAG 自动】
官方文档 / SOP（周级）
   ▼
rag.ainsert(text, ids=[doc_id])       ← 自定义 ID 去重/更新
   ▼
LightRAG 自动抽取 → Concept 实体 + 关系（图级去重合并）
   ▼
挂载：Strategy -[DOCUMENTED_IN]-> Concept（注入为一条 relationship，按 ad_type/topic 匹配）〔推断〕
```

**增量是关键**：策略增删改经 `ainsert_custom_kg` + Delta Index 只动局部子图；文档经 `ainsert(ids=...)` 按 ID 去重——均不全量重建（§12.1 已核实）。

来源：§12.1（API 核实）；raw#9（增量更新）；raw#2 §四（程序建图更准）。

---

## 11. 与检索链路、PG 的集成

图谱在 v2 §3 架构中的位置：**策略检索分支的关系扩展 + 重排信号源**。

```
约束解析（v2 §4）
   ▼
策略混合检索（向量+BM25+Metadata Filter）→ 候选 Top-50
   ▼
图谱扩展：对候选策略沿 DEPENDS_ON/CONFLICTS_WITH 扩展关联策略、标注冲突
   ▼
PageRank 分数 + Reranker 分数 融合
   ▼
Top-5 → 生成（带冲突提示/关联建议）

# 影响链/关联类问题：直接走图谱查询，定量数据用工具函数补
```

- **图谱（LightRAG）**：存语义关系，答关联/影响链的多跳检索（`hybrid`/`mix` 模式，§12.1）。
- **PG `strategy_relations`（新增边表）**：存精确类型化边，做 `CONFLICTS_WITH`/`DEPENDS_ON` 确定性判定 + PageRank（§12.2）。
- **PG `strategies`**：存精确条件，做执行诊断判定。
- **PG `strategy_vectors`**：存向量，做语义召回。
- 四者用 `strategy_id` 对齐。**隔离**：PG 侧沿用 v1 §10 RLS；LightRAG 侧用 **workspace-per-tenant**（每租户独立图）规避 workspace 单例 bug，平台内置策略走共享图（§12.4）。

来源：v2 §3、§5、§7；v1 §10（RLS）；§12.2、§12.4。

---

## 12. LightRAG 落地验证（2026-06-08 联网核实）

§11 原列的 4 个待验证点已查官方仓库/论文核实，结论如下。**4 点全部可落地，但有 2 个重要约束**（KG 模型偏平、embedding 锁定）和 1 个风险（workspace 多租户 bug）。

### 12.1 四点核实结论

| 待验证点 | 结论 | 关键事实 |
|---|---|---|
| **① 自定义注入 API** | ✅ **支持** | `insert_custom_kg(custom_kg)` / 异步 `ainsert_custom_kg`，绕过 LLM 抽取直接注入。`custom_kg` = `{entities, relationships, chunks?}`；另有 `delete_by_entity(name)` 支持单实体删除 |
| **② 查询模式** | ✅ **支持，比预期强** | `QueryParam(mode=...)`：`naive`/`local`/`global`/`hybrid`/`mix`/`bypass`。local=低层实体、global=高层关系/概念、hybrid=两者合并、mix=再加 naive（最全，新版默认）。带 `conversation_history`（多轮）、`top_k`（默认 60） |
| **③ 存储后端 + 多租户** | ⚠️ **支持但有 bug** | PostgreSQL 可做**全栈后端**（向量+图+KV+docstatus，图用 Apache AGE）；Neo4j 也支持。有 `workspace` 命名空间隔离，但 **Issue #1927：PG workspace 单例 bug**——多实例 workspace 会塌缩到首个；**#2133：连接池持久化导致按请求切租户难** |
| **④ 增量粒度** | ✅ **强** | 专为增量设计，新文档与原图 union，不重建；**Delta Index** 只为新增边/实体建局部索引、后台合并（对比 GraphRAG 的核心优势）。支持自定义 doc `ids=[...]` 去重/更新；图级实体/关系去重 |

### 12.2 约束一：LightRAG 的 KG 模型偏「平」——精确逻辑留 PG（架构修正）

> **重要**：LightRAG 的关系只有 `{src_id, tgt_id, description, keywords, weight, source_id}`，实体只有 `{entity_name, entity_type, description, source_id}`——**没有任意类型化边属性**。本文 §5 那种带 `{operator, value, window}` 的类型化边**无法原生存进 LightRAG**。

**修正后的职责划分**（比 §3 更精确）：

| 能力 | 放哪 | 为什么 |
|---|---|---|
| 精确条件判定、`CONFLICTS_WITH` 规则推断、`DEPENDS_ON` 配对 | **PG**（`strategies` + 一张 `strategy_relations` 边表） | 确定性逻辑（§8），需精确属性，本就不该靠图语义 |
| 多跳语义检索、影响链推理、关联策略召回 | **LightRAG** | 用 `insert_custom_kg` 注入 Strategy/Concept 实体 + 关系，**关系类型写进 `keywords`**（如 `keywords:"conflicts_with,bid,opposite"`），属性摘要写进 `description` |
| 文档概念图（Layer 2） | **LightRAG**（自动抽取） | 官方文档/SOP 的 RELATED_TO |

→ §5 的类型化 schema 作为**逻辑模型**仍成立，但落地时**一分为二**：精确边进 PG，语义边进 LightRAG（类型降级为 keywords）。§9 的 PageRank 在 PG 边表上用 NetworkX 跑即可，不依赖 LightRAG。

### 12.3 约束二：embedding 模型一旦建索引就锁定

LightRAG **embedding 模型在建索引时固定**，改模型需对所有 chunk/实体/关系**全量重嵌**（官方无 re-embed 工具）；PG 后端建表时还要固定向量维度。

> ⚠️ 这与 [[亚马逊广告AI助手-RAG方案]] §15「embedding 配置化切换」的设想**冲突**：reranker/LLM 可热切，**embedding 不能**。建议把 bge-m3（1024 维）作为长期锁定项，选型阶段一次定死。

### 12.4 风险：多租户隔离方案

workspace 的 PG 单例 bug（#1927）使「单图 + 运行时按请求切租户」不可靠。**建议方案**〔推断〕：
- **平台内置策略（`is_system`）**：单一共享 workspace/图，所有租户读。
- **租户级/个人策略**：用 **workspace-per-tenant**（每租户独立图实例/命名空间），规避单例 bug，也天然隔离——而非依赖 LightRAG 内部做 RLS。
- 落地前**复核 #1927 是否已在新版本修复**（#2527 为 2025-12 的架构澄清贴）。

来源（层级：官方仓库/论文）：
- 官方仓库 `github.com/HKUDS/LightRAG`（含 Issue #1927 / #2133 / #2527），访问 2026-06-08。
- 论文 `arxiv.org/html/2410.05779v3`（LightRAG, EMNLP2025），访问 2026-06-08。
- 旁证（层级：搜索/DeepWiki/PyPI）：`deepwiki.com/HKUDS/LightRAG`、`pypi.org/project/lightrag-hku`，访问 2026-06-08。

---

## 13. 待办与未决

- **〔已核实〕** LightRAG 四点（注入 API / 查询模式 / 后端隔离 / 增量）均可落地，见 §12。
- **〔已定方向〕** 多租户隔离：**workspace-per-tenant**（每租户独立图）+ 平台策略共享图（§12.4）。
- **〔需复核〕** Issue #1927（PG workspace 单例 bug）在落地所用 LightRAG 版本是否已修复——决定是否真要 per-tenant 实例。
- **〔需拍板〕** embedding 模型**一次锁定**（建议 bge-m3 / 1024 维），改模型需全量重嵌——与 v1 §15「embedding 配置化切换」冲突，须取舍（§12.3）。
- **〔需确认〕** `DEPENDS_ON`（pause↔resume 配对）规则：命名约定还是显式字段？建议策略 JSON 增 `paired_strategy_id`。〔推断〕
- **〔需确认〕** Layer 2 文档概念挂载 Layer 1 的匹配规则（按 ad_type/topic 还是人工链接）。
- **〔实现项〕** 新增 PG `strategy_relations` 边表（承载精确类型化边 + PageRank），见 §12.2。

---

## 来源索引

- **raw#2** `raw/Pageindex可以在这里用吗，还有Graphrag.md` — GraphRAG 三类问题（关联/冲突/影响链）、策略关系网络、PageRank、库选型
- **raw#4** `raw/我的策略比较详细…SP…ACOS连续3天不出单则暂停…md` — 策略数据模型、对象/标签/动作、四级标签体系
- **raw#9** `raw/Rag检索策略有哪些.md` — LightRAG 双层图索引、增量更新特性、与 GraphRAG 对比
- **raw#8** `raw/用户问题是不调整竞价的策略…md` — involve_bid 规则推断（节点属性来源）
- **raw#10** `raw/昨天关于亚马广告投放系统得ai助手rag的讨论…md` — 冲突检测/影响链难点、PageRank 执行次数权重 + 反馈反哺

**联网来源（2026-06-08 核实，详见 §12）**：
- 〔官方仓库〕`github.com/HKUDS/LightRAG`（README + Issue #1927/#2133/#2527）
- 〔论文〕`arxiv.org/html/2410.05779v3` — LightRAG, EMNLP2025
- 〔旁证〕`deepwiki.com/HKUDS/LightRAG`、`pypi.org/project/lightrag-hku`

---

> **交叉参考**：本设计服务于 [[亚马逊广告AI助手-RAG增强方案v2]] §7；元数据字段定义见 v2 §6.4；策略数据模型与执行诊断见 [[亚马逊广告AI助手-RAG方案]] §8。
