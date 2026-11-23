---
name: research-assistant
description: Ask the ScholarXIV research assistant for a literature synthesis. Use when the user wants a research question answered from the literature, a mini literature review, an explanation of a field or concept grounded in papers, open problems or research directions, or wants to continue a previous ScholarXIV chat.
---

# Research assistant

`research_chat` runs the ScholarXIV AI over its paper index and returns a synthesized answer. Use it for questions that need many papers weighed together. For "find me papers on X", use the `find-papers` skill instead: it is faster and returns the papers themselves.

## Asking

- Pass the user's question with the context that matters: field, time range, what they already know, and what the answer is for.
- For long questions, start the run with `background: true`, then call `get_agent_run` with `wait_seconds` to collect the answer. Tell the user it is running rather than going silent. `cancel_agent_run` stops a run the user no longer needs.
- Pass papers the answer should focus on in `selected_papers` (titles, IDs or abstracts from earlier tool results).
- `is_deep_research: true` runs a longer multi-step analysis (Plus and Pro). Use it when the user asks for a thorough review, and start it with `background: true`.
- To follow up in the same conversation, pass the `chat_id` it returned; `list_chats` and `get_chat_history` find earlier conversations.

## Answering the user

- Relay the assistant's answer faithfully, keeping its citations and links. Do not add papers or numbers it did not cite.
- If the user will rely on a specific claim, check it with `get_paper` or `get_paper_full_text` (see the `read-paper` skill) before presenting it as settled.
- Offer to save the cited papers to a collection (`manage-collections`).

## Housekeeping

`delete_chat` permanently deletes a conversation; only call it when the user asks, naming the chat.
