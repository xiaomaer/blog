---
title: "LangChain vs LangGraph：AI Agent 开发原理、实战与技术选型"
description: "从 TypeScript 全栈开发视角理解 LangChain 与 LangGraph 的核心区别、应用场景和工程实践。"
tags: [AI, Agent, LangChain, LangGraph, TypeScript, RAG]
---

# LangChain vs LangGraph：AI Agent 开发原理、实战与技术选型

随着大语言模型应用从简单问答走向业务自动化，开发者不仅需要接入模型，还需要管理工具调用、任务状态、异常恢复与人工审批。LangChain 和 LangGraph 正是这一领域的两种互补工具。

## 1. 核心区别

**LangChain 负责快速集成 AI 能力，LangGraph 负责精细编排有状态的执行流程。** 在 LangChain 1.x 中，预构建 Agent 基于 LangGraph 运行；LangGraph 也可以独立使用。

| 维度 | LangChain | LangGraph |
| --- | --- | --- |
| 定位 | 高层 AI 应用框架 | 底层工作流编排框架 |
| 核心抽象 | Model、Tool、Agent、Runnable | State、Node、Edge、Graph |
| 执行控制 | 高层封装 | 显式分支、循环、并行 |
| 状态管理 | Agent 状态与中间件 | 自定义状态及更新规则 |
| 持久化 | 借助底层 Checkpoint | Checkpoint 与恢复机制 |
| 人工介入 | 高层中间件 | Interrupt 与恢复 |
| 语言 | Python、JS/TS | Python、JS/TS |

两者并非简单的线性流程与图流程之分：LangChain Agent 同样可以循环调用工具，区别主要在于抽象层级与控制粒度。

```mermaid
graph TD
 A[AI 应用] --> B[LangChain Agent]
 A --> C[自定义 LangGraph 工作流]
 B --> C
 C --> D[模型与工具]
 C --> E[状态与持久化]
```

## 2. LangChain：快速构建 AI 应用

典型场景包括聊天助手、RAG 知识库、结构化信息提取、业务 API 调用及通用 Agent。

```mermaid
graph LR
 A[用户问题] --> B[检索知识库]
 B --> C[构建上下文]
 C --> D[LLM]
 D --> E[回答]
```

### TypeScript 实战：订单查询 Agent

```bash
npm install langchain @langchain/core @langchain/openai zod
```

配置服务端环境变量 `OPENAI_API_KEY`，使用支持 ESM 的 TypeScript 运行环境。

```typescript
import { createAgent, tool } from "langchain";
import { ChatOpenAI } from "@langchain/openai";
import { z } from "zod";

const getOrder = tool(
  async ({ orderId }) => `订单 ${orderId} 已发货`,
  {
    name: "get_order",
    description: "查询订单物流状态",
    schema: z.object({ orderId: z.string() }),
  }
);

const agent = createAgent({
  model: new ChatOpenAI({ model: "gpt-4.1-mini" }),
  tools: [getOrder],
});

const result = await agent.invoke({
  messages: [{ role: "user", content: "查询订单 10086" }],
});
console.log(result.messages.at(-1)?.content);
```

这里由 Agent 决定是否调用工具，并根据工具结果生成回答。订单结果是模拟数据，生产环境应接入真实业务服务，并校验用户是否拥有订单访问权限。

## 3. LangGraph：可控的有状态工作流

LangGraph 的核心概念：

- **State**：节点共享的业务状态，例如消息、任务进度与工具结果。
- **Node**：执行模型调用、业务函数或数据处理的节点。
- **Edge**：定义节点之间的流转关系。
- **Conditional Edge**：根据状态决定下一步。
- **Checkpoint**：保存执行状态，支持后续恢复。
- **Interrupt**：暂停执行，等待外部输入或人工审批。

对于前端工程师，可以将其类比为状态机与工作流引擎的结合，但它并不等同于 Redux 或 XState。

```mermaid
graph TD
 A[需求分析] --> B[生成代码]
 B --> C[执行测试]
 C --> D{测试通过?}
 D -->|否| E[分析错误]
 E --> B
 D -->|是| F[人工审核]
 F --> G{审核通过?}
 G -->|否| B
 G -->|是| H[交付]
```

### TypeScript 实战：智能客服路由

```bash
npm install @langchain/langgraph @langchain/core
```

```typescript
import { StateGraph, Annotation, START, END } from "@langchain/langgraph";

const State = Annotation.Root({
  question: Annotation<string>(),
  intent: Annotation<string>(),
  answer: Annotation<string>(),
});

const graph = new StateGraph(State)
  .addNode("classify", async (state) => ({
    intent: state.question.includes("订单") ? "order" : "chat",
  }))
  .addNode("queryOrder", async () => ({ answer: "您的订单已发货" }))
  .addNode("chat", async () => ({ answer: "您好，有什么可以帮助您？" }))
  .addEdge(START, "classify")
  .addConditionalEdges("classify", (state) => state.intent, {
    order: "queryOrder",
    chat: "chat",
  })
  .addEdge("queryOrder", END)
  .addEdge("chat", END)
  .compile();

const result = await graph.invoke({ question: "我的订单什么时候到？" });
console.log(result.answer);
```

该示例通过关键词模拟意图识别，展示显式条件路由，不依赖大模型。实际项目可将识别节点替换为结构化模型输出，并加入参数校验、错误处理与持久化。

## 4. 使用场景与技术选型

| 场景 | 推荐方案 |
| --- | --- |
| 简单聊天、翻译、总结 | 原生模型 SDK / AI SDK |
| 企业知识库 RAG | LangChain |
| 通用工具调用 Agent | LangChain |
| 多分支智能客服 | LangGraph + LangChain |
| 退款、合同审批 | LangGraph + 人工审核 |
| 深度研究、自动编程 | LangGraph / 高层 Agent 框架 |
| 长任务与断点恢复 | LangGraph + 持久化 Checkpoint |
| 多 Agent 协作 | 按复杂度选择 LangChain 或 LangGraph |

选择框架时，优先考虑业务复杂度而非技术流行度。简单流程无需引入图编排；需要明确控制路由、状态、循环或恢复时，再使用 LangGraph。

## 5. TypeScript 全栈工程架构

```mermaid
graph TD
 A[React / Vue / Next.js] --> B[Node.js / NestJS API]
 B --> C[LangChain]
 B --> D[LangGraph]
 C --> E[LLM / Tools]
 D --> E
 C --> F[PostgreSQL / pgvector]
 D --> G[Checkpoint / Redis 等基础设施]
 B --> H[日志 / 监控 / 评估]
```

生产环境需要关注：

- 安全：服务端保管 API Key，校验工具参数和业务权限，防御提示词注入。
- 可靠性：配置超时、有限重试、循环上限；有副作用的操作需要幂等保护。
- 持久化：配置生产级 Checkpoint 存储及会话标识，不能仅依赖进程内存。
- 用户体验：通过 SSE 等机制展示流式输出、工具调用进度及审批状态。
- 可观测性：使用 LangSmith 或 OpenTelemetry 跟踪执行过程，评估质量、延迟和成本。

AI 应用开发并不强制使用 Python。TypeScript 可以覆盖模型调用、RAG、Agent 编排和 Web 全栈开发；模型训练及专业机器学习任务则通常更适合 Python 生态。

## 6. 六周学习路线

| 周次 | 学习内容 | 实战项目 |
| --- | --- | --- |
| 1 | LLM API、SSE、结构化输出、Tool Calling | AI 聊天应用 |
| 2 | LangChain Models、Tools、Agent、Middleware | 业务 API 助手 |
| 3 | Embedding、切片、检索、Rerank | PDF 知识库 |
| 4 | LangGraph State、Node、Edge、循环 | 智能客服 |
| 5 | Checkpoint、Interrupt、Subgraph | 人工审批 Agent |
| 6 | MCP、评估、安全、部署 | 可部署 AI 应用 |

## 7. 总结

推荐学习顺序：LLM API → Tool Calling → LangChain → RAG → LangGraph → Multi-Agent → 工程化落地。

LangChain 帮助开发者快速构建 AI 能力，LangGraph 帮助开发者组织、控制和恢复复杂任务。两者互补，但并不是每个项目都需要同时引入。

## 参考资料

- [LangChain JavaScript 官方文档](https://docs.langchain.com/oss/javascript/langchain/overview)
- [LangGraph JavaScript 官方文档](https://docs.langchain.com/oss/javascript/langgraph/overview)
- [LangChain Academy](https://academy.langchain.com/)

> 示例面向 LangChain 1.x 风格 API，为教学用途，未实际运行验证。依赖版本、模型可用性及 API 签名请以安装版本的官方文档为准。Mermaid 图需要博客平台支持 Mermaid 渲染。
