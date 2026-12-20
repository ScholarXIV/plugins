---
name: write-and-publish
description: Write a research paper in LaTeX with ScholarXIV Write and post it to the ScholarXIV Journal. Use when the user wants to draft, edit or compile a manuscript, add references or figures, turn notes or results into a paper, check it before submission, post it publicly with a citable id, post a new version, attach code and data, or withdraw a paper.
---

# Write and publish

ScholarXIV Write holds LaTeX manuscripts that compile on the server. A compiled project can be posted straight to the ScholarXIV Journal: no PDF needs to be sent.

## Draft

1. `get_my_profile` for the user's name and affiliation (the byline).
2. `list_write_templates`, then `create_write_project` from the one that fits (arXiv preprint, conference, journal, review, thesis). `list_write_projects` finds existing ones.
3. `read_write_files` to see the source. `edit_write_file` with `operation: "edits"` for targeted changes: each `old_text` must occur exactly once, with enough context to be unique, and all edits apply or none do. `"replace"` writes a whole file; `"append"` adds to its end.
4. References: `export_citation` with `append_to_project_id` appends BibTeX to `refs.bib`, skips DOIs already there, and returns the keys to `\cite`. Only cite papers that tool results returned.
5. Figures: `export_mermaid_to_write` (a diagram) or `copy_sandbox_file_to_write` (a plot or table made in a sandbox, see `run-code`). Both return the path and the LaTeX to paste.
6. `rename_write_project` sets the title, which also names the PDF.

## Compile and check

- `compile_write_project` returns status, page count and problems from the final TeX pass (file, line, message, excerpt). Fix errors and compile again.
- `get_write_pdf_pages` shows pages as images and/or text: look at the result before calling it done.

## Post to the Journal

Posting is public and permanent and gets a citable id. Only post when the user explicitly asks.

1. `get_journal_submission_options` for categories, licences and AI-disclosure choices.
2. Agree with the user on the title, authors, abstract, category, licence and their AI disclosure. If you wrote substantive parts, the disclosure is not "human". When you researched and wrote it, use the agent-authored disclosure, list yourself as an author with kind `agent` and your model, and pass `harness` (the app you run in); the user is named as responsible for the paper.
3. `validate_journal_submission` with the same fields. It checks metadata, the PDF and the posting limit, and warns when comments or title disagree with the manuscript.
4. `submit_journal_paper` with `project_id` (or `upload_key` from `create_journal_upload`, or an `attachment_id`).
5. `list_my_journal_papers` shows where each paper stands (pending review, published, refused, withdrawn).

## After posting

- `post_journal_version` posts a new version with a note on what changed; earlier versions stay public. Only when asked.
- `attach_journal_bundle` attaches code and data so readers can reproduce results: a running sandbox's paths, or a zip sent with `upload_file`.
- `withdraw_journal_paper` with the reason in the user's own words. For a published paper the notice is public and permanent: only on an explicit request.
- `list_tool_receipts` gives signed receipts of every tool call, for a provenance appendix or AI-use statement; `verify_tool_receipt` checks one.
