# Agent 多工具调用编排：原理、架构与工程落地

> 适用场景：一个 Agent 注册多个 Tool，LLM 在多轮推理中动态选择工具；部分工具存在先后依赖，部分工具可以按需调用。本文不讨论“LLM 单次响应返回多个并行 Tool Call”的调度问题。

## 1. 问题定义

Agent 通常具有工具集合 `T = {t1, t2, ... tn}`。执行用户任务时，LLM 可能先调用工具 A，读取结果后再调用工具 B，随后根据新结果选择 C 或结束。**工具的注册顺序不等于调用顺序；Prompt 中的顺序要求也不等于 Runtime 的强制保证。**

需要解决四类问题：

- **选择**：当前状态下应该调用哪个 Tool？
- **约束**：Tool B 是否必须等待 Tool A 成功？
- **状态**：如何判断前置步骤完成、结果仍有效？
- **可靠性**：如何应对失败、重试、重复调用、会话恢复？

例如通用的信息处理任务：`load_source → parse_data → validate_data → publish_result`。其中 `validate_data` 必须基于 `parse_data` 的产物；但 `get_help` 之类的只读工具可能在任意阶段调用。

## 2. 三种顺序与职责划分

1. **规划顺序**：LLM 根据当前目标决定下一步工具；是建议，不是执行保证。
2. **依赖顺序**：业务规定 B 必须在 A 完成后才能运行；由代码验证。
3. **执行顺序**：Runtime 实际发起调用和提交结果的时序；由执行器控制。

| 组件 | 职责 | 不应承担 |
|---|---|---|
| LLM Planner | 理解意图、选择工具、生成参数 | 权威地认定业务状态已完成 |
| Runtime | 驱动模型-工具-模型循环、设置预算 | 猜测缺失的业务参数 |
| Tool Registry | 描述工具能力、输入 schema 和副作用 | 自行改变流程状态 |
| Tool Guard | 校验阶段、依赖、参数、权限 | 依赖 Prompt 代替校验 |
| Executor | 调用实际工具、记录结果 | 无条件重试非幂等写入 |
| State Store | 持久化进度、版本和执行记录 | 只存聊天历史而不存业务状态 |

## 3. 编排策略及适用条件

### 3.1 纯 LLM 动态选择（ReAct）

```mermaid
flowchart TD
  U[用户请求] --> L[LLM 决定下一步]
  L --> D{需要工具?}
  D -- 是 --> G[Guard 校验]
  G --> E[Executor 执行]
  E --> O[记录观察结果]
  O --> L
  D -- 否 --> R[最终回复]
```

适合探索性、低风险、工具之间无严格依赖的任务。局限：模型可能跳步、重复调用、提前结束。

### 3.2 固定工作流

`A → B → C` 的顺序确定时，在 Runtime 中执行，不让 LLM 决定是否跳过。适合初始化、权限校验、提交等确定性步骤。

### 3.3 混合编排（推荐）

确定性步骤由 Runtime 执行，LLM 仅在允许的工具集合中动态选择；每次调用前通过 Guard 验证依赖。复杂场景再引入状态机或 DAG。

## 4. 推荐架构

```mermaid
flowchart TD
  I[Request] --> C[加载 Session State]
  C --> P[Preflight: 必需的确定性步骤]
  P --> L[LLM Planner]
  L --> S{Tool Call?}
  S -- 否 --> F[回复/等待用户]
  S -- 是 --> G[Tool Guard]
  G -- 拒绝 --> X[结构化错误回传 LLM]
  X --> L
  G -- 通过 --> E[Tool Executor]
  E --> DB[(State Store + Execution Log)]
  DB --> O[Tool Result 回传 LLM]
  O --> L
```

推荐将 Tool Registry、Guard、Executor、State Store 分离，便于测试、审计和更换模型。

## 5. 定义工具元数据

```typescript
interface ToolSpec {
  name: string;
  kind: 'read' | 'write' | 'terminal';
  allowedPhases: string[];
  requires?: string[]; // 已满足的业务事实，不是工具名称列表
  idempotent: boolean;
  timeoutMs: number;
}

const specs: Record<string, ToolSpec> = {
  load_source: {
    name: 'load_source', kind: 'read', allowedPhases: ['START'],
    requires: [], idempotent: true, timeoutMs: 10000,
  },
  parse_data: {
    name: 'parse_data', kind: 'write', allowedPhases: ['LOADED'],
    requires: ['source.loaded'], idempotent: true, timeoutMs: 20000,
  },
  validate_data: {
    name: 'validate_data', kind: 'read', allowedPhases: ['PARSED'],
    requires: ['data.parsed'], idempotent: true, timeoutMs: 10000,
  },
  publish_result: {
    name: 'publish_result', kind: 'terminal', allowedPhases: ['VALIDATED'],
    requires: ['data.validated', 'user.confirmed'],
    idempotent: false, timeoutMs: 15000,
  },
};
```

**不要仅以“某工具曾被调用过”作为依赖已满足的证据**：工具可能失败，结果可能过期。依赖应绑定有效业务事实、结果版本和来源。

## 6. 业务状态与执行状态

```typescript
type Phase = 'START' | 'LOADED' | 'PARSED' | 'VALIDATED' | 'DONE';

interface AgentState {
  sessionId: string;
  phase: Phase;
  facts: Record<string, { version: number; valid: boolean }>;
  version: number; // 乐观并发控制
}

interface TurnExecution {
  turnId: string;
  step: number;
  completedCallIds: string[];
  attempts: Record<string, number>;
}
```

业务状态跨轮持久化；执行状态记录本轮 Tool Call 和重试。不要将两者与 LLM 对话历史混为一谈。

## 7. 最小可用 Guard + Executor（TypeScript）

```typescript
type ToolCall = { id: string; name: string; args: unknown };
type ToolResult = {
  toolCallId: string;
  ok: boolean;
  data?: unknown;
  error?: { code: string; message: string };
};

type ToolHandler = (args: unknown, ctx: { state: AgentState }) => Promise<unknown>;

function guard(call: ToolCall, state: AgentState): void {
  const spec = specs[call.name];
  if (!spec) throw new Error('UNKNOWN_TOOL');
  if (!spec.allowedPhases.includes(state.phase)) throw new Error('INVALID_PHASE');
  for (const key of spec.requires ?? []) {
    if (!state.facts[key]?.valid) throw new Error(`MISSING_DEPENDENCY:${key}`);
  }
  // 生产环境还必须进行 args schema、资源权限及版本校验
}

async function executeTool(
  call: ToolCall,
  state: AgentState,
  handlers: Record<string, ToolHandler>,
): Promise<ToolResult> {
  try {
    guard(call, state);
    const handler = handlers[call.name];
    if (!handler) throw new Error('HANDLER_NOT_FOUND');
    const data = await handler(call.args, { state });
    return { toolCallId: call.id, ok: true, data };
  } catch (e) {
    return {
      toolCallId: call.id, ok: false,
      error: { code: 'TOOL_REJECTED_OR_FAILED', message: String(e) },
    };
  }
}
```

此代码展示调用边界；**状态提交、schema 校验、权限控制、持久化、超时取消和幂等记录必须由真实基础设施补齐**，不可将它视为可直接上线的完整实现。

## 8. 多轮 Agent Loop：如何决定下一工具

```typescript
async function runAgent(input: string, sessionId: string) {
  const state = await stateStore.load(sessionId);
  await runPreflight(state); // 固定且必须执行的步骤
  const messages = await buildMessages(input, state);

  for (let step = 0; step < 12; step++) {
    const allowed = filterToolsByPhase(specs, state.phase);
    const reply = await llm.generate({ messages, tools: allowed });
    messages.push(reply.assistantMessage);

    if (reply.toolCalls.length === 0) {
      return reply.text; // 还应验证是否允许结束
    }

    for (const call of reply.toolCalls) {
      const result = await executeTool(call, state, handlers);
      messages.push(toToolResultMessage(result));
      // 权威状态由工具事务提交后重新读取
      Object.assign(state, await stateStore.load(sessionId));
    }
  }
  throw new Error('STEP_BUDGET_EXCEEDED');
}
```

此处为了说明**跨轮工具选择**，示例将每轮产生的调用顺序执行；并非建议把多个工具调用自动推断为存在依赖。真实 Runtime 必须为每个模型发出的 Tool Call 返回对应结果，并在必要时拒绝缺少前置条件的调用。

### 工具选择机制

- Prompt 描述任务目标、工具能力与策略，不承担最终校验。
- Runtime 按当前阶段过滤可用工具，降低无效选择空间。
- Tool Guard 在执行前再次检查，防止过期状态和绕过。
- Tool Result 向模型返回结构化状态（成功、失败、下一步可做什么）。
- 每轮限制最大步骤、Token、耗时及重复调用次数，避免无限循环。

## 9. 依赖管理：从阶段到 DAG

**阶段状态机**适合线性流程或少量分支；**DAG** 适合多个动态任务之间存在复杂依赖；**ReAct** 适合不确定下一步的探索。

```mermaid
flowchart LR
  A[读取输入] --> B[解析结构]
  A --> C[加载元数据]
  B --> D[综合校验]
  C --> D
  D --> E[生成输出]
```

对于 DAG，任务节点应包含 `id / dependsOn / status / resultVersion`；只有所有依赖节点成功且结果有效，节点才可进入 ready 队列。不要因为节点“已启动”就视为依赖满足。

## 10. 失败、重试、幂等与恢复

| 风险 | 建议处理 |
|---|---|
| 前置依赖未满足 | Guard 拒绝，返回机器可读错误码 |
| 工具参数错误 | Schema 验证，要求 LLM 修正参数 |
| 只读工具超时 | 有限重试 + 指数退避 + 抖动 |
| 写工具响应超时 | 查询幂等记录或执行状态，禁止盲目重试 |
| 同一工具重复调用 | 对相同输入设置去重/缓存策略，注意有效期 |
| 多请求并发修改状态 | 乐观锁（version/CAS）或会话级写队列 |
| Agent 中途断线 | 持久化 checkpoint 和调用日志，恢复未完成步骤 |
| LLM 循环调用同一工具 | 重复检测、步骤预算、强制结束或人工介入 |
| 发布/删除等高风险操作 | 显式用户确认、权限校验、审计日志 |

注意：`Promise.race` 实现的超时仅停止等待，不一定终止底层操作；需要 AbortSignal 或工具自身支持取消。跨进程互斥不能只依赖内存锁。

## 11. Prompt 应该写什么，不应该写什么

适合写在 Prompt 中：

- 每个 Tool 的业务用途及选择原则。
- 需要先观察结果再决定下一步的推理策略。
- 失败后如何向用户解释、是否允许替代方案。
- 不确定时何时向用户询问。

必须放在代码中的约束：

- 必须先初始化再读取状态。
- 权限与参数合法性。
- 必须完成 A 才能执行 B。
- 用户确认后才能提交。
- 并发修改、事务、版本与幂等性。

## 12. 可观测性

每次工具调用至少记录：`sessionId、turnId、toolCallId、toolName、phase、inputHash、startedAt、durationMs、status、errorCode、stateVersionBefore/After`。敏感参数应脱敏，不要无差别记录用户原始数据。

建议监控：工具调用成功率、P95 耗时、依赖拒绝率、平均每轮工具次数、重复调用率、Agent 任务完成率和每任务成本。

## 13. 测试清单

- [ ] 模型跳过必需前置工具时被拒绝。
- [ ] 前置工具失败时，下游工具无法执行。
- [ ] 工具成功但结果过期时，依赖校验不通过。
- [ ] 模型多轮调用 A→B→C 能正确推进状态。
- [ ] 工具参数错误时返回结构化错误，模型可修正。
- [ ] 两个请求同时修改同一 session 不会丢失更新。
- [ ] 写操作超时后不会重复提交。
- [ ] 模型重复调用同一工具受到预算约束。
- [ ] 断线恢复不会重复执行已提交的写操作。
- [ ] 终止操作需要有效用户确认。

## 14. 分阶段落地路线

**阶段一：最小可用**：统一 Tool Registry、固定 Preflight、Agent Loop、Guard、步骤预算和结构化 Tool Result。

**阶段二：业务可靠性**：持久化状态机、状态版本、写操作幂等、错误分类、日志和重试策略。

**阶段三：复杂编排**：根据实际复杂度引入 DAG、任务队列、并发限流、分布式恢复和可视化追踪。

## 15. 总结

> **LLM 决定“下一步想调用什么”；Runtime 决定“现在允许调用什么”；Guard 保证“前置条件真的满足”；State Store 记录“已经可靠完成什么”。**

对于大多数具有多个 Tool 的自研 Agent，优先采用 **多轮 Tool Calling + Runtime Preflight + Phase State Machine + Tool Guard + 持久化状态**。只有当任务依赖图真正复杂时，再引入 DAG 调度器。
