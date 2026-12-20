# VeilDeck

[English](README.md) · [简体中文](README.zh-CN.md)

**VeilDeck 是自托管的指纹浏览器工作站，为 AI Agent 而建。** 你在自己的服务器上运行相互隔离的浏览器环境，Agent 通过标准 MCP（Model Context Protocol）接口驱动它们。环境、Cookie 与数据都留在你自己掌控的基础设施上。

- **无限休眠环境**：休眠环境数量不限，只按同时运行的并发数计费
- **零席位费**：按并发定价，不按人头收费
- **27 项 MCP 工具**：Agent 从打开环境到请求人工协助，全程驱动隔离的浏览器环境

官网：[veildeck.com](https://veildeck.com) · 文档：[veildeck.com/docs](https://veildeck.com/docs) · 社区：[GitHub Discussions](https://github.com/veildeck/veildeck/discussions)

## 快速开始（首个正式版发布后可用）

VeilDeck 以容器镜像形式发布。GHCR 镜像**尚未发布**，现在还不能拉取运行。下面的命令预览首个正式版发布后的流程：

```text
ghcr.io/veildeck/veildeck:latest
```

首个正式版发布后，你复制示例环境文件，设置强管理员密码，再用 Docker Compose 启动：

```bash
cp .env.example .env
docker compose up -d
```

本仓库公开的是部署模板与示例：[`docker-compose.yml`](docker-compose.yml)、[`.env.example`](.env.example) 与 [MCP 客户端示例](examples/mcp/README.md)。部署指南与配置说明见[文档中心](https://veildeck.com/docs)。

## MCP 工具

VeilDeck 提供 27 项 MCP 工具，按 Agent 的操作分组如下：

### 环境控制 (3)

| 工具 | 用途 |
| --- | --- |
| `list_profiles` | 列出分配给 AI 助手的浏览器环境 |
| `open_profile` | 按需启动环境并返回浏览器端点 |
| `stop_profile` | 停止运行中的环境并同步会话 |

### 页面读取 (4)

| 工具 | 用途 |
| --- | --- |
| `navigate` | 让当前标签页打开指定网址 |
| `get_page_info` | 读取当前标签页的网址、标题与可见文本 |
| `get_interactive_elements` | 把按钮、链接与输入框编上数字编号 |
| `screenshot` | 截取当前标签页画面 |

### 页面交互 (7)

| 工具 | 用途 |
| --- | --- |
| `human_click` | 以拟人鼠标轨迹点击元素 |
| `human_hover` | 以拟人鼠标轨迹悬停元素 |
| `select_option` | 选择原生下拉框的值 |
| `eval_js` | 在当前标签页执行 JavaScript |
| `human_type` | 以拟人节奏输入文本 |
| `scroll_page` | 纵向滚动当前标签页 |
| `press_key` | 按下键盘按键 |

### 等待与文件 (2)

| 工具 | 用途 |
| --- | --- |
| `wait_for_selector` | 等待指定 CSS 选择器出现在页面中 |
| `upload_file` | 把文件附加到文件选择框 |

### 云存储 (4)

| 工具 | 用途 |
| --- | --- |
| `list_cloud_sources` | 列出已配置的云存储来源 |
| `list_cloud_files` | 浏览云存储来源中的文件 |
| `upload_from_cloud` | 把云存储文件拉入浏览器 |
| `push_to_cloud` | 把下载文件推送到云存储 |

### 标签页 (4)

| 工具 | 用途 |
| --- | --- |
| `list_tabs` | 列出环境中打开的标签页 |
| `new_tab` | 新建标签页 |
| `switch_tab` | 切换到指定标签页 |
| `close_tab` | 关闭标签页 |

### 网络、会话与人工协助 (3)

| 工具 | 用途 |
| --- | --- |
| `check_ip` | 检查出口 IP、归属地与延迟 |
| `sync_session` | 推送或拉取加密的环境会话 |
| `request_human_help` | 暂停并提醒操作者人工处理 |

## 定价

| 版本 | 价格 | 并发环境 |
| --- | --- | --- |
| Community | $0 | 2 |
| Pro | $79/年或 $149 买断 | 10 |
| Team | $199/年 | 50 |
| Enterprise | $499/年 | 不限 |

所有版本均含无限休眠环境与零席位费。你可以在[授权页面](https://veildeck.com/license)申请 14 天 Pro 试用。

## 链接

- 官网：[veildeck.com](https://veildeck.com)
- 文档中心：[veildeck.com/docs](https://veildeck.com/docs)
- 社区：[GitHub Discussions](https://github.com/veildeck/veildeck/discussions)
- 缺陷与功能需求：[GitHub Issues](https://github.com/veildeck/veildeck/issues)
- 支持邮箱：[support@veildeck.com](mailto:support@veildeck.com)
- 安全报告：[security@veildeck.com](mailto:security@veildeck.com)（漏洞请通过邮件私下报告，不要发到公开 Issue；见 [SECURITY.md](SECURITY.md)）

## 许可证

本仓库中的模板与示例以 [MIT License](LICENSE) 发布。VeilDeck 核心引擎为商业闭源软件，MIT 许可证仅覆盖本仓库内容。
