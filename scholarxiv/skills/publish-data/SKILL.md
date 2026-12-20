---
name: publish-data
description: Find, preview and publish datasets and models on ScholarXIV Datasets. Use when the user wants to look inside a dataset hosted on ScholarXIV (sx.ds ids), publish a dataset or model with a citable id, or add files to one they own.
---

# Publish data

## Look at a dataset

`preview_hosted_dataset` shows a ScholarXIV dataset's card, files and rows of one file (CSV, TSV, JSON, JSON lines, Parquet). `query` searches every row of the file; `offset` and `limit` page through rows or matches.

## Publish

Publishing is public (unless marked private) and gets a citable id. Only when the user asks, with their own title, description, licence and other metadata.

- Dataset: `publish_dataset`. The user must confirm the data has no personal information they may not share (`pii_attested`).
- Model: `publish_model`. The user must confirm they have the right to share the weights (`rights_attested`).
- Large files: declare each with its size, PUT each file to the URL returned, then `finish_dataset_upload` with the id. Uploads expire after an hour.
- `add_dataset_files` adds or replaces files on a dataset or model the user owns.
- A fine-tuning dataset can be published without re-uploading with `publish_finetune_dataset_to_datasets` (see `fine-tune-models`).
