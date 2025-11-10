# OpenWebUI API - 完整参考文档

本文件为 OpenWebUI 服务器 API 提供全面且以源码为依据的参考说明，涵盖所有主要端点、推荐的客户端流程、请求/响应载荷与数据模式，帮助开发者构建集成与应用。

## 目录

1. [API 结构与约定](#api-structure--conventions)
2. [认证与错误处理](#authentication--error-handling)
3. [API 端点总览](#api-endpoint-tree)
4. [聊天与会话管理（/api/chats）](#chat--session-management-apichats)
5. [统一聊天补全（/api/chat/completions）](#unified-chat-completions-apichatcompletions)
6. [补全完成回调（/api/chat/completed）](#completion-finalization-apichatcompleted)
7. [文件与 RAG 管理（/api/v1）](#file--rag-management-apiv1)
8. [模型与提示管理](#model--prompt-management)
9. [管理员与系统端点](#admin--system-endpoints)
10. [Ollama 原生透传（/ollama）](#ollama-native-passthrough-ollama)
11. [OpenAI 兼容层（/v1）](#openai-compatibility-layer-v1)
12. [核心数据模式](#core-data-schemas)
13. [客户端流程与最佳实践](#client-flows--best-practices)
14. [附录：源码位置参考](#appendix-source-code-references)
15. [附录：curl 示例](#appendix-curl-examples)

<a id="api-structure--conventions"></a>

## API 结构与约定

OpenWebUI 的 API 依功能分层组织在不同前缀下：

- 主管理 API（`/api`）：驱动用户界面的管理类 API 均位于该前缀下，包括聊天会话管理、模型配置与管理功能。
- 文件与 RAG 管理（`/api/v1`）：文件上传与知识库（检索增强生成）相关端点集中在该命名空间，用于文档处理与向量索引。
- OpenAI 兼容层（`/v1`）：在该前缀下提供独立的、无状态的 OpenAI 兼容层，方便沿用 OpenAI 标准语义的外部集成。
- Ollama 集成（`/ollama`）：提供 Ollama 原生 API 的透传端点，便于直接访问其原生能力。

凡需要认证的请求，必须在请求头中携带有效的 Bearer Token：`Authorization: Bearer <token>`。

<a id="authentication--error-handling"></a>

## 认证与错误处理

### 认证要求

通过 FastAPI 的依赖 `get_verified_user` 强制认证。所有需要认证的端点，在缺失或无效 Token 时将返回 `401 Unauthorized`。模型与管理权限在不同层面进行校验，权限不足返回 `403 Forbidden`。

Bearer Token 可在 Web 界面「Settings > Account」中生成与管理，必须在所有受保护请求中提供。

### 常见 HTTP 状态码

API 遵循标准 HTTP 状态码约定：

- 成功：`200 OK` 表示请求成功；`201 Created` 表示成功创建资源（例如新聊天）；`204 No Content` 表示删除成功且无响应体。
- 客户端错误：`400 Bad Request`、`422 Unprocessable Entity` 表示载荷格式错误；`401 Unauthorized` 表示认证缺失或无效；`403 Forbidden` 表示权限不足；`404 Not Found` 表示资源不存在。
- 服务器错误：`5xx` 表示服务器端错误，通常源自上游模型适配器失败或内部故障。

### 错误响应格式

典型错误载荷结构一致：

```json
{
  "detail": "Error message"
}
```

<a id="api-endpoint-tree"></a>

## API 端点总览

### 主界面与管理端点（`/api`）

**聊天管理（`/api/chats`）**：
- `POST /api/chats/new` - 创建新聊天会话
- `GET /api/chats` - 列出用户的聊天会话
- `GET /api/chats/{chat_id}` - 获取指定聊天及完整历史
- `POST /api/chats/{chat_id}` - 以整体对象更新聊天（含消息）
- `DELETE /api/chats/{chat_id}` - 删除聊天会话

**聊天处理**：
- `POST /api/chat/completions` - 统一聊天补全端点（OpenAI 兼容）
- `POST /api/chat/completed` - 补全结束后的后处理触发

**模型管理（`/api/models`）**：
- `GET /api/models` - 列出可用模型及元数据
- `POST /api/models/pull` - 从注册表拉取/下载模型

**提示模板管理（`/api/prompts`）**：
- `GET /api/prompts` - 列出提示模板
- `POST /api/prompts` - 新建提示模板

**管理功能**：
- 用户管理（`/api/users`）- 列出、更新与删除用户（仅管理员）
- 系统管理（`/api/system`）- 重载配置与状态检查（仅管理员）

### 文件与 RAG 管理（`/api/v1`）

**文件操作（`/api/v1/files`）**：
- `POST /api/v1/files` - 以 multipart/form-data 上传文件
- `GET /api/v1/files` - 列出已上传文件
- `GET /api/v1/files/{id}/content` - 下载原始文件内容
- `DELETE /api/v1/files/{id}` - 删除已上传文件

**知识库操作（`/api/v1/knowledge`）**：
- `POST /api/v1/knowledge/create` - 新建知识库
- `GET /api/v1/knowledge` - 列出知识库
- `GET /api/v1/knowledge/{id}` - 获取知识库详情
- `POST /api/v1/knowledge/{id}/file/add` - 向知识库添加文件并生成向量
- `DELETE /api/v1/knowledge/{id}/delete` - 删除知识库及其向量索引

### 集成端点

**Ollama 透传（`/ollama`）**：
- `POST /ollama/api/generate` - Ollama 原生生成端点
- `POST /ollama/api/chat` - Ollama 原生聊天端点

**OpenAI 兼容（`/v1`）**：
- `GET /v1/models` - OpenAI 风格的模型列表
- `POST /v1/chat/completions` - OpenAI 兼容的聊天补全

<a id="chat--session-management-apichats"></a>

## 聊天与会话管理（/api/chats）

聊天管理端点负责持久化、可在 UI 中查看的聊天存储与编辑操作，支持跨会话保留历史记录。

### 创建新聊天会话

创建一个持久化的聊天记录，可选地用完整的消息历史进行初始化。

- 端点：`POST /api/chats/new`
- 认证：必需
- Content-Type：`application/json`

请求体（ChatForm）：

```json
{
  "model": "llama3.1:latest",
  "title": "可选的聊天标题",
  "system": "可选的系统提示",
  "messages": [
    {
      "role": "user",
      "content": "初始消息内容"
    }
  ]
}
```

响应：`201 Created` - 返回包含生成唯一标识的完整聊天对象。

### 列出用户聊天会话

检索属于当前认证用户的所有聊天会话的摘要对象。

- 端点：`GET /api/chats`
- 认证：必需

响应：`200 OK` - 返回聊天摘要对象数组，包含标识符、标题、模型与创建时间等信息。

### 获取完整聊天详情

检索包含完整消息历史与元数据的单个聊天对象。

- 端点：`GET /api/chats/{chat_id}`
- 认证：必需（需为所有者或管理员）

响应：`200 OK` - 返回完整聊天对象及所有消息与元数据。

### 更新聊天会话

以“整体对象”方式更新聊天：客户端通过发送完整的聊天结构进行消息修改。

- 端点：`POST /api/chats/{chat_id}`
- 认证：必需（需为所有者或管理员）

典型用法：要添加消息，先通过 GET 拉取聊天，向 messages 数组追加消息，再将完整更新后的聊天对象通过此端点 POST 回服务端。

响应：`200 OK` - 返回包含所有变更的更新后聊天对象。

### 删除聊天会话

永久删除指定聊天会话及其所有历史消息。

- 端点：`DELETE /api/chats/{chat_id}`
- 认证：必需（需为所有者或管理员）

响应：`204 No Content` - 删除成功，无响应体。

<a id="unified-chat-completions-apichatcompletions"></a>

## 统一聊天补全（/api/chat/completions）

该核心计算端点接收 OpenAI 风格的聊天请求，并智能路由到已配置的模型适配器（如 Ollama、OpenAI 代理、Arena 集成或本地模型实现）。除非显式通过 `chat_id` 关联到某个会话，否则该端点以无状态方式工作。

### 请求处理流程

- 认证与校验：使用 `get_verified_user` 进行认证，并校验调用者对指定模型的权限。
- 模型解析：从 `app.state.MODELS` 或请求提供的模型配置解析模型，并强制执行访问控制。
- 适配器选择：依据模型 `owned_by` 字段路由到相应后端：
  - `owned_by == "ollama"` 路由到内部 Ollama 适配器
  - `owned_by == "arena"` 启用 Arena/集成选择策略
  - `owned_by == "openai"` 或第三方值时转发到配置的上游提供方
- 补全生成：根据 `stream` 参数选择流式返回 tokens 或一次性 JSON 响应。
- 聊天关联：当提供 `chat_id` 时，将请求与持久化聊天存储关联，并保存助手回复。
- 后台任务调度：若请求中启用，将异步调度生成标题、创建标签与推荐追问等任务，并在完成后更新聊天记录。

### 请求参数

- 端点：`POST /api/chat/completions`
- 认证：必需
- Content-Type：`application/json`

核心参数：

- `model` (string, 必填)：指定用于生成的模型标识符。
- `messages` (array, 必填)：完整对话历史，数组元素为 Message 对象。
- `stream` (boolean, 选填)：为 true 时返回 SSE 流；未指定时默认 true。
- `chat_id` (string, 选填)：将请求与现有持久化聊天会话关联。
- `id` 或 `message_id` (string, 选填)：占位的助手消息 ID，用于更新特定消息记录（服务端规范字段名为 `id`）。
- `session_id` (string, 选填)：客户端会话标识，用于遥测与元数据追踪。

功能开关：

- `background_tasks` (object, 选填)：启用异步后处理，如 `{"title_generation": true, "tags_generation": true, "follow_up_generation": true}`。
- `features` (object, 选填)：启用附加能力，如 `code_interpreter`、`web_search`、`image_generation`、`memory` 等。
- `files` (array, 选填)：RAG 相关提示，指定集合或文件标识，如 `{"id":"...", "type":"collection"}`。

模型参数：兼容 OpenAI 的常见参数，如 `temperature`、`max_tokens`、`top_p`、函数调用配置等。

### 响应格式

非流式响应（`stream: false`）：返回 OpenAI ChatCompletion 格式的单一 JSON 对象：

```json
{
  "id": "cmpl-xxx",
  "object": "chat.completion",
  "created": 1710000000,
  "model": "llama3.1",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Generated response content"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 12,
    "completion_tokens": 34,
    "total_tokens": 46
  }
}
```

流式响应（`stream: true`）：以 Server-Sent Events（SSE）返回增量 token。客户端需要从 `data:` 事件中重组内容，并通过 `finish_reason` 或显式 `[DONE]` 事件判断完成。

<a id="completion-finalization-apichatcompleted"></a>

## 补全完成回调（/api/chat/completed）

该端点是许多 UI 工作流在收到完整助手消息（无论是否流式）后必须调用的关键生命周期步骤。它将触发服务端后处理管线，包括内容过滤、标题生成、标签创建、推荐追问、记忆写入以及最终消息持久化。

- 端点：`POST /api/chat/completed`
- 认证：必需

请求体：

```json
{
  "id": "assistant-message-uuid",
  "chat_id": "chat-session-uuid",
  "message": {
    "role": "assistant",
    "content": "Complete assistant reply text content"
  },
  "model": "llama3.1"
}
```

用途：告知服务器“助手回复已完成”，以便触发后台处理并持久化最终元数据。

响应：返回确认信息，或根据实现返回更新后的聊天与消息对象。

<a id="file--rag-management-apiv1"></a>

## 文件与 RAG 管理（/api/v1）

文件与 RAG 管理端点负责文档上传、知识库创建与向量索引，支持检索增强生成能力。它们统一挂载在 `/api/v1` 命名空间下。

### 文件管理操作

- 文件上传（`POST /api/v1/files`）：接收 multipart/form-data，返回文件元数据（ID、文件名、MIME、大小、上传时间）。
- 文件列表（`GET /api/v1/files`）：返回当前用户可访问的已上传文件列表。
- 文件内容获取（`GET /api/v1/files/{id}/content`）：提供原始文件内容下载或进一步处理。
- 文件删除（`DELETE /api/v1/files/{id}`）：永久删除已上传文件。

### 知识库操作

- 新建知识库（`POST /api/v1/knowledge/create`）：按指定名称与描述创建知识库并返回唯一 ID。
- 列出知识库（`GET /api/v1/knowledge`）：提供可用知识库的信息，如文档数量与创建时间。
- 知识库详情（`GET /api/v1/knowledge/{id}`）：返回具体知识库的详细信息，如索引状态与关联文件。
- 文件加入（`POST /api/v1/knowledge/{id}/file/add`）：将已上传文件加入知识库，触发嵌入生成与向量索引（通常异步）。
- 删除知识库（`DELETE /api/v1/knowledge/{id}/delete`）：删除知识库及其向量索引与嵌入。

### RAG 集成流程

典型流程为：通过文件端点上传文件，创建知识库进行组织，然后将文件加入知识库以触发嵌入与索引（多在后台异步执行）。在聊天补全中启用 RAG 时，客户端在请求中通过 `files` 参数引用知识库或集合 ID。后端检索管线会自动查询相关向量并将合适片段注入提示中，以提升回答质量与准确性。

<a id="model--prompt-management"></a>

## 模型与提示管理

### 模型管理（/api/models）

- 模型列表（`GET /api/models`）：返回已配置模型的详细信息，包括标识、名称、类型、归属与描述等元数据。
- 模型获取（`POST /api/models/pull`）：从配置的注册表启动模型下载与安装，需要提供模型标识与参数。

### 提示模板管理（/api/prompts）

- 模板列表（`GET /api/prompts`）：访问可复用的提示模板，供不同会话与上下文使用。
- 创建模板（`POST /api/prompts`）：新建可在后续聊天中复用的提示模板。

<a id="admin--system-endpoints"></a>

## 管理员与系统端点

这些端点需要更高权限，提供系统维护与用户管理的关键功能。

### 用户管理（/api/users）

- 用户列表（`GET /api/users`）：面向管理员的所有用户信息概览。
- 更新用户（`POST /api/users/{id}/update`）：管理员修改用户属性与权限。
- 删除用户（`DELETE /api/users/{id}`）：永久删除用户及其相关数据。

### 系统管理（/api/system）

- 重载配置（`POST /api/system/reload`）：无需重启即可触发服务配置与组件重载。
- 系统状态（`GET /api/system/status`）：提供健康检查与系统状态信息，用于监控与诊断。

<a id="ollama-native-passthrough-ollama"></a>

## Ollama 原生透传（/ollama）

Ollama 集成通过挂载在 `/ollama` 前缀下的路由，提供对其原生 API 的直接访问。既可供内部系统调用，也可供客户端直接使用。

- 原生生成端点（`POST /ollama/api/generate`）：按 Ollama 原生语义进行文本生成。
- 原生聊天端点（`POST /ollama/api/chat`）：按 Ollama 原生聊天格式与响应结构进行对话。

这些端点可被客户端直接调用，或在处理 `owned_by == "ollama"` 的模型请求时由统一补全路由系统内部调用。

<a id="openai-compatibility-layer-v1"></a>

## OpenAI 兼容层（/v1）

在 `/v1` 前缀下提供无状态的 API 路由，模拟 OpenAI 官方端点，便于与期望标准 OpenAI 行为的工具与应用无缝集成。

- 模型列表（`GET /v1/models`）：以 OpenAI 兼容格式返回模型信息，便于与现有应用集成。
- 聊天补全（`POST /v1/chat/completions`）：提供 OpenAI 风格的聊天补全功能，沿用标准路径与响应格式。

该兼容层使现有 OpenAI 集成无需改动即可与 OpenWebUI 协同工作，降低迁移与集成成本。

<a id="core-data-schemas"></a>

## 核心数据模式

### Message 对象结构

```json
{
  "role": "system" | "user" | "assistant",
  "content": "string"
}
```

### Chat 摘要对象

```json
{
  "id": "string",
  "title": "string",
  "model": "string",
  "created_at": "timestamp"
}
```

### 完整 Chat 对象

```json
{
  "id": "string",
  "title": "string",
  "model": "string",
  "system": "string (optional)",
  "messages": [
    // array of Message objects
  ],
  "metadata": {
    // optional additional properties
  }
}
```

### 文件上传结果

```json
{
  "id": "string",
  "filename": "string",
  "size": "number",
  "mimetype": "string",
  "uploaded_at": "timestamp"
}
```

### 知识库对象

```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "document_count": "number",
  "created_at": "timestamp"
}
```

<a id="client-flows--best-practices"></a>

## 客户端流程与最佳实践

### 流式与 Server-Sent Events

当设置 `stream: true` 时，`/api/chat/completions` 将以 SSE 形式返回 token 增量。客户端需重组 `data:` 分片为完整的助手消息，并通过 `finish_reason` 或最终哨兵标记判定完成。

### 助手占位消息处理

UI 通常会在发起生成请求前插入带唯一 ID 的助手占位消息。服务端的规范字段名为 `id`，客户端应在补全请求中传入相同 ID，以便服务端更新正确的占位记录。

### 补全后处理的必需调用

无论是否流式，客户端在拼装出完整助手回复后都应调用 `/api/chat/completed`，以触发必要的后处理流程（标题/标签生成、推荐追问、记忆写入等）。缺少此调用可能导致元数据缺失或跳过相关流程。

### 后台任务与功能管理

`background_tasks` 参数可安排异步后处理，如标题生成、标签创建、推荐追问等，结果会回写到聊天记录。`features` 参数可启用代码执行、网页搜索、图像生成与记忆等能力，但可能引入工具集成与额外延迟。

### RAG 实施指南

在通过 `files` 参数于补全请求中引用知识库或集合前，请确保上传文件已处理完成且知识库索引状态为 `status: processed`。嵌入与索引通常异步执行，客户端可通过轮询 `/api/v1/knowledge/{id}` 或文件列表端点确认处理状态后再发起 RAG 增强补全。

### 与 UI 兼容的聊天实现

要在 UI 中正确显示并具备完整功能，建议使用 `/api/chat/completions` 并携带 `chat_id` 参数发起补全，然后在收到并处理完整回复后调用 `/api/chat/completed` 完成流程。

<a id="appendix-source-code-references"></a>

## 附录：源码位置参考

API 结构由主应用文件中包含路由的方式确定：

### 核心 UI 与管理端点
```python
from open_webui.routers import chats
app.include_router(chats.router, prefix="/api", tags=["Chats"])
```

### 聊天补全处理器
```python
@app.post("/api/chat/completions")
async def chat_completion(...):
    # Central completion processing logic
```

### 文件与知识管理
```python
from open_webui.api.v1 import files, knowledge
app.include_router(files.router, prefix="/api/v1", tags=["Files"])
app.include_router(knowledge.router, prefix="/api/v1", tags=["Knowledge"])
```

### Ollama 集成
```python
from open_webui.routers import ollama
app.include_router(ollama.router, prefix="/ollama", tags=["Ollama"])
```

### OpenAI 兼容层
```python
from open_webui.routers import openai_router
app.include_router(openai_router, prefix="/v1", tags=["OpenAI-Compat"])
```

<a id="appendix-curl-examples"></a>

## 附录：curl 示例

### 完整聊天流程

步骤 1：创建聊天会话

```bash
curl -X POST "https://host/api/chats/new" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.1:latest",
    "title": "Photosynthesis Discussion",
    "messages": [
      {
        "role": "user",
        "content": "Explain photosynthesis in detail"
      }
    ]
  }'
```

步骤 2：生成补全

```bash
curl -X POST "https://host/api/chat/completions" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.1:latest",
    "messages": [
      {
        "role": "user",
        "content": "Explain photosynthesis in detail"
      }
    ],
    "stream": false,
    "chat_id": "<chat_id_from_step_1>"
  }'
```

步骤 3：完成回调

```bash
curl -X POST "https://host/api/chat/completed" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "<assistant_message_id>",
    "chat_id": "<chat_id_from_step_1>",
    "message": {
      "role": "assistant",
      "content": "<complete_assistant_response_text>"
    },
    "model": "llama3.1:latest"
  }'
```

### 流式实现模式

对于流式实现，客户端应以 `stream: true` 与占位 `id` 打开到 `/api/chat/completions` 的 SSE 连接。客户端需将 `data:` 分片重组为完整内容，随后以重组后的文本与原始 `id` 调用 `/api/chat/completed`，以完成处理流程。

以上文档为开发者提供与 OpenWebUI API 集成的关键信息，涵盖主要端点、数据模式与推荐实现范式，助力构建稳健的生产级应用。
