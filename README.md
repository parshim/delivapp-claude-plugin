# DelivApp plugin marketplace

The [DelivApp](https://delivapp.com) plugin for Claude: set up online ordering and delivery for a restaurant, then
run it in conversation. See [plugins/delivapp](plugins/delivapp/README.md).

## Install

**Claude app (web or desktop):** Customize → Plugins → Add marketplace → `parshim/delivapp-claude-plugin`, then
install **delivapp**.

**Claude Code:**

```
/plugin marketplace add parshim/delivapp-claude-plugin
/plugin install delivapp@delivapp
```

## Layout

| Path | What |
|---|---|
| `.claude-plugin/marketplace.json` | The marketplace: one plugin. |
| `plugins/delivapp/.claude-plugin/plugin.json` | Claude plugin manifest. Bump `version` on every change. |
| `plugins/delivapp/.mcp.json` | The DelivApp MCP server for Claude: configuration, website and analytics behind one sign-in. |
| `plugins/delivapp/plugin.json` | OpenAI (ChatGPT, Codex) manifest in the Agent Plugins format: the listing, review test cases and publication under `extensions.com.openai`. Keep `version` equal to Claude's. |
| `plugins/delivapp/mcp.json` | The same server for OpenAI: `streamable-http`; OAuth and dynamic client registration use the MCP server's discovery metadata. |
| `plugins/delivapp/skills/` | Merchant workflows: getting started, menu, delivery, reports, website, accounts. |

The MCP server itself is developed elsewhere. This repository holds only what a Claude user installs.

## License

For DelivApp customers only: see [LICENSE](LICENSE).
