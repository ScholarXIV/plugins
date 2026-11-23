---
name: get-started
description: Set up and check the ScholarXIV connection. Use when the user first installs the ScholarXIV plugin, asks how to connect or add an API key, or when a ScholarXIV tool fails with 401 (missing or invalid key), 429 (rate limit) or a plan-gate message.
---

# Get started with ScholarXIV

ScholarXIV is a research platform with 3M+ academic papers. This plugin connects the agent to the ScholarXIV MCP server at `https://www.scholarxiv.com/api/mcp`.

## Check the connection

1. Call `get_subscription_info`. If it returns a plan, rate limits and usage, the connection works: tell the user their plan and remaining usage in one line.
2. If it fails with 401 or "missing API key", walk the user through adding a key (below).

Listing the tools works without a key, so seeing the tools is not proof that a key is set.

## Add an API key

1. The user creates a key at https://scholarxiv.com/developers/dashboard/apikeys. Keys start with `sxv_`.
2. Where it goes depends on the agent:
   - **Claude Code:** the plugin asks for the key when it is enabled. To change it later, run `/plugin`, open ScholarXIV and edit its settings.
   - **Codex / ChatGPT:** the key is requested when the plugin is installed; it is sent as a Bearer token.
   - **Gemini CLI:** set it with `gemini extensions config scholarxiv`, or export `SCHOLARXIV_API_KEY`.
3. Never ask the user to paste the key into the chat, and never echo a key back.

## Plans and limits

- Call `get_plans` for current plans and prices; do not quote prices from memory.
- Hourly rate limits depend on the plan; `get_subscription_info` returns the user's current limit and usage. MCP calls share the REST API limit.
- Some tools need a paid plan: full text (`get_paper_full_text`) needs Plus or Pro; federated search and Semantic Scholar lookups need Go or above. When a tool returns a plan-gate message, relay it plainly and continue with the tools the plan allows (for example, `search_papers` instead of `federated_search`).
- On 429, wait for the `Retry-After` interval before retrying; do not loop.

## What to try next

Suggest one of: finding papers on a topic (the `find-papers` skill), reading a specific paper in depth (`read-paper`), organizing papers into a collection (`manage-collections`), or asking for a literature synthesis (`research-assistant`).
