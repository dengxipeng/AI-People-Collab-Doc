# 05 · 部署与运行

## 1. 部署产物一览

| 产物 | 来源 | 目标 |
| --- | --- | --- |
| 数据库结构 + RPC | `supabase/migrations/*.sql` | Supabase Postgres |
| 演示数据（可选） | `supabase/seed.sql` | 同上 |
| Edge Function `mcp` | `supabase/functions/mcp/index.ts` | Supabase Edge Functions |
| 编辑器静态文件 | `web/editor.json`、`web/assets/*` | Storage 公有桶 `web` |

运行时依赖两个 npm 包，由 Deno 直接拉取（无需 `package.json`）：

- `npm:@supabase/supabase-js@2.49.1`
- `npm:hono@4.7.6`

## 2. 前置条件

- 一个 Supabase 项目（免费层可跑通）
- Node.js（用于安装 Supabase CLI）
- Supabase CLI 已登录并可访问项目

## 3. 部署步骤

### 3.1 关联项目

```bash
npm install -g supabase
supabase login
supabase link --project-ref <your-project-ref>
```

### 3.2 应用数据库迁移

```bash
supabase db push
```

> `db push` 只执行 `migrations/`，**不会执行 `seed.sql`**。`seed.sql` 仅在本地 `supabase db reset` 时运行。若要在云端插入演示文档，需在 SQL Editor 手动执行 `seed.sql` 的内容。

替代方案：把 [`supabase/migrations/20261113120000_init.sql`](../supabase/migrations/20261113120000_init.sql) 全文粘贴到 Dashboard → SQL Editor 执行。

### 3.3 部署 Edge Function

```bash
supabase functions deploy mcp
```

MCP 客户端通常**不带 Supabase 的 JWT**。若客户端收到 401，需要关闭该函数的 JWT 校验（二选一）：

```bash
supabase functions deploy mcp --no-verify-jwt
```

或在 [`supabase/config.toml`](../supabase/config.toml) 中显式声明：

```toml
[functions.mcp]
verify_jwt = false
```

### 3.4 上传网页编辑器到 Storage

1. Dashboard → Storage，创建**公有**桶 `web`；
2. 上传 `web/editor.json` 到桶根目录；
3. 上传 `web/assets/index-*.js`、`web/assets/index-*.css` 到 `web/assets/` 下，**保持目录结构**。

`editor.json` 以 `.json` 后缀存储是刻意为之：Supabase Storage 不允许直接上传 `text/html`，而 Edge Function 读取时会以 `TEXT/HTML` 返回（见 [03 MCP Server · 路由](03-mcp-server.md#7-http-路由一览)）。

### 3.5 配置 MCP 客户端

```json
{
  "mcpServers": {
    "ai-collab-doc": {
      "url": "https://<your-project-ref>.supabase.co/functions/v1/mcp"
    }
  }
}
```

- 支持 Streamable HTTP 的客户端（Claude Desktop、Cursor 等）均可；
- 服务端为无状态实现，不需要 `Mcp-Session-Id`，也不使用 SSE。

### 3.6 验证

```bash
# 健康检查
curl -s https://<ref>.supabase.co/functions/v1/mcp

# 工具列表（JSON-RPC）
curl -s -X POST https://<ref>.supabase.co/functions/v1/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 创建文档
curl -s -X POST https://<ref>.supabase.co/functions/v1/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"create_document","arguments":{"title":"测试文档","initial_content":"hello"}}}'
```

浏览器打开返回的 `link`，应能看到编辑器；若出现「Web editor not found」，说明 Storage 路径或桶权限有误。

## 4. 环境变量

| 变量 | 作用域 | 是否必需 | 说明 |
| --- | --- | --- | --- |
| `SUPABASE_URL` | Edge Function 运行时 | 自动注入 | 用于创建 client、拼文档链接、取 Storage 文件 |
| `SUPABASE_SERVICE_ROLE_KEY` | Edge Function 运行时 | 自动注入 | 服务端全权访问（绕过 RLS） |
| `WEB_URL` | Edge Function secret | 可选 | 代码中已读取但未使用 |
| `SUPABASE_PUBLISHABLE_KEY` | 前端构建 | 构建期内联 | 来自 [`.env.example`](../.env.example)，仅在自建前端时需要 |

`.env.example` 是**给前端构建与本地开发**用的；Edge Function 部署无需手动设置 `SUPABASE_URL` 与 `SERVICE_ROLE_KEY`。

如需自定义 secret：

```bash
supabase secrets set WEB_URL=https://<ref>.supabase.co
```

> 当前 `buildDocLink()` 直接使用 `SUPABASE_URL`，设置 `WEB_URL` 不会改变返回链接。

## 5. 本地开发

```bash
supabase start                 # 启动本地栈（API 54321 / DB 54322 / Studio 54323）
supabase db reset              # 迁移 + seed
supabase functions serve mcp --no-verify-jwt --env-file .env.local
```

要点：

- 本地 `SUPABASE_URL` 为 `http://127.0.0.1:54321`（Runtime 自动注入真实值）；
- 编辑器 HTML 仍从 **Storage 公有桶**读取，本地需自行创建 `web` 桶并上传文件，否则 `?doc=` 返回 404；
- [`supabase/config.toml`](../supabase/config.toml) 中 `[edge_runtime] policy = "per_worker"` 支持热重载，`deno_version = 2`；
- 若前端仍指向演示项目地址，本地调试编辑器需重新构建并替换 `editor.json` 中的资源 URL。

## 6. 生产访问路径

```mermaid
flowchart LR
  subgraph 外部
    AG[MCP 客户端] 
    BR[浏览器]
  end
  subgraph 项目
    F["Edge Function mcp<br/>functions/v1/mcp"]
    P[("Postgres")]
    S[("Storage web")]
    R[Realtime]
  end
  AG -->|POST JSON-RPC| F -->|service_role| P
  BR -->|GET ?doc=id| F -->|public read| S
  F -->|public read| S
  BR -->|anon key 直连| P
  BR <-->|WebSocket| R
  P --> R
```

四个公开入口的关系：

1. **Edge Function**：MCP 协议 + 编辑器 HTML 托管；
2. **PostgREST**：浏览器直连读表与 RPC（受 RLS）；
3. **Realtime**：浏览器订阅变更；
4. **Storage**：编辑器静态资源。

## 7. 常见问题排查

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| MCP 客户端 401 | Edge Function 开启 JWT 校验 | `--no-verify-jwt` 或 `[functions.mcp] verify_jwt=false` |
| `initialize` 成功但调用工具报 `-32603` | 数据库迁移未执行 / RPC 不存在 | 重新 `db push` 或手动执行 SQL |
| `create_document 失败: ...` | service_role key 缺失（本地 serve 未注入） | 本地 serve 时显式提供环境变量 |
| 打开链接显示 `Web editor not found` | `web` 桶非公有 / 文件路径不对 | 检查桶策略与对象名 `editor.json` |
| 页面空白或加载转圈 | `editor.json` 中资源 URL 指向不可达的演示项目 | 重新构建或替换为自有 Storage URL |
| 编辑器提示「文档不存在」 | UUID 错误，或文档已被级联删除 | 用新的 `create_document` |
| 人类编辑不生效 | `apply_ops` 版本冲突且重试失败（5 次） | 刷新页面重新同步 |
| Realtime 收不到变更 | 表未加入 publication / 未开启 Realtime | 重跑迁移中的 `alter publication` |
| 链接泄露 | 无鉴权设计 | 视为公开数据；必要时手动删除文档记录 |

## 8. 安全与成本注意事项

- **链接即凭证**：任何持有 UUID 的人都能读全文、读消息、提交编辑、发消息。不要用于敏感内容。
- **service_role 全权**：Edge Function 内任何工具漏洞等价于整库读写权限。
- **CORS 全开放**：`Access-Control-Allow-Origin: *`，便于跨域调试，也意味着任意站点可代为调用。
- **长轮询成本**：每次 `wait_for_message` / `wait_for_document_ops` 最多执行 15 次（30s / 2s）查询，长时间空等会消耗函数时长与数据库读。
- **数据膨胀**：`document_ops` 只增不减，需自行规划清理策略（例如按文档关闭时间归档）。
- **免费层限制**：Edge Function 调用次数、Storage 流量、Realtime 并发连接均在免费额度内，超限需升级。

## 9. 升级与回滚

- 数据库变更：新增带时间戳的迁移文件，`supabase db push`；
- 函数变更：重新 `supabase functions deploy mcp`；无状态设计使回滚等价于重新部署上一版本；
- 前端变更：重新构建并覆盖 `web` 桶中的 `editor.json` 与 `assets/`，注意清理旧 hash 文件（或保留以便灰度）。
