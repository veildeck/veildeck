# VeilDeck

[English](README.md) · [简体中文](README.zh-CN.md)

**VeilDeck is a self-hosted fingerprint-isolation and AI automation workstation.**
Run isolated browser environments on your own server, and let AI agents operate
them through a standard MCP (Model Context Protocol) interface — your profiles,
cookies, and data stay on infrastructure you control.

- Website: [veildeck.com](https://veildeck.com)
- Community: [GitHub Discussions](https://github.com/veildeck/veildeck/discussions)

## Quick start (coming with the first release)

VeilDeck will ship as a container image. The GHCR image is **not published
yet**, so it cannot be pulled or run today; the commands below are a preview
of the flow that becomes available with the first release:

```text
ghcr.io/veildeck/veildeck:latest
```

Once the first release is published, with a `docker-compose.yml` that
references the image above, you will start VeilDeck with:

```bash
docker compose up -d
```

See [veildeck.com](https://veildeck.com) for deployment guides and configuration
details. This repository contains public examples and templates; the VeilDeck
product itself is not open source (see License below).

## MCP tools

VeilDeck exposes 27 MCP tools for AI agents:

| Tool | Purpose |
| --- | --- |
| `list_profiles` | List browser profiles |
| `open_profile` | Open a profile environment |
| `stop_profile` | Stop a profile environment |
| `navigate` | Navigate to a URL |
| `get_page_info` | Read page title, URL, and metadata |
| `get_interactive_elements` | List interactive page elements |
| `screenshot` | Capture a page screenshot |
| `human_click` | Click an element with human-like motion |
| `human_hover` | Hover with human-like motion |
| `select_option` | Select a dropdown option |
| `eval_js` | Evaluate JavaScript in the page |
| `human_type` | Type text with human-like rhythm |
| `scroll_page` | Scroll the page |
| `press_key` | Press a keyboard key |
| `wait_for_selector` | Wait for an element to appear |
| `upload_file` | Upload a file through a file input |
| `list_cloud_sources` | List cloud storage sources |
| `list_cloud_files` | List files in a cloud source |
| `upload_from_cloud` | Upload a file from cloud storage |
| `push_to_cloud` | Push a file to cloud storage |
| `list_tabs` | List open tabs |
| `new_tab` | Open a new tab |
| `switch_tab` | Switch to a tab |
| `close_tab` | Close a tab |
| `check_ip` | Check the current egress IP |
| `sync_session` | Sync the profile session |
| `request_human_help` | Request human assistance |

## Pricing

| Plan | Price | Concurrent environments |
| --- | --- | --- |
| Community | $0 | 2 |
| Pro | $79/year or $149 lifetime | 10 |
| Team | $199/year | 50 |
| Enterprise | $499/year | Unlimited |

All plans include unlimited dormant (sleeping) environments, and pricing is
per deployment — there is no per-seat charge.

## Community

Questions, ideas, and deployment stories are welcome in
[GitHub Discussions](https://github.com/veildeck/veildeck/discussions).
For bugs and feature requests, please use the
[issue tracker](https://github.com/veildeck/veildeck/issues).

- Support: [support@veildeck.com](mailto:support@veildeck.com)
- Security reports: [security@veildeck.com](mailto:security@veildeck.com)
  (please report vulnerabilities privately by email, not in public issues)

## License

The templates and examples in this repository are released under the
[MIT License](LICENSE). The VeilDeck core engine is commercial closed-source
software; the MIT license covers only the contents of this repository.
