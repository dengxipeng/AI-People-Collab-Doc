# 06 · 协作工作流与最佳实践

本文面向前端调用方与 **Agent 提示词/编排作者**，说明 10 个工具如何组合成一闭环，以及各种边界情况下的正确处理方式。

## 1. 状态机视角

```mermaid
stateDiagram-v2
  [*] --> Draft: create_document
  Draft --> Draft: edit_document（base_version 递增）
  Draft --> Draft: send_message / get_messages
  Draft --> Draft: wait_for_message / wait_for_document_ops
  Draft --> Closed: close_document
  Draft --> [*]: download_document（不改变状态）
  Closed --> Closed: get_document / download_document（只读）
  Closed --> [*]: 归档
```

文档只有 `open` / `closed` 两态，且**没有重开入口**。关闭是单向操作。

## 2. Agent 的标准循环

```
1. create_document(title, initial_content)
2. 把 link 发给人类
3. loop:
     wait_for_message(after_id)              // 最多 30s
     if timeout: continue
     for msg in messages:
        if msg 需要改文档:
           doc = get_document()
           edit_document(base_version = doc.version, operations = ...)
           send_message("已按你的要求更新，说明...")
        else:
           send_message(回答)
     after_id = 最后一条已处理消息 id
4. 人类明确结束 → close_document → 输出全文
```

要点：

- **`after_id` 必须推进**，否则会重复收到同一条消息；
- `wait_for_message` 只返回 `author='human'`，Agent 自己的回复不会唤醒自己；
- 每轮编辑前都要重新 `get_document` 获取 `version` 与最新 `content`，不要复用旧版本号。

## 3. 典型会话（含人类编辑）

```mermaid
sequenceDiagram
  autonumber
  participant U as 人类
  participant A as Agent
  participant DB as 数据库

  A->>DB: create_document("方案", "初稿...")
  A->>U: 发送 link
  U->>DB: 网页编辑（2s 后 apply_ops, actor=human）
  A->>DB: wait_for_document_ops(since_version=0)
  DB-->>A: ops[] + next_version=3
  A->>DB: get_document() → version=3
  A->>DB: edit_document(base_version=3, ops)
  DB-->>A: new_version=4
  Note over U,DB: Realtime 推送 document_ops(agent) → 网页合并
  U->>DB: 发消息 "帮我补充风险"
  A->>DB: wait_for_message(after_id=0) → 消息
  A->>DB: edit_document(base_version=4, ...)
  A->>DB: send_message("已补充")
  A->>DB: close_document()
  DB-->>U: Realtime documents.status=closed → 锁定
```

## 4. 增量同步的两种视角

| 视角 | 调用 | 游标 | 过滤 |
| --- | --- | --- | --- |
| Agent 拉人类编辑 | `get_document_ops(since_version)` / `wait_for_document_ops` | 版本号 | `actor='human'` |
| 人类网页拉 Agent 编辑 | Realtime + `get_document_ops` | 版本号 | `actor='agent'` |
| Agent 拉人类消息 | `get_messages(after_id)` / `wait_for_message` | 消息 `id` | `author='human'` |
| 人类网页拉消息 | Realtime `messages` INSERT | 消息 `id`（去重集合） | 全部 |

游标语义务必区分：

- **版本游标**：`next_version` 是「下一个待分配版本」，已同步到 `N` 后传 `N`（因为 SQL 是 `server_version > since`）；
- **消息游标**：`after_id` 是「已处理的最后一条消息 id」，SQL 是 `id > after_id`。

## 5. 编辑操作编写规范

### 5.1 单批次内的位置坐标

`apply_ops` 顺序应用，后一条操作的 `position` 基于前一条应用后的文本。安全做法：

- **一次只提交一个操作**（最稳）；
- 或在一个批次里**从后往前**操作（后面的插入不影响前面的偏移）；
- 避免「先删除再在同位置插入」这类需要精确重算的批次，除非已按顺序推导。

### 5.2 推荐做法

```jsonc
// 推荐：替换整段（先算好区间）
{ "type": "replace", "position": 120, "length": 40, "text": "新段落" }
```

```jsonc
// 不推荐：同一批次里多个基于旧文本的位置
[
  { "type": "insert", "position": 10, "text": "A" },
  { "type": "insert", "position": 20, "text": "B" }   // 这里的 20 已被 A 影响！
]
```

### 5.3 版本号使用

- `base_version` 必须等于 **最近一次成功返回的 `new_version`**；首次为 `get_document().version`（通常 0）；
- 一次提交 `k` 条操作，版本前进 `k`；
- 冲突时不要盲目重试同一 `base_version`，先 `get_document` 重新定位。

## 6. 冲突处理决策树

```mermaid
flowchart TD
  E["edit_document 返回 conflict=true"] --> G["get_document()<br/>拿最新 content + version"]
  G --> Q{"我的改动仍适用?"}
  Q -- 是 --> R["基于新 content 重新计算 position<br/>用新 version 作为 base_version 重试"]
  Q -- 否 --> S["send_message 说明冲突<br/>请求人类确认"]
  R --> OK{成功?}
  OK -- 否（连续多次冲突） --> S
```

- 冲突是**正常现象**，不是错误：人类正在输入时 Agent 提交就会冲突；
- 前端自身也会冲突重试（最多 5 次），但 Agent 侧没有任何自动重试，需在提示词或编排层明确要求「先同步再重试」。

## 7. 长轮询的编排模式

### 7.1 单通道循环

适合「以对话为主」的协作：

```
while true:
  r = wait_for_message(after_id)
  if not r.timeout: handle(r.messages)
```

### 7.2 双通道交替

需要同时感知「消息」与「编辑」时，交替调用（而非并行）两个 30 秒长轮询：

```
loop:
  r1 = wait_for_document_ops(since_version)   // 最多 30s
  if not r1.timeout: 处理编辑，更新 since_version
  r2 = wait_for_message(after_id)             // 最多 30s
  if not r2.timeout: 处理消息，更新 after_id
```

代价：任一通道的最坏响应延迟约为「另一个轮询的超时 + 2 秒轮询间隔」。若需要更低延迟，只能缩短单次等待（当前代码固定 30 秒，需改代码）。

### 7.3 建议提示词片段

```text
你是协作文档 Agent。规则：
1. 每次编辑前先调用 get_document 获取最新 content 与 version，
   用该 version 作为 edit_document 的 base_version。
2. 收到 conflict=true 时，重新 get_document 并按新内容重算 position 后重试，最多 3 次；
   仍失败则用 send_message 告知人类。
3. 编辑后调用 send_message 简述改动，然后继续 wait_for_message（after_id 传已处理的最大 id）。
4. 只有人类明确表示结束才调用 close_document。
5. 不要一次提交位置互相依赖的多个操作。
```

## 8. 边界情况手册

| 场景 | 现象 | 处理 |
| --- | --- | --- |
| 文档已关闭 | `edit_document` 返回 `{error:'document closed'}` | 停止编辑，改为只读；必要时新建文档 |
| 文档被删除 | 所有工具返回 `文档不存在` 或 RPC `document not found` | 重新 `create_document` |
| 网页未打开 | 长轮询一直 `timeout:true` | 正常，继续等待或缩短等待轮次 |
| 人类输入中 | 编辑迟迟未落库 | 网页有 2 秒防抖，属预期；不要据此判断「人类没操作」 |
| 双方同时编辑 | 一端冲突 | 各自「拉增量 → 重算 → 重试」 |
| 消息洪峰 | `wait_for_message` 一次返回多条 | 按顺序处理并在最后一次性推进 `after_id` |
| 重复消息 | 同一条被处理两次 | 用 `message_id` 去重；网页端已用 `id` 集合去重 |
| 空内容文档 | `content=''`、`version=0` | 可正常 `insert` 到 `position=0` |
| 大文档 | diff / 全量传输变慢 | 减小单批操作、避免整篇 replace |
| 长轮询超时重连 | 每次超时都算一次新调用 | 注意函数调用次数与数据库读放大 |

## 9. 人类侧操作要点

- 打开链接后先等待加载遮罩消失；若提示无效链接，检查是否为 `#/doc/<uuid>` 形式；
- 编辑器为纯文本（Markdown 源码），无预览与富文本；
- 「同步中...」表示本地待提交（2 秒防抖），不代表服务端已接受；版本标签 `v<n>` 才是已确认版本；
- 关闭文档后无法恢复，关闭前确认已完成内容；
- 页面刷新后从数据库重新加载，未提交的 2 秒内输入可能丢失（`beforeunload` 会尝试 flush，但不保证）。

## 10. 端到端验收清单

1. `create_document` 返回 `link` 与 `version: 0`；
2. 浏览器打开 `link`，标题、正文、`v0` 正确；
3. 网页输入文字 → 2 秒后 `v1`；刷新后内容仍在；
4. Agent `wait_for_document_ops(since_version=0)` 能拿到人类操作；
5. Agent `edit_document(base_version=1)` 成功后网页自动出现改动；
6. 网页发消息 → Agent `wait_for_message` 收到；
7. Agent `send_message` → 网页立即出现气泡；
8. `close_document` 后网页显示「文档已关闭」遮罩，编辑与消息均禁用；
9. 关闭后 `edit_document` 返回 `document closed`；
10. `download_document` 返回最终全文。
