

**租户之间的数据关系是？**

1. **团队隔离** — 同一租户内部还有子账号权限（比如账号A的运营只能看账号A的广告数据）


我直接设计**在 RAG/Agent 查询链路里如何正确使用已有权限体系**，而不是重新建权限。

---

**核心问题**

```
用户通过 AI 助手查询数据
    ↓
AI 助手调用工具函数查 PG
    ↓
❌ 风险：工具函数用的是服务账号，绕过了用户权限
```

所以关键是：**每次查询都要带上当前用户的身份，让 PG 的权限生效**。

---

**一、身份透传设计**

**方案：连接时 set role + RLS**

```python
# 每个 AI 查询请求的上下文
class QueryContext:
    tenant_id: str      # 租户ID
    user_id: str        # 用户ID
    role: str           # 用户角色（admin/operator/viewer）
    allowed_scope: list # 允许访问的 account_id 列表
```

```python
# 工具函数基类，所有查询工具继承这个
class BaseQueryTool:
    def get_connection(self, ctx: QueryContext):
        conn = pg_pool.getconn()

        # 关键：切换到用户角色，让 RLS 生效
        conn.execute(f"SET LOCAL role = {ctx.role}")

        # 传递用户身份给 RLS 策略
        conn.execute(
            "SELECT set_config('app.current_user_id', %s, true)",
            [ctx.user_id]
        )
        conn.execute(
            "SELECT set_config('app.tenant_id', %s, true)",
            [ctx.tenant_id]
        )
        return conn
```

---

**二、PG RLS 策略设计**

```sql
-- 广告数据表
ALTER TABLE ad_campaigns ENABLE ROW LEVEL SECURITY;

-- 运营只能看被分配的 account
CREATE POLICY campaign_isolation ON ad_campaigns
    USING (
        account_id = ANY(
            SELECT unnest(allowed_accounts)
            FROM user_permissions
            WHERE user_id = current_setting('app.current_user_id')::uuid
            AND tenant_id = current_setting('app.tenant_id')::uuid
        )
    );

-- 管理员看租户内全部数据
CREATE POLICY admin_full_access ON ad_campaigns
    USING (
        current_setting('app.current_user_id') IN (
            SELECT user_id::text FROM tenant_admins
            WHERE tenant_id = current_setting('app.tenant_id')::uuid
        )
    );
```

这样**工具函数不需要任何改动**，PG 自动过滤数据。

---

**三、工具函数实现**

```python
@tool
def get_campaign_performance(
    ctx: QueryContext,          # 每个工具必须带 ctx
    date_range: str,
    metric: str,
    top_n: int = 10
) -> dict:
    """查询campaign核心指标"""

    with get_connection(ctx) as conn:
        # SQL 不需要写任何 WHERE tenant_id = xxx
        # RLS 自动处理隔离
        result = conn.execute("""
            SELECT
                campaign_id,
                campaign_name,
                SUM(spend) as spend,
                SUM(orders) as orders,
                CASE WHEN SUM(orders) > 0
                     THEN SUM(spend)/SUM(orders)
                     ELSE NULL
                END as acos
            FROM ad_performance
            WHERE date >= %(start_date)s
            GROUP BY campaign_id, campaign_name
            ORDER BY %(metric)s DESC
            LIMIT %(top_n)s
        """, {
            "start_date": parse_date_range(date_range),
            "metric": metric,
            "top_n": top_n
        })

        return format_result(result)
```

---

**四、Agent 层身份注入**

```python
# LangGraph 节点，每次调用工具前自动注入 ctx
class AdAgentGraph:
    def __init__(self, user_token: str):
        # 从 token 解析用户身份
        self.ctx = resolve_context(user_token)

    def build_graph(self):
        graph = StateGraph(AgentState)

        # 所有工具绑定当前用户 ctx
        tools = [
            get_campaign_performance.bind(ctx=self.ctx),
            get_keyword_performance.bind(ctx=self.ctx),
            check_strategy_triggers.bind(ctx=self.ctx),
        ]

        graph.add_node("agent", self._agent_node)
        graph.add_node("tools", ToolNode(tools))
        # ... 其他节点

        return graph.compile()
```

---

**五、策略库的隔离**

策略也要隔离，运营 A 的策略不能被运营 B 看到：

```sql
-- 策略表 RLS
ALTER TABLE strategies ENABLE ROW LEVEL SECURITY;

CREATE POLICY strategy_isolation ON strategies
    USING (
        -- 平台内置策略：所有人可见
        is_system = true
        OR
        -- 租户级策略：本租户可见
        (tenant_id = current_setting('app.tenant_id')::uuid
         AND owner_scope = 'tenant')
        OR
        -- 个人策略：本人可见
        (created_by = current_setting('app.current_user_id')::uuid
         AND owner_scope = 'personal')