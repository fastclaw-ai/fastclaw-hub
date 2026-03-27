# FastClaw Hub

Official plugins and skills for [FastClaw](https://github.com/fastclaw-ai/fastclaw).

## Plugins

| Plugin | Type | Description |
|--------|------|-------------|
| [telegram](plugins/telegram/) | channel | Telegram bot messaging |
| [echo](plugins/echo/) | tool | Example echo tool (Python) |
| [openclaw-proxy](plugins/openclaw-proxy/) | bridge | Bridge OpenClaw tool plugins to FastClaw |
| [openclaw-demo](plugins/openclaw-demo/) | tool | OpenClaw bridge demo |

## Skills

| Skill | Description |
|-------|-------------|
| *coming soon* | |

## Install

```bash
# Install a plugin from Hub
fastclaw plugins install telegram

# Install from GitHub
fastclaw plugins install github.com/user/repo

# Bridge an OpenClaw tool plugin
fastclaw plugins install @ollama/openclaw-web-search
```

## Plugin Development

Each plugin is a standalone directory with:

```
plugins/my-plugin/
├── plugin.json       # Manifest (id, type, command)
├── main.go           # Implementation (any language)
└── README.md
```

Plugins communicate with FastClaw via JSON-RPC 2.0 over stdin/stdout. See the [echo](plugins/echo/) example for a minimal implementation.

## Contributing

1. Fork this repo
2. Add your plugin under `plugins/` or skill under `skills/`
3. Submit a PR

## License

[MIT](LICENSE)
