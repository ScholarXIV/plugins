---
name: figures-and-models
description: Draw diagrams and figures with Mermaid on ScholarXIV, transcribe audio, and pick or run AI models through the ScholarXIV Model Router. Use when the user wants a flowchart, architecture, sequence or other Mermaid diagram (to look at, save, share or put in a paper), a transcript of a recording, or advice on which model should answer a prompt.
---

# Figures, transcripts and the Model Router

## Mermaid diagrams

- `render_mermaid` checks the source draws and returns SVG or PNG; on failure it returns the parse error with its line. Fix and render again before showing the user.
- `save_mermaid_diagram` saves it to the user's editor (or updates `diagram_id`); `shared: true` makes a public view link, so confirm first. `list_mermaid_diagrams`, `get_mermaid_diagram`, `delete_mermaid_diagram` (permanent: confirm).
- `export_mermaid_to_write` puts a diagram into a Write project as a figure and returns the LaTeX to paste (see `write-and-publish`).

## Transcription

`transcribe_audio` turns speech in an audio file (up to 10 MB) into text, from base64 audio or an upload's `attachment_id`. It counts toward the plan's daily dictation minutes.

## Model Router

- `route_model` says which model should answer a prompt, with fallbacks, task and estimated cost, without running it.
- `router_chat_completion` runs it: `model: "auto"`, `"auto:cheap"` or `"auto:quality"` lets the router pick; a concrete model id runs that model if the plan allows. It spends the plan's allowance.
- `router_feedback` reports how a decision worked out, with the `decision_id`.
