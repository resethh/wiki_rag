---
title: 亚马逊广告 AI 助手 — RAG 检索评估平台方案（前后端）
tags: [project, rag, evaluation, retrieval, frontend, backend, react, fastapi]
sources:
  - wiki/亚马逊广告AI助手-RAG增强方案v2.md
  - wiki/亚马逊广告AI助手-RAG开发技术方案.md
  - wiki/亚马逊广告AI助手-策略知识图谱设计.md
  - raw/搜一下一些比较精细化的亚马逊广告投放策略，然后告诉我可以怎么优化整个rag端到段的效果，准确率、召回率、相关性.md
updated: 2026-06-09
---

# RAG 检索评估平台方案（前后端）

> **一句话定位**：一个**检索实验台**——用户上传语料 + 标注评估集，自由组合「切分方式 / embedding 模型 / 检索策略 / reranker / 参数」跑实验，**看 Recall@k、NDCG、MRR 等检索指标并横向对比**，用来在**正式锁定配置前**做选型。
>
> **为什么这个工具对本项目特别重要**：embedding 模型是**不可逆锁定项**（建索引后不能换，[[亚马逊广告AI助手-策略知识图谱设计]] §12.3）。这个平台就是**在锁死之前用数据做决策**的地方——别凭感觉选 bge-m3，用它跑出来。
>
> **本文范围**：完整前后端方案。决策依据回指设计文档；DDL/API/代码/组件为工程实现〔推断〕，可调整。
>
> **两个已定前提**（本会话确认）：① ground truth **只走用户上传标注集**（不做 LLM 自动生成）；② 前端 **React + FastAPI** 同主产品栈。

---

## 1. 核心设计判断（先定，贯穿全文）

### 1.1 Ground truth 标在「文档/页」级，不标 chunk-id ★关键

> **原因**：切分方式是被对比的**变量**，每个实验的 chunk 边界都不同——标在 chunk-id 上跨实验无法比较。

- **标注粒度**：`query → relevant_document_ids[]`（可选到 page / 文本片段做更细评估）。
- **命中判定**：检索回的某 chunk，看它**所属文档**是否 ∈ `relevant_document_ids`。这样**无论怎么切，都能算指标、可横向对比**。
- **去重**：同一文档可能被切成多个 chunk 同时命中 → 命中判定**按文档去重**（一个相关文档被召回算一次命中，避免切得碎的配置虚高 Recall）。

### 1.2 平台是「实验台」不是「主检索链路」
独立模块，**复用**主项目的检索组件（embedding 服务、hybrid 检索、reranker，[[亚马逊广告AI助手-RAG开发技术方案]] §5），但**自带隔离的实验索引**，不碰生产数据。

---

## 2. 核心概念（数据模型心智）

```
Dataset（数据集）= 语料(Documents) + 标注评估集(Queries with relevant_doc_ids)
   │ 一个 Dataset 可被多个实验复用
   ▼
Experiment（实验）= Dataset + 一套配置(切分/embedding/检索/rerank/参数)
   │ 一次 Run 产出
   ▼
Run（运行）→ Metrics（汇总指标） + PerQueryResult（逐条明细，用于 drill-down）
   │
   ▼
Comparison（对比）= 多个 Experiment 并排看（平台核心价值）
```

---

## 3. 用户流程

```
1. 建 Dataset：上传语料(pdf/docx/txt/md) + 上传标注集(jsonl/csv) → 系统校验 + 预览
2. 建 Experiment：选 Dataset，配置 切分/embedding/检索/rerank/top_k → 保存
   （可"克隆"已有实验只改一个变量，做受控对比）
3. Run：异步执行（切分→嵌入→建索引→逐 query 检索→对照标注判定→聚合指标），前端看进度
4. 看结果：指标卡片 + 逐 query 明细（哪些 query 没召回、召回了什么 vs 标准答案）
5. 对比：勾选多个实验并排，看 leaderboard + 图表，定下要锁定的配置
```

---

## 4. 可配置项清单（实验的"旋钮"）

| 维度 | 可选值〔推断，可扩展〕 | 关联参数 |
|---|---|---|
| **切分方式** | 固定大小 / 递归(recursive) / 按标题层级(markdown-header) / 句子-语义(semantic) / Parent-Child | `chunk_size`, `overlap`, `parent_size` |
| **embedding 模型** | bge-m3(1024) / bge-large-zh(1024) / text-embedding-3-small(1536) / -3-large(3072) / 自定义 HTTP | 维度自动带出（影响存储，§9） |
| **检索策略** | 纯向量 / 纯 BM25 / 混合(RRF) | `rrf_k=60`, `vec_bm25_ratio=7:3` |
| **距离度量** | cosine / inner product / L2 | — |
| **Reranker** | 无 / bge-reranker-v2-m3 / Cohere Rerank 3 | — |
| **召回数量** | 粗召回 `top_k`(默认 50) / 精排后 `top_n`(默认 5/10) | 指标按多个 k 计算（@1/@3/@5/@10） |
| **Metadata Filter** | 开/关（如 involve_bid，呼应 v2 §6） | filter 表达式 |

> 受控对比建议：一次只改一个旋钮（如固定 embedding，只比切分方式），平台支持"克隆实验+改一项"。

---

## 5. 评估指标定义

> 检索指标全部基于 §1.1 的「文档级命中」。设单条 query 的相关文档集 `R`，top-k 召回（按文档去重）`Dk`。

| 指标 | 公式 | 含义 |
|---|---|---|
| **Recall@k** | `|R ∩ Dk| / |R|` | 相关文档被召回多少（召回率） |
| **Precision@k** | `|R ∩ Dk| / k` | 召回里有多少相关 |
| **Hit Rate@k** | `1 if R∩Dk≠∅ else 0` | 是否至少命中一个（最直观） |
| **MRR** | `mean(1 / 首个相关文档的排名)` | 第一个对的排多靠前 |
| **NDCG@k** | `DCG@k / IDCG@k`，`DCG=Σ rel_i/log2(i+1)` | 考虑相关性分级 + 排序质量（reranker 的关键指标） |
| **MAP** | `mean(AP)`，AP=各命中位置 Precision 均值 | 综合排序质量 |

各指标在 **k ∈ {1,3,5,10}** 上都算，输出曲线。
支持**分级相关**（标注集可给 `relevance: 0/1/2/3`，默认二值 1）→ NDCG 用分级。

**运营指标**（同样重要，影响成本/延迟选型）：

| 指标 | 说明 |
|---|---|
| 建索引耗时 / 嵌入耗时 | 切分+嵌入总时长 |
| 查询延迟 P50 / P95 | 单 query 端到端 |
| 嵌入成本估算 | tokens × 单价（API 模型）/ 本地标 0 |
| 索引体积 | 向量数 × 维度 |

来源：raw#6（Recall/Precision/相关性 + RAGAS 思路）；v1 §12（指标体系）。

---

## 6. 标注集上传格式（只上传，不自动生成）

### 6.1 语料（Documents）
直接上传文件（pdf/docx/txt/md），系统分配 `document_id`（= 文件名或 hash）。

### 6.2 评估集（Queries + 相关文档），二选一格式

**JSONL（推荐）**：
```jsonl
{"query": "不调整竞价的策略有哪些", "relevant_doc_ids": ["sop_bid.md"], "relevance": {"sop_bid.md": 2}}
{"query": "SP 投放品 ACOS 高怎么办", "relevant_doc_ids": ["strategy_sp.pdf", "faq.md"]}
```
**CSV**：
```csv
query,relevant_doc_ids,relevance
"不调整竞价的策略有哪些","sop_bid.md","sop_bid.md:2"
"SP 投放品 ACOS 高怎么办","strategy_sp.pdf;faq.md",
```
- `relevant_doc_ids`：相关文档 ID 列表（CSV 用 `;` 分隔）。
- `relevance`（可选）：分级相关分，缺省按 1（二值）。

### 6.3 上传校验规则
- 每个 `relevant_doc_ids` 必须能在已上传语料里找到，否则报错并列出缺失项。
- 空 query / 重复 query / 无相关文档的 query → 警告。
- 解析后**前端预览**：query 数、覆盖的文档数、平均每 query 相关文档数。

---

## 7. 后端架构（FastAPI）

### 7.1 模块
```
eval/
├── api/            # 路由：datasets / experiments / runs / comparison
├── datasets/       # 上传解析(pymupdf/python-docx)、标注集校验、存储
├── runner/         # 实验执行器（异步任务）
│   ├── chunker.py      # 各切分方式（策略模式，按 config 选）
│   ├── embedder.py     # 各 embedding（HTTP 适配，复用主项目推理服务）
│   ├── indexer.py      # 写实验隔离索引（§9）
│   ├── retriever.py    # 复用主项目 hybrid/rerank（开发方案 §5）
│   └── scorer.py       # §5 指标计算
├── models.py       # SQLAlchemy 表（§8）
└── tasks.py        # 任务队列入口（arq/Celery）
```

### 7.2 执行 pipeline（一次 Run）
```
load(Dataset) → chunk(config)            ┐ 可缓存：同(dataset,切分,embedding)
              → embed(config.model)       ┘ 复用，避免重复嵌入（content_hash+model）
              → index(experiment_id 隔离)
for q in queries:
    cands = retrieve(q, config)          # 向量/BM25/混合 + 可选 filter
    ranked = rerank(q, cands, config)    # 可选
    map chunk→document，按文档去重 → Dk
    judge vs q.relevant_doc_ids → 逐 query 指标
aggregate → Metrics（汇总） + PerQueryResult（明细）
更新 Run 状态：queued→running(进度%)→done/failed
```

### 7.3 异步与进度
- 跑实验耗时（嵌入慢）→ 用**任务队列**（arq / Celery）后台执行，不阻塞请求。
- 进度回传：**SSE**（`/runs/{id}/stream`）推 `progress%` + 当前阶段；前端也可轮询 `GET /runs/{id}`。

---

## 8. 后端数据模型（PG DDL）

```sql
CREATE TABLE eval_datasets (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    name text, doc_count int, query_count int,
    tenant_id uuid, created_at timestamptz DEFAULT now());

CREATE TABLE eval_documents (
    id text,                       -- document_id（文件名/hash）
    dataset_id uuid REFERENCES eval_datasets(id) ON DELETE CASCADE,
    filename text, content text, meta jsonb,
    PRIMARY KEY (dataset_id, id));

CREATE TABLE eval_queries (
    id bigserial PRIMARY KEY,
    dataset_id uuid REFERENCES eval_datasets(id) ON DELETE CASCADE,
    query text NOT NULL,
    relevant_doc_ids text[] NOT NULL,
    relevance jsonb);              -- {doc_id: grade}，可空

CREATE TABLE eval_experiments (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id uuid REFERENCES eval_datasets(id),
    name text,
    config jsonb NOT NULL,         -- 全部旋钮（§4）
    status text DEFAULT 'queued',  -- queued/running/done/failed
    progress int DEFAULT 0,
    metrics jsonb,                 -- 汇总指标（§5）
    runtime jsonb,                 -- 耗时/延迟/成本/索引体积
    error text,
    tenant_id uuid, created_at timestamptz DEFAULT now());

CREATE TABLE eval_query_results (   -- 逐 query 明细，drill-down 用
    id bigserial PRIMARY KEY,
    experiment_id uuid REFERENCES eval_experiments(id) ON DELETE CASCADE,
    query_id bigint,
    retrieved jsonb,               -- [{doc_id, chunk_preview, score, rank, is_hit}]
    per_query_metrics jsonb);      -- {recall@5, ndcg@5, first_hit_rank, ...}

-- 实验隔离的 chunk+向量表：按 embedding 维度分表（§9）
CREATE TABLE eval_chunks_1024 (
    id bigserial PRIMARY KEY,
    experiment_id uuid, document_id text,
    content text, embedding vector(1024), chunk_index int);
CREATE INDEX ON eval_chunks_1024 USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON eval_chunks_1024 (experiment_id);
-- 另建 eval_chunks_1536 / eval_chunks_3072 ... 对应不同模型维度
```

---

## 9. 索引隔离与 embedding 维度问题（工程要点）

> **问题**：不同 embedding 模型维度不同（1024/1536/3072），pgvector 一个列只能存一种维度，无法共用一张表。

**方案**〔推断〕：
- **按维度分表**：`eval_chunks_<dim>`，每张表内用 `experiment_id` 隔离不同实验。
- **嵌入缓存**：key = `hash(content) + model`，同一(语料,切分,模型)的 chunk 嵌入**跨实验复用**——只改 reranker / top_k / 检索策略时**不重嵌入**，省时省钱。
- **实验清理**：实验删除时 `DELETE WHERE experiment_id=...`；提供"跑完即删向量、只留指标"选项控存储。
- 备选：每实验独立临时表 / 独立 collection；规模小也可内存索引（FAISS）跑完丢弃。

---

## 10. 后端 API 契约

```
# Dataset
POST   /api/eval/datasets                 # 建数据集
POST   /api/eval/datasets/{id}/documents  # 上传语料（multipart）
POST   /api/eval/datasets/{id}/queries    # 上传标注集（jsonl/csv）→ 返回校验结果
GET    /api/eval/datasets/{id}            # 详情 + 预览统计

# Experiment
POST   /api/eval/experiments              # {dataset_id, name, config}
POST   /api/eval/experiments/{id}/clone   # 克隆（改一个旋钮做受控对比）
POST   /api/eval/experiments/{id}/run     # 触发异步 Run
GET    /api/eval/experiments/{id}         # 状态 + 指标
GET    /api/eval/experiments/{id}/queries # 逐 query 明细（drill-down，分页）
GET    /api/eval/runs/{id}/stream         # SSE 进度

# Comparison
GET    /api/eval/comparison?ids=a,b,c     # 多实验并排指标 + 配置 diff
```

鉴权复用主项目 JWT → QueryContext，`tenant_id` 隔离（开发方案 §8）。

---

## 11. 前端设计（React）

### 11.1 技术栈〔推断〕
React 18 + TypeScript + Vite｜状态/请求 **React Query**｜UI **Ant Design**（表单/表格重，适合工具台）｜图表 **Recharts**｜路由 React Router。

### 11.2 页面与路由
```
/eval/datasets              数据集列表 + 新建
/eval/datasets/:id          数据集详情（语料列表 / 标注集预览 / 校验报告）
/eval/experiments           实验列表（状态、关键指标列、勾选去对比）
/eval/experiments/new       新建实验（配置表单）
/eval/experiments/:id       实验结果（指标卡 + @k 曲线 + 逐 query 明细）
/eval/compare?ids=...       多实验对比（leaderboard + 分组柱状图 + 配置 diff）
```

### 11.3 关键组件
- **ConfigForm**：切分/embedding/检索/rerank/参数 的表单；选 embedding 自动带出维度并提示成本；"克隆自某实验"。
- **RunProgress**：SSE 进度条 + 阶段（切分/嵌入/检索/打分），失败显错误。
- **MetricCards + MetricCurve**：Recall/NDCG/MRR/HitRate 卡片 + @1/3/5/10 折线。
- **PerQueryTable**：每条 query → 召回列表（命中绿/未命中红）、首个命中排名、缺失的相关文档；**一眼看出哪些 query 检索失败、为什么**（这是定位问题的核心视图）。
- **ComparisonView**：实验并排表 + 配置差异高亮（只标不同的旋钮）+ 分组柱状图（如各切分方式的 NDCG@5）+ leaderboard 排序。

### 11.4 前后端交互
- 上传：multipart + 进度；标注集上传后立即展示**校验报告**（缺失文档、重复 query）。
- 跑实验：`run` 返回 run_id → 订阅 `/runs/{id}/stream`（SSE）刷新进度 → done 后拉指标。
- 对比：多选实验 → `/compare?ids=` 一次拉齐。

### 11.5 对比视图示意
```
┌─────────────────────────────────────────────────────────┐
│ 实验对比（Recall@5 / NDCG@5 / 延迟P95）                    │
├──────────────┬─────────┬─────────┬──────────┬───────────┤
│ 实验          │ 切分     │ embedding│ Recall@5 │ NDCG@5    │
│ exp-A        │ 固定512  │ bge-m3   │ 0.71     │ 0.66      │
│ exp-B  ⭐    │ 父子块   │ bge-m3   │ 0.83     │ 0.78      │  ← 配置 diff 只高亮"切分"
│ exp-C        │ 父子块   │ 3-large  │ 0.84     │ 0.79      │  ← 维度3072/贵，提升微小
└──────────────┴─────────┴─────────┴──────────┴───────────┘
   结论：父子块带来主要提升；换更贵 embedding 收益边际 → 锁 bge-m3 ✅
```

---

## 12. 技术栈与目录

| 层 | 选型 | 说明 |
|---|---|---|
| 后端 | FastAPI + arq(任务队列) + SQLAlchemy + asyncpg | 复用主项目栈（开发方案 §1） |
| 存储 | PostgreSQL + pgvector | 实验索引按维度分表（§9） |
| 嵌入/精排 | 复用主项目推理服务（HTTP） | bge-m3 / reranker 等 |
| 解析 | pymupdf + python-docx | 同主项目 |
| 前端 | React+TS+Vite / React Query / AntD / Recharts | §11 |

```
eval-backend/  (并入主 app/ 的 eval 模块，或独立服务)
eval-frontend/ (React 应用，或并入主前端的 /eval 路由)
```

---

## 13. 里程碑（可转 issue）

**M1 数据层与上传（1 周）**
- [ ] DDL（§8）+ Dataset/Document/Query 模型
- [ ] 语料上传解析 + 标注集 jsonl/csv 解析与**校验报告**
- [ ] 前端：数据集列表/详情/上传 + 校验预览

**M2 实验执行（1.5 周）**
- [ ] chunker 各切分方式 + embedder 适配 + 嵌入缓存（§9）
- [ ] indexer 按维度分表隔离 + retriever 复用主项目检索
- [ ] scorer 指标计算（§5 全指标 @k）
- [ ] arq 异步任务 + SSE 进度
- [ ] 前端：实验配置表单 + 运行进度

**M3 结果与对比（1 周）**
- [ ] 指标卡 + @k 曲线 + 逐 query 明细 API/页面
- [ ] 多实验对比（leaderboard + 配置 diff + 图表）
- [ ] "克隆实验改一项"做受控对比

**M4 打磨（0.5 周）**
- [ ] 成本/延迟/索引体积统计
- [ ] 实验清理策略（跑完删向量留指标）
- [ ] 权限隔离（tenant_id）测试

---

## 14. 风险与待决

| 项 | 风险/说明 |
|---|---|
| **嵌入成本/耗时** | 大语料 × 多模型实验贵又慢 → 嵌入缓存（§9）+ 限制语料规模 + 成本预估提示 |
| **维度分表膨胀** | 支持模型多则表多 → 限定可选模型白名单；实验完可清向量 |
| **标注集质量** | 指标完全取决于标注 → 强校验 + 预览；〔推断〕后续可加"标注一致性"提示 |
| **BM25 实现** | PG `ts_rank` 中文需分词（pg_jieba 等）→ 选型时确认；或用 `rank_bm25` 在应用层 |
| **公平对比** | 不同实验须用同一 Dataset 和同一判定口径（文档级去重，§1.1）才可比 |
| 〔gap〕 | 是否要评**生成质量**（RAGAS Faithfulness 等）？本方案聚焦**检索指标**；如需生成评估再扩 scorer |

---

## 来源索引 / 交叉参考

- [[亚马逊广告AI助手-RAG开发技术方案]] — 检索组件复用、技术栈、API/JWT、pgvector
- [[亚马逊广告AI助手-RAG增强方案v2]] §5/§6/§11/§12 — 混合检索、Cross-Encoder、否定语义 filter、RAGAS、优化优先级
- [[亚马逊广告AI助手-策略知识图谱设计]] §12.3 — **embedding 锁定**（本平台的核心用途：锁定前选型）
- **raw#6** `raw/搜一下…精细化亚马逊广告投放策略…md` — 准确率/召回率/相关性、RAGAS、Reranking 提升幅度

> **本平台是"选型决策器"**：跑完对比 → 定下切分方式与 embedding → 一旦锁定（尤其 embedding 不可逆）即进主项目落地（开发方案 §1）。
