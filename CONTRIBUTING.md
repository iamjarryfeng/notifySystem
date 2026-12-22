# 贡献指南

感谢你愿意为 notifySystem 做出贡献。无论是修复 Bug、改进文档、补充测试还是提出新功能建议，都非常欢迎。

## 开始之前

- 提交较大改动前，建议先在 Issue 中描述问题或方案，避免重复工作。
- 安全相关问题请**不要**公开提交 Issue，请查阅 [SECURITY.md](SECURITY.md)。
- 参与本项目即表示你同意遵守基本的技术交流礼仪：对事不对人，尊重不同观点。

## 本地开发环境

前置条件：Go 1.25+、Docker 与 Docker Compose。

```bash
# 启动 PostgreSQL 与 Redis
docker compose up postgres redis -d

# 构建与静态检查
make build
make vet

# 运行测试
make test-internal   # 单元测试
make test            # 全部测试（依赖不可用时集成测试自动跳过）
make test-ci         # 强制要求集成测试依赖可用
```

各服务的启动方式与配置项请参阅 [README.md](README.md)。

## 提交改动

1. Fork 本仓库并从 `main` 创建功能分支：

   ```bash
   git checkout -b feat/short-description
   ```

2. 保持改动小而聚焦，一个 PR 解决一个问题。
3. 为行为变更补充或更新测试。
4. 提交前确保 `make vet` 与 `make test` 通过。
5. 使用清晰的提交信息，例如 `feat: add slack dispatcher`、`fix: retry 5xx responses`。
6. 发起 Pull Request，说明改动内容、动机与验证方式；若关联 Issue，请注明 `Closes #<id>`。

## 代码约定

- 遵循 Go 社区惯用风格，提交前运行 `gofmt` 与 `go vet`。
- 保持 handler 层轻薄，业务逻辑放在 `service` 层，数据访问放在 `repository` 层。
- 新增或修改行为时同步更新 README、SOLUTION.md 等相关文档。
- 不要提交密钥、真实凭证或本地环境文件。

## 新增通知渠道或事件类型

- 新渠道：实现 `notification_service/internal/channels.Dispatcher`，在 `notification_service/main.go` 中注册，并新增数据库迁移以更新 `notifications.channel` 的 `CHECK` 约束。
- 新事件类型：在 `notification_service/internal/service/router.go` 的 `NewRouter` 中声明路由，并补充路由与服务层测试。

## 报告问题

提交 Issue 时请尽量包含：

- 问题现象与期望行为
- 复现步骤或最小示例
- 日志、错误信息与 Request ID（如有）
- 运行环境（Go 版本、操作系统、Docker 版本等）
