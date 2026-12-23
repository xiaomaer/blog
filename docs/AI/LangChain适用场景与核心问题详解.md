# LangChain 适用于什么场景，主要解决什么问题？

## 一、LangChain 是什么？

**LangChain 是一个用于构建大语言模型（LLM）应用和 AI Agent 的开源开发框架。**

它主要解决的问题是，如何将大模型、业务系统、外部工具、知识库、上下文管理等能力组合起来，构建一个完整的 AI 应用。

如果你有前端开发经验，可以这样类比。

| 前端开发 | AI 应用开发 |
|---|---|
| JavaScript | Python / TypeScript |
| 浏览器原生 API | 大模型原生 API |
| Vue / React | LangChain（框架层面的类比） |
| Pinia / Redux | State / Memory |
| Axios | Model SDK / API 调用 |
| 组件库 | Tools、Retrievers 等组件 |
| 业务应用 | AI Agent、智能客服、知识库 |

通过原生 JavaScript 可以开发网站，通过原生大模型 API 也可以开发 AI 应用。引入框架的目的是降低复杂应用的开发和维护成本。

[LangChain 官方文档](https://docs.langchain.com/oss/javascript/langchain/overview)将 `createAgent` 定位为高度可配置的 **Agent Harness（智能体运行框架）**。

## 二、为什么需要 LangChain？

假设我们要开发一个企业智能客服。用户输入：

> 帮我查询一下订单 10086 为什么还没有发货，如果超过规定时间，帮我申请赔偿。

如果直接调用大模型 API：

```javascript
const response = await openai.responses.create({
  model: "gpt-4.1",
  input: "帮我查询一下订单10086为什么还没有发货"
});

console.log(response.output_text);
```

大模型本身并不知道：

- 用户是谁。
- 订单 10086 的实际状态。
- 仓库有没有库存。
- 企业规定的发货时间。
- 企业的赔偿政策。
- 如何调用赔偿申请接口。

为了完成这个需求，你需要开发一系列功能。

```mermaid
flowchart TD
    A[用户输入问题] --> B[理解用户意图]
    B --> C[调用订单查询接口]
    C --> D[查询物流信息]
    D --> E[检索企业赔偿政策]
    E --> F{是否满足赔偿条件}
    F -->|是| G[确认申请并校验权限]
    G --> H[调用赔偿申请接口]
    F -->|否| I[解释原因]
    H --> J[生成最终回复]
    I --> J
```

在这个过程中，还需要处理多轮对话、上下文管理、工具调用、参数校验、模型切换、异常重试、流式输出、执行状态和结构化输出。

这些工作都可以自己实现，但大量逻辑具有通用性。**LangChain 的价值，就是将这些通用的 AI 应用开发能力封装起来，让开发者更多地关注业务逻辑。**

> 下文使用 Node.js 环境中的 JavaScript 片段。原生 SDK 示例假定已初始化 `openai` 客户端，模型调用需配置对应服务的 API Key。各节示例按需复用前面的变量。

## 三、LangChain 主要解决哪些问题？

### 1. 统一不同大模型的调用方式

**痛点**

OpenAI、Claude、Gemini、DeepSeek、Ollama、通义千问等模型或服务使用的 SDK、参数和返回格式各有差异。如果业务代码直接依赖某个厂商的 SDK，更换模型时就可能需要修改大量代码。

**LangChain 的解决方案**

通过统一的模型接口进行调用。

```javascript
import { ChatOpenAI } from "@langchain/openai";
import { ChatAnthropic } from "@langchain/anthropic";

const model = new ChatOpenAI({
  model: "gpt-4.1"
});

const result = await model.invoke("什么是AI Agent？");
console.log(result.content);
```

换成 Claude 时，将上面的模型初始化和调用替换为：

```javascript
const model = new ChatAnthropic({
  model: "claude-sonnet-4-5"
});

const result = await model.invoke("什么是AI Agent？");
console.log(result.content);
```

上层调用方式基本保持一致。不同模型的工具调用、上下文长度、多模态等能力仍然存在差异。

**解决的问题：降低业务代码与模型厂商之间的耦合。**

### 2. Prompt 管理

**痛点**

当应用越来越复杂时，Prompt 可能散落在各个业务文件中。

```javascript
const prompt = `
你是一名${role}，
请使用${language}回答问题，
回答风格为${style}。

用户问题：${question}
`;
```

大量 Prompt 会带来复用、维护和组合方面的问题。

**LangChain 的解决方案**

使用 Prompt Template 管理模板和参数。

```javascript
import { ChatPromptTemplate } from "@langchain/core/prompts";

const prompt = ChatPromptTemplate.fromMessages([
  ["system", "你是一名{role}，请使用{language}回答问题"],
  ["human", "{question}"]
]);

const messages = await prompt.invoke({
  role: "前端架构师",
  language: "中文",
  question: "如何优化React性能？"
});

const result = await model.invoke(messages);
```

还可以将 Prompt 和 Model 组合起来。

```javascript
const chain = prompt.pipe(model);

const result = await chain.invoke({
  role: "前端架构师",
  language: "中文",
  question: "如何优化React性能？"
});
```

**解决的问题：Prompt 模板化、参数化、复用和流程组合。**

### 3. RAG 知识库检索

这是 LangChain 非常典型的应用场景。

**痛点**

大模型无法直接知道企业内部的私有数据，例如企业规章制度、产品使用文档、项目技术文档、公司内部 Wiki、数据库中的业务信息和最新产品信息。同时，模型的上下文窗口有限，也无法每次都将所有文档发送给模型。

**LangChain 的解决方案**

通过 RAG（Retrieval-Augmented Generation，检索增强生成）接入外部知识。

```mermaid
flowchart TD
    subgraph KB[知识库构建阶段]
        A["PDF / Word / Markdown"] --> B[Document Loader 文档加载]
        B --> C[Text Splitter 文档切分]
        C --> D[Embedding 向量化]
        D --> E[(向量数据库)]
    end
    subgraph QA[用户问答阶段]
        F[用户问题] --> G[问题向量化]
        G --> H[向量检索]
        H --> I["Rerank 重排序（可选）"]
        I --> J[组装上下文和 Prompt]
        J --> K[调用大模型]
        K --> L[生成回答]
    end
    E --> H
    F --> J
```

[LangChain 检索文档](https://docs.langchain.com/oss/javascript/langchain/retrieval)介绍了构建知识库时可用的组件和集成。

| 组件 | 作用 |
|---|---|
| Document Loader | 加载各种格式的文档 |
| Text Splitter | 将长文档切分成小块 |
| Embeddings | 调用 Embedding 模型进行向量化 |
| Vector Store | 对接向量数据库 |
| Retriever | 检索相关内容 |
| Reranker | 对召回结果重新排序 |
| Prompt Template | 将检索结果组装到提示词中 |
| Chat Model | 根据上下文生成回答 |

结合 Embedding 和重排模型，可以这样选型。

| 技术模块 | 可选技术 |
|---|---|
| AI 应用框架 | LangChain |
| 大语言模型 | GPT、DeepSeek、Qwen |
| Embedding | OpenAI Embedding、BGE-M3 |
| Rerank | BGE-Reranker |
| 模型服务平台 | SiliconFlow |
| 向量数据库 | Milvus、Qdrant、pgvector |
| 后端服务 | Node.js、NestJS |
| 前端页面 | React、Vue |

LangChain 可以负责将这些组件组织起来。

**解决的问题：让大模型能够基于外部知识和企业私有数据回答问题。**

### 4. Tool Calling（工具调用）

**痛点**

大模型能够理解用户需求，但是实际业务操作需要外部程序执行。例如查询天气、查询数据库、查询订单、创建日程、搜索互联网、调用第三方 API 和操作业务系统。

**LangChain 的解决方案**

将业务函数封装成模型可以使用的工具。

```javascript
import { tool } from "langchain";
import { z } from "zod";

const getOrder = tool(
  async ({ orderId }) => {
    // 模拟数据，实际项目中调用后端业务接口
    return {
      orderId,
      status: "待发货",
      reason: "商品暂时缺货"
    };
  },
  {
    name: "get_order",
    description: "根据订单编号查询订单信息",
    schema: z.object({
      orderId: z.string().describe("订单编号")
    })
  }
);
```

这里定义了工具名称、工具用途和工具参数结构。再将工具提供给 Agent。

```javascript
import { createAgent } from "langchain";

const agent = createAgent({
  model: "openai:gpt-4.1",
  tools: [getOrder],
  systemPrompt: "你是一名电商客服助手。"
});

const result = await agent.invoke({
  messages: [
    { role: "user", content: "帮我查询订单10086" }
  ]
});

console.log(result.messages.at(-1).content);
```

Agent 可以根据用户问题决定是否调用工具。

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as LangChain Agent
    participant M as 大模型
    participant T as 订单查询工具
    U->>A: 查询订单10086
    A->>M: 用户问题和可用工具
    M-->>A: 请求调用get_order
    A->>T: 传入订单号10086
    T-->>A: 待发货，商品缺货
    A->>M: 返回工具执行结果
    M-->>A: 生成自然语言回复
    A-->>U: 您的订单因商品缺货暂未发货
```

这个过程中的工具执行循环由 Agent 框架管理。实际项目中，身份认证、数据权限、敏感操作确认等仍然需要业务系统负责。

**解决的问题：让大模型能够通过工具与真实业务系统交互。**

### 5. Memory 和上下文管理

**痛点**

假设用户进行了以下对话：

> 用户：我叫小明。  
> AI：你好，小明。  
> 用户：我是一名前端开发工程师。  
> AI：了解。  
> 用户：推荐一些适合我的 AI 学习路线。

如果最后一次请求没有携带此前的对话信息，模型可能不知道用户的职业。直接开发时，需要自己处理历史消息。

```javascript
const messages = [];
messages.push({ role: "user", content: "我叫小明" });
messages.push({ role: "assistant", content: "你好，小明" });
messages.push({ role: "user", content: "我是一名前端开发工程师" });
```

随着对话增加，Token 消耗越来越大，可能超出模型上下文窗口。还要考虑不同用户之间的数据隔离、服务重启后历史消息丢失，以及如何提取和保存重要信息。

**LangChain 的解决方案**

通过 Agent State、Checkpointer、Store、中间件等机制管理上下文。

| 类型 | 作用 |
|---|---|
| Short-term Memory | 当前会话的历史信息 |
| Long-term Memory | 跨会话保存用户偏好等信息 |
| State | 保存 Agent 当前执行状态 |
| Checkpointer | 保存和恢复执行状态 |
| Summarization | 对过长的历史消息进行摘要 |
| Context Management | 控制发送给模型的信息 |

**解决的问题：管理多轮对话、执行状态以及模型上下文。**

### 6. Structured Output（结构化输出）

**痛点**

假设你需要让 AI 从用户输入中提取信息。

> 我叫张三，今年28岁，有5年前端开发经验，熟悉Vue和React。

你希望模型返回：

```json
{
  "name": "张三",
  "age": 28,
  "experience": 5,
  "skills": ["Vue", "React"]
}
```

但普通文本生成可能返回额外的解释、Markdown 或错误的数据类型，导致程序解析失败。

**LangChain 的解决方案**

使用 Zod 定义输出结构。

```javascript
import { z } from "zod";

const schema = z.object({
  name: z.string(),
  age: z.number(),
  experience: z.number(),
  skills: z.array(z.string())
});

const structuredModel = model.withStructuredOutput(schema);
const result = await structuredModel.invoke(
  "我叫张三，今年28岁，有5年前端开发经验，熟悉Vue和React"
);

console.log(result.name);
console.log(result.skills);
```

适用于简历解析、表单自动填写、意图识别、文本分类、信息抽取和业务参数生成。结构化输出可以约束数据格式，但数据内容的真实性仍然需要验证。

**解决的问题：让模型输出更容易被程序可靠地消费。**

### 7. Agent 自动决策与任务执行

假设你要开发一个旅行助手。用户输入：

> 帮我规划一次从上海到北京的三天旅行，预算3000元，查一下天气、交通和酒店。

你可以提供以下工具。示例假设这些工具已定义。

```javascript
const tools = [
  searchTrain,
  searchFlight,
  searchHotel,
  getWeather,
  searchAttractions,
  calculateBudget
];
```

创建 Agent：

```javascript
const agent = createAgent({
  model: "openai:gpt-4.1",
  tools,
  systemPrompt: `
    你是一名旅行规划助手。
    根据用户需求查询真实数据，
    制定满足预算的旅行计划。
  `
});
```

Agent 根据实际情况决定下一步执行什么。

```mermaid
flowchart TD
    A[用户提交任务] --> B[大模型分析任务]
    B --> C{是否需要调用工具}
    C -->|需要| D[选择工具并生成参数]
    D --> E[执行工具]
    E --> F[获取工具执行结果]
    F --> G[更新上下文]
    G --> B
    C -->|无需继续| H[生成最终结果]
```

这就是常说的 **Agent Loop（智能体执行循环）**。[LangChain 的 createAgent](https://docs.langchain.com/oss/javascript/langchain/agents) 封装了这类模型与工具反复交互的执行机制。

**解决的问题：让模型根据任务执行情况动态决定下一步行动，减少开发者手写执行循环的工作。**

## 四、LangChain 适用于哪些业务场景？

| 应用场景 | 具体案例 | 推荐程度 |
|---|---|---|
| 企业知识库 | 内部文档、规章制度问答 | ⭐⭐⭐⭐⭐ |
| 智能客服 | 订单查询、售后处理 | ⭐⭐⭐⭐⭐ |
| AI Agent | 自主规划、多步骤任务执行 | ⭐⭐⭐⭐⭐ |
| 数据分析助手 | 自然语言查询业务数据 | ⭐⭐⭐⭐⭐ |
| AI 编程助手 | 代码检索、代码分析、工具执行 | ⭐⭐⭐⭐⭐ |
| 智能办公 | 邮件整理、会议总结、日程管理 | ⭐⭐⭐⭐ |
| 文档处理 | 信息抽取、合同解析 | ⭐⭐⭐⭐ |
| 多模型应用 | 模型切换、模型路由 | ⭐⭐⭐⭐ |
| 多轮对话 | 个性化聊天助手 | ⭐⭐⭐⭐ |
| 简单文本生成 | 文案生成、润色 | ⭐⭐ |
| 简单翻译 | 单次文本翻译 | ⭐ |
| 单次模型调用 | 一问一答 | ⭐ |

以上推荐程度是从引入框架的收益和成本角度给出的选型建议。

## 五、哪些场景不需要使用 LangChain？

### 场景一：简单的 AI 翻译工具

```javascript
async function translate(text) {
  const response = await openai.responses.create({
    model: "gpt-4.1",
    input: `将以下内容翻译成英文：${text}`
  });

  return response.output_text;
}
```

直接使用模型 SDK 就足够了。

### 场景二：简单文章总结

```javascript
async function summarize(content) {
  const response = await openai.responses.create({
    model: "gpt-4.1",
    input: `总结以下文章：${content}`
  });

  return response.output_text;
}
```

同样没有太大必要引入 LangChain。

### 场景三：固定的业务流程

1. 查询订单。
2. 判断是否符合退款条件。
3. 调用退款接口。
4. 返回退款结果。

如果所有判断条件都可以通过明确的业务规则完成，直接使用普通代码通常更简单、更可控。尤其是涉及支付、退款、权限变更等操作，应当由确定性的业务逻辑进行最终校验。

### LangChain 自身也有成本

- 增加框架学习成本和第三方依赖。
- 理解和维护框架抽象需要时间。
- 框架版本升级可能带来 API 变化。
- Agent 多次调用模型可能增加延迟和 Token 成本。
- 排查复杂问题时仍然需要理解底层实现。

## 六、LangChain、LangGraph、LangSmith 是什么关系？

| 技术 | 定位 | 主要解决的问题 |
|---|---|---|
| LangChain | AI 应用及 Agent 开发框架 | 如何快速构建 Agent |
| LangGraph | 底层有状态工作流编排框架 | 如何精细控制复杂任务的执行过程 |
| LangSmith | AI 应用可观测性与评估平台 | 如何调试、监控和评估 Agent |
| Deep Agents | 提供更多预置能力的 Agent 框架 | 如何快速构建具备规划、文件操作、子 Agent 等能力的智能体 |

参考 [LangChain 官方生态介绍](https://docs.langchain.com/oss/javascript/langchain/overview)。

```mermaid
flowchart TD
    A[AI 业务应用] --> B[Deep Agents]
    A --> C[LangChain]
    A --> D[LangGraph]
    B --> C
    C --> D
    D --> E[LLM 大语言模型]
    D --> F[Tools 外部工具]
    D --> G[Memory 状态与记忆]
    D --> H[RAG 知识检索]
    I[LangSmith] -.追踪与评估.-> B
    I -.追踪与评估.-> C
    I -.追踪与评估.-> D
```

假设开发一个自动生成技术调研报告的 Agent。

### 使用 LangChain

提供搜索工具、文档读取工具、报告生成工具，让模型自主决定执行顺序。

### 使用 LangGraph

你需要精确控制整个执行流程。

```mermaid
flowchart TD
    A[接收调研任务] --> B[制定调研计划]
    B --> C[搜索资料]
    C --> D[分析资料]
    D --> E{资料是否充足}
    E -->|否| C
    E -->|是| F[生成报告]
    F --> G[审核报告]
    G --> H{审核是否通过}
    H -->|否| I[修改报告]
    I --> G
    H -->|是| J[人工确认]
    J --> K[输出正式报告]
```

这种包含条件分支、循环、状态恢复、人工审核的复杂流程，适合使用 LangGraph。

### 使用 LangSmith

你希望知道：

- Agent 为什么选择这个工具？
- 哪一步执行失败了？
- 每一步消耗多少 Token？
- 整个任务执行了多久？
- 更换模型后准确率有没有提升？
- 修改 Prompt 后效果有没有变好？

这些属于可观测性和评估问题。

## 七、LangChain 和 Harness 是什么关系？

一个完整的 Agent 可以抽象为 **Agent = Model + Harness**。

```mermaid
flowchart TD
    A[AI Agent] --> B[Model 大语言模型]
    A --> C[Harness 运行框架]
    C --> D[Prompt 提示词]
    C --> E[Tools 工具管理]
    C --> F[Memory 记忆管理]
    C --> G[Context 上下文管理]
    C --> H[Agent Loop 执行循环]
    C --> I[Middleware 中间件]
    C --> J[错误处理与执行限制]
```

LangChain 提供了构建 Harness 所需的许多通用能力。

```javascript
const agent = createAgent({
  model,
  tools,
  systemPrompt,
  middleware
});
```

这里的 `createAgent` 就是在帮助你构建一个可配置的 Agent Harness。你也可以完全不使用 LangChain，自己实现 Harness。

- Harness 是一种架构概念。
- LangChain 是实现这类架构的框架之一。
- Agent 是模型与运行框架组合后形成的智能体。

## 八、使用 LangChain 和自己开发有什么区别？

| 功能 | 原生 SDK 开发 | 使用 LangChain |
|---|---|---|
| 调用大模型 | 直接调用 SDK | 统一模型接口 |
| 模型切换 | 自行适配 | 提供统一抽象 |
| Prompt 管理 | 自行封装 | Prompt Template |
| 工具定义 | 使用厂商协议 | 统一工具定义 |
| 工具执行循环 | 自行实现或使用厂商能力 | createAgent |
| 多轮对话 | 自行管理 | State、Checkpointer |
| RAG | 自行组合检索组件 | 提供标准组件及集成 |
| 结构化输出 | 使用厂商能力或自行解析 | 统一封装 |
| 中间件 | 自行设计 | 提供 Middleware 机制 |
| 复杂工作流 | 自行编排 | 可结合 LangGraph |
| 调试与评估 | 自行建设或接入平台 | 可集成 LangSmith |
| 灵活性 | 高 | 受框架抽象影响 |
| 简单项目开发成本 | 低 | 相对较高 |
| 复杂项目开发成本 | 相对较高 | 通常更低 |

## 九、从前端开发转 AI 应用开发，建议怎么学习？

| 阶段 | 学习内容 | 实战项目 |
|---|---|---|
| 第一阶段 | 大模型 API、Prompt、Token、流式输出 | AI 聊天应用 |
| 第二阶段 | Function Calling、Structured Output | 天气查询助手 |
| 第三阶段 | Agent Loop、Harness、上下文管理 | 手写一个简单 Agent |
| 第四阶段 | Embedding、向量数据库、Rerank、RAG | 本地知识库 |
| 第五阶段 | LangChain、Tools、Memory、Middleware | 企业智能客服 |
| 第六阶段 | LangGraph、State、条件分支、人工审核 | 自动化调研 Agent |
| 第七阶段 | LangSmith、Tracing、Evaluation | Agent 准确率评估系统 |
| 第八阶段 | MCP、多 Agent、权限控制、成本优化 | 生产级 AI 应用 |

建议先使用原生 SDK 手写一个简单的 Agent，再学习 LangChain。这样你会更容易理解框架内部到底帮你做了哪些事情。

### 官方学习资料

- [LangChain JavaScript 官方文档](https://docs.langchain.com/oss/javascript/langchain/overview)
- [LangChain Agent 开发](https://docs.langchain.com/oss/javascript/langchain/agents)
- [LangGraph JavaScript 官方文档](https://docs.langchain.com/oss/javascript/langgraph/overview)
- [LangSmith 官方文档](https://docs.langchain.com/langsmith/home)
- [LangChain.js GitHub](https://github.com/langchain-ai/langchainjs)

## 十、总结

**LangChain 主要解决大模型应用开发中的工程化问题，将模型、数据、工具、记忆和执行流程组织起来，降低构建复杂 AI 应用的难度。**

| 需求 | 技术选择 |
|---|---|
| 让 AI 回答问题 | LLM SDK |
| 让 AI 了解私有知识 | RAG |
| 让 AI 调用业务系统 | Tool Calling |
| 让 AI 自主完成任务 | Agent |
| 快速开发上述能力 | LangChain |
| 精细控制复杂执行流程 | LangGraph |
| 监控和评估 Agent 效果 | LangSmith |
| 管理模型运行所需的整体机制 | Harness |

**真正值得掌握的是 AI 应用的底层原理和工程架构。LangChain 是帮助你实现这些能力的工具之一。**
