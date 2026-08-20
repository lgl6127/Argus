# `/api/assistant/chat/stream` 流式聊天接口逻辑梳理

## 一、接口概览

| 属性 | 值 |
|---|---|
| 路径 | `POST /api/assistant/chat/stream` |
| Content-Type | `text/event-stream`（SSE） |
| 请求体 | `AssistantChatRequest`（sessionId, message, toolMode, groupId） |
| 返回类型 | `SseEmitter`（Spring SSE 发射器） |
| 注解 | `@OperationLog`（操作日志） |

### 请求体字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| sessionId | Long | 是 | 会话ID，必须为正整数 |
| message | String | 是 | 用户消息，最大4000字符 |
| toolMode | AssistantToolMode | 是 | 工具模式：CHAT（纯对话）/ KB_SEARCH（知识库检索） |
| groupId | Long | 条件必填 | 知识库组ID，KB_SEARCH 模式必填，CHAT 模式不允许传 |

### SSE 事件类型

| 事件名 | 触发时机 | 携带数据 |
|---|---|---|
| `start` | 流式回答开始 | sessionId, toolMode, groupId |
| `delta` | 模型每生成一段文本增量 | sessionId, toolMode, groupId, delta（增量文本） |
| `done` | 流式回答完成 | sessionId, toolMode, groupId, messageId, reply, citations |
| `error` | 发生异常 | sessionId, toolMode, groupId, error（错误信息） |

---

## 二、流程图

```mermaid
flowchart TD
    A["客户端 POST /api/assistant/chat/stream"] --> B["Controller.streamChat()"]

    B --> C["从 UserContext 抓取 AuthenticatedUser<br/>（请求线程的 ThreadLocal）"]
    C --> D["创建 SseEmitter（timeout=0）"]
    D --> E["创建 AtomicBoolean closed = false"]
    E --> F["注册 emitter 回调<br/>onCompletion / onTimeout / onError → closed=true"]
    F --> G["提交任务到 sseExecutor 线程池"]
    G --> H["立即返回 SseEmitter 给客户端"]

    subgraph SSE工作线程
        G --> I["恢复 UserContext（工作线程重建 ThreadLocal）"]
        I --> J["调用 AssistantService.streamChat()"]
        J --> K{执行成功？}
        K -->|是| L["completeEmitter() → SseEmitter.complete()"]
        K -->|否| M["发送 error 事件"]
        M --> N["completeEmitter()"]
        L --> O["UserContext.clear()"]
        N --> O
    end

    subgraph AssistantService.streamChat
        J --> P["currentUserService.requireBusinessUser()<br/>获取当前业务用户"]
        P --> Q["requireChatRequest() 参数校验"]
        Q --> R{toolMode？}
        R -->|CHAT + groupId≠null| S["抛出 BusinessException"]
        R -->|KB_SEARCH + groupId=null| T["抛出 BusinessException"]
        R -->|校验通过| U["saveUserMessage() 保存用户消息"]
        U --> V["emit start 事件"]
        V --> W["executeAssistantStreaming()"]
        W --> X{toolMode == KB_SEARCH？}
        X -->|是| Y["groupMembershipService.requireGroupReadable()<br/>校验知识库可读权限"]
        X -->|否| Z["直接执行 streamExecutor"]
        Y --> Z
        Z --> AA["streamExecutor.execute(deltaConsumer)<br/>即 AssistantAgentFacade.streamChat()"]
        AA --> AB["saveAssistantMessage() 保存助手回复"]
        AB --> AC["emit done 事件（messageId, reply, citations）"]
    end

    subgraph AssistantAgentFacade.streamChat
        AA --> AD["buildChatInstruction() 构建系统提示词"]
        AD --> AE["createRunnableConfig() 创建运行配置"]
        AE --> AF["createAgent() 创建 ReactAgent"]
        AF --> AG["agent.stream() 获取 Flux＜NodeOutput＞"]
        AG --> AH["遍历 NodeOutput"]
        AH --> AI{输出类型？}
        AI -->|AGENT_MODEL_STREAMING| AJ["normalizeStreamingDelta()<br/>计算真正的增量 delta"]
        AJ --> AK["finalReply.append(delta)"]
        AK --> AL["deltaConsumer.accept(delta)<br/>→ emit delta 事件"]
        AI -->|AGENT_MODEL_FINISHED<br/>且 finalReply 为空| AM["兜底：将全文作为 delta 发送"]
        AM --> AN["finalReply.append(fullText)"]
        AN --> AO["deltaConsumer.accept(fullText)"]
        AI -->|其他| AP["忽略"]
        AL --> AH
        AO --> AH
        AP --> AH
    end
```

---

## 三、时序图

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Controller as AssistantChatController
    participant ThreadPool as SSE线程池
    participant Service as AssistantService
    participant UserSvc as CurrentUserService
    participant ConvSvc as AssistantConversationService
    participant AgentFacade as AssistantAgentFacade
    participant ReactAgent as ReactAgent
    participant Emitter as SseEmitter

    Client->>Controller: POST /chat/stream (AssistantChatRequest)
    Controller->>Controller: UserContext.get() → AuthenticatedUser
    Controller->>Emitter: new SseEmitter(0)
    Controller->>Controller: 注册 onCompletion/onTimeout/onError
    Controller->>ThreadPool: sseExecutor.execute(task)
    Controller-->>Client: 返回 SseEmitter（SSE连接建立）

    activate ThreadPool
    ThreadPool->>ThreadPool: UserContext.set(authenticatedUser)

    ThreadPool->>Service: streamChat(request, chatRequest, eventEmitter)
    activate Service
    Service->>UserSvc: requireBusinessUser()
    UserSvc-->>Service: CurrentUser

    Service->>Service: requireChatRequest() 校验参数

    Service->>ConvSvc: saveUserMessage(userId, dto)
    ConvSvc-->>Service: AssistantMessageVO

    Service->>Emitter: emit(start事件)

    alt toolMode == KB_SEARCH
        Service->>Service: requireGroupReadable(groupId)
    end

    Service->>AgentFacade: streamChat(userId, sessionId, toolMode, groupId, message, deltaConsumer)
    activate AgentFacade
    AgentFacade->>AgentFacade: buildChatInstruction()
    AgentFacade->>AgentFacade: createRunnableConfig()
    AgentFacade->>ReactAgent: createAgent(instruction, toolMode, groupId)
    AgentFacade->>ReactAgent: stream(userMessage, runnableConfig)
    activate ReactAgent

    loop 流式输出
        ReactAgent-->>AgentFacade: NodeOutput (AGENT_MODEL_STREAMING)
        AgentFacade->>AgentFacade: normalizeStreamingDelta()
        AgentFacade->>Service: deltaConsumer.accept(delta)
        Service->>Emitter: emit(delta事件)
        Emitter-->>Client: SSE event: delta
    end

    ReactAgent-->>AgentFacade: 流结束
    deactivate ReactAgent
    AgentFacade-->>Service: AssistantAgentResult(reply, citations)
    deactivate AgentFacade

    Service->>ConvSvc: saveAssistantMessage(userId, dto)
    ConvSvc-->>Service: AssistantMessageVO

    Service->>Emitter: emit(done事件: messageId, reply, citations)
    Emitter-->>Client: SSE event: done

    Service->>Service: recordUsage() 记录LLM用量
    Service-->>ThreadPool: 返回
    deactivate Service

    ThreadPool->>Emitter: complete()
    Emitter-->>Client: SSE连接关闭
    ThreadPool->>ThreadPool: UserContext.clear()
    deactivate ThreadPool

    Note over Client,Emitter: 异常路径
    alt 发生异常
        Service-->>ThreadPool: 抛出异常
        ThreadPool->>Emitter: emit(error事件)
        Emitter-->>Client: SSE event: error
        ThreadPool->>Emitter: completeWithError()
    end
```

---

## 四、文字描述

### 4.1 入口层：AssistantChatController.streamChat()

1. **ThreadLocal 用户上下文捕获**：在请求线程中，从 `UserContext`（ThreadLocal）获取已认证用户 `AuthenticatedUser`。因为 SSE 工作线程与请求线程不同，ThreadLocal 不会自动传递，必须在请求线程先抓取。

2. **创建 SseEmitter**：使用 `timeout=0`（永不超时）创建 SSE 发射器，并注册 `onCompletion`、`onTimeout`、`onError` 三个回调，统一将 `AtomicBoolean closed` 标记为 `true`，用于后续判断客户端是否已断开。

3. **提交异步任务**：将核心逻辑提交到 `sseExecutor`（CachedThreadPool）执行，**立即返回 SseEmitter**，客户端开始接收 SSE 事件。

4. **工作线程执行**：
   - 恢复 `UserContext`（将请求线程抓取的用户设置到工作线程的 ThreadLocal）
   - 调用 `AssistantService.streamChat()`
   - 成功：调用 `completeEmitter()` 正常关闭 SSE 连接
   - 异常：发送 `error` 事件后关闭连接
   - finally：清理 `UserContext`，防止线程复用时泄漏

### 4.2 服务层：AssistantService.streamChat()

1. **用户身份校验**：通过 `currentUserService.requireBusinessUser()` 获取当前业务用户，确保是合法的业务用户而非系统用户。

2. **请求参数校验**（`requireChatRequest`）：
   - CHAT 模式不允许传 `groupId`
   - KB_SEARCH 模式必须传 `groupId`

3. **保存用户消息**：将用户输入的消息持久化为 `USER` 角色的消息记录（先落库再调模型，确保后续 hook 可基于最新会话状态重建上下文）。

4. **发送 start 事件**：通知前端流式回答开始。

5. **执行流式 Agent 调用**（`executeAssistantStreaming`）：
   - 若 toolMode 为 KB_SEARCH，先校验知识库可读权限
   - 调用 `ChatStreamExecutor`（即 `AssistantAgentFacade.streamChat`）
   - 模型每生成一段文本增量 delta，包装为 `delta` 事件通过 `eventEmitter.emit()` 推送给前端

6. **保存助手回复**：将 Agent 生成的完整回复持久化为 `ASSISTANT` 角色的消息记录。

7. **发送 done 事件**：携带 `messageId`、完整 `reply` 和 `citations`（引用来源列表），通知前端流式回答结束。

8. **记录 LLM 用量**（finally 块）：估算 prompt/completion token 数、计算费用、记录延迟和成功状态，异常不影响主流程。

### 4.3 Agent 层：AssistantAgentFacade.streamChat()

1. **构建运行时上下文**：
   - `buildChatInstruction()`：根据 userId、sessionId、toolMode、groupId 构建系统提示词
   - `createRunnableConfig()`：创建运行配置，包含 session/user/toolMode 等 metadata
   - `createAgent()`：创建 ReactAgent 实例，绑定知识库工具结果持有器

2. **执行流式调用**：调用 `agent.stream(userMessage, runnableConfig)` 获取 `Flux<NodeOutput>`，阻塞等待流结束。

3. **处理流式输出**（`handleStreamingOutput`）：
   - **AGENT_MODEL_STREAMING**（正常路径）：模型边生成边推送文本增量。调用 `normalizeStreamingDelta()` 计算真正的增量（因为某些模型会反复返回"截至当前的全文"，需要裁掉累计前缀转为真正的 delta），然后追加到 `finalReply` 并通过 `deltaConsumer` 推送给前端。
   - **AGENT_MODEL_FINISHED**（兜底路径）：当模型不走 streaming delta 而是一次性返回完整文本时，将全文作为 delta 发送。

4. **返回结果**：将 `finalReply` 的完整文本和知识库引用列表封装为 `AssistantAgentResult` 返回。

### 4.4 SSE 事件发送机制

- **sendEvent**：先检查 `closed` 标志，若客户端已断开则跳过发送，避免二次 SSE 错误。否则通过 `SseEmitter.event().name(event.event()).data(event)` 发送。
- **completeEmitter**：使用 `compareAndSet(false, true)` 确保只完成一次，避免重复调用 `emitter.complete()`。
- **completeEmitterWithError**：同理，确保只调用一次 `emitter.completeWithError()`。

### 4.5 异常处理

| 层级 | 异常处理方式 |
|---|---|
| Controller 工作线程 | 捕获所有异常，发送 `error` 事件后关闭 SSE 连接 |
| Service 层 | 参数校验失败抛 `BusinessException`；LLM 用量记录失败仅 warn 不影响主流程 |
| AgentFacade 层 | `GraphRunnerException` 转为 `BusinessException`；返回内容为空抛 `BusinessException` |
| SSE 发送 | `IOException` 时抛 `IllegalStateException`，由 Controller 捕获后 `completeWithError` |

### 4.6 资源管理

- **线程池**：`sseExecutor = Executors.newCachedThreadPool()`，在 `@PreDestroy` 时调用 `shutdown()` 关闭。
- **SseEmitter**：timeout 设为 0（永不超时），依赖客户端主动断开或服务端 complete/completeWithError 关闭。
- **UserContext**：工作线程 finally 块中调用 `UserContext.clear()` 防止 ThreadLocal 泄漏。