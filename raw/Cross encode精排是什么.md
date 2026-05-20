---

**核心原理**

先理解两种 Encoder 的区别：

**Bi-Encoder（向量检索用的）**
```
Query  → Encoder → 向量Q
Doc    → Encoder → 向量D
相似度 = cos(Q, D)   ← 两个向量独立计算，再比较
```

**Cross-Encoder（精排用的）**
```
[Query + Doc] → Encoder → 直接输出相关性分数
```

关键差异：**Query 和 Doc 拼在一起同时输入**，模型能看到两者的完整交互，理解更深。

---

**为什么精排更准**

```
Bi-Encoder：
"不调整竞价的策略" → 向量A
"调整竞价策略"     → 向量B
cos(A,B) = 0.87   ← 向量空间里很近，区分不了

Cross-Encoder：
["不调整竞价的策略" + "调整竞价策略文档"] → 0.12  ← 直接判断：不相关
["不调整竞价的策略" + "暂停低效广告文档"] → 0.91  ← 直接判断：相关
```

Cross-Encoder **能理解否定、转折、细微语义差异**，Bi-Encoder 做不到。

---

**为什么不直接用 Cross-Encoder 检索**

**速度问题：**

```
向量检索：
Query向量 vs 100万个Doc向量 → ANN近邻搜索 → 毫秒级

Cross-Encoder：
Query+Doc1 → 推理一次
Query+Doc2 → 推理一次
...
Query+Doc100万 → 推理100万次 → 不可接受
```

所以标准做法是**两阶段**：

```
第一阶段：Bi-Encoder 粗召回（快，召回 Top-50）
     ↓
第二阶段：Cross-Encoder 精排（准，对50条重新打分取 Top-5）
     ↓
送给 LLM 生成答案
```

---

**常用模型**

- 模型: `bge-reranker-v2-m3`
  特点: 中文效果好，推荐首选
- 模型: `bge-reranker-large`
  特点: 精度高，适合生产
- 模型: `Cohere Rerank 3`
  特点: API直接调用，无需自部署
- 模型: `ms-marco-MiniLM`
  特点: 轻量快速，英文场景

---

**用在你的广告系统里**

```
用户问："不调整竞价的策略有哪些"
    ↓
混合检索召回 Top-50（可能混入竞价策略）
    ↓
Cross-Encoder 对每条打分：
  "暂停低效广告策略"    → 0.92 ✅
  "否定无效关键词策略"  → 0.88 ✅
  "动态竞价调整策略"    → 0.11 ❌ 被过滤
    ↓
取 Top-5 送 LLM
```

配合上之前说的 **Metadata Filter**，基本能彻底解决"竞价/非竞价"混淆问题。

---

简单说：**向量检索负责快速海选，Cross-Encoder 负责精准筛选**，是互补关系。