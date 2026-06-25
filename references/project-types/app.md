# App 类型项目模板

当项目被判定为应用（Application，一个可运行的服务或应用，而非库）时，加载本模板。App 类项目的核心特征是：有明确的入口、有部署形态、依赖外部资源（数据库/缓存/队列等）、有运行时生命周期。写书时，重点要让读者能"跑起来、看懂流程、知道坑在哪"。

## app 扫描重点

扫描一个 app 类项目时，优先抓取以下信息，这些是后续章节的素材来源：

- **入口文件**：`main.go` / `app.py` / `index.ts` / `Main.java` / `package.json` 的 `main` 或 `module` 字段。从入口反推启动顺序（加载配置 → 连接依赖 → 注册路由 → 启动服务）。
- **可运行代码目录**：`app/`、`server/`、`cmd/`、`src/main/`、`internal/`。这些目录里是真正的业务与路由代码，不是库代码。
- **配置文件**：`config.yaml`、`config.toml`、`.env`、`.env.example`、`application.yml`、`settings.py`。配置项直接对应"运行时需要准备什么外部资源"。
- **部署清单**：`Dockerfile`、`docker-compose.yml`、`k8s/`、`helm/`、`deploy/`、`*.service.json`。从这里能看到生产环境的真实拓扑（几个副本、依赖哪些 sidecar、暴露哪些端口）。
- **API 路由定义**：REST 路由（`routes/`、`router.go`、`controllers/`）、GraphQL schema（`schema.graphql`、`resolvers/`）、RPC service 定义（`.proto`、`thrift`）。这是读者最关心的"这个服务对外提供什么能力"。
- **数据库 schema**：migrations 目录（`migrations/`、`db/migrate/`）、schema 文件（`schema.sql`、`prisma/schema.prisma`）、ORM 模型（`models/`、`entities/`）。从 schema 能讲清楚领域模型。
- **环境变量清单**：`.env.example` 或 README 中的 env 段落。把所有必需变量列出来，标注默认值和取值范围，是"环境准备"章节的骨架。
- **依赖声明**：`go.mod`、`requirements.txt`、`package.json`、`pom.xml`。用于判断技术栈和关键依赖（ORM 框架、Web 框架、任务队列等）。
- **测试入口**：`tests/`、`*_test.go`、`e2e/`。集成测试往往揭示如何启动一个完整服务实例，是写"使用指南"的捷径。

## 章节模板差异

App 类型在通用章节模板基础上有以下差异，写作时按此调整重点：

### 02 使用指南：环境准备 → 启动 → 配置 → 常用操作

对 app 而言，"能跑起来"是读者第一个目标。本章必须让读者在 30 分钟内本地跑通服务。

- **环境准备**：列出语言版本、运行时（Node 18+ / Python 3.10+ / Go 1.21+）、外部依赖（PostgreSQL / Redis / Kafka 等）的安装与版本要求。给出 Docker Compose 一键拉起依赖的方案，避免读者本地装一堆东西。
- **启动**：给出最小启动命令（`make dev` / `npm run dev` / `go run cmd/server`），说明 dev 模式与生产模式的区别。指出启动后如何自检（健康检查端点、日志输出、默认端口）。
- **配置**：把所有配置项分类说明——连接类（DB/缓存/队列）、行为类（超时/重试/限流）、特性开关（feature flag）。每项给默认值、取值范围、改了会影响什么。
- **常用操作**：如何创建一个用户、如何发起一次请求、如何查看日志、如何跑迁移、如何重置数据。用 curl / 命令行示例，不要只给代码。

### 03 架构：分层（API/业务/存储）+ 部署拓扑

App 的架构要同时讲清楚"代码分层"和"部署形态"。

- **代码分层**：API 层（路由、参数校验、鉴权）→ 业务层（service，领域逻辑）→ 存储层（repository / DAO，数据访问）。说明每层的职责边界、跨层调用规则（如禁止 controller 直接访问 DB）。
- **跨进程拓扑**：服务依赖哪些外部组件（DB、缓存、消息队列、搜索、对象存储），它们之间的调用方向和协议（HTTP / gRPC / TCP）。
- **部署拓扑**：生产环境几个实例、是否多机房、是否有 sidecar（服务网格）、入口是 Nginx 还是云 LB、是否有 CDN。给一张部署拓扑图。
- **关键设计决策**：为什么选这个 ORM、为什么用这个队列、为什么分这个层。讲取舍而不是堆砌。

### 04 核心流程：启动流程 + 一个典型请求的端到端流转

App 类项目最有价值的就是"流程图"，把动态行为讲清楚。

- **启动流程**：从 `main` 入口开始，按顺序讲：解析配置 → 连接 DB / 缓存 / 队列 → 加载 schema / 跑迁移 → 注册路由 / 中间件 → 启动 HTTP/gRPC server → 注册优雅关闭钩子。每一步可能失败的地方要标注。
- **典型请求流转**：选一个最有代表性的 API（如"创建订单"），从入口讲到出口：LB → middleware（鉴权、限流、日志）→ router → controller/handler → service → repository → DB → 返回。每一步标注代码位置和耗时大头。
- **异步与定时**：如果有后台 worker 或 cron，单独画一条流转线，说明触发方式、并发控制、失败重试。

## 典型坑与提醒

写 app 类项目时，以下坑必须提醒读者，否则读者会在生产环境踩雷：

- **Dev 模式 vs 生产模式配置差异巨大**：dev 常用 SQLite / 内存队列 / 关闭鉴权 / 开启 CORS / 热重载；生产用 PostgreSQL / Kafka / 强鉴权 / 反向代理。务必列出两套配置的差异表，并说明用生产配置跑 dev 会出什么问题（如迁移不可逆）。
- **数据库迁移与回滚**：说明迁移工具（Alembic / Flyway / golang-migrate / Prisma migrate）、如何应用（`migrate up`）、如何回滚（`migrate down 1`）、破坏性迁移（drop column）的注意事项、生产迁移的灰度策略（扩列 → 双写 → 切读 → 删旧列）。
- **外部服务依赖必须全部文档化**：缓存（Redis / Memcached）、消息队列（Kafka / RabbitMQ / NATS）、搜索（Elasticsearch / Meilisearch）、对象存储（S3 / MinIO）、邮件 / 短信 / 支付。每项给出用途、是否可选、降级策略。
- **日志聚合与监控**：日志写到哪里（stdout / 文件 / ELK / Loki）、日志格式（JSON / 文本）、日志级别策略；监控指标暴露在哪个端点（`/metrics` Prometheus）、关键指标（QPS / p99 延迟 / 错误率 / 连接数）、是否有 APM（OpenTelemetry / Jaeger）。
- **优雅关闭与连接排空**：服务收到 SIGTERM 后如何处理在途请求（停止收新请求 → 等待已收请求完成 → 关闭 DB 连接 → 退出）、超时强制退出的时长、K8s 的 `terminationGracePeriodSeconds` 要与之匹配。这是避免滚动更新时丢请求的关键。
- **密钥管理**：绝不能硬编码在代码或仓库里。说明用环境变量、`.env`（仅本地，必须 gitignore）、secret manager（Vault / AWS Secrets Manager / K8s Secret）。提醒不要把 secret 打进镜像，用运行时注入。
- **连接池配置**：DB 连接池大小、超时、空闲连接回收；HTTP client 连接复用；Redis 连接池。配置不当会导致雪崩或资源泄漏。
- **时区与时间处理**：统一用 UTC 存储、展示时转本地；定时任务时区配置；日志时间格式。混用会导致排查问题极其困难。

## 推荐的核心流程选题

"核心流程"章节建议从以下选题中挑选 3-5 个，每个用一个时序图 + 代码定位讲透：

- **服务启动与初始化**：config 加载 → 连接 DB/缓存/队列 → 加载或迁移 schema → 注册路由与中间件 → 启动 HTTP/gRPC server → 注册 graceful shutdown 钩子。重点讲启动顺序的依赖关系、每步失败的处理、启动耗时优化（预热连接池、懒加载）。
- **一个典型请求的端到端流转**：选一个写操作 API（有副作用、跨多层）。从 LB 进入 → middleware 链（鉴权 → 限流 → 请求日志 → 参数校验）→ router 匹配 → handler 解析参数 → service 执行业务（事务、调用其他 service）→ repository 访问 DB → 提交事务 → 序列化响应 → middleware 后置（响应日志、metrics 上报）。每一步标注代码文件、可能抛错的点、性能热点。
- **后台任务 / 定时任务**：调度器触发（cron 表达式 / 延迟队列）→ worker 拉取任务 → 幂等校验 → 执行业务 → 更新任务状态 → 失败重试与死信。重点讲并发控制（如何防止重复执行）、长任务的进度追踪、任务取消机制。
- **数据持久化路径**：service 发起写入 → repository 组装 SQL / ORM 调用 → 连接池获取连接 → 事务开启 → 执行 SQL → 提交或回滚 → 缓存失效 / 投递事件。讲清楚事务边界、隔离级别、批量写入优化、读写分离与分库分表（如有）。
- **错误与重试**：错误在哪里被捕获（handler / service / middleware）、错误码体系、对外的错误响应格式、内部错误的上报（Sentry / 日志）、可重试错误的策略（指数退避、抖动、最大次数）、熔断（circuit breaker）与降级、对外部依赖失败的兜底响应。
