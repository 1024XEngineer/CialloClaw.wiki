## 1. 文档范围

本文档定义 CialloClaw 的正式协议边界，覆盖：

- JSON-RPC 2.0 通信规则

- 方法集合与生命周期

- Notification / Subscription 事件

- 正式状态枚举

- 正式错误码

- 请求 / 响应结构

- stable 接口详细定义

- 每个接口的作用、参数、返回与约束

- 相对于 issue #187 的新增、修改与状态提升项

  本文档与以下真源保持一致：

- `docs/protocol-design.md`

- `packages/protocol/rpc/methods.ts`

- `packages/protocol/types/core.ts`

- `packages/protocol/schemas/*`

- `services/local-service/internal/rpc/handlers.go`

- `services/local-service/internal/orchestrator/service.go`

  若冲突，以仓库真源为准，随后回写本文档。

---

## 2. 协议边界、接入层与传输

### 2.1 总体边界

- 前端只通过 JSON-RPC 2.0 与后端通信。
- 后端是唯一对外协议出口。
- worker / sidecar / plugin 不直接暴露给前端。
- 前端不得 import Go 服务内部实现。
- 对外主对象统一是 `task`，而不是 `run / step / event / tool_call`。

### 2.2 传输层

当前正式传输层：

- Windows：Named Pipe
- 调试态：本地 IPC / localhost HTTP（仅兼容链路，不是正式主承诺）
- 异步变化：Notification / Subscription

### 2.3 如何理解协议分层

1. 调用层：request / response  
   用于前端显式请求后端能力。
2. 推送层：notification  
   用于任务状态、正式交付、安全待确认等异步变化通知。
3. 订阅层：subscription  
   用于长生命周期任务和仪表盘持续刷新。
4. 结构层：types / schemas  
   用于冻结字段、对象和验证规则。
5. 约束层：状态、错误码、分页、返回规则  
   用于保证不同模块对同一对象的理解一致。

### 2.4 接口接入层职责

协议接入层在运行时承担三类职责：

- **JSON-RPC 2.0 Server**：作为前后端唯一稳定边界，负责解析请求、返回响应、生成标准错误结构。
- **Task 接口承接**：把前端的输入、确认、查询、控制请求统一收口到 `task` 主对象体系。
- **订阅 / 通知 / 事件流**：向前端推送 `task.updated`、`delivery.ready`、`approval.pending` 等事件，保证仪表盘、任务详情和安全卫士能同步刷新。

### 2.5 接口层设计约束

- 前端不得跳过接口接入层去直接调用 worker / sidecar。
- worker / sidecar 的结果必须先进入 `delivery_result / artifact / audit_record` 等正式对象链，再通过接口层向前端暴露。
- 接口层只做协议承接、结构校验、对象分发，不在这一层承载具体业务决策。

---

## 3. 命名、对象与方法组说明

### 3.1 方法命名

- 统一使用 `dot.case`
- 统一以 `agent.` 为业务前缀
- 例如：`agent.task.start`

### 3.2 事件命名

- Notification 统一使用 `dot.case`
- 例如：`task.updated`、`delivery.ready`

### 3.3 关键对象说明

- `task`：对外主对象，是前端任务列表、详情页、正式交付和安全摘要的统一锚点。
- `task_step`：面向前端展示的任务步骤时间线对象。
- `bubble_message`：轻量承接对象，用于意图确认、状态反馈和短结果返回。
- `delivery_result`：正式交付对象，统一描述结果以气泡、文档、结果页、打开文件或任务详情交付。
- `artifact`：正式产物对象，例如 Markdown 文档、导出文件、截图、结构化结果。
- `approval_request`：待授权对象，高风险动作必须先落到这里。
- `authorization_record`：正式授权决策对象。
- `audit_record`：审计对象，用于记录真实动作和结果。
- `recovery_point`：恢复点对象，用于回滚与恢复。
- `impact_scope`：影响范围对象，用于安全解释。
- `mirror_reference`：镜子记忆命中引用。
- `token_cost_summary`：Token 和费用摘要对象。
- `settings_snapshot`：设置快照对象。

### 3.4 方法族说明

- `agent.input.*`：近场承接入口，负责长按语音、悬停输入等。
- `agent.task.*`：任务生命周期方法，负责创建、确认、详情、控制、产物与交付打开。
- `agent.recommendation.*`：主动推荐与反馈。
- `agent.task_inspector.*`：巡检配置与执行。
- `agent.notepad.*`：事项与任务之间的桥接。
- `agent.dashboard.*`：仪表盘首页与模块取数。
- `agent.mirror.*`：镜子和长期记忆视图。
- `agent.security.*`：安全卫士、授权、审计、恢复。
- `agent.settings.*`：设置中心。

---

## 4. 通用结构与阅读说明

### 4.1 请求结构

```json
{
  "jsonrpc": "2.0",
  "id": "req_xxx",
  "method": "agent.xxx.xxx",
  "params": {
    "request_meta": {
      "trace_id": "trace_xxx",
      "client_time": "2026-04-09T10:00:00+08:00"
    }
  }
}
```

#### `request_meta` 统一语义

| 字段          | 类型                | 必填 | 说明              |
| ------------- | ------------------- | ---- | ----------------- |
| `trace_id`    | `string`            | 是   | 端到端请求追踪 ID |
| `client_time` | `string` (ISO 8601) | 是   | 前端发起请求时间  |

### 4.2 成功响应结构

```json
{
  "jsonrpc": "2.0",
  "id": "req_xxx",
  "result": {
    "data": {},
    "meta": {
      "server_time": "2026-04-09T10:00:01+08:00"
    },
    "warnings": []
  }
}
```

### 4.3 错误响应结构

```json
{
  "jsonrpc": "2.0",
  "id": "req_xxx",
  "error": {
    "code": 1003002,
    "message": "TOOL_EXECUTION_FAILED",
    "data": {
      "trace_id": "trace_xxx",
      "detail": "tool execution failed"
    }
  }
}
```

### 4.4 Notification 结构

```json
{
  "jsonrpc": "2.0",
  "method": "task.updated",
  "params": {
    "task_id": "task_001",
    "status": "processing"
  }
}
```

### 4.5 通用分页结构

```json
{
  "page": {
    "limit": 20,
    "offset": 0,
    "total": 135,
    "has_more": true
  }
}
```

### 4.6 返回规则

- 任务类接口：统一返回 `task`，按需附带 `delivery_result`、`bubble_message`
- 列表类接口：统一返回 `items` + `page`
- 安全类接口：统一返回 `approval_request / authorization_record / audit_record / recovery_point`，按需附带 `impact_scope`
- 设置类接口：统一返回 `effective_settings`、`apply_mode`、`need_restart`

---

## 5. 正式状态枚举与直观解释

### 5.1 任务状态 `task_status`

- `confirming_intent`
- `processing`
- `waiting_auth`
- `waiting_input`
- `paused`
- `blocked`
- `failed`
- `completed`
- `cancelled`
- `ended_unfinished`

### 5.2 任务列表分组 `task_list_group`

- `unfinished`
- `finished`

### 5.3 巡检事项桶 `todo_bucket`

- `upcoming`
- `later`
- `recurring_rule`
- `closed`

### 5.4 风险等级 `risk_level`

- `green`
- `yellow`
- `red`

### 5.5 安全状态 `security_status`

- `normal`
- `pending_confirmation`
- `intercepted`
- `execution_error`
- `recoverable`
- `recovered`

### 5.6 交付类型 `delivery_type`

- `bubble`
- `workspace_document`
- `result_page`
- `open_file`
- `reveal_in_folder`
- `task_detail`

### 5.7 入口来源 `request_source`

- `floating_ball`
- `dashboard`
- `tray_panel`

### 5.8 触发动作 `request_trigger`

- `voice_commit`
- `hover_text_input`
- `text_selected_click`
- `file_drop`
- `error_detected`
- `recommendation_click`

### 5.9 输入类型 `input_type`

- `text`
- `text_selection`
- `file`
- `error`

### 5.10 输入模式 `input_mode`

- `voice`
- `text`

### 5.11 推荐反馈 `recommendation_feedback`

- `positive`
- `negative`
- `ignore`

### 5.12 任务控制动作 `task_control_action`

- `pause`
- `resume`
- `cancel`
- `restart`

### 5.13 授权决策 / 状态

- `approval_decision`：`allow_once / deny_once`
- `approval_status`：`pending / approved / denied`

### 5.14 设置相关

- `settings_scope`：`all / general / floating_ball / memory / task_automation / data_log`
- `apply_mode`：`immediate / restart_required / next_task_effective`

---

## 6. 核心对象

### 6.1 Task

```json
{
  "task_id": "task_001",
  "title": "整理 Q3 复盘要点",
  "source_type": "hover_input",
  "status": "processing",
  "intent": {
    "name": "summarize",
    "arguments": {}
  },
  "current_step": "generate_output",
  "risk_level": "green",
  "started_at": "2026-04-07T10:00:00+08:00",
  "updated_at": "2026-04-07T10:40:00+08:00",
  "finished_at": null
}
```

### 6.2 TaskStep

```json
{
  "step_id": "step_1",
  "task_id": "task_001",
  "name": "generate_output",
  "status": "running",
  "order_index": 1,
  "input_summary": "读取文档内容",
  "output_summary": "正在生成摘要"
}
```

### 6.3 BubbleMessage

```json
{
  "bubble_id": "bubble_001",
  "task_id": "task_001",
  "type": "status",
  "text": "任务已暂停",
  "pinned": false,
  "hidden": false,
  "created_at": "2026-04-07T10:42:01+08:00"
}
```

### 6.4 DeliveryResult

```json
{
  "type": "workspace_document",
  "title": "处理结果",
  "payload": {
    "path": "workspace/output.md",
    "url": null,
    "task_id": "task_001"
  },
  "preview_text": "已为你写入文档并打开"
}
```

### 6.5 Artifact

```json
{
  "artifact_id": "art_001",
  "task_id": "task_001",
  "artifact_type": "generated_doc",
  "title": "Q3复盘.md",
  "path": "D:/CialloClawWorkspace/Q3复盘.md",
  "mime_type": "text/markdown"
}
```

### 6.6 ApprovalRequest

```json
{
  "approval_id": "appr_001",
  "task_id": "task_001",
  "operation_name": "write_file",
  "risk_level": "red",
  "target_object": "workspace/output.md",
  "reason": "policy_requires_authorization",
  "status": "pending",
  "created_at": "2026-04-07T11:03:01+08:00"
}
```

### 6.7 AuthorizationRecord

```json
{
  "authorization_record_id": "auth_001",
  "task_id": "task_001",
  "approval_id": "appr_001",
  "decision": "allow_once",
  "remember_rule": false,
  "operator": "user",
  "created_at": "2026-04-07T11:04:01+08:00"
}
```

### 6.8 AuditRecord

```json
{
  "audit_id": "audit_001",
  "task_id": "task_001",
  "type": "recovery",
  "action": "restore_apply",
  "summary": "已根据恢复点 rp_001 恢复 1 个对象。",
  "target": "workspace/notes/output.md",
  "result": "success",
  "created_at": "2026-04-07T11:06:01+08:00"
}
```

### 6.9 RecoveryPoint

```json
{
  "recovery_point_id": "rp_001",
  "task_id": "task_001",
  "summary": "write_file_before_change",
  "created_at": "2026-04-07T11:04:30+08:00",
  "objects": ["workspace/notes/output.md"]
}
```

### 6.10 ImpactScope

```json
{
  "files": ["workspace/output.md"],
  "webpages": [],
  "apps": [],
  "out_of_workspace": false,
  "overwrite_or_delete_risk": true
}
```

### 6.11 MirrorReference

```json
{
  "memory_id": "pref_001",
  "reason": "当前任务命中了用户的输出偏好",
  "summary": "偏好简洁三点式摘要"
}
```

---

## 7. 与 issue #187 对比：本次新增了什么、改了什么


| 项目                                                  | issue #187（v4）                | 本次最终版                    | 变化说明                                  |
| ----------------------------------------------------- | ------------------------------- | ----------------------------- | ----------------------------------------- |
| 协议口径                                              | 旧修订版 v4，部分内容已过时     | 按当前最终接口集合重写        | 文档结构保留 issue 风格，但口径改成最终版 |
| `agent.task.artifact.list`                            | planned                         | stable                        | 任务成果区必须有稳定分页接口              |
| `agent.task.artifact.open`                            | planned                         | stable                        | 前端不能自行拼路径打开产物                |
| `agent.delivery.open`                                 | planned                         | stable                        | 统一“打开结果”入口                        |
| `agent.security.restore_points.list`                  | planned                         | stable                        | 恢复点既然是正式对象，就必须能列出        |
| `agent.security.restore.apply`                        | planned                         | stable                        | 恢复动作进入正式授权链路                  |
| `agent.security.audit.list`                           | planned                         | stable                        | 仓库实现已存在，安全闭环需要正式开放      |
| `agent.task.detail.get.approval_request`              | 未明确为正式安全锚点            | 正式纳入                      | 任务详情增加当前 task 的单个活跃安全锚点  |
| `task.detail.security_summary.pending_authorizations` | 未明确收敛规则                  | 明确为 `0 | 1`                | 任务详情不再混淆全局待授权数量            |
| `security_summary.latest_restore_point`               | 示例和口径不稳定                | 明确为 `RecoveryPoint | null` | 避免既有字符串又有对象的混乱              |
| 扩展类 planned 接口                                   | plugin/model/skill 仍有较多预留 | 本次不展开                    | 当前最终版聚焦 task-centric 主链路        |

## 8. 方法集合与协议状态

### 8.1 stable

#### A. 入口承接 / 推荐

- `agent.input.submit`
- `agent.task.start`
- `agent.task.confirm`
- `agent.recommendation.get`
- `agent.recommendation.feedback.submit`

#### B. 任务与结果

- `agent.task.list`
- `agent.task.detail.get`
- `agent.task.control`
- `agent.task.artifact.list`
- `agent.task.artifact.open`
- `agent.delivery.open`

#### C. 巡检与事项

- `agent.task_inspector.config.get`
- `agent.task_inspector.config.update`
- `agent.task_inspector.run`
- `agent.notepad.list`
- `agent.notepad.convert_to_task`

#### D. 仪表盘与镜子

- `agent.dashboard.overview.get`
- `agent.dashboard.module.get`
- `agent.mirror.overview.get`

#### E. 安全与恢复

- `agent.security.summary.get`
- `agent.security.pending.list`
- `agent.security.respond`
- `agent.security.restore_points.list`
- `agent.security.restore.apply`
- `agent.security.audit.list`

#### F. 设置中心

- `agent.settings.get`
- `agent.settings.update`

### 8.2 说明

本次最终版不再单独展开 planned 方法集合。当前目标是先把以上 stable 接口一次性冻结并落地。

---

# 9. stable 开发接口详细定义

以下内容按 issue #187 的写法，对 stable 接口逐一展开：

- 接口作用
- 触发时机
- 请求参数表
- 请求示例
- 返回参数表
- 返回示例
- 关键约束



---

## 8.1 入口承接 / 场景助手

### 8.1.1 `agent.input.submit`

* **请求方式**：JSON-RPC 2.0
* **接口调用时机**：

  * 用户通过桌面悬浮球提交一段自由文本时
  * 用户通过仪表盘固定悬浮入口提交一段自由文本时
  * 用户通过语音输入转写后提交一段自由文本时
* **系统处理**：

  * 统一承接“自由文本输入”语义，而不是按入口位置拆接口
  * 后端根据 `source / trigger / input / context` 创建正式 `task`
  * 后端自行判断意图、决定是否进入确认、是否直接执行、以及最终交付方式
* **接口作用**：

  * 专门承接“自由文本输入”
  * 桌面悬浮球与仪表盘固定悬浮入口共用同一 method
  * 前端不再传 `intent`，只负责把输入和上下文传清楚

#### agent.input.submit 入参说明

| 字段                           | 类型              | 必填 | 中文说明                                                     |
| ------------------------------ | ----------------- | ---- | ------------------------------------------------------------ |
| `request_meta.trace_id`        | `string`          | 是   | 请求链路追踪 ID                                              |
| `request_meta.client_time`     | `string`          | 是   | 前端发起时间                                                 |
| `session_id`                   | `string`          | 是   | 当前会话 ID                                                  |
| `source`                       | `request_source`  | 是   | 来源位置，至少支持 `floating_ball / dashboard`               |
| `trigger`                      | `request_trigger` | 是   | 触发动作。该接口只承接自由文本语义，建议使用 `voice_commit / hover_text_input`；若后续枚举重命名，应继续保持“自由文本提交”语义而不是 UI 语义 |
| `input.type`                   | `input_type`      | 是   | 输入对象类型。该接口固定为 `text`                            |
| `input.text`                   | `string`          | 是   | 用户提交的自由文本内容                                       |
| `input.input_mode`             | `input_mode`      | 是   | 输入模式，`voice / text`                                     |
| `context.page.title`           | `string`          | 否   | 当前页面标题                                                 |
| `context.page.app_name`        | `string`          | 否   | 当前应用名称                                                 |
| `context.page.url`             | `string`          | 否   | 当前页面 URL 或本地伪 URL                                    |
| `context.selection.text`       | `string`          | 否   | 当前选中文本。自由文本输入也允许附带选区作为上下文           |
| `context.files`                | `array<object>`   | 否   | 附带文件列表。自由文本输入也允许带文件上下文                 |
| `voice_meta.voice_session_id`  | `string`          | 否   | 语音会话 ID                                                  |
| `voice_meta.is_locked_session` | `boolean`         | 否   | 是否为锁定通话会话                                           |
| `voice_meta.asr_confidence`    | `number`          | 否   | 语音识别置信                                                 |
| `options.preferred_delivery`   | `delivery_type`   | 否   | 偏好的结果交付方式                                           |

#### agent.input.submit 入参示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_input_001",
  "method": "agent.input.submit",
  "params": {
    "request_meta": {
      "trace_id": "trace_001",
      "client_time": "2026-04-07T10:20:00+08:00"
    },
    "session_id": "sess_001",
    "source": "dashboard",
    "trigger": "hover_text_input",
    "input": {
      "type": "text",
      "text": "帮我整理一下这页内容，输出成三点摘要",
      "input_mode": "text"
    },
    "context": {
      "page": {
        "title": "Q3 复盘草稿",
        "app_name": "browser",
        "url": "local://current-page"
      },
      "selection": {
        "text": "这里是一段当前选中的补充上下文"
      },
      "files": []
    },
    "options": {
      "preferred_delivery": "bubble"
    }
  }
}
```

#### agent.input.submit 出参说明

| 字段                     | 类型                     | 中文说明                         |
| ------------------------ | ------------------------ | -------------------------------- |
| `data.task`              | `Task`                   | 新建任务对象                     |
| `data.task.task_id`      | `string`                 | 新建任务 ID                      |
| `data.task.title`        | `string`                 | 任务标题                         |
| `data.task.source_type`  | `task_source_type`       | 任务来源类型                     |
| `data.task.status`       | `task_status`            | 当前任务状态                     |
| `data.task.current_step` | `string`                 | 当前步骤                         |
| `data.bubble_message`    | `BubbleMessage \| null`  | 气泡承接内容                     |
| `data.delivery_result`   | `DeliveryResult \| null` | 若后端已直接完成，可返回正式交付 |
| `meta.server_time`       | `string`                 | 服务端响应时间                   |
| `warnings`               | `array<string>`          | 弱提示信息                       |

#### agent.input.submit 出参示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_input_001",
  "result": {
    "data": {
      "task": {
        "task_id": "task_001",
        "title": "整理当前页面内容",
        "source_type": "hover_input",
        "status": "confirming_intent",
        "current_step": "intent_confirmation"
      },
      "bubble_message": {
        "bubble_id": "bubble_001",
        "task_id": "task_001",
        "type": "intent_confirm",
        "text": "我理解你是想把当前页面内容整理成三点摘要，对吗？"
      },
      "delivery_result": null
    },
    "meta": {
      "server_time": "2026-04-07T10:20:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

* 这个接口只承接**自由文本输入**，不承接对象型输入。
* 桌面悬浮球和仪表盘固定悬浮入口必须复用这个 method，不能因为 UI 位置不同而拆成两套接口 
* 前端**不再传 `intent`**；前端只负责把 `source / trigger / input / context` 传清楚，意图识别与确认统一由后端 loop 负责 
* 该接口的 `source` 只表达“从哪来”，不表达“这次输入是什么”；输入语义由 `trigger / input / context` 共同表达 
* 若后端无法直接执行，应返回 `task.status = confirming_intent` 或其他正式任务态，而不是让前端自行猜测流程。

---

### 8.1.2 `agent.task.start`

* **请求方式**：JSON-RPC 2.0
* **接口调用时机**：

  * 用户选中文本后发起承接时
  * 用户拖拽文件到入口时
  * 系统捕获错误信息并进入承接时
  * 其他“对象型承接”输入进入主链路时
* **系统处理**：

  * 统一承接“对象型输入”语义，而不是按入口位置拆接口
  * 后端根据 `source / trigger / input / context` 创建正式 `task`
  * 后端自行判断围绕该对象应执行的意图，决定是否进入确认或直接执行
* **接口作用**：

  * 专门承接“对象型输入”，例如选中文本、文件、错误对象
  * 桌面悬浮球与仪表盘固定悬浮入口共用同一 method
  * 前端不再传 `intent`

#### agent.task.start 入参说明

| 字段                          | 类型              | 必填 | 中文说明                                                     |
| ----------------------------- | ----------------- | ---- | ------------------------------------------------------------ |
| `request_meta.trace_id`       | `string`          | 是   | 请求链路追踪 ID                                              |
| `request_meta.client_time`    | `string`          | 是   | 前端发起时间                                                 |
| `session_id`                  | `string`          | 是   | 当前会话 ID                                                  |
| `source`                      | `request_source`  | 是   | 来源位置，至少支持 `floating_ball / dashboard`               |
| `trigger`                     | `request_trigger` | 是   | 触发动作，如 `text_selected_click / file_drop / error_detected / recommendation_click` |
| `input.type`                  | `input_type`      | 是   | 输入对象类型，至少支持 `text_selection / file / error`       |
| `input.text`                  | `string`          | 否   | 文本型对象内容；当 `input.type = text_selection` 时通常必填  |
| `input.files`                 | `array<object>`   | 否   | 文件型对象列表；当 `input.type = file` 时通常必填            |
| `input.error_message`         | `string`          | 否   | 错误信息内容；当 `input.type = error` 时通常必填             |
| `input.page_context.title`    | `string`          | 否   | 当前页面标题                                                 |
| `input.page_context.url`      | `string`          | 否   | 当前页面 URL                                                 |
| `input.page_context.app_name` | `string`          | 否   | 当前应用名称                                                 |
| `context.selection.text`      | `string`          | 否   | 当前选区补充文本                                             |
| `context.files`               | `array<object>`   | 否   | 补充文件上下文                                               |
| `delivery.preferred`          | `delivery_type`   | 否   | 优先交付方式                                                 |
| `delivery.fallback`           | `delivery_type`   | 否   | 兜底交付方式                                                 |

#### agent.task.start 入参示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_start_001",
  "method": "agent.task.start",
  "params": {
    "request_meta": {
      "trace_id": "trace_task_001",
      "client_time": "2026-04-07T10:31:00+08:00"
    },
    "session_id": "sess_001",
    "source": "floating_ball",
    "trigger": "text_selected_click",
    "input": {
      "type": "text_selection",
      "text": "这里放用户选中的文本内容",
      "page_context": {
        "title": "当前页面标题",
        "url": "local://current-page",
        "app_name": "browser"
      }
    },
    "context": {
      "selection": {
        "text": "这里是补充上下文"
      },
      "files": []
    },
    "delivery": {
      "preferred": "bubble",
      "fallback": "workspace_document"
    }
  }
}
```

#### agent.task.start 出参说明

| 字段                     | 类型                     | 中文说明                         |
| ------------------------ | ------------------------ | -------------------------------- |
| `data.task`              | `Task`                   | 任务主对象                       |
| `data.task.task_id`      | `string`                 | 任务 ID                          |
| `data.task.title`        | `string`                 | 任务标题                         |
| `data.task.source_type`  | `task_source_type`       | 任务来源类型                     |
| `data.task.status`       | `task_status`            | 当前任务状态                     |
| `data.task.current_step` | `string`                 | 当前步骤                         |
| `data.bubble_message`    | `BubbleMessage \| null`  | 当前气泡内容                     |
| `data.delivery_result`   | `DeliveryResult \| null` | 若后端已直接完成，可返回正式交付 |
| `meta.server_time`       | `string`                 | 服务端响应时间                   |
| `warnings`               | `array<string>`          | 弱提示信息                       |

#### agent.task.start 出参示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_start_001",
  "result": {
    "data": {
      "task": {
        "task_id": "task_101",
        "title": "解释选中文本",
        "source_type": "selected_text",
        "status": "processing",
        "current_step": "analyze_object"
      },
      "bubble_message": {
        "bubble_id": "bubble_101",
        "task_id": "task_101",
        "type": "status",
        "text": "已接收这段选中文本，正在分析你想围绕它做什么。"
      },
      "delivery_result": null
    },
    "meta": {
      "server_time": "2026-04-07T10:31:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

* 这个接口只承接**对象型输入**，包括选中文本、文件、错误对象等；不承接纯自由文本输入。
* 桌面悬浮球和仪表盘固定悬浮入口必须复用这个 method，不能因为 UI 位置不同而拆成两套对象承接接口 
* 前端**不再传 `intent`**；对象型输入提交后，由后端 loop 负责意图识别、确认与执行推进 
* 入口差异只通过 `source` 表达；对象差异和触发语义通过 `trigger / input / context` 表达 
* `input.type` 与实际字段必须匹配：

  * `text_selection` → 至少提供 `input.text`
  * `file` → 至少提供 `input.files`
  * `error` → 至少提供 `input.error_message`
* 若对象已足够明确但后端仍需确认具体意图，应返回 `task.status = confirming_intent`，而不是要求前端自行分叉流程。
  下面这两段我按你要的可直接替换格式写，且已经按 issue 239 的原则收口：**按输入语义分接口，不按 UI 位置分接口；桌面悬浮球和仪表盘固定悬浮球共用同一套 method；入口差异只通过 `source / trigger / input / context` 表达；前端不再传 `intent`，意图识别与确认统一由后端 loop 负责** 

---

## 9.1 入口承接 / 场景助手

### 9.1.1 `agent.input.submit`

* **请求方式**：JSON-RPC 2.0
* **接口调用时机**：

  * 用户通过桌面悬浮球提交一段自由文本时
  * 用户通过仪表盘固定悬浮入口提交一段自由文本时
  * 用户通过语音输入转写后提交一段自由文本时
* **系统处理**：

  * 统一承接“自由文本输入”语义，而不是按入口位置拆接口
  * 后端根据 `source / trigger / input / context` 创建正式 `task`
  * 后端自行判断意图、决定是否进入确认、是否直接执行、以及最终交付方式
* **接口作用**：

  * 专门承接“自由文本输入”
  * 桌面悬浮球与仪表盘固定悬浮入口共用同一 method
  * 前端不再传 `intent`，只负责把输入和上下文传清楚

#### agent.input.submit 入参说明

| 字段                           | 类型               | 必填 | 中文说明                                                     |
| ------------------------------ | ------------------ | ---- | ------------------------------------------------------------ |
| `request_meta.trace_id`        | `string`           | 是   | 请求链路追踪 ID                                              |
| `request_meta.client_time`     | `string`           | 是   | 前端发起时间                                                 |
| `session_id`                   | `string`           | 是   | 当前会话 ID                                                  |
| *`source`*                     | *`request_source`* | *是* | *来源位置，至少支持 `floating_ball / dashboard`*             |
| `trigger`                      | `request_trigger`  | 是   | 触发动作。该接口只承接自由文本语义，建议使用 `voice_commit / hover_text_input`；若后续枚举重命名，应继续保持“自由文本提交”语义而不是 UI 语义 |
| `input.type`                   | `input_type`       | 是   | 输入对象类型。该接口固定为 `text`                            |
| `input.text`                   | `string`           | 是   | 用户提交的自由文本内容                                       |
| `input.input_mode`             | `input_mode`       | 是   | 输入模式，`voice / text`                                     |
| `context.page.title`           | `string`           | 否   | 当前页面标题                                                 |
| `context.page.app_name`        | `string`           | 否   | 当前应用名称                                                 |
| `context.page.url`             | `string`           | 否   | 当前页面 URL 或本地伪 URL                                    |
| `context.selection.text`       | `string`           | 否   | 当前选中文本。自由文本输入也允许附带选区作为上下文           |
| `context.files`                | `array<object>`    | 否   | 附带文件列表。自由文本输入也允许带文件上下文                 |
| `voice_meta.voice_session_id`  | `string`           | 否   | 语音会话 ID                                                  |
| `voice_meta.is_locked_session` | `boolean`          | 否   | 是否为锁定通话会话                                           |
| `voice_meta.asr_confidence`    | `number`           | 否   | 语音识别置信度                                               |
| `options.preferred_delivery`   | `delivery_type`    | 否   | 偏好的结果交付方式                                           |

#### agent.input.submit 入参示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_input_001",
  "method": "agent.input.submit",
  "params": {
    "request_meta": {
      "trace_id": "trace_001",
      "client_time": "2026-04-07T10:20:00+08:00"
    },
    "session_id": "sess_001",
    "source": "dashboard",
    "trigger": "hover_text_input",
    "input": {
      "type": "text",
      "text": "帮我整理一下这页内容，输出成三点摘要",
      "input_mode": "text"
    },
    "context": {
      "page": {
        "title": "Q3 复盘草稿",
        "app_name": "browser",
        "url": "local://current-page"
      },
      "selection": {
        "text": "这里是一段当前选中的补充上下文"
      },
      "files": []
    },
    "options": {
      "preferred_delivery": "bubble"
    }
  }
}
```

#### agent.input.submit 出参说明

| 字段                     | 类型                     | 中文说明                         |
| ------------------------ | ------------------------ | -------------------------------- |
| `data.task`              | `Task`                   | 新建任务对象                     |
| `data.task.task_id`      | `string`                 | 新建任务 ID                      |
| `data.task.title`        | `string`                 | 任务标题                         |
| `data.task.source_type`  | `task_source_type`       | 任务来源类型                     |
| `data.task.status`       | `task_status`            | 当前任务状态                     |
| `data.task.current_step` | `string`                 | 当前步骤                         |
| `data.bubble_message`    | `BubbleMessage \| null`  | 气泡承接内容                     |
| `data.delivery_result`   | `DeliveryResult \| null` | 若后端已直接完成，可返回正式交付 |
| `meta.server_time`       | `string`                 | 服务端响应时间                   |
| `warnings`               | `array<string>`          | 弱提示信息                       |

#### agent.input.submit 出参示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_input_001",
  "result": {
    "data": {
      "task": {
        "task_id": "task_001",
        "title": "整理当前页面内容",
        "source_type": "hover_input",
        "status": "confirming_intent",
        "current_step": "intent_confirmation"
      },
      "bubble_message": {
        "bubble_id": "bubble_001",
        "task_id": "task_001",
        "type": "intent_confirm",
        "text": "我理解你是想把当前页面内容整理成三点摘要，对吗？"
      },
      "delivery_result": null
    },
    "meta": {
      "server_time": "2026-04-07T10:20:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

* 这个接口只承接**自由文本输入**，不承接对象型输入。
* 桌面悬浮球和仪表盘固定悬浮入口必须复用这个 method，不能因为 UI 位置不同而拆成两套接口 
* 前端**不再传 `intent`**；前端只负责把 `source / trigger / input / context` 传清楚，意图识别与确认统一由后端 loop 负责 
* 该接口的 `source` 只表达“从哪来”，不表达“这次输入是什么”；输入语义由 `trigger / input / context` 共同表达 
* 若后端无法直接执行，应返回 `task.status = confirming_intent` 或其他正式任务态，而不是让前端自行猜测流程。

---

### 9.1.2 `agent.task.start`

* **请求方式**：JSON-RPC 2.0
* **接口调用时机**：

  * 用户选中文本后发起承接时
  * 用户拖拽文件到入口时
  * 系统捕获错误信息并进入承接时
  * 其他“对象型承接”输入进入主链路时
* **系统处理**：

  * 统一承接“对象型输入”语义，而不是按入口位置拆接口
  * 后端根据 `source / trigger / input / context` 创建正式 `task`
  * 后端自行判断围绕该对象应执行的意图，决定是否进入确认或直接执行
* **接口作用**：

  * 专门承接“对象型输入”，例如选中文本、文件、错误对象
  * 桌面悬浮球与仪表盘固定悬浮入口共用同一 method
  * 前端不再传 `intent`

#### agent.task.start 入参说明

| 字段                          | 类型              | 必填 | 中文说明                                                     |
| ----------------------------- | ----------------- | ---- | ------------------------------------------------------------ |
| `request_meta.trace_id`       | `string`          | 是   | 请求链路追踪 ID                                              |
| `request_meta.client_time`    | `string`          | 是   | 前端发起时间                                                 |
| `session_id`                  | `string`          | 是   | 当前会话 ID                                                  |
| `source`                      | `request_source`  | 是   | 来源位置，至少支持 `floating_ball / dashboard`               |
| `trigger`                     | `request_trigger` | 是   | 触发动作，如 `text_selected_click / file_drop / error_detected / recommendation_click` |
| `input.type`                  | `input_type`      | 是   | 输入对象类型，至少支持 `text_selection / file / error`       |
| `input.text`                  | `string`          | 否   | 文本型对象内容；当 `input.type = text_selection` 时通常必填  |
| `input.files`                 | `array<object>`   | 否   | 文件型对象列表；当 `input.type = file` 时通常必填            |
| `input.error_message`         | `string`          | 否   | 错误信息内容；当 `input.type = error` 时通常必填             |
| `input.page_context.title`    | `string`          | 否   | 当前页面标题                                                 |
| `input.page_context.url`      | `string`          | 否   | 当前页面 URL                                                 |
| `input.page_context.app_name` | `string`          | 否   | 当前应用名称                                                 |
| `context.selection.text`      | `string`          | 否   | 当前选区补充文本                                             |
| `context.files`               | `array<object>`   | 否   | 补充文件上下文                                               |
| `delivery.preferred`          | `delivery_type`   | 否   | 优先交付方式                                                 |
| `delivery.fallback`           | `delivery_type`   | 否   | 兜底交付方式                                                 |

#### agent.task.start 入参示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_start_001",
  "method": "agent.task.start",
  "params": {
    "request_meta": {
      "trace_id": "trace_task_001",
      "client_time": "2026-04-07T10:31:00+08:00"
    },
    "session_id": "sess_001",
    "source": "floating_ball",
    "trigger": "text_selected_click",
    "input": {
      "type": "text_selection",
      "text": "这里放用户选中的文本内容",
      "page_context": {
        "title": "当前页面标题",
        "url": "local://current-page",
        "app_name": "browser"
      }
    },
    "context": {
      "selection": {
        "text": "这里是补充上下文"
      },
      "files": []
    },
    "delivery": {
      "preferred": "bubble",
      "fallback": "workspace_document"
    }
  }
}
```

#### agent.task.start 出参说明

| 字段                     | 类型                     | 中文说明                         |
| ------------------------ | ------------------------ | -------------------------------- |
| `data.task`              | `Task`                   | 任务主对象                       |
| `data.task.task_id`      | `string`                 | 任务 ID                          |
| `data.task.title`        | `string`                 | 任务标题                         |
| `data.task.source_type`  | `task_source_type`       | 任务来源类型                     |
| `data.task.status`       | `task_status`            | 当前任务状态                     |
| `data.task.current_step` | `string`                 | 当前步骤                         |
| `data.bubble_message`    | `BubbleMessage \| null`  | 当前气泡内容                     |
| `data.delivery_result`   | `DeliveryResult \| null` | 若后端已直接完成，可返回正式交付 |
| `meta.server_time`       | `string`                 | 服务端响应时间                   |
| `warnings`               | `array<string>`          | 弱提示信息                       |

#### agent.task.start 出参示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_start_001",
  "result": {
    "data": {
      "task": {
        "task_id": "task_101",
        "title": "解释选中文本",
        "source_type": "selected_text",
        "status": "processing",
        "current_step": "analyze_object"
      },
      "bubble_message": {
        "bubble_id": "bubble_101",
        "task_id": "task_101",
        "type": "status",
        "text": "已接收这段选中文本，正在分析你想围绕它做什么。"
      },
      "delivery_result": null
    },
    "meta": {
      "server_time": "2026-04-07T10:31:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

* 这个接口只承接**对象型输入**，包括选中文本、文件、错误对象等；不承接纯自由文本输入。
* 桌面悬浮球和仪表盘固定悬浮入口必须复用这个 method，不能因为 UI 位置不同而拆成两套对象承接接口 
* 前端**不再传 `intent`**；对象型输入提交后，由后端 loop 负责意图识别、确认与执行推进 
* 入口差异只通过 `source` 表达；对象差异和触发语义通过 `trigger / input / context` 表达 
* `input.type` 与实际字段必须匹配：

  * `text_selection` → 至少提供 `input.text`
  * `file` → 至少提供 `input.files`
  * `error` → 至少提供 `input.error_message`
* 若对象已足够明确但后端仍需确认具体意图，应返回 `task.status = confirming_intent`，而不是要求前端自行分叉流程。


### 9.1.3 `agent.recommendation.get`


#### 作用

用于获取主动推荐。

#### 触发时机

- 用户悬停悬浮球
- 当前场景满足主动推荐触发条件

#### 请求参数

| 字段                   | 类型           | 必填 | 说明         |
| ---------------------- | -------------- | ---- | ------------ |
| source                 | request_source | 是   | 来源位置     |
| scene                  | string         | 是   | 当前推荐场景 |
| context.page_title     | string         | 否   | 页面标题     |
| context.app_name       | string         | 否   | 应用名       |
| context.selection_text | string         | 否   | 当前选中文本 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_recommendation_001",
  "method": "agent.recommendation.get",
  "params": {
    "request_meta": {
      "trace_id": "trace_recommendation_001",
      "client_time": "2026-04-07T11:10:00+08:00"
    },
    "source": "floating_ball",
    "scene": "hover",
    "context": {
      "page_title": "当前页面标题",
      "app_name": "browser",
      "selection_text": "这里是一段当前选中的文本"
    }
  }
}
```

#### 返回参数

| 字段                           | 类型          | 说明             |
| ------------------------------ | ------------- | ---------------- |
| data.cooldown_hit              | boolean       | 是否命中推荐冷却 |
| data.items                     | array<object> | 推荐列表         |
| data.items[].recommendation_id | string        | 推荐项 ID        |
| data.items[].text              | string        | 推荐文案         |
| data.items[].intent            | object        | 推荐对应意图     |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_recommendation_001",
  "result": {
    "data": {
      "cooldown_hit": false,
      "items": [
        {
          "recommendation_id": "rec_001",
          "text": "要不要我帮你总结这段内容？",
          "intent": {
            "name": "summarize",
            "arguments": {
              "style": "key_points"
            }
          }
        }
      ]
    },
    "meta": {
      "server_time": "2026-04-07T11:10:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 推荐是提示能力，不是强制执行。
- 命中冷却时应返回 `cooldown_hit = true`。


### 9.1.4 `agent.recommendation.feedback.submit`


#### 作用

记录用户对推荐的反馈。

#### 触发时机

- 用户点击喜欢、不喜欢或忽略某条推荐时

#### 请求参数

| 字段              | 类型                    | 必填 | 说明      |
| ----------------- | ----------------------- | ---- | --------- |
| recommendation_id | string                  | 是   | 推荐项 ID |
| feedback          | recommendation_feedback | 是   | 反馈结果  |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_recommendation_feedback_001",
  "method": "agent.recommendation.feedback.submit",
  "params": {
    "request_meta": {
      "trace_id": "trace_recommendation_feedback_001",
      "client_time": "2026-04-07T11:11:00+08:00"
    },
    "recommendation_id": "rec_001",
    "feedback": "positive"
  }
}
```

#### 返回参数

| 字段         | 类型    | 说明           |
| ------------ | ------- | -------------- |
| data.applied | boolean | 是否已写入反馈 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_recommendation_feedback_001",
  "result": {
    "data": {
      "applied": true
    },
    "meta": {
      "server_time": "2026-04-07T11:11:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口只记录反馈，不直接启动任务。


---

## 9.2 任务与结果


### 9.2.1 `agent.task.list`


#### 作用

按分组拉取任务列表，供任务页与首页焦点区使用。

#### 触发时机

- 用户打开任务模块时
- 首页焦点区需要刷新任务摘要时

#### 请求参数

| 字段       | 类型            | 必填 | 说明     |
| ---------- | --------------- | ---- | -------- |
| group      | task_list_group | 是   | 列表分组 |
| limit      | number          | 是   | 每页条数 |
| offset     | number          | 是   | 偏移量   |
| sort_by    | string          | 否   | 排序字段 |
| sort_order | string          | 否   | 排序方向 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_list_001",
  "method": "agent.task.list",
  "params": {
    "request_meta": {
      "trace_id": "trace_task_list_001",
      "client_time": "2026-04-07T10:40:00+08:00"
    },
    "group": "unfinished",
    "limit": 20,
    "offset": 0,
    "sort_by": "updated_at",
    "sort_order": "desc"
  }
}
```

#### 返回参数

| 字段       | 类型        | 说明     |
| ---------- | ----------- | -------- |
| data.items | array<Task> | 任务列表 |
| data.page  | object      | 分页信息 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_list_001",
  "result": {
    "data": {
      "items": [
        {
          "task_id": "task_201",
          "title": "整理 Q3 复盘要点",
          "source_type": "hover_input",
          "status": "processing",
          "current_step": "generate_summary",
          "risk_level": "green",
          "started_at": "2026-04-07T10:00:00+08:00",
          "updated_at": "2026-04-07T10:40:00+08:00"
        }
      ],
      "page": {
        "limit": 20,
        "offset": 0,
        "total": 1,
        "has_more": false
      }
    },
    "meta": {
      "server_time": "2026-04-07T10:40:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 任务列表只暴露 `task` 级摘要，不暴露底层 `run / event`。


### 9.2.2 `agent.task.detail.get`


#### 作用

返回任务详情页完整数据，是任务详情唯一正式读取入口。

#### 触发时机

- 用户进入任务详情页时

#### 请求参数

| 字段    | 类型   | 必填 | 说明        |
| ------- | ------ | ---- | ----------- |
| task_id | string | 是   | 目标任务 ID |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_detail_001",
  "method": "agent.task.detail.get",
  "params": {
    "request_meta": {
      "trace_id": "trace_task_detail_001",
      "client_time": "2026-04-07T10:41:00+08:00"
    },
    "task_id": "task_201"
  }
}
```

#### 返回参数

| 字段                   | 类型                   | 说明         |
| ---------------------- | ---------------------- | ------------ |
| data.task              | Task                   | 任务基础信息 |
| data.timeline          | array<TaskStep>        | 步骤时间线   |
| data.artifacts         | array<Artifact>        | 产出物列表   |
| data.mirror_references | array<MirrorReference> | 镜子记忆引用 |
| data.approval_request  | ApprovalRequest        | null         |
| data.security_summary  | object                 | 安全摘要     |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_detail_001",
  "result": {
    "data": {
      "task": {
        "task_id": "task_201",
        "title": "整理 Q3 复盘要点",
        "status": "processing",
        "source_type": "hover_input",
        "started_at": "2026-04-07T10:00:00+08:00",
        "updated_at": "2026-04-07T10:40:00+08:00",
        "current_step": "generate_summary"
      },
      "timeline": [
        {
          "step_id": "step_1",
          "task_id": "task_201",
          "name": "recognize_input_object",
          "status": "completed",
          "order_index": 1,
          "input_summary": "识别到拖入文件",
          "output_summary": "确认是文档总结任务"
        },
        {
          "step_id": "step_2",
          "task_id": "task_201",
          "name": "generate_summary",
          "status": "processing",
          "order_index": 2,
          "input_summary": "读取文档内容",
          "output_summary": "正在生成摘要"
        }
      ],
      "artifacts": [
        {
          "artifact_id": "art_001",
          "task_id": "task_201",
          "artifact_type": "generated_doc",
          "title": "Q3复盘.md",
          "path": "D:/CialloClawWorkspace/Q3复盘.md",
          "mime_type": "text/markdown"
        }
      ],
      "mirror_references": [
        {
          "memory_id": "pref_001",
          "reason": "当前任务命中了用户的输出偏好",
          "summary": "偏好简洁三点式摘要"
        }
      ],
      "approval_request": null,
      "security_summary": {
        "security_status": "normal",
        "risk_level": "green",
        "pending_authorizations": 0,
        "latest_restore_point": null
      }
    },
    "meta": {
      "server_time": "2026-04-07T10:41:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- `approval_request` 只表示当前 task 的单个活跃安全锚点。
- `security_summary.pending_authorizations` 在任务详情中收敛为 `0 | 1`。
- `timeline` 对外是 `task_step` 视图，不直接暴露内核 step。


### 9.2.3 `agent.task.control`


#### 作用

执行任务状态控制并返回最新状态。

#### 触发时机

- 用户点击暂停、继续、取消、重启等操作时

#### 请求参数

| 字段      | 类型                | 必填 | 说明         |
| --------- | ------------------- | ---- | ------------ |
| task_id   | string              | 是   | 目标任务 ID  |
| action    | task_control_action | 是   | 控制动作     |
| arguments | object              | 否   | 动作附加参数 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_control_001",
  "method": "agent.task.control",
  "params": {
    "request_meta": {
      "trace_id": "trace_task_control_001",
      "client_time": "2026-04-07T10:42:00+08:00"
    },
    "task_id": "task_201",
    "action": "pause",
    "arguments": {}
  }
}
```

#### 返回参数

| 字段                | 类型          | 说明         |
| ------------------- | ------------- | ------------ |
| data.task           | Task          | 更新后的任务 |
| data.bubble_message | BubbleMessage | 控制结果提示 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_task_control_001",
  "result": {
    "data": {
      "task": {
        "task_id": "task_201",
        "status": "paused"
      },
      "bubble_message": {
        "bubble_id": "bubble_201",
        "task_id": "task_201",
        "type": "status",
        "text": "任务已暂停"
      }
    },
    "meta": {
      "server_time": "2026-04-07T10:42:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 控制动作必须受当前 `task_status` 约束，不允许非法状态迁移。


### 9.2.4 `agent.task.artifact.list`


#### 作用

返回任务关联产物列表，供任务详情页、成果区、历史翻页和结果区使用。

#### 触发时机

- 前端打开成果区时
- 任务详情页需要分页产物列表时

#### 请求参数

| 字段    | 类型   | 必填 | 说明        |
| ------- | ------ | ---- | ----------- |
| task_id | string | 是   | 目标任务 ID |
| limit   | number | 是   | 每页条数    |
| offset  | number | 是   | 偏移量      |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_artifact_list_001",
  "method": "agent.task.artifact.list",
  "params": {
    "request_meta": {
      "trace_id": "trace_artifact_list_001",
      "client_time": "2026-04-07T10:43:00+08:00"
    },
    "task_id": "task_201",
    "limit": 20,
    "offset": 0
  }
}
```

#### 返回参数

| 字段       | 类型            | 说明     |
| ---------- | --------------- | -------- |
| data.items | array<Artifact> | 产物列表 |
| data.page  | object          | 分页信息 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_artifact_list_001",
  "result": {
    "data": {
      "items": [
        {
          "artifact_id": "art_001",
          "task_id": "task_201",
          "artifact_type": "generated_doc",
          "title": "Q3复盘.md",
          "path": "D:/CialloClawWorkspace/Q3复盘.md",
          "mime_type": "text/markdown"
        }
      ],
      "page": {
        "limit": 20,
        "offset": 0,
        "total": 1,
        "has_more": false
      }
    },
    "meta": {
      "server_time": "2026-04-07T10:43:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口提供稳定分页，不应只依赖 `task.detail.get` 中的内嵌快照。


### 9.2.5 `agent.task.artifact.open`


#### 作用

统一打开指定 artifact，避免前端自行拼路径或推断打开方式。

#### 触发时机

- 用户点击某个具体产物时

#### 请求参数

| 字段        | 类型   | 必填 | 说明    |
| ----------- | ------ | ---- | ------- |
| task_id     | string | 是   | 任务 ID |
| artifact_id | string | 是   | 产物 ID |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_artifact_open_001",
  "method": "agent.task.artifact.open",
  "params": {
    "request_meta": {
      "trace_id": "trace_artifact_open_001",
      "client_time": "2026-04-07T10:44:00+08:00"
    },
    "task_id": "task_201",
    "artifact_id": "art_001"
  }
}
```

#### 返回参数

| 字段                  | 类型           | 说明             |
| --------------------- | -------------- | ---------------- |
| data.artifact         | Artifact       | 目标产物对象     |
| data.delivery_result  | DeliveryResult | 交付结果         |
| data.open_action      | string         | 最终打开动作     |
| data.resolved_payload | object         | 解析后的打开载荷 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_artifact_open_001",
  "result": {
    "data": {
      "artifact": {
        "artifact_id": "art_001",
        "task_id": "task_201",
        "artifact_type": "generated_doc",
        "title": "Q3复盘.md",
        "path": "D:/CialloClawWorkspace/Q3复盘.md",
        "mime_type": "text/markdown"
      },
      "delivery_result": {
        "type": "open_file",
        "title": "打开产物",
        "payload": {
          "path": "D:/CialloClawWorkspace/Q3复盘.md"
        },
        "preview_text": "已打开文件"
      },
      "open_action": "open_file",
      "resolved_payload": {
        "path": "D:/CialloClawWorkspace/Q3复盘.md"
      }
    },
    "meta": {
      "server_time": "2026-04-07T10:44:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 前端必须使用该接口打开 artifact，不应直接信任本地路径。


### 9.2.6 `agent.delivery.open`


#### 作用

统一解析正式交付的最终打开动作。适用于从任务主交付、结果页、任务详情或 artifact 入口打开结果。

#### 触发时机

- 前端点击“查看结果”或“打开交付”时

#### 请求参数

| 字段        | 类型   | 必填 | 说明                       |
| ----------- | ------ | ---- | -------------------------- |
| task_id     | string | 是   | 任务 ID                    |
| artifact_id | string | 否   | 若从具体产物入口打开则可传 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_delivery_open_001",
  "method": "agent.delivery.open",
  "params": {
    "request_meta": {
      "trace_id": "trace_delivery_open_001",
      "client_time": "2026-04-07T10:45:00+08:00"
    },
    "task_id": "task_201"
  }
}
```

#### 返回参数

| 字段                  | 类型           | 说明             |
| --------------------- | -------------- | ---------------- |
| data.delivery_result  | DeliveryResult | 主交付对象       |
| data.open_action      | string         | 最终打开动作     |
| data.resolved_payload | object         | 解析后的打开载荷 |
| data.artifact         | Artifact       | null             |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_delivery_open_001",
  "result": {
    "data": {
      "delivery_result": {
        "type": "workspace_document",
        "title": "处理结果",
        "payload": {
          "path": "D:/CialloClawWorkspace/Q3复盘.md",
          "task_id": "task_201"
        },
        "preview_text": "已为你写入文档并打开"
      },
      "open_action": "open_file",
      "resolved_payload": {
        "path": "D:/CialloClawWorkspace/Q3复盘.md"
      },
      "artifact": null
    },
    "meta": {
      "server_time": "2026-04-07T10:45:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口是统一“打开结果”入口，不要求前端理解每种交付形态的细节。


---

## 9.3 巡检与事项


### 9.3.1 `agent.task_inspector.config.get`


#### 作用

读取巡检配置。

#### 触发时机

- 用户进入巡检配置页时

#### 请求参数

无业务参数，仅需携带 `request_meta`。

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_inspector_config_get_001",
  "method": "agent.task_inspector.config.get",
  "params": {
    "request_meta": {
      "trace_id": "trace_inspector_config_get_001",
      "client_time": "2026-04-07T10:49:00+08:00"
    }
  }
}
```

#### 返回参数

| 字段                        | 类型          | 说明                   |
| --------------------------- | ------------- | ---------------------- |
| data.task_sources           | array<string> | 巡检来源目录           |
| data.inspection_interval    | object        | 巡检频率               |
| data.inspect_on_file_change | boolean       | 文件变化时是否立即巡检 |
| data.inspect_on_startup     | boolean       | 启动时是否巡检         |
| data.remind_before_deadline | boolean       | 截止前提醒             |
| data.remind_when_stale      | boolean       | 长时间未处理提醒       |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_inspector_config_get_001",
  "result": {
    "data": {
      "task_sources": [
        "D:/workspace/todos"
      ],
      "inspection_interval": {
        "unit": "minute",
        "value": 30
      },
      "inspect_on_file_change": true,
      "inspect_on_startup": true,
      "remind_before_deadline": true,
      "remind_when_stale": true
    },
    "meta": {
      "server_time": "2026-04-07T10:49:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口返回配置快照，不触发实际巡检。


### 9.3.2 `agent.task_inspector.config.update`


#### 作用

更新巡检配置。

#### 触发时机

- 用户修改巡检配置并保存时

#### 请求参数

| 字段                   | 类型          | 必填 | 说明               |
| ---------------------- | ------------- | ---- | ------------------ |
| task_sources           | array<string> | 否   | 巡检来源目录列表   |
| inspection_interval    | object        | 否   | 巡检频率           |
| inspect_on_file_change | boolean       | 否   | 文件变化时立即巡检 |
| inspect_on_startup     | boolean       | 否   | 启动时巡检         |
| remind_before_deadline | boolean       | 否   | 截止前提醒         |
| remind_when_stale      | boolean       | 否   | 长时间未处理提醒   |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_inspector_config_update_001",
  "method": "agent.task_inspector.config.update",
  "params": {
    "request_meta": {
      "trace_id": "trace_inspector_config_update_001",
      "client_time": "2026-04-07T10:49:30+08:00"
    },
    "task_sources": [
      "D:/workspace/todos"
    ],
    "inspection_interval": {
      "unit": "minute",
      "value": 15
    },
    "inspect_on_file_change": true,
    "inspect_on_startup": true,
    "remind_before_deadline": true,
    "remind_when_stale": false
  }
}
```

#### 返回参数

| 字段                  | 类型    | 说明             |
| --------------------- | ------- | ---------------- |
| data.updated          | boolean | 是否更新成功     |
| data.effective_config | object  | 生效后的巡检配置 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_inspector_config_update_001",
  "result": {
    "data": {
      "updated": true,
      "effective_config": {
        "task_sources": [
          "D:/workspace/todos"
        ],
        "inspection_interval": {
          "unit": "minute",
          "value": 15
        },
        "inspect_on_file_change": true,
        "inspect_on_startup": true,
        "remind_before_deadline": true,
        "remind_when_stale": false
      }
    },
    "meta": {
      "server_time": "2026-04-07T10:49:31+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 配置写入成功不代表立即执行巡检。


### 9.3.3 `agent.task_inspector.run`


#### 作用

手动触发一次任务巡检。

#### 触发时机

- 用户点击“立即巡检”时

#### 请求参数

| 字段           | 类型          | 必填 | 说明             |
| -------------- | ------------- | ---- | ---------------- |
| reason         | string        | 否   | 触发原因         |
| target_sources | array<string> | 否   | 本次巡检目标目录 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_inspector_run_001",
  "method": "agent.task_inspector.run",
  "params": {
    "request_meta": {
      "trace_id": "trace_inspector_run_001",
      "client_time": "2026-04-07T10:50:00+08:00"
    },
    "reason": "manual",
    "target_sources": [
      "D:/workspace/todos"
    ]
  }
}
```

#### 返回参数

| 字段               | 类型          | 说明         |
| ------------------ | ------------- | ------------ |
| data.inspection_id | string        | 本次巡检 ID  |
| data.summary       | object        | 巡检摘要     |
| data.suggestions   | array<string> | 后续建议列表 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_inspector_run_001",
  "result": {
    "data": {
      "inspection_id": "insp_001",
      "summary": {
        "parsed_files": 3,
        "identified_items": 12,
        "due_today": 2,
        "overdue": 1,
        "stale": 3
      },
      "suggestions": [
        "优先处理今天到期的复盘邮件",
        "下周评审材料建议先生成草稿"
      ]
    },
    "meta": {
      "server_time": "2026-04-07T10:50:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 手动巡检结果只返回摘要，不直接把事项转成任务。


### 9.3.4 `agent.notepad.list`


#### 作用

按桶位列出事项。

#### 触发时机

- 用户查看近期要做、后续安排、重复事项、已结束时

#### 请求参数

| 字段   | 类型        | 必填 | 说明     |
| ------ | ----------- | ---- | -------- |
| group  | todo_bucket | 是   | 事项分组 |
| limit  | number      | 是   | 每页条数 |
| offset | number      | 是   | 偏移量   |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_notepad_list_001",
  "method": "agent.notepad.list",
  "params": {
    "request_meta": {
      "trace_id": "trace_notepad_list_001",
      "client_time": "2026-04-07T10:55:00+08:00"
    },
    "group": "upcoming",
    "limit": 20,
    "offset": 0
  }
}
```

#### 返回参数

| 字段       | 类型          | 说明     |
| ---------- | ------------- | -------- |
| data.items | array<object> | 事项列表 |
| data.page  | object        | 分页信息 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_notepad_list_001",
  "result": {
    "data": {
      "items": [
        {
          "item_id": "todo_001",
          "title": "整理 Q3 复盘要点",
          "bucket": "upcoming",
          "status": "due_today",
          "type": "one_time",
          "due_at": "2026-04-07T18:00:00+08:00",
          "agent_suggestion": "先生成一个 3 点摘要"
        }
      ],
      "page": {
        "limit": 20,
        "offset": 0,
        "total": 1,
        "has_more": false
      }
    },
    "meta": {
      "server_time": "2026-04-07T10:55:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口只负责读取事项列表，不修改事项状态。


### 9.3.5 `agent.notepad.convert_to_task`


#### 作用

把事项转成正式任务。

#### 触发时机

- 用户点击“交给 Agent 处理”时

#### 请求参数

| 字段      | 类型    | 必填 | 说明             |
| --------- | ------- | ---- | ---------------- |
| item_id   | string  | 是   | 事项 ID          |
| confirmed | boolean | 是   | 是否确认转为任务 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_notepad_convert_001",
  "method": "agent.notepad.convert_to_task",
  "params": {
    "request_meta": {
      "trace_id": "trace_notepad_convert_001",
      "client_time": "2026-04-07T10:56:00+08:00"
    },
    "item_id": "todo_001",
    "confirmed": true
  }
}
```

#### 返回参数

| 字段      | 类型 | 说明         |
| --------- | ---- | ------------ |
| data.task | Task | 新建任务对象 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_notepad_convert_001",
  "result": {
    "data": {
      "task": {
        "task_id": "task_401",
        "title": "整理 Q3 复盘要点",
        "source_type": "todo",
        "status": "confirming_intent"
      }
    },
    "meta": {
      "server_time": "2026-04-07T10:56:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口必须保留事项到任务的来源关系。


---

## 9.4 仪表盘与镜子


### 9.4.1 `agent.dashboard.overview.get`


#### 作用

获取仪表盘首页总览。

#### 触发时机

- 用户双击打开仪表盘首页时

#### 请求参数

| 字段       | 类型          | 必填 | 说明               |
| ---------- | ------------- | ---- | ------------------ |
| focus_mode | boolean       | 否   | 是否以专注模式取数 |
| include    | array<string> | 否   | 需要返回的首页区块 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_dashboard_overview_001",
  "method": "agent.dashboard.overview.get",
  "params": {
    "request_meta": {
      "trace_id": "trace_dashboard_overview_001",
      "client_time": "2026-04-07T11:00:00+08:00"
    },
    "focus_mode": false,
    "include": [
      "focus_summary",
      "trust_summary",
      "quick_actions",
      "global_state",
      "high_value_signal"
    ]
  }
}
```

#### 返回参数

| 字段                            | 类型          | 说明         |
| ------------------------------- | ------------- | ------------ |
| data.overview.focus_summary     | object        | 当前焦点摘要 |
| data.overview.trust_summary     | object        | 信任摘要     |
| data.overview.quick_actions     | array<object> | 快速操作     |
| data.overview.global_state      | object        | 全局状态     |
| data.overview.high_value_signal | array<object> | 高价值提醒   |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_dashboard_overview_001",
  "result": {
    "data": {
      "overview": {
        "focus_summary": {
          "task_id": "task_201",
          "title": "整理 Q3 复盘要点",
          "status": "processing",
          "current_step": "正在生成摘要",
          "next_action": "等待用户查看结果",
          "updated_at": "2026-04-07T10:40:00+08:00"
        },
        "trust_summary": {
          "risk_level": "yellow",
          "pending_authorizations": 1,
          "has_restore_point": true,
          "workspace_path": "D:/CialloClawWorkspace"
        },
        "quick_actions": [
          {
            "action": "open-current-task",
            "label": "打开当前任务"
          }
        ],
        "global_state": {
          "agent_paused": false,
          "proactive_suggestion_enabled": true
        },
        "high_value_signal": [
          {
            "kind": "warning",
            "text": "有 1 个待确认操作"
          }
        ]
      }
    },
    "meta": {
      "server_time": "2026-04-07T11:00:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 首页总览应优先回答：现在最值得关注的是什么。

### 9.4.2 `agent.dashboard.input.start`

#### 作用

**接收用户语音（转文本）或手动文本输入 → 识别跳转意图 → 跳转到对应页面。**

#### 触发时机

- 输入来源：
  - 长按中心球语音输入
  - 中心球轻量文本输入框
- 输出结果：
  - 成功跳转到目标页面
  - 无法识别时无作为

#### 请求参数

| 字段         | 类型   | 必填 | 说明                         |
| ------------ | ------ | ---- | ---------------------------- |
| `session_id` | string | 是   | 当前会话标识                 |
| `input_mode` | string | 是   | `voice` / `text`             |
| `input_text` | string | 是   | 用户最终文本（语音需先转写） |

#### 请求示例

```
{
  "jsonrpc": "2.0",
  "id": "req_dashboard_module_001",
  "input_mode": "voice",
  "input_text": "打开安全卫士页面"
}
```

#### 返回参数

| 字段          | 类型    | 说明                 |
| ------------- | ------- | -------------------- |
| `matched`     | boolean | 是否成功匹配目标页面 |
| `target_page` | string  | 目标页面编码         |
| `target_url`  | string  | 目标路由             |
| `confidence`  | number  | 识别置信度（0-1）    |

#### 返回示例

```
{
  "jsonrpc": "2.0",
  "id": "req_dashboard_module_001",
  "matched": true,
  "target_page": "security_guard",
  "target_url": "app://dashboard/security"
}
```

#### 关键约束

- 该接口只负责用户输入语句后跳转到对应页面

### 9.4.3 `agent.dashboard.module.get`


#### 作用

按模块 + tab 获取模块数据。

#### 触发时机

- 用户切换仪表盘一级模块时

#### 请求参数

| 字段   | 类型   | 必填 | 说明     |
| ------ | ------ | ---- | -------- |
| module | string | 是   | 模块名称 |
| tab    | string | 否   | 子标签页 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_dashboard_module_001",
  "method": "agent.dashboard.module.get",
  "params": {
    "request_meta": {
      "trace_id": "trace_dashboard_module_001",
      "client_time": "2026-04-07T11:01:00+08:00"
    },
    "module": "mirror",
    "tab": "daily_summary"
  }
}
```

#### 返回参数

| 字段            | 类型          | 说明         |
| --------------- | ------------- | ------------ |
| data.module     | string        | 当前模块     |
| data.tab        | string        | 当前标签页   |
| data.summary    | object        | 统计摘要     |
| data.highlights | array<string> | 亮点信息列表 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_dashboard_module_001",
  "result": {
    "data": {
      "module": "mirror",
      "tab": "daily_summary",
      "summary": {
        "completed_tasks": 3,
        "generated_outputs": 5,
        "authorizations_used": 1,
        "exceptions": 0
      },
      "highlights": [
        "完成了 3 项内容整理任务",
        "生成了 1 份方案稿和 2 份摘要",
        "命中 2 条历史偏好记忆"
      ]
    },
    "meta": {
      "server_time": "2026-04-07T11:01:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口是模块取数接口，不替代模块内部的正式对象查询接口。


### 9.4.4 `agent.mirror.overview.get`


#### 作用

获取镜子概览。

#### 触发时机

- 用户进入镜子页时

#### 请求参数

| 字段    | 类型          | 必填 | 说明               |
| ------- | ------------- | ---- | ------------------ |
| include | array<string> | 否   | 需要包含的镜子区块 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_mirror_overview_001",
  "method": "agent.mirror.overview.get",
  "params": {
    "request_meta": {
      "trace_id": "trace_mirror_overview_001",
      "client_time": "2026-04-07T11:01:30+08:00"
    },
    "include": [
      "history_summary",
      "daily_summary",
      "profile",
      "memory_references"
    ]
  }
}
```

#### 返回参数

| 字段                   | 类型          | 说明               |
| ---------------------- | ------------- | ------------------ |
| data.history_summary   | array<string> | 历史概要           |
| data.daily_summary     | object        | 日报摘要           |
| data.profile           | object        | 用户画像           |
| data.memory_references | array<object> | 本次命中的记忆引用 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_mirror_overview_001",
  "result": {
    "data": {
      "history_summary": [
        "最近两周反复处理周报与复盘类任务",
        "更偏好简洁、可复用的输出格式"
      ],
      "daily_summary": {
        "date": "2026-04-07",
        "completed_tasks": 3,
        "generated_outputs": 5
      },
      "profile": {
        "work_style": "偏好结构化输出",
        "preferred_output": "3点摘要",
        "active_hours": "10-12h"
      },
      "memory_references": [
        {
          "memory_id": "pref_001",
          "reason": "当前任务命中了用户的输出偏好"
        }
      ]
    },
    "meta": {
      "server_time": "2026-04-07T11:01:31+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 当前协议只开放概览接口，不开放单条记忆管理接口。


---

## 9.5 安全与恢复


### 9.5.1 `agent.security.summary.get`


#### 作用

获取安全总览。

#### 触发时机

- 用户进入安全卫士总览页时

#### 请求参数

无业务参数，仅需携带 `request_meta`。

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_security_summary_001",
  "method": "agent.security.summary.get",
  "params": {
    "request_meta": {
      "trace_id": "trace_security_summary_001",
      "client_time": "2026-04-07T11:02:00+08:00"
    }
  }
}
```

#### 返回参数

| 字段                                | 类型            | 说明             |
| ----------------------------------- | --------------- | ---------------- |
| data.summary.security_status        | security_status | 安全状态         |
| data.summary.pending_authorizations | number          | 待确认数量       |
| data.summary.latest_restore_point   | RecoveryPoint   | null             |
| data.summary.token_cost_summary     | object          | Token 与费用摘要 |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_security_summary_001",
  "result": {
    "data": {
      "summary": {
        "security_status": "pending_confirmation",
        "pending_authorizations": 1,
        "latest_restore_point": {
          "recovery_point_id": "rp_001",
          "created_at": "2026-04-07T10:15:00+08:00"
        },
        "token_cost_summary": {
          "current_task_tokens": 2847,
          "current_task_cost": 0.12,
          "today_tokens": 9321,
          "today_cost": 0.46,
          "single_task_limit": 10.0,
          "daily_limit": 50.0,
          "budget_auto_downgrade": true
        }
      }
    },
    "meta": {
      "server_time": "2026-04-07T11:02:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- `latest_restore_point` 应返回完整对象或 `null`，不建议只返回裸字符串 ID。


### 9.5.2 `agent.security.pending.list`


#### 作用

获取全局待授权列表。

#### 触发时机

- 用户查看待确认操作列表时

#### 请求参数

| 字段   | 类型   | 必填 | 说明     |
| ------ | ------ | ---- | -------- |
| limit  | number | 是   | 每页条数 |
| offset | number | 是   | 偏移量   |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_security_pending_001",
  "method": "agent.security.pending.list",
  "params": {
    "request_meta": {
      "trace_id": "trace_security_pending_001",
      "client_time": "2026-04-07T11:03:00+08:00"
    },
    "limit": 20,
    "offset": 0
  }
}
```

#### 返回参数

| 字段       | 类型                   | 说明           |
| ---------- | ---------------------- | -------------- |
| data.items | array<ApprovalRequest> | 待确认事件列表 |
| data.page  | object                 | 分页信息       |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_security_pending_001",
  "result": {
    "data": {
      "items": [
        {
          "approval_id": "appr_001",
          "task_id": "task_301",
          "operation_name": "write_file",
          "risk_level": "red",
          "target_object": "C:/Users/demo/Desktop/report.docx",
          "reason": "out_of_workspace",
          "status": "pending"
        }
      ],
      "page": {
        "limit": 20,
        "offset": 0,
        "total": 1,
        "has_more": false
      }
    },
    "meta": {
      "server_time": "2026-04-07T11:03:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口是全局待授权视图，不替代 `task.detail.get` 中的单任务安全锚点。


### 9.5.3 `agent.security.respond`


#### 作用

处理授权决策。

#### 触发时机

- 用户点击允许本次或拒绝本次时

#### 请求参数

| 字段          | 类型              | 必填 | 说明         |
| ------------- | ----------------- | ---- | ------------ |
| task_id       | string            | 是   | 目标任务 ID  |
| approval_id   | string            | 是   | 审批请求 ID  |
| decision      | approval_decision | 是   | 决策结果     |
| remember_rule | boolean           | 否   | 是否记住规则 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_security_respond_001",
  "method": "agent.security.respond",
  "params": {
    "request_meta": {
      "trace_id": "trace_security_respond_001",
      "client_time": "2026-04-07T11:04:00+08:00"
    },
    "task_id": "task_301",
    "approval_id": "appr_001",
    "decision": "allow_once",
    "remember_rule": false
  }
}
```

#### 返回参数

| 字段                      | 类型                | 说明         |
| ------------------------- | ------------------- | ------------ |
| data.authorization_record | AuthorizationRecord | 授权记录     |
| data.task                 | Task                | 更新后的任务 |
| data.bubble_message       | BubbleMessage       | 状态提示气泡 |
| data.impact_scope         | ImpactScope         | null         |
| data.delivery_result      | DeliveryResult      | null         |
| data.recovery_point       | RecoveryPoint       | null         |
| data.audit_record         | AuditRecord         | null         |
| data.applied              | boolean             | null         |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_security_respond_001",
  "result": {
    "data": {
      "authorization_record": {
        "authorization_record_id": "auth_001",
        "task_id": "task_301",
        "approval_id": "appr_001",
        "decision": "allow_once",
        "remember_rule": false,
        "operator": "user",
        "created_at": "2026-04-07T11:04:01+08:00"
      },
      "task": {
        "task_id": "task_301",
        "status": "processing"
      },
      "bubble_message": {
        "bubble_id": "bubble_301",
        "task_id": "task_301",
        "type": "status",
        "text": "已允许本次操作，任务继续执行"
      },
      "impact_scope": null,
      "delivery_result": null,
      "recovery_point": null,
      "audit_record": null,
      "applied": null
    },
    "meta": {
      "server_time": "2026-04-07T11:04:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 普通授权和恢复确认都复用这个接口。
- 恢复链路中，首次是 `restore.apply`，最终确认是 `security.respond`。


### 9.5.4 `agent.security.restore_points.list`


#### 作用

列出恢复点列表。

#### 触发时机

- 安全页或任务详情需要查看恢复点时

#### 请求参数

| 字段    | 类型   | 必填 | 说明                         |
| ------- | ------ | ---- | ---------------------------- |
| task_id | string | 否   | 仅查看某个任务的恢复点时传入 |
| limit   | number | 是   | 每页条数                     |
| offset  | number | 是   | 偏移量                       |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_restore_points_001",
  "method": "agent.security.restore_points.list",
  "params": {
    "request_meta": {
      "trace_id": "trace_restore_points_001",
      "client_time": "2026-04-07T11:05:00+08:00"
    },
    "task_id": "task_301",
    "limit": 20,
    "offset": 0
  }
}
```

#### 返回参数

| 字段       | 类型                 | 说明       |
| ---------- | -------------------- | ---------- |
| data.items | array<RecoveryPoint> | 恢复点列表 |
| data.page  | object               | 分页信息   |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_restore_points_001",
  "result": {
    "data": {
      "items": [
        {
          "recovery_point_id": "rp_001",
          "task_id": "task_301",
          "summary": "write_file_before_change",
          "created_at": "2026-04-07T11:04:30+08:00",
          "objects": [
            "workspace/notes/output.md"
          ]
        }
      ],
      "page": {
        "limit": 20,
        "offset": 0,
        "total": 1,
        "has_more": false
      }
    },
    "meta": {
      "server_time": "2026-04-07T11:05:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 既然恢复点是正式治理对象，就必须提供列表接口，不能只在摘要里给“最近一个”。


### 9.5.5 `agent.security.restore.apply`


#### 作用

申请根据某个恢复点执行恢复。

#### 触发时机

- 用户点击“恢复到该节点”时

#### 请求参数

| 字段              | 类型   | 必填 | 说明        |
| ----------------- | ------ | ---- | ----------- |
| task_id           | string | 否   | 目标任务 ID |
| recovery_point_id | string | 是   | 恢复点 ID   |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_restore_apply_001",
  "method": "agent.security.restore.apply",
  "params": {
    "request_meta": {
      "trace_id": "trace_restore_apply_001",
      "client_time": "2026-04-07T11:06:00+08:00"
    },
    "task_id": "task_301",
    "recovery_point_id": "rp_001"
  }
}
```

#### 返回参数

| 字段                | 类型          | 说明                   |
| ------------------- | ------------- | ---------------------- |
| data.applied        | boolean       | 首次调用通常为 `false` |
| data.task           | Task          | 任务状态会进入等待授权 |
| data.recovery_point | RecoveryPoint | 目标恢复点             |
| data.audit_record   | AuditRecord   | null                   |
| data.bubble_message | BubbleMessage | 状态提示               |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_restore_apply_001",
  "result": {
    "data": {
      "applied": false,
      "task": {
        "task_id": "task_301",
        "status": "waiting_auth"
      },
      "recovery_point": {
        "recovery_point_id": "rp_001",
        "task_id": "task_301",
        "summary": "write_file_before_change",
        "created_at": "2026-04-07T11:04:30+08:00",
        "objects": [
          "workspace/notes/output.md"
        ]
      },
      "audit_record": null,
      "bubble_message": {
        "bubble_id": "bubble_restore_001",
        "task_id": "task_301",
        "type": "status",
        "text": "恢复操作需要你的确认"
      }
    },
    "meta": {
      "server_time": "2026-04-07T11:06:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 该接口不直接完成恢复；它负责把恢复动作放入正式授权链路。


### 9.5.6 `agent.security.audit.list`


#### 作用

列出安全审计记录。

#### 触发时机

- 安全卫士需要查看审计明细时
- 任务详情需要展示审计区时

#### 请求参数

| 字段    | 类型   | 必填 | 说明                     |
| ------- | ------ | ---- | ------------------------ |
| task_id | string | 否   | 若仅查看某任务的审计记录 |
| limit   | number | 是   | 每页条数                 |
| offset  | number | 是   | 偏移量                   |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_audit_list_001",
  "method": "agent.security.audit.list",
  "params": {
    "request_meta": {
      "trace_id": "trace_audit_list_001",
      "client_time": "2026-04-07T11:07:00+08:00"
    },
    "task_id": "task_301",
    "limit": 20,
    "offset": 0
  }
}
```

#### 返回参数

| 字段       | 类型               | 说明         |
| ---------- | ------------------ | ------------ |
| data.items | array<AuditRecord> | 审计记录列表 |
| data.page  | object             | 分页信息     |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_audit_list_001",
  "result": {
    "data": {
      "items": [
        {
          "audit_id": "audit_001",
          "task_id": "task_301",
          "type": "recovery",
          "action": "restore_apply",
          "summary": "已根据恢复点 rp_001 恢复 1 个对象。",
          "target": "workspace/notes/output.md",
          "result": "success",
          "created_at": "2026-04-07T11:06:01+08:00"
        }
      ],
      "page": {
        "limit": 20,
        "offset": 0,
        "total": 1,
        "has_more": false
      }
    },
    "meta": {
      "server_time": "2026-04-07T11:07:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 本次最终协议将该接口视为 stable，不再保留为 planned。


---

## 9.6 设置中心


### 9.6.1 `agent.settings.get`


#### 作用

读取设置快照。

#### 触发时机

- 用户打开设置面板时

#### 请求参数

| 字段  | 类型           | 必填 | 说明                       |
| ----- | -------------- | ---- | -------------------------- |
| scope | settings_scope | 否   | 获取范围，如全部或单个分组 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_settings_get_001",
  "method": "agent.settings.get",
  "params": {
    "request_meta": {
      "trace_id": "trace_settings_get_001",
      "client_time": "2026-04-07T11:05:00+08:00"
    },
    "scope": "all"
  }
}
```

#### 返回参数

| 字段                          | 类型   | 说明             |
| ----------------------------- | ------ | ---------------- |
| data.settings.general         | object | 通用设置         |
| data.settings.floating_ball   | object | 悬浮球设置       |
| data.settings.memory          | object | 记忆设置         |
| data.settings.task_automation | object | 任务与自动化设置 |
| data.settings.data_log        | object | 数据与日志设置   |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_settings_get_001",
  "result": {
    "data": {
      "settings": {
        "general": {
          "language": "zh-CN",
          "auto_launch": true,
          "theme_mode": "follow_system",
          "voice_notification_enabled": true,
          "voice_type": "default_female",
          "download": {
            "workspace_path": "D:/CialloClawWorkspace",
            "ask_before_save_each_file": true
          }
        },
        "floating_ball": {
          "auto_snap": true,
          "idle_translucent": true,
          "position_mode": "draggable",
          "size": "medium"
        },
        "memory": {
          "enabled": true,
          "lifecycle": "30d",
          "work_summary_interval": {
            "unit": "day",
            "value": 7
          },
          "profile_refresh_interval": {
            "unit": "week",
            "value": 2
          }
        },
        "task_automation": {
          "inspect_on_startup": true,
          "inspect_on_file_change": true,
          "inspection_interval": {
            "unit": "minute",
            "value": 15
          },
          "task_sources": [
            "D:/workspace/todos"
          ],
          "remind_before_deadline": true,
          "remind_when_stale": false
        },
        "data_log": {
          "provider": "openai",
          "budget_auto_downgrade": true,
          "provider_api_key_configured": true
        }
      }
    },
    "meta": {
      "server_time": "2026-04-07T11:05:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- 敏感信息只能返回脱敏状态，不能回传真实 secret。


### 9.6.2 `agent.settings.update`


#### 作用

更新设置并返回生效结果。

#### 触发时机

- 用户修改设置并点击保存时

#### 请求参数

| 字段            | 类型   | 必填 | 说明               |
| --------------- | ------ | ---- | ------------------ |
| general         | object | 否   | 通用设置变更       |
| floating_ball   | object | 否   | 悬浮球设置变更     |
| memory          | object | 否   | 记忆设置变更       |
| task_automation | object | 否   | 任务自动化设置变更 |
| data_log        | object | 否   | 数据与日志设置变更 |

#### 请求示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_settings_update_001",
  "method": "agent.settings.update",
  "params": {
    "request_meta": {
      "trace_id": "trace_settings_update_001",
      "client_time": "2026-04-07T11:06:00+08:00"
    },
    "memory": {
      "enabled": true,
      "lifecycle": "30d"
    },
    "task_automation": {
      "inspection_interval": {
        "unit": "minute",
        "value": 15
      },
      "inspect_on_file_change": true
    }
  }
}
```

#### 返回参数

| 字段                    | 类型          | 说明           |
| ----------------------- | ------------- | -------------- |
| data.updated_keys       | array<string> | 已更新字段列表 |
| data.effective_settings | object        | 生效后的设置   |
| data.apply_mode         | apply_mode    | 生效方式       |
| data.need_restart       | boolean       | 是否需要重启   |

#### 返回示例

```json
{
  "jsonrpc": "2.0",
  "id": "req_settings_update_001",
  "result": {
    "data": {
      "updated_keys": [
        "memory.enabled",
        "memory.lifecycle",
        "task_automation.inspection_interval",
        "task_automation.inspect_on_file_change"
      ],
      "effective_settings": {
        "memory": {
          "enabled": true,
          "lifecycle": "30d"
        },
        "task_automation": {
          "inspection_interval": {
            "unit": "minute",
            "value": 15
          },
          "inspect_on_file_change": true
        }
      },
      "apply_mode": "immediate",
      "need_restart": false
    },
    "meta": {
      "server_time": "2026-04-07T11:06:01+08:00"
    },
    "warnings": []
  }
}
```

#### 关键约束

- `data_log.api_key` 只允许当前请求写入安全存储，不应回写到正式设置快照中。


---

## 10. Notification / Subscription 说明

### 10.1 最终保留的推送事件

- `task.updated`
- `delivery.ready`
- `approval.pending`
- `mirror.overview.updated`
- `plugin.updated`
- `plugin.metric.updated`
- `plugin.task.updated`

### 10.2 使用约束

- 这些是**状态同步事件**，不是业务命令。
- 前端收到后要以 `task_id` 等主键刷新，而不是自行拼对象。
- 当前仓库没有正式对外的 `subscribe` 业务 RPC；推送机制属于传输层 / 运行层职责。

---

## 11. 协议演进规则

1. 新增方法前先判断是否可复用现有方法族。  
2. 前端局部动作不得直接升级为正式方法。  
3. 新增字段必须同时更新：schema、types、示例、数据设计、模块设计。  
4. 若方法仅用于 planned，不得先在前端硬编码调用。  
5. 协议说明和示例必须随着字段变化一起更新，不能只改字段清单。

---

## 12. 协议禁止事项

- 不允许扩 REST 作为主协议
- 不允许前端直接消费临时 JSON
- 不允许用字符串猜业务成功失败
- 不允许未登记方法直接进入实现
- 不允许原子功能直接生成临时私有接口