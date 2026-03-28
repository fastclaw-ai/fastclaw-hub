# FastClaw Hub

Plugin and skill index for [FastClaw](https://github.com/fastclaw-ai/fastclaw).

## Official Plugins

Built-in to the [fastclaw](https://github.com/fastclaw-ai/fastclaw/tree/dev/plugins) repo:

| Plugin | Type | Description |
|--------|------|-------------|
| telegram | channel | Telegram bot messaging |
| echo | tool | Example echo tool (Python) |
| openclaw-proxy | bridge | Bridge OpenClaw tool plugins to FastClaw |

## Community Plugins

| Plugin | Type | Author | Repo |
|--------|------|--------|------|
| mattermost | channel | @cornking2020 | [fastclaw-mattermost-plugin](https://github.com/cornking2020/fastclaw-mattermost-plugin) |

## Install

```bash
# Official plugins (bundled)
fastclaw plugins install telegram

# Community plugins (from GitHub)
fastclaw plugins install github.com/cornking2020/fastclaw-mattermost-plugin

# OpenClaw tool plugins (auto-bridged)
fastclaw plugins install @ollama/openclaw-web-search
```

## Submit Your Plugin

1. Create a repo with `plugin.json` + implementation
2. Open a PR to add your plugin to the Community Plugins table above

## License

[MIT](LICENSE)
