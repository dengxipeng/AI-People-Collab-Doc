# 01 · 整体架构

## 1. 项目定位

本项目解决的是「**AI 与人类在同一份文档上协作**」的问题：

```
AI 写初稿 → 人在网页上改 → AI 拉增量继续优化 → 关闭并导出全文
```

与 Google Docs 类产品的差异：

- 没有账号体系，**文档链接就是凭证**；
- 不做 CRDT，用**版本号 + 行锁**做乐观并发控制；
- Agent 侧不维持长连接，靠**30 秒长轮询**驱动交互；
- 整个后端是一个**单文件 Edge Function**，外加一份数据库迁移。

## 2. 组件与职责

| 组件 | 位置 | 职责 |
| --- | --- | --- |
| MCP Server | [`supabase/functions/mcp/index.ts`](../supabase/functions/mcp/index.ts) | 实现 MCP 协议（initialize / tools/list / tools/call）、承载 10 个工具、托管网页编辑器 HTML、健康检查 |
| 数据库结构 | [`supabase/migrations/20261113120000_init.sql`](../supabase/migrations/20261113120000_init.sql) | 建表、索引、Realtime 发布、RLS、三个业务 RPC |
| 演示数据 | [`supabase/seed.sql`](../supabase/seed.sql) | `db reset` 时插入一篇演示文档 |
| 网页编辑器 | [`web/editor.json`](../web/editor.json) + [`web/assets/`](../web/assets) | 人类侧 UI：Markdown 纯文本编辑 + 对话消息 + 实时同步 |
| 运行配置 | [`supabase/config.toml`](../supabase/config.toml) | 本地 Supabase 栈（API/DB/Realtime/Storage/Edge Runtime）配置 |

## 3. 分层视图

```mermaid
flowchart TB
  subgraph L1["接入层（两种客户端）"]
    MCPClient["MCP 客户端<br/>（Streamable HTTP）"]
    Browser["浏览器<br/>（网页编辑器）"]
  end

  subgraph L2["协议/服务层 — Edge Function mcp"]
    Router["Hono 单路由 app.all('*')"]
    JsonRpc["JSON-RPC 分发<br/>initialize / tools/list / tools/call / ping"]
    Tools["ToolDefinition[]<br/>10 个工具"]
    Dal["数据访问层<br/>createDocument / getDocument / applyOps ..."]
    Host["编辑器托管<br/>GET ?doc= → Storage"]
  end

  subgraph L3["数据层 — Postgres"]
    Tables["documents · doc_versions<br/>document_ops · messages"]
    Rpc["RPC：create_document<br/>get_document_ops · apply_ops"]
    Rls["RLS 策略（anon/authenticated）"]
  end

  subgraph L4["实时与存储"]
    Realtime["Realtime publication"]
    Storage["Storage 公有桶 web"]
  end

  MCPClient --> Router
  Browser --> Router
  Browser -- "anon key 直连 PostgREST/RPC" --> Tables
  Browser --> Rpc
  Router --> JsonRpc --> Tools --> Dal --> Rpc
  Dal --> Tables
  Host --> Storage
  Tables --> Realtime --> Browser
  Rls --- Tables
```

### 3.1 两种访问路径

**Agent 路径（受信任）**

1. `POST /functions/v1/mcp`，体为单个或批量 JSON-RPC 请求；
2. `tools/call` 经 `findTool` 分发到工具 handler；
3. handler 调用数据访问层函数，使用 `service_role` 客户端（**绕过 RLS**）；
4. 返回 MCP 规范的 `{ content: [{ type: 'text', text }] }`。

**人类路径（半开放）**

1. 浏览器打开 `GET /functions/v1/mcp?doc=<uuid>`，Edge Function 从 Storage 读取 `editor.json` 并返回（Content-Type 强制为 `TEXT/HTML`）；
2. `editor.json` 内的脚本把 `?doc=` 改写为 `#/doc/<uuid>`；
3. 前端用**公开 anon key** 直连 Supabase：读表、调 RPC、订阅 Realtime、插消息；
4. 权限完全由 RLS + `SECURITY DEFINER` 函数控制。

## 4. 关键运行流程

### 4.1 创建文档

```mermaid
sequenceDiagram
  participant A as Agent
  participant EF as Edge Function
  participant DB as Postgres
  A->>EF: tools/call create_document {title, initial_content}
  EF->>DB: rpc create_document
  Note over DB: INSERT documents<br/>INSERT doc_versions(next_version=1)
  DB-->>EF: {document_id, version: 0}
  EF-->>A: {document_id, link, version}
```

`link` 由 `buildDocLink()` 拼成 `<SUPABASE_URL>/functions/v1/mcp?doc=<id>`。

### 4.2 人类编辑与版本校验

```mermaid
sequenceDiagram
  participant H as 网页编辑器
  participant DB as Postgres
  H->>H: 输入 → 2s 防抖
  H->>H: diff_match_patch 生成 ops
  H->>DB: rpc apply_ops(doc, ops, 'human', base_version)
  Note over DB: SELECT documents FOR UPDATE<br/>SELECT doc_versions FOR UPDATE
  alt next_version-1 == base_version
    DB->>DB: 逐条应用 ops 到 content<br/>写 document_ops 并递增版本
    DB-->>H: {conflict:false, new_version}
  else 版本不一致
    DB-->>H: {conflict:true, expected, current}
    H->>H: 拉增量并重试（最多 5 次）
  end
```

### 4.3 Agent 等待与增量同步

- `wait_for_message`：每 2 秒查一次 `messages`，只返回 `author='human'` 的消息，最多 30 秒；
- `wait_for_document_ops`：每 2 秒调一次 `get_document_ops`，只返回 `actor='human'` 的操作，最多 30 秒；
- 超时返回 `timeout=true`，Agent 需再次调用以继续等待。

### 4.4 Realtime 推送

`documents`、`document_ops`、`messages` 三张表加入 `supabase_realtime` publication。浏览器订阅三条通道：

| 通道 | 表/事件 | 用途 |
| --- | --- | --- |
| `doc-ops:<id>` | `document_ops` INSERT（`actor='agent'`） | 触发拉取增量并合并进编辑器 |
| `doc-status:<id>` | `documents` 任意变更（`status='closed'`） | 锁定编辑与发送 |
| `doc-messages:<id>` | `messages` INSERT | 追加消息气泡 |

## 5. 核心设计决策与取舍

### 5.1 用版本号替代 CRDT

- `doc_versions.next_version` 是唯一版本水位，`version = next_version - 1`；
- 每次 `apply_ops` 对 `documents` 与 `doc_versions` 行加 `FOR UPDATE`，天然串行化同一文档的写入；
- 冲突时直接拒绝并返回 `expected/current`，由调用方同步增量后重试；
- 代价：操作粒度为字符偏移量，**长事务/大量并发编辑下会频繁冲突**；冲突后需重新计算位置。

### 5.2 字符偏移量操作模型

操作类型仅三种：`insert` / `delete` / `replace`，均基于**当时正文的字符偏移**（从 0 开始）。`apply_ops` 按数组顺序逐个应用，后一个操作的位置基于前一个操作应用后的文本计算。

### 5.3 长轮询而非 WebSocket（Agent 侧）

- 任何 MCP 客户端都只支持「请求-响应」，无法接收服务端推送；
- 30 秒阻塞 + 2 秒轮询在免费层与典型客户端超时之间取得平衡；
- 代价：空轮询产生数据库读放大，且等待期间占用一次函数调用。

### 5.4 无状态 MCP + 手写 JSON-RPC

代码注释明确说明：MCP SDK 的 `McpServer` 在 Supabase Edge Function 的 Deno Runtime 会触发不可捕获的 `WORKER_ERROR`，因此：

- 手工实现 `initialize` / `notifications/initialized` / `tools/list` / `tools/call` / `ping`；
- 协议版本 `2025-06-18`，能力仅声明 `tools`；
- 不生成 `Mcp-Session-Id`，不维护会话状态（stateless）；
- 支持 JSON-RPC 批量请求；通知（无 id）静默处理，全部为通知时返回 `202`。

### 5.5 文档链接即凭证

- RLS 策略对 `anon` 开放：`documents` 可 select/update，`document_ops`/`doc_versions`/`messages` 可 select，`messages` 可 insert；
- 三个 RPC 以 `SECURITY DEFINER` 创建并 `grant execute` 给 `anon`；
- 结果是：**任何拿到 UUID 的人都能读写该文档**。这是有意的产品取舍，不适合敏感数据。

### 5.6 编辑器托管与 Content-Type 绕过

Supabase 平台会覆盖 `text/html` 响应并注入 CSP，因此：

- 编辑器 HTML 以 `editor.json` 形式存入 Storage 公有桶（绕开 HTML 上传限制）；
- Edge Function 读取后以 `Content-Type: TEXT/HTML; charset=utf-8`（大写）返回，浏览器不区分大小写，仍按 HTML 渲染。

## 6. 已知限制与注意事项

| 项 | 说明 |
| --- | --- |
| 前端源码缺失 | `web/` 只有 Vite 构建产物；`editor.json` 中硬编码了演示项目的 Storage URL 与 anon key |
| `WEB_URL` 未使用 | 环境变量已定义但 `buildDocLink()` 实际使用 `SUPABASE_URL` |
| 注释与实现不一致 | `index.ts` 中「全部 8 个工具」为过时注释，实际为 10 个 |
| 无鉴权/无配额 | 链接泄露即数据泄露；长轮询可被滥用 |
| anon 可 update documents | RLS 允许直接 update，但网页代码实际只走 `apply_ops` RPC |
| 无审计与清理 | `document_ops` 永久增长，无归档策略 |
| 单文档串行写 | 行锁使并发编辑退化为排队，热点文档吞吐受限 |
