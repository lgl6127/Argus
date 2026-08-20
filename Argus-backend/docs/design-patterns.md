# Argus-Backend 设计模式分析

> 本文档梳理了 Argus-Backend 项目中使用到的设计模式，包含具体的使用方式和代码位置。

---

## 1. 工厂模式（Factory Pattern）

### 1.1 DocumentParserFactory — 文档解析器工厂

**位置**: `com.argus.rag.ingestion.service.pipeline.parser.DocumentParserFactory`

**使用方式**: 维护 `extension -> DocumentParser` 的映射表，根据文件扩展名返回对应的解析器实例。构造时注册所有解析器，通过 `getParser(extension)` 方法按扩展名获取解析器。

```java
// 构造时注册解析器
public DocumentParserFactory() {
    this(List.of(
        new TxtDocumentParser(),
        new MdDocumentParser(),
        new PdfDocumentParser(),
        new DocxDocumentParser()
    ));
}

// 根据扩展名获取解析器
public DocumentParser getParser(String extension) {
    String normalizedExtension = normalizeExtension(extension);
    DocumentParser parser = parserByExtension.get(normalizedExtension);
    if (parser == null) {
        throw new BusinessException("不支持的文档类型: " + normalizedExtension);
    }
    return parser;
}
```

**调用方**: `StoredObjectDocumentReader` 在读取文档时调用 `parserFactory.getParser(documentEntity.getFileExt())` 获取对应解析器。

---

### 1.2 AssistantReactAgentFactory — Agent 工厂

**位置**: `com.argus.rag.assistant.agent.AssistantReactAgentFactory`

**使用方式**: 根据工具模式（CHAT / KB_SEARCH）动态创建配置好的 `ReactAgent` 实例。CHAT 模式仅配置对话能力，KB_SEARCH 模式额外注入知识库检索工具和上下文。

```java
public ReactAgent createAgent(
    String instruction,
    AssistantToolMode toolMode,
    Long groupId,
    AssistantKnowledgeBaseToolResultHolder resultHolder
) {
    com.alibaba.cloud.ai.graph.agent.Builder builder = ReactAgent.builder()
        .name("assistant_chat_agent")
        .model(chatModel)
        .instruction(instruction)
        .hooks(assistantShortTermMemoryHook)
        .compileConfig(CompileConfig.builder().recursionLimit(AGENT_RECURSION_LIMIT).build())
        .saver(new MemorySaver());
    if (toolMode == AssistantToolMode.KB_SEARCH) {
        builder.methodTools(assistantKnowledgeBaseTool)
            .toolContext(Map.of(
                AssistantKnowledgeBaseTool.GROUP_ID_CONTEXT_KEY, groupId,
                AssistantKnowledgeBaseTool.RESULT_HOLDER_CONTEXT_KEY, resultHolder
            ));
    }
    return builder.build();
}
```

**调用方**: `AssistantAgentFacade` 在 `chat()` 和 `streamChat()` 方法中调用。

---

### 1.3 AssistantRunnableConfigFactory — 运行配置工厂

**位置**: `com.argus.rag.assistant.support.config.AssistantRunnableConfigFactory`

**使用方式**: 创建 Agent 执行所需的 `RunnableConfig`，包含线程 ID 和用户/会话/工具模式的元数据，供 Hook 在运行时读取。

```java
public RunnableConfig create(Long userId, Long sessionId, AssistantToolMode toolMode, Long groupId) {
    String threadId = "user:%d:session:%d".formatted(userId, sessionId);
    RunnableConfig.Builder builder = RunnableConfig.builder()
        .threadId(threadId)
        .addMetadata("userId", userId)
        .addMetadata("sessionId", sessionId)
        .addMetadata("toolMode", toolMode == null ? null : toolMode.name());
    if (groupId != null) {
        builder.addMetadata("groupId", groupId);
    }
    return builder.build();
}
```

**调用方**: `AssistantAgentFacade` 在构建 Agent 调用时使用。

---

## 2. 策略模式（Strategy Pattern）

### 2.1 DocumentParser — 文档解析策略

**接口位置**: `com.argus.rag.ingestion.service.pipeline.parser.DocumentParser`

**实现类**:
| 实现类 | 位置 | 支持格式 |
|---|---|---|
| `TxtDocumentParser` | `parser/TxtDocumentParser` | `.txt` |
| `MdDocumentParser` | `parser/MdDocumentParser` | `.md` |
| `PdfDocumentParser` | `parser/PdfDocumentParser` | `.pdf` |
| `DocxDocumentParser` | `parser/DocxDocumentParser` | `.docx` |

**使用方式**: `DocumentParser` 接口定义了 `supports(extension)` 和 `parse(inputStream)` 两个方法。各实现类封装不同格式的解析逻辑，由 `DocumentParserFactory` 统一管理和分发。调用方无需关心具体解析实现，只需通过工厂获取对应解析器。

```java
public interface DocumentParser {
    boolean supports(String extension);
    String parse(InputStream inputStream);
}
```

---

### 2.2 QueryPlanStrategy — 查询规划策略

**位置**: `com.argus.rag.qa.model.QueryPlanStrategy`

**使用方式**: 枚举定义三种检索策略，由大模型根据用户问题自动选择。`QueryPlanningService.validatePlan()` 中通过 `switch` 表达式根据不同策略构建不同的检索语句列表。

```java
public enum QueryPlanStrategy {
    DIRECT,     // 直接检索
    REWRITE,    // 重写检索
    DECOMPOSE   // 分解检索
}

// 策略分发
List<String> finalQueries = switch (rawResult.strategy()) {
    case DIRECT   -> List.of(originalQuestion);
    case REWRITE  -> buildRewriteQueries(originalQuestion, normalizedQueries);
    case DECOMPOSE -> limitQueries(normalizedQueries);
};
```

**调用方**: `QueryPlanningService.plan()` → `HybridChunkRetrievalService` 根据规划结果执行检索。

---

### 2.3 LlmCostCalculator — 费用计算策略

**接口位置**: `com.argus.rag.metrics.cost.LlmCostCalculator`

**实现类**: `com.argus.rag.metrics.cost.LlmCostCalculatorImpl`

**使用方式**: 接口定义费用计算契约，实现类通过模型费率映射表（`ConcurrentHashMap`）计算不同模型的调用费用。支持运行时扩展新模型费率。

```java
public interface LlmCostCalculator {
    BigDecimal calculate(String modelName, int promptTokens, int completionTokens);
}
```

**调用方**: `QaService`、`AssistantService` 在 LLM 调用完成后计算费用。

---

### 2.4 LlmUsageCollector — 用量采集策略

**接口位置**: `com.argus.rag.metrics.collector.LlmUsageCollector`

**实现类**: `com.argus.rag.metrics.collector.LlmUsageCollectorImpl`

**使用方式**: 接口定义异步记录 LLM 用量的契约，实现类通过 `@Async` 异步写入数据库，不阻塞业务主流程。

```java
public interface LlmUsageCollector {
    void record(LlmUsageRecordDTO record);
}
```

---

### 2.5 PasswordHasher — 密码哈希策略

**接口位置**: `com.argus.rag.auth.service.PasswordHasher`

**实现类**: `AuthConfiguration` 中通过匿名内部类提供基于 BCrypt 的实现

**使用方式**: 接口定义哈希和校验两个方法，配置类中通过 `@Bean` 注入具体实现，便于未来替换为其他哈希算法。

```java
public interface PasswordHasher {
    String hash(String rawPassword);
    boolean matches(String rawPassword, String passwordHash);
}
```

---

## 3. 门面模式（Facade Pattern）

### 3.1 AssistantAgentFacade — Agent 门面

**位置**: `com.argus.rag.assistant.agent.AssistantAgentFacade`

**使用方式**: 封装 ReactAgent 的创建、配置和调用逻辑，提供 `chat()` 和 `streamChat()` 两个统一入口。内部协调 `AssistantReactAgentFactory`（创建 Agent）、`AssistantRunnableConfigFactory`（创建运行配置）、`AssistantPromptContextBuilder`（构建系统指令）三个组件，对外屏蔽复杂的 Agent 组装细节。

```java
public AssistantAgentResult chat(Long userId, Long sessionId, AssistantToolMode toolMode, Long groupId, String userMessage) {
    String instruction = assistantPromptContextBuilder.buildChatInstruction(userId, sessionId, toolMode, groupId);
    RunnableConfig runnableConfig = assistantRunnableConfigFactory.create(userId, sessionId, toolMode, groupId);
    AssistantKnowledgeBaseToolResultHolder resultHolder = new AssistantKnowledgeBaseToolResultHolder();
    ReactAgent agent = assistantReactAgentFactory.createAgent(instruction, toolMode, groupId, resultHolder);
    AssistantMessage assistantMessage = agent.call(userMessage, runnableConfig);
    // ... 结果处理
}
```

**调用方**: `AssistantService` 通过 `AssistantAgentFacade` 间接使用 Agent，无需直接操作 ReactAgent。

---

## 4. 适配器模式（Adapter Pattern）

### 4.1 PgVectorRetrievalAdapter — 向量检索适配器

**位置**: `com.argus.rag.engine.pgvector.PgVectorRetrievalAdapter`

**使用方式**: 封装 Spring AI `VectorStore` 抽象层，将通用的向量存储接口适配为项目领域专用的 `VectorHit` 检索结果。同时添加了安全约束（groupId 过滤和二次校验），屏蔽了底层 PgVector 的实现细节。

```java
public List<VectorHit> search(Long groupId, String question, int topK) {
    SearchRequest searchRequest = SearchRequest.builder()
        .query(question).topK(topK)
        .filterExpression(new FilterExpressionBuilder().eq("groupId", groupId).build())
        .build();
    List<VectorHit> hits = vectorStore.similaritySearch(searchRequest).stream()
        .map(document -> toVectorHit(groupId, document))
        .toList();
    return hits;
}
```

**调用方**: `HybridChunkRetrievalService` 中的向量检索通道。

---

### 4.2 StoredObjectDocumentReader — 对象存储文档读取适配器

**位置**: `com.argus.rag.ingestion.service.pipeline.reader.StoredObjectDocumentReader`

**使用方式**: 实现 Spring AI 的 `DocumentReader` 接口，将 `ObjectStorageService`（MinIO 文件读取）和 `DocumentParserFactory`（格式解析）两个子系统适配为统一的文档读取接口，使 ETL 流水线可以通过标准接口消费文档。

```java
public class StoredObjectDocumentReader implements DocumentReader {
    @Override
    public List<Document> get() {
        DocumentParser parser = parserFactory.getParser(documentEntity.getFileExt());
        try (InputStream inputStream = storageService.getObject(bucket, objectKey)) {
            String content = parser.parse(inputStream);
            return List.of(buildDocument(content, bucket, objectKey));
        }
    }
}
```

**调用方**: `EtlDocumentIngestionProcessor` 的 Extract 阶段。

---

## 5. 空对象模式（Null Object Pattern）

### 5.1 MissingObjectStorageService — 降级空实现

**位置**: `com.argus.rag.engine.storage.MissingObjectStorageService`

**使用方式**: 当 MinIO 未配置时，Spring 通过 `@ConditionalOnMissingBean` 自动注入此 Bean 作为 `ObjectStorageService` 的替代实现。所有操作均抛出 `BusinessException`，采用快速失败策略。确保应用在缺少存储配置时仍可正常启动，而非因缺少 Bean 崩溃。

```java
@Service
@ConditionalOnMissingBean(ObjectStorageService.class)
public class MissingObjectStorageService implements ObjectStorageService {
    @Override
    public InputStream getObject(String bucket, String objectKey) {
        throw new BusinessException(NOT_CONFIGURED_MESSAGE);
    }
    // 其他方法同样抛出异常
}
```

**对比实现**: `MinioStorageService` 通过 `@ConditionalOnProperty` 在配置完整时注入。

---

## 6. 观察者模式 / 事件驱动（Observer / Event-Driven Pattern）

### 6.1 文档摄入事件机制

**事件**: `com.argus.rag.document.service.DocumentIngestionRequestedEvent`

**监听器**: `com.argus.rag.document.service.DocumentIngestionAsyncListener`

**使用方式**: 文档上传完成后发布 `DocumentIngestionRequestedEvent` 事件，由 `DocumentIngestionAsyncListener` 在事务提交后异步监听，触发 ETL 流水线。使用 Spring 的 `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` 确保只有数据库事务成功提交后才触发 ETL，使用 `@Async` 确保 ETL 不阻塞上传请求的响应返回。

```java
// 事件定义（Java Record）
public record DocumentIngestionRequestedEvent(Long documentId, Long groupId) {}

// 异步监听器
@Component
public class DocumentIngestionAsyncListener {
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handle(DocumentIngestionRequestedEvent event) {
        documentIngestionAsyncService.ingestDocument(event.documentId(), event.groupId());
    }
}
```

**发布方**: `DocumentUploadService` 在文档上传完成后通过 `ApplicationEventPublisher` 发布事件。

---

## 7. 模板方法模式（Template Method Pattern）

### 7.1 DocumentIngestionProcessor + EtlDocumentIngestionProcessor

**接口位置**: `com.argus.rag.ingestion.service.DocumentIngestionProcessor`

**实现位置**: `com.argus.rag.ingestion.service.EtlDocumentIngestionProcessor`

**使用方式**: `DocumentIngestionProcessor` 定义了 `process(documentId, groupId)` 的核心契约，`EtlDocumentIngestionProcessor` 实现了完整的 ETL 流水线模板——查找文档 → 读取解析 → 文本清洗 → 预览落库 → 切片 → 切片落库 → 向量写入。每个步骤的顺序固定，但各步骤内部委托给独立的组件（Reader、Transformer、Service），便于单独替换或扩展。

```java
@Override
public void process(Long documentId, Long groupId) {
    DocumentEntity documentEntity = findDocument(documentId, groupId);           // Step 1
    List<Document> rawDocuments = reader.get();                                   // Step 2: Extract
    List<Document> cleanedDocuments = textCleanupTransformer.apply(rawDocuments); // Step 3: Transform
    persistPreviewText(documentId, groupId, cleanedDocuments);                    // Step 4
    List<Document> chunkDocuments = chunkTransformer.apply(cleanedDocuments);     // Step 5: Transform
    List<DocumentChunkEntity> chunks = chunkService.saveChunkDocuments(...);      // Step 6: Load
    vectorService.ingestChunks(chunks);                                           // Step 7: Load
}
```

---

### 7.2 AssistantShortTermMemoryHook — 记忆注入模板

**位置**: `com.argus.rag.assistant.memory.AssistantShortTermMemoryHook`

**使用方式**: 继承 Spring AI 的 `MessagesModelHook`，实现 `beforeModel()` 模板方法。在每次模型调用前，按固定顺序组装上下文消息：compact summary → session memory → recent messages → current question。

```java
@Component
@HookPositions({HookPosition.BEFORE_MODEL})
public class AssistantShortTermMemoryHook extends MessagesModelHook {
    @Override
    public AgentCommand beforeModel(List<Message> previousMessages, RunnableConfig config) {
        List<Message> assembledMessages = assembleBeforeModelMessages(
            userId, sessionId, toolMode, groupId, currentQuestion, previousMessages
        );
        return new AgentCommand(assembledMessages, UpdatePolicy.REPLACE);
    }
}
```

---

## 8. 构建者模式（Builder Pattern）

### 8.1 AssistantPromptContextBuilder — Prompt 上下文构建器

**位置**: `com.argus.rag.assistant.support.config.AssistantPromptContextBuilder`

**使用方式**: 使用 `StringBuilder` 逐步构建 Agent 的系统指令（system instruction）。根据工具模式动态追加不同的行为约束和知识库检索规则，最终生成完整的 system prompt。

```java
public String buildChatInstruction(Long userId, Long sessionId, AssistantToolMode toolMode, Long groupId) {
    StringBuilder builder = new StringBuilder("## 角色\n你是一个可靠、克制、清晰的中文智能助手...");
    builder.append("当前会话ID：").append(sessionId);
    if (toolMode == AssistantToolMode.KB_SEARCH) {
        builder.append("## 知识库检索模式\n...");
    }
    return builder.toString();
}
```

---

### 8.2 RunnableConfig.Builder / ReactAgent.builder() — 框架内置构建者

**位置**: `AssistantRunnableConfigFactory`、`AssistantReactAgentFactory`

**使用方式**: 利用 Spring AI / Alibaba Graph 提供的 Builder API 构建复杂配置对象，通过链式调用逐步设置参数。

```java
// RunnableConfig 构建
RunnableConfig.builder().threadId(threadId).addMetadata("userId", userId).build();

// ReactAgent 构建
ReactAgent.builder().name("assistant_chat_agent").model(chatModel).instruction(instruction).build();
```

---

## 9. AOP / 装饰器模式（Decorator Pattern）

### 9.1 LogAop + @OperationLog — 操作日志切面

**切面位置**: `com.argus.rag.common.log.LogAop`

**注解位置**: `com.argus.rag.common.log.OperationLog`

**使用方式**: 通过 Spring AOP 的 `@Around` 通知，对标注了 `@OperationLog` 的方法进行增强——自动记录方法入参、执行耗时和返回值。无需修改业务代码即可添加日志功能，实现了关注点分离。

```java
@Aspect
@Component
@Order(1)
public class LogAop {
    @Pointcut("@within(com.argus.rag.common.log.OperationLog) || @annotation(com.argus.rag.common.log.OperationLog)")
    public void logAdvicePointcut() {}

    @Around("logAdvicePointcut()")
    public Object logAroundAdvice(ProceedingJoinPoint joinPoint) throws Throwable {
        log.info("--> [{}] {}({})", className, methodName, args);
        Object result = joinPoint.proceed();
        log.info("<-- [{}] {} [{}ms]", className, methodName, elapsed);
        return result;
    }
}
```

---

### 9.2 JwtAuthenticationFilter — 认证过滤器装饰

**位置**: `com.argus.rag.auth.security.JwtAuthenticationFilter`

**使用方式**: 继承 `OncePerRequestFilter`，在请求处理前解析 JWT Token 并设置用户上下文，在请求处理后清理上下文。通过 Servlet Filter 链对请求进行装饰增强，不修改目标 Controller 代码。

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) {
        // 解析 JWT → 设置 UserContext → 放行请求 → 清理 UserContext
        try {
            JwtAccessTokenService.AccessTokenClaims claims = jwtAccessTokenService.parse(accessToken);
            UserContext.set(new AuthenticatedUser(...));
            filterChain.doFilter(request, response);
        } finally {
            UserContext.clear();
        }
    }
}
```

---

## 10. 管道 / 流水线模式（Pipeline Pattern）

### 10.1 文档 ETL 管道

**位置**: `com.argus.rag.ingestion.service.EtlDocumentIngestionProcessor`

**使用方式**: 将文档处理拆分为多个独立阶段，数据在阶段间依次流转。每个阶段由独立的组件负责，阶段间通过 `List<Document>` 传递数据。

```
Extract(StoredObjectDocumentReader) → Transform(TextCleanupTransformer) → Transform(StructureAwareChunkTransformer) → Load(ChunkService + VectorIngestionService)
```

**参与组件**:
| 阶段 | 组件 | 接口 |
|---|---|---|
| Extract | `StoredObjectDocumentReader` | `DocumentReader` |
| Transform 1 | `TextCleanupTransformer` | `DocumentTransformer` |
| Transform 2 | `StructureAwareChunkTransformer` | `DocumentTransformer` |
| Load 1 | `ChunkService` | — |
| Load 2 | `VectorIngestionService` | — |

---

### 10.2 混合检索管道

**位置**: `com.argus.rag.qa.rag.HybridChunkRetrievalService`

**使用方式**: 检索流程分为：查询规划 → 双通道检索（向量 + 关键词）→ RRF 融合排序 → 聚类分组 → 邻居窗口扩展 → 证据评估。每个阶段独立处理，数据在阶段间流转。

---

## 11. 状态模式（State Pattern）

### 11.1 AssistantKnowledgeBaseToolResultHolder — 检索状态管理

**位置**: `com.argus.rag.assistant.agent.AssistantKnowledgeBaseToolResultHolder`

**使用方式**: 通过 `KnowledgeBaseSearchState` 枚举（`NOT_STARTED` / `COMPLETED`）管理知识库检索的状态。`AssistantKnowledgeBaseTool` 在执行检索前检查状态，防止 Agent 在同一轮对话中重复调用工具。

```java
public class AssistantKnowledgeBaseToolResultHolder {
    private KnowledgeBaseSearchState searchState = KnowledgeBaseSearchState.NOT_STARTED;

    public void recordCitations(List<AskQuestionResponse.Citation> citations) {
        this.citations = citations == null ? List.of() : List.copyOf(citations);
        this.searchState = KnowledgeBaseSearchState.COMPLETED;
    }

    public boolean hasCompletedSearch() {
        return searchState == KnowledgeBaseSearchState.COMPLETED;
    }
}
```

**调用方**: `AssistantKnowledgeBaseTool.search()` 在执行前检查 `hasCompletedSearch()`。

---

## 12. 上下文对象模式（Context Object Pattern）

### 12.1 UserContext — ThreadLocal 用户上下文

**位置**: `com.argus.rag.common.security.UserContext`

**使用方式**: 基于 `ThreadLocal` 实现请求级用户上下文，业务代码任意位置通过 `UserContext.get()` 静态方法获取当前用户，无需在方法间传递用户参数。由 `JwtAuthenticationFilter` 在请求进入时设置，请求结束时清理。

```java
public final class UserContext {
    private static final ThreadLocal<AuthenticatedUser> CURRENT_USER = new ThreadLocal<>();

    public static void set(AuthenticatedUser user) { CURRENT_USER.set(user); }
    public static AuthenticatedUser get() { return CURRENT_USER.get(); }
    public static void clear() { CURRENT_USER.remove(); }
}
```

**设置方**: `JwtAuthenticationFilter.doFilterInternal()`
**消费方**: `CurrentUserService`、各业务 Service

---

## 13. 前端控制器 / 责任链模式（Front Controller / Chain of Responsibility）

### 13.1 GlobalExceptionHandler — 全局异常处理

**位置**: `com.argus.rag.common.exception.GlobalExceptionHandler`

**使用方式**: 通过 `@RestControllerAdvice` + `@ExceptionHandler` 统一拦截所有 Controller 抛出的异常，将不同类型的异常映射为对应的 HTTP 状态码和 `ApiResponse`。形成异常处理的责任链——特定异常优先匹配，兜底处理 `Exception.class`。

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(BusinessException.class)    → 400
    @ExceptionHandler(ForbiddenException.class)   → 403
    @ExceptionHandler(UnauthorizedException.class) → 401
    @ExceptionHandler(Exception.class)             → 500  // 兜底
}
```

---

## 14. 配置对象 / 注册表模式（Configuration / Registry Pattern）

### 14.1 Spring Configuration 类

**位置与职责**:

| 配置类 | 位置 | 职责 |
|---|---|---|
| `DocumentIngestionConfiguration` | `ingestion/config/` | 装配 ETL 流水线 Bean，使用 `ObjectProvider` 延迟解析依赖 |
| `QaChatClientConfiguration` | `qa/config/` | 配置问答 ChatClient、Prompt 模板和 RAG Advisor |
| `QueryPlanningConfiguration` | `qa/config/` | 配置查询规划 ChatClient 和 Prompt 模板 |
| `AuthConfiguration` | `auth/config/` | 注册 `PasswordHasher` 和 `Clock` Bean |

**使用方式**: 集中管理 Bean 的创建和装配逻辑，使用 `@ConditionalOnMissingBean` 允许覆盖默认实现，使用 `ObjectProvider` 解决循环依赖和延迟加载问题。

---

## 15. 初始化器模式（Initializer / Bootstrap Pattern）

### 15.1 StaleProcessingDocumentRecoveryRunner — 启动时恢复

**位置**: `com.argus.rag.document.service.StaleProcessingDocumentRecoveryRunner`

**使用方式**: 实现 `ApplicationRunner`，在 Spring 启动完成后扫描所有遗留的 PROCESSING 状态文档，将其标记为 FAILED，防止服务异常中断后文档永远显示"处理中"。

---

### 15.2 DevAdminInitializer — 开发环境管理员初始化

**位置**: `com.argus.rag.auth.config.DevAdminInitializer`

**使用方式**: 实现 `ApplicationRunner`，仅在 `dev` Profile 下生效。启动时检查管理员账号是否存在，不存在则创建，存在则更新密码，确保开发环境始终有可用的管理员账号。

```java
@Component
@Profile("dev")
public class DevAdminInitializer implements ApplicationRunner {
    @Override
    @Transactional
    public void run(ApplicationArguments args) {
        // 检查并创建/更新管理员账号
    }
}
```

---

## 16. 备忘录 / 状态持有者模式（Memento / State Holder）

### 16.1 AssistantKnowledgeBaseToolResultHolder — 跨步骤状态传递

**位置**: `com.argus.rag.assistant.agent.AssistantKnowledgeBaseToolResultHolder`

**使用方式**: 在 Agent 图执行过程中跨步骤传递知识库检索的结果和引用信息。由 `AssistantKnowledgeBaseTool` 在工具执行完毕后记录引用列表，后续由 `AssistantAgentFacade` 读取并组装最终响应。解决了 Agent 多步执行中工具调用结果无法直接返回给调用方的问题。

---

## 设计模式总览

| 模式 | 核心类/接口 | 应用场景 |
|---|---|---|
| 工厂模式 | `DocumentParserFactory`, `AssistantReactAgentFactory`, `AssistantRunnableConfigFactory` | 根据条件创建不同配置的对象 |
| 策略模式 | `DocumentParser`, `QueryPlanStrategy`, `LlmCostCalculator`, `LlmUsageCollector`, `PasswordHasher` | 算法/行为可替换，运行时选择 |
| 门面模式 | `AssistantAgentFacade` | 简化复杂子系统的调用接口 |
| 适配器模式 | `PgVectorRetrievalAdapter`, `StoredObjectDocumentReader` | 接口不兼容时的桥接转换 |
| 空对象模式 | `MissingObjectStorageService` | 提供降级占位实现，避免空指针 |
| 观察者模式 | `DocumentIngestionRequestedEvent` + `DocumentIngestionAsyncListener` | 事件驱动的异步解耦 |
| 模板方法模式 | `EtlDocumentIngestionProcessor`, `AssistantShortTermMemoryHook` | 固定流程骨架，步骤可扩展 |
| 构建者模式 | `AssistantPromptContextBuilder`, `RunnableConfig.Builder`, `ReactAgent.builder()` | 逐步构建复杂对象 |
| AOP/装饰器模式 | `LogAop` + `@OperationLog`, `JwtAuthenticationFilter` | 不修改原代码增强功能 |
| 管道模式 | `EtlDocumentIngestionProcessor`, `HybridChunkRetrievalService` | 多阶段数据处理流水线 |
| 状态模式 | `AssistantKnowledgeBaseToolResultHolder` | 基于状态改变行为 |
| 上下文对象模式 | `UserContext` | ThreadLocal 请求级上下文传递 |
| 责任链模式 | `GlobalExceptionHandler` | 异常按类型匹配处理 |
| 配置/注册表模式 | `DocumentIngestionConfiguration`, `QaChatClientConfiguration` 等 | 集中管理 Bean 装配 |
| 初始化器模式 | `StaleProcessingDocumentRecoveryRunner`, `DevAdminInitializer` | 应用启动时执行初始化逻辑 |
| 备忘录模式 | `AssistantKnowledgeBaseToolResultHolder` | 跨步骤保存和恢复状态 |