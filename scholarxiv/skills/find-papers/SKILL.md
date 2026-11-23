---
name: find-papers
description: Find academic papers with ScholarXIV. Use when the user asks for papers, prior work, related work, a reading list, sources or citations on a topic, by an author, in an arXiv category, or by ID/DOI, across arXiv, PubMed, OpenAlex, Semantic Scholar, bioRxiv, medRxiv and other sources.
---

# Find papers

## Pick the search tool

| Need | Tool |
| --- | --- |
| Fast search of the ScholarXIV/arXiv index (3M+ papers) | `search_papers` |
| Biomedicine, clinical trials, chemistry, or "everything" across 11 sources (arXiv, OpenAlex, PubMed, Europe PMC, medRxiv, bioRxiv, ChemRxiv, ClinicalTrials.gov, Semantic Scholar, Crossref, ChinaXiv), deduplicated | `federated_search` (Go plan or above) |
| One known paper by arXiv ID, DOI, PMID or `openalex:W…` | `get_paper` |
| A paper by DOI, arXiv, PubMed or PMC ID with citation counts and S2 author IDs | `lookup_paper` (Go plan or above) |
| More papers like one the user likes | `get_paper_recommendations` (Go plan or above) |

Start with `search_papers`. Move to `federated_search` when the topic is outside physics/CS/math/quantitative fields, when the user asks for peer-reviewed or clinical sources, or when `search_papers` returns little. If `federated_search` is plan-gated, say so once and keep going with `search_papers`.

## Use `search_papers` well

- `search_filter` picks the field: `ti` title (default behaviour), `au` author, `abs` abstract, `cat` arXiv category (for example `cs.CL`, `q-bio.BM`), `id` paper ID, `jr` journal, `all` everywhere.
- For a topic, search `abs` or `all` rather than only titles; for a person, use `au`.
- `sort_by: submittedDate` with `sort_order: descending` for "latest" or "recent" requests; `relevance` otherwise.
- `limit` is 1-50 (default 10); page with `page` (0-indexed) only if the user wants more.
- Run two or three phrasings (synonyms, the acronym and its expansion) for a literature review instead of one broad query.

## Present results

- Give each paper as: title, first authors (et al.), year, venue or arXiv category, and a link (the tool output includes links; reuse them, never invent URLs or IDs).
- Add one line on why each paper is relevant to the user's question. Do not pad with the abstract.
- Group papers by theme when there are more than about eight.
- Only state citation counts, venues or dates that a tool returned.
- Offer next steps: read one in depth (`read-paper` skill), save them to a collection (`manage-collections`), or bookmark them with `bookmark_paper`.

## The user's own library

- `get_bookmarked_papers` and `get_liked_papers` return what the user saved on ScholarXIV.
- `get_pulse` returns past AI digests of their bookmarked and liked papers.
- `bookmark_paper` and `like_paper` toggle: check the current state first if the user asks to "make sure" a paper is saved, so you do not remove it by accident.
