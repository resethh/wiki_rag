知识库内容两者都有，格式包括txt doc pdf，数据库是hive数仓也可以封装接口，用户是亚马逊运营

给你完整的架构设计。

---

**整体架构**

```
用户问题
    ↓
意图识别 & 路由
    ↙          ↘
知识库检索      数据查询
(RAG)          (Text2SQL/API)
    ↘          ↙
    结果融合 & 生成回答
```

---

**一、意图路由设计**

这是最关键的第一步，判断用户问题属于哪类：

- 意图类型: 知识型 | 示例: "SP广告和SD广告有什么区别？" | 路由目标: 知识库
- 意图类型: 数据型 | 示例: "上周ACOS最高的campaign是哪个？" | 路由目标: Hive查询
- 意图类型: 混合型 | 示例: "我的ACOS很高，怎么优化？" | 路由目标: 两者都要
- 意图类型: 操作型 | 示例: "帮我暂停这个广告组" | 路由目标: 拒绝或转人工

```python
# 路由 prompt 核心逻辑
ROUTER_PROMPT = """
判断以下问题的意图类型：
- knowledge：需要查询广告知识、策略、规则
- data：需要查询投放数据、报表、指标
- hybrid：既需要知识又需要数据
- reject：操作类请求，不支持

问题：{question}
返回JSON：{{"intent": "...", "reason": "..."}}
"""
```

---

**二、知识库 RAG 设计**

**2.1 文档处理流水线**

```
txt/doc/pdf 文件
      ↓
文档解析（按格式分别处理）
      ↓
智能分块（Chunk）
      ↓
向量化（Embedding）
      ↓
存入向量库（Qdrant）
```

**分块策略很重要：**

```python
# 不同文档用不同分块策略
策略A - 官方文档（结构化）：
  按标题层级分块，保留标题作为 metadata
  chunk_size=512, overlap=50

策略B - 内部SOP（流程型）：
  按步骤分块，每个步骤一个chunk
  保留"第N步"等上下文

策略C - FAQ类：
  问答对作为一个整体chunk，不拆分
```

**Metadata 设计（检索过滤用）：**

```json
{
  "source": "amazon_official",  // 来源
  "doc_type": "SOP",            // 文档类型
  "topic": "竞价策略",           // 主题标签
  "updated_at": "2024-01"       // 更新时间
}
```

**2.2 检索策略**

用混合检索，效果比纯向量好：

```
用户问题
    ↓
查询改写（扩展同义词，如 ACOS → 广告成本销售比）
    ↓
并行检索：
  向量检索（语义相似）+ BM25检索（关键词匹配）
    ↓
RRF 融合排序（倒数排名融合）
    ↓
Top-K 结果 → 送给 LLM
```

---

**三、数据库查询设计**

Hive 数仓适合封装成接口，不建议直接 Text2SQL（太危险、太慢）。

**3.1 推荐方案：工具函数封装**

把常见查询封装成具名工具：

```python
# 工具清单（覆盖运营80%的查询需求）

@tool
def get_campaign_performance(
    date_range: str,      # "last_7_days" / "last_30_days"
    metric: str,          # "acos" / "spend" / "roas" / "ctr"
    top_n: int = 10
) -> dict:
    """查询campaign的核心指标排行"""
    # 转成 Hive SQL 执行

@tool
def get_keyword_performance(
    campaign_id: str,
    date_range: str,
    filter_acos_above: float = None
) -> dict:
    """查询关键词级别的投放表现"""

@tool
def get_budget_status(
    date: str = "today"
) -> dict:
    """查询预算消耗情况，哪些campaign今天预算不足"""

@tool
def get_asin_performance(
    asin: str,
    date_range: str
) -> dict:
    """查询某个ASIN的广告整体表现"""

@tool
def get_trend_analysis(
    metric: str,
    period: str = "last_30_days"
) -> dict:
    """查询指标趋势，支持对比上期"""
```

**3.2 为什么不直接 Text2SQL**

| | Text2SQL | 工具封装 |
|--|---------|---------|
| 安全性 | 风险高，可能全表扫 | 可控，参数校验 |
| Hive性能 | 无法控制查询复杂度 | 预优化过的SQL |
| 准确率 | 字段名理解容易出错 | 工具描述清晰 |
| 运维成本 | 高 | 低 |

---

**四、混合查询处理（核心场景）**

"我的ACOS很高，应该怎么优化？"——这类问题最有价值，也最复杂。

```
用户问题："我上周ACOS 65%，怎么优化？"
    ↓
意图：hybrid
    ↓
并行执行：
  ├── 知识库检索："ACOS优化策略"
  └── 数据查询：get_keyword_performance(last_7_days, filter_acos_above=50)
    ↓
结果融合 Prompt：
  "以下是用户的实际数据：{data}
   以下是相关知识：{knowledge}
   结合数据给出具体的优化建议，要针对用户实际情况"
    ↓
个性化回答（不是泛泛而谈）
```

---

**五、完整技术栈推荐**

```
组件          推荐选型          理由
──────────────────────────────────────────
文档解析      pymupdf + python-docx   稳定，支持表格
向量化        text-embedding-3-small  性价比最高
向量库        Qdrant（你已有）        直接复用
BM25          BM25Retriever(LangChain) 无需额外部署
LLM           Claude/GPT-4o-mini      运营场景够用
编排          LangGraph               流程可控，易调试
缓存          Redis                   高频查询缓存
```

---

**六、对话上下文管理**

运营经常追问，要记住上下文：

```
用户："上周ACOS最高的campaign是哪个？"
AI："是campaign A，ACOS 78%"
用户："它的关键词情况怎么样？"  ← 要知道指的是campaign A
```

**设计要点：**
- 保留最近 5-10 轮对话
- 关键实体（campaign_id、ASIN、时间范围）在轮次间传递
- 追问时自动补全参数

---

**七、落地优先级建议**

**第一阶段（2-3周）：能用**
- [ ] 文档入库，基础 RAG 跑通
- [ ] 3-5 个核心查询工具封装好
- [ ] 意图路由上线

**第二阶段（2-3周）：好用**
- [ ] 混合检索替换纯向量
- [ ] 混合查询（数据+知识融合回答）
- [ ] 追问上下文管理

**第三阶段（持续迭代）：越来越准**
- [ ] 查询结果缓存
- [ ] 用户反馈收集 → 优化召回
- [ ] 低质量回答识别 & 补充知识库

---

最大的难点其实不是技术，是**工具函数的覆盖度**——运营常问的问题你要提前整理好，工具覆盖越全，AI 能回答的问题就越多。

要不要我帮你出一份**运营常见问题清单**，从里面提炼出需要封装哪些工具函数？