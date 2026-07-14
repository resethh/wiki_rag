---
title: 亚马逊广告 AI 助手 — RAG 增强方案 v2（检索精排与图谱增强）
tags: [project, rag, agentic-rag, pageindex, graphrag, lightrag, reranker, pgvector, multi-tenant]
sources:
  - raw/我想做一个知识库检索和数据库接口查询得rag，怎么做，场景是亚马广告投放系统得ai助手.md
  - raw/我的策略比较详细，比如SP广告类型投放品低于类目平均A，cos连续3天不出单，则暂停推广品这样，包括策略对象，策略标签，策略动作.md
  - raw/我选择PG数据库，还有多租户，实现这个数据库查询权限的隔离.md
  - raw/Pageindex可以在这里用吗，还有Graphrag.md
  - raw/Agentic rag是什么.md
  - raw/搜一下一些比较精细化的亚马逊广告投放策略，然后告诉我可以怎么优化整个rag端到段的效果，准确率、召回率、相关性.md
  - raw/Cross encode精排是什么.md
  - raw/用户问题是不调整竞价的策略，但是向量检索会查到调整竞价的策略，怎么解决比较好.md
  - raw/Rag检索策略有哪些.md
  - raw/昨天关于亚马广告投放系统得ai助手rag的讨论，总结下我的需求场景，难点及解决方案、优化方向.md
updated: 2026-06-08
---

# 亚马逊广告 AI 助手 — RAG 增强方案 v2

> **本文档与 [[亚马逊广告AI助手-RAG方案]]（下称 v1）并存。** v1 是已锁定的落地基线（PG 单库、工具函数、人工确认执行）；本 v2 在其之上做两件事：
> 1. **内容补全**——把 v1 未充分吸收的 6 篇 raw 资料并入：Cross-Encoder 精排原理、否定语义召回噪声专题、RAG 检索全景、精细化广告投放策略、缓存命中率治理、可观测性。
> 2. **关键选型重评**——对「图谱技术、检索架构、缓存策略」三处重新评估，给出带对比论证的建议，并明确标出与 v1 决策的差异。
>
> 所有断言可回溯 `raw/`；未在 raw 中明示的判断标 **〔推断〕**。本文档**不重复** v1 已写清的内容（多租户 RLS、Agentic RAG 节点图、RAGAS 指标等），只在需要时引用 v1 章节。

---

## 0. v2 相对 v1 的变更总览（先看这张表）

| 模块 | v1 决策 | v2 处理 | 依据 |
|---|---|---|---|
| 检索方式全景 | 未系统梳理 | **新增**：9 种检索方式横向对比 + 本场景选型 | raw#9 |
| 精排层 | 提到 Reranker，未展开原理 | **新增**：Cross-Encoder 原理 + 为什么解决「不调整竞价」 | raw#7 |
| 否定/语义噪声 | 仅有 `involve_bid` 列 | **新增专题**：4 方案对比 + 推荐组合「约束前置 + filter + 兜底过滤」 | raw#8 |
| 图谱技术 | GraphRAG/Neo4j/PageRank 砍到第三阶段 | **重评并锁定**：采用 **LightRAG**（增量更新友好、省人力）做策略冲突检测/影响链，PageRank 做策略重排 | raw#2, raw#9, raw#10 |
| 元数据 Schema | 仅零散字段 | **新增并锁定**：知识库 + 策略库全字段表，标注自动/规则/LLM 三类来源（§6.4） | raw#4, raw#6, raw#8 |
| 精细化策略 | 仅 1 条示例策略（SP_001） | **新增**：可直接入库的平台内置策略阈值表（出价/否定/预算/分层） | raw#6 |
| 缓存 | 提到 Redis 缓存 | **重评 + 新增**：Prompt 结构治理（前缀缓存命中率） | raw#10 |
| 可观测性 | 未提 | **新增**：Langfuse Trace + 三类核心指标监控 | raw#10 |

---

## 1. 需求场景与核心难点（系统化版）

定位、用户、权限模型与 v1 一致，见 [[亚马逊广告AI助手-RAG方案]] §1–§2。这里补 v1 没系统列出的**核心难点清单**——它直接决定了 v2 的技术选型。

| 难点 | 说明 | v2 对应解法 |
|---|---|---|
| **意图模糊** | 同一问题可能跨知识库/数据库/策略库三源 | 意图路由 + 边界 case 降级 hybrid（§4） |
| **运营不懂 SQL** | 不能暴露 Text2SQL | 工具函数封装（v1 §9.3 已定） |
| **策略既要检索又要执行** | 自然语言召回 + 结构化执行是两种需求 | 双轨存储（v1 §8.2） |
| **否定语义召回噪声** | 「不调整竞价」向量上贴近「调整竞价」 | **§6 专题**：约束前置 + Metadata Filter |
| **策略冲突 / 影响链** | 多条策略可能相互矛盾、暂停一个对象有连锁影响 | **§7 图谱增强**：冲突检测 + 影响链分析 |
| **多租户权限** | 必须 DB 层隔离，应用层不可绕过 | PG RLS（v1 §10 已定） |
| **缓存命中率** | Prompt 结构不稳定 → 模型前缀缓存复用率低 | **§9 Prompt 结构治理** |

来源：raw#10（难点清单）；raw#8（否定语义）；raw#2（冲突/影响链）。

---

## 2. RAG 检索策略全景与本场景选型（新增）

> **结论先行**：没有「最好的检索方式」，只有「按内容类型分配的组合」。本场景四类内容 → 四种检索范式，见 §2.3。

### 2.1 检索方式横向对比

raw#9 给出的 2024–2025 全景，按「本场景是否用得上」重排：

| 方式 | 语义理解 | 精确匹配 | 多跳推理 | 构建成本 | 延迟 | 本场景定位 |
|---|---|---|---|---|---|---|
| **BM25**（稀疏） | ❌ | ✅✅ | ❌ | 极低 | 极快 | 混合检索的一路（广告 ID/专名） |
| **向量**（密集） | ✅✅ | ❌ | ❌ | 中 | 快 | 混合检索的一路（语义召回） |
| **混合 = BM25+向量+RRF** | ✅✅ | ✅ | ❌ | 中 | 中 | ✅ **策略库主力** |
| **PageIndex**（LLM 推理树） | ✅✅✅ | ✅✅ | ✅ | 中 | 慢(~4.8s) | ✅ **官方文档/SOP** |
| **GraphRAG**（微软） | ✅✅ | ✅ | ✅✅ | 极高 | 慢 | ⚠️ 冲突检测候选，构建贵、不支持增量 |
| **LightRAG**（港大） | ✅✅ | ✅ | ✅ | 中 | 中 | ✅ **策略关系图首选**（支持增量更新） |
| **HippoRAG** | ✅✅ | ✅ | ✅✅ | 中 | 中 | 〔推断〕暂不需要，多跳需求可由 LightRAG 覆盖 |
| **RAPTOR**（树摘要） | ✅✅ | ✅ | ✅ | 高 | 中 | 暂不用，PageIndex 已覆盖长文档 |
| **Agentic RAG** | ✅✅✅ | ✅✅ | ✅✅✅ | 中 | 慢 | ✅ **控制平面**（编排上面所有路） |
| **ColPali**（多模态） | ✅✅(视觉) | ✅ | ❌ | 中 | 中 | 〔推断〕广告文档表格多，**列为后续候选** |

来源：raw#9 全文；raw#8 末尾「检索全景」补充。

### 2.2 2024–2025 关键趋势（影响选型的判断）

1. **向量不再是唯一范式**——图检索 + LLM 推理式检索崛起。
2. **LLM-as-Retriever**——PageIndex 把检索变成「阅读理解」，对模糊/否定查询鲁棒。
3. **图知识库成标配**——GraphRAG/LightRAG/HippoRAG/KAG 四强，**LightRAG 因「轻量 + 增量更新」最受欢迎**。
4. **Reranker 成标准配置**——几乎所有生产级 RAG 都加 Cross-Encoder 精排。

来源：raw#9 §四。

### 2.3 本场景最终选型（v2）

```
官方文档 / SOP（结构化长文档）   → PageIndex（沿用 v1）
策略库（结构化、频繁更新）        → 混合检索 + Metadata Filter（§5）
                                  ＋ Cross-Encoder 精排（§5）
策略关联 / 冲突检测 / 影响链      → LightRAG（v2 重评新增，§7）
策略召回重排                      → PageRank（v2 重评新增，§7.4）
数据查询                          → 工具函数（不走 RAG，沿用 v1）
全局编排                          → Agentic RAG / LangGraph（沿用 v1）
表格密集文档（后续）              → ColPali 候选〔推断〕
```

> **与 v1 的差异**：v1 把图谱整体砍到第三阶段；v2 **已锁定用 LightRAG 替代 GraphRAG**（理由见 §7.2），并保留 PageRank 做策略重排。

来源：raw#9 §五（选型建议）；raw#2（图谱用途）。

---

## 3. 整体架构（v2 版）

在 v1 架构图基础上，标注 v2 新增/强化的节点（标 ★）。

```
                       用户问题
                          │
                  ┌───────▼────────┐
                  │   意图路由      │  ← LLM + 规则
                  │  ＋约束解析 ★   │  ← 提取 involve_bid / action_type / ad_type（§6）
                  └───────┬────────┘
          ┌───────────────┼────────────────────┐
          │               │                    │
     ┌────▼────┐    ┌─────▼──────┐      ┌──────▼──────┐
     │ 知识检索 │    │ 策略检索    │      │ 数据查询    │
     │PageIndex│    │向量+BM25    │      │ 工具函数     │
     │(官方/SOP)│    │+Metadata★  │      │ (@tool, PG) │
     └────┬────┘    │+LightRAG图★ │      └──────┬──────┘
          │         └─────┬──────┘             │
          │               │                    │
          │         ┌─────▼──────┐             │
          │         │ PageRank   │ ★ 策略重排   │
          │         └─────┬──────┘             │
          └───────────────┼────────────────────┘
                          │
                  ┌───────▼────────┐
                  │ Cross-Encoder  │ ★ 精排：Top50→Top5
                  │ Reranker       │   bge-reranker-v2-m3
                  └───────┬────────┘
                          │
                  ┌───────▼────────┐
                  │  融合 & 生成    │  ← Faithfulness 自检 + 引用溯源
                  └───────┬────────┘
                          ▼
                       答案（含来源）

  控制平面：LangGraph（Agentic RAG，含反思与重试）
  存储：PostgreSQL（业务 + pgvector + 策略库）；LightRAG 图索引 ★
  缓存：Redis ＋ Prompt 结构治理 ★（§9）
  权限：PG RLS（按 user_id / tenant_id / account_id）
  可观测：Langfuse Trace ★（§9）
```

★ = v2 相对 v1 的新增或强化项。

来源：raw#1（Agentic RAG）；raw#3（架构）；raw#7（Cross-Encoder）；raw#8（约束解析）；raw#2（图谱+PageRank）；raw#10（缓存+可观测）。

---

## 4. 意图路由 + 约束解析（强化）

v1 的意图路由（knowledge/data/strategy_qa/strategy_check/hybrid/reject）沿用，见 [[亚马逊广告AI助手-RAG方案]] §9.1。v2 在路由后**加一步约束解析**，把用户问题里的结构化约束抽出来，喂给检索层做 Metadata Filter——这是解决否定语义噪声的前置环节。

```python
CONSTRAINT_EXTRACT_PROMPT = """
从用户问题中提取检索约束（不限则填 null）：
- involve_bid: 是否涉及竞价调整（true/false/null）
- action_type: 动作类型（pause/resume/bid_up/bid_down/negate/null）
- ad_type:     广告类型（SP/SB/SD/SBV/null）
- level:       层级（campaign/adgroup/keyword/targeting/null）

用户问题：{question}
返回 JSON
"""
# 例："不调整竞价的策略" → {"involve_bid": false, "action_type": null, ...}
# 该约束作为 §5 检索的 metadata filter 条件传入
```

**关键原则**：**否定语义不靠向量理解，转成结构化 filter。** 详见 §6。

来源：raw#8 方案二（意图解析提取约束）。

---

## 5. 策略库检索：混合检索 + Metadata Filter + 精排

策略双轨存储（结构化执行表 + 向量描述表）沿用 v1 §8.2。检索链路 v2 细化为三段：

```
约束解析（§4）→ 带 Filter 的混合检索 → Cross-Encoder 精排 → Top-5 → LLM
                  （先过滤，再语义召回）
```

### 5.1 带 Metadata Filter 的混合检索

pgvector 一条 SQL 同时做「向量相似 + 元数据过滤 + RLS 隔离」（v1 §6.2 已给表结构）：

```sql
SELECT content, strategy_id
FROM strategy_vectors
WHERE involve_bid = false          -- 约束解析得到，先过滤
  AND ad_type = 'SP'
ORDER BY embedding <=> $1          -- 再语义召回
LIMIT 50;                          -- 粗召回 Top-50，交给精排
-- tenant_id / owner_scope 隔离由 RLS 自动加
```

向量与 BM25 两路用 RRF 融合（k=60，向量:BM25 = 7:3，沿用 v1）。

### 5.2 Cross-Encoder 精排（原理补全 — 新增）

> **结论**：Reranker 不是「锦上添花」，是本场景**否定语义问题的第二道保险**，也是 raw 反复强调的「单点 ROI 最高」优化。

**为什么向量分不开「调整竞价」与「不调整竞价」**：

| Encoder | 工作方式 | 对「不调整竞价」 |
|---|---|---|
| **Bi-Encoder**（向量检索） | Query、Doc 各自独立编码，再算 cos | cos(「不调整竞价」,「调整竞价」)≈0.87，**区分不了** |
| **Cross-Encoder**（精排） | `[Query+Doc]` 拼接同时输入，直接输出相关性分 | 「不调整竞价」×「调整竞价文档」→ 0.12 **判为不相关** |

Cross-Encoder 能理解**否定、转折、细微语义差异**，代价是不能做海量检索（要对每个候选跑一次推理），所以**只用在粗召回后的 Top-50 重排**：

```
混合检索召回 Top-50（可能混入竞价策略）
    ↓ Cross-Encoder 对每条打分
  "暂停低效广告策略"   → 0.92 ✅
  "否定无效关键词策略" → 0.88 ✅
  "动态竞价调整策略"   → 0.11 ❌ 被过滤
    ↓ 取 Top-5 送 LLM
```

**选型**（沿用 v1，补特点）：

| 模型 | 特点 |
|---|---|
| **`bge-reranker-v2-m3`** | 中文效果好，**推荐首选**，开源本地部署 |
| `bge-reranker-large` | 精度更高，适合生产 |
| `Cohere Rerank 3` | API 直调，无需自部署 |
| `ms-marco-MiniLM` | 轻量快速，英文场景 |

来源：raw#7 全文（Cross-Encoder 原理与选型）；raw#6 §阶段 4（NDCG@5 +10~20%）。

---

## 6. 否定语义召回噪声专题（新增）

> **场景**：用户问「不调整竞价的策略有哪些」，向量检索却把「调整竞价策略」也召回了——经典**语义召回噪声**。
> **核心原则**：**否定语义不要靠向量理解，要转化为结构化 filter。**

### 6.1 四方案对比

| 方案 | 做法 | 评价 |
|---|---|---|
| **① Metadata Filter** ✅首选 | 入库时程序自动打 `involve_bid` 标签，检索时先过滤再召回 | 几乎零成本、零延迟、天然适配结构化策略库 |
| **② 意图解析提取约束** ✅配合 | 路由层从问题抽出 `involve_bid=false` 传给检索（§4） | 把否定语义**结构化捕获**，不依赖向量理解 |
| **③ 召回后规则过滤** ✅兜底 | Top-50 召回后再按约束过滤 | 兜底用；若 50 条全是竞价策略会过滤为空，需兜底逻辑 |
| **④ 负向示例微调** ❌一般不用 | 对 embedding 做对比学习，拉大「调价/不调价」向量距离 | 成本高，仅当通用模型在垂直词汇上持续差才考虑 |

### 6.2 推荐组合（落地）

```
用户问题
   ↓
意图解析 → 提取结构化约束（involve_bid=false）         ← 方案②
   ↓
pgvector 带 Filter 的向量检索（先过滤，再语义召回）    ← 方案①
   ↓
召回后规则二次过滤（兜底）                              ← 方案③
   ↓
Cross-Encoder 精排（理解否定语义，第二道保险）          ← §5.2
```

**`involve_bid` 标签从哪来**（呼应 v1 §7.4 的 metadata 三类来源）：
- **规则推断**（不用 LLM）：`involve_bid = action.type in {bid_up, bid_down, adjust_bid}`，程序入库时直接判断。
- 这是方案①能否落地的前提——raw#8 末尾明确问到「`action_type` 这类标签现在有没有在入库时维护」。

### 6.3 为什么不用 PageIndex 解决这个问题

PageIndex 的 LLM 树遍历**确实能理解「不」**（不会像向量混淆），但**用在策略库上是大炮打蚊子**：

| 对比项 | PageIndex | Metadata Filter |
|---|---|---|
| 否定语义理解 | ✅ LLM 理解 | ✅ 结构化捕获 |
| 每次查询成本 | ❌ ~$0.018（贵 9 倍） | ✅ 几乎 0 |
| 延迟 | ❌ ~4.8s | ✅ <1s |
| 策略库适配 | ⚠️ 为文档设计，非结构化条目 | ✅ 天然适配 |
| 索引更新 | ❌ 全量重建 | ✅ 单条更新 |

**结论**：策略库**条目多、更新频繁、结构化强**，三点都指向 Metadata Filter；PageIndex 留给官方文档/SOP。

来源：raw#8 全文（四方案 + PageIndex 对比）。

### 6.4 元数据 Schema 定义（v2 锁定 — 否定语义与过滤的地基）

> **结论先行**：metadata 是 §6 整套方案的地基（方案①能否落地的前提）。下面把两张表的字段**全部定下来**，并按 v1 §7.4 / raw#6 §3 的三类来源标注**谁来维护、什么时机**。原则：**能规则推断的绝不用 LLM；语义复杂的 LLM 离线批量标，绝不放实时检索链路。**

**三类来源约定**：
- **自动提取**（程序，入库时）：从文件/JSON 直接读，零判断。
- **规则推断**（程序，入库时）：按确定规则计算，不调 LLM。
- **LLM 离线标注**（批量任务，非实时）：语义复杂字段，切块后跑批，结果落库。

#### A. 知识库 `knowledge_chunks`（官方文档 / SOP / FAQ）

| 字段 | 类型 | 来源 | 说明 / 取值 |
|---|---|---|---|
| `id` | bigserial | 自动提取 | 主键 |
| `content` | text | 自动提取 | chunk 正文 |
| `embedding` | vector(1024) | 自动提取 | bge-m3 输出 |
| `source` | text | 自动提取 | 文件名 / 路径 |
| `doc_type` | text | **规则推断** | `official_doc` / `SOP` / `FAQ`（按目录或文件名规则判定） |
| `page_num` | int | 自动提取 | 页码 |
| `parent_id` | bigint | 自动提取 | Parent-Child 父块指针 |
| `chunk_index` | int | 自动提取 | 块序号 |
| `title_path` | text | 自动提取 | 标题层级路径（如 `竞价管理 > 动态竞价`） |
| `ad_type` | text | **LLM 离线标注** | `SP`/`SB`/`SD`/`SBV`/`null` |
| `involve_bid` | boolean | **LLM 离线标注** | 是否涉及竞价调整（文档语义无法纯规则判定，故用 LLM） |
| `topic` | text | **LLM 离线标注** | 主题标签（如 `竞价策略`/`否定词`/`预算`） |
| `tenant_id` | uuid | 自动提取 | 官方文档 `is_system=true` 对所有租户可见；内部 SOP 按 `tenant_id` 隔离（v1 §10.5） |
| `updated_at` | timestamptz | 自动提取 | 文件 mtime |

#### B. 策略库 `strategies`（结构化）/ `strategy_vectors`（向量）

> 策略的 metadata **大部分能从策略 JSON 直接读或规则推断**，几乎不需要 LLM——这正是策略库比文档库更适合 Metadata Filter 的原因。

| 字段 | 类型 | 来源 | 说明 / 取值 |
|---|---|---|---|
| `strategy_id` | text | 自动提取 | 主键，向量表用它回连结构化表 |
| `ad_type` | text | **结构化字段**（顶层字段） | `SP`/`SB`/`SD`/`SBV` — **一级标签**（2026-07 起从 `object.ad_type` 提到顶层） |
| `level` | text | **结构化字段**（读 `object.level`） | `campaign`/`adgroup`/`keyword`/`targeting` — **二级标签** |
| `action_type` | text | **结构化字段**（读 `action.type`） | `pause`/`resume`/`bid_up`/`bid_down`/`negate`/`expand` — **三级标签（动作方向）** |
| `category` | text | **结构化字段**（读 `category`） | 业务分类：`出价优化`/`预算管理`/`挖词否词`/`低效清理`/`防御` 等（策略分类维度） |
| `involve_bid` | boolean | **规则推断** | `action_type ∈ {bid_up, bid_down, adjust_bid}` → 程序直接算，**这是解决「不调整竞价」否定语义的关键字段** |
| `signal_type` | text[] | **规则推断**（映射 `conditions`）/ LLM 兜底 | **四级标签（触发信号）**：`low_acos`/`high_acos`/`no_orders`/`high_impr_low_ctr`/`budget_short`/`rank_drop`/`search_term_anomaly` |
| `guards` | jsonb | **结构化字段**（读 `guards`） | **数据护栏**：`{skip_days, min_clicks, lookback_days}` — 决定"数据够不够格触发判定"，非触发条件本身（§8.3） |
| `labels` | text[] | 人工 / LLM | 自由文本标签（如 `低效`/`暂停候选`） |
| `priority` | int | 人工 | 冲突时的优先级（配合 §7 冲突检测） |
| `status` | text | 人工 | `active`/`inactive` |
| `owner_scope` | text | 自动提取 | `system`/`tenant`/`personal` — 〔多租户字段，2026-07-14 决策单租户下可移除〕 |
| `created_by` | uuid | 自动提取 | 创建者，个人策略隔离用 |
| `tenant_id` | uuid | 自动提取 | 〔多租户字段，同上，单租户下移除〕 |
| `execution_count` | int | **自动累加**（每次执行 +1） | **PageRank 边权重**（§7.4），也作召回热度信号 |
| `updated_at` | timestamptz | 自动提取 | |

#### C. 四级标签 ↔ 字段映射（呼应 v1 §8.3）

| 标签级别 | 对应字段 | 检索用途 |
|---|---|---|
| 一级（广告类型） | `ad_type` | 「SP 的策略」→ 直接过滤 |
| 二级（层级） | `level` | 「投放品级别策略」→ 过滤 |
| 三级（动作方向） | `action_type` | 「哪些策略会暂停广告」→ 过滤，精度远高于纯向量 |
| 四级（触发信号） | `signal_type` | 「无出单触发的策略」→ 过滤 |

> **落地要点**：A 表的 `ad_type`/`involve_bid`/`topic` 三个 LLM 字段，切块后跑**离线批量标注任务**（v1 §7.4），不在实时检索链路；B 表除 `labels`/`priority`/`status` 是人工录入外，其余全部程序自动生成——**入库即带全 metadata，否定语义 filter 当天即可用**。

来源：raw#6 §3（metadata 三类来源）；raw#8（`involve_bid` 规则推断）；raw#4 §七（四级标签体系）；v1 §6.2 / §7.4 表结构与标注时机。

---

## 7. 图谱增强：LightRAG + PageRank（v2 锁定 — 与 v1 决策的主要分歧）

> **v1 立场**：第一阶段策略库规模小，关系查询用 SQL JOIN + 标签即可；GraphRAG/Neo4j/PageRank 留到第三阶段评估。
> **v2 锁定结论**：图谱能力解决的是 **SQL JOIN 解决不了的两类问题**——策略冲突检测、影响链分析；这正是 raw 反复强调的「本场景亮点」。**已确认采用 LightRAG**（替代 GraphRAG，理由见 §7.2）做策略关系图，PageRank 用于策略召回重排。

### 7.1 图谱能解决而向量/SQL 解决不了的三类问题

raw#2 给出的三个具体场景，都是「关系链」问题：

| 问题 | 普通 RAG / SQL 的困境 | 图谱解法 |
|---|---|---|
| **跨实体关联查询** | 「投放品暂停后怎么判断要不要重开」——检索「重新开启」可能找不到 | 暂停投放品 → 关联节点「恢复策略」→ 条件「ACOS 回落 + 有曝光」→ 沿图直接找到 |
| **策略冲突检测** | 策略 A「ACOS>60%→降价」与 B「排名下降→提价」作用于同一对象、方向相反，SQL 难自动发现 | 图上发现两条边作用于同一对象（竞价）且反向 → 提示设优先级 |
| **影响链分析** | 「暂停这个关键词会有什么影响」 | 关键词 X → 贡献曝光给广告组 A → 影响 ACOS → 关联否定词策略 Y，回答连锁影响 |

策略本身就是关系网络（SP → 投放品 → 条件/动作 → 关联恢复策略；关键词 → 广告组 → ACOS → 否定词策略），不是孤立文档——这是图谱收益大的根本原因。

来源：raw#2 §二（GraphRAG 三问题）。

### 7.2 GraphRAG vs LightRAG vs Neo4j 手动建图 vs 纯 SQL（选型重评）

| 方案 | 多跳/关系 | 增量更新 | 构建成本 | 与 PG 配合 | v2 建议 |
|---|---|---|---|---|---|
| **纯 SQL JOIN + 标签** | 弱（写死的 JOIN） | ✅ | 极低 | 原生 | 第一阶段够用（v1 立场） |
| **微软 GraphRAG** | ✅✅ | ❌ 全量重建、千页文档可能数百美元 | 极高 | 一般 | ❌ 策略频繁更新，重建成本不可接受 |
| **LightRAG** ✅**已选** | ✅ | ✅ **支持增量更新**（对 GraphRAG 的主要差异点） | 中 | 良好 | ✅ **采用**：策略库频繁增删，增量更新是刚需、自动建图省人力 |
| LlamaIndex + Neo4j 手动建图 | ✅✅ | ✅ | 中（手动维护） | 成熟 | 未选：精度/可控更好，但需人工维护图，人力成本高 |

> **为什么选 LightRAG（已锁定）**：策略库的特点是**条目多、更新频繁**。GraphRAG 不支持增量更新、构建成本极高，每加一条策略都要全量重建图，不现实；LightRAG 双层图索引（Low-level 精确 + High-level 主题）+ 增量更新，正好匹配，且**自动建图省人力**。raw#9 把 LightRAG 标为「需实时更新的企业知识库」首选。
>
> **放弃 Neo4j 手动建图的取舍**：Neo4j 手动建图精度更高、更可控，但要人工维护实体与关系，随策略量增长人力成本线性上升。本项目优先「自动 / 增量 / 省人力」，故选 LightRAG。〔推断〕若后续发现 LightRAG 自动抽取的关系质量不达标（如冲突检测漏报多），可对**关键关系边**做人工校正补充，作为混合兜底。

来源：raw#2 §四（GraphRAG 库选型）；raw#9（LightRAG 增量更新特性）；本会话用户确认采用 LightRAG。

### 7.3 图谱建图设计（策略关系网络）

```
策略节点 ←→ 策略节点   （引用 / 冲突 / 依赖：如「暂停策略」←依赖→「恢复策略」）
策略节点 ←→ 标签节点   （SP / 暂停 / ACOS）
策略节点 ←→ 场景节点   （投放品低效 / 预算不足）
边权重 = 该策略历史执行次数（execution_count）
```

冲突检测规则示例：两条策略的边指向**同一对象**（如竞价）且**动作方向相反**（bid_up vs bid_down）→ 标记潜在冲突，要求用户设优先级。

> **完整设计**（实体 9 类 / 关系 4 组 / 冲突检测算法 / 建图与增量 pipeline / LightRAG 待验证项）见独立文档 **[[亚马逊广告AI助手-策略知识图谱设计]]**。

### 7.4 PageRank 策略重排

> **用途**：策略库变大后，一个问题可能召回十几条策略，**哪条优先展示**？PageRank 给重要性分数，参与 RRF 融合排序。

```python
import networkx as nx           # 策略图规模不大，NetworkX 够用
G = nx.DiGraph()                # 加策略节点 + 关系边
scores = nx.pagerank(G, weight='execution_count')  # 历史执行次数做边权重
# 高频被执行 / 被多策略引用 / 覆盖多标签的策略 → 重要性高
```

**三个落地价值**：
- **策略召回排序**：重要性分数参与 RRF。
- **策略推荐**：「你可能还需要这条策略」。
- **冷启动**：新租户无历史数据时，用平台级 PageRank 兜底。

> **与 v1 的差异**：v1 把 PageRank 也砍了（理由「策略召回排序用 Reranker + 标签分层就够」）。v2 认为 PageRank 与 Reranker **不冲突、是互补**——Reranker 解决「query 与策略的语义相关性」，PageRank 解决「策略本身的业务重要性」，两者都可作为信号融合进最终排序。建议第三阶段策略库变大后引入。

来源：raw#2 §一（PageRank 用途）、§四（NetworkX 实现）；raw#10（PageRank + 用户反馈反哺权重）。

---

## 8. 策略库与精细化投放策略（新增可入库阈值）

策略数据模型、双轨存储、4 级标签体系、执行诊断流程沿用 v1 §8。v2 补 raw#6 搜到的**精细化投放策略**——这些是可以直接做成**平台内置策略（`is_system=true`）** 的具体阈值，填充冷启动策略库。

### 8.1 SP 出价自动化规则（可直接结构化入库）

| 触发条件 | 执行动作 | 数据窗口 |
|---|---|---|
| ACOS > 目标 ACOS × 1.3，点击 > 10 | 降低出价 20–30% | 14 天 |
| ACOS < 目标 ACOS × 0.7，曝光足够 | 提高出价 15–20% | 14 天 |
| 点击 > 15，转化率 = 0 | 否定关键词 | 30 天 |
| 曝光 > 1000，CTR < 0.1% | 暂停 / 优化素材 | 7 天 |
| 预算消耗率 < 70% | 提高出价 / 扩匹配类型 | 7 天 |

这些条目可直接套 v1 §8.1 的策略 JSON 模型（object / conditions / action / labels），作为平台内置策略下发给所有租户。

### 8.2 其他精细化策略（知识库 / SOP 内容）

- **活动结构（SKAG）**：每广告组 1 个核心关键词精确匹配；Auto Campaign 挖词 → Search Term Report 周期导入 Manual；「挖词→否定→转化」三步闭环。
- **竞价位置**：首页顶部溢价 50–100%（头部品牌词）；商品页溢价 0–20%；「仅降低」保守、「提高和降低」抢量期。
- **关键词分层**：品牌词（精确，ACOS 目标最低，预算优先）/ 核心品类词（精确+词组，主力出价）/ 长尾词（广泛+自动否定）/ 竞品 ASIN 定向。
- **ASIN 竞品定向**：定向高价少评竞品、互补品、类目+价格/评分筛选。
- **预算节奏**：核心词 60% / 探索词 30% / 防守词 10%；非高峰时段降价 30–50%；月末预算上限保护；新品冷启动前 2 周高出价抢曝光。

> **入库归属**：8.1 的阈值规则 → 结构化策略表（执行诊断用）；8.2 的方法论 → 知识库/SOP（PageIndex 检索，策略咨询用）。两者通过 §5 检索 + §7 图谱关联。

来源：raw#6 §一（精细化策略全文）。

### 8.3 策略六维度结构 + 数据护栏（2026-07-14 联网校准）

> **结论**：联网核实主流广告工具后，策略对象锁定为**六维度**结构，并**新增 `guards` 数据护栏**——这是 raw 和早期 wiki 都缺、而真实工具标配的一层。策略数据模型完整定义见 [[亚马逊广告AI助手-RAG方案]] §8.1。

**六维度**（对齐真实规则引擎）：

| 维度 | 字段 | 结构化用途 | 检索标签 |
|---|---|---|---|
| ① 广告类型 | `ad_type` | 执行范围 | 一级标签 |
| ② 策略对象 | `object.level / targeting_type` | 作用对象 | 二级标签 |
| ③ 策略分类 | `category` / `labels` | 业务归类 | 分类 / 自由标签 |
| ④ 策略条件 | `conditions[]` + `condition_logic` | **执行诊断精确判定** | `signal_type`（四级标签） |
| ⑤ 过滤条件 | `guards.{skip_days, min_clicks, lookback_days}` | **数据充分性护栏** | —（不参与语义召回） |
| ⑥ 策略动作 | `action.type / target / value` | 执行什么 | 三级标签（动作方向） |

**`guards` 三字段（真实工具标配，防误触发）**：

| 字段 | 含义 | 为什么必须有 |
|---|---|---|
| `skip_days` | 跳过最近 N 天（如 3）数据 | 亚马逊转化**归因有延迟**，不跳会拿不完整数据误触发 |
| `min_clicks` | 达到 X 次点击才评估（如 20） | 5–10 次点击是噪声；「够 1 单的平均点击数」才动手 |
| `lookback_days` | 只看近 N 天（如 14） | 老数据不该触发当前动作 |

> **易混点**：「点击」作**触发条件**（`clicks>25`「点击多但没单」）进 `conditions`；作**样本门槛**（`min_clicks`）进 `guards`。前者决定"要不要动作"，后者决定"数据够不够格判定"——两者分开是真实工具的共识。

**真实工具形态（规则型 vs 算法型）**：Pacvue = 可编辑多指标规则（透明可 inspect）；Perpetua = 目标驱动黑盒（设目标 ACOS，AI 自跑）；Sellozo = 可视化 + 目标混合。**本项目属"规则型 + 可解释"派**——结构化策略库 + 冲突可检测 + 有据可查，正是黑盒算法给不了的差异化。业界另一共识：**别只用 ACOS 单指标触发**，要多条件 AND（印证本项目 `condition_logic:AND` 设计）。

来源（联网 2026-07-14）：
- 〔厂商文档/帮助中心〕Perpetua `perpetua.io/blog-amazon-ppc-ai-vs-rules-based-automation/`；Channable 帮助中心 `helpcenter.channable.com/hc/en-us/articles/13067146770706`；Helium 10 KB `kb.helium10.com/hc/en-us/articles/30652023014939`。
- 〔工程/评测博客（旁证）〕SellerMate `sellermate.ai/post/amazon-ppc-automation-guide`；Optmyzr `optmyzr.com/blog/acos-based-bidding-amazon-ads/`；DataFeedWatch `datafeedwatch.com/blog/amazon-ppc-automation`。
- 访问日期 2026-07-14。层级越低措辞越保守：`guards` 三字段（skip_days/min_clicks/lookback）在厂商帮助中心与多篇博客交叉出现，可信度较高；具体阈值（20 clicks / 3 skip days）为示例默认，实际由业务专家标定。

> [!gap] **`action.type` 枚举缺"预算调整"动作**。当前枚举 `pause/resume/bid_up/bid_down/negate/expand` 只覆盖出价/状态/否定，没有独立的预算动作。导致"预算调整策略"这类查询只能靠 `category='预算管理'` / `signal_type='budget_short'` 从**触发信号侧**过滤，**动作侧无法精确命中**，图谱里也连不成 `PERFORMS→Action(budget)` 边。若预算调整是高频场景，建议枚举补 `budget_up / budget_down / budget_reallocate`。执行示例见 [[实际场景]] 场景三·查询2。

---

## 9. 缓存命中率治理 + 可观测性（新增）

### 9.1 Prompt 结构治理（提升前缀缓存命中率）

> **问题**（raw#10 列为难点）：Prompt 结构不稳定 → 模型 prefix cache 复用率低 → 成本与延迟上升。

**对策**：**System Prompt 固化 + 动态内容后置**（参考 DeepSeek 高命中率设计）。
- 把稳定不变的部分（角色设定、工具描述、策略说明）放在 prompt **前缀**，让前缀缓存命中。
- 把随请求变化的部分（用户问题、检索结果、实时数据）**后置**。
- 配合 Redis 缓存高频问题的最终答案（v1 已有）。

〔推断〕Anthropic 的 prompt caching 与此一致：缓存按前缀匹配，固定前缀越长命中率越高。**本主题如需精确的 cache 断点/TTL/计费规则，建议联网查官方文档**（raw 未覆盖）。

来源：raw#10 §四（缓存命中率 / Prompt 结构治理）。

### 9.2 可观测性（Langfuse）

用 **Langfuse** 采集全链路 Trace，监控三类核心指标：

| 监控对象 | 为什么重要 |
|---|---|
| **意图分类准确率** | 路由错 → 后面全错（v1 §11 优化优先级第 1） |
| **工具调用成功率** | 数据查询是核心场景，失败要能定位 |
| **RAG 召回质量** | 与 RAGAS（v1 §12）配合，量化每次迭代 |

来源：raw#10 §四（可观测性）。

---

## 10. 沿用 v1 的模块（不重复，仅索引）

以下模块 v2 完全沿用 v1，细节见 [[亚马逊广告AI助手-RAG方案]] 对应章节：

| 模块 | v1 章节 |
|---|---|
| 多租户权限隔离（QueryContext / RLS / 身份注入） | §10 |
| 工具函数清单（业绩 / 策略 / 执行三类） | §9.2 |
| 不走 Text2SQL 的理由 | §9.3 |
| 上下文管理（5–10 轮 + 实体传递） | §9.4 |
| Agentic RAG 四能力（查询规划/自适应/反思/多工具） | §9.5 |
| 策略执行诊断流程 + 人工确认 + 审计 + 限频 | §8.4 |
| RAGAS 评估四指标 + Golden Dataset | §12 |
| 技术栈锁定表 | §5 |

> Agentic RAG 三种典型模式（Router / Iterative / Multi-Agent）见 raw#1；本场景用 LangGraph 实现 Iterative + Router 混合，节点 = {router, 约束解析★, retriever, tool_caller, reflector, generator}。

来源：raw#1、raw#3、raw#4、raw#5（均已在 v1 展开）。

---

## 11. 落地阶段（v2 调整版）

在 v1 三阶段基础上，插入 v2 新增项（标 ★）。

### 第一阶段（能用）— 与 v1 一致
- [ ] 文档入库 + 基础向量 RAG（bge-m3 + pgvector）
- [ ] 3–5 个核心查询工具（带 `ctx`）
- [ ] PG RLS（业绩表 + 策略表）
- [ ] 意图路由 + reject
- [ ] 策略数据模型 + 标签体系建表
- [ ] **★ 约束解析（involve_bid / action_type 抽取）** —— 解决否定语义，低成本先上
- [ ] **★ 平台内置策略入库**（§8.1 阈值表）
- [ ] 策略模板生成（JSON，不调 API）

### 第二阶段（好用）
- [ ] 混合检索（向量 + BM25 + RRF）
- [ ] **★ Cross-Encoder 精排接入**（bge-reranker-v2-m3，单点 ROI 最高，优先）
- [ ] **★ Metadata Filter 前置 + 召回后兜底过滤**（§6 推荐组合）
- [ ] PageIndex 接入官方文档 + SOP（周级重建）
- [ ] 策略执行诊断主流程 + 前端确认界面
- [ ] 执行能力上线（`execute_strategy_template`）+ 审计表 + 限频
- [ ] **★ Langfuse 可观测性接入**
- [ ] **★ Prompt 结构治理**（前缀固化）

### 第三阶段（越来越准）
- [ ] HyDE / Multi-Query / Query 改写
- [ ] Golden Dataset + RAGAS 持续评估
- [ ] **★ LightRAG 策略关系图**（冲突检测 + 影响链）—— v2 重评提前的核心增量
- [ ] **★ PageRank 策略重排**（执行次数做权重 + 用户反馈反哺）
- [ ] Faithfulness 自检 + 引用溯源 + 不确定拒答
- [ ] 回滚 / 执行历史查询
- [ ] **★（候选）ColPali** 处理表格密集的广告文档〔推断〕

来源：raw#3 §七 + v1 §13；v2 将约束解析/内置策略提前到第一阶段，LightRAG/PageRank 落第三阶段。

---

## 12. 关键决策重评记录（v2 vs v1）

| 议题 | v1 决策 | v2 重评 | 理由 |
|---|---|---|---|
| **图谱技术** | 砍到第三阶段（GraphRAG/Neo4j/PageRank） | **已锁定 LightRAG**（非 GraphRAG、非 Neo4j 手动），提前到第三阶段；PageRank 做策略重排 | GraphRAG 不支持增量更新、构建贵；Neo4j 手动建图人力成本高；策略库频繁更新 + 求省人力 → LightRAG 匹配；冲突检测/影响链是 SQL 解决不了的真需求（raw#2、raw#9、本会话确认） |
| **Reranker vs PageRank** | 二选一（用 Reranker） | **互补并存** | Reranker 管「query-策略语义相关性」，PageRank 管「策略业务重要性」，是两个正交信号 |
| **否定语义** | 仅 `involve_bid` 列 | **升级为专题**：约束解析前置 + filter + 兜底 + 精排四层 | 单靠一个列不够，需端到端组合（raw#8） |
| **PageIndex 用于策略库** | 未明确 | **明确否决** | 大炮打蚊子：贵 9 倍、延迟 4.8s、不支持增量（raw#8 §6.3） |
| **缓存** | Redis 答案缓存 | **+ Prompt 结构治理** | 仅缓存答案不够，前缀缓存命中率靠 prompt 结构（raw#10） |
| **PG 单库 / 工具函数 / 人工确认执行** | 已锁定 | **完全沿用** | v2 不动这些基线决策 |

来源：raw#2、raw#8、raw#9、raw#10；与 [[亚马逊广告AI助手-RAG方案]] §14 对照。

---

## 13. 待办与未决

- **〔已确认〕** 图谱技术采用 **LightRAG**（自动 / 增量 / 省人力），放弃 Neo4j 手动建图。见 §7.2。
- **〔已定义〕** 元数据 Schema 已锁定，见 §6.4——`action_type`/`involve_bid`/`signal_type` 等字段及维护方式（自动 / 规则 / LLM）全部明确。剩余待办：在策略入库流水线里落地这套字段写入逻辑。
- **〔需用户授权联网〕** Prompt caching 的精确断点 / TTL / 计费规则（§9.1）——raw 未覆盖，Anthropic 官方文档可查。
- **〔候选评估〕** ColPali 处理表格密集广告文档的 ROI——需评估存储/GPU 成本（raw#9）。
- **〔沿用 v1 未决〕** PageIndex 是否对每租户 SOP 单独建树；Golden Dataset 标注分工。详见 v1 §15。

---

## 来源索引

- **raw#1** `raw/Agentic rag是什么.md` — Agentic RAG 概念、三模式、价值
- **raw#2** `raw/Pageindex可以在这里用吗，还有Graphrag.md` — PageRank 用途、GraphRAG 三问题（冲突检测/影响链/关联查询）、库选型、PageIndex 原理与限制
- **raw#3** `raw/我想做一个知识库检索和数据库接口查询得rag…md` — 整体架构、意图路由、工具封装、混合查询、技术栈
- **raw#4** `raw/我的策略比较详细…SP…ACOS连续3天不出单则暂停…md` — 策略数据模型、双轨存储、标签体系、执行诊断
- **raw#5** `raw/我选择PG数据库，还有多租户…md` — RLS、QueryContext、身份注入、策略表隔离
- **raw#6** `raw/搜一下一些比较精细化的亚马逊广告投放策略…md` — 精细化投放策略阈值 + RAG 六阶段优化 + RAGAS + pgvector/Metadata
- **raw#7** `raw/Cross encode精排是什么.md` — Bi vs Cross-Encoder 原理、两阶段检索、reranker 选型
- **raw#8** `raw/用户问题是不调整竞价的策略…向量检索会查到调整竞价…md` — 否定语义噪声四方案、PageIndex 对比、检索全景补充
- **raw#9** `raw/Rag检索策略有哪些.md` — 检索策略全景（BM25/向量/混合/GraphRAG/LightRAG/HippoRAG/KAG/RAPTOR/PageIndex/Agentic/ColPali）、2024–2025 趋势、选型
- **raw#10** `raw/昨天关于亚马广告投放系统得ai助手rag的讨论…md` — 需求/难点系统化、缓存命中率治理、Langfuse 可观测性、PageRank 反馈反哺
- **raw#11** `raw/Pagedindex是不是可以解决这个问题.md` — **空文件**（内容实际并入 raw#8）

---

> **交叉参考**：本 v2 与 [[亚马逊广告AI助手-RAG方案]]（v1）并存。v1 = 已锁定落地基线；v2 = 内容补全 + 关键选型重评。落地时以 v1 的阶段清单为骨架，把 v2 标 ★ 的增量项按 §11 插入。
