# CLAUDE.md

本文件为 Claude Code 在 Argus 仓库中工作提供项目上下文与编码约定。项目整体介绍见 [`README.md`](README.md)，分版本设计细节见 [`docs/`](docs/)。

## 构建与运行

后端需要 **JDK 21**（Record、虚拟线程），前端需要 **Node.js ^20.19 || >=22.12**。

```bash
# 后端（在 Argus-backend/ 下执行；Windows CMD/PowerShell 用 mvnw.cmd）
./mvnw clean compile
./mvnw test
./mvnw test -Dtest=ClassName#methodName
./mvnw clean package -DskipTests
./mvnw spring-boot:run

# 前端（在 Argus-frontend/ 下执行）
npm install
npm run dev          # Vite 开发服务器，/api 代理到 http://localhost:10001
npm run build        # vue-tsc 类型检查 + vite build
npm run lint
```

`application.yml` 默认激活 `dev` profile，对应 `application-dev.yml`（服务端口 `10001`）；仓库中**不存在** `application-local.yml`。API 文档：`http://localhost:10001/doc.html`（Knife4j / SpringDoc）。

`application-dev.yml` 内含本地数据库、模型与 JWT 的开发默认值（含敏感信息），不要将其中的密钥写入代码、提交到其他环境或输出日志。

## 技术栈

- **后端**：Java 21、Spring Boot 3.5.0（Spring MVC，非 WebFlux）、MyBatis-Plus 3.5.15、PostgreSQL + pgvector、Elasticsearch 8.x、MinIO 8.5.17、JJWT 0.12.6、Spring Security Crypto（BCrypt）、Lombok 1.18.34、Knife4j 4.5.0 + SpringDoc 2.8.10、Apache PDFBox 2.0.31 / POI 5.2.5
- **AI**：Spring AI 1.1.2 / Spring AI Alibaba 1.1.2.0（DashScope Chat、OpenAI 兼容 Embedding 512 维、PGvector、ReactAgent 图执行引擎）
- **前端**：Vue 3.5、TypeScript 6.0、Vite 8.0、Vue Router 5.0、Pinia 3.0、Element Plus 2.14、Axios 1.16、marked 18.0

## 模块地图（`Argus-backend/src/main/java/com/argus/rag`）

| 包 | 职责 |
|---|---|
| `common/` | `ApiResponse`、`GlobalExceptionHandler`、系统枚举、`@OperationLog` + `LogAop`、`UserContext` / `AuthenticatedUser`、OpenAPI 配置 |
| `auth/` | JWT 认证过滤器与签发、Refresh Token Cookie 与轮换、密码哈希/策略、`AuthProperties`、`DevAdminInitializer`（仅 `@Profile("dev")`） |
| `user/` | 账号改密、管理员用户 CRUD、用户查询服务 |
| `group/` | 知识库群组、成员与角色、邀请码、加入申请与审批 |
| `document/` | 三阶段分片上传（init → chunks → complete）、秒传/续传、预览下载、软删除、ETL 事件触发 |
| `ingestion/` | ETL 流水线：读取、PDF/DOCX/MD/TXT 解析、文本清洗与结构感知切片、向量入库；`EtlDocumentIngestionProcessor` |
| `qa/` | RAG 问答：LLM 查询规划、PGvector + ES 混合检索与 RRF 融合、证据分级、回答解析与引用组装 |
| `assistant/` | ReactAgent 对话引擎、知识库检索工具、CHAT/KB_SEARCH 双模式、三级短期记忆压缩、SSE 流式输出、会话管理 |
| `engine/` | 基础设施适配：`elasticsearch/`、`pgvector/`、`storage/`（MinIO 与缺失存储实现） |
| `metrics/` | `/api/admin/metrics` LLM 用量采集、成本计算与统计趋势 |

提示词模板位于 `Argus-backend/src/main/resources/prompts/`，自定义 SQL 位于 `resources/mappers/`（递归扫描 `classpath*:/mappers/**/*.xml`），建表 DDL 位于根目录 `sql/schema.sql`。

## 关键约定

### 数据访问（MyBatis-Plus）
- 所有 DB 访问使用 `BaseMapper` + `LambdaQueryWrapper`，不使用 `JdbcTemplate`。
- 实体类使用 Lombok `@Data`、`@TableName`、`@TableId(type = IdType.AUTO)`；Mapper 接口标注 `@Mapper`。
- 复杂查询、行锁（`FOR UPDATE`）与聚合统计放在 `resources/mappers/**/*.xml`。
- 枚举统一使用 `default-enum-type-handler: org.apache.ibatis.type.EnumTypeHandler`，按 `name()` 以字符串存储。

### API 响应与异常
- 控制器统一返回 `ApiResponse<T>`（`record(success, data, message)`，`@JsonInclude(NON_NULL)`）；`ApiResponse.success(data)` 的 `message` 为 `"操作成功"`。QA 问答与助手流式等少数接口直接返回数据对象或 `text/event-stream`。
- 业务错误抛出 `BusinessException`(400)、`ForbiddenException`(403)、`UnauthorizedException`(401)，由 `GlobalExceptionHandler` 转成对应 HTTP 状态与 `ApiResponse`；兜底异常返回 500 且不泄露堆栈。不要直接抛出未包装的裸异常给前端。
- 关键变更使用 `@OperationLog` 记录操作日志。

### 认证与用户上下文
- `JwtAuthenticationFilter` 解析 `Authorization` 中的 Bearer token，写入 ThreadLocal `UserContext`（`common/security/UserContext.java`），并在 `finally` 中 `clear()`；`/api/auth/{login,register,refresh,logout}` 跳过过滤。
- 服务层通过 `CurrentUserService.getRequiredCurrentUser()` / `requireSystemAdmin()` / `requireBusinessUser()` 获取当前用户，**不需要**从 `HttpServletRequest` 取属性。
- Refresh Token 存 `user_refresh_tokens` 表，通过 httpOnly Cookie 传递并轮换。
- `AuthProperties` 配置前缀为 `rag.auth`（access 30 分钟、refresh 14 天）。注意 `DevAdminInitializer` 通过 `@Value` 读取 `ddrag.dev-admin.*`，与 `application-dev.yml` 中的 `rag.dev-admin.*` 前缀不一致，改动开发账号配置时需留意。

### 群组隔离与异步流水线
- 文档、切片与向量/关键词检索均按 `groupId` 过滤，新增检索或查询逻辑必须保留群组隔离。
- 上传完成后发布 `DocumentIngestionRequestedEvent`，由 `DocumentIngestionAsyncListener` 在事务提交后（`@TransactionalEventListener(AFTER_COMMIT)`）经 `@Async` 异步触发 ETL；`DocumentIngestionAsyncService` 用 `@Retryable` + `@Recover` 处理失败兜底。切片参数见 `ingestion.chunking.*`（target 240 / max 320 / overlap 32 tokens），向量维度 512，PGvector 使用 HNSW + cosine_distance，ES 索引名 `dd_rag_document_chunks`。
- 前端 `vite.config.ts` 对 `text/event-stream` 响应禁用了代理缓冲；后端 SSE 逐字推送依赖该配置，调整代理时勿破坏。

## 测试现状

`Argus-backend/src/test/` 下仅有 `QaControllerTest.java`，且全部内容已被注释（曾影响应用启动）。当前无有效自动化单元测试，改动核心逻辑后需手工验证编译与接口行为。

## 深入阅读

- `README.md`：产品架构、技术栈、快速开始、API 概览
- `docs/V1.0-项目文档.md` ~ `docs/V4.0-项目文档.md`：认证与群组、文档与 ETL、RAG 问答、AI 助手
- `docs/V2.0-设计决策.md` ~ `docs/V4.0-设计决策.md`：关键架构取舍
- `docs/assistant-module-guide.md`、`docs/启动流程与配置加载说明.md`、`docs/系统后续改造升级计划.md`
