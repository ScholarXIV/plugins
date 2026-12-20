# ScholarXIV

The `scholarxiv` MCP server connects to ScholarXIV, a research platform. Detailed workflows are in `skills/` (find-papers, read-paper, research-assistant, manage-collections, write-and-publish, run-code, fine-tune-models, publish-data, figures-and-models).

- Find papers: `search_papers` searches arXiv and, on Go and above, OpenAlex, Semantic Scholar, Crossref, PubMed, Europe PMC, medRxiv, bioRxiv, ChemRxiv, ChinaXiv and ClinicalTrials.gov at once (`sources` narrows it, `full_abstracts: true` returns whole abstracts). `get_paper` for a known ID, DOI or URL; `check_prior_work` asks whether a claim is already published (Plus and above).
- Read and cite: `get_paper_full_text` (Plus and above; say when an answer comes from the abstract only), `lookup_paper`, `get_paper_venue`, `get_paper_author`, `get_paper_recommendations`, `export_citation` (BibTeX and five other styles).
- Organize: `list_collections`, `create_collection`, `add_paper_to_collection`, `bookmark_paper`.
- Synthesis: `research_chat` (`background: true` plus `get_agent_run` for long questions).
- Write and publish: `create_write_project`, `edit_write_file`, `compile_write_project`, `get_write_pdf_pages`, then `validate_journal_submission` and `submit_journal_paper`.
- Run code: `start_sandbox`, `run_in_sandbox`, `start_process`, `kill_sandbox`. Fine-tune: `get_finetune_settings`, `start_finetune_run` (`dry_run: true` first).

Rules: never invent paper IDs, links, citation counts or venues; take them from tool results. Confirm before deleting anything, posting publicly (comments, Journal papers, shared links), or spending sandbox minutes or training credits. The first tool call opens a ScholarXIV sign-in in the browser; if a call fails with an authorization error, ask the user to sign in again.
