# 02 · 数据模型与数据库函数

源文件：[`supabase/migrations/20261113120000_init.sql`](../supabase/migrations/20261113120000_init.sql)

数据库承担了三件事：**存储正文**、**记录操作日志**、**在事务内做版本冲突检测**。冲突检测放在数据库而非应用层，是为了用行锁获得原子性。

## 1. 实体关系

```mermaid
erDiagram
  documents ||--|| doc_versions : "一对一 版本水位"
  documents ||--o{ document_ops : "一对多 操作日志"
  documents ||--o{ messages : "一对多 会话消息"

  documents {
    uuid id PK
    text title
    text content
    text status "open|closed"
    text created_by
    timestamptz created_at
    timestamptz updated_at
    timestamptz closed_at
  }
  doc_versions {
    uuid document_id PK, FK
    bigint next_version
  }
  document_ops {
    bigserial id PK
    uuid document_id FK
    text op_type "insert|delete|replace"
    integer position
    text text
    integer length
    text actor "human|agent"
    bigint server_version
    timestamptz created_at
  }
  messages {
    bigserial id PK
    uuid document_id FK
    text author "human|agent"
    text content
    timestamptz created_at
  }
```

## 2. 表结构详解

### 2.1 `public.documents`

文档主表，`content` 始终存**当前全文**（非增量），因此读取全文是 O(1) 的一次查询。

| 字段 | 类型 | 约束/默认 | 说明 |
| --- | --- | --- | --- |
| `id` | `uuid` | PK，`gen_random_uuid()` | 文档 ID，也是链接凭证 |
| `title` | `text` | NOT NULL，默认 `'未命名文档'` | 标题 |
| `content` | `text` | NOT NULL，默认 `''` | 当前全文（纯文本/Markdown 源码） |
| `status` | `text` | NOT NULL，默认 `'open'`，CHECK ∈ {`open`,`closed`} | 关闭后拒绝一切 `apply_ops` |
| `created_by` | `text` | NOT NULL，默认 `'anonymous'` | 创建者标识（Agent 创建时写 `agent`） |
| `created_at` | `timestamptz` | NOT NULL，`now()` | 创建时间 |
| `updated_at` | `timestamptz` | NOT NULL，`now()` | 最后编辑时间 |
| `closed_at` | `timestamptz` | 可空 | 关闭时间 |

### 2.2 `public.doc_versions`

每个文档恰好一行，充当**版本水位**。与 `documents` 拆表的原因：让 `apply_ops` 能用独立行锁串行化版本递增，减少对主表行的锁竞争。

| 字段 | 类型 | 约束/默认 | 说明 |
| --- | --- | --- | --- |
| `document_id` | `uuid` | PK，FK → `documents.id`，`ON DELETE CASCADE` | 文档 ID |
| `next_version` | `bigint` | NOT NULL，默认 `1` | **下一个待分配**的版本号 |

版本号语义（最容易混淆，务必记住）：

```
创建文档时        next_version = 1
尚无任何操作      version = next_version - 1 = 0
第 1 个操作写入   server_version = 1，随后 next_version = 2
应用 k 个操作后   version = k
```

### 2.3 `public.document_ops`

不可变的操作日志（append-only）。既用于增量拉取，也用于审计与回放。

| 字段 | 类型 | 约束/默认 | 说明 |
| --- | --- | --- | --- |
| `id` | `bigserial` | PK | 自增主键，也是消息式增量游标的天然排序键 |
| `document_id` | `uuid` | NOT NULL，FK，`ON DELETE CASCADE` | 所属文档 |
| `op_type` | `text` | NOT NULL，CHECK ∈ {`insert`,`delete`,`replace`} | 操作类型 |
| `position` | `integer` | NOT NULL，默认 0 | 字符偏移（0 起） |
| `text` | `text` | NOT NULL，默认 `''` | insert/replace 的插入文本 |
| `length` | `integer` | NOT NULL，默认 0 | delete/replace 删除的长度 |
| `actor` | `text` | NOT NULL，默认 `'human'`，CHECK ∈ {`human`,`agent`} | 发起方，用于区分增量来源 |
| `server_version` | `bigint` | NOT NULL | 该操作生效后的版本号（同一批次内逐条 +1） |
| `created_at` | `timestamptz` | NOT NULL，`now()` | 写入时间 |

### 2.4 `public.messages`

文档内的人类 ↔ Agent 对话，长轮询的读取来源。

| 字段 | 类型 | 约束/默认 | 说明 |
| --- | --- | --- | --- |
| `id` | `bigserial` | PK | 增量游标（`after_id`） |
| `document_id` | `uuid` | NOT NULL，FK，`ON DELETE CASCADE` | 所属文档 |
| `author` | `text` | NOT NULL，CHECK ∈ {`human`,`agent`} | 发送方 |
| `content` | `text` | NOT NULL | 消息正文 |
| `created_at` | `timestamptz` | NOT NULL，`now()` | 发送时间 |

## 3. 索引

```sql
create index idx_ops_doc on public.document_ops using btree (document_id, server_version);
create index idx_msg_doc on public.messages using btree (document_id, id);
```

- `idx_ops_doc`：支撑 `get_document_ops` 的 `WHERE document_id = ? AND server_version > ?` 与 `ORDER BY server_version`；
- `idx_msg_doc`：支撑按文档取消息与 `after_id` 增量过滤；
- 未对 `documents(id)` 额外建索引（主键已足够）。

## 4. Realtime 发布

```sql
alter publication supabase_realtime add table public.documents;
alter publication supabase_realtime add table public.document_ops;
alter publication supabase_realtime add table public.messages;
```

注意：

- 仅被前端订阅的三张表加入发布，`doc_versions` 不发布（前端用返回的 `new_version` 自行维护版本显示）；
- Realtime 默认只推送变更的**新行**（`payload.new`），前端不用 `old`；
- RLS + 发布共同决定订阅者可见的变更；本项目中订阅全部为 `anon` 且策略放行。

## 5. RLS 策略

四张表全部 `enable row level security`，但策略对 `anon`/`authenticated` 极为宽松：

| 表 | SELECT | INSERT | UPDATE | DELETE |
| --- | --- | --- | --- | --- |
| `documents` | `using (true)` | 无策略（走 RPC） | `using(true) with check(true)` | 无 |
| `doc_versions` | `using (true)` | 无（走 RPC/service_role） | 无（走 RPC） | 无 |
| `document_ops` | `using (true)` | 无（走 RPC） | 无 | 无 |
| `messages` | `using (true)` | `with check(true)` | 无 | 无 |

推论：

- 前端**只能**通过 RPC `apply_ops` 写操作与版本，通过直接 `insert` 写消息；
- 前端读文档全文、版本、操作、消息都走直连 PostgREST；
- `documents` 的 UPDATE 策略目前没有被网页使用（关闭文档由服务端 service_role 执行），属于潜在的过宽授权。

## 6. 业务函数（RPC）

三个函数均为 `SECURITY DEFINER`，并以 `grant execute ... to anon, authenticated` 暴露给公开角色。`SECURITY DEFINER` 意味着**函数体内以定义者（postgres）身份执行，绕过 RLS**，因此函数内部必须自行做权限/状态校验。

### 6.1 `create_document(p_title, p_initial_content, p_created_by) → jsonb`

```sql
-- 伪代码
INSERT INTO documents(title, content, created_by) VALUES (...) RETURNING id;
INSERT INTO doc_versions(document_id) VALUES (v_id);        -- next_version 默认 1
RETURN jsonb_build_object('document_id', v_id, 'version', 0);
```

- 默认参数：标题 `'未命名文档'`、内容 `''`、创建者 `'anonymous'`；
- 返回 `{document_id, version: 0}`，与 `doc_versions` 初始水位一致；
- 由 Agent 侧 [`createDocument()`](../supabase/functions/mcp/index.ts#L95-L106) 调用，固定传 `p_created_by='agent'`。

### 6.2 `get_document_ops(p_doc_id, p_since_version) → jsonb`

```sql
-- 伪代码
SELECT jsonb_agg(jsonb_build_object(
         'id', id, 'op_type', op_type, 'position', position,
         'text', text, 'length', length, 'actor', actor,
         'server_version', server_version, 'created_at', created_at
       ) ORDER BY server_version)
  INTO v_result
  FROM document_ops
 WHERE document_id = p_doc_id AND server_version > p_since_version;   -- 严格大于

SELECT next_version INTO v_next FROM doc_versions WHERE document_id = p_doc_id;
RETURN jsonb_build_object('ops', COALESCE(v_result, '[]'), 'next_version', COALESCE(v_next, 0));
```

要点：

- `server_version > since_version`，所以游标语义是「已同步到版本 N」，下次传上一次返回的 `next_version`；
- 文档无操作记录时返回 `ops: []`；
- 返回的 `next_version` 是**当前水位**（下一个待分配版本），不是「最后一条操作的版本」。

### 6.3 `apply_ops(p_doc_id, p_ops, p_actor, p_base_version) → jsonb`

核心函数，完整逻辑：

```mermaid
flowchart TD
  S[开始] --> L1["SELECT * FROM documents WHERE id = p_doc_id FOR UPDATE"]
  L1 --> E1{"存在?"}
  E1 -- 否 --> R1["{error:'document not found'}"]
  E1 -- 是 --> E2{"status = 'open'?"}
  E2 -- 否 --> R2["{error:'document closed'}"]
  E2 -- 是 --> L2["SELECT next_version FOR UPDATE"]
  L2 --> E3{"行存在?"}
  E3 -- 否 --> I["INSERT doc_versions 默认 1 并取回"]
  E3 -- 是 --> C
  I --> C{"next_version - 1 = p_base_version?"}
  C -- 否 --> R3["{conflict:true, expected, current}"]
  C -- 是 --> LOOP["遍历 p_ops（jsonb_array_elements）"]
  LOOP --> A1["position/length/text 取值并做类型转换"]
  A1 --> A2{"op_type"}
  A2 -- insert --> P1["content = 前段 + text + 后段"]
  A2 -- delete --> P2["content = 前段 + 后段（跳过 length）"]
  A2 -- replace --> P3["content = 前段 + text + 后段（跳过 length）"]
  P1 --> INS["INSERT document_ops(..., actor, server_version = v_next)"]
  P2 --> INS
  P3 --> INS
  INS --> INC["v_next = v_next + 1"]
  INC --> LOOP
  LOOP -- 结束 --> U["UPDATE documents SET content, updated_at"]
  U --> UV["UPDATE doc_versions SET next_version = v_next"]
  UV --> OK["{conflict:false, new_version: v_next - 1}"]
```

关键实现细节：

1. **双行锁**：先锁 `documents` 行，再锁 `doc_versions` 行，顺序固定，避免死锁；锁持有到事务结束，天然把同一文档的写入串行化。
2. **冲突判定**：`v_next - 1 <> p_base_version` 即冲突，**不写入任何操作**，直接返回 `{conflict: true, expected: p_base_version, current: v_next - 1}`。
3. **批次内版本递增**：一个批次里的每条操作都会 `v_next := v_next + 1`，因此 `new_version` 是「批次最后一条操作的版本」。一次提交 3 条操作，版本前进 3。
4. **按序应用**：`position` 基于**当前已应用的结果**计算，同一批次内的后续操作需要考虑前面操作带来的偏移。
5. **字符串切分**：使用 `substring(content from 1 for pos) || text || substring(content from pos + 1)`，按字符（非字节）计。
6. **入参校验有限**：函数不校验 `position` 是否越界；`op_type` 非法时 `CASE` 不匹配不会修改内容，但随后的 `INSERT` 会触发 `document_ops_op_type_check` 约束而报错，整个事务回滚。调用方应保证输入合法。
7. **无鉴权**：函数只校验文档存在与状态，不校验调用者身份（链接即凭证）。

### 6.4 函数与调用方对照

| RPC | Agent 侧调用方 | 人类侧调用方 |
| --- | --- | --- |
| `create_document` | `createDocument()`（`index.ts`） | 无（仅 seed 用） |
| `get_document_ops` | `getDocumentOps()`（含两个长轮询工具） | 前端增量同步 `qa()` |
| `apply_ops` | `applyOps(..., 'agent', baseVersion)` | 前端提交本地编辑（`actor='human'`） |

## 7. 种子数据

[`supabase/seed.sql`](../supabase/seed.sql) 在 `supabase db reset` 时执行：

```sql
select public.create_document(
  '欢迎使用 AI 协作文档',
  '这是 seed 自动创建的演示文档。...'
);
```

它调用 RPC 创建一篇演示文档，`created_by` 使用函数默认值 `'anonymous'`。

## 8. 一致性风险清单

| 风险 | 说明 | 影响 |
| --- | --- | --- |
| 版本与内容非原子读 | `get_document` 先读 `documents` 再读 `doc_versions`，两次查询之间可能有写入 | Agent 拿到的 `content` 与 `version` 可能轻微错配，重试可恢复 |
| 批次内位置漂移 | 客户端生成多操作时若都基于同一旧文本偏移，后续操作会错位 | 建议每批只提交一组顺序计算好的操作，或单操作提交 |
| 非法 op_type | `CASE` 不匹配不改内容，`document_ops` 的 CHECK 约束会拒绝写入 | 整批事务回滚，调用方收到 RPC 错误 |
| 无长度/边界校验 | `position` 超长时 `substring` 行为被截断 | 内容被写到末尾 |
| `next_version` 缺行兜底 | `apply_ops` 会用默认 1 插入；`get_document_ops` 返回 0 | 极端情况下版本语义不一致 |
