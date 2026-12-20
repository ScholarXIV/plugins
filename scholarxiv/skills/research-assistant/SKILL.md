---
name: research-assistant
description: Ask the ScholarXIV research agent for a literature synthesis. Use when the user wants a research question answered from the literature, a mini literature review, deep research, an explanation of a field grounded in papers, open problems or research directions, to discuss their own files with the agent, or to continue, rename, share or tidy up previous ScholarXIV chats.
---

# Research assistant

`research_chat` runs ScholarXIV's research agent over the literature and returns a synthesized, cited answer. Use it when many papers need weighing together. For "find me papers on X", use `find-papers`: it is faster and returns the papers themselves.

## Asking

- Pass the user's question with the context that matters: field, time range, what they already know, what the answer is for.
- Long questions: start with `background: true`, tell the user it is running, then call `get_agent_run` with `wait_seconds` to collect the answer. `cancel_agent_run` stops a run they no longer need; `list_chat_runs` lists runs.
- `selected_papers` focuses the answer on papers from earlier results (titles, IDs or abstracts); `collection_ids` (up to five) asks about the user's collections.
- `is_deep_research: true` runs a longer multi-step analysis (Plus and above); start it in the background.
- `list_models` shows which models the user's plan can pass as the model.
- Files: `upload_file` (up to 4 MB, base64) or `create_upload` → PUT → `complete_upload` for larger files, then pass the attachment ids as `attachment_ids`.
- Follow up in the same conversation by passing the `chat_id` it returned.

## Answering the user

- Relay the answer faithfully with its citations and links. Do not add papers or numbers it did not cite.
- If the user will rely on a specific claim, check it with `get_paper` or `get_paper_full_text` (`read-paper`) before presenting it as settled.
- Offer to save the cited papers to a collection (`manage-collections`) or cite them (`export_citation`).

## Chats

- `list_chats`, `get_chat_history`: find and read earlier conversations.
- `create_chat`, `update_chat`: start or rename a conversation.
- `share_chat` makes a public read-only link and `get_chat_share` reads its state; confirm before sharing. `unshare_chat` removes the link.
- `delete_chat` permanently deletes a conversation: only when the user asks, naming the chat.
