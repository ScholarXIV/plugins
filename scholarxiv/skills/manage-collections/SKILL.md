---
name: manage-collections
description: Organize papers into ScholarXIV collections. Use when the user wants to save papers into a reading list or collection, build or share a bibliography for a project or team, browse or join public collections, or manage collection members and share links.
---

# Manage collections

A collection is a named list of papers with an owner, optional editors and viewers, tags, and public or private visibility.

## Common tasks

| Task | Tools |
| --- | --- |
| The user's collections and their role in each | `list_collections` |
| Open one | `get_collection_detail` (details plus papers) or `get_collection_papers` |
| Start one | `create_collection` (the user becomes owner) |
| Add or remove papers | `add_paper_to_collection`, `remove_paper_from_collection` (owner or editor) |
| Rename, retag, change visibility | `update_collection` (owner or editor) |
| Find public collections | `search_collections` (by topic), `discover_collections` (random), `get_recommended_collections` (from their bookmarks and likes) |
| Join or leave | `join_collection` (as viewer), `leave_collection` (owners delete instead) |
| Share | `generate_share_token`, `revoke_share_token` (owner or editor) |
| Members | `get_collection_members`, `update_member_role`, `remove_member` (owner only) |
| Delete | `delete_collection` (owner only; removes all papers and members) |

## Building a collection from a search

1. Find papers (`find-papers`) and show the list.
2. Check `list_collections` for one that already fits before creating a new one.
3. Create it if needed, with a clear title and short description; private unless the user asks for public.
4. Add the papers the user approved, then report how many were added and the collection's link if the tool returned one.
5. To cite the whole list, pass its paper IDs to `export_citation`.

## Be careful with

- `delete_collection`, `remove_member` and `revoke_share_token` cannot be undone. Confirm first, naming the collection or person.
- Making a collection public or creating a share link exposes it to others: confirm first.
- Paper IDs must come from tool results, never be guessed.
