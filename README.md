# ScholarXIV agent plugins

ScholarXIV's public agent plugins repository: one plugin, packaged for every agent that takes plugins.

```
./                                    repo root
├── .claude-plugin/marketplace.json   Claude Code catalog (the Codex desktop app reads it too)
├── .agents/plugins/marketplace.json  Codex / ChatGPT catalog
└── scholarxiv/                       the plugin
    ├── .claude-plugin/plugin.json    Claude Code manifest (+ API key as a sensitive userConfig)
    ├── .mcp.json                     Claude Code MCP config
    ├── plugin.json                   Agent Plugins manifest (Codex, ChatGPT), OpenAI listing under extensions.com.openai
    ├── mcp.json                      Agent Plugins MCP config
    ├── gemini-extension.json         Gemini CLI extension manifest
    ├── GEMINI.md                     Gemini CLI context
    ├── skills/                       shared by every agent
    ├── assets/                       icon and logo
    ├── README.md
    └── LICENSE
```

Every manifest points at the same remote MCP server, `https://www.scholarxiv.com/api/mcp`, and the same `skills/` folder. Change behaviour in the skills, not per agent.

## Releasing

Raise `version` in **all** of these together: `scholarxiv/.claude-plugin/plugin.json`, `scholarxiv/plugin.json`, `scholarxiv/gemini-extension.json` and `.claude-plugin/marketplace.json`.

Check before pushing:

```
claude plugin validate ./scholarxiv
claude plugin validate .
```

## Store submission

- **Anthropic directory** (claude.ai, Cowork, Claude Code): https://claude.ai/directory/manage, "Plugin bundle", repo `ScholarXIV/plugins`, path `scholarxiv`. The repo must be public before the listing goes live. Submit the MCP server separately as an "MCP connector" and pair the two.
- **OpenAI directory** (ChatGPT and Codex): https://platform.openai.com/plugins, upload a ZIP of `scholarxiv/`, connect the MCP server "With MCP". The portal does not accept API-key auth, so `mcp.json` must switch to OAuth (`auth.type: "oauth"` or `"mixed"`) once the server supports it.
