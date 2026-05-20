综合两部分研究，给你一个完整的回答：

---

**一、精细化亚马逊广告投放策略**

**🎯 SP（Sponsored Products）核心策略**

**出价自动化规则（具体阈值）**

- 触发条件: ACOS > 目标ACOS × 1.3，点击 > 10次 | 执行动作: 降低出价 20-30% | 数据窗口: 14天
- 触发条件: ACOS < 目标ACOS × 0.7，曝光量足够 | 执行动作: 提高出价 15-20% | 数据窗口: 14天
- 触发条件: 点击 > 15次，转化率 = 0 | 执行动作: 否定关键词 | 数据窗口: 30天
- 触发条件: 曝光 > 1000，CTR < 0.1% | 执行动作: 暂停或优化广告素材 | 数据窗口: 7天
- 触发条件: 预算消耗率 < 70% | 执行动作: 提高出价 / 扩大匹配类型 | 数据窗口: 7天

**活动结构（SKAG 单关键词广告组）**
- 每个广告组只放 **1个核心关键词**，精确匹配
- Auto Campaign 用于「挖词」→ Search Term Report 周期导入 Manual Campaign
- 用"挖词 → 否定 → 转化"三步闭环：高转化词加入精确匹配，低效词否定

**竞价位置策略**
- 首页顶部（Top of Search）溢价通常设 50-100%（头部品牌词）
- 商品页（Product Pages）溢价 0-20%（防守竞品位）
- 使用「仅降低」动态竞价做保守控制，「提高和降低」适合流量抢占期

**关键词分层管理**
```
第一层（品牌词）：精确匹配，ACOS目标最低，预算优先保障
第二层（核心品类词）：精确+词组，主力出价
第三层（长尾词）：广泛匹配，配合自动否定，挖掘新词
第四层（竞品ASIN定向）：商品投放，防守+进攻
```

**ASIN 竞品定向策略**
- 定向竞品 ASIN（价格更高、评论更少的竞品）
- 定向互补品 ASIN（买A的人可能也买B）
- 类目定向 + 价格/评分筛选（缩小流量池，提升精准度）

---

**📊 预算与节奏管理**

- **日预算分配**：核心词占 60%，探索词 30%，防守词 10%
- **时段投放**：分析过去30天转化高峰时段，非高峰时段出价降 30-50%
- **月末预算保护**：设置每日预算上限，避免月末超支
- **新品冷启动**：前2周用「提高和降低」+ 高出价抢曝光，积累数据后再收紧

---

**二、RAG 端到端优化路线图**

**阶段1：Query 预处理（影响召回率）**

```
用户问题 → 意图分类 → Query改写 → 多Query扩展
```

**具体技术：**
- **HyDE（假设文档嵌入）**：让LLM先生成一个「假答案」，用假答案的向量去检索——比原始问题向量检索精度提升15-30%
- **Query Rewriting**：用LLM把口语化问题改写为专业表达（"ACOS太高怎么办" → "Sponsored Products ACOS超标降低出价策略"）
- **Multi-Query**：一个问题生成3-5个变体，并行检索，结果合并去重
- **意图分类前置**：知识型/数据型/策略型分流，避免用向量检索去查实时数据

---

**阶段2：索引与分块优化（影响精准度）**

**分块策略对比：**

- 策略: 固定大小（512 tokens） | 适用场景: 均匀文档 | 优点: 简单稳定
- 策略: 语义分块 | 适用场景: 知识库文档 | 优点: 保留语义完整性
- 策略: **Parent-Child Chunk** | 适用场景: 长文档SOP | 优点: 检索小块，返回大块上下文
- 策略: 层级索引（PageIndex） | 适用场景: 官方文档 | 优点: 结构化导航，高精度

**推荐方案（亚马逊广告场景）：**
- 官方文档/SOP → **Parent-Child + 层级索引**（小块检索，大块召回）
- 策略库 → **结构化字段+语义描述双轨**，元数据过滤前置
- 向量模型推荐：`text-embedding-3-large` 或 `bge-m3`（中英文都好）

---

**阶段3：混合检索（提升召回率）**

```
向量检索（语义）+ BM25（关键词）→ RRF融合排序
```

**关键参数：**
- RRF 公式：`score = Σ 1/(k + rank_i)`，k=60 是常用默认值
- 向量:BM25 权重比例通常从 7:3 开始调，根据数据集特点调优
- 策略库检索可额外加**元数据过滤**（按广告类型SP/SB/SD、策略标签过滤）

---

**阶段4：Reranking 重排序（提升精准度）**

在粗召回（Top 20-50）基础上，用 Cross-Encoder 精排（Top 5）：

```
粗召回(Top 50) → Cross-Encoder重排 → Top 5 → LLM生成
```

**可选模型：**
- `BAAI/bge-reranker-v2-m3`（中英文，开源）
- `Cohere Rerank 3`（API，效果很好）
- `ms-marco-MiniLM`（英文，速度快）

**效果提升**：NDCG@5 通常提升 10-20%

---

**阶段5：生成质量控制（提升准确率/忠实度）**

**关键技术：**
- **上下文压缩**：用 LLMLingua 压缩长上下文，去除冗余，减少幻觉
- **Faithfulness Check**：生成后用LLM自检——"这个答案是否完全基于检索内容？"
- **引用溯源**：输出时标注「来源：策略库ID-xxx / 官方文档第X页」
- **不确定性拒答**：相关性分数低于阈值时返回"我找不到相关信息"，不乱猜

---

**阶段6：评估体系（量化效果）**

**用 RAGAS 框架评估四个维度：**

- 指标: **Faithfulness** | 衡量什么: 答案是否忠实于检索内容 | 目标值: > 0.85
- 指标: **Answer Relevance** | 衡量什么: 答案是否回答了问题 | 目标值: > 0.80
- 指标: **Context Recall** | 衡量什么: 检索是否覆盖了正确信息 | 目标值: > 0.75
- 指标: **Context Precision** | 衡量什么: 检索内容有多少是相关的 | 目标值: > 0.70

**建立 Golden Dataset：**
- 人工标注100-200个「问题-标准答案-相关文档」三元组
- 覆盖各意图类型（知识型、数据型、策略型）
- 每次迭代后跑评估，量化改进效果

---

**整体优化优先级**

```
优先级从高到低：

1️⃣ 意图分类准确（路由错了，后面全错）
2️⃣ Reranking（投入产出比最高的单点优化）
3️⃣ Parent-Child Chunk（解决上下文割裂问题）
4️⃣ HyDE / Query改写（提升召回）
5️⃣ 建立评估数据集（量化，否则无法持续改进）
6️⃣ 上下文压缩 + 引用溯源（提升生成质量）
```

---

想深入哪个环节？比如 Reranking 的集成方案、RAGAS 评估怎么落地、或者策略库的双轨检索具体实现？


## 你好像很看重这个元数据过滤Milvus 应该也有这功能吧？我的项目用pgsql，还有这个元数据是在文档切分的时候进行补充的吗

题，三个问题我分开回答：

---

**1️⃣ Milvus 有没有 Metadata Filter？**

**有，而且挺强的。**

Milvus 支持 scalar field 过滤，查询时可以带条件：

```python
collection.search(
    data=[query_vector],
    anns_field="embedding",
    param={"metric_type": "COSINE"},
    expr='involve_bid == False and ad_type == "SP"',  # ← 就是这个
    limit=10
)
```

主流向量库都支持，差异在于：

- 向量库: Qdrant | Metadata Filter: ✅ 强，JSON原生支持 | 备注: 嵌套字段、数组过滤都行
- 向量库: Milvus | Metadata Filter: ✅ 强，类SQL语法 | 备注: 大规模性能好
- 向量库: Weaviate | Metadata Filter: ✅ GraphQL风格 | 备注: 有点繁琐
- 向量库: Chroma | Metadata Filter: ⚠️ 弱 | 备注: 只支持简单kv，生产慎用
- 向量库: FAISS | Metadata Filter: ❌ 没有 | 备注: 纯向量，要自己过滤

**我在skill里写Qdrant**，主要是它 metadata filter 灵活 + 部署简单，不是说 Milvus 不行。你项目如果已经用 Milvus 完全没问题。

---

**2️⃣ 你用 PgSQL，可以直接用 pgvector**

既然已经有 PgSQL，**不一定需要单独部署向量库**：

```sql
-- 装插件
CREATE EXTENSION vector;

-- 向量列 + metadata 列
CREATE TABLE knowledge_chunks (
    id          bigserial PRIMARY KEY,
    content     text,
    embedding   vector(1536),
    -- metadata 直接存普通列，SQL过滤天然支持
    source      text,
    doc_type    text,         -- SOP / FAQ / official_doc
    involve_bid boolean,
    ad_type     text,
    tenant_id   uuid
);

-- 向量检索 + metadata 过滤一条SQL搞定
SELECT content
FROM knowledge_chunks
WHERE tenant_id = $1
  AND involve_bid = false     -- metadata filter
ORDER BY embedding <=> $2     -- 向量相似度
LIMIT 10;
```

**优势**：
- 不多引入一个中间件
- RLS 天然生效，多租户权限隔离直接复用
- 事务一致性，文档更新和向量同步不会错位

**劣势**：
- 超大规模（千万级向量）性能不如专业向量库
- 不支持 HNSW 之外的高级索引算法

**你的场景**（企业知识库，文档量通常不超过百万级）用 pgvector 完全够，还能省一个组件。

---

**3️⃣ Metadata 是在切分时补充的吗？**

**是的，切分时是核心时机，但有些字段需要额外处理。**

```
文档入库流程
    ↓
解析原始文件（PDF/Word/txt）
    ↓
切分成 chunks
    ↓  ← 这里打 metadata
    ├── 自动提取：文件名/路径/更新时间/标题层级
    ├── 规则推断：根据文件名判断 doc_type
    └── LLM 标注：involve_bid / action_type 等语义字段
    ↓
向量化
    ↓
存入向量库（带 metadata）
```

具体分三类：

**① 自动提取（不需要LLM）**
```python
metadata = {
    "source": file_path,
    "doc_type": "SOP",          # 从文件名/目录规则判断
    "page_num": chunk.page,
    "updated_at": file_mtime,
    "chunk_index": i,
}
```

**② 规则推断（针对策略库）**
```python
# 策略对象里有没有竞价相关动作，程序直接判断
involve_bid = strategy["action"]["type"] in ["bid_up", "bid_down", "adjust_bid"]
```

**③ LLM 标注（语义复杂字段，批量离线处理）**
```python
# 文档 chunk 切好后，跑一个批量标注任务
LABEL_PROMPT = """
判断这段文字是否涉及竞价调整，返回JSON：
{"involve_bid": true/false, "ad_type": "SP/SB/SD/null"}

文本：{chunk_text}
"""
# 离线批量跑，不在实时检索链路上
```

---

**总结一句话：**
> Metadata 在切分时打，能自动推断的用规则，语义复杂的用 LLM 离线批量标注，不要放在实时检索链路上影响性能。

有没有具体的文档类型想聊聊怎么设计 metadata schema？