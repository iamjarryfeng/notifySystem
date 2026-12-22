# notifySystem

基于 Go 的事件驱动通知平台：通过 HTTP 接收业务事件，使用 PostgreSQL 持久化、Redis 队列异步处理，并将事件可靠地分发为邮件和 Webhook 通知。

<p align="center">
  <a href="https://github.com/iamjarryfeng/notifySystem/stargazers">
    <img alt="GitHub Stars" src="https://img.shields.io/github/stars/iamjarryfeng/notifySystem?style=flat-square">
  </a>
  <a href="https://github.com/iamjarryfeng/notifySystem/network/members">
    <img alt="GitHub Forks" src="https://img.shields.io/github/forks/iamjarryfeng/notifySystem?style=flat-square">
  </a>
  <a href="https://github.com/iamjarryfeng/notifySystem/blob/main/LICENSE">
    <img alt="License" src="https://img.shields.io/github/license/iamjarryfeng/notifySystem?style=flat-square">
  </a>
  <img alt="Go" src="https://img.shields.io/badge/Go-1.25-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white">
  <img alt="Docker Compose" src="https://img.shields.io/badge/Docker_Compose-ready-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

> [!NOTE]
> 本项目是一个面向生产实践的开源参考实现：包含完整的架构分层、幂等、重试、故障恢复、请求追踪与测试体系。默认的 email 和 webhook dispatcher 仅记录日志，接入真实流量前请替换为实际供应商实现，详见[扩展指南](#扩展指南)。

## 目录

- [为什么选择 notifySystem](#为什么选择-notifysystem)
- [系统架构](#系统架构)
- [快速开始](#快速开始)
- [使用示例](#使用示例)
- [默认路由](#默认路由)
- [HTTP API](#http-api)
- [配置](#配置)
- [可观测性与运维](#可观测性与运维)
- [测试](#测试)
- [扩展指南](#扩展指南)
- [项目结构](#项目结构)
- [Roadmap](#roadmap)
- [贡献](#贡献)
- [许可证](#许可证)

## 为什么选择 notifySystem

- **快速接入，不阻塞业务。** `POST /events` 完成校验、持久化和入队后立即返回 `202 Accepted`，通知投递在后台异步完成。
- **持久化优先，具备故障恢复能力。** 事件先写入 PostgreSQL，再进入 Redis 队列。reconciler 每 30 秒重新入队超过 1 分钟仍处于 `pending` 的事件，弥补数据库写入与队列入队之间的间隙。
- **端到端幂等。** 客户端可指定事件 UUID，重复提交返回 `409 Conflict`；通知按 `(event_id, channel)` 唯一约束去重，重复请求不会产生重复邮件或 Webhook。
- **可预期的重试策略。** worker 区分永久性与临时性错误：4xx 不重试，5xx 和网络错误使用指数退避；渠道 dispatcher 使用带抖动的指数退避。
- **全链路请求追踪。** `X-Request-ID` 贯穿 HTTP、PostgreSQL、Redis、worker 和下游服务调用，便于日志关联与问题排查。
- **开箱即用的运维能力。** JSON 结构化日志、`/health` 存活探针、`/ready` 依赖就绪探针、优雅退出和一键 Docker Compose。
- **清晰的可扩展架构。** handler / service / repository 分层，声明式渠道路由，`Dispatcher` 抽象与可测试设计让新增事件类型或通知渠道成本很低。

## 系统架构

项目由两个独立部署、独立构建的 Go 微服务组成：

- **`event_processor`**（默认端口 `8080`）：接收事件，持久化到 PostgreSQL，写入 Redis 队列，并由后台 worker 异步处理和转发。
- **`notification_service`**（默认端口 `8081`）：接收已处理事件，解析通知渠道，执行投递并记录结果。

```mermaid
flowchart LR
    Client["客户端"] -->|"POST /events"| Ingest["event_processor"]
    Ingest -->|"INSERT pending"| DB[("PostgreSQL")]
    Ingest -->|"LPUSH event_id"| Queue[("Redis queue")]
    Worker["Worker"] -->|"BLPOP event_id"| Queue
    Worker -->|"load event + request_id"| DB
    Worker -->|"POST /notifications"| Notify["notification_service"]
    Notify -->|"INSERT pending"| DB
    Notify --> Email["email dispatcher"]
    Notify --> Webhook["webhook dispatcher"]
    Notify -->|"UPDATE sent / failed"| DB
    Reconciler["Reconciler"] -.->|"re-enqueue stale pending"| Queue
```

### 处理流程

1. 客户端向 `event_processor` 提交事件。服务校验请求后将事件以 `pending` 状态写入 PostgreSQL，把事件 ID 推入 Redis 队列，返回 `202 Accepted`。
2. 后台 worker 从 Redis 取出事件 ID，从 PostgreSQL 加载完整事件，并携带原始 `X-Request-ID` 调用 `notification_service`。
3. `notification_service` 根据事件类型解析通知路由，先在一个事务中持久化所有 `pending` 通知记录，再逐个渠道投递，最后将状态更新为 `sent` 或 `failed`。
4. event_processor 的 reconciler 周期性扫描长期处于 `pending` 的事件并重新入队，降低 PostgreSQL 与 Redis 双写间隙导致的事件丢失风险。

### 状态模型

| 资源 | 状态 | 说明 |
|------|------|------|
| Event | `pending` → `processed` / `failed` | `processed` 表示已成功转发至通知服务；`failed` 表示重试耗尽或被下游永久拒绝 |
| Notification | `pending` → `sent` / `failed` | 先落库再投递，即使后续状态更新失败也能追踪真实副作用 |

## 快速开始

### 前置条件

- Docker 与 Docker Compose

### 启动完整服务栈

```bash
git clone https://github.com/iamjarryfeng/notifySystem.git
cd notifySystem
docker compose up --build -d
```

等待服务就绪：

```bash
curl -s http://localhost:8080/ready
curl -s http://localhost:8081/ready
# 均返回 {"status":"ready"}
```

停止服务：

```bash
docker compose down
```

### 不使用 Docker 运行

前置条件：Go 1.25+、PostgreSQL 16、Redis 7，且两个服务需要在各自目录下启动（迁移文件 `migrations/` 按当前工作目录加载）。

```bash
# 1. 启动依赖组件
docker compose up postgres redis -d

# 2. 终端 1：启动 event_processor
cd event_processor
DATABASE_URL="postgres://notify:notify@localhost:5432/notify?sslmode=disable" \
REDIS_URL="redis://localhost:6379/0" \
NOTIFICATION_SERVICE_URL="http://localhost:8081" \
go run ./main.go

# 3. 终端 2：启动 notification_service
cd notification_service
DATABASE_URL="postgres://notify:notify@localhost:5432/notify?sslmode=disable" \
go run ./main.go
```

数据库迁移会在服务启动时自动执行。

## 使用示例

### 1. 提交事件

```bash
curl -s -X POST http://localhost:8080/events \
  -H "Content-Type: application/json" \
  -H "X-Request-ID: demo-request-001" \
  -d '{
    "id": "11111111-1111-4111-8111-111111111111",
    "type": "user.registered",
    "payload": {
      "email": "user@example.com"
    }
  }'
```

响应 `202 Accepted`：

```json
{
  "id": "11111111-1111-4111-8111-111111111111",
  "request_id": "demo-request-001",
  "type": "user.registered",
  "payload": {
    "email": "user@example.com"
  },
  "status": "pending",
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-01-01T00:00:00Z"
}
```

说明：

- `id` 可选；不传时由 PostgreSQL 自动生成 UUID。传入非法 UUID 返回 `400 Bad Request`。
- 重复提交相同 `id` 返回 `409 Conflict`。
- 未传 `X-Request-ID` 时服务会自动生成，并通过响应头返回。

### 2. 查询处理结果

```bash
curl -s http://localhost:8080/events/11111111-1111-4111-8111-111111111111
curl -s "http://localhost:8081/notifications?event_id=11111111-1111-4111-8111-111111111111"
```

事件处理完成后 `status` 变为 `processed`，对应通知记录的 `status` 为 `sent`。

### 3. 直接调用通知服务

`notification_service` 也可以独立接收通知请求：

```bash
curl -s -X POST http://localhost:8081/notifications \
  -H "Content-Type: application/json" \
  -d '{
    "event_id": "22222222-2222-4222-8222-222222222222",
    "event_type": "order.completed",
    "payload": {
      "email": "user@example.com",
      "webhook_url": "https://example.com/hooks/orders"
    }
  }'
```

响应 `201 Created`：

```json
{
  "notifications": [
    {
      "id": "…",
      "event_id": "22222222-2222-4222-8222-222222222222",
      "channel": "email",
      "recipient": "user@example.com",
      "message": "Your order has been completed.",
      "status": "sent",
      "sent_at": "2026-01-01T00:00:01Z",
      "created_at": "2026-01-01T00:00:00Z"
    }
  ]
}
```

重复提交同一 `(event_id, channel)` 会跳过投递并返回已存在的通知记录。

## 默认路由

| 事件类型 | 通知渠道 | 必需的 payload 字段 |
|----------|----------|---------------------|
| `user.registered` | email | `email` |
| `order.completed` | email + webhook | `email`、`webhook_url` |
| `payment.failed` | email | `email` |
| 其他事件（默认） | webhook | `webhook_url` |

路由在 `notification_service/internal/service/router.go` 中以声明式方式定义。payload 缺少路由所需的收件人字段时，请求返回 `400 Bad Request`。

## HTTP API

所有错误响应统一为 `{"error": "..."}` 格式。

### event_processor

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/events` | 接收并入队事件，成功返回 `202 Accepted` |
| `GET` | `/events/:id` | 按 ID 查询事件 |
| `GET` | `/events` | 分页查询事件，支持 `status`、`limit`、`offset` |
| `GET` | `/health` | 存活探针 |
| `GET` | `/ready` | 检查 PostgreSQL 与 Redis 是否就绪 |

`POST /events` 状态码：`202` 已接受、`400` 请求体或字段非法、`409` 事件 ID 已存在、`503` 事件已持久化但入队失败、`500` 内部错误。

### notification_service

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/notifications` | 发送通知或按幂等规则去重，成功返回 `201 Created` |
| `GET` | `/notifications/:id` | 按 ID 查询通知 |
| `GET` | `/notifications` | 分页查询通知，支持 `event_id`、`status`、`limit`、`offset` |
| `GET` | `/health` | 存活探针 |
| `GET` | `/ready` | 检查 PostgreSQL 是否就绪 |

`POST /notifications` 状态码：`201` 已处理、`400` 请求字段非法或缺少收件人、`422` 无法解析任何路由、`500` 内部错误。

### 分页与列表

- 列表接口默认 `limit=20`，最大 `100`；超过上限或传入非正整数、负数 `offset` 返回 `400 Bad Request`。
- 列表响应分别为 `{"events": [...]}` 与 `{"notifications": [...]}`。
- 列表按 `created_at` 倒序返回。

## 配置

两个服务均通过环境变量配置。

| 变量 | 服务 | 默认值 | 说明 |
|------|------|--------|------|
| `DATABASE_URL` | 两个服务 | 必填 | PostgreSQL 连接串 |
| `REDIS_URL` | event_processor | 必填 | Redis 连接串 |
| `NOTIFICATION_SERVICE_URL` | event_processor | 必填 | 下游通知服务地址（需为 http/https URL） |
| `PORT` | 两个服务 | `8080` / `8081` | HTTP 监听端口 |
| `MAX_RETRIES` | event_processor | `3` | worker 调用通知服务的重试次数（不含首次请求） |
| `RETRY_BASE_DELAY_MS` | event_processor | `1000` | worker 指数退避的基础延迟，单位毫秒 |
| `DISPATCH_MAX_RETRIES` | notification_service | `3` | 每个 dispatcher 的重试次数（不含首次投递） |
| `DISPATCH_RETRY_BASE_DELAY_MS` | notification_service | `1000` | dispatcher 带抖动指数退避的基础延迟，单位毫秒 |

## 可观测性与运维

- **结构化日志**：两个服务输出 JSON 日志，HTTP 请求日志包含 `method`、`path`、`status`、`latency_ms`、`request_id`、`client_ip`。
- **请求追踪**：客户端可传入 `X-Request-ID`；服务会将其持久化到事件记录，并在 worker 调用通知服务时通过同名请求头透传。
- **健康检查**：`/health` 用于存活探针；`/ready` 在依赖不可用时返回 `503 Service Unavailable` 及不可用依赖名称。
- **重试策略**：
  - event_processor worker 对 5xx 与网络错误按 `RETRY_BASE_DELAY_MS × 2^(n-1)` 退避重试，对 4xx 视为永久失败不重试；重试耗尽后事件标记为 `failed`。
  - notification_service dispatcher 对投递错误进行带抖动的指数退避重试；最终失败时通知标记为 `failed`。
- **优雅退出**：服务监听 `SIGINT` / `SIGTERM`，停止接收新请求并等待在途操作完成。

## 测试

```bash
make build         # 构建两个服务
make vet           # 运行 go vet
make test-internal # 仅运行各服务 internal 包单元测试
make test          # 运行全部测试（依赖不可用的集成测试自动跳过）
make test-ci       # 强制运行集成测试，依赖缺失时失败
make compose-up    # 构建并启动完整 Docker Compose 服务栈
make compose-down  # 停止并移除服务栈
```

测试覆盖：

- 表驱动单元测试：配置加载、HTTP handler、service 层、路由解析、重试 decorator、worker 与 reconciler。
- 集成测试：`event_processor` 端到端流程（HTTP 接入、PostgreSQL、Redis、worker、下游转发）；`notification_service` 基于 `embedded-postgres` 与 `testcontainers-go` 的真实 HTTP + PostgreSQL 流程。
- 集成测试在本地依赖不可用时自动跳过；设置 `RUN_INTEGRATION=1` 或运行 `make test-ci` 可强制要求依赖存在。

## 扩展指南

### 接入真实通知供应商

默认的 `EmailDispatcher` 与 `WebhookDispatcher` 只记录发送日志。实现 `channels.Dispatcher` 接口即可替换：

```go
type Dispatcher interface {
    Send(ctx context.Context, recipient, message string) error
    Name() string
}
```

在 `notification_service/main.go` 中替换 `baseDispatchers` 中的实现。所有 dispatcher 会自动被 `RetryingDispatcher` 包装，无需重复实现重试逻辑。

### 新增事件路由

在 `notification_service/internal/service/router.go` 的 `NewRouter` 中注册事件类型对应的渠道、收件人提取函数与消息模板即可。若引入新的渠道名称，请同步新增迁移以更新 `notifications.channel` 的 `CHECK` 约束。

## 项目结构

```text
.
├── event_processor/            # 事件接入、队列、处理与转发服务
│   ├── internal/
│   │   ├── config/             # 环境变量配置
│   │   ├── db/                 # 启动时自动迁移
│   │   ├── handlers/           # HTTP handler
│   │   ├── middleware/         # Request ID 与结构化日志
│   │   ├── models/             # 领域模型
│   │   ├── repository/         # PostgreSQL 数据访问
│   │   ├── service/            # 业务逻辑
│   │   └── worker/             # 队列消费、重试与 reconciler
│   ├── migrations/             # SQL 迁移
│   ├── Dockerfile
│   └── main.go
├── notification_service/       # 渠道路由与通知投递服务
│   ├── internal/
│   │   ├── channels/           # Dispatcher 接口、重试装饰器与渠道实现
│   │   ├── config/
│   │   ├── db/
│   │   ├── handlers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── repository/
│   │   └── service/            # 通知服务与声明式路由
│   ├── migrations/
│   ├── Dockerfile
│   └── main.go
├── docker-compose.yml          # 本地开发环境
├── Makefile                    # 构建、测试与 Compose 命令
├── CONTRIBUTING.md             # 贡献指南
├── SECURITY.md                 # 安全策略
├── SOLUTION.md                 # 设计决策、取舍与验证说明
├── CLAUDE.md                   # 开发协作说明
└── LICENSE                     # MIT 许可证
```

## Roadmap

- [ ] 在现有 `Dispatcher` 接口后接入真实 SMTP 与 HTTP Webhook 供应商
- [ ] 增加死信队列与失败事件重放
- [ ] 增加 Prometheus 指标与 OpenTelemetry tracing
- [ ] 引入 transactional outbox 获得更强的持久化一致性
- [ ] 增加 API 鉴权与微服务间认证
- [ ] 列表接口补充 `total`、`next_offset` 等分页元数据

欢迎围绕以上方向提交 Pull Request，也欢迎在 Issue 中提出新的想法。

## 贡献

贡献流程、开发约定与测试要求请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按照 [SECURITY.md](SECURITY.md) 的方式私下报告，不要直接公开 Issue。

## 更多文档

- [SOLUTION.md](SOLUTION.md)：架构设计决策、关键取舍与验证记录。
- [CLAUDE.md](CLAUDE.md)：面向开发者的协作与项目说明。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
