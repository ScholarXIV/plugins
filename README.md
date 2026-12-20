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

Every manifest points at the same remote MCP server, `https://www.scholarxiv.com/api/mcp/connect`, which signs people in with OAuth (no API key in any manifest), and at the same `skills/` folder. Change behaviour in the skills, not per agent.

## Releasing

Raise `version` in **all** of these together: `scholarxiv/.claude-plugin/plugin.json`, `scholarxiv/plugin.json`, `scholarxiv/gemini-extension.json` and `.claude-plugin/marketplace.json`.

Check before pushing:

```
claude plugin validate ./scholarxiv
claude plugin validate .
```

## Store submission

The server side is live on scholarxiv.com: OAuth 2.1 with PKCE, dynamic client registration and client ID metadata documents (`/.well-known/oauth-authorization-server`, `/.well-known/oauth-protected-resource/api/mcp/connect`), a title and explicit read-only, destructive and open-world hints on every tool, and OpenAI's domain check at `/.well-known/openai-apps-challenge` (set `OPENAI_APPS_CHALLENGE_TOKEN` in production to the token the portal shows).

### Anthropic directory (claude.ai, Claude Desktop, Cowork, Claude Code)

1. https://claude.ai/directory/manage → Submit new → **MCP connector**. URL `https://www.scholarxiv.com/api/mcp/connect`, auth OAuth (dynamic client registration; no credentials to hand over). Docs `https://scholarxiv.com/developers/docs/mcp`, privacy `https://scholarxiv.com/privacy`, support `https://scholarxiv.com/contact`, icon `scholarxiv/assets/logo.png`. In the data-handling step, say the server can handle personal health data (the Health tools) for people who use them.
2. Submit new → **Plugin bundle**: repo `ScholarXIV/plugins`, path `scholarxiv`, and pair it with the connector. The repo must be public before the listing goes live.
3. Keep a ScholarXIV test account with a paid plan ready for the reviewer's request.

### OpenAI directory (ChatGPT and Codex)

1. Verify the organization in OpenAI platform settings; an owner submits.
2. https://platform.openai.com/plugins → upload a ZIP of `scholarxiv/` (the folder's contents, with `plugin.json` at the top). `mcp.json` already declares OAuth with dynamic client registration.
3. Domain verification: copy the token into `OPENAI_APPS_CHALLENGE_TOKEN`, redeploy, and verify.
4. Review info: a test account (email and password, with a paid plan), 5 prompts that should work, 3 that shouldn't, a demo video and release notes. Suggestions are in `SUBMISSION.md`.

ChatGPT and Codex connections never see the Health or API key tools (OpenAI's plugin guidelines 4.2b); the server hides them for clients whose redirect address is on chatgpt.com or openai.com.
