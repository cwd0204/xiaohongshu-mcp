# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目简介

xiaohongshu-mcp 是一个为小红书（xiaohongshu.com）提供 MCP（Model Context Protocol）能力的 Go 服务。通过 go-rod 驱动无头 Chrome 进行浏览器自动化，对外同时暴露 **HTTP REST API** 和 **MCP Streamable HTTP** 两套接口，让 AI 客户端（Claude Code、Cursor、Cline、Gemini CLI 等）能直接发布图文/视频、搜索、获取详情、点赞收藏、评论等。

## 常用命令

### 构建与运行

```bash
# 启动 MCP 服务（默认无头模式，监听 :18060/mcp）
go run .

# 非无头模式（弹出浏览器窗口，便于调试）
go run . -headless=false

# 指定端口或浏览器二进制
go run . -port=:18060 -bin=/path/to/chrome

# 通过环境变量设置代理（支持 HTTP/HTTPS/SOCKS5）
XHS_PROXY=http://user:pass@proxy:port go run .

# 指定 Chrome 路径（等价于 -bin）
ROD_BROWSER_BIN=/usr/bin/google-chrome go run .
```

### 登录工具（独立二进制）

```bash
# 首次必须运行，会弹出浏览器扫码登录，cookies 保存到本地
go run cmd/login/main.go
```

### 跨平台编译

```bash
# 主程序
CGO_ENABLED=0 GOOS=darwin GOARCH=arm64 go build -o xiaohongshu-mcp-darwin-arm64 .
# 登录工具
CGO_ENABLED=0 GOOS=darwin GOARCH=arm64 go build -o xiaohongshu-login-darwin-arm64 ./cmd/login
```

### 测试

```bash
# 全部测试（注意：xiaohongshu/ 包内的集成测试默认 t.Skip，需要登录态和真实浏览器）
go test ./...

# 单个包
go test ./pkg/xhsutil/

# 单个用例（先去掉对应 *_test.go 中的 t.Skip）
go test ./xiaohongshu/ -run TestGetFeedsList -v
```

### 代码格式化（提交前必须）

```bash
gofmt -w .
go vet ./...
```

### 验证 MCP 服务

```bash
# Inspector
npx @modelcontextprotocol/inspector
# 然后在 UI 里连接 http://localhost:18060/mcp

# 健康检查
curl http://localhost:18060/health
```

## 架构概览

### 顶层包（main 包）

main 包同时承载 HTTP 和 MCP 两套入口，二者共享同一个业务层：

- `main.go` — 解析 flag，初始化 `configs`，创建 `XiaohongshuService` 和 `AppServer`。
- `app_server.go` — `AppServer` 聚合 `XiaohongshuService`、`mcp.Server`、`gin.Engine`、`http.Server`，统一启动与优雅关闭。
- `routes.go` — Gin 路由：`/mcp[/*path]` 走 MCP Streamable HTTP，`/api/v1/*` 走 REST。
- `service.go` — `XiaohongshuService` 是核心业务层，**唯一持有浏览器生命周期**（每个方法都 `newBrowser()` → `defer Close()`）。所有对外能力都在这里方法化。
- `handlers_api.go` — Gin REST handler，薄包装调用 service。
- `mcp_server.go` — 注册 13 个 MCP 工具到官方 `modelcontextprotocol/go-sdk`，每个工具用 `withPanicRecovery` 包一层 panic 兜底。
- `mcp_handlers.go` — MCP 工具 handler，把参数转成 service 调用，再把结果转成 `MCPToolResult`。
- `types.go` — HTTP/MCP 共享的请求/响应 DTO。
- `middleware.go` — CORS + recovery。

### 业务实现包 `xiaohongshu/`

每个能力一个 Action 结构体，都接受一个 `*rod.Page`，对外暴露 `New<Xxx>Action(page)` + 业务方法：

- `login.go` — 登录、二维码、状态检查
- `publish.go` / `publish_video.go` — 图文/视频发布主流程（含定时、可见范围、商品绑定、原创声明）
- `feeds.go` / `search.go` — 推荐 feed 列表、关键词搜索（带筛选器）
- `feed_detail.go` — 详情页 + 评论加载（支持配置滚动速度、子评论展开、上限）
- `comment_feed.go` — 发表评论、回复评论
- `like_favorite.go` — 点赞/取消、收藏/取消（智能检测当前状态）
- `user_profile.go` — 他人主页 + 当前登录用户主页（侧边栏导航）
- `navigate.go` — 导航到 explore / profile 的复用动作
- `types.go` — 内部领域对象（Feed、NoteCard、Comment、UserBasicInfo 等）

### 共用基础设施

- `browser/` — `NewBrowser(headless, opts...)` 包装 `xpzouying/headless_browser`，启动时自动加载 cookies、注入代理、隐藏代理凭据日志。
- `cookies/` — cookies 文件读写，路径策略：`/tmp/cookies.json`（向后兼容）→ `$COOKIES_PATH` → `./cookies.json`。
- `configs/` — 全局可变状态（headless 开关、Chrome bin 路径、写死的 Username `xiaohongshu-mcp`）。
- `pkg/downloader/` — 图片处理器：HTTP/HTTPS URL 下载到本地 + 本地路径校验。
- `pkg/xhsutil/` — 工具函数（如 `CalcTitleLength` 计算小红书标题长度）。
- `errors/` — 错误类型定义。

### 关键约束（小红书业务规则，已在代码里硬编码校验）

- 标题最长 20 个字（`xhsutil.CalcTitleLength`）
- 定时发布时间：1 小时～14 天内（ISO8601）
- 视频仅支持本地绝对路径，图文支持 URL 或本地路径（推荐本地）
- 同账号不能在多个网页端同时登录

### MCP 工具命名（共 13 个）

`check_login_status` / `get_login_qrcode` / `delete_cookies` / `publish_content` / `publish_with_video` / `list_feeds` / `search_feeds` / `get_feed_detail` / `post_comment_to_feed` / `reply_comment_in_feed` / `like_feed` / `favorite_feed` / `user_profile`

## 本地开发规范

- 每次修改完后需要帮我格式化 Go 源码文件（`gofmt -w .`）。
- 测试过程中产生的脚本和 build 中间文件，如果没有必要则删除。
- 所有的 feature 变更都要使用分支进行开发。
- **在我未同意之前，不能 push 到远程**。流程是：1. 本地 review；2. 远程 PR review。
- 不要过度设计，保持代码的简洁和易读。
- 注释使用中文，专业名词可以用英文，简洁明了。

## PR Review 重点

- **重点：禁止大量 JS 注入**。本项目用 go-rod 做浏览器自动化，PR 中如果出现大量 `MustEval` / `Page.Evaluate` 注入 JS 的行为，要先检查是否必要。**能用 go-rod 原生 API（`MustElement`、`MustClick`、`MustInput` 等）替代的，必须替代**，否则评论要求改用 go-rod。详见 `CONTRIBUTING.md`。
- 一个 PR 只做一件事（一个 feature 或一个 fix）。
- AI 生成的代码也必须本地运行验证过。
