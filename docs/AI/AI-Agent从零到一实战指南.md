# 从 0 到 1 学习 AI 应用与 Agent 开发：7 套免费教程和 8 周学习路线

**如果只选三套中文教程，按这个顺序学就够了。**

1. [LLM Universe](https://datawhalechina.github.io/llm-universe/) —— 学会调用大模型，做出第一个聊天应用。
2. [All-in-RAG](https://datawhalechina.github.io/all-in-rag/) —— 让 AI 查阅自己的文档，回答时附上出处。
3. [Hello-Agents](https://hello-agents.datawhale.cc/) —— 让 AI 调用工具，根据执行结果决定下一步。

有前端基础，可以用微软的 JavaScript 课程替代第一步。完全没写过代码，先补 Python。只想做知识库问答，学到第二步就可以开始做项目。

> **关于免费**　下列课程均可免费阅读。部分示例调用收费 API 或云服务。文末练习使用本机运行的模型，无需购买 API 额度，电脑需要有足够的内存和磁盘空间。

## 一、7 套免费教程怎么选

| 想解决的问题 | 教程入口 | 语言 | 建议用时 |
| --- | --- | --- | --- |
| 第一次写 AI 应用 | [LLM Universe](https://github.com/datawhalechina/llm-universe) | 中文 | 3～5 天 |
| 从零构建智能体 | [Hello-Agents](https://github.com/datawhalechina/hello-agents) | 中文 | 2～4 周 |
| 提高知识库回答准确率 | [All-in-RAG](https://github.com/datawhalechina/all-in-rag) | 中文 | 1～2 周 |
| 用前端技术开发 AI 产品 | [微软 Generative AI with JavaScript](https://github.com/microsoft/generative-ai-with-javascript) | 英文 | 5～7 天 |
| 学习 Agent 设计模式 | [微软 AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) | 有简体中文 | 选读 |
| 用 Python 练习工具调用 | [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) | 英文 | 选做练习 |
| 从编程基础开始 | [聪明办法学 Python](https://datawhalechina.github.io/learn-python-the-smart-way-v2/) | 中文 | 零基础预留 2～4 周 |

用时按每天约两小时估算。几套教程有重叠，下面标出了每套最值得学的部分。

## 二、每套教程重点学什么

### 1. LLM Universe｜做出第一个 AI 应用

[在线阅读](https://datawhalechina.github.io/llm-universe/) · [GitHub 源码](https://github.com/datawhalechina/llm-universe) · [PDF 下载页](https://github.com/datawhalechina/llm-universe/releases/tag/v1)

适合会一点 Python、还没接过大模型 API 的读者。课程围绕个人知识库助手展开，第一遍按三个任务学习。

| 任务 | 重点内容 | 完成标志 |
| --- | --- | --- |
| 发送一个问题 | API 请求、消息角色、响应解析 | 能在终端打印模型回答 |
| 约束回答格式 | 提示词、上下文、输出格式 | 能把一段日志整理成错误原因和排查建议 |
| 接入自己的文档 | 文档切分、向量检索、问答链 | 能指出答案来自哪份文件 |

**建议先做完一次完整问答。** 遇到检索不准的问题，再进入 All-in-RAG 对照学习。

### 2. Hello-Agents｜系统学习智能体开发

[在线阅读](https://datawhalechina.github.io/hello-agents/) · [国内访问](https://hello-agents.datawhale.cc/) · [GitHub 源码与目录](https://github.com/datawhalechina/hello-agents)

如果主要目标是 Agent 开发，重点读这套。第一遍先学第 1、3、4 章，亲手实现一次“选择工具 → 执行工具 → 读取结果 → 继续或结束”的循环。

| 章节 | 主要内容 | 第一遍怎么学 |
| --- | --- | --- |
| 第 1 章 | 初识智能体 | 理解 Agent 能做什么 |
| 第 2 章 | 智能体发展史 | 略读 |
| 第 3 章 | 大语言模型基础 | 重点看提示词和模型局限 |
| 第 4 章 | ReAct、Plan-and-Solve、Reflection | 动手实现 ReAct |
| 第 5 章 | Coze、Dify、n8n | 需要低代码原型时选读 |
| 第 6 章 | LangGraph 等框架 | 选一个框架复现第 4 章 |
| 第 7 章 | 自建 Agent 框架 | 理解模型、工具和执行器如何配合 |
| 第 8 章 | 记忆与检索 | 接入个人知识库 |
| 第 9 章 | 上下文工程 | 练习筛选历史消息 |
| 第 10 章 | MCP、A2A 等协议 | 先用 MCP 接一个工具 |
| 第 11 章 | 智能体强化学习 | 暂时跳过 |
| 第 12 章 | 智能体性能评估 | 测任务成功率和工具调用次数 |
| 第 13 章 | 智能旅行助手 | 与第 14 章二选一 |
| 第 14 章 | 自动化深度研究智能体 | 适合想做研究助手的读者 |
| 第 15 章 | 赛博小镇 | 对多智能体模拟感兴趣时选读 |
| 第 16 章 | 毕业设计 | 独立完成一个项目 |

### 3. All-in-RAG｜弄懂 Embedding、检索和重排

[在线阅读](https://datawhalechina.github.io/all-in-rag/) · [GitHub 源码](https://github.com/datawhalechina/all-in-rag)

RAG 指检索增强生成。用户提问后，应用先从文档里找证据，再把问题和证据一起交给大模型。先完成第 1 章的“四步构建 RAG”，之后按遇到的问题选章节。

| 现象 | 优先检查 | 对应章节 |
| --- | --- | --- |
| 回答只引用半句话，缺少前提 | 文档解析、切分边界 | 第 2 章 数据准备 |
| 同一个意思换种问法就搜不到 | Embedding 向量表示、索引 | 第 3 章 索引构建 |
| 找不到精确的文件名或错误码 | 关键词与向量混合检索 | 第 4 章 检索优化 |
| 正确段落排在第九，最终只使用前三段 | 尝试 Rerank 重排 | 第 4 章 检索优化 |
| 找到了正确证据，回答仍然不完整 | 上下文组织、输出格式 | 第 5 章 生成集成 |
| 改完参数，不知道效果有没有提升 | 固定测试集、比较前后结果 | 第 6 章 系统评估 |

**Embedding 和 Rerank 有什么区别？** 前者把问题和文档转成向量，帮助系统从大量文档中找出候选段落。后者逐条比较问题和候选段落，把更相关的证据排到前面。正确段落如果没进入候选集，重排也找不回来。

### 4. 微软 Generative AI with JavaScript｜前端开发者的起点

[课程目录与示例代码](https://github.com/microsoft/generative-ai-with-javascript)

熟悉 React、Vue 或 Node.js，可以沿用原来的技术栈。用同一个聊天页面完成四次迭代。

| 课次 | 学习内容 | 给页面加什么功能 |
| --- | --- | --- |
| 1～2 | 大模型基础、首个 AI 应用 | 输入问题并显示回答 |
| 3～4 | 提示词、结构化输出 | 把回答渲染成字段明确的卡片 |
| 5～6 | RAG、函数调用 | 展示来源和工具执行结果 |
| 7～8 | MCP 服务端与客户端 | 让不同客户端复用同一个工具 |

模型请求放在服务端。以后切换到带密钥的云端 API 时，密钥也能留在服务端。

### 5. 微软 AI Agents for Beginners｜补充设计模式

[GitHub 课程主页](https://github.com/microsoft/ai-agents-for-beginners) · [简体中文目录](https://github.com/microsoft/ai-agents-for-beginners/tree/main/translations/zh)

适合已经写过一个简单 Agent 的读者。优先看工具使用、任务规划和多智能体协作。练习时画出任务的每一步，标出哪些步骤始终固定、哪些需要根据工具结果做决定。

### 6. Hugging Face Agents Course｜跟着练工具调用

[官方免费课程](https://huggingface.co/learn/agents-course/unit0/introduction)

有 Python 基础就可以从第 1 单元开始，观察模型怎样选择函数、填写参数、读取结果。接着从 smolagents、LlamaIndex 和 LangGraph 中选一个复现同一任务，比较代码如何处理失败和重试。

### 7. 聪明办法学 Python｜补齐编程基础

[在线阅读](https://datawhalechina.github.io/learn-python-the-smart-way-v2/) · [GitHub 源码](https://github.com/datawhalechina/learn-python-the-smart-way-v2)

先掌握字符串、列表、字典、循环、函数和文件读取。用一道小题判断能否进入 AI 应用开发阶段：读取一篇 Markdown 文档，找出包含“发布”的所有行，打印行号和内容。能独立完成，就可以开始文末练习。

## 三、8 周学习计划

每周给同一个项目增加一项能力。以团队文档助手为例，第一版只回答“预览环境怎么发布”，最终版能查询最新构建状态，并在失败时查阅排障手册。

| 周次 | 学习重点 | 推荐资料 | 本周验收 |
| --- | --- | --- | --- |
| 1 | 模型 API、消息格式 | LLM Universe 或微软 JS 第 1～2 课 | 终端能完成一问一答 |
| 2 | 提示词、流式输出、JSON | 微软 JS 第 3～4 课 | 聊天页能逐步显示回答，断开后能重试 |
| 3 | 文档切分、向量索引 | All-in-RAG 第 1～3 章 | 回答附文件名和小节 |
| 4 | 混合检索、重排、评估 | All-in-RAG 第 4～6 章 | 用同一组 20 道题对比检索效果 |
| 5 | 工具调用、ReAct | Hello-Agents 第 4 章 | 能查询模拟构建记录和排障手册 |
| 6 | 工作流、记忆、上下文 | Hello-Agents 第 6～9 章 | 根据成功或失败走不同分支，有调用上限 |
| 7 | MCP、工具复用 | 微软 JS 第 7～8 课或 Hello-Agents 第 10 章 | 第二个客户端能调用已有工具 |
| 8 | 评估与交付 | Hello-Agents 第 12、16 章 | 他人能按 README 启动项目并复现测试 |

## 四、开发时查哪些官方文档

| 开发任务 | 文档入口 | 什么时候用 |
| --- | --- | --- |
| 本地运行模型 | [Ollama 对话接口](https://docs.ollama.com/api/chat) | 第一次调用模型 |
| 复用 OpenAI SDK | [Ollama 兼容接口](https://docs.ollama.com/api/openai-compatibility) | 把部分云端示例改成本地请求 |
| 开发聊天网页 | [Vercel AI SDK](https://ai-sdk.dev/docs/introduction) | 处理流式输出和消息状态 |
| 编写 Python 服务 | [FastAPI 中文教程](https://fastapi.tiangolo.com/zh/tutorial/) | 给前端提供问答接口 |
| 接入文档检索 | [Ollama Embeddings](https://docs.ollama.com/capabilities/embeddings) | 把文档和问题转成向量 |
| 开发智能体 | [LangChain](https://docs.langchain.com/) · [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) | 管理工具、状态与分支 |
| 连接外部工具 | [MCP](https://modelcontextprotocol.io/) | 多个客户端共用一套能力 |

## 五、如何免 API 费用做实战

第一周只需 Python 3、Ollama 和一个能在本机运行的对话模型。后续遇到具体需求，再逐步增加组件。

| 阶段 | 可选技术 | 用途 |
| --- | --- | --- |
| 本地问答 | Ollama + Qwen3 4B | 生成回答 |
| 文档检索 | BGE-M3 + FAISS 或 Chroma | 文本向量化和相似度搜索 |
| 检索优化 | BGE-Reranker-v2-m3 | 调整候选段落顺序 |
| 网页交互 | React + Next.js 或 Python + FastAPI 配合现有前端 | 提供聊天界面与服务端接口 |
| 多步任务 | LangGraph | 管理分支和重试 |

电脑资源有限时，可以先用下文的关键词搜索，不加载向量和重排模型。课程中依赖特定云服务的示例可能需要改写。

## 六、5 个可用于练手的项目

| 难度 | 项目 | 最小可交付版本 |
| --- | --- | --- |
| 入门 | AI 聊天助手 | 支持多轮对话、停止生成和重试 |
| 入门 | 简历分析助手 | 从虚构简历提取技能，并标出原文依据 |
| 进阶 | 个人知识库 | 导入 Markdown，回答附出处，缺少证据时说明情况 |
| 进阶 | 研究助手 | 汇总多份资料，列出冲突观点和各自来源 |
| 综合 | 智能客服 | 查询模拟订单、匹配规则，无法判断时转人工 |

## 附录 A：用两条笔记跑通第一次文档问答

先把项目缩小到两条虚构的团队笔记。这样一来，答案对不对、引用有没有依据，一眼就能看出来。

### 1. 准备本地模型

安装并启动 [Ollama](https://ollama.com/download)，在终端下载 [Qwen3 4B](https://ollama.com/library/qwen3:4b)。

```bash
ollama pull qwen3:4b
ollama list
```

如果终端提示无法连接，先确认 Ollama 应用正在运行。使用命令行安装的读者可以另开一个终端运行 `ollama serve`。如果换了其他本地模型，记得同步修改下方代码中的模型名。

### 2. 写一个能显示检索过程的问答程序

将下面的代码保存为 `ask.py`。它只使用 Python 3 标准库，通过 [Ollama 对话接口](https://docs.ollama.com/api/chat) 请求本地模型。

```python
import json
from urllib.request import Request, urlopen

notes = [
    ("发布手册 §1", ["预览", "发布"], "在项目根目录执行 npm run preview:deploy。"),
    ("排障手册 §2", ["失败", "日志"], "构建失败时先查看 build.log 的第一条错误。"),
]

question = input("问题：").strip()
hits = [
    f"[{source}] {body}"
    for source, keywords, body in notes
    if any(word in question for word in keywords)
]

if not hits:
    print("没有找到相关资料，请补充文档或换个问法。")
    raise SystemExit

context = "\n".join(hits)
print("检索结果：\n" + context)
payload = {
    "model": "qwen3:4b",
    "stream": False,
    "messages": [
        {"role": "system", "content": "只根据资料回答。每条结论标明来源。"
         "资料未说明的部分请明确说不知道，不要猜测。"},
        {"role": "user", "content": f"资料：\n{context}\n问题：{question}"},
    ],
}
request = Request(
    "http://localhost:11434/api/chat",
    data=json.dumps(payload).encode("utf-8"),
    headers={"Content-Type": "application/json"},
)
with urlopen(request, timeout=180) as response:
    print(json.load(response)["message"]["content"])
```

运行 `python3 ask.py`，每次输入一个问题。Windows 上也可以使用 `py ask.py`。示例里的发布命令是虚构文档内容，程序只会显示文字，不会执行命令。

### 3. 用四个问题找出程序的边界

| 输入 | 应当观察到什么 |
| --- | --- |
| 预览环境怎么发布？ | 命中发布手册，答案引用 §1 并给出原命令 |
| 预览发布失败，先看哪个日志？ | 同时命中两条资料，回答应指出 build.log 的第一条错误 |
| 生产发布需要谁审批？ | 虽然命中“发布”，资料却没写审批人，模型应明确说不知道 |
| 测试站点怎么上线？ | 关键词没有命中，程序直接提示缺少资料 |

第三题和第四题值得反复测。第三题考查模型能否识别证据不足，第四题暴露了关键词检索的局限。**先看程序打印出的检索结果，再判断该改检索逻辑还是改提示词。** 如果正确段落从未进入上下文，反复修改提示词也很难补救。

## 附录 B：从关键词搜索升级到 RAG

这时再读 [All-in-RAG](https://github.com/datawhalechina/all-in-rag)。先跟第一章做最小示例，然后按问题查阅第 2～6 章。准备十几篇 Markdown 文档，把上面的四个测试问题保留下来。

1. **切分文档。** 先按标题拆分，把文件名和小节标题保存在每段旁边。不要把命令和它的使用条件拆开。
2. **用 Embedding 找相似段落。** 参考 [Ollama 向量接口](https://docs.ollama.com/capabilities/embeddings)，用同一个向量模型处理文档和问题，按相似度取前几段。重测“测试站点怎么上线”，看能否找回发布手册。
3. **保留关键词检索。** 像 `build.log`、错误码和包名这样的精确标识符值得单独匹配。合并两路结果并去重，就能尝试混合检索。
4. **按需加入 Rerank。** 如果正确段落经常出现在前十名，却进不了发给模型的前三名，可以让重排模型重新比较问题和候选段落。候选里根本没有正确段落时，先查文档切分和召回。
5. **用同一批问题比较效果。** 准备 15 道有答案的问题和 5 道资料未覆盖的问题。分别记录前 3 段包含正确证据的题数、答案引用正确的题数，以及缺少证据时明确拒答的题数。

例如，15 道有答案的问题里有 12 道在前三段找到了证据，检索命中率就是 80%。这是计算示例。实际结果要用自己的文档测出来，同时记录响应耗时，再决定是否保留重排步骤。

## 附录 C：从文档问答升级到 Agent

现在问助手：“最近一次预览构建成功了吗？如果失败了，帮我查一下排障步骤。”

手册记录的是规则，构建状态会随时间变化。先在本地写两个只读函数，一个返回模拟的构建记录，另一个复用已有的文档检索。把函数名、参数和用途提供给模型，让它按需选择。

| 工具 | 输入示例 | 模拟返回值 |
| --- | --- | --- |
| `get_latest_build` | 环境为 preview | 编号 104，状态 failed，日志 build.log |
| `search_docs` | 构建失败怎么查日志 | 排障手册 §2，先看第一条错误 |

参考 [Ollama 工具调用示例](https://docs.ollama.com/capabilities/tool-calling) 实现循环。模型提出工具请求，程序检查工具名和参数，执行允许的函数，再把结果交回模型。练习时最多允许三轮工具调用，达到上限就报告已查到的信息和未完成的步骤。

把模拟状态从 `failed` 改成 `success`，再问一次相同的问题。如果助手仍然机械地给出失败排障步骤，就检查它是否真的读取了工具结果。最后再模拟一次查询超时，确认它能区分“查询失败”和“构建失败”。

如果项目始终只需要“搜文档、给答案”，保留固定的 RAG 流程就够了。等助手需要根据实时结果决定下一步，再引入 Agent 循环。等多个应用需要共用工具，再考虑用 MCP（模型上下文协议）统一接入。

### 怎样展示你的项目

演示时可以从同一个问题开始：“最近一次预览构建失败了吗？”先展示助手如何查询状态，再打开它引用的排障手册。最后断开模拟服务，让观众看到它会怎样处理未知状态。

在项目 README 里放上启动命令、示例文档、测试问题和一次真实的优化前后对比。哪怕最后保留了最简单的关键词检索，只要能用测试结果解释这个选择，读者就能看懂你解决了什么问题。

**今天就从那两条笔记开始。** 把它们换成自己熟悉的项目说明，写下三个有答案的问题和一个资料没有覆盖的问题。这四道题，既是第一个版本的验收标准，也是以后每次改动的回归测试。
