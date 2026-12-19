# VeilDeck MCP examples / VeilDeck MCP 接入示例

VeilDeck exposes an MCP (Model Context Protocol) endpoint so AI clients can
operate browser profiles through your own deployment. These examples use
placeholders only — replace them locally and never commit a real token.

VeilDeck 提供 MCP（Model Context Protocol）端点，AI 客户端可通过你自己的
部署操作浏览器环境。以下示例只用占位值，请在本地替换，切勿提交真实 token。

## Endpoint / 端点

```text
http://localhost:8080/mcp
Authorization: Bearer YOUR_VEILDECK_TOKEN
```

- Replace `localhost:8080` with your deployment address if VeilDeck runs
  elsewhere. Use HTTPS whenever the endpoint leaves your machine.
- Replace `YOUR_VEILDECK_TOKEN` with an agent/API token created in your
  deployment's console, scoped to the profiles the agent may touch.
- 若 VeilDeck 不在本机，把 `localhost:8080` 换成你的部署地址；端点
  一旦离开本机，务必使用 HTTPS。
- 把 `YOUR_VEILDECK_TOKEN` 换成在你的部署控制台中创建的 Agent/API
  token，并按 Agent 可访问的环境范围收窄权限。

## Claude Code

Copy [`claude-code.json`](claude-code.json) into your Claude Code MCP
configuration (for example a project `.mcp.json`), then replace the token
placeholder. Alternatively register it from the CLI:

把 [`claude-code.json`](claude-code.json) 合并进 Claude Code 的 MCP 配置
（例如项目 `.mcp.json`），再替换 token 占位。也可以用命令行注册：

```bash
claude mcp add --transport http veildeck http://localhost:8080/mcp \
  --header "Authorization: Bearer YOUR_VEILDECK_TOKEN"
```

## Generic MCP client / 通用 MCP 客户端

Clients that accept a JSON `mcpServers` map can start from
[`generic-mcp-client.json`](generic-mcp-client.json). Field names vary by
client (`type`, `url`, `headers`); keep the endpoint and the
`Authorization: Bearer …` header, and adapt the surrounding shape to your
client's documentation.

接受 JSON `mcpServers` 配置的客户端可从
[`generic-mcp-client.json`](generic-mcp-client.json) 开始。各客户端字段名
（`type`、`url`、`headers`）可能不同；保留端点与
`Authorization: Bearer …` 请求头，外层结构按你的客户端文档调整。

## Safety / 安全

- Treat the token like a password: store it in your client's secret store
  or environment, not in a committed config file.
- Keep the endpoint on `127.0.0.1` or behind a TLS reverse proxy; do not
  expose it directly to the public internet.
- 把 token 当密码保管：放进客户端的密钥存储或环境变量，不要写进
  提交到仓库的配置文件。
- 端点保持绑定 `127.0.0.1` 或置于 TLS 反向代理之后，不要直接暴露公网。
