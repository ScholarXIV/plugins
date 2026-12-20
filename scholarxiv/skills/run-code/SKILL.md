---
name: run-code
description: Run code in ScholarXIV cloud sandboxes and on a cloud computer. Use when the user wants to run an experiment, script, notebook-style analysis, benchmark or server in a private Linux machine, reproduce a paper's code, make plots or tables for a paper, or use a real browser or desktop app in the cloud.
---

# Run code

Sandboxes are private Linux machines on plans that include Sandboxes. Starting one books minutes from the user's monthly quota.

## Before starting

- `get_sandbox_usage` shows minutes used and left; `list_sandboxes` shows machines already running (reuse one instead of starting another).
- `list_sandbox_templates` lists machine sizes and saved sandboxes; ones the plan can't start say why.
- Tell the user the template and minutes you will book and get a yes before `start_sandbox`.

## Work

- `start_sandbox` returns an id. `on_timeout: "pause"` keeps files when time runs out instead of ending the machine.
- `run_in_sandbox` runs a bash command and returns stdout, stderr and the exit code when it exits. `timeout_seconds` stops it (exit code 124). A non-zero exit is a result to read, not a tool failure.
- Long jobs and servers: `start_process` returns at once; read with `get_process_output` (pass `next_offset` to get only new output); `stop_process` ends it.
- Files: `write_sandbox_file`, `read_sandbox_file`, `list_sandbox_files`, `search_sandbox_files`.
- `get_sandbox` shows time left, open ports with public preview URLs, resource use and logs.
- `control_sandbox` pauses (stops the clock, keeps files), resumes, extends or renames.

## A real browser or desktop

`start_computer` starts a Linux desktop with Firefox (it books minutes: confirm first) and `use_computer` acts on it, returning a screenshot after each action. Prefer `run_in_sandbox` when a command does the job.

## Finishing

- Move results into a paper with `copy_sandbox_file_to_write`, or attach the code and data to a Journal paper with `attach_journal_bundle` (see `write-and-publish`).
- `kill_sandbox` when done: its files are gone for good, so check nothing is still needed and say so.
