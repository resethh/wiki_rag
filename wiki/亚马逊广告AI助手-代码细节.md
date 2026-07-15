---
title: 亚马逊广告 AI 助手 — LangGraph 代码细节
tags: [project, langgraph, implementation, rag]
sources:
  - raw/rag项目介绍.md
  - wiki/亚马逊广告AI助手-RAG开发技术方案.md
  - wiki/亚马逊广告AI助手-RAG方案.md
  - wiki/亚马逊广告AI助手-RAG增强方案v2.md
updated: 2026-07-15
---

# LangGraph 代码细节

> 记录 LangGraph 编排层的关键设计决策。检索/工具/评估等组件细节见各自文档，本文只关注**图结构、状态流转、节点职责**。

---

## 1. AgentState 状态设计

```python
class AgentState(TypedDict):
    messages: list           # 近 5–10 轮对话历史
    ctx: QueryContext        # 用户上下文（user_id / role / 权限账户）
    intent: str              # 意图分类结果
    constraints: dict        # 从问题中提取的元数据过滤条件
    candidates: list         # 粗召回候选结果
    reranked: list           # 精排后结果
    tool_results: dict       # 工具函数调用结果（数据查询路径）
    strategy_template: dict | None  # 策略执行诊断生成的模板
    answer: str              # 最终生成答案
    citations: list          # 引用溯源（来源文档/策略 ID）
    can_answer: bool         # can_answer 门控判断结果
    retry_count: int         # reflector 重试计数
```

**设计原则**：每个字段对应一个或一组节点的输入/输出，节点之间通过 state 传递数据，不直接调用。

来源：[[亚马逊广告AI助手-RAG开发技术方案]] §6；本会话讨论补充 `can_answer` / `retry_count`。

---

## 2. 图结构总览

```
                          ┌→ knowledge_retriever ─┐
                          │                        │
router ───────────────────┼→ strategy_retriever ───┤→ reranker → can_answer ─┬→ generator
                          │                        │                          │
                          └→ data_query ──────────────────────────────────────┘
                                                                              │
                                                                     不行 → fallback → END
```

**关键设计**：
- **data_query 跳过 reranker**：数据查询是函数调用，返回结构化数据，不存在"候选排序"，走 reranker 没意义。
- **can_answer 门控**：reranker 之后、generator 之前，判断检索结果是否足够回答问题，不够则直接终止或走 reflector 重试。

来源：本会话讨论确定。

---

## 3. 路由机制

### 3.1 意图识别 + 元数据提取合并为一次调用

```python
ROUTER_PROMPT = """
分析用户问题，返回 JSON：

{
  "intent": "knowledge | strategy_qa | strategy_check | data | hybrid | reject",
  "filters": {
    "ad_type": "SP | SB | SD | SBV | null",
    "level": "campaign | adgroup | keyword | targeting | null",
    "action_type": "pause | resume | bid_up | bid_down | negate | null",
    "involve_bid": true | false | null
  },
  "reason": "判断依据"
}

示例：
问："不调整竞价的 SP 策略有哪些"
答：{"intent": "strategy_qa", "filters": {"ad_type": "SP", "involve_bid": false}, "reason": "..."}

问："上周 ACOS 最高的 campaign"
答：{"intent": "data", "filters": {"level": "campaign"}, "reason": "..."}

问：{question}
"""
```

**为什么合并**：router 和 constraint 原来分两个节点（两次 LLM 调用），合并后省一次调用，延迟减半。GPT-4o-mini / Haiku 级别模型处理这个复杂度足够。

```python
def route(state: AgentState):
    result = llm.invoke(ROUTER_PROMPT.format(question=state["messages"][-1]))
    state["intent"] = result["intent"]
    state["constraints"] = result["filters"]   # null 字段后续不加入 filter
    return state
```

### 3.2 条件边分发

```python
graph.set_entry_point("router")

# reject 直接结束，其他走检索
graph.add_conditional_edges("router",
    lambda s: END if s["intent"] == "reject" else s["intent"] + "_path"
)
```

**两种路由原语对比**：

| | conditional_edges | Send |
|---|---|---|
| 适用场景 | **固定路由**（意图类型确定，节点固定） | **动态并行**（子问题数量不固定） |
| 用法 | 返回字符串（目标节点名） | 返回 `Send(节点名, state)` 列表 |
| 本项目用法 | 6 种意图 → 固定几个检索节点 | hybrid / query decomposition 拆子问题 |

**常规意图用 conditional_edges**，只有 hybrid 复杂问题需要 query decomposition 时才用 Send：

```python
from langgraph.types import Send

# 复杂问题拆子问题 → 动态并行
graph.add_conditional_edges("plan",
    lambda s: [
        Send("retriever", {"question": q, "ctx": s["ctx"]})
        for q in s["sub_questions"]   # LLM 拆出来的，数量不固定
    ]
)
```

来源：[[亚马逊广告AI助手-RAG方案]] §9.1；[[亚马逊广告AI助手-RAG增强方案v2]] §4；本会话讨论。

---

## 4. Retriever 节点内部逻辑

```python
def retrieve(state: AgentState):
    intent = state["intent"]
    query = state["messages"][-1]
    # null 字段过滤掉，只保留有效约束
    filters = {k: v for k, v in state["constraints"].items() if v is not None}

    if intent == "knowledge":
        # 知识库：PageIndex / 向量检索
        state["candidates"] = knowledge_retriever.search(query)

    elif intent == "data":
        # 数据查询：工具函数，直接返回结构化数据
        state["tool_results"] = call_data_tools(query)

    elif intent in ("strategy_qa", "strategy_check"):
        # 策略库：混合检索 + Metadata Filter
        state["candidates"] = strategy_retriever.search(query, filter=filters)
        if intent == "strategy_check":
            # 执行诊断还需要查数据验证条件
            state["tool_results"] = call_data_tools(query)

    elif intent == "hybrid":
        # 并行：知识库 + 数据查询
        state["candidates"] = knowledge_retriever.search(query)
        state["tool_results"] = call_data_tools(query)

    return state
```

**Metadata Filter 生效位置**：策略检索时，`filters` 直接作为 SQL WHERE 条件：

```sql
SELECT content FROM strategy_vectors
WHERE ad_type = 'SP'            -- filters.ad_type
  AND involve_bid = false        -- filters.involve_bid
ORDER BY embedding <=> $1        -- 再语义召回
LIMIT 50;
```

来源：[[亚马逊广告AI助手-RAG增强方案v2]] §5.1；本会话讨论。

---

## 5. can_answer 门控

**位置**：reranker 之后、generator 之前。检索结果不够好时提前终止，省一次生成调用。

### 推荐实现：分数阈值为主 + LLM 兜底

```python
LOW_THRESHOLD = 0.15    # 明显不行，直接拒绝
HIGH_THRESHOLD = 0.6    # 明显可以，直接通过

def can_answer(state: AgentState):
    # 检索路径：看 reranker top-1 分数
    if state.get("reranked"):
        top_score = state["reranked"][0]["score"]
        if top_score < LOW_THRESHOLD:
            state["answer"] = "未找到相关信息，建议换个描述或联系人工客服。"
            state["can_answer"] = False
            return state
        if top_score > HIGH_THRESHOLD:
            state["can_answer"] = True
            return state
        # 灰色地带 → LLM 判断

    # 数据路径：看工具是否返回有效数据
    if state.get("tool_results") and not state["tool_results"].get("items"):
        state["answer"] = "未查询到符合条件的数据，请确认查询范围。"
        state["can_answer"] = False
        return state

    # 灰色地带：LLM 判断检索内容是否足够回答
    result = small_llm.invoke(f"""
    根据以下检索内容，能否回答用户的问题？
    问题：{state["messages"][-1]}
    检索内容：{format(state["reranked"][:5])}
    返回 JSON：{{"can_answer": true, "reason": "..."}}
    """)
    state["can_answer"] = result["can_answer"]
    if not result["can_answer"]:
        state["answer"] = f"现有知识库未能覆盖您的问题（{result['reason']}）。建议联系人工客服。"
    return state

# 条件边：能答 → generator；不能答 → reflector 重试或结束
graph.add_conditional_edges("can_answer",
    lambda s:
        "generator"  if s.get("can_answer")
        else "reflector" if s.get("retry_count", 0) < 1
        else END
)
```

**设计思路**：大部分请求被分数直接判定（零额外成本），只有灰色地带才调 LLM。can_answer 不通过时可走 reflector 改写 query 重试一次，避免直接放弃。

来源：本会话讨论确定。

---

## 6. 生成节点统一处理

generator 节点统一消费检索和数据两条路径的结果：

```python
def generate(state: AgentState):
    context = []
    if state.get("reranked"):                    # 检索路径：精排后的结果
        context.extend(state["reranked"])
    if state.get("tool_results"):                # 数据路径：工具返回的结构化数据
        context.extend(state["tool_results"].get("items", []))

    # 后校验：Faithfulness 自检 + 引用溯源 + 不确定拒答
    answer = llm.invoke(GENERATOR_PROMPT.format(
        question=state["messages"][-1],
        context=format(context)
    ))
    state["answer"] = answer["text"]
    state["citations"] = answer["citations"]
    return state
```

---

## 7. 复杂度分层

LangGraph 编排层本身不复杂，复杂度在检索/工具层：

| 层 | 代码量 | 内容 |
|---|---|---|
| **编排层（LangGraph）** | ~100 行 | 节点定义 + 条件边 + state |
| **检索/工具层** | ~80% 代码量 | embedding、BM25、reranker、工具函数、数据库查询、Metadata Filter |
| **评估层** | 独立 | RAGAS + Golden Dataset + 可视化 |

**增量构建原则**：最小 3 节点（router → retriever → generator）即可运行，每个优化是 +1 个节点的加法：

| 阶段 | 节点数 | 新增 |
|---|---|---|
| 最小可用 | 3 | router + retriever + generator |
| 加精排 | 4 | + reranker |
| 加门控 | 5 | + can_answer |
| 加重试 | 6 | + reflector |
| 加查询规划 | 7 | + plan（Send 动态并行） |

来源：本会话讨论确定。

---

## 8. 需求场景

### 8.1 项目定位

面向亚马逊广告运营与交付团队的智能客服机器人，融合知识库问答和数据库查询，降低人工运维压力、提高用户满意度。

### 8.2 两类使用者

| 角色 | 典型问题 | 关注点 |
|---|---|---|
| **运营/客户** | 策略逻辑咨询、效果统计查询、执行细节 | "为什么策略没命中"、"和亚马逊后台数据不一致" |
| **交付经理** | 广告策略理解、交付问题排查 | 新人快速了解广告结构和策略 |

### 8.3 三个核心痛点

1. **策略咨询高频重复**：运营反复问同样的策略逻辑问题，人工回答成本高
2. **数据查询分散**：效果统计需要翻多个页面，希望一句话出结果
3. **策略执行缺诊断**：不知道哪些投放品触发了暂停/调价条件，需要系统主动判定

### 8.4 七类意图场景

| 意图 | 用户会问什么 | 系统做什么 | 数据源 |
| --- | --- | --- | --- |
| **知识型** | "SP 和 SD 广告的区别"、"ACOS 怎么算" | 从知识库检索回答 | 官方文档 + SOP |
| **数据型** | "上周 ACOS 最高的 campaign"、"今天哪些预算不足" | 调工具函数查数据，直接返回结果 | PG 数据库 |
| **策略咨询** | "SP 投放品 ACOS 高怎么处理" | 从策略库召回匹配策略，给出建议 | 策略库（向量+元数据） |
| **策略执行诊断** | "今天有哪些投放品该暂停" | 召回策略 + 查数据 → 判定条件 → 生成策略模板 → 用户确认后执行 | 策略库 + 数据库联合 |
| **混合型** | "我上周 ACOS 65%，怎么优化" | 并行查知识库 + 数据库，融合回答 | 知识库 + 数据库 |
| **操作型（拒绝）** | "帮我暂停这个广告组" | 拒绝直接执行，引导先走诊断流程 | — |
| **追问** | 上轮聊 campaign A → "它的关键词呢" | 上下文补全（自动填 campaign_id），再按上述分类 | 继承上轮上下文 |

### 8.5 两条核心链路

```text
链路 A：问答型（知识/策略/混合）
  问题 → 意图路由 → 检索 → 精排 → 能答判断 → 生成回答（含引用溯源）

链路 B：执行型（策略执行诊断）
  问题 → 意图路由 → 策略召回 + 数据查询 → 条件判定 → 生成策略模板 → 用户确认 → 调 API 执行
```

链路 A 是所有场景的基础，链路 B 是价值链路的终点——从"告诉你答案"升级到"帮你干活"。

来源：[[亚马逊广告AI助手-RAG方案]] §1、§3；`raw/rag项目介绍.md`；本会话讨论。

---

## 9. 场景与图路径映射

| 场景 | 意图 | 走的节点路径 |
|---|---|---|
| "SP 和 SD 的区别" | knowledge | router → knowledge_retriever → reranker → can_answer → generator |
| "上周 ACOS 最高的 campaign" | data | router → data_query → can_answer → generator（跳过 reranker） |
| "不调整竞价的 SP 策略" | strategy_qa | router → strategy_retriever（带 involve_bid=false 过滤）→ reranker → can_answer → generator |
| "今天有哪些投放品该暂停" | strategy_check | router → strategy_retriever + data_query → reranker → can_answer → generator |
| "上周 ACOS 65%，怎么优化" | hybrid | router → knowledge_retriever + data_query → reranker → can_answer → generator |
| "帮我暂停广告组" | reject | router → END（直接拒绝） |

来源：[[亚马逊广告AI助手-RAG方案]] §3；本会话讨论。

---

## 来源索引

- [[亚马逊广告AI助手-RAG方案]] — 意图分类、三源架构、Agentic RAG 能力
- [[亚马逊广告AI助手-RAG增强方案v2]] — 约束解析、Metadata Filter、Cross-Encoder 精排
- [[亚马逊广告AI助手-RAG开发技术方案]] — AgentState 定义、图节点与条件边、工具函数层
- `raw/rag项目介绍.md` — 项目原始介绍
