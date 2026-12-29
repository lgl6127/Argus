# CLAUDE.md — Argus RAG 智能知识平台

本文件面向在 Argus 仓库内工作的 Claude Code，定义项目上下文、架构约定与行为约束。**执行任何代码修改前必须先阅读并遵守本文件**；若本文件与通用假设冲突，以本文件与项目实际代码为准。项目介绍见 [`README.md`](README.md)，分版本设计细节见 [`docs/`](docs/)。

## 1. 构建与运行

后端需要 **JDK 21**（Record、虚拟线程），前端需要 **Node.js ^20.19 || >=22.12**。

```bash
# ── 后端（在 Argus-backend/ 下执行；Windows CMD/PowerShell 用 mvnw.cmd）──
./mvnw clean compile
./mvnw test
./mvnw test -Dtest=ClassName#methodName
./mvnw clean package -DskipTests
./mvnw spring-boot:run

# ── 前端（在 Argus-frontend/ 下执行）──
npm install
npm run dev          # Vite 开发服务器，/api 代理到 http://localhost:10001
npm run build        # vue-tsc 类型检查 + vite build
npm run type-check
npm run lint
npm run format
```

- `application.yml` 默认激活 `dev` profile，对应 `application-dev.yml`（端口 `10001`）；仓库中**不存在** `application-local.yml`。API 文档：`http://localhost:10001/doc.html`（Knife4j / SpringDoc）。
- 主要配置前缀：`rag.auth.*`、`rag.dev-admin.*`、`storage.minio.*`、`elasticsearch.*`、`ingestion.*`、`spring.ai.*`。
- `application-dev.yml` 内含本地数据库、模型与 JWT 的开发默认值（含敏感信息）；不要将其中的密钥写入代码、输出到日志或提交到其他环境。

## 2. 技术栈

- **后端**：Java 21、Spring Boot 3.5.0（Spring MVC，非 WebFlux）、MyBatis-Plus 3.5.15、PostgreSQL + pgvector、Elasticsearch 8.x、MinIO 8.5.17、JJWT 0.12.6、Spring Security Crypto（BCrypt）、Lombok 1.18.34、Knife4j 4.5.0 + SpringDoc 2.8.10、Apache PDFBox 2.0.31 / POI-OOXML 5.2.5、Spring AOP、Actuator、Validation
- **AI**：Spring AI 1.1.2 / Spring AI Alibaba 1.1.2.0（DashScope Chat、OpenAI 兼容 Embedding 512 维、PGvector、ReactAgent 图执行引擎）
- **前端**：Vue 3.5（Composition API + `<script setup>`）、TypeScript 6.0、Vite 8.0、Vue Router 5.0、Pinia 3.0、Element Plus 2.14、Axios 1.16、marked 18.0；Lint：oxlint + ESLint + Prettier

## 3. 项目结构

### 后端模块地图（`Argus-backend/src/main/java/com/argus/rag`）

| 包 | 职责 |
|---|---|
| `common/` | `ApiResponse`、`GlobalExceptionHandler`、系统枚举、`@OperationLog` + `LogAop`、`UserContext` / `AuthenticatedUser`、OpenAPI 配置 |
| `auth/` | JWT 认证过滤器与签发、Refresh Token Cookie 与轮换、密码哈希/策略、`AuthProperties`、`DevAdminInitializer`（仅 `@Profile("dev")`） |
| `user/` | 账号改密、管理员用户 CRUD、用户查询服务 |
| `group/` | 知识库群组、成员与角色、邀请码、加入申请与审批 |
| `document/` | 三阶段分片上传（init → chunks → complete）、秒传/续传、预览下载、软删除、ETL 事件触发 |
| `ingestion/` | ETL 流水线：读取、PDF/DOCX/MD/TXT 解析、文本清洗与结构感知切片、向量入库；`EtlDocumentIngestionProcessor` |
| `qa/` | RAG 问答：LLM 查询规划、PGvector + ES 混合检索与 RRF 融合、证据分级、回答解析与引用组装、SSE 流式问答 |
| `assistant/` | ReactAgent 对话引擎、知识库检索工具、CHAT/KB_SEARCH 双模式、三级短期记忆压缩、SSE 流式输出、会话管理 |
| `engine/` | 基础设施适配：`elasticsearch/`、`pgvector/`、`storage/`（MinIO `ObjectStorageService` 与缺失存储实现） |
| `metrics/` | `/api/admin/metrics` LLM 用量采集、成本计算与统计趋势 |

每个业务模块统一分层：

```
com.argus.rag.{module}
├── controller/    # HTTP 入口：参数接收与校验、调用 Service、返回 ApiResponse<T>
├── service/       # 业务编排与规则、事务边界
├── mapper/        # MyBatis-Plus BaseMapper 接口（XML 放 resources/mappers/{module}/*.xml）
├── model/
│   ├── entity/    # 数据库实体（@TableName + @TableId(type = IdType.AUTO)）
│   ├── dto/       # 请求入参（Java record）
│   ├── vo/        # 响应出参（Java record）
│   └── enums/     # 模块内枚举（公共枚举放 common/enums）
├── config/        # 模块级 Spring 配置
└── support/       # 模块内辅助工具（解析器、装配器等）
```

跨模块调用只能走目标模块对外 Service 或公共模型，禁止绕层访问其他模块的 Mapper/内部类。提示词模板位于 `resources/prompts/`，自定义 SQL 位于 `resources/mappers/`（扫描 `classpath*:/mappers/**/*.xml`），DDL 单一来源为根目录 `sql/schema.sql`。

### 前端目录结构（`Argus-frontend/src/`）

```
api/           # HTTP 封装，每模块一个 .ts；http.ts 含全局 axios 实例与 extractApiError()
views/         # 页面级组件，按模块分子目录
components/    # 全局共享组件（EmptyState、LoginModal、布局组件等）
layouts/       # DefaultLayout（导航 + 登录态）
stores/        # Pinia：useAuthStore、useAppStore
router/        # 路由与全局守卫（登录态、角色）
types/         # 跨页面公共类型（如 assistant.ts）
assets/        # 全局样式
```

## 4. 编码规范

### 后端

1. **API 响应**：Controller 返回 `ApiResponse<T>`（`record(success, data, message)`，`@JsonInclude(NON_NULL)`）；成功用 `ApiResponse.success(data)`（其 `message` 为 `"操作成功"`），失败用 `new ApiResponse<>(false, null, message)`，**没有** `ApiResponse.error()` 方法。QA 问答与助手流式等少数接口直接返回数据对象或 SSE。
2. **异常**：只抛 `BusinessException`(400)、`ForbiddenException`(403)、`UnauthorizedException`(401)，由 `GlobalExceptionHandler` 映射 HTTP 状态码；兜底异常返回 500 且不泄露堆栈，禁止裸抛或吞异常返回 null。
3. **依赖注入**：构造器注入（final 字段 + 显式构造器或 `@RequiredArgsConstructor`），新代码禁止 `@Autowired` 字段注入（存量有少量遗留）。
4. **DTO/VO**：使用 Java record，入参放 `model/dto`、出参放 `model/vo`，禁止把 Entity 直接返回给前端；请求 DTO 用 Jakarta Validation + `@Valid`。
5. **实体**：Lombok `@Data` + `@TableName("snake_case表名")` + `@TableId(type = IdType.AUTO)`，Mapper 接口标 `@Mapper`；中文注释与日志风格与存量保持一致。
6. **枚举**：按 `name()` 字符串存储（`default-enum-type-handler: org.apache.ibatis.type.EnumTypeHandler`），状态枚举集中在 `common/enums`。
7. **SSE**：流式接口（qa/assistant 聊天）使用 `SseEmitter`，注意 UTF-8 编码与完成/超时回调。
8. **API 文档**：对外 Controller 接口加 Knife4j/OpenAPI 注解（`@Tag`/`@Operation`）。
9. **操作审计**：写操作 Controller 所在类加 `@OperationLog`，由 `LogAop` 统一记录操作人、动作、参数与结果；查询类接口不加。

### 前端

1. 组件用 `<script setup lang="ts">`，props/emits 用泛型 `defineProps<{...}>()` / `defineEmits<{...}>()`。
2. 所有 HTTP 调用必须走 `src/api/` 封装层（`import http from './http'`），显式标注 `Promise<ApiResponse<T>>` 的 `T`；禁止组件内直接创建 axios 实例。
3. 错误处理统一用 `extractApiError(error, '兜底文案')`；异步操作必须有 loading 状态。
4. 命名：组件 PascalCase、composable `useXxx`、CSS BEM（`block__element--modifier`）；Element Plus 按需引入（`ElMessage`、`ElMessageBox`）。
5. TS 类型字段名与后端 VO record 字段保持 camelCase 一致；新增/变更接口必须同步更新 `src/api/` 封装。

## 5. 接口契约

- REST 前缀统一 `/api`；认证接口 `/api/auth/{login,register,refresh,logout,me}`；管理端 `/api/admin/**`（仅 SYSTEM_ADMIN）。
- 响应体统一 `{ success, data, message }`，HTTP 状态码由异常类型驱动（400/401/403/500）。
- 认证：`Authorization: Bearer <access_token>`（30 分钟）；Refresh Token 经 httpOnly Cookie（`ARGUS_DD_RAG_REFRESH_TOKEN`，14 天）静默续期，前端 401 时通过 `/api/auth/refresh` 重试；axios `withCredentials: true`。
- 流式问答走 SSE（`text/event-stream`），事件负载为 JSON 分片，不套 `ApiResponse`；前端用 fetch/EventSource 消费。
- 分页/列表类返回 VO record；前后端契约必须同步修改（后端 VO ↔ 前端 TS 类型 ↔ `api/` 封装）。

## 6. 数据库访问

- 一律 MyBatis-Plus：简单查询用 `BaseMapper` + `LambdaQueryWrapper`，复杂 SQL、`FOR UPDATE` 行锁、批量操作放 `resources/mappers/**/*.xml`；禁止 `JdbcTemplate` 与拼接字符串 SQL。
- 表/字段 snake_case、Java 侧 camelCase，依赖 `map-underscore-to-camel-case` 自动映射。
- 所有 DDL 变更同步回写 `sql/schema.sql`（含中文表/列注释），新增表带 `created_at` / `updated_at`。
- pgvector 表 `vector_store` 由 Spring AI `PgVectorStore` 管理（512 维、HNSW、cosine），修改维度需同步 embedding 的 `dimensions` 配置；PostgreSQL `NOT NULL DEFAULT` 列插入时不要显式传 NULL 覆盖默认值。

## 7. 认证与授权

- `JwtAuthenticationFilter`（OncePerRequestFilter）解析 Bearer Token，把 `AuthenticatedUser` 写入 ThreadLocal `UserContext`（`common/security/UserContext.java`），并在 `finally` 中 `clear()`；白名单为 `shouldNotFilter()` 中的 `/api/auth/{login,register,refresh,logout}` 四个路径，不是配置文件中的 permit 列表。
- 服务层通过 `CurrentUserService.getRequiredCurrentUser()` / `requireSystemAdmin()` / `requireBusinessUser()` 获取当前用户，**不需要**传 `HttpServletRequest`。
- Refresh Token 存 `user_refresh_tokens` 表，通过 httpOnly Cookie 传递并轮换。
- 权限两级：系统角色 `SystemRole`（USER / SYSTEM_ADMIN）+ 群组角色 `GroupRole`（OWNER / ADMIN / MEMBER），资源级鉴权在 Service 层判定并抛 `ForbiddenException`。
- 密码哈希用 BCrypt（`PasswordHasher` bean）；`AuthProperties` 配置前缀为 `rag.auth`（access 30 分钟、refresh 14 天）。注意 `DevAdminInitializer` 通过 `@Value` 读取 `ddrag.dev-admin.*`，与 `application-dev.yml` 中的 `rag.dev-admin.*` 不一致，改动开发账号配置时需留意。

## 8. 群组隔离与异步流水线

- 文档、切片与向量/关键词检索均按 `groupId` 过滤，新增检索或查询逻辑必须保留群组隔离。
- 上传完成后发布 `DocumentIngestionRequestedEvent`，由 `DocumentIngestionAsyncListener` 在事务提交后（`@TransactionalEventListener(AFTER_COMMIT)`）经 `@Async` 异步触发 ETL；`DocumentIngestionAsyncService` 用 `@Retryable` + `@Recover` 兜底。切片参数见 `ingestion.chunking.*`（target 240 / max 320 / overlap 32 tokens），向量 512 维，PGvector HNSW + cosine_distance，ES 索引 `dd_rag_document_chunks`。
- 前端 `vite.config.ts` 对 `text/event-stream` 响应禁用了代理缓冲；后端 SSE 逐字推送依赖该配置，调整代理时勿破坏。

## 9. 日志与操作审计

- Slf4j + `logback-spring.xml`，滚动日志输出到 `logs/argus.log` / `logs/argus-error.log`；日志内容中文，业务分支用 `info`/`debug`，可恢复异常用 `warn`，未预期失败用 `error`（带堆栈）。
- 禁止 `System.out.println`；禁止在日志中输出密码、Token、API key 等敏感信息。

## 10. 测试规范与现状

- 框架：JUnit 5 + Mockito + AssertJ；Controller 测试用 `@WebMvcTest` + `@MockitoBean`（Spring Boot 3.5 用 `@MockitoBean`，非已废弃的 `@MockBean`）；Service 测试用纯 Mockito（`@Mock` + `@InjectMocks`），不连数据库。
- 场景覆盖正常/异常/边界路径，Given-When-Then 结构，`@DisplayName` 中文描述、`@Nested` 分组；放置于 `src/test/java` 对应包路径。
- 现状：`GroupManagementServiceTest.java` 为有效测试；`QaControllerTest.java` 内容已被整体注释（曾影响应用启动）。改动核心逻辑后需补充有效测试并手工验证接口行为。

## 11. 约束与禁止事项

**必须做：**
- 新代码风格与同模块现有代码一致，中文注释/日志与存量一致
- 前后端接口契约、数据库 DDL（`sql/schema.sql`）同步更新
- 关键改动给出验证命令（编译/测试/类型检查）
- 思考模型（DashScope glm 系列）必须显式 `enable-thinking: true`，否则被服务端拒绝
- 新增配置一律走 `${ENV_VAR:默认值}` 占位，不新增真实密钥/密码明文

**禁止做：**
- Controller 直接操作数据库或编写业务规则
- 使用 `JdbcTemplate`、拼接字符串 SQL、`@Autowired` 字段注入
- 前端绕过 `api/` 层直接使用 axios
- 跨模块引用内部 Service / Mapper（只走模块公开入口）
- 引入 WebFlux 或在 MVC Controller 中混用响应式类型
- 未经需求确认删除已有功能或重写其接口契约

## 12. 深入阅读

- `README.md`：产品架构、技术栈、快速开始、API 概览
- `docs/V1.0-项目文档.md` ~ `docs/V4.0-项目文档.md`：认证与群组、文档与 ETL、RAG 问答、AI 助手
- `docs/V2.0-设计决策.md` ~ `docs/V4.0-设计决策.md`：关键架构取舍
- `docs/assistant-module-guide.md`、`docs/启动流程与配置加载说明.md`、`docs/系统后续改造升级计划.md`
