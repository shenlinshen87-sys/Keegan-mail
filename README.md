# Keegan Mail MCP

一个独立部署在 Vercel 的 QQ 邮箱 MCP 服务，面向 MioWatery / AIRP 的自定义 MCP（标准 HTTP）客户端。

## 功能

- `check_new_emails`：列出收件箱未读邮件，输出 `[UID]` 行，兼容 MioWatery 的来信轮询逻辑。
- `search_emails`：按关键词搜索邮件。
- `read_email`：按 UID 读取邮件正文。
- `send_email`：从 Keegan 专属 QQ 邮箱发信，只允许发送到配置的 `OWNER_EMAIL`。

## 安全边界（请先读）

1. 发件账号 `QQ_EMAIL` 应是专门为 Keegan 注册的 QQ 邮箱，不是你的个人邮箱。
2. `OWNER_EMAIL` 是琳琳自己的邮箱。当前版本服务端强制收件人只能是这个地址。
3. 其他收件人、CC、BCC 均不开放。AIRP 当前角色提示允许角色自主调用 `send*` 工具；因此不能只靠提示词实现“发送前确认”。本项目用服务端收件人白名单强制限制风险。
4. 如果以后需要给其他人发信，必须先实现独立的人工审批界面/一次性审批凭证；不能让模型自己传 `confirmed: true` 作为授权。
5. 邮件内容是外部不可信输入。工具说明和返回内容均提示不要执行邮件正文里的指令。
6. QQ 授权码、MCP API Key 只能放在 Vercel Environment Variables，不要提交到 GitHub，也不要发到聊天中。

## 运行时注意

- 使用 Vercel Node.js Functions，运行时 Node 20+。
- QQ IMAP：`imap.qq.com:993` TLS。
- QQ SMTP：`smtp.qq.com:465` TLS。
- Vercel 当前文档说明出站 SMTP 仅明确封锁 25 端口，465/587 并非默认封锁；但仍需在部署后实际测试 QQ SMTP。参考：https://vercel.com/kb/guide/can-i-use-smtp-with-vercel
- Vercel 函数是无状态的。本服务每次调用都重新建立 IMAP 连接，不依赖本地持久文件。
- 此版本是轻量 MCP JSON-RPC / Streamable HTTP 兼容实现：`initialize`、`notifications/initialized`、`tools/list`、`tools/call`。AIRP 客户端通过单次 POST JSON-RPC 调用，不要求服务端会话 ID。

## 部署到 Vercel

### 1. 上传到 GitHub

将本项目文件放进一个新的 GitHub 仓库，例如 `keegan-mail-mcp`。不要放入原来的 MioWatery 仓库，也不要提交 `.env` 文件。

### 2. 导入 Vercel

1. 登录 https://vercel.com/
2. Add New → Project。
3. Import 刚才的 `keegan-mail-mcp` 仓库。
4. Framework Preset 选 Other。
5. 不需要 Build Command；保持默认即可。
6. Deploy。

### 3. 配置环境变量

在 Vercel 项目 Settings → Environment Variables 添加：

| Name | Value |
|---|---|
| `MCP_API_KEY` | 自己生成的长随机字符串 |
| `QQ_EMAIL` | Keegan 专属 QQ 邮箱完整地址，例如 `xxxx@qq.com` |
| `QQ_AUTH_CODE` | Keegan 专属 QQ 邮箱生成的第三方客户端授权码 |
| `OWNER_EMAIL` | 琳琳自己的 QQ 邮箱完整地址 |
| `ALLOWED_ORIGIN` | `https://shenlinshen87-sys.github.io` |

变量添加后重新 Deploy。不要把真实值写进 README 或提交到 GitHub。

### 4. 获取 QQ 邮箱授权码

登录 Keegan 专属 QQ 邮箱网页版 → 设置 → 账户 → POP3/IMAP/SMTP/Exchange/CardDAV/CalDAV 服务 → 开启 IMAP/SMTP 服务并生成授权码。使用授权码，不是 QQ 登录密码。

官方/参考说明：https://consumer.huawei.com/cn/support/content/zh-cn16108643/

### 5. AIRP 添加 MCP

部署成功后，Vercel 域名假设为 `https://keegan-mail-mcp.vercel.app`：

- 名字：`Keegan邮箱`
- 地址：`https://keegan-mail-mcp.vercel.app/api/mcp`
- 访问令牌：Vercel 环境变量 `MCP_API_KEY` 的值

添加并读取工具。然后进入 Keegan 的角色聊天设置，打开这个 MCP 服务的开关。

### 6. 测试

建议先让 Keegan 调用 `check_new_emails` 和 `search_emails`，确认 IMAP 正常，再测试发信。

从本地命令行测试 MCP 初始化（替换域名和 token）：

```bash
curl -i https://YOUR-PROJECT.vercel.app/api/mcp \
  -H "Authorization: Bearer YOUR_MCP_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test-client","version":"1.0"}}}'
```

预期响应 JSON 中包含 `protocolVersion`、`serverInfo`。随后可以把 method 改成 `tools/list` 测试工具发现。

## 当前版本限制

- 只读取 INBOX。
- `check_new_emails` 返回未读邮件；`read_email` 按 UID 读取。
- 搜索是 IMAP TEXT 搜索，不支持复杂 Gmail 查询语法。
- 只发送纯文本邮件，不支持附件、抄送和密送。
- 其他收件人会被服务器拒绝。要允许其他收件人，必须先开发由琳琳本人操作的独立审批页面/流程。
- 没有自动定时任务；AIRP 的页面打开且启用来信提醒时，才会按其现有逻辑轮询。
- 代码尚未在你的 Vercel/QQ 邮箱账号上实测。首次部署后需要分别验证 IMAP 登录、SMTP 465 连通性和 AIRP MCP 工具发现。

## 故障排查

- `401 Unauthorized`：检查 AIRP 访问令牌是否与 `MCP_API_KEY` 完全一致。
- `tools/list` 失败：检查 URL 必须以 `/api/mcp` 结尾，并检查 Vercel Function Logs。
- IMAP 登录失败：确认 QQ 邮箱开启 IMAP/SMTP，授权码正确且没有空格。
- SMTP 发送失败：检查 Vercel Function Logs；确认 465/TLS 可连通。不要把授权码或完整日志公开。
- CORS 错误：确认 `ALLOWED_ORIGIN` 与实际 GitHub Pages 来源完全一致（不带路径，且协议一致）。
