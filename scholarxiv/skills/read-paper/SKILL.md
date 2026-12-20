---
name: read-paper
description: Read, explain and cite a specific research paper with ScholarXIV. Use when the user names or links a paper (arXiv ID, DOI, PMID, title) and wants a summary, its methods, results, equations or limitations, who wrote it and where it was published, related work, a citation in BibTeX or another style, or the community discussion about it.
---

# Read a paper

## 1. Identify it

- With an ID, DOI, PMID or URL: `get_paper`.
- With only a title: `search_papers` (`search_filter: "ti"` for arXiv, or no filter to search every index). If more than one result fits, confirm the match with the user.

## 2. Get the content

- `get_paper` gives metadata and the abstract: enough for "what is this paper about".
- For methods, results, equations, datasets, numbers or limitations, call `get_paper_full_text` (Plus and above). It finds an open-access copy by DOI when ScholarXIV holds none. If full text is unavailable or plan-gated, say the answer is based on the abstract only.
- Quote sparingly and point to the section (e.g. "Section 3.2") so the user can check.

## 3. Context (Go and above)

- `lookup_paper`: citation count, open-access PDF, Semantic Scholar author IDs.
- `get_paper_venue`: where it was published, publisher, venue metrics.
- `get_paper_author`: one author's profile by 0-based position in the author list plus their name as written; `get_author_profile` when you already have the S2 author ID.
- `get_paper_recommendations`: up to 20 related papers with TLDRs.

## 4. Cite it

`export_citation` takes up to a batch of paper IDs and returns BibTeX (default) or APA, MLA, Chicago, IEEE or Harvard. Papers the index lacks are resolved through Crossref (DOI) or arXiv. With `append_to_project_id` it appends the BibTeX to a Write project's `refs.bib` and returns the keys to `\cite` (see `write-and-publish`).

## 5. Discussion

- `get_paper_comments` shows the ScholarXIV community discussion.
- `comment_on_paper` posts publicly as the user. Only post when they ask, show them the exact text first, and use `parent_id` to reply in a thread. `delete_comment` removes one of their own comments.

## Summary format

Unless asked otherwise: one-sentence takeaway; problem; approach; key results with the numbers the paper reports; limitations; how it relates to the user's work if known. Link the paper.
