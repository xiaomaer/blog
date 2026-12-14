# Text-to-SQL 技术详解：从自然语言查询到 AI Agent 工程化落地

> 关键词：Text-to-SQL、LLM、Schema Linking、Schema RAG、AI Agent、PostgreSQL、TypeScript

## 一、Text-to-SQL 是什么？

Text-to-SQL（自然语言转 SQL）是一种将自然语言问题转换为结构化查询语言（SQL）的技术。用户无需掌握表结构和 SQL 语法，也能用自然语言查询数据库。

例如，用户提问：

> 查询最近 30 天已支付订单的总销售额。

模型在理解业务指标和数据库结构后，可能生成：

```sql
SELECT COALESCE(SUM(amount), 0) AS total_sales
FROM orders
WHERE status = 'paid'
  AND paid_at >= CURRENT_TIMESTAMP - INTERVAL '30 days';
```

需要注意，“最近 30 天”“销售额”“已支付”等概念都需要明确业务定义：例如销售额是否扣除退款、使用支付时间还是创建时间。Text-to-SQL 的难点不只是 SQL 语法，而是正确理解业务语义。

## 二、核心工作流程

```mermaid
flowchart TD
    A[用户自然语言问题] --> B[意图识别与业务语义解析]
    B --> C[检索相关 Schema 与指标定义]
    C --> D[LLM 生成 SQL]
    D --> E{SQL 语法、权限与成本校验}
    E -->|不通过| F[拒绝或受控修复]
    F --> D
    E -->|通过| G[只读数据库执行]
    G --> H[结构化查询结果]
    H --> I[自然语言总结或图表]
```

### 2.1 意图理解

将“上个月卖得最好的商品”解析为时间范围、销量或销售额指标、商品维度、排序和 Top N 等约束。对歧义指标应先澄清或使用已确认的业务口径。

### 2.2 Schema Linking

将用户表达映射到真实表、字段和关联关系。例如“商品名称”可能对应 `products.name`，“订单收入”可能需要关联 `orders` 与 `order_items`。模型必须知道字段类型、主外键、枚举值和指标计算规则。

### 2.3 SQL 生成

根据检索到的 Schema、数据库方言、业务约束及示例 SQL 生成候选查询。提示词应明确只输出受限查询，不应依赖提示词实现权限控制。

### 2.4 SQL 校验与执行

使用 SQL Parser/AST 检查语句类型、表和列白名单、租户范围及危险操作；使用数据库只读角色、行级安全策略、超时和资源限制作为最终防线。

### 2.5 结果解释

将结构化结果转成文字、表格或图表，并说明时间范围、指标口径、空结果与可能的限制。结果解释应基于实际查询结果，不能编造数据。

## 三、Text-to-SQL 与 RAG 的区别

| 维度 | Text-to-SQL | RAG |
| --- | --- | --- |
| 目标 | 从结构化数据获取准确查询结果 | 从知识源检索证据辅助回答 |
| 常见数据源 | PostgreSQL、MySQL、数仓 | 文档、网页、知识库 |
| 关键机制 | Schema Linking、SQL 生成与执行 | Chunking、Embedding、Retrieval |
| 擅长问题 | 统计、聚合、筛选、关联分析 | 解释、总结、知识问答 |
| 主要风险 | 错误业务口径、越权查询、昂贵 SQL | 检索遗漏、上下文误用、幻觉 |

两者并非互斥：**Schema RAG** 可以先检索相关的表定义、字段说明、业务指标和经过审核的 SQL 示例，再由模型生成 SQL。这通常比把全库 Schema 一次性塞进上下文更容易扩展。

## 四、面向生产环境的技术架构

```mermaid
flowchart TD
    UI[React / Next.js 对话界面] --> API[Agent API / Runtime]
    API --> ROUTER[意图路由与权限上下文]
    ROUTER --> RETRIEVER[Schema RAG 检索]
    RETRIEVER --> META[(元数据 / pgvector)]
    ROUTER --> GEN[SQL Generator]
    RETRIEVER --> GEN
    GEN --> VALIDATOR[AST / 权限 / 成本校验]
    VALIDATOR --> EXEC[受控 SQL Executor]
    EXEC --> DB[(PostgreSQL 只读连接)]
    EXEC --> FORMAT[结果解释 / 图表配置]
    FORMAT --> UI
```

### 4.1 元数据层

建议维护：表与字段描述、外键关系、业务指标定义、枚举含义、允许查询的实体、示例问法及审核后的 SQL。元数据需要版本管理，并与真实数据库结构同步。

### 4.2 Schema RAG 层

可将表描述、字段说明和业务指标文本生成 Embedding，存入 pgvector。根据问题检索相关 Schema，并补充关联表、主外键、字段类型及权限过滤后的元数据。向量相似度只是候选召回手段，不代表查询一定正确。

### 4.3 SQL 生成层

生成提示词应包含：数据库方言、可用表字段、业务口径、查询约束、用户问题和明确的输出格式。模型可以输出结构化对象，例如 `{ "sql": "...", "assumptions": [] }`，以便校验与审计。

### 4.4 安全执行层

执行器必须独立于 LLM：即使模型输出了危险 SQL，也不能绕过权限控制。建议设置独立只读账号、行级权限、最大执行时间、最大返回行数、并发与资源限制，以及查询日志。

## 五、TypeScript + PostgreSQL 实现示例

以下示例展示模块边界，**并非可直接上线的完整实现**。`generateSql`、`validateSqlAst`、`getAllowedSchema` 等需要由具体模型 SDK、SQL Parser 和授权系统实现。

```ts
import { Pool } from 'pg';

const pool = new Pool({
  connectionString: process.env.READ_ONLY_DATABASE_URL,
  max: 5,
});

type QueryContext = {
  userId: string;
  tenantId: string;
};

type SqlPlan = {
  sql: string;
  assumptions: string[];
};

async function queryByNaturalLanguage(
  question: string,
  context: QueryContext,
) {
  // 1. 从授权元数据中获取与问题相关的 Schema
  const schema = await getAllowedSchema(question, context);

  // 2. LLM 生成候选 SQL（仅使用授权 Schema）
  const plan: SqlPlan = await generateSql({ question, schema });

  // 3. AST 校验：只允许单条 SELECT；检查表、列、函数及租户策略
  // 具体规则依数据库方言和权限模型实现
  await validateSqlAst(plan.sql, { schema, context });

  // 4. 在只读事务中执行；连接使用数据库侧最小权限
  const client = await pool.connect();
  try {
    await client.query('BEGIN READ ONLY');
    await client.query("SET LOCAL statement_timeout = '3000ms'");
    // 租户隔离必须由可信服务端设置，并由 RLS / 授权机制强制执行
    await client.query('SELECT set_config($1, $2, true)', [
      'app.tenant_id', context.tenantId,
    ]);
    const result = await client.query(plan.sql);
    await client.query('COMMIT');
    return { rows: result.rows.slice(0, 100), assumptions: plan.assumptions };
  } catch (error) {
    await client.query('ROLLBACK');
    throw error;
  } finally {
    client.release();
  }
}
```

**重要限制：** 上述 `slice(0, 100)` 只限制返回给调用方的数据量，不限制数据库扫描、计算或传输的成本。生产环境还需要在 SQL 级别实施行数上限与查询成本控制。对于复杂查询，可先用 `EXPLAIN` 估算成本，但估算也不能替代数据库权限与资源隔离。租户隔离不能仅靠 Prompt 或模型生成的 `WHERE tenant_id = ...`。

## 六、如何作为 AI Agent 的 Tool

可以将查询能力封装为 `query_business_data` Tool，输入是自然语言问题，输出包含查询结果、业务口径和可选的 SQL 审计信息。

```ts
const queryBusinessDataTool = {
  name: 'query_business_data',
  description: '查询当前用户有权限访问的业务统计数据',
  async execute(input: { question: string }, context: QueryContext) {
    return queryByNaturalLanguage(input.question, context);
  },
};
```

Agent 负责判断何时调用 Tool、如何澄清问题以及如何解释结果；Tool 的服务端实现负责权限、SQL 校验、执行和审计。**不要让 Agent 直接拥有任意数据库执行权限。**

对于多轮对话，例如“这个月销售额是多少？”之后追问“那上个月呢？”，需要维护已确认的指标、时间粒度、筛选条件和用户权限。历史上下文可以帮助补全意图，但不能覆盖当前授权状态。

## 七、工程化难点与解决思路

| 难点 | 典型表现 | 解决思路 |
| --- | --- | --- |
| Schema 规模大 | 上百张表、上下文过长 | Schema RAG、领域路由、关系扩展 |
| 业务口径模糊 | “收入”含税、退款口径不明 | 语义层、指标字典、澄清机制 |
| 多表 JOIN | 关系错误导致重复计数 | 外键图、审核 SQL 模板、结果校验 |
| SQL 幻觉 | 生成不存在的字段 | AST 校验、Schema 白名单、受控重试 |
| 权限隔离 | 跨租户数据泄露 | 数据库 RLS、最小权限、服务端身份绑定 |
| 查询成本 | 全表扫描、复杂聚合 | 超时、资源隔离、成本检查、限流 |
| 多轮状态 | 省略条件导致误查询 | 显式对话状态、指标与过滤条件继承 |
| 可观测性 | 失败难定位 | 记录问题、Schema 版本、SQL、耗时、错误类型 |

## 八、效果评估与测试

不要只看 SQL 能否执行。建议建立覆盖简单筛选、复杂 JOIN、聚合、时间计算、模糊业务口径、越权请求及恶意输入的评测集。

常见指标包括：

- **Execution Accuracy**：执行结果是否与标准答案一致。
- **SQL Validity Rate**：SQL 能否通过语法与 Schema 校验。
- **Business Semantic Accuracy**：指标口径、过滤条件、关联关系是否正确。
- **Authorization Safety**：越权请求是否被可靠拒绝。
- **Latency / Cost**：端到端响应时间、Token 消耗及数据库资源成本。

注意：可执行 SQL 不等于正确 SQL；不同 SQL 也可能产生相同结果。因此应结合结果评测、业务规则检查和人工审核。

## 九、适用场景与不适用场景

**适用场景**：智能 BI、企业经营分析、SaaS 自助报表、内部数据助手、Agent 结构化数据查询。

**谨慎使用的场景**：高敏感数据、复杂财务口径、权限模型不清晰的多租户系统、缺少元数据治理的历史数据库。对于高度标准化的核心指标，优先考虑调用经过审核的指标 API 或参数化查询，而不是每次动态生成任意 SQL。

## 十、实践路线建议

1. **MVP**：选择少量只读表，建立字段描述和固定测试问题，生成 SQL 并进行人工核验。
2. **可控查询**：引入 AST 校验、白名单、数据库只读角色、超时和审计。
3. **业务语义层**：沉淀指标口径、关联关系和审核后的查询模板。
4. **Schema RAG**：当表规模增大时，利用 Embedding + pgvector 检索相关元数据。
5. **Agent 集成**：封装 Tool，支持多轮上下文、澄清与结果解释。
6. **持续评估**：使用真实业务问题构建回归集，监控准确率、安全性和性能。

## 十一、总结

Text-to-SQL 的价值不是“让大模型写 SQL”，而是让业务用户通过自然语言安全、准确地访问结构化数据。真正可落地的系统通常需要 **业务语义层 + Schema 检索 + LLM SQL 生成 + 独立校验 + 受控执行 + 持续评估**。

在 AI Agent 架构中，Text-to-SQL 最适合作为受约束的业务数据查询 Tool。结合 Schema RAG、PostgreSQL 和 pgvector，可以提升大规模数据库场景中的 Schema 召回效率；但正确性、安全性和权限边界仍必须由确定性的工程机制保证。
