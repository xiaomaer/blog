# 一个 Agent 有多个 Tool，如何管理调用顺序？

> 一个 Agent 注册了十几个 Tool，并不意味着要把调用顺序全部交给大模型。真正需要设计的是：**谁决定下一步调用什么，谁保证调用合法，以及工具执行后的状态如何驱动下一步。**

## 1. 问题不在“有多少个 Tool”，而在“Tool 之间有没有依赖”

假设一个数据处理 Agent 注册了四个工具：

- `load_source`：读取数据源；
- `parse_data`：解析数据；
- `validate_data`：校验结果；
- `publish_result`：发布结果。

用户说：“读取这份数据，检查无误后发布。”理想路径是：

```mermaid
flowchart LR
    A[load_source] --> B[parse_data]
    B --> C[validate_data]
    C --> D{校验通过?}
    D -- 是 --> E[publish_result]
    D -- 否 --> F[修复或向用户说明]
```

这里讨论的**不是模型一次响应返回多个 Tool Call 时如何并发**，而是一个 Agent 在多轮运行过程中，如何有序地选择并调用不同工具。

如果只在 Prompt 中写“先读取，再解析，最后发布”，模型通常会尝试遵循，但这不是强制执行保证。模型可能跳过步骤、重复调用，或者在失败后仍尝试发布。

## 2. 先区分三个“顺序”

**决策顺序**：LLM 根据用户目标和已知结果，决定下一步需要哪个 Tool。

**执行顺序**：Runtime 实际启动、等待和结束工具调用的先后关系。

**业务依赖顺序**：业务规则规定哪些前置条件必须满足，例如“校验通过才能发布”。

三者不能混为一谈。**模型负责提出动作，Runtime 负责执行动作，业务约束由代码验证。**

## 3. 四种常见编排方式

| 方式 | 谁决定下一步 | 适用场景 | 主要代价 |
|---|---|---|---|
| Prompt 引导 | LLM | 探索、低风险查询 | 无强制顺序保证 |
| 固定工作流 | 代码 | 稳定的业务步骤 | 灵活性较低 |
| 状态机 + Tool Guard | LLM + Runtime | 有明确阶段和前置条件的 Agent | 需要设计状态 |
| DAG / 工作流引擎 | 调度器 | 复杂依赖、长任务、可并行子任务 | 实现与运维成本高 |

多数中等复杂度的自研 Agent，**状态机 + Tool Guard + 多轮 LLM Loop** 是比较均衡的起点。

## 4. 推荐架构：LLM 决策，Runtime 把关

```mermaid
flowchart TD
    U[用户请求] --> R[Agent Runtime]
    R --> S[加载 Session State]
    S --> L[LLM 决定下一步]
    L -->|Tool Call| G[Tool Guard]
    G -->|通过| X[Tool Executor]
    G -->|拒绝| E[结构化错误结果]
    X --> P[持久化 Tool Result 与状态]
    P --> L
    E --> L
    L -->|最终答复| O[响应用户]
```

这五个组件的职责要清晰：

1. **Tool Registry**：记录工具名称、参数 Schema、副作用和允许阶段。
2. **LLM Loop**：把当前状态和可用工具提供给模型，接收下一步动作。
3. **Tool Guard**：检查前置条件、参数、权限与业务约束。
4. **Tool Executor**：执行工具、设置超时、生成标准化结果。
5. **State Store**：持久化阶段、工具结果、版本和执行记录。

## 5. Tool 的依赖如何表达？

不要只写“Tool B 在 Tool A 后面”，更稳妥的是定义**可验证的前置条件**。

例如：

- `parse_data` 要求 `sourceLoaded === true`；
- `validate_data` 要求 `parsedData` 存在；
- `publish_result` 要求 `validation.status === 'passed'`。

这样即使模型尝试跳步，Runtime 也能阻止不合法的动作。

```typescript
interface AgentState {
  phase: 'idle' | 'loaded' | 'parsed' | 'validated' | 'published';
  sourceLoaded: boolean;
  parsedData?: unknown;
  validation?: { status: 'passed' | 'failed' };
  version: number;
}

type ToolName =
  | 'load_source'
  | 'parse_data'
  | 'validate_data'
  | 'publish_result';

function assertCanExecute(tool: ToolName, state: AgentState) {
  switch (tool) {
    case 'parse_data':
      if (!state.sourceLoaded) throw new Error('SOURCE_NOT_LOADED');
      break;
    case 'validate_data':
      if (state.parsedData === undefined) throw new Error('DATA_NOT_PARSED');
      break;
    case 'publish_result':
      if (state.validation?.status !== 'passed') {
        throw new Error('VALIDATION_REQUIRED');
      }
      break;
  }
}
```

## 6. 一个最小可用的多轮 Tool 调用循环

下面的代码展示关键控制点。`model`、`tools`、`store` 是自研 Runtime 需要实现的适配接口；示例不依赖特定 SDK。

```typescript
type ToolCall = {
  id: string;
  name: ToolName;
  args: Record<string, unknown>;
};

type ToolResult = {
  id: string;
  name: ToolName;
  ok: boolean;
  data?: unknown;
  error?: { code: string; message: string };
};

async function runAgent(sessionId: string, userMessage: string) {
  const state = await store.load(sessionId);
  const messages = await store.loadMessages(sessionId);
  messages.push({ role: 'user', content: userMessage });

  for (let step = 0; step < 12; step++) {
    const response = await model.generate({
      messages,
      tools: getAllowedToolSchemas(state),
      stateSummary: summarizeState(state),
    });

    if (response.kind === 'final') {
      await store.saveMessages(sessionId, messages);
      return response.text;
    }

    // 先记录模型的 Tool Call，再记录对应结果。
    messages.push(response.assistantMessage);

    for (const call of response.toolCalls as ToolCall[]) {
      let result: ToolResult;
      try {
        assertCanExecute(call.name, state);
        validateArgs(call.name, call.args);
        result = await executeToolWithPolicy(call, state);
        // 使用工具执行后的权威状态刷新本地快照。
        Object.assign(state, await store.load(sessionId));
      } catch (error) {
        result = {
          id: call.id,
          name: call.name,
          ok: false,
          error: {
            code: 'TOOL_REJECTED',
            message: String(error),
          },
        };
      }
      messages.push(toToolResultMessage(result));
    }
  }

  return '当前任务已达到执行轮次上限，请检查执行记录。';
}
```

**代码边界**：这是便于理解的最小示例。实际项目必须实现每个 Tool Call ID 对应一个结果、事务性状态更新、并发请求控制、超时后的结果核查，以及消息与状态的一致性。`getAllowedToolSchemas` 只是减少错误选择，不能代替 `assertCanExecute`。

## 7. 固定步骤应该让 LLM 调用吗？

不一定。对于每次都必须执行、完全不需要模型判断的操作，建议在进入 LLM Loop 前由 Runtime 执行：

```typescript
async function runRequest(request: Request) {
  const context = await loadContext(request.sessionId);
  await ensureInitialized(context);
  await syncRequiredInputs(context, request);
  return runAgent(request.sessionId, request.message);
}
```

**判断标准**：如果“是否调用”不需要推理，而且“必须先执行”是强业务约束，就不应该只依赖 Prompt。LLM 应重点负责动态决策，例如是否需要查询额外信息、是否需要进一步分析。

## 8. 何时串行，何时并行？

这取决于数据依赖与副作用，而不是工具数量。

- **有依赖**：A 的输出是 B 的输入，应串行；必要时让模型读取 A 的结果后再决定 B 的参数。
- **无依赖只读操作**：可以并行，但需要并发数限制。
- **修改同一状态的写操作**：应通过事务、版本校验或按会话串行化，避免丢失更新。
- **终态操作**：例如发布、提交、付款，应进行独立的业务校验，不可仅凭模型意图执行。

如果模型一次返回多个调用，也不能默认它们有依赖或默认它们相互独立。对无法安全判定依赖关系的调用，宁可分轮执行。

## 9. 如何处理 Tool 调用失败？

工具失败不是简单地“再试一次”。建议按错误类型处理：

| 错误类型 | 处理策略 |
|---|---|
| 前置条件不满足 | 返回结构化错误，引导先执行前置步骤 |
| 参数错误 | 要求模型重新生成参数 |
| 暂时性只读故障 | 有限次数重试 + 指数退避 |
| 写操作超时 | 先核查是否已提交，再决定是否重试 |
| 业务校验失败 | 停止当前动作，要求修复或用户确认 |
| 重复调用 | 利用幂等键或已完成记录返回既有结果 |

对于会产生副作用的 Tool，建议使用 `(sessionId, operationId)` 作为幂等标识，并由持久化层强制唯一。注意：请求超时不意味着操作没有成功。

## 10. 状态持久化与上下文隔离

建议至少区分三层：

| 层级 | 内容 | 生命周期 |
|---|---|---|
| Request Context | 用户输入、当前请求 ID、权限 | 单次请求 |
| Execution Context | 本轮步骤、Tool Call ID、临时结果 | 单次运行 |
| Session State | 当前阶段、业务数据、状态版本 | 跨多轮对话 |

不要依赖 LLM 从聊天历史中推断“上一步是否真的成功”。执行是否完成应以持久化的 Tool Result 和业务状态为准。

跨请求并发写入同一 Session 时，推荐采用乐观锁：

```sql
UPDATE agent_sessions
SET state_json = :next_state,
    version = version + 1
WHERE session_id = :session_id
  AND version = :expected_version;
```

受影响行数为 0 时，表示版本冲突，应重新读取状态并重新判断动作是否仍然有效，而不是盲目覆盖。

## 11. 避免 Agent 陷入无效循环

典型问题包括：重复查询同一个工具、失败后无限重试、反复在两个 Tool 之间切换。

可以加入：

- `maxSteps`：限制每轮 LLM / Tool 循环次数；
- `maxCallsPerTool`：限制同一个工具在同一任务中的调用次数；
- `repeatedCallFingerprint`：识别相同工具与参数的重复调用；
- `noProgressCount`：连续多步没有有效状态变化时停止；
- `deadline`：限制整次任务执行时间。

重复调用并不总是错误，例如轮询状态可能合理。因此，限制规则应按工具类型配置。

## 12. 如何逐步落地？

### 第一阶段：最小可用

实现 Tool Registry、前置条件 Guard、多轮 LLM Loop、步骤上限、结构化 Tool Result。先保证**不会跳过关键依赖**。

### 第二阶段：可靠性

加入持久化状态、幂等键、版本校验、超时处理、重试策略和执行日志。重点解决**重复执行、状态冲突和失败恢复**。

### 第三阶段：效率与复杂工作流

按依赖图调度只读任务，支持有限并行、长任务恢复、人工确认节点。只有当依赖关系复杂到状态机难以维护时，再考虑 DAG 工作流引擎。

## 13. 上线前测试清单

- [ ] 模型跳过前置 Tool 时，Guard 能拒绝执行。
- [ ] 前置 Tool 失败后，不会执行依赖它的写操作。
- [ ] 相同 Tool 与参数重复调用时，不会产生重复副作用。
- [ ] 同一 Session 的并发修改不会丢失更新。
- [ ] 写操作超时后，能够判断是否已经提交。
- [ ] 每个 Tool Call 都有可追踪的结果记录。
- [ ] 达到最大执行步数后，Agent 能安全停止。
- [ ] 用户中断、重试或恢复后，不会破坏业务状态。

## 结语

一个 Agent 有多个 Tool 时，真正需要管理的不是一份写死的调用顺序表，而是**每个工具的调用前提、执行副作用和状态转换**。

可以把设计原则浓缩为一句话：

> **LLM 决定下一步做什么，Runtime 决定能不能做，Tool Executor 负责执行，State Store 记录已经做了什么。**

从 Prompt 约束开始很容易，但要实现可靠的 Agent，关键顺序必须落到代码和持久化状态中。对于多数自研 Agent，先做好 Tool Guard 与状态机，再逐步增加调度能力，比一开始就搭建复杂的工作流引擎更实用。
