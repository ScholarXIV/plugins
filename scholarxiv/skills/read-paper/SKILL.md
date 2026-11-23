---
name: read-paper
description: Read and explain a specific research paper with ScholarXIV. Use when the user names or links a paper (arXiv ID, DOI, PMID, title) and wants a summary, its methods, results, equations or limitations, who wrote it and where it was published, related work, or the community discussion about it.
---

# Read a paper

## 1. Identify the paper

- Have an ID (arXiv like `1706.03762`, DOI, PMID, `openalex:W…`): call `get_paper`.
- Have only a title: `search_papers` with `search_filter: ti`, confirm the match with the user if more than one result fits.

## 2. Get the content

- `get_paper` gives metadata and the abstract. That is enough for "what is this paper about".
- For methods, results, equations, datasets, numbers or limitations, call `get_paper_full_text` (Plus/Pro plans). Never answer detailed questions from the abstract alone while implying you read the paper: if full text is unavailable or plan-gated, say the answer is based on the abstract.
- Quote sparingly and point to the section (for example "Section 3.2") so the user can check.

## 3. Context around the paper (Go plan or above)

- `lookup_paper`: citation count, open-access PDF, S2 author IDs.
- `get_paper_venue`: where it was published, publisher and venue metrics.
- `get_paper_author`: one author's profile, chosen by their 0-based position in the author list plus their name as written. Use `get_author_profile` instead when you have the S2 author ID.
- `get_paper_recommendations`: up to 20 related papers with TLDRs.

## 4. Discussion

- `get_paper_comments` shows the ScholarXIV community discussion.
- `comment_on_paper` posts a comment as the user, visible to others. Only post when the user asks, show them the exact text first, and use `parent_id` to reply in a thread. `delete_comment` removes a comment they own.

## Summary format

Unless the user asks otherwise: one-sentence takeaway; problem; approach; key results (with numbers the paper reports); limitations; and how it relates to what the user is working on, if known. Cite the paper with its link.
