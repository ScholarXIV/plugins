# ScholarXIV

The `scholarxiv` MCP server gives access to 3M+ academic papers on ScholarXIV.

- Find papers: `search_papers` (ScholarXIV/arXiv index), `federated_search` (11 sources incl. PubMed, OpenAlex, bioRxiv; Go plan or above), `get_paper` for a known ID or DOI.
- Read a paper: `get_paper` for metadata and abstract, `get_paper_full_text` for methods and results (Plus/Pro). Say when an answer comes from the abstract only.
- Context: `lookup_paper`, `get_paper_recommendations`, `get_paper_venue`, `get_paper_author`, `get_author_profile` (Go plan or above).
- Organize: `list_collections`, `create_collection`, `add_paper_to_collection`, `bookmark_paper`.
- Synthesis: `research_chat` (use `background: true` plus `get_agent_run` for long questions).

Rules: never invent paper IDs, links, citation counts or venues; take them from tool results. Confirm before deleting anything, posting comments, or making a collection public. If a tool returns 401, the user needs an API key from https://scholarxiv.com/developers/dashboard/apikeys (set with `gemini extensions config scholarxiv`).
