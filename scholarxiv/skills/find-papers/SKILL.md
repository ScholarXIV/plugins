---
name: find-papers
description: Find academic papers with ScholarXIV. Use when the user asks for papers, prior work, related work, a reading list, sources or citations on a topic, by an author, in an arXiv category, or by ID/DOI, across arXiv, PubMed, OpenAlex, Semantic Scholar, bioRxiv, medRxiv, ClinicalTrials.gov and other sources, or asks whether an idea has already been published.
---

# Find papers

## Pick the tool

| Need | Tool |
| --- | --- |
| Papers on a topic, by an author, in a field | `search_papers` |
| One known paper by arXiv ID, DOI, PMID, `openalex:W…` or URL | `get_paper` |
| "Has this been done before?" for one specific claim | `check_prior_work` (Plus and above) |
| Citation count, open-access PDF and S2 author IDs for a known paper | `lookup_paper` (Go and above) |
| More papers like one the user likes | `get_paper_recommendations` (Go and above) |
| Public reading lists others made | `search_collections` |

## Use `search_papers` well

- One call searches the ScholarXIV arXiv database and, on Go and above, OpenAlex, Semantic Scholar, Crossref, PubMed, Europe PMC, medRxiv, bioRxiv, ChemRxiv, ChinaXiv and ClinicalTrials.gov, merged and deduplicated. Omit `sources` to search all of them; pass `sources` to narrow (for example `["pubmed", "europepmc"]` for biomedicine).
- `full_abstracts: true` returns whole abstracts, which saves a `get_paper` call per result.
- `fromYear` / `toYear` bound the publication year. `sort: "date"` for "latest" or "recent", `sort: "citations"` for "most cited" (OpenAlex, Crossref and Semantic Scholar have citation data), otherwise `relevance`.
- `search_filter` searches one field of the arXiv database only: `ti` title, `au` author, `abs` abstract, `cat` category (e.g. `cs.CL`), `id`, `jr` journal. A filter limits the search to arXiv.
- `limit` is per source; `page` (0-indexed, per source) only if the user wants more.
- For a literature review, run two or three phrasings (synonyms, the acronym and its expansion) instead of one broad query.
- Every id returned works as-is in `get_paper`, `get_paper_full_text` and `export_citation`.

## Checking novelty

`check_prior_work` takes one claim (a result, method or finding, in a sentence or two) and optional context. It searches under the claim's terms and neighbouring fields' terms, reads the closest papers where an open copy exists, and says how each relates (anticipates, overlaps, related, unrelated). It takes a minute or two. It finds candidates; it cannot prove novelty, so say that when reporting.

## Present results

- Each paper: title, first authors (et al.), year, venue or arXiv category, and the link from the tool output. Never invent IDs, links, venues, dates or citation counts.
- One line on why each paper matters for the user's question. Group by theme when there are more than about eight.
- Offer next steps: read one in depth (`read-paper`), cite them (`export_citation`), save them (`manage-collections`, `bookmark_paper`), or a synthesis (`research-assistant`).

## The user's own library

- `get_bookmarked_papers` and `get_liked_papers` return what they saved on ScholarXIV; `get_pulse` returns their AI reading digests.
- `bookmark_paper` and `like_paper` toggle. If the user asks to "make sure" a paper is saved, check the current state first so you don't remove it.
