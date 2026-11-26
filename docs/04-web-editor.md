# 04 · 网页编辑器（人类侧）

人类通过浏览器打开 `GET /functions/v1/mcp?doc=<uuid>` 使用编辑器。页面本体是 [`web/editor.json`](../web/editor.json)，逻辑在构建产物 [`web/assets/index-i-WptZjo.js`](../web/assets/index-i-WptZjo.js) 中（Vite 压缩构建，约 240 KB，含 `supabase-js` 与 `diff_match_patch`）。

> 注意：仓库只包含构建产物，不含前端源码与 `package.json`。若要修改前端行为，需要重新搭建 Vite 工程并保持与下文一致的接口约定。

## 1. 部署与加载链路

```mermaid
sequenceDiagram
  participant B as 浏览器
  participant EF as Edge Function
  participant ST as Storage `web` 桶
  participant SU as Supabase API

  B->>EF: GET /functions/v1/mcp?doc=<uuid>
  EF->>ST: GET /storage/v1/object/public/web/editor.json
  ST-->>EF: HTML 文本
  EF-->>B: HTML（Content-Type: TEXT/HTML）
  B->>B: 内联脚本把 query 参数改写为 hash 路由
  B->>ST: 加载 index-*.js / index-*.css（硬编码绝对 URL）
  B->>SU: SELECT documents / doc_versions
  B->>SU: SELECT messages
  B->>SU: Realtime 订阅三条通道
```

`editor.json` 中的两个外部资源是**绝对地址**，指向演示项目：

```
https://jtdtfoogzyhkonbkwoha.supabase.co/storage/v1/object/public/web/assets/index-i-WptZjo.js
https://jtdtfoogzyhkonbkwoha.supabase.co/storage/v1/object/public/web/assets/index-D13oN1xv.css
```

同理，JS 内联了 `https://jtdtfoogzyhkonbkwoha.supabase.co` 与 `sb_publishable__...`（公开 key，设计上可暴露）。

## 2. 页面结构（editor.json）

| 元素 | id / class | 作用 |
| --- | --- | --- |
| 加载遮罩 | `#loading` | 初始化完成前显示 spinner |
| 标题 | `#doc-title` | 文档标题 |
| 状态徽标 | `#status-badge` | `open` / `closed` |
| 版本标签 | `#version-tag` | `v<version>` |
| 编辑器 | `#editor`（textarea） | Markdown 纯文本编辑，初始 `disabled` |
| 同步指示 | `#sync-indicator` | `已同步` / `同步中...` |
| 消息列表 | `#messages-list` | 消息气泡容器；空态 `.messages-empty` |
| 消息输入 | `#message-input` | 回车发送（Shift+Enter 不触发发送） |
| 发送按钮 | `#send-btn` | 点击发送 |
| 关闭遮罩 | `#closed-overlay` | 文档关闭后覆盖全屏 |

内联脚本（在模块脚本之前执行）：

```js
var params = new URLSearchParams(window.location.search);
var docId = params.get('doc');
if (docId) {
  var cleanUrl = window.location.origin + window.location.pathname;
  window.history.replaceState(null, '', cleanUrl + '#/doc/' + docId);
}
```

这一步把 `?doc=`（无法被 Storage 静态页正确路由）转成 hash 路由，避免刷新时丢失文档 ID 且不触发额外请求。

## 3. 初始化流程

对应压缩代码中的 `Ha()`（bootstrap）：

1. 用正则 `^#\/doc\/([0-9a-fA-F-]{36})$` 从 `location.hash` 提取 UUID；不匹配则在 loading 区显示「无效的文档链接」错误文本；
2. `from('documents').select('*').eq('id', id).single()` 读取文档；失败提示「文档不存在或加载失败」；
3. 渲染标题与状态；`from('doc_versions').select('next_version')` 取版本，计算 `version = next_version - 1`（无记录则为 0）；
4. `Da(docId, editor, content, version, { syncIndicator, versionTag })`：写入正文、解除 `disabled`、绑定 `input` → 防抖、绑定 `beforeunload` → 立即 flush；
5. `Ua(docId, messagesList, input, sendBtn)`：加载历史消息、绑定发送；
6. `Fa(docId, onClosed)`：建立三条 Realtime 订阅；
7. 若 `status === 'closed'`，立即调用关闭处理 `Lr()`；
8. 隐藏加载遮罩。

## 4. 本地编辑 → 提交（2 秒防抖 + diff）

### 4.1 状态变量（压缩后名称对照）

| 变量 | 含义 |
| --- | --- |
| `D` | textarea 元素 |
| `oe` | **已同步基线文本**（上一次服务端确认的内容） |
| `Q` | 当前本地版本号（= `next_version - 1`） |
| `Y` | 防抖定时器句柄 |
| `fe` | 提交中互斥标志 |
| `Aa` | 防抖时长 = `2000` ms |
| `Ra` | 冲突重试上限 = `5` |

### 4.2 提交流水线

```mermaid
flowchart TD
  I[input 事件] --> P["Pa()：清旧定时器<br/>显示“同步中...”<br/>Y = setTimeout(zt, 2000)"]
  P --> Z["zt()：防抖到期"]
  Z --> B{"fe 提交中?"}
  B -- 是 --> X1[直接返回]
  B -- 否 --> EQ{"当前文本 == 基线?"}
  EQ -- 是 --> X2[标记已同步，返回]
  EQ -- 否 --> DF["Ca(基线, 当前)<br/>diff_main + diff_cleanupSemantic<br/>→ ops[]"]
  DF --> EMPTY{"ops 为空?"}
  EMPTY -- 是 --> X3[oe = 当前文本，标记已同步]
  EMPTY -- 否 --> RPC["rpc apply_ops(p_actor:'human', p_base_version: Q)"]
  RPC --> RES{"结果"}
  RES -- conflict=false --> OK["Q = new_version<br/>oe = 当前文本<br/>更新版本标签，标记已同步"]
  RES -- conflict=true --> RT{"retry >= 5?"}
  RT -- 是 --> GIVE[放弃本次提交]
  RT -- 否 --> PULL["Ia()：拉 agent 增量合并<br/>再 zt(retry+1)"]
  RES -- error --> ERR["控制台错误<br/>若 'document closed' 则禁用编辑器"]
```

### 4.3 diff 生成操作

前端使用 Google `diff-match-patch`：

1. `diff_main(基线, 当前)` 得到 diff 序列；
2. `diff_cleanupSemantic` 做语义化清理，减少碎片操作；
3. 遍历生成操作，维护 `position`（**基于新文本坐标**）：
   - `DIFF_EQUAL`：`position += len`；
   - `DIFF_INSERT`：`{type:'insert', position, text}`，然后 `position += len`；
   - `DIFF_DELETE`：`{type:'delete', position, length}`，**position 不前移**。

这些操作的 `position` 都是「按顺序逐个应用到原文时、当前中间文本中的坐标」：`DIFF_EQUAL` 与 `DIFF_INSERT` 会推进 `position`，`DIFF_DELETE` 不推进。逐条应用到原文后即可还原目标文本，与数据库 `apply_ops` 的「顺序应用」语义一致。

### 4.4 冲突处理

- `conflict=true` 时调用 `Ia()`：`rpc get_document_ops(since Q)`，**只取 `actor='agent'` 的操作**，应用到「基线」与「编辑器当前文本」两份字符串，然后 `Q = next_version - 1`；
- 合并后 `retry+1` 重新提交（`zt(retry+1)`），最多 5 次；
- 超过上限则放弃本次编辑（控制台记录），避免死循环。

### 4.5 关闭页面兜底

`beforeunload` 触发 `Na()`：清除防抖定时器并**立即同步提交一次** `zt()`，尽量避免丢掉最后 2 秒内的输入（不保证成功，异步请求可能被浏览器中断）。

## 5. 接收远端（Agent）变更

### 5.1 Realtime 三条通道（`Fa()`）

| 通道名 | 表 / 事件 / 过滤 | 回调 |
| --- | --- | --- |
| `doc-ops:<id>` | `document_ops` INSERT，`document_id=eq.<id>` | 若 `new.actor === 'agent'` → `qa()` 拉增量；订阅失败打印「document_ops 订阅失败」 |
| `doc-status:<id>` | `documents` `*`，`id=eq.<id>` | `new.status === 'closed'` → `Lr()` 锁定界面 |
| `doc-messages:<id>` | `messages` INSERT，`document_id=eq.<id>` | `cs(new)` 追加消息气泡（按 `id` 去重） |

> 回调只使用 `payload.new`，不依赖 `payload.old`，因此无需为这几张表配置 `REPLICA IDENTITY FULL`。

### 5.2 增量拉取循环（`qa()`）

```mermaid
flowchart TD
  A["qa() 被触发"] --> B{"Pt 正在拉取?"}
  B -- 是 --> C["It = true（标记“还需要再来一轮”）并返回"]
  B -- 否 --> D["Pt = true"]
  D --> E["get_document_ops(since $a())"]
  E --> F{"ops 为空?"}
  F -- 是 --> G[结束]
  F -- 否 --> H["ja(ops, next_version)<br/>仅应用 actor=agent，更新基线与正文<br/>Q = next_version - 1"]
  H --> I{"It 为 true?"}
  I -- 是 --> J["It = false，再来一轮"]
  J --> E
  I -- 否 --> G
  G --> K[Pt = false]
```

- `ja()` 同时更新**基线 `oe`** 与**编辑器正文**，避免把远端变更当作本地未提交编辑再次回传；
- 光标保持：替换 textarea 内容后，若原先光标在末尾则移到末尾，否则截断到新长度；仅在编辑器有焦点时恢复焦点与选区；
- 版本标签同步刷新 `v<Q>`。

## 6. 消息区

- 初始化 `xa()`：`from('messages').select('*').filter(document_id).order('id')`，清空容器、重置已渲染 `id` 集合，逐条渲染；空列表显示「暂无消息」；
- 渲染 `hs()`：`div.message.<author>` > `div.message-bubble`（`textContent`，防 XSS）；
- 发送 `Nr()`：
  1. 取输入框 `trim()`，为空则返回；
  2. 先清空输入框；
  3. `from('messages').insert({document_id, author:'human', content})`（受 RLS `anon_insert_messages` 策略允许）；
  4. 成功则用返回值 `cs()` 立即渲染（`vt` 集合去重，Realtime 回推时不会重复）；
  5. 失败则把内容写回输入框。
- 文档关闭时 `Ma()` 禁用输入与按钮。

## 7. 关闭状态处理

`Lr()`（收到 closed 或初始化时已关闭）：

- 显示 `#closed-overlay`；
- 状态徽标改为 `closed`（样式类同步）；
- `La()`：禁用编辑器、清除防抖定时器；
- `Ma()`：禁用消息输入与发送。

文档关闭后服务端 `apply_ops` 也会返回 `document closed`，形成双重保护。

## 8. 与后端的接口契约

| 交互 | 方式 | 参数/字段 |
| --- | --- | --- |
| 读文档 | PostgREST `documents` | `select('*').eq('id',id).single()` |
| 读版本 | PostgREST `doc_versions` | `select('next_version')` |
| 拉操作 | RPC `get_document_ops` | `p_doc_id`, `p_since_version` |
| 提交操作 | RPC `apply_ops` | `p_doc_id`, `p_ops`（`type/position/text/length`）, `p_actor:'human'`, `p_base_version` |
| 发消息 | PostgREST `messages.insert` | `document_id, author:'human', content` |
| 订阅 | Realtime `postgres_changes` | 见 5.1 |

前端**不使用** Edge Function 的 MCP 接口，也不使用 `documents.update`（尽管 RLS 允许）。

## 9. 已知问题与改进点

| 问题 | 说明 |
| --- | --- |
| 源码缺失 | 只有压缩产物，无法直接维护；改样式/逻辑需重建工程 |
| 硬编码部署信息 | `editor.json` 与 JS 中写死演示项目 URL 与 key，换项目必须重新构建 |
| 无 Markdown 渲染 | textarea 纯文本编辑，`content` 即 Markdown 源码，无预览 |
| 防抖期间不可见 | 「同步中...」只表示待提交，不代表服务端已确认 |
| 冲突合并粒度粗 | 直接整体替换编辑器文本，极端情况下可能覆盖用户正在输入的内容（已通过「基线与正文同时应用」降低概率） |
| 无离线/重连策略 | Realtime 断线后无自动补拉，除收到新 op 外不会主动同步 |
| 单文档串行写 | 与所有客户端共享同一把行锁，热点文档延迟上升 |
