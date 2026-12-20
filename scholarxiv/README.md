# ScholarXIV plugin

Research from your AI agent: find, read and cite papers, ask a research agent, write a LaTeX paper and post it to the ScholarXIV Journal, and run the experiments behind it. The plugin connects your agent to the ScholarXIV MCP server and adds skills that teach it to use the server well.

## What it does

- **Find papers** across arXiv and 10 other indexes at once: OpenAlex, Semantic Scholar, Crossref, PubMed, Europe PMC, medRxiv, bioRxiv, ChemRxiv, ChinaXiv and ClinicalTrials.gov. Check whether a claim is already in the literature.
- **Read and cite** papers with full text, Semantic Scholar citation, author and venue lookups, and citations in BibTeX, APA, MLA, Chicago, IEEE or Harvard.
- **Organize** papers in private or shared collections, with bookmarks and likes synced to your ScholarXIV account.
- **Ask the research agent** for a synthesis grounded in cited papers, including deep research.
- **Write and publish**: LaTeX manuscripts in ScholarXIV Write, compiled on the server, posted to the ScholarXIV Journal with a citable id when you choose.
- **Run code** in private cloud sandboxes, or a cloud desktop with a browser.
- **Train models**: LoRA fine-tuning on your Tinker account, full-parameter and RL training on your Prime Intellect account, evaluation and serving.
- **Figures and data**: Mermaid diagrams, dataset and model publishing, transcription and the Model Router.

## Skills

| Skill | Use it for |
| --- | --- |
| `get-started` | Connecting, plans and limits |
| `find-papers` | Searching for papers and checking prior work |
| `read-paper` | Summaries, methods, results, context and citations for one paper |
| `research-assistant` | Literature synthesis with the research agent, and managing chats |
| `manage-collections` | Saving, sharing and managing collections |
| `write-and-publish` | LaTeX manuscripts in Write, and posting to the Journal |
| `run-code` | Sandboxes and the cloud computer |
| `fine-tune-models` | Fine-tuning, training, evaluation, serving and the showcase |
| `publish-data` | Previewing and publishing datasets and models |
| `figures-and-models` | Mermaid diagrams, transcription and the Model Router |

## Install

The plugin connects to `https://www.scholarxiv.com/api/mcp/connect`. The first time a tool runs, your agent opens a ScholarXIV sign-in and consent page: sign in, choose full or read-only access, and you're connected. No API key needed. Connected apps are listed in ScholarXIV Settings → Connectors, where you can disconnect them.

**Claude Code**

```
/plugin marketplace add ScholarXIV/plugins
/plugin install scholarxiv@scholarxiv
```

**Codex**

```
codex plugin marketplace add ScholarXIV/plugins
```

Then install ScholarXIV from the plugin directory.

**Gemini CLI**

```
gemini extensions install https://github.com/ScholarXIV/plugins --path scholarxiv
```

or clone the repository and run `gemini extensions install ./plugins/scholarxiv`.

**Claude and ChatGPT apps**

Add ScholarXIV from the connector directory, or add a custom connector with the URL `https://www.scholarxiv.com/api/mcp/connect`.

**Any other MCP client**

Use `https://www.scholarxiv.com/api/mcp/connect` (Streamable HTTP) with OAuth, or `https://www.scholarxiv.com/api/mcp` with the header `Authorization: Bearer sxv_...` and an API key from https://scholarxiv.com/developers/dashboard/apikeys. See https://scholarxiv.com/developers/docs/mcp/clients.

## Plans

Search of arXiv, collections, the research agent, Write and the Journal work on every plan. The external indexes and Semantic Scholar lookups need Go or above; full text and the prior-work check need Plus or above; Sandboxes and Fine-tuning need a plan that includes them. See https://scholarxiv.com/pricing.

## Privacy

Requests go to ScholarXIV and are handled under the ScholarXIV privacy policy: https://scholarxiv.com/privacy. Tools that change your account (collections, bookmarks, comments, chats, papers, sandboxes, training runs) act as you. Your agent asks before posting publicly, deleting, or spending quota or credits.

## Support

https://scholarxiv.com/contact
