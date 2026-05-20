这个场景很清晰，你的策略本质上是**规则引擎 + 数据触发**，知识库不只是存文档，而是存**结构化的策略**。

这跟普通 RAG 有本大差别，让我重新设计。

---

**重新理解你的场景**

```
普通知识库 RAG：
  "SP广告怎么优化？" → 检索文档 → 回答

你的场景：
  "我哪些推广品该暂停了？"
  → 检索策略（SP广告/投放品/ACOS连续3天不出单/暂停）
  → 查数据（哪些推广品满足条件）
  → 执行或建议动作
```

---

**一、策略数据模型设计**

先把策略结构化存起来：

```json
{
  "strategy_id": "SP_001",
  "name": "SP投放品低效暂停策略",

  "object": {
    "ad_type": "SP",           // 广告类型
    "level": "targeting",      // 层级：campaign/adgroup/targeting/keyword
    "targeting_type": "product" // 投放品
  },

  "labels": ["低效", "暂停候选", "ACOS优化"],

  "conditions": [
    {
      "metric": "acos",
      "operator": "lt",        // 低于
      "value": "category_avg", // 类目平均
      "window": null
    },
    {
      "metric": "orders",
      "operator": "eq",
      "value": 0,
      "window": "3d",          // 连续3天
      "continuous": true
    }
  ],
  "condition_logic": "AND",

  "action": {
    "type": "pause",           // 暂停
    "target": "targeting",
    "notify": true
  },

  "priority": 2,
  "status": "active"
}
```

---

**二、整体架构**

```
用户问题
    ↓
意图识别
    ↓
┌─────────────────────────────────────┐
│  三类意图                            │
│                                     │
│  策略咨询          数据查询    策略执行诊断  │
│ "这个策略怎么用"  "昨天花了多少" "哪些该暂停" │
│      ↓               ↓           ↓    │
│  策略知识库       Hive工具    策略+数据联合  │
└─────────────────────────────────────┘
    ↓
回答 / 建议动作 / 执行确认
```

---

**三、策略知识库设计**

策略要**双轨存储**：

**轨道1：结构化存储（执行用）**

```
PostgreSQL / MySQL
策略表 strategy
  - strategy_id
  - object_type
  - labels[]
  - conditions JSON
  - action JSON
  - status
```

**轨道2：向量化存储（检索用）**

把策略转成自然语言描述再向量化：

```python
def strategy_to_text(strategy):
    return f"""
    策略名称：{strategy['name']}
    适用对象：{strategy['object']['ad_type']} 广告的 {strategy['object']['level']}
    标签：{', '.join(strategy['labels'])}
    触发条件：{format_conditions(strategy['conditions'])}
    执行动作：{strategy['action']['type']}
    """

# 存入 Qdrant，metadata 带上 strategy_id
```

这样用户问"SP广告投放品效果差怎么处理"，能语义召回对应策略。

---

**四、核心查询工具扩展**

在之前工具基础上，增加策略相关工具：

```python
@tool
def check_strategy_triggers(
    strategy_id: str,
    date: str = "today"
) -> dict:
    """
    检查某条策略今天有哪些对象触发了条件
    返回：触发的 targeting/keyword 列表 + 指标数据
    """

@tool
def get_targeting_metrics_window(
    targeting_ids: list,
    window_days: int,
    metrics: list  # ["acos", "orders", "spend"]
) -> dict:
    """
    查询投放品在时间窗口内的连续指标
    用于判断"连续N天"类条件
    """

@tool
def get_category_avg_acos(
    category_id: str,
    date_range: str
) -> float:
    """
    获取类目平均ACOS基准值
    """

@tool
def get_all_triggered_strategies(
    date: str = "today"
) -> list:
    """
    扫描所有active策略，返回今天所有触发情况
    运营早上看一眼全局
    """
```

---

**五、策略执行诊断流程（最核心场景）**

用户问："今天有哪些投放品需要暂停？"

```
1. 意图识别 → 策略执行诊断

2. 召回相关策略
   向量检索"暂停投放品"
   → 命中 SP_001（投放品低效暂停策略）

3. 提取策略条件
   条件1: acos < category_avg
   条件2: 连续3天 orders = 0

4. 并行查数据
   ├── get_category_avg_acos(category)
   └── get_targeting_metrics_window(all_sp_targetings, 3d)

5. 条件评估
   遍历所有投放品，判断是否同时满足两个条件

6. 生成建议
   "以下3个投放品满足暂停条件：
    - ASIN B001：ACOS 78%（类目均值45%），连续4天0单
    - ASIN B002：ACOS 82%，连续3天0单
    建议暂停，是否确认？"

7. 等待用户确认 → 调用执行接口（或标记待处理）
```

---

**六、策略问答场景**

用户问："SP广告投放品ACOS高应该怎么处理？"

```
1. 意图 → 策略咨询

2. 向量检索策略库
   命中多条策略：
   - SP_001（暂停策略）
   - SP_002（降价策略：ACOS>阈值则降竞价）
   - SP_003（否定策略：加否定关键词）

3. 结合回答
   "针对SP投放品ACOS高，我们有以下策略：
    1. 如果连续3天0单 → 直接暂停（SP_001）
    2. 如果有出单但ACOS>目标 → 降低竞价（SP_002）
    3. 如果是关键词带来的无效流量 → 加否定（SP_003）

    你想看哪个策略的具体触发情况？"
```

---

**七、策略标签体系建议**

标签是检索和分类的关键，建议分层设计：

```
一级标签（广告类型）：SP / SB / SD / SBV

二级标签（层级）：campaign / adgroup / keyword / targeting

三级标签（动作方向）：暂停 / 恢复 / 提价 / 降价 / 否定 / 扩量

四级标签（触发信号）：低ACOS / 高ACOS / 无出单 / 高曝光低点击
                      预算不足 / 排名下降 / 搜索词异常
```

用户问"哪些策略会暂停广告"，直接按标签过滤，精准度远高于纯向量。

---

**八、技术架构总结**

```
层级          组件                    职责
─────────────────────────────────────────────────