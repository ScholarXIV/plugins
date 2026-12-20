---
name: get-started
description: Set up and check the ScholarXIV connection. Use when the user first installs the ScholarXIV plugin, asks how to connect or sign in, asks what ScholarXIV can do or what their plan includes, or when a ScholarXIV tool fails with an authorization, rate-limit or plan (ENTITLEMENT_REQUIRED) error.
---

# Get started with ScholarXIV

ScholarXIV is a research platform: search millions of papers across arXiv and 10 other indexes, read and cite them, keep collections, ask a research agent, write LaTeX papers and post them to the ScholarXIV Journal, and run experiments in sandboxes and fine-tuning runs. This plugin connects the agent to the ScholarXIV MCP server at `https://www.scholarxiv.com/api/mcp/connect`.

## Connecting

The user signs in with their ScholarXIV account (OAuth); no key is needed.

- **Claude, ChatGPT, Codex, Gemini CLI:** the app opens a ScholarXIV sign-in and consent page the first time a tool is used. The user can choose read-only access there.
- **Clients without OAuth:** the user creates an API key at https://scholarxiv.com/developers/dashboard/apikeys (it starts with `sxv_`) and sends `Authorization: Bearer sxv_...` to `https://www.scholarxiv.com/api/mcp`. Never ask the user to paste a key into the chat, and never repeat one back.
- Connected apps are listed, and can be disconnected, in ScholarXIV Settings → Connectors.

## Check the connection

1. Call `get_subscription_info`. A plan with rate limits and usage means the connection works: tell the user their plan and what is left, in one line.
2. `get_my_profile` gives their name, username and affiliation (useful before writing a paper for them).
3. If a call fails with an authorization error, the sign-in expired or was disconnected: ask the user to reconnect ScholarXIV in their app.

## Plans and limits

- Call `get_plans` for current plans and prices; never quote prices from memory.
- Some tools need a paid plan: the external indexes in `search_papers` and the Semantic Scholar lookups need Go or above; `get_paper_full_text` and `check_prior_work` need Plus or above; Sandboxes and Fine-tuning need a plan that includes them. A plan-gated tool may not appear at all, or returns `ENTITLEMENT_REQUIRED`: say so once, plainly, and carry on with what the plan allows.
- Errors carry `structuredContent.error` with `code`, `retryable` and `retry_after`. Retry only when `retryable` is true, after `retry_after` seconds. Do not loop.

## What to try next

Suggest one of: finding papers (`find-papers`), reading one in depth (`read-paper`), a literature synthesis (`research-assistant`), organising papers (`manage-collections`), writing and publishing a paper (`write-and-publish`), running code (`run-code`), or training a model (`fine-tune-models`).
