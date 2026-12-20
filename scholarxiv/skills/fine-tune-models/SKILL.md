---
name: fine-tune-models
description: Fine-tune, evaluate, serve and share language models with ScholarXIV, on the user's own Tinker account (LoRA) or Prime Intellect account (full-parameter and RL training). Use when the user wants to build a training dataset, start or watch a training run, chat with or evaluate a fine-tuned model, compare versions, deploy a checkpoint, push weights to Hugging Face, or browse and publish to the fine-tuning showcase.
---

# Fine-tune models

Fine-tuning needs a plan with Fine-tuning, and the user's own Tinker key (LoRA) or Prime Intellect key (Training), saved once on the ScholarXIV site. Keys are never passed through tools. Runs spend the user's own credits: confirm costs before starting anything.

## Tinker (LoRA fine-tuning)

1. `get_finetune_settings` first: connected accounts, run defaults and the monthly spending limit. `update_finetune_settings` only when asked.
2. Data: `save_finetune_dataset` (rows; `update_finetune_dataset` to append), `build_dataset_from_library` (from the user's bookmarked papers), or `search_hugging_face` for a dataset to start from. `list_finetune_datasets` / `get_finetune_dataset` to inspect.
3. `list_finetune_base_models` for models, prices and presets.
4. `start_finetune_run` with `dry_run: true` to get the cost, show it, and start for real only after the user agrees.
5. `get_finetune_run` until it has an adapter (`chart: true` returns the training curves as an image). `control_finetune_run` stops (saves the adapter), kills, or continues a run.
6. Use it: `chat_with_finetune`, `complete_with_finetune` (raw text), `decide_with_finetune` (calibrated decision runs). `get_finetune_serving` / `set_finetune_serving` for production serving.
7. Evaluate: `list_finetune_benchmarks`, then `evaluate_finetune`; follow with `get_finetune_evaluation` and pause, resume or end with `control_finetune_evaluation`. `save_finetune_benchmark` adds a custom benchmark.
8. Improve: `start_finetune_run` with `from_run` trains the next version from that run's weights; evaluate it on the same benchmark and `compare_finetune_versions`. `compare_finetune_runs` compares any runs.
9. Keep or share: `archive_finetune_run` (weights off Tinker), `push_finetune_to_hub` (Hugging Face), `share_finetune_run` (public page with curves and settings, never data or weights). Storage: `get_tinker_storage`, `cleanup_tinker_checkpoints`.

## Prime Intellect (full-parameter and RL training)

1. `get_training_account` (key, wallet, settings) and `discover_training_options` (GPUs with prices, servable models).
2. `start_training_run` is billed per GPU-hour to the user's Prime wallet: agree on mode, data, GPUs and budget first.
3. Follow with `get_training_run`, `get_training_logs`, `get_training_samples` (RL rollouts); `control_training_run` stops, pauses or resumes.
4. Serve and test: `deploy_training_checkpoint` (billed until deleted; confirm), `chat_with_training_endpoint`, `start_training_evaluation`; `delete_training_endpoint` when finished.

## Showcase

`browse_showcase` and `get_showcase_item` explore public models, datasets and benchmarks; `copy_from_showcase` copies a dataset or benchmark; `react_to_showcase` likes or bookmarks. `publish_to_showcase` makes one of the user's items public: only when they ask.

## Be careful with

Anything that spends credits or GPU-hours, deletes runs, datasets, checkpoints or endpoints, or makes something public: state what will happen and wait for a clear yes.
