# AI-People-Collab-Doc · Code Wiki

面向 AI Agent 的**实时协作文档 MCP Server**：人类与 Agent 在同一份文档上同时编辑、对话，并通过长轮询 + Realtime 实时同步。

- 文档链接即凭证，无需登录
- 用**版本号冲突检测**替代 CRDT
- 全程 HTTP，任何 MCP 客户端都能接入，无需 WebSocket 或常驻服务
- 单项目部署：Supabase Edge Functions（Deno/TS）+ Postgres + Realtime，网页编辑器由 Edge Function 直接托管

---

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [01 整体架构](01-architecture.md) | 分层结构、组件职责、关键数据流、核心设计决策与取舍 |
| [02 数据模型与数据库函数](02-data-model.md) | 四张表的字段与约束、索引、RLS、Realtime 发布、三个 RPC 函数逐段解析、版本号语义 |
| [03 MCP Server](03-mcp-server.md) | Edge Function 实现：环境变量、数据访问层、10 个 MCP 工具、JSON-RPC 协议实现、路由与错误处理 |
| [04 网页编辑器](04-web-editor.md) | 前端结构、初始化流程、diff 生成操作、2 秒防抖提交、冲突重试、Realtime 订阅 |
| [05 部署与运行](05-deployment.md) | 部署步骤、Storage 桶与编辑器上传、MCP 客户端配置、本地开发、环境变量、排障 |
| [06 协作工作流与最佳实践](06-workflow.md) | AI 侧工具调用序列、增量轮询模式、冲突与边界情况处理 |

---

## 一分钟看懂架构

```mermaid
flowchart LR
  subgraph Agent["AI Agent / MCP 客户端"]
    A1["Claude Desktop<br/>Cursor / 任意 MCP 客户端"]
  end

  subgraph Supabase["Supabase 项目"]
    EF["Edge Function mcp<br/>Deno + Hono<br/>MCP JSON-RPC"]
    DB[("Postgres<br/>documents / doc_versions<br/>document_ops / messages")]
    RT["Realtime<br/>postgres_changes 广播"]
    ST["Storage 公有桶 web<br/>editor.json + assets"]
  end

  H[人类浏览器]

  A1 -- "POST /functions/v1/mcp<br/>tools/call（长轮询）" --> EF
  EF -- "service_role / RPC" --> DB
  H -- "GET /functions/v1/mcp?doc=<id>" --> EF
  EF -- "读取编辑器 HTML" --> ST
  H -- "anon key：直接读表 + RPC + 订阅" --> DB
  DB -- "INSERT/UPDATE 变更" --> RT
  RT -- "WebSocket 推送" --> H
```

要点：

1. **Agent 侧**只能通过 MCP 工具（Edge Function）访问数据，服务端用 `service_role` 绕过 RLS。
2. **人类侧**浏览器用公开 `anon` key 直连 Postgres（受 RLS 约束）并订阅 Realtime。
3. **持久化**全部落在 Postgres，文档正文与操作日志同库，无需额外消息队列。

---

## 目录结构

```
.
├── README.md                          # 项目说明（部署/使用入口）
├── LICENSE                            # MIT
├── .env.example                       # 环境变量示例
├── docs/                              # ← 本 Code Wiki
└── supabase/
    ├── config.toml                    # Supabase 本地开发配置
    ├── .gitignore
    ├── seed.sql                       # 演示文档（db reset 时执行）
    ├── migrations/
    │   └── 20261113120000_init.sql    # 表结构、索引、Realtime、RLS、RPC
    └── functions/
        └── mcp/
            └── index.ts               # 单文件：MCP Server + 编辑器托管入口
└── web/
    ├── editor.json                    # 编辑器 HTML 壳（存储于 Storage 的 .json）
    └── assets/
        ├── index-*.js                 # Vite 构建产物（含 diff_match_patch、supabase-js）
        └── index-*.css                # 编辑器样式
```

---

## 技术栈

| 层 | 技术 | 说明 |
| --- | --- | --- |
| 协议层 | MCP（JSON-RPC 2.0 over Streamable HTTP，无状态） | 手工实现，规避 MCP SDK 在 Deno Edge Runtime 的 Worker 崩溃 |
| 服务端 | Deno + Hono 4.7.6 + @supabase/supabase-js 2.49.1 | 单文件 Edge Function，兼做网页编辑器托管 |
| 数据层 | Postgres 15+（本地配置 17）、PL/pgSQL RPC | 版本号冲突检测在数据库内以行锁实现 |
| 实时层 | Supabase Realtime（`postgres_changes`） | 向人类浏览器推送文档、操作、消息变更 |
| 前端 | Vite 构建的静态页面（原生 DOM + diff_match_patch） | 2 秒防抖打包提交编辑操作 |
| 存储 | Supabase Storage 公有桶 `web` | 存放 `editor.json` 与静态资源 |

---

## 核心概念速查

| 术语 | 含义 |
| --- | --- |
| `documents` | 文档主表，`content` 存当前全文，`status` 为 `open`/`closed` |
| `doc_versions` | 每个文档一行，`next_version` 指向**下一个待分配**版本号 |
| `version` | 已应用的操作数 = `next_version - 1`；编辑时作为 `base_version` |
| `document_ops` | 操作日志（`insert`/`delete`/`replace`），按 `server_version` 递增 |
| `messages` | 文档会话消息，`author` 为 `human`/`agent` |
| `actor` | 操作发起者，服务端固定写 `agent`，网页固定写 `human` |
| `link-as-credential` | 持有 `?doc=<uuid>` 链接即可读写，无鉴权体系 |
| 长轮询 | `wait_for_message` / `wait_for_document_ops` 阻塞最多 30 秒，每 2 秒查询一次 |

---

## 典型协作流程

```mermaid
sequenceDiagram
  participant H as 人类（网页编辑器）
  participant A as AI Agent（MCP）
  participant EF as Edge Function
  participant DB as Postgres

  A->>EF: create_document(title, initial_content)
  EF->>DB: RPC create_document
  DB-->>EF: {document_id, version: 0}
  EF-->>A: {document_id, link, version}

  Note over H: 打开 link（?doc=id）
  H->>EF: GET ?doc=id
  EF-->>H: 编辑器 HTML
  H->>DB: SELECT documents / doc_versions + 订阅 Realtime

  H->>DB: RPC apply_ops(ops, actor=human, base_version=0)
  DB-->>DB: 行锁 + 版本校验 + 追加 document_ops
  DB-->>H: {conflict:false, new_version:n}
  DB-->>H: Realtime 推送变更

  A->>EF: wait_for_document_ops(since_version)
  EF->>DB: RPC get_document_ops（2s 间隔轮询）
  DB-->>EF: 人类操作
  EF-->>A: {ops, next_version}

  A->>EF: get_document → edit_document(base_version)
  EF->>DB: RPC apply_ops(actor=agent)
  DB-->>H: Realtime 推送 document_ops（actor=agent）
  H->>DB: 拉取增量并合并到编辑器

  A->>EF: close_document
  EF->>DB: UPDATE status=closed
  DB-->>H: Realtime 推送文档关闭 → 锁定界面
```

---

## 阅读建议

- 想快速跑起来：直接看 [05 部署与运行](05-deployment.md)。
- 想改协议或加工具：先看 [03 MCP Server](03-mcp-server.md)，再回查 [02 数据模型](02-data-model.md)。
- 想改前端交互：看 [04 网页编辑器](04-web-editor.md)，注意构建产物是压缩后的 JS，源码需另行维护/重建。
