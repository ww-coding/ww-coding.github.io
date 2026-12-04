---
title: Models
icon: microchip
category:
  - 人工智能
tag:
  - LangChain
  - 大模型
---

# Models

Chat Model 是 Agent 的**推理引擎**：它决定调用哪个工具、怎么理解工具结果、什么时候给出最终答案。模型本身的能力上限，直接决定 Agent 的可靠性，所以在 LangChain 里先把模型用明白，是最划算的一步。

官方把模型能力归为四类：**工具调用（tool calling）**、**结构化输出（structured output）**、**多模态（multimodal）**、**推理（reasoning）**。

模型有两种用法，接口是同一套：

- **配合 Agent**：在 `create_agent` 里指定模型，由 Agent 循环负责工具执行。
- **独立调用**：不带 Agent，直接做生成、分类、抽取等任务。

## 1. 初始化

统一入口是 `init_chat_model`，也可以用 provider 专用的类（`ChatOpenAI`、`ChatAnthropic`……）。两种写法等价，推荐前者，换供应商时改动最小。

```bash
pip install -U "langchain[openai]"
```

```python init_chat_model
import os
from langchain.chat_models import init_chat_model

os.environ["OPENAI_API_KEY"] = "sk-..."

model = init_chat_model("gpt-5.5")
response = model.invoke("Why do parrots talk?")
```

```python Model Class
import os
from langchain_openai import ChatOpenAI

os.environ["OPENAI_API_KEY"] = "sk-..."

model = ChatOpenAI(model="gpt-5.5")
```

几个要点：

- 模型名可以直接写成 `provider:model`，例如 `init_chat_model("azure_openai:gpt-5.5")`、`init_chat_model("google_genai:gemini-3.7-flash")`。provider 不写时由 LangChain 推断。
- 各家的包是**独立 provider 包**，用到哪个装哪个：`langchain-openai`、`langchain-anthropic`、`langchain-google-genai`、`langchain-aws`、`langchain-openrouter` 等，也可以装 `langchain[openai]` 这种 extras 形式。
- provider 包会把模型名**原样透传**给厂商 API，所以厂商出新模型不需要等 LangChain 发版。
- 常见 provider 对照：OpenAI `gpt-5.5`、Anthropic `claude-sonnet-4-6`、Azure `azure_openai:gpt-5.5`、Gemini `google_genai:gemini-3.7-flash`、Bedrock `us.anthropic.claude-sonnet-4-6`（要配 `model_provider="bedrock_converse"`）、OpenRouter `model_provider="openrouter"`。

## 2. 常用参数

| 参数 | 作用 |
| --- | --- |
| `model` | 模型名，或 `provider:model` 组合写法 |
| `api_key` | 厂商密钥，通常走环境变量 |
| `temperature` | 随机性，越高越有创造性，越低越稳定 |
| `max_tokens` | 限制输出长度 |
| `timeout` | 单次请求最长等待秒数 |
| `max_retries` | 失败重试次数，**默认 6** |

```python
model = init_chat_model(
    "claude-sonnet-4-6",
    temperature=0.7,
    timeout=30,
    max_tokens=1000,
    max_retries=6,
)
```

### 连接韧性（容易被忽略）

- 重试采用**指数退避 + 抖动**，默认 6 次。
- 会自动重试：网络错误、限流 `429`、服务端错误 `5xx`。
- **不会**重试：`401`（未授权）、`404` 这类客户端错误——重试也没意义，配置错了就是错了。
- 网络不稳或 Agent 任务很长时，调大到 `max_retries=10~15`，并配合 checkpointer 保住进度。

## 3. 三种调用方式

| 方法 | 说明 | 返回 |
| --- | --- | --- |
| `invoke()` | 等模型生成完整回复 | 一个 `AIMessage` |
| `stream()` | 边生成边返回 | 多个 `AIMessageChunk` |
| `batch()` | 并行发多组请求 | 结果列表 |

`invoke()` 既可以传单条字符串，也可以传消息列表（对话历史）。消息列表支持字典和消息对象两种写法：

```python Dictionary format
conversation = [
    {"role": "system", "content": "You are a helpful assistant that translates English to French."},
    {"role": "user", "content": "Translate: I love programming."},
    {"role": "assistant", "content": "J'adore la programmation."},
    {"role": "user", "content": "Translate: I love building applications."},
]
response = model.invoke(conversation)
```

```python Message objects
from langchain.messages import HumanMessage, AIMessage, SystemMessage

conversation = [
    SystemMessage("You are a helpful assistant that translates English to French."),
    HumanMessage("Translate: I love programming."),
    AIMessage("J'adore la programmation."),
    HumanMessage("Translate: I love building applications."),
]
response = model.invoke(conversation)
```

::: tip 返回的是字符串？
说明用的是老的补全型 LLM，而不是 chat model。Chat model 的类名都以 `Chat` 开头（如 `ChatOpenAI`），返回 `AIMessage`。
:::

`batch()` 是**客户端并行**，和厂商的批量推理 API 是两回事。想按完成顺序取结果用 `batch_as_completed()`（结果可能乱序，每条带输入下标），并可用 `max_concurrency` 限制并发：

```python
model.batch(
    list_of_inputs,
    config={"max_concurrency": 5},
)
```

## 4. 流式输出

`stream()` 返回一个迭代器，逐块吐出内容，长回复的体验提升非常明显：

```python Basic text streaming
for chunk in model.stream("Why do parrots have colorful feathers?"):
    print(chunk.text, end="|", flush=True)
```

**关键机制：chunk 可以相加。** 每个 `AIMessageChunk` 都能通过 `+` 累加成完整的 `AIMessage`，累加结果和 `invoke()` 的返回值等价，可以照样塞回对话历史：

```python Construct an AIMessage
full = None  # None | AIMessageChunk
for chunk in model.stream("What color is the sky?"):
    full = chunk if full is None else full + chunk
    print(full.text)

# The
# The sky
# The sky is
# The sky is typically
# The sky is typically blue

print(full.content_blocks)
# [{"type": "text", "text": "The sky is typically blue..."}]
```

流里不止有文本。用 `content_blocks` 可以按块类型分流处理推理内容和工具调用：

```python Stream tool calls, reasoning, and other content
for chunk in model.stream("What color is the sky?"):
    for block in chunk.content_blocks:
        if block["type"] == "reasoning" and (reasoning := block.get("reasoning")):
            print(f"Reasoning: {reasoning}")
        elif block["type"] == "tool_call_chunk":
            print(f"Tool call chunk: {block}")
        elif block["type"] == "text":
            print(block["text"])
```

::: warning 流式是「全链路」的事
只要链路上有一环必须先拿到完整输出才能继续（例如要先整段存内存再处理），流式就断在那里。设计 Agent 时这条最先确认。
:::

### Streaming events：按语义事件流式

除了 `stream()`，还可以用 `astream_events()` 订阅**语义事件**。好处是不用自己判断块类型，按事件名过滤即可，而且它会在后台把完整消息聚合好：

```python
async for event in model.astream_events("Hello"):

    if event["event"] == "on_chat_model_start":
        print(f"Input: {event['data']['input']}")

    elif event["event"] == "on_chat_model_stream":
        print(f"Token: {event['data']['chunk'].text}")

    elif event["event"] == "on_chat_model_end":
        print(f"Full message: {event['data']['output'].text}")
```

输出形如：

```txt
Input: Hello
Token: Hi
Token:  there
Token: !
Token:  How
Token:  can
Token:  I
...
Full message: Hi there! How can I help today?
```

三个事件对应一次模型调用的生命周期：`on_chat_model_start`（输入）→ `on_chat_model_stream`（逐 token）→ `on_chat_model_end`（完整消息）。注意这是**异步**接口，要放在 `async` 函数里 `async for`。

### Auto-streaming：没写 stream 也会流

这是 LangChain 里很实用、但常常被忽略的机制：

- 在 LangGraph Agent 的节点里直接写 `model.invoke()`，如果整个应用运行在流式模式下，LangChain 会**自动切到内部流式**。
- 对调用方来说返回值不变，仍然是 `invoke()` 的结果。
- 但它会在过程中触发回调系统的 `on_llm_new_token` 事件，于是 LangGraph 的 `stream()` / `astream_events()` 就能实时冒出模型的输出。

也就是说，你不需要为了「整体能流」而把所有模型调用改写成 `stream()`。

## 5. 工具调用

工具 = **schema**（名称、描述、参数定义）+ **真正执行的函数**。「function calling」是同一个东西的另一种叫法。

用户与模型之间最基本的工具调用流程是这样的：

```mermaid
%%{init: {"sequence": {"messageAlign": "left"}}}%%
sequenceDiagram
    participant U as 用户
    participant M as 模型
    participant T as 工具

    U->>M: "旧金山和纽约的天气怎么样？"
    M->>M: 分析请求，决定需要哪些工具

    par 并行工具调用
        M->>T: get_weather("旧金山")
        M->>T: get_weather("纽约")
    end

    par 工具执行
        T-->>M: 旧金山天气数据
        T-->>M: 纽约天气数据
    end

    M->>M: 整合结果，生成回复
    M->>U: "旧金山：72°F 晴，纽约：68°F 多云"
```

流程要点：模型先分析请求决定调哪些工具 → **并行**发起多个工具调用 → 工具**并行**执行并回传结果 → 模型整合结果生成最终回复。这也是为什么工具描述（docstring）写清楚很重要。

用 `bind_tools()` 把工具绑到模型上，模型会在后续调用中自行决定是否调用：

```python Binding user tools
from langchain.tools import tool

@tool
def get_weather(location: str) -> str:
    """Get the weather at a location."""
    return f"It's sunny in {location}."

model_with_tools = model.bind_tools([get_weather])

response = model_with_tools.invoke("What's the weather like in Boston?")
for tool_call in response.tool_calls:
    print(f"Tool: {tool_call['name']}")
    print(f"Args: {tool_call['args']}")
```

几个关键点：

- 模型返回的是**调用请求**，不是执行结果。独立使用时要自己执行工具、把结果（`ToolMessage`，带 `tool_call_id`）回传给模型；用 Agent 则由 Agent 循环代劳。
- **强制调用**：`bind_tools([t], tool_choice="any")` 强制调任意工具，`tool_choice="tool_1"` 强制调指定工具。
- **并行调用**：多数模型默认支持一轮调多个工具，可用 `parallel_tool_calls=False` 关掉（OpenAI、Anthropic 支持该开关）。
- **流式下的工具调用**：工具调用通过 `ToolCallChunk` 逐步拼出来，`chunk.tool_call_chunks` 能看到 name/id/args 一片片到达，把 chunk 累加即可得到完整 `tool_calls`。
- **服务端工具**：部分厂商支持在服务端执行工具（联网搜索、代码解释器等），一次对话轮次内完成，返回内容里带 `server_tool_call` / `server_tool_result` 块，**不需要**自己补 `ToolMessage`。

## 6. 结构化输出

用 `with_structured_output()` 约束输出格式，支持三种 schema：

```python Pydantic
from pydantic import BaseModel, Field

class Movie(BaseModel):
    """A movie with details."""
    title: str = Field(description="The title of the movie")
    year: int = Field(description="The year the movie was released")
    director: str = Field(description="The director of the movie")
    rating: float = Field(description="The movie's rating out of 10")

model_with_structure = model.with_structured_output(Movie)
response = model_with_structure.invoke("Provide details about the movie Inception")
print(response)  # Movie(title="Inception", year=2010, ...)
```

- **Pydantic**：能力最全，带字段校验、描述、嵌套结构，输出是对象。
- **TypedDict**：更轻量，不做运行时校验，输出是字典。
- **JSON Schema**：控制力最强、可跨语言，需要 `method="json_schema"`。

三个注意点：

- `method` 参数决定实现方式：`json_schema`（厂商原生结构化输出）、`function_calling`（借工具调用实现）、`json_mode`（只保证是合法 JSON，schema 得写在提示词里）。支持情况依厂商而定。
- `include_raw=True` 可以同时拿到解析后的结果和原始 `AIMessage`（用来读 token 用量等元数据），返回 `{"raw": ..., "parsed": ..., "parsing_error": ...}`。
- 校验能力：Pydantic 自动校验，TypedDict / JSON Schema 需要自己校验。

## 7. 进阶速查

| 主题 | 要点 |
| --- | --- |
| **Model profiles** | `model.profile` 暴露能力字典（`max_input_tokens`、`image_inputs`、`tool_calling` 等），需要 `langchain>=1.1`。数据来自 [models.dev](https://models.dev/)，可传 `profile=` 覆盖或用 `langchain-model-profiles` 刷新。目前是 beta，格式可能变 |
| **多模态** | 通过 content blocks 传入图片/音频/视频；支持跨厂商标准格式、OpenAI 格式、厂商原生格式。部分模型还能**返回**多模态内容 |
| **推理（reasoning）** | `content_blocks` 里 `type == "reasoning"` 的块就是思考过程；`reasoning_effort="high"` 控制投入程度，支持的档位查 `model.profile["reasoning_effort_levels"]` |
| **本地模型** | 用 Ollama 跑本地 chat / embedding 模型，适合数据隐私敏感或想省成本的场景 |
| **提示词缓存** | 三层：厂商隐式缓存（无需配置）、厂商显式控制（`prompt_cache_key`、`cache_control`、`cachePoint`）、Agent 中间件（如 `AnthropicPromptCachingMiddleware`）。通常有最小 token 门槛 |
| **异常处理** | `langchain_core.exceptions` 提供标准异常（`ModelRateLimitError`、`ModelTimeoutError`、`ContextOverflowError` 等），同时继承厂商 SDK 异常；每个异常带 `is_retryable`，重试中间件默认参考它 |
| **限流** | 初始化时传 `rate_limiter`，内置 `InMemoryRateLimiter`（`requests_per_second`、`max_bucket_size` 控制突发）。注意它只限**请求数**，不限请求体大小 |
| **自定义入口** | OpenAI 兼容 API（Together AI、vLLM 等）用 `base_url`；HTTP 代理按厂商支持配置（如 `openai_proxy`）。OpenRouter / LiteLLM 建议用各自专用集成 |
| **Token 统计** | 用量在 `AIMessage` 上；跨模型汇总用 `UsageMetadataCallbackHandler` 或 `get_usage_metadata_callback()` |
| **运行时配置** | `config` 支持 `run_name`、`tags`、`metadata`、`callbacks`、`max_concurrency`、`recursion_limit`；`tags`/`metadata` 会被子调用继承，`run_name` 不会 |
| **可配置模型** | `init_chat_model(temperature=0)` 后可在调用时用 `config={"configurable": {"model": "..."}}` 临时换模型；配合 `configurable_fields` + `config_prefix` 可在一条链里放多个模型 |
| **动态选模型** | 用 `@wrap_model_call` 中间件按 `request.state` 选模型（例如消息数 > 10 才上高级模型），实现路由与成本优化。注意：**预绑定**（已 `bind_tools`）的模型不支持结构化输出 |

## 8. 踩过的坑

1. **别把密钥写进代码**，用环境变量或 `.env`。
2. **`401` 不会重试**——报这个错先去查 key 和 base_url，别怪重试策略。
3. **流式要全链路支持**，中间任何一环要求完整输出都会打断流。
4. **`astream_events()` 是异步的**，同步代码里用不了。
5. **结构化输出 + 动态选模型**时，模型不能是预绑定的。
6. **模型名迭代很快**，官方示例里的名字只是示例，实际以厂商当前可用模型为准。

## 参考

- [Models（官方原文，含本文的 streaming events 一节）](https://docs.langchain.com/oss/python/langchain/models#advanced-streaming-topics:streaming-events)
- [模型集成总览](https://docs.langchain.com/oss/python/integrations/providers/overview)
- [Messages 指南（消息类型与 content blocks）](https://docs.langchain.com/oss/python/langchain/messages)
- [工具调用指南](https://docs.langchain.com/oss/python/langchain/tools)
- [结构化输出指南](https://docs.langchain.com/oss/python/langchain/structured-output)
