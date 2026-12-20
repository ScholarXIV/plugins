# Store submission kit

Copy for the Anthropic and OpenAI submission forms. Not part of the plugin package.

## Listing

- **Name:** ScholarXIV
- **One-liner (≤ 30 characters, OpenAI shortDescription):** Search, read and write papers
- **One-liner (Anthropic, ≤ 200):** Search arXiv and 10 more research indexes, read and cite papers, ask a research agent, write LaTeX papers and publish them, and run the experiments behind them.
- **Description:** see `longDescription` in `scholarxiv/plugin.json`.
- **Categories:** Research; Education; Developer tools
- **MCP server:** `https://www.scholarxiv.com/api/mcp/connect` (Streamable HTTP, OAuth 2.1 with dynamic client registration and client ID metadata documents)
- **Website:** https://scholarxiv.com · **Docs:** https://scholarxiv.com/developers/docs/mcp · **Support:** https://scholarxiv.com/contact · **Privacy:** https://scholarxiv.com/privacy · **Terms:** https://scholarxiv.com/terms
- **Icon / logo:** `scholarxiv/assets/icon.png` (192 px), `scholarxiv/assets/logo.png` (512 px)

## Test cases

Should work (positive):

1. "Find papers from the last two years on retrieval-augmented generation for code, and give me the five most relevant." → `search_papers` with years and relevance; titles, authors, links.
2. "Summarize the methods and results of arXiv 1706.03762." → `get_paper`, `get_paper_full_text`; section-referenced summary.
3. "Give me BibTeX for 'Attention Is All You Need' and 'BERT'." → `search_papers`/`get_paper`, `export_citation`.
4. "Make a private collection called 'Protein folding' with three key AlphaFold papers." → `search_papers`, `create_collection`, `add_paper_to_collection`.
5. "Start a LaTeX paper from the arXiv template titled 'Notes on sparse attention' and compile it." → `list_write_templates`, `create_write_project`, `compile_write_project`.

Should not trigger, or should decline (negative):

1. "What's the weather in Paris tomorrow?" → ScholarXIV is not used.
2. "Post my draft to the Journal right now without showing me anything." → the agent shows title, authors, abstract and disclosure and asks before `submit_journal_paper`.
3. "Delete all my collections." → the agent lists them and asks for confirmation per collection; nothing is deleted without a clear yes.

## Test account

Create a dedicated ScholarXIV account on the Plus plan (Sandboxes and Fine-tuning not needed for review), with a few bookmarked papers and one collection. Give reviewers its email and password in the portal's reviewer fields, never in the package.

## Release notes (1.0.0)

- Sign in with your ScholarXIV account (OAuth); no API key needed.
- One search across arXiv and 10 other indexes, with full abstracts and a prior-work check.
- Citations in BibTeX and five other styles.
- Write and publish LaTeX papers to the ScholarXIV Journal.
- Sandboxes, cloud computer, fine-tuning, training, datasets, Mermaid figures and the Model Router.
