# Knowhere 源码技术报告：文档记忆层（Memory Layer）架构深度解析

> **作者视角**：Agent 开发工程师  
> **源码版本**：2026-07（基于 `D:\AIcode\knowhere` 本地源码）  
> **项目地址**：[github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere)  
> **许可证**：Apache 2.0  

---

## 1. 项目定位：一句话总结

**Knowhere 是非结构化文档与 AI Agent 之间的记忆层（Memory Layer）。**

它不是一个解析器（Parser），也不是一个向量数据库。它的核心价值在于：**把脏文档变成 Agent 可消费的结构化记忆**——包括层级导航树、跨文档知识图谱、多模态 chunk、以及 Agentic RAG 检索引擎。

对 Agent 开发工程师来说，Knowhere 解决的问题是：

> 你的 Agent 不需要再读一坨扁平的 Markdown 文本了。它可以在文档的章节树里导航、在知识图谱里跳转、按需展开感兴趣的区域——就像一个人类读者翻阅一本书。

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        Knowhere Platform                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌──────────────┐    ┌───────────────────┐  │
│  │  apps/api    │    │ apps/worker   │    │ packages/shared   │  │
│  │  (FastAPI)   │───▶│  (Celery)    │    │  (检索引擎+模型)   │  │
│  │  :5005       │    │  解析+构建     │    │                   │  │
│  └─────────────┘    └──────────────┘    └───────────────────┘  │
│         │                  │                      │             │
│         ▼                  ▼                      ▼             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              PostgreSQL + Redis + S3                      │  │
│  │  documents / sections / chunks / graph_nodes / edges      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  对外接口：REST API + Python SDK + Node SDK + Dashboard   │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**三个核心模块：**

| 模块 | 路径 | 职责 |
|:---|:---|:---|
| **API** | `apps/api/` | FastAPI REST API，处理认证、文档上传、Job 管理、检索请求、计费 |
| **Worker** | `apps/worker/` | Celery 异步 Worker，负责文档解析、Page Memory 构建、结果打包 |
| **Shared** | `packages/shared-python/shared/` | 共享库，包含检索引擎、Publication、数据模型、AI 服务 |

---

## 3. 核心概念模型

理解 Knowhere 需要先掌握以下领域概念（来自 `CONTEXT.md`）：

```
User
 └── Namespace（隔离作用域，默认 "default"）
      └── Job（一次文档摄入任务）
           └── JobResult（终端产物，指向一个 Document revision）
                └── Document（可检索的知识对象）
                     ├── DocumentSection（层级导航节点，来自 heading）
                     ├── DocumentChunk（挂载在 Section 下的 text/image/table）
                     └── GraphNode / GraphEdge（跨文档知识图谱）
```

**关键设计决策**：Job ≠ Document。Job 跟踪摄入和处理状态，Document 跟踪检索可见的知识状态。一个 Document 可以有多个 revision（通过 `current_job_result_id` 切换）。

---

## 4. 记忆构建流水线（Memory Build Pipeline）

### 4.1 两条解析轨道

Knowhere 的文档解析有两条并行轨道：

| 轨道 | 入口 | 适用场景 | 输出粒度 |
|:---|:---|:---|:---|
| **传统轨道**（MinerU-based） | `parse_service.checkerboard_parse_output()` | PDF → MinerU → Markdown → heading 识别 | 按 heading 切分的 chunk |
| **Page Memory 轨道** | `memory_service.run()` | 所有格式（先 normalize 到 PDF）→ VLM 逐页处理 | 按 section node 切分的 chunk |

Page Memory 是 Knowhere 的**核心创新**——它不依赖外部解析器的 Markdown 输出，而是直接通过 VLM（Vision Language Model）逐页理解文档结构。

### 4.2 Page Memory 流水线：C1→C7 七阶段

这是 Knowhere 记忆层的**核心算法流程**，代码位于 `apps/worker/app/services/page_memory/memory_service.py`：

```
输入: PDF 文件
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  C4  Skeleton Extraction（骨架提取）                          │
│  ─────────────────────────────────────                       │
│  • 从 DOC_PROFILE 的 anatomy（页面解剖）出发                   │
│  • 利用 TOC 锚定 + VLM 确认，定位每个 section 的页码范围        │
│  • 输出：SectionSkeleton[] — 粗粒度的章节骨架                   │
│    (section_path, level, start_page, end_page, title)        │
│  • 核心模块：skeleton_extractor.py                            │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  Coarse Scope 构建                                            │
│  ─────────────────                                           │
│  • 将 skeletons 按页码范围分组为 CoarseScope                    │
│  • 每个 scope 独立处理（支持 GeventPool 并发）                   │
│  • 目的：控制 VLM 调用范围，避免全量处理                          │
└──────────────────────────────────────────────────────────────┘
  │ 对每个 scope:
  ▼
┌──────────────────────────────────────────────────────────────┐
│  C3b Title Detection（标题检测）                              │
│  ─────────────────────────────────                           │
│  • 对"胖叶子节点"（覆盖页数 ≥ fine_min_pages 的 section）       │
│  • VLM 逐页渲染 + 标题识别（tag_page_titles）                   │
│  • 输出：observed_titles — 页面上实际观察到的标题                  │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  C4b Fine Hierarchy（精细层级构建）                             │
│  ──────────────────────────────────                          │
│  • 用 observed_titles 细化粗骨架                               │
│  • refine_fat_leaf_skeletons() — LLM 推断标题层级              │
│  • 输出：refined SectionSkeleton[]（更深的层级树）               │
│  • 核心模块：fine_hierarchy.py                                │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  C1  Page Rendering（页面渲染）                                │
│  ────────────────────────────                                │
│  • render_document_pages() — PDF 页面渲染为图像                 │
│  • 利用 page_features 做智能渲染（跳过空白页等）                  │
│  • 输出：PageRenderResult[]（image_path + raw_text）           │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  C2  Page Plan（页面处理计划）                                  │
│  ────────────────────────────                                │
│  • derive_page_processing_plan() — 决定每页的处理策略            │
│  • 基于 page_labels（封面/目录/正文/附录等）和 page_features      │
│  • 输出：PagePlan[]（每页的 tag_mode）                          │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  C3  Page Tagger（页面标签）                                   │
│  ──────────────────────────                                  │
│  • tag_pages() — VLM 为每页生成 summary + keywords              │
│  • 输出：PageTagResult[]（page_index, summary, keywords）      │
│  • 核心模块：page_tagger.py                                   │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  C5  Page Assets（页面资产提取）                                │
│  ─────────────────────────────                              │
│  • extract_page_assets_from_renders()                         │
│  • VLM 检测并提取页面中的图片、表格                              │
│  • 表格引擎支持 HTML 抽取 + 跨页表格合并                         │
│  • 输出：assets_by_page: dict[int, list[PageAsset]]           │
│  • 核心模块：page_assets.py                                    │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  C7  Node Assembly（节点组装）                                 │
│  ────────────────────────────                                │
│  • build_node_rows() — 以 **leaf section node** 为粒度组装      │
│  • 一个叶子节点 = 一个 chunk（不再是"一页 = 一个 chunk"）         │
│  • 共享页面的 body text 只存一份，其他节点用 SAME-AS 标记引用      │
│  • 每个 node 生成独立的 summary + keywords                     │
│  • 输出：pd.DataFrame（对齐传统轨道的 PARSER_ROW_COLUMNS）        │
│  • 核心模块：node_assembler.py                                 │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
输出: DataFrame → ChunkPayload[] → Publication
```

### 4.3 粒度裁决（Granularity Verdict）

`_decide_granularity()` 决定文档的处理粒度：

| 条件 | 裁决 | 行为 |
|:---|:---|:---|
| ≤6 页 且 无 TOC | `whole_doc` | 整个文档作为一个 chunk |
| 其他 | `page` | 走完整 C1-C7 流水线 |

### 4.4 Scope 并发与资源控制

- **Scope 并发**：通过 `GeventPool` 支持多 scope 并行处理（`scope_concurrency` 配置）
- **Asset 页面预算**：`asset_max_pages` 控制资产提取的总页面数，按 scope 大小比例预分配
- **LLM 重试**：scope 级别遇到 LLM 瞬态故障时自动重试一次（间隔 10 秒）

---

## 5. 记忆数据模型（Memory Data Model）

### 5.1 Chunk 的三种类型

| 类型 | `chunk_type` | 内容格式 | 特点 |
|:---|:---|:---|:---|
| **文本** | `text` | 纯文本 / Markdown | 携带 section path、keywords、tokens |
| **图片** | `image` | VLM 描述 + `[images/xxx.png]` 引用 | 独立 chunk，可被 text chunk 通过 `connect_to` 引用 |
| **表格** | `table` | HTML `<table>` | 独立 chunk，携带 LLM 提取的 keywords |

### 5.2 确定性 Chunk ID

```python
chunk_id = gen_str_codes(pure_text)  # SHA-based hash
```

**关键设计**：chunk_id 是文本内容的确定性哈希（排除 image/table 资产引用）。这意味着：
- 不同文档中的相同文本 → 相同的 chunk_id → **跨文档去重**
- 文档更新后内容不变的 chunk → 保持相同 ID → **增量更新友好**

### 5.3 三通道搜索文本

每个 chunk 在 Publication 阶段生成三个搜索文本字段，对应三个独立的 BM25 检索通道：

| 通道 | 字段 | 内容 | 权重（默认） |
|:---|:---|:---|:---|
| **Path** | `path_search_text` | 文件名 + section path + summary | 1.0 |
| **Content** | `content_search_text` | tokenized content + summary | 2.0 |
| **Term** | `term_search_text` | 原始 content + path（用于 substring grep） | 1.5 |

三个通道独立查询，通过 **RRF（Reciprocal Rank Fusion, k=60）** 融合排序。

### 5.4 导航树（doc_nav.json / DocumentSection）

```json
{
  "sections": [
    {
      "title": "1. Overview",
      "path": "test_kb/Report.docx/1. Overview",
      "level": 1,
      "summary": "This section covers: 1.1 Key Findings, 1.2 Recommendations",
      "chunk_count": 6,
      "children": [...]
    }
  ],
  "resources": {
    "images": [...],
    "tables": [...]
  }
}
```

**这是 Agent 导航的核心数据结构**。Agent 看到的不是扁平的 chunk 列表，而是一棵有层级的 section 树——每个节点有 title、summary、chunk_count，Agent 可以选择 EXPAND（展开）感兴趣的子节点。

### 5.5 知识图谱（Graph）

文档级别的跨文档关联图谱：

```python
# GraphNode: 每个 Document 一个节点
node_id = f"doc:{document_id}"
properties = {source_file_name, top_keywords, chunks_count, types, top_summary}

# GraphEdge: 基于 TF-IDF 关键词重叠的无向边
# 触发条件：≥3 个共享关键词，overlap score ≥ 0.8
edge_id = f"related:{doc_a}<->{doc_b}"  # 排序对
weight = keyword_overlap_score
```

**对 Agent 的意义**：Agent 在检索时可以沿着图谱边跳转到相关文档，实现跨文档的知识发现。

---

## 6. Publication：从解析产物到可检索记忆

代码位于 `packages/shared-python/shared/services/retrieval/publication_service.py`。

### 6.1 Publication 流程

```
ChunkPayload[]
  │
  ▼
Dedup（跨文档内容哈希去重）
  │
  ▼
Section Tree 构建（从 chunk path 推导层级树）
  │  • 自顶向下创建祖先 section
  │  • 每个 section 有 summary、sort_order
  │
  ▼
Search Text 生成（三通道）
  │  • content_search_text → GIN index (TSVECTOR)
  │  • path_search_text → GIN index (TSVECTOR)
  │  • term_search_text → substring grep
  │
  ▼
Graph Publication
  │  • 每个 Document → GraphNode (TF-IDF top keywords)
  │  • 关键词重叠 ≥ 0.8 → GraphEdge
  │
  ▼
PostgreSQL: documents + document_sections + document_chunks + graph_nodes + graph_edges
```

### 6.2 Revision 管理

- 每个 Document 通过 `current_job_result_id` 指向当前活跃的 revision
- Publication 替换整个 revision 的 sections + chunks（全量替换，非增量）
- Job 终态 finalization 在数据库事务提交后执行 post-commit effects（缓存失效、webhook 通知）

---

## 7. 检索引擎：两种模式

代码位于 `packages/shared-python/shared/services/retrieval/`。

### 7.1 Legacy 模式：3-Channel RRF

```
Query
  │
  ├──▶ Path Channel: BM25 on path_search_tsv
  ├──▶ Content Channel: BM25 on content_search_tsv
  ├──▶ Term Channel: substring on term_search_text
  │
  ▼
RRF Fusion (k=60, weighted)
  │
  ▼
Graph Routing（沿 graph edges 扩展相关文档）
  │
  ▼
Dual-priority Ranking
  │  sort key: (agent_score, discovery_score, dual_hit_flag, importance_norm_score)
  │
  ▼
Result Assembly（过滤 + 资产内联 + 引用附加）
```

**适用场景**：简单查询、不需要结构导航的场景、低延迟要求。

### 7.2 Agentic 模式：Workflow Orchestrator + 导航引擎

这是 Knowhere 的**杀手级特性**。代码主要在 `agentic/orchestrator.py` + `agentic/navigation/document.py`。

```
Query
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  WorkflowOrchestrator（DAG 规划）                              │
│  ─────────────────────────────                               │
│  • PlannerAgent 分析查询，分解为 DAG 的 retrieve steps          │
│  • 简单查询 → 单个 retrieve step                               │
│  • 复杂查询 → 多个 retrieve steps（并行/串行）                   │
│  • BudgetLedger 严格控制 token 预算                            │
│  • 预算耗尽 → 安全终止，返回已收集的最佳证据                      │
└──────────────────────────────────────────────────────────────┘
  │ 对每个 retrieve step:
  ▼
┌──────────────────────────────────────────────────────────────┐
│  Phase 1: Discovery（发现）                                   │
│  ─────────────────────────                                   │
│  • bottom_discovery: 3-channel RRF 关键词搜索                  │
│  • kg_document_select: 知识图谱辅助文档选择                     │
│  • LLM 从候选文档中选择要导航的文档                              │
│  • 输出：selected_docs + discovery_by_doc                     │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  Phase 2: Navigation（导航）                                  │
│  ─────────────────────────                                   │
│  • Collector Agent 架构：observe-act 循环                      │
│  • 每步一个 LLM 调用，选择一个主 action：                         │
│    - EXPAND: 展开某个 section 查看子节点                         │
│    - BACK: 返回上一级                                          │
│    - SEARCH_IMAGES: 搜索相关图片                                │
│    - SEARCH_TABLES: 搜索相关表格                                │
│    - FINISH: 结束当前文档的导航                                  │
│  • collected_paths 跨步骤累积                                  │
│  • 导航结束后统一做 batch hydration                             │
│  • 核心模块：navigation/document.py, navigation/actions.py     │
└──────────────────────────────────────────────────────────────┘
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│  Phase 3: Evidence Rendering（证据渲染）                        │
│  ─────────────────────────────────────                       │
│  • 将导航收集的 doc_trees 渲染为 evidence_text                  │
│  • 结构性上下文：未展开的 section 渲染为 outline（title+summary） │
│  • 叶子内容：展开的 section 完整 hydrate（text/image/table）     │
│  • 多模态内联：connected assets 原生嵌入文本                     │
│  • trim_evidence_to_budget: 按剩余 token 预算裁剪              │
│  • 输出：evidence_text（供下游 Agent 消费）                      │
└──────────────────────────────────────────────────────────────┘
```

### 7.3 Evidence-Only 合约

**Knowhere 不生成最终答案**。`answer_text` 字段已废弃（始终为空字符串）。检索响应只暴露 `evidence_text` 作为主输出。

> 设计哲学：下游 Agent 决定证据是否充分、是否需要再次检索、如何合成答案。Knowhere 只负责提供结构化、可追溯的证据。

这对 Agent 开发工程师的意义：
- 你的 Agent 拿到的是**结构化的证据文本**，不是 flat 的 chunk 列表
- 证据中保留了文档层级关系（哪些 section 被展开了，哪些只是 outline）
- 每个证据片段都有 citation（document_id, chunk_id, source_file_name, section_path）

### 7.4 Token 预算管理

```python
BudgetLedger:
  total = config.token_budget_total
  planning_ratio = config.planning_ratio  # 预留比例给 planning
  bootstrap = config.bootstrap_budget      # 启动预算
  per_doc_min_share = config.per_doc_min_share  # 每文档最低份额
```

- 预算跨整个 DAG 执行共享
- 预算耗尽 → pipeline 安全终止，返回已收集的最佳证据
- 每个 LLM 调用通过 `AgentLlmBudget` 分配子预算池

---

## 8. 对 Agent 开发的关键设计模式

### 8.1 Node-Granularity Assembly（节点粒度组装）

传统做法：一页 = 一个 chunk。Knowhere 的 Page Memory 轨道改为：

> **一个叶子 section 节点 = 一个 chunk**

- 内部/结构性节点只存在于导航树中（它们的 summary 自底向上聚合）
- 一个页面如果属于多个节点，body text 只存一次（第一个覆盖它的叶子节点），其他节点用 `SAME-AS <owner path>` 标记
- 消除了传统"按页切分"导致的语义碎片化问题

### 8.2 多模态资产的原生嵌入

```python
# text chunk 通过 connect_to 引用 image/table chunk
metadata.connect_to = [
    {
        "target": "2e2beffc-...",  # 目标 chunk_id
        "relation": "embeds",       # 内联资产
        "ref": "[images/image-1.png]",
        "position": {"start": 109, "end": 135}
    }
]
```

在检索的 hydration 阶段，connected assets 被**原生解析并嵌入**到文本 chunk 的内容中——不是脆弱的字符串替换占位符，而是真正的多模态内容融合。

### 8.3 确定性 UID + 感知哈希去重

- **Chunk ID**: `gen_str_codes(pure_text)` — 文本内容哈希，跨文档去重
- **Image Dedup**: `perceptual_hash()` — 视觉指纹，文档内图片去重
- **Asset UID**: `IMAGE_[hash(content+seq)]_IMAGE` — 相同图片在不同位置获得唯一 ID

### 8.4 Section Tree 导航 vs 传统 Vector Search

| 维度 | 传统 Vector RAG | Knowhere Agentic RAG |
|:---|:---|:---|
| 检索单元 | 扁平 chunk | 层级 section tree |
| 上下文 | 孤立 snippet | 保留父子关系 + outline |
| 导航能力 | 无 | EXPAND/BACK/SEARCH |
| 跨文档 | 无 | Graph edge 跳转 |
| 多模态 | 通常忽略 | 原生嵌入 image/table |
| 引用追溯 | chunk_id | document → section → chunk → asset |

---

## 9. LLM / VLM 依赖矩阵

| 任务 | 配置项 | 默认模型 | 调用阶段 |
|:---|:---|:---|:---|
| 文本/表格摘要 | `NORMOL_MODEL` | `deepseek-chat` | C7 Node Assembly |
| 标题层级识别 | `HIERARCHY_LLM_MODEL` | fallback to `NORMOL_MODEL` | C4b Fine Hierarchy |
| 图片描述/OCR | `IMAGE_MODEL` | `qwen3.6-flash` | C1 Page Render, C5 Assets |
| PDF 粗分类 | `IMAGE_MODEL` | `qwen3.6-flash` | DOC_PROFILE |
| 查询意图分类 | `RETRIEVAL_*` | configurable | Phase 2 Navigation |
| 导航决策 | `RETRIEVAL_*` | configurable | Phase 2 Navigation |

**模型无关设计**：所有模型通过环境变量配置，支持 DeepSeek / Qwen / OpenAI / DashScope / 智谱 / 火山引擎。

---

## 10. 性能基准

Knowhere 官方基准测试（Agent + Knowhere vs 其他方案）：

| 指标 | 提升 |
|:---|:---|
| 首次尝试准确率 | **+36%** vs raw documents |
| 召回率 | **+11%** vs raw documents |
| 反馈后准确率 | **79%** vs raw docs 的 ~53% 上限 |
| 效率 | 更少的循环、更少的 token、更短的时间 |

> 基线对比：raw documents、Markitdown、Unstructured、MinerU 输出直接喂给 Agent。

---

## 11. 技术栈总结

| 层 | 技术 |
|:---|:---|
| **Web 框架** | FastAPI（:5005） |
| **异步任务** | Celery + Redis（broker） |
| **数据库** | PostgreSQL（+ TSVECTOR GIN index for BM25） |
| **对象存储** | S3-compatible（LocalStack for dev） |
| **并发** | GeventPool（scope 级并发） |
| **LLM 调用** | 自封装 `LLMFn`，支持 streaming + JSON mode + token pool rotation |
| **解析器** | MinerU（默认 PDF）、python-docx、iLoveAPI（PPTX→PDF）、LibreOffice（legacy） |
| **VLM** | Qwen-VL（图片/OCR）、可替换 |
| **ORM** | SQLAlchemy（async） |
| **迁移** | Alembic |
| **包管理** | uv workspace |
| **构建/CI** | Makefile + GitHub Actions |

---

## 12. 对 Agent 开发工程师的实践建议

### 12.1 何时使用 Knowhere

- **适合**：企业文档知识库（PDF/DOCX/PPTX）、多文档交叉问答、需要引用追溯的 Agent
- **不适合**：纯文本对话、实时数据流、简单的 FAQ 检索

### 12.2 集成模式

```
你的 Agent
  │
  ├── POST /v1/documents  → 上传文档
  ├── GET  /v1/retrieval/query?query=...&use_agentic=true  → 检索
  │   └── 返回 evidence_text + referenced_chunks + citations
  └── 你的 Agent 基于 evidence_text 生成最终回答
```

### 12.3 关键配置调优

| 参数 | 影响 | 建议 |
|:---|:---|:---|
| `RETRIEVAL_AGENTIC_ENABLED` | 是否启用 agentic 模式 | 复杂查询开启 |
| `token_budget_total` | Agent 总 token 预算 | 根据文档规模调整 |
| `scope_concurrency` | Page Memory scope 并发 | 大文档提高此值 |
| `fine_min_pages` | 触发 fine hierarchy 的最小页数 | 小文档可降低 |
| `asset_extraction_enabled` | 是否提取图表资产 | 需要多模态时开启 |

---

## 13. 源码阅读路线推荐

如果你要深入理解 Knowhere 的记忆层，建议按以下顺序阅读：

1. **CONTEXT.md** → 领域概念全景
2. **AGENTS.md** → 代码结构和 pipeline 总览
3. **memory_service.py** → Page Memory 核心入口（C1-C7 编排）
4. **skeleton_extractor.py** → 骨架提取（TOC 锚定 + VLM 确认）
5. **fine_hierarchy.py** → 精细层级构建
6. **node_assembler.py** → 节点粒度组装（理解 chunk 如何生成）
7. **publication_service.py** → 理解解析产物如何变成可检索状态
8. **search/channels.py** → 3-channel BM25 检索实现
9. **agentic/orchestrator.py** → Agentic 检索编排器
10. **agentic/navigation/document.py** → Collector Agent 导航循环

---

*报告生成日期：2026-07-15*  
*基于本地源码 `D:\AIcode\knowhere`*
