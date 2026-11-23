# ScholarXIV plugin

Search, read and organize academic papers from your AI agent. The plugin connects to the ScholarXIV MCP server and adds skills that teach the agent how to use it well.

## What it does

- **Find papers** across the ScholarXIV index of 3M+ papers, or across 11 sources at once: arXiv, OpenAlex, PubMed, Europe PMC, medRxiv, bioRxiv, ChemRxiv, ClinicalTrials.gov, Semantic Scholar, Crossref and ChinaXiv.
- **Read papers** in depth with full text, plus Semantic Scholar citation, author and venue lookups and recommendations.
- **Organize** papers into private or shared collections, and keep bookmarks and likes in sync with your ScholarXIV account.
- **Ask the research assistant** for a literature synthesis grounded in cited papers.

## Skills

| Skill | Use it for |
| --- | --- |
| `get-started` | Connecting, API keys, plans and limits |
| `find-papers` | Searching for papers and building reading lists |
| `read-paper` | Summaries, methods, results and context for one paper |
| `manage-collections` | Saving, sharing and managing collections |
| `research-assistant` | Literature synthesis with ScholarXIV's research chat |

## Install

You need a ScholarXIV API key for anything beyond listing the tools. Create one at https://scholarxiv.com/developers/dashboard/apikeys (keys start with `sxv_`).

**Claude Code**

```
/plugin marketplace add ScholarXIV/plugins
/plugin install scholarxiv@scholarxiv
```

Claude Code asks for your API key when the plugin is enabled and stores it as a sensitive setting.

**Codex**

```
codex plugin marketplace add ScholarXIV/plugins
```

Then install ScholarXIV from the plugin directory. The key is sent as a Bearer token.

**Gemini CLI**

```
git clone https://github.com/ScholarXIV/plugins
gemini extensions install ./plugins/scholarxiv
```

Set the key with `gemini extensions config scholarxiv`.

**Any other MCP client**

Add the remote server `https://www.scholarxiv.com/api/mcp` (Streamable HTTP) with the header `Authorization: Bearer sxv_...`. See https://scholarxiv.com/developers/docs/mcp/clients.

## Privacy

Requests go to ScholarXIV and are handled under the ScholarXIV privacy policy: https://scholarxiv.com/privacy. Tools that change your account (collections, bookmarks, comments, chats) act as the owner of the API key.

## Support

https://scholarxiv.com/contact
