# VeilDeck

[English](README.md) · [简体中文](README.zh-CN.md)

**VeilDeck is a self-hosted anti-detect browser workstation built for AI agents.** You run isolated browser profiles on your own server, and your agents drive them through a standard Model Context Protocol (MCP) interface. Profiles, cookies, and data stay on infrastructure you control.

- **Unlimited dormant profiles**: keep as many sleeping environments as you need, and pay only for the ones running at the same time
- **Zero seat fees**: pricing follows concurrency, not headcount
- **27 MCP tools**: your agent controls isolated browser profiles end to end, from opening a profile to requesting human help

Website: [veildeck.com](https://veildeck.com) · Docs: [veildeck.com/docs](https://veildeck.com/docs) · Community: [GitHub Discussions](https://github.com/veildeck/veildeck/discussions)

## Quick start (coming with the first release)

VeilDeck ships as a container image. The GHCR image is **not published yet**, so you cannot pull or run it today. The commands below preview the flow that becomes available with the first release:

```text
ghcr.io/veildeck/veildeck:latest
```

Once the first release is published, you copy the example environment file, set a strong admin password, and start VeilDeck with Docker Compose:

```bash
cp .env.example .env
docker compose up -d
```

This repository holds the public deployment templates and examples: [`docker-compose.yml`](docker-compose.yml), [`.env.example`](.env.example), and [MCP client examples](examples/mcp/README.md). Deployment guides and configuration details live in the [documentation](https://veildeck.com/docs).

## MCP tools

VeilDeck exposes 27 MCP tools, grouped by what your agent is doing:

### Profile control (3)

| Tool | Purpose |
| --- | --- |
| `list_profiles` | List the browser profiles assigned to your AI assistant |
| `open_profile` | Start a profile on demand and return its browser endpoint |
| `stop_profile` | Stop a running profile and sync its session |

### Page reading (4)

| Tool | Purpose |
| --- | --- |
| `navigate` | Navigate the active tab to a URL |
| `get_page_info` | Read the active tab URL, title, and visible text |
| `get_interactive_elements` | Index buttons, links, and inputs with numeric IDs |
| `screenshot` | Capture a screenshot of the active tab |

### Page interaction (7)

| Tool | Purpose |
| --- | --- |
| `human_click` | Click an element with human-like mouse motion |
| `human_hover` | Hover over an element with human-like mouse motion |
| `select_option` | Select a value in a native dropdown |
| `eval_js` | Evaluate JavaScript in the active tab |
| `human_type` | Type text with a human-like cadence |
| `scroll_page` | Scroll the active tab vertically |
| `press_key` | Press a keyboard key |

### Waiting and files (2)

| Tool | Purpose |
| --- | --- |
| `wait_for_selector` | Wait until a CSS selector appears in the page |
| `upload_file` | Attach a file to a file input |

### Cloud storage (4)

| Tool | Purpose |
| --- | --- |
| `list_cloud_sources` | List configured cloud storage sources |
| `list_cloud_files` | Browse files in a cloud storage source |
| `upload_from_cloud` | Pull a file from cloud storage into the browser |
| `push_to_cloud` | Push a downloaded file to cloud storage |

### Tabs (4)

| Tool | Purpose |
| --- | --- |
| `list_tabs` | List open tabs in a profile |
| `new_tab` | Open a new tab |
| `switch_tab` | Activate a tab |
| `close_tab` | Close a tab |

### Network, session, and human help (3)

| Tool | Purpose |
| --- | --- |
| `check_ip` | Check the exit IP, location, and latency |
| `sync_session` | Push or pull the encrypted profile session |
| `request_human_help` | Pause and alert the operator for manual review |

## Pricing

| Plan | Price | Concurrent environments |
| --- | --- | --- |
| Community | $0 | 2 |
| Pro | $79/year or $149 lifetime | 10 |
| Team | $199/year | 50 |
| Enterprise | $499/year | Unlimited |

Every plan includes unlimited dormant profiles and zero seat fees. You can request a 14-day Pro trial from the [license page](https://veildeck.com/license).

## Links

- Website: [veildeck.com](https://veildeck.com)
- Documentation: [veildeck.com/docs](https://veildeck.com/docs)
- Community: [GitHub Discussions](https://github.com/veildeck/veildeck/discussions)
- Bugs and feature requests: [GitHub Issues](https://github.com/veildeck/veildeck/issues)
- Support: [support@veildeck.com](mailto:support@veildeck.com)
- Security reports: [security@veildeck.com](mailto:security@veildeck.com) (report vulnerabilities privately by email, not in public issues; see [SECURITY.md](SECURITY.md))

## License

The templates and examples in this repository are released under the [MIT License](LICENSE). The VeilDeck core engine is commercial closed-source software, and the MIT license covers only the contents of this repository.
