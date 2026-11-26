# 03 · MCP Server（Edge Function）

源文件：[`supabase/functions/mcp/index.ts`](../supabase/functions/mcp/index.ts)（单文件，约 940 行）

该文件包含三块内容，按出现顺序：

1. **数据库封装**（L11 ~ L242）：Supabase client、类型、数据访问函数；
2. **工具定义**（L245 ~ L683）：10 个 `ToolDefinition`；
3. **MCP 服务入口**（L686 ~ L939）：手写 JSON-RPC + Hono 路由。

## 1. 环境变量与客户端

| 变量 | 来源 | 用途 |
| --- | --- | --- |
| `SUPABASE_URL` | Edge Function 运行时自动注入 | 创建 client；拼接文档链接与 Storage 地址 |
| `SUPABASE_SERVICE_ROLE_KEY` | 自动注入 | 服务端可信入口，**绕过 RLS** |
| `WEB_URL` | 需 `supabase secrets set` | 代码中已定义但**未被实际使用** |

```ts
const supabase = createClient(SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, {
  auth: { persistSession: false, autoRefreshToken: false },
});
```

服务端不保存会话、不自动刷新 token，因为每次调用都是无状态的。

## 2. 类型定义

| 类型 | 对应 | 字段 |
| --- | --- | --- |
| `DocumentRow` | `documents` 表行 | `id, title, content, status, created_by, created_at, updated_at, closed_at` |
| `OpRecord` | `document_ops` 行 | `id, op_type, position, text, length, actor, server_version, created_at` |
| `MessageRow` | `messages` 行 | `id, document_id, author, content, created_at` |
| `CreateDocumentResult` | `create_document` RPC 返回 | `document_id, version` |
| `GetDocumentOpsResult` | `get_document_ops` RPC 返回 | `ops: OpRecord[], next_version` |
| `ApplyOpsResult` | `apply_ops` RPC 返回 | `conflict, new_version?, expected?, current?, error?` |
| `JsonSchema` | 工具的 JSON Schema | `type, properties, required, items, enum, minimum, anyOf...` |
| `ToolDefinition` | 工具注册项 | `name, description, inputSchema, handler` |
| `ToolResult` | MCP 工具返回 | `{ content: [{type:'text', text}], isError? }` |

## 3. 数据访问层函数

路径：[`index.ts#L95-L242`](../supabase/functions/mcp/index.ts#L95-L242)

| 函数 | 签名 | 实现要点 | 失败行为 |
| --- | --- | --- | --- |
| `createDocument` | `(title, initialContent) => Promise<CreateDocumentResult>` | 调 RPC `create_document`，`p_created_by='agent'` | 抛 `create_document 失败: ...` |
| `getDocument` | `(docId) => Promise<DocumentRow \| null>` | `documents.select('*').eq('id').maybeSingle()` | 抛 `查询文档失败: ...` |
| `getDocumentVersion` | `(docId) => Promise<number>` | 读 `doc_versions.next_version`，返回 `next_version - 1`；无记录返回 `0` | 抛 `查询版本失败: ...` |
| `getDocumentOps` | `(docId, sinceVersion = 0) => Promise<GetDocumentOpsResult>` | 调 RPC `get_document_ops` | 抛 `get_document_ops 失败: ...` |
| `applyOps` | `(docId, ops, actor, baseVersion) => Promise<ApplyOpsResult>` | 调 RPC `apply_ops`，返回原样 JSON | 抛 `apply_ops 失败: ...` |
| `closeDocument` | `(docId) => Promise<DocumentRow \| null>` | `update({status:'closed', closed_at, updated_at}).eq('id').select('*').maybeSingle()` | 抛 `关闭文档失败: ...` |
| `sendMessage` | `(docId, author, content) => Promise<MessageRow>` | `messages.insert(...).select('*').single()` | 抛 `发送消息失败: ...` |
| `getMessages` | `(docId, afterId = 0) => Promise<MessageRow[]>` | 按 `id` 升序；`afterId > 0` 时加 `.gt('id', afterId)` | 抛 `查询消息失败: ...` |

设计特点：

- **薄封装**：不缓存、不重试、不吞错，全部抛异常；
- **直接暴露数据库语义**：版本、增量游标都由上层工具解释；
- **无权限校验**：依赖 Edge Function 本身的可信入口 + service_role。

## 4. 辅助函数

| 函数 | 作用 |
| --- | --- |
| `textResult(text, isError=false)` | 构造 MCP 文本返回 |
| `jsonResult(data, isError=false)` | `JSON.stringify(data, null, 2)` 后包装成文本返回 |
| `sleep(ms)` | `setTimeout` Promise 化，供长轮询间隔使用 |
| `buildDocLink(docId)` | `<SUPABASE_URL>/functions/v1/mcp?doc=<id>` |
| `findTool(name)` | 线性查找工具 |

## 5. MCP 工具清单

全部 10 个工具注册在 `tools: ToolDefinition[]`（[#L320-L678](../supabase/functions/mcp/index.ts#L320-L678)）。每个工具的描述文本本身也是给 Agent 的使用说明，包含工作流建议。

### 5.1 工具总表

| # | 工具 | 必填参数 | 可选参数 | 返回 |
| --- | --- | --- | --- | --- |
| 1 | `create_document` | `title` | `initial_content` | `{document_id, link, version}` |
| 2 | `get_document` | `document_id` | — | `{title, content, status, version}` 或 `{error}` |
| 3 | `get_document_ops` | `document_id` | `since_version` | `{ops[], next_version}` |
| 4 | `edit_document` | `document_id, operations, base_version` | — | `{new_version}` / `{error, conflict, expected, current}` |
| 5 | `close_document` | `document_id` | — | `{success, content}` 或 `{error}` |
| 6 | `download_document` | `document_id` | — | `{title, content, markdown}` 或 `{error}` |
| 7 | `send_message` | `document_id, content` | — | `{message_id, created_at}` |
| 8 | `get_messages` | `document_id` | `after_id` | `{messages[]}` |
| 9 | `wait_for_message` | `document_id` | `after_id` | `{messages[], timeout}` |
| 10 | `wait_for_document_ops` | `document_id` | `since_version` | `{ops[], next_version, timeout}` |

### 5.2 编辑操作（`operations`）结构

`edit_document` 的 `operations` 是数组，元素为三选一（JSON Schema 用 `anyOf` 表达）：

```jsonc
// insert
{ "type": "insert", "position": 12, "text": "hello" }

// delete
{ "type": "delete", "position": 12, "length": 5 }

// replace
{ "type": "replace", "position": 12, "length": 5, "text": "hello" }
```

`position` 是基于 `get_document().content` 的字符偏移，从 0 开始；同批次内顺序应用。

### 5.3 逐工具说明

#### `create_document`

- Handler：`createDocument(title, initial_content ?? '')`，再拼 `link`；
- 描述里内置了完整的协作工作流（创建 → 等待消息 → 编辑 → 回复 → 关闭）；
- 返回 `version: 0`（`create_document` RPC 固定返回 0）。

#### `get_document`

- 两次查询：`getDocument` + `getDocumentVersion`；
- `version` 是编辑前必须获取的 `base_version`；
- 文档不存在返回 `isError: true` 的 JSON。

#### `get_document_ops`

- `since_version` 默认 0；
- 把数据库行字段 `op_type` 映射为对外字段 `type`；
- 返回 `next_version`，下一次轮询应传它作为 `since_version`（游标语义）。

#### `edit_document`

```ts
const result = await applyOps(documentId, operations, 'agent', baseVersion);
if (result.error)  return jsonResult({ error }, true);
if (result.conflict) return jsonResult({
  error: '版本冲突：文档已被其他人修改，请先调用 get_document_ops 同步增量后再重试',
  conflict: true, expected: result.expected, current: result.current,
}, true);
return jsonResult({ new_version: result.new_version });
```

- `actor` 固定 `'agent'`；
- 冲突返回 `isError: true`，但 `conflict: true` 让 Agent 能区分「重试即可」与「真错误」；
- 成功时 `new_version` 是下一次编辑的 `base_version`。

#### `close_document`

- 直接 update 表，不校验当前状态（对已关闭文档再次关闭也返回成功）；
- 返回最终全文 `content`，便于 Agent 立即导出。

#### `download_document`

- 仅读取，不做格式转换；`markdown` 字段与 `content` 相同（内容本身就是 Markdown 源码）。

#### `send_message`

- `author` 固定 `'agent'`；
- 返回 `message_id` 与 `created_at`。

#### `get_messages`

- `after_id` 默认 0，即取全部；
- 返回完整行对象（含 `document_id`、`author`、`content`、`created_at`）。

#### `wait_for_message`（长轮询）

```
MAX_WAIT_MS = 30_000
POLL_INTERVAL_MS = 2_000
循环：
  getMessages(docId, afterId) → 过滤 author === 'human'
  有则 { messages, timeout:false }
  否则 sleep 2s
超时：{ messages: [], timeout: true }
```

- **只返回人类消息**，Agent 自己发的消息不会触发唤醒；
- 超时是正常情况，Agent 应再次调用。

#### `wait_for_document_ops`（长轮询）

```
MAX_WAIT_MS = 30_000 / POLL_INTERVAL_MS = 2_000
循环：
  getDocumentOps(docId, sinceVersion) → 过滤 actor === 'human'
  有则返回映射后的 ops + next_version（timeout:false）
  否则 sleep 2s
超时：{ ops: [], next_version: sinceVersion, timeout: true }
```

- 依赖网页编辑器的 2 秒防抖：人停止输入约 2 秒后才会真正落库，因此实际感知延迟约为「防抖 + 最长 2 秒轮询」；
- `since_version` 应传当前已知版本（`get_document().version`）。

## 6. JSON-RPC 协议实现

### 6.1 常量

| 常量 | 值 |
| --- | --- |
| `PROTOCOL_VERSION` | `2025-06-18` |
| `SERVER_INFO` | `{ name: 'collab-doc-mcp', version: '1.0.0' }` |
| `SERVER_CAPABILITIES` | `{ tools: {} }` |
| CORS | 允许 `*`，方法 `GET, POST, DELETE, OPTIONS`，头含 `Mcp-Session-Id`、`Last-Event-ID` |

### 6.2 支持的方法

| 方法 | 处理函数 | 行为 |
| --- | --- | --- |
| `initialize` | `handleInitialize` | 返回 `protocolVersion/capabilities/serverInfo` |
| `notifications/initialized` | 内联 | 有 id 时返回 `{}`；无 id 时按通知静默 |
| `tools/list` | `handleToolsList` | 返回 `{ tools: [{name, description, inputSchema}] }` |
| `tools/call` | `handleToolsCall` | 校验 `name`，分发 handler，异常转 `-32603` |
| `ping` | 内联 | 返回 `{}` |
| 其它 | — | `-32601 Method not found` |

### 6.3 请求处理流水线

```mermaid
flowchart TD
  R[请求进入 app.all] --> M{"HTTP 方法"}
  M -- OPTIONS --> P[204 + CORS]
  M -- GET --> G{"有 ?doc= ?"}
  G -- 是 --> S[读 Storage editor.json<br/>返回 TEXT/HTML]
  G -- 否 --> HC[健康检查 JSON]
  M -- 其它非 POST --> E405[405 Method not allowed]
  M -- POST --> J[解析 JSON]
  J -- 失败 --> E32700[-32700 Parse error]
  J -- 成功 --> B[body 是否为数组 → 批量]
  B --> L[逐条请求]
  L --> V{"jsonrpc=2.0 且有 method?"}
  V -- 否 --> IR[-32600 Invalid Request]
  V -- 是 --> N{"id 为空?"}
  N -- 是 --> SKIP[视为通知，跳过]
  N -- 否 --> SW[switch method]
  SW --> R1[提取响应体]
  R1 --> L
  L -- 完成 --> ALL{"responses 为空?"}
  ALL -- 是 --> A202[202]
  ALL -- 否 --> OUT[单条返回对象 / 批量返回数组]
```

### 6.4 错误码

| 码 | 场景 |
| --- | --- |
| `-32700` | JSON 解析失败 |
| `-32600` | 非 JSON-RPC 2.0 或缺少 `method` |
| `-32601` | 未知方法 |
| `-32602` | `tools/call` 缺少 `name` / 工具不存在 |
| `-32603` | 工具执行异常（附 `stack`） |
| `-32000` | HTTP 方法不允许（附带 HTTP 405） |

注意：HTTP 状态码几乎恒为 200（除 405/204），错误通过 JSON-RPC `error` 表达；`isError` 属于工具结果，不改变 RPC 层状态。

### 6.5 为什么不用 MCP SDK

文件头注释给出明确理由：

> MCP SDK 的 `McpServer` 构造函数在 Supabase Edge Function 的 Deno 运行时中会引发不可捕获的 worker 崩溃（`WORKER_ERROR`），因此改用手动实现。

同时手写实现带来两个副作用：**无会话管理**（不返回 `Mcp-Session-Id`）与**无 SSE 流**（只返回普通 JSON，不支持 `text/event-stream`）。

## 7. HTTP 路由一览

| 方法 | 路径 | 响应 |
| --- | --- | --- |
| `OPTIONS` | `*` | `204` + CORS |
| `GET` | `?doc=<uuid>` | 从 `<SUPABASE_URL>/storage/v1/object/public/web/editor.json` 取 HTML，`Content-Type: TEXT/HTML; charset=utf-8`；取不到返回 404 |
| `GET` | 无 `?doc` | `{status:'ok', service, version, protocol}` 健康检查 |
| `POST` | `*` | JSON-RPC 处理（单条或批量） |
| 其它 | `*` | `405` |

`?doc=` 路由的两个非常规处理：

1. 编辑器以 `.json` 文件存 Storage，仅为绕过「禁止上传 HTML」的限制；
2. 返回大写 `TEXT/HTML` 以避开 Supabase 平台对 `text/html` 的 Content-Type 覆盖与 CSP 注入。

## 8. 入口与部署形态

```ts
Deno.serve(app.fetch);
```

- 无状态、无全局可变状态（除模块级常量与 client）；
- 冷启动需加载 `@supabase/supabase-js` 与 `hono` 两个 npm 依赖；
- 所有工具共用同一个 service_role client，因此**任何工具的越权风险等价于整库权限**，新增工具时务必谨慎。

## 9. 扩展新工具的步骤

1. 在数据访问层新增函数（若需要新 RPC，先写迁移）；
2. 在 `tools` 数组追加 `ToolDefinition`：`name`、给 Agent 看的 `description`、`inputSchema`、`handler`；
3. handler 内用 `jsonResult` / `textResult` 返回，错误用 `isError: true`；
4. 无需改路由与 `tools/list`（自动从数组生成）；
5. 同步更新 [工具清单](#5-mcp-工具清单) 与 [06 协作工作流](06-workflow.md)。
