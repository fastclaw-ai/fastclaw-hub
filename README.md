# FastClaw Hub

Official plugins and skills for [FastClaw](https://github.com/fastclaw-ai/fastclaw).

## Plugins

| Plugin | Type | Description |
|--------|------|-------------|
| [telegram](plugins/telegram/) | channel | Telegram bot messaging |
| [openclaw-proxy](plugins/openclaw-proxy/) | bridge | Bridge OpenClaw tool plugins to FastClaw |

## Skills

| Skill | Description |
|-------|-------------|
| *coming soon* | |

## Install

```bash
# Install a plugin
fastclaw plugin install telegram

# Install a skill
fastclaw skill install coding-assistant
```

## Plugin Development

Each plugin is a standalone directory with:

```
plugins/my-plugin/
├── plugin.json       # Manifest (id, type, command)
├── main.go           # Implementation (any language)
└── README.md
```

Plugins communicate with FastClaw via JSON-RPC 2.0 over stdin/stdout. See the [echo example](https://github.com/fastclaw-ai/fastclaw/tree/dev/examples/plugins/echo) for a minimal implementation.

## Contributing

1. Fork this repo
2. Add your plugin under `plugins/` or skill under `skills/`
3. Submit a PR

## License

[MIT](LICENSE)
