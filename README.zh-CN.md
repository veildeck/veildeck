# VeilDeck

[English](README.md) · [简体中文](README.zh-CN.md)

**VeilDeck 是私有化部署的指纹隔离与 AI 自动化工作站。**
在自己的服务器上运行相互隔离的浏览器环境，让 AI Agent 通过标准 MCP
（Model Context Protocol）接口操作它们——环境、Cookie 与数据都留在
你自己掌控的基础设施上。

- 官网：[veildeck.com](https://veildeck.com)
- 社区：[GitHub Discussions](https://github.com/veildeck/veildeck/discussions)

## 快速开始（首个正式版发布后可用）

VeilDeck 将以容器镜像形式发布。GHCR 镜像**尚未发布**，现在还不能拉取
运行；下面的命令仅预览首个正式版发布后的流程：

```text
ghcr.io/veildeck/veildeck:latest
```

首个正式版发布后，准备好引用上述镜像的 `docker-compose.yml`，一条命令启动：

```bash
docker compose up -d
```

部署指南与配置说明见官网 [veildeck.com](https://veildeck.com)。
本仓库公开的是示例与模板，VeilDeck 产品本身并非开源（见下方许可证）。

## MCP 工具

VeilDeck 为 AI Agent 提供 27 项 MCP 工具：

| 工具 | 用途 |
| --- | --- |
| `list_profiles` | 列出浏览器环境 |
| `open_profile` | 打开环境 |
| `stop_profile` | 停止环境 |
| `navigate` | 打开网址 |
| `get_page_info` | 读取页面标题、网址与元信息 |
| `get_interactive_elements` | 列出页面可交互元素 |
| `screenshot` | 页面截图 |
| `human_click` | 以拟人轨迹点击元素 |
| `human_hover` | 以拟人轨迹悬停 |
| `select_option` | 选择下拉选项 |
| `eval_js` | 在页面中执行 JavaScript |
| `human_type` | 以拟人节奏输入文本 |
| `scroll_page` | 滚动页面 |
| `press_key` | 按下键盘按键 |
| `wait_for_selector` | 等待元素出现 |
| `upload_file` | 通过文件选择框上传文件 |
| `list_cloud_sources` | 列出云盘来源 |
| `list_cloud_files` | 列出云盘文件 |
| `upload_from_cloud` | 从云盘上传文件 |
| `push_to_cloud` | 推送文件到云盘 |
| `list_tabs` | 列出标签页 |
| `new_tab` | 新建标签页 |
| `switch_tab` | 切换标签页 |
| `close_tab` | 关闭标签页 |
| `check_ip` | 检查当前出口 IP |
| `sync_session` | 同步环境会话 |
| `request_human_help` | 请求人工协助 |

## 定价

| 版本 | 价格 | 并发环境 |
| --- | --- | --- |
| Community | $0 | 2 |
| Pro | $79/年或 $149 买断 | 10 |
| Team | $199/年 | 50 |
| Enterprise | $499/年 | 不限 |

所有版本均支持无限休眠环境，按部署计费，不收人头税。

## 社区

问题、想法与部署经验欢迎到
[GitHub Discussions](https://github.com/veildeck/veildeck/discussions) 交流；
缺陷与功能需求请走
[Issue](https://github.com/veildeck/veildeck/issues)。

- 支持邮箱：[support@veildeck.com](mailto:support@veildeck.com)
- 安全报告：[security@veildeck.com](mailto:security@veildeck.com)
  （漏洞请通过邮件私下报告，不要发到公开 Issue）

## 许可证

本仓库中的模板与示例以 [MIT License](LICENSE) 发布。VeilDeck 核心引擎为
商业闭源软件，MIT 许可证仅覆盖本仓库内容。
