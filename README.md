# 独角数卡 Next（Dujiao-Next）

> 本仓库是 [`dujiao-next/dujiao-next`](https://github.com/dujiao-next/dujiao-next) 的个人公开派生仓库（fork），**不是官方仓库**。项目代码、名称与版权归 Dujiao-Next 团队及原贡献者所有。

## 项目简介

独角数卡 Next（Dujiao-Next）是一套面向数字商品和虚拟商品的自动售货系统，包含 Go 后端、用户商城前台和管理后台。适合搭建卡密、账号、会员、兑换码等数字商品的在线销售与自动交付。

原版独角数卡（[`assimon/dujiaoka`](https://github.com/assimon/dujiaoka)）已经停止维护，官方将后续版本迁移到 Dujiao-Next。本仓库以 Dujiao-Next 官方最新代码为基线，便于个人部署、学习和二次开发。

### 主要能力

- 商品、分类、卡密库存与自动发货
- 订单、支付、购物车、优惠券与会员等级
- 分销、代理、钱包、礼品卡、采购与对账
- 管理后台 RBAC 权限、TOTP 双因素认证
- 简体中文、繁体中文、英文三语界面
- 两套商城前台模板：`classic`、`vault`
- SQLite / PostgreSQL 数据库，Redis 异步队列可选
- Telegram、通知、报表、站点地图等配套模块

## 技术栈

| 层级 | 技术 |
| --- | --- |
| 后端 | Go 1.26 · Gin · GORM · SQLite / PostgreSQL |
| 认证 | JWT（管理端/用户端分离）· Casbin RBAC · TOTP 2FA |
| 异步 | asynq + Redis（可选，无 Redis 也可运行） |
| 配置 | Viper（`config.yml`） |
| 前端 | Vue 3 · Vite · TypeScript · Tailwind CSS v4 · pnpm 10 |
| 管理端 UI | shadcn-vue / reka-ui |

## 目录结构

```text
.
├── cmd/server/               # 程序入口，含 admin 运维子命令
├── internal/
│   ├── app/                  # 应用装配、HTTP 路由、后台任务
│   ├── bootstrap/            # 各业务模块依赖注入
│   ├── modules/              # 35 个业务模块（商品、订单、支付等）
│   ├── workflows/            # 跨模块用例
│   ├── platform/             # 数据库、HTTP 等基础设施
│   ├── shared/               # 无业务依赖的通用组件
│   ├── authz/                # Casbin RBAC 策略与内置角色
│   ├── web/                  # 前端 SPA 嵌入与挂载
│   └── architecture/         # 架构分层守卫测试
├── frontend/
│   ├── admin/                # 管理后台 SPA，开发端口 5174
│   └── user/                 # 用户商城 SPA，开发端口 5173
├── config.yml.example
├── Dockerfile
└── .goreleaser.yaml
```

首次启动会创建 `db/`（SQLite 数据）、`uploads/`（上传文件）和 `logs/`（日志）目录。

## 快速部署

### 官方一键安装（Ubuntu / Debian）

```bash
curl -fsSL https://raw.githubusercontent.com/dujiao-next/dujiao-next/main/scripts/dujiao-next-manager.sh \
  -o /tmp/dujiao-next-manager.sh
sudo bash /tmp/dujiao-next-manager.sh install
```

安装完成后可用 `sudo dujiao-next-manager` 打开管理菜单，执行 `status`、`logs app`、`restart`、`configure-domain`、`renew-cert` 等命令。

### Docker

```bash
docker run -d -p 8080:8080 \
  -v "$PWD/config.yml:/app/config.yml:ro" \
  dujiaonext/dujiao-next:latest
```

### 手动运行

从 [Releases](https://github.com/dujiao-next/dujiao-next/releases) 下载最新二进制包，解压后：

```bash
cp config.yml.example config.yml
# 修改 config.yml：至少设置 jwt.secret、user_jwt.secret、web.admin_path
./dujiao-next
```

完整部署文档：<https://dujiao-next.com/deploy/>

### 本地开发

```bash
go mod tidy && go run ./cmd/server          # :8080，仅 API

cd frontend/user  && pnpm install && pnpm run dev   # :5173
cd frontend/admin && pnpm install && pnpm run dev   # :5174
```

## 构建与测试

```bash
# 后端构建
go build ./cmd/server

# 后端完整测试
go test ./...

# 架构分层检查
go test ./internal/architecture/...

# 前端构建（含 vue-tsc 类型检查）
cd frontend/user  && pnpm install --frozen-lockfile && pnpm run build
cd frontend/admin && pnpm install --frozen-lockfile && pnpm run build
```

构建完整全栈二进制时，需要先构建两个前端，再复制到 `internal/web/dist/{admin,user}`，最后执行：

```bash
go build -tags release,fullstack -o dujiao-next ./cmd/server
```

健康检查接口：`GET /health`

## 本次仓库初始化与修改说明

本仓库于 **2026-11-29** 从官方 [`dujiao-next/dujiao-next`](https://github.com/dujiao-next/dujiao-next) 创建公开派生仓库，基线为：

- 官方 `main` 分支最新提交：`f7b4354f121bae4f265724c687042ebea1a5934a`
- 对应版本标签：`v1.6.1`
- 合并检查：将官方 `main` 合并到本地同步分支 `sync/upstream-2026-11-29`，结果为 `Already up to date.`，无冲突

### 具体修改

| 范围 | 修改内容 |
| --- | --- |
| `README.md` | 重写为中文说明，增加项目简介、主要能力、技术栈、目录结构、部署与开发步骤、本次修改记录和测试结果 |
| `README.md` 上游赞助区块 | 已移除，保持个人派生仓库 README 简洁；赞助信息可在上游仓库查看 |
| 业务代码 | **未修改** |
| 配置文件 / 数据库结构 | **未修改** |
| 依赖与构建脚本 | **未修改** |
| 前端构建产物 / 依赖目录 | 未提交，仍由 `.gitignore` 排除 |

### 测试记录

| 测试项 | 结果 |
| --- | --- |
| `git merge upstream/main` | 通过，`Already up to date.`，无冲突 |
| `go build ./cmd/server` | 通过，退出码 0 |
| `go test ./...` | 通过，退出码 0 |
| `frontend/user`：`pnpm install --frozen-lockfile && pnpm run build` | 通过，退出码 0 |
| `frontend/admin`：`pnpm install --frozen-lockfile && pnpm run build` | 通过，退出码 0 |

> 测试环境：Linux、Go 1.23（通过 `GOTOOLCHAIN=auto` 使用项目要求的 Go 1.26 工具链）、Node.js 22.23.4、pnpm 11.7.0。

### 后续同步上游

```bash
git remote add upstream https://github.com/dujiao-next/dujiao-next.git
git fetch upstream
git merge upstream/main
```

合并后重新执行后端测试和两个前端构建，确认无冲突、无类型错误后再部署。

## 安全与部署提醒

- 不要提交 `config.yml`、数据库文件、上传文件、日志和任何密钥。
- 首次部署必须替换 `jwt.secret`、`user_jwt.secret`，并修改默认后台路径 `web.admin_path`。
- 生产环境建议使用 HTTPS、独立数据库备份和最小权限的系统账号。
- 升级前先备份 `db/`、`uploads/` 与 `config.yml`。

## 许可证

本项目沿用上游 **GPL-3.0** 许可证，详见 [LICENSE](LICENSE)。二次开发、分发和部署时请遵守许可证条款，并保留原作者版权声明。

## 相关链接

- 上游仓库：<https://github.com/dujiao-next/dujiao-next>
- 官方文档：<https://dujiao-next.com>
- 官方部署指南：<https://dujiao-next.com/deploy/>
