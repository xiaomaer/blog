# LangChain vs OpenAI Agents SDK

这两个框架都可以用来开发 AI Agent，而且在功能上存在大量重叠。

**如果你正在从前端开发转向 AI Agent 开发，我建议优先学习 OpenAI Agents SDK，再学习 LangChain 和 LangGraph。**

OpenAI Agents SDK 的核心抽象相对精简，更容易理解 Agent 的运行机制。LangChain 的组件生态更丰富，适合构建需要多种模型、知识库和复杂业务流程的 AI 应用。

以下主要基于 **JavaScript / TypeScript 技术栈**进行比较。

## 一、核心区别

| 对比维度 | LangChain | OpenAI Agents SDK |
|---|---|---|
| 开发团队 | LangChain | OpenAI |
| 核心定位 | 通用 AI 应用及 Agent 开发框架 | 轻量级 Agent 开发框架 |
| 设计理念 | 模块化、组件化、可组合 | 少量核心抽象、代码驱动 |
| 学习成本 | 相对较高 | 相对较低 |
| 支持语言 | Python、JS/TS | Python、JS/TS |
| 多模型支持 | 丰富的模型集成生态 | 原生支持 OpenAI，可适配其他模型 |
| Tool Calling | 支持 | 支持 |
| Agent Loop | 内置 | 内置 |
| Multi-Agent | 支持，可结合 LangGraph | 原生支持 |
| RAG | 组件生态丰富 | 托管文件检索、外接检索工具 |
| Memory | State、Checkpointer、Store | Sessions、上下文管理 |
| 结构化输出 | 支持 | 支持 |
| Guardrails | 中间件等机制 | 内置 Guardrails |
| 人工审批 | 支持 | 支持 |
| MCP | 支持 | 支持 |
| 工作流编排 | LangGraph | 普通代码、Agent 组合 |
| 状态持久化 | LangGraph Checkpointer | Sessions、RunState 等机制 |
| 可观测性 | LangSmith 等 | 内置 Tracing |
| 实时语音 Agent | 可通过相关集成实现 | 原生 Realtime Agents |
| 扩展生态 | 丰富 | 集中于 Agent 核心能力 |
| 适合场景 | 多模型、RAG、复杂工作流 | 快速构建 Agent、多智能体协作 |

两者都具备完整的 Agent 开发能力。[LangChain 官方文档](https://docs.langchain.com/oss/javascript/langchain/overview)也将 `createAgent` 定位为可配置的 Agent Harness。另见 [OpenAI Agents SDK 官方仓库](https://github.com/openai/openai-agents-js)。

## 二、本质区别是什么？

### 2.1 LangChain

LangChain 提供了一系列可以自由组合的 AI 应用开发组件。

```mermaid
flowchart TD
    A[AI Application] --> B[LangChain]
    B --> C[Models]
    B --> D[Agent]
    B --> E[Retrieval]
    B --> F[Middleware]
    C --> C1[OpenAI]
    C --> C2[Claude]
    C --> C3[DeepSeek]
    D --> D1[Tools]
    D --> D2[Memory]
    D --> D3[LangGraph]
    E --> E1[Embedding]
    E --> E2[Vector Store]
    E --> E3[Reranker]
    F --> F1[上下文管理]
    F --> F2[人工审批]
    F --> F3[错误处理]
```

它关注的是如何将 AI 应用开发过程中涉及的各种能力统一组织起来。

- 如何切换模型？
- 如何加载和切分文档？
- 如何接入向量数据库？
- 如何实现知识库检索？
- 如何管理 Agent 状态？
- 如何设计复杂工作流？

### 2.2 OpenAI Agents SDK

OpenAI Agents SDK 更关注 Agent 本身的运行和协作。

```mermaid
flowchart TD
    A[AI Application] --> B[OpenAI Agents SDK]
    B --> C[Agent 智能体]
    B --> D[Runner 执行器]
    B --> E[Guardrails 防护机制]
    B --> F[Tracing 执行追踪]
    C --> C1[Instructions]
    C --> C2[Model]
    C --> C3[Tools]
    C --> C4[Handoffs]
    D --> D1[Agent Loop]
    D --> D2[Sessions]
    D --> D3[运行状态]
```

它重点解决的问题是：

- 如何定义一个 Agent？
- 如何让 Agent 调用工具？
- 如何管理 Agent 执行循环？
- 如何让多个 Agent 进行协作？
- 如何控制 Agent 输入输出？
- 如何追踪 Agent 的执行过程？

这些也是 [OpenAI Agents SDK](https://github.com/openai/openai-agents-js) 提供的核心能力。

## 三、结合 Harness 理解两者的关系

**Agent = Model + Harness**

Harness 负责模型运行过程中所需要的各种外围能力。

| Harness 能力 | LangChain | OpenAI Agents SDK |
|---|---|---|
| 模型调用 | ChatModel | Model |
| 指令管理 | System Prompt | Instructions |
| 工具注册 | tool | tool |
| 工具执行 | Agent Runtime | Runner |
| 执行循环 | createAgent | run / Runner |
| 上下文管理 | Middleware、State | Context、Sessions |
| 多 Agent 协作 | Subagents、Handoffs | Handoffs、Agents as Tools |
| 安全控制 | Middleware | Guardrails |
| 人工审核 | Human-in-the-loop | Human-in-the-loop |
| 执行追踪 | LangSmith | Tracing |
| 状态恢复 | Checkpointer | RunState |

**LangChain 和 OpenAI Agents SDK 都提供了构建 Agent Harness 的能力。** 这也是为什么通常没有必要在同一个 Agent 内同时使用两套 Agent 执行框架。

## 四、通过代码对比两者

下面使用同一个需求进行对比。开发一个天气查询 Agent，用户输入：

> 帮我查询一下北京今天的天气。

### 4.1 OpenAI Agents SDK 实现

安装依赖：

```bash
npm install @openai/agents zod
```

```typescript
import { Agent, run, tool } from '@openai/agents';
import { z } from 'zod';

// 1. 定义工具
const getWeather = tool({
  name: 'get_weather',
  description: '根据城市名称查询天气',
  parameters: z.object({
    city: z.string().describe('城市名称')
  }),

  async execute({ city }) {
    // 模拟天气接口
    return {
      city,
      temperature: 25,
      weather: '晴天'
    };
  }
});

// 2. 创建 Agent
const agent = new Agent({
  name: '天气助手',
  model: 'gpt-4.1',
  instructions: '你是一个天气助手，请使用工具查询天气。',
  tools: [getWeather]
});

// 3. 执行 Agent
const result = await run(agent, '帮我查询一下北京今天的天气');

// 4. 获取结果
console.log(result.finalOutput);
```

核心 API 只有几个，分别是 `Agent`、`tool` 和 `run`。

### 4.2 LangChain 实现

安装依赖：

```bash
npm install langchain @langchain/core @langchain/openai zod
```

```typescript
import { createAgent, tool } from 'langchain';
import { z } from 'zod';

// 1. 定义工具
const getWeather = tool(
  async ({ city }) => {
    // 模拟天气接口
    return {
      city,
      temperature: 25,
      weather: '晴天'
    };
  },
  {
    name: 'get_weather',
    description: '根据城市名称查询天气',
    schema: z.object({
      city: z.string().describe('城市名称')
    })
  }
);

// 2. 创建 Agent
const agent = createAgent({
  model: 'openai:gpt-4.1',
  systemPrompt: '你是一个天气助手，请使用工具查询天气。',
  tools: [getWeather]
});

// 3. 执行 Agent
const result = await agent.invoke({
  messages: [
    { role: 'user', content: '帮我查询一下北京今天的天气' }
  ]
});

// 4. 获取结果
console.log(result.messages.at(-1)?.content);
```

以上两个示例均假设在 Node.js 环境中配置好了 API Key，天气数据为模拟数据。

### 4.3 API 对比

| 功能 | OpenAI Agents SDK | LangChain |
|---|---|---|
| 创建 Agent | `new Agent()` | `createAgent()` |
| 定义工具 | `tool()` | `tool()` |
| 工具参数 | `parameters` | `schema` |
| 系统提示词 | `instructions` | `systemPrompt` |
| 执行任务 | `run()` | `agent.invoke()` |
| 获取结果 | `result.finalOutput` | `result.messages.at(-1)` |
| 流式执行 | `run(..., { stream: true })` | `agent.stream()` |

在简单 Agent 开发场景中，两者的代码复杂度已经非常接近。

## 五、Agent Loop 实现有什么区别？

无论使用哪个框架，基本的 Agent Loop 原理是一致的。

```mermaid
flowchart TD
    A[用户输入] --> B[组装上下文]
    B --> C[调用大模型]
    C --> D{模型是否请求工具}
    D -->|是| E[解析工具参数]
    E --> F[执行工具]
    F --> G[将执行结果加入上下文]
    G --> C
    D -->|否| H[返回最终结果]
```

如果不使用任何框架，需要自己实现类似下面的逻辑。以下为简化伪代码。

```javascript
async function runAgent(input) {
  const messages = [
    { role: 'user', content: input }
  ];
  const maxTurns = 10;

  for (let i = 0; i < maxTurns; i++) {
    // 1. 调用模型
    const response = await callModel(messages, tools);

    // 2. 判断是否需要调用工具
    if (!response.toolCalls?.length) {
      return response.content;
    }

    messages.push(response.message);

    // 3. 执行工具
    for (const call of response.toolCalls) {
      const result = await executeTool(call.name, call.arguments);

      // 4. 将工具执行结果添加到上下文
      messages.push({
        role: 'tool',
        tool_call_id: call.id,
        content: JSON.stringify(result)
      });
    }
  }

  throw new Error('超过最大执行次数');
}
```

使用 OpenAI Agents SDK：

```typescript
await run(agent, input);
```

使用 LangChain：

```typescript
await agent.invoke({
  messages: [
    { role: 'user', content: input }
  ]
});
```

两个框架都帮助你封装了上述执行循环。真正的差异主要体现在执行循环之外的扩展机制、状态管理和组件生态。

## 六、Multi-Agent 多智能体对比

假设我们要开发一个智能客服系统，包含分流 Agent、订单 Agent、售后 Agent 和技术支持 Agent。

```mermaid
flowchart TD
    A[用户问题] --> B[分流 Agent]
    B --> C{判断问题类型}
    C -->|订单问题| D[订单 Agent]
    C -->|售后问题| E[售后 Agent]
    C -->|技术问题| F[技术支持 Agent]
    D --> G[订单系统]
    E --> H[售后系统]
    F --> I[技术知识库]
```

### 6.1 OpenAI Agents SDK

通过 Handoffs 实现任务移交。

```typescript
import { Agent, run } from '@openai/agents';

const orderAgent = new Agent({
  name: '订单助手',
  instructions: '负责处理订单相关问题'
});

const refundAgent = new Agent({
  name: '售后助手',
  instructions: '负责处理退款和售后问题'
});

const techAgent = new Agent({
  name: '技术助手',
  instructions: '负责处理技术相关问题'
});

const triageAgent = Agent.create({
  name: '客服分流助手',
  instructions: `
    根据用户的问题，
    将任务移交给对应的专业助手。
  `,
  handoffs: [orderAgent, refundAgent, techAgent]
});

const result = await run(
  triageAgent,
  '我的订单为什么还没有发货？'
);

console.log(result.finalOutput);
```

这段代码演示的是任务分流，真实订单查询还需要为订单助手注册业务工具。

此外，OpenAI Agents SDK 还支持 Agents as Tools。

```typescript
const managerAgent = new Agent({
  name: '主管助手',
  instructions: '协调其他助手完成任务',
  tools: [
    orderAgent.asTool({
      toolName: 'order_assistant',
      toolDescription: '处理订单问题'
    }),
    refundAgent.asTool({
      toolName: 'refund_assistant',
      toolDescription: '处理售后问题'
    })
  ]
});
```

| 模式 | Handoffs | Agents as Tools |
|---|---|---|
| 中文理解 | 任务移交 | 将 Agent 当作工具 |
| 控制权 | 移交给其他 Agent | 保留在主管 Agent |
| 最终回复 | 接管任务的 Agent | 主管 Agent 汇总 |
| 适合场景 | 客服转接 | 多个专家协作 |

### 6.2 LangChain

LangChain 同样支持多 Agent 协作，可以将子 Agent 封装成 Tool，也可以使用 LangGraph 构建复杂的多智能体流程。例如，构建一个技术文章创作系统。

```mermaid
flowchart TD
    A[用户输入主题] --> B[规划 Agent]
    B --> C[资料搜索 Agent]
    B --> D[技术分析 Agent]
    C --> E[写作 Agent]
    D --> E
    E --> F[审核 Agent]
    F --> G{审核是否通过}
    G -->|否| H[修改 Agent]
    H --> F
    G -->|是| I[人工确认]
    I --> J[输出文章]
```

当你需要明确控制并行任务、条件判断、循环次数、状态恢复时，LangGraph 的图编排方式会更加方便。

### 选型建议

- 简单任务移交，优先考虑 OpenAI Agents SDK。
- 主管 Agent 调用多个专家，两个框架都适合。
- 大量分支、并行、循环、长时间运行的任务，优先考虑 LangGraph。

## 七、RAG 知识库方面的区别

这一点与 Embedding、Rerank、SiliconFlow 有直接关系。

### 7.1 LangChain 构建 RAG

LangChain 可以提供更加完整的自定义检索组件。

```mermaid
flowchart TD
    A[业务文档] --> B[Document Loader]
    B --> C[Text Splitter]
    C --> D[Embedding 模型]
    D --> E[(向量数据库)]
    F[用户问题] --> G[Retriever]
    G --> E
    E --> H[召回候选文档]
    H --> I[Rerank 重排序]
    I --> J[组装上下文]
    J --> K[LLM]
    K --> L[最终结果]
```

每一个环节都可以进行技术选型。

| 模块 | 技术选型 |
|---|---|
| 文档解析 | PDF Loader、Markdown Loader |
| 文档切分 | RecursiveCharacterTextSplitter |
| Embedding | BGE-M3 |
| 模型服务 | SiliconFlow |
| 向量数据库 | Milvus、Qdrant、pgvector |
| Rerank | BGE-Reranker |
| LLM | GPT、DeepSeek、Qwen |
| Agent | LangChain |

尤其适合需要自行控制检索质量的企业知识库项目。[LangChain 检索文档](https://docs.langchain.com/oss/javascript/langchain/retrieval)介绍了文档加载、向量存储等组件。

### 7.2 OpenAI Agents SDK 构建 RAG

有两种常见方式。

#### 方式一：使用 OpenAI 托管的 File Search

```typescript
import { Agent, fileSearchTool } from '@openai/agents';

const agent = new Agent({
  name: '知识库助手',
  instructions: '根据知识库内容回答用户问题',
  tools: [
    fileSearchTool('vs_xxx')
  ]
});
```

前提是已经创建相应的 Vector Store，并上传、索引文档。将 `vs_xxx` 替换为实际的向量存储 ID。这种方式减少了自行搭建文档索引和向量检索服务的工作。参考 [OpenAI Agents SDK 工具文档](https://openai.github.io/openai-agents-js/guides/tools/)。

#### 方式二：自行实现 RAG，封装成 Tool

```typescript
import { tool } from '@openai/agents';
import { z } from 'zod';

const searchKnowledge = tool({
  name: 'search_knowledge',
  description: '检索企业内部知识库',
  parameters: z.object({
    query: z.string()
  }),

  async execute({ query }) {
    // 1. 向量化
    const vector = await embedding(query);

    // 2. 向量检索
    const docs = await vectorDB.search(vector, 20);

    // 3. 重排序
    const rankedDocs = await rerank(query, docs);

    // 4. 返回相关文档
    return rankedDocs.slice(0, 5);
  }
});
```

然后交给 Agent 调用。

```typescript
import { Agent } from '@openai/agents';

const agent = new Agent({
  name: '企业知识库助手',
  instructions: '根据企业知识库回答问题',
  tools: [searchKnowledge]
});
```

其中 `embedding`、`vectorDB`、`rerank` 需要自行实现或接入对应服务。

### 两者的差异

| 能力 | LangChain | OpenAI Agents SDK |
|---|---|---|
| 文档加载组件 | 丰富 | 通过托管服务或外接实现 |
| 文档切分 | 有成熟组件 | 托管处理或自行实现 |
| Embedding 集成 | 丰富 | 通过模型 SDK 等接入 |
| 向量数据库集成 | 丰富 | 自行接入或使用托管服务 |
| Rerank | 有相关集成 | 自定义工具或托管检索配置 |
| 快速搭建托管知识库 | 支持相关集成 | 非常方便 |
| 自定义 RAG 流程 | 非常方便 | 灵活，但需要更多自行集成 |

**如果项目重点是自建 RAG 知识库，我更推荐 LangChain。**

如果已经有一套成熟的知识库检索服务，直接使用 OpenAI Agents SDK 将其封装成 Tool 就可以了。

## 八、OpenAI Agents SDK 只能使用 OpenAI 模型吗？

**也可以使用其他厂商的模型。** OpenAI Agents SDK 支持以下方式：

- OpenAI Responses API
- OpenAI Chat Completions API
- 自定义 Model Provider
- 通过 Vercel AI SDK 适配其他模型

[官方 TypeScript SDK 的模型文档](https://openai.github.io/openai-agents-js/guides/models/)介绍了相关扩展方式。

因此，理论上可以通过相应适配器或兼容接口接入 DeepSeek、Qwen、Claude、Gemini、SiliconFlow 提供的模型和本地部署模型。

但需要验证具体模型是否支持工具调用、流式输出、结构化输出等能力。OpenAI 的部分托管工具也依赖特定 API。

| 对比项 | LangChain | OpenAI Agents SDK |
|---|---|---|
| OpenAI 模型 | 支持 | 原生支持 |
| Claude | 官方生态集成 | 可通过适配器 |
| Gemini | 官方生态集成 | 可通过适配器 |
| DeepSeek | 有相应集成 | 可通过兼容接口等方式 |
| 本地模型 | 集成丰富 | 可自行适配 |
| 多厂商统一抽象 | 优势明显 | 支持 |
| OpenAI 专属能力 | 通过相关集成 | 优势明显 |

如果你的项目准备大量使用国内模型、私有化模型，并频繁进行模型切换，LangChain 更值得优先考虑。

## 九、Memory 和状态管理对比

### OpenAI Agents SDK

主要通过 [Sessions](https://openai.github.io/openai-agents-js/guides/sessions/) 管理多次运行之间的对话历史。

```typescript
import { Agent, run, MemorySession } from '@openai/agents';

const agent = new Agent({
  name: '个人助手',
  instructions: '你是一名个人助手'
});

const session = new MemorySession();

await run(agent, '我叫张三', { session });

const result = await run(
  agent,
  '我叫什么名字？',
  { session }
);

console.log(result.finalOutput);
```

Sessions 可以自动管理跨次运行的对话历史。

### LangChain

通过 Checkpointer 保存 Agent 运行状态。

```typescript
import { createAgent } from 'langchain';
import { MemorySaver } from '@langchain/langgraph';

const agent = createAgent({
  model: 'openai:gpt-4.1',
  tools: [],
  checkpointer: new MemorySaver()
});

const config = {
  configurable: {
    thread_id: 'user-001'
  }
};

await agent.invoke({
  messages: [
    { role: 'user', content: '我叫张三' }
  ]
}, config);

const result = await agent.invoke({
  messages: [
    { role: 'user', content: '我叫什么名字？' }
  ]
}, config);

console.log(result.messages.at(-1)?.content);
```

LangChain 的对话信息属于 Agent State 的一部分，可以通过 Checkpointer 保存每个线程的状态。参考 [LangChain 短期记忆文档](https://docs.langchain.com/oss/javascript/langchain/short-term-memory)。

以上两个例子都使用内存存储，服务重启后数据会丢失。生产环境需要接入持久化存储。

### 对比

| 场景 | 推荐方案 |
|---|---|
| 多轮聊天 | 两者均可 |
| 保存用户历史消息 | 两者均可 |
| 保存用户长期偏好 | 两者均可，需要设计存储 |
| 保存复杂业务执行状态 | LangGraph |
| 跨天执行并恢复任务 | 优先考虑 LangGraph |
| 人工审核后继续任务 | 两者均可 |
| 多节点工作流恢复 | LangGraph |

## 十、可观测性与 Agent 评估

### 10.1 OpenAI Agents SDK

内置 Tracing，可以追踪：

- Agent 执行过程
- 模型调用
- 工具调用
- Agent 之间的任务移交
- Guardrails 执行情况
- 执行耗时
- 异常信息

### 10.2 LangChain

通常结合 LangSmith 使用，可以用于：

- 执行链路追踪
- Prompt 调试
- 数据集管理
- Agent 效果评估
- 不同模型效果对比
- 回归测试
- 线上运行监控

[OpenAI Agents SDK](https://github.com/openai/openai-agents-js) 和 [LangSmith](https://docs.langchain.com/langsmith/home) 都提供了追踪和调试 Agent 的能力。不过，需要区分两个概念。

| 概念 | 解决的问题 |
|---|---|
| Tracing | Agent 到底执行了什么？ |
| Evaluation | Agent 执行得是否正确？ |

无论使用哪个框架，最终都需要结合业务数据集进行效果评估。

| 评估指标 | 示例目标 |
|---|---:|
| 任务完成率 | ≥ 95% |
| 工具选择准确率 | ≥ 98% |
| 工具参数准确率 | ≥ 97% |
| 知识库召回率 | ≥ 90% |
| 平均响应时间 | ≤ 5 秒 |
| 单任务 Token 成本 | ≤ 预算上限 |

这里的数值是示例，实际指标需要根据业务制定。

## 十一、两个框架可以一起使用吗？

可以，而且在某些项目中非常合理。例如：

- 使用 OpenAI Agents SDK 负责 Agent 运行。
- 使用 LangChain 的文档处理和检索组件构建 RAG。
- 使用 SiliconFlow 提供 Embedding 和 Rerank。
- 使用 Qdrant 存储向量。
- 使用 PostgreSQL 保存业务数据。

```mermaid
flowchart TD
    A["React / Vue"] --> B["Node.js / NestJS"]
    B --> C[OpenAI Agents SDK]
    C --> D[LLM]
    C --> E[业务 Tools]
    C --> F[知识库 Tool]
    C --> G[Tracing]
    E --> H[业务 API]
    F --> I[LangChain 检索组件]
    I --> J[Embedding]
    I --> K[(Qdrant)]
    I --> L[Rerank]
    J --> M[SiliconFlow]
    L --> M
    B --> N[(PostgreSQL)]
```

| 模块 | 负责内容 |
|---|---|
| React / Vue | 用户交互 |
| Node.js / NestJS | 业务服务 |
| OpenAI Agents SDK | Agent Loop、工具执行、Agent 协作 |
| LangChain | RAG 相关组件 |
| SiliconFlow | Embedding、Rerank 模型服务 |
| Qdrant | 向量检索 |
| PostgreSQL | 用户、会话、业务数据 |

尽量避免同时使用两个框架管理同一个 Agent Loop，否则容易出现重复的上下文管理、状态管理和调用追踪逻辑。

## 十二、实际项目如何选型？

| 项目场景 | 我的推荐 |
|---|---|
| 第一次学习 Agent 开发 | OpenAI Agents SDK |
| 开发简单 AI 助手 | OpenAI Agents SDK |
| 快速验证 Agent 产品 | OpenAI Agents SDK |
| 多智能体客服分流 | OpenAI Agents SDK |
| 实时语音助手 | OpenAI Agents SDK |
| 基于 OpenAI 生态开发 | OpenAI Agents SDK |
| 已经有成熟的业务 API | OpenAI Agents SDK |
| 企业自建 RAG 知识库 | LangChain |
| 需要接入多个模型厂商 | LangChain |
| 大量文档解析与检索 | LangChain |
| 私有化模型部署 | 优先 LangChain |
| 复杂审批工作流 | LangGraph |
| 长时间运行任务 | LangGraph |
| 多步骤任务断点恢复 | LangGraph |
| 自建 Agent 开发平台 | 根据架构选择 LangGraph 或自研 Harness |

## 十三、作为前端开发者，我建议你怎么学习？

### 第一阶段：掌握底层原理

暂时不使用 Agent 框架，学习 LLM API、Prompt Engineering、Streaming、Function Calling、Structured Output、Agent Loop、Context Engineering、Harness 和 Token 管理。

实战项目：**使用 TypeScript 手写一个最小 Agent。**

### 第二阶段：学习 OpenAI Agents SDK

重点掌握 Agent、Runner、Tools、Sessions、Handoffs、Agents as Tools、Guardrails、MCP、Tracing 和 Human-in-the-loop。

实战项目：**多 Agent 智能客服系统。**

- [OpenAI Agents SDK TypeScript 文档](https://openai.github.io/openai-agents-js/)
- [OpenAI Agents SDK GitHub](https://github.com/openai/openai-agents-js)
- [OpenAI Agents SDK Python 文档](https://openai.github.io/openai-agents-python/)

### 第三阶段：学习 LangChain 和 RAG

重点掌握 Chat Models、Prompt Template、Document Loader、Text Splitter、Embeddings、Vector Store、Retriever、Rerank、Middleware 和 Memory。

实战项目：**企业内部知识库问答系统。**

- [LangChain JavaScript 文档](https://docs.langchain.com/oss/javascript/langchain/overview)
- [LangChain.js GitHub](https://github.com/langchain-ai/langchainjs)

### 第四阶段：学习 LangGraph

重点掌握 State、Node、Edge、Conditional Edge、Checkpointer、Interrupt、Human-in-the-loop、Parallel Execution 和 Multi-Agent Workflow。

实战项目：**自动化技术调研和报告生成系统。**

- [LangGraph JavaScript 文档](https://docs.langchain.com/oss/javascript/langgraph/overview)

### 第五阶段：生产级 Agent 工程化

重点掌握 Agent Evaluation、Observability、Agent 安全和权限管理、Context 压缩、模型路由、缓存机制、成本控制、异常恢复、并发控制和幂等性设计。

实战项目：**生产级 AI Agent 应用平台。**

## 十四、最终总结

| 技术 | 核心理解 |
|---|---|
| OpenAI SDK | 如何调用大模型 |
| OpenAI Agents SDK | 如何让大模型自主执行任务 |
| LangChain | 如何组合各种组件构建 AI 应用和 Agent |
| LangGraph | 如何精细控制复杂 Agent 工作流 |
| LangSmith | 如何监控、调试和评估 Agent |
| Harness | 如何组织和管理模型的运行环境 |
| RAG | 如何让模型使用外部知识 |
| MCP | 如何标准化接入外部工具和资源 |

**如果现阶段只选择一个 Agent 框架学习，我推荐你选择 OpenAI Agents SDK（TypeScript）。**

```mermaid
flowchart TD
    A[原生 LLM SDK] --> B[手写 Agent Loop]
    B --> C[理解 Agent Harness]
    C --> D[OpenAI Agents SDK]
    D --> E["RAG / Embedding / Rerank"]
    E --> F[LangChain]
    F --> G[LangGraph]
    G --> H[Agent Evaluation]
    H --> I[生产级 Agent 工程化]
```

这条学习路线可以帮助你从理解 Agent 底层运行原理，逐步过渡到复杂 AI 应用的架构设计和工程化落地。
