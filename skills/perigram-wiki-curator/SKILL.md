---
name: perigram-wiki-curator
description: Process raw inbox items (notes, links, transcripts, files, messages) into a structured, interlinked Perigram wiki with explicit CTS ontology, provenance links, change proposals, and periodic lint audits.
---

# Perigram Wiki Curator (Inbox to Wiki)

Use this workflow when triaging an inbox into a compounding Perigram knowledge base, defining or refining a wiki ontology, answering questions from compiled wiki pages, or auditing wiki health.

## Architecture (3 Layers in Perigram)

Map the LLM-Wiki pattern onto native Perigram primitives:

1. **Inbox / Raw Sources** — Immutable source records (e.g., `Source` or `Inbox Item` class with raw text, URL, or attached file, capture timestamp, and lifecycle state `unprocessed` → `processed` | `needs_review` | `archived`), or an `Inbox` page whose blocks await triage. Preserve the raw source verbatim.
2. **Compiled Ontology & Wiki** — Typed CTS classes (`Entity`, `Concept`, `Decision`, `Organization`, `Person`, `Project`, etc., reusing whatever classes the workspace already declares) linked via typed `ref` fields and `edges.children` / `edges.relations`, paired with workspace pages (`Wiki Index`, topic synthesis pages, and an append-only `Wiki Log` page) embedding live records via `embedReference` and `embedView`.
3. **Schema & Governance** — The live class declarations (`list_types`) plus an optional `Wiki Schema` page recording naming conventions, alias rules, allowed relation types, and review thresholds. Stage ambiguous, destructive, or high-volume edits through `create_proposal` for human sign-off.

## 1. Survey & Bootstrap Ontology

1. Call `list_types` and `list_pages` (`{ health: true }` when auditing) to inspect existing classes, relations, state vocabularies, and pages.
2. Reuse existing workspace classes and pages. Address every class, field, state, relation, view, and page by its human display name.
3. If the workspace has no source/wiki structure yet, propose or declare the smallest normalized set via `upsert_class` (`organizations:admin`):
   - `Source` (`item`): `name` (identifier), `sourceType` (`enum`: note, article, transcript, message, file, meeting), `origin` (`string`), `capturedAt` (`instant`), `rawText` / attachment (`blob`), `summary` (`string`), `stateMachine` (`inbox` → `triaged` → `archived`, plus `needs_review`).
   - Core knowledge classes (e.g., `Concept`, `Entity`, `Decision`) each with `name` (identifier), optional `aliases` (`list` of `string`), `summary` (`string`), and typed `ref` links to `Source` records (`sources`, `multiple: true`) and peer classes (`related`).
   - Lookup classes instead of duplicated free-text or growing enums whenever a dimension is shared across multiple classes.
4. Create `Wiki Index` (overview page with `embedView` blocks for key classes and links to hub pages) and `Wiki Log` (append-only changelog page) via `create_page` if absent.

## 2. Ingest Inbox Items

Process unprocessed items in small, verifiable batches (`run_workspace_script` when handling more than three items):

1. **Read unprocessed items** via `list_instances` (filtered to the inbox/unprocessed state), `get_instance` (including overlay prose), `read_record_comments`, or `get_page` for an inbox page.
2. **Extract structured facts**:
   - Concise summary (1–3 sentences)
   - Referenced entities, concepts, people, projects, and decisions
   - Open questions, action items, and any claim that contradicts existing wiki knowledge
3. **Deduplicate & converge before creating**:
   - Call `list_instances` / `search_instances` against target classes and match case-insensitively on `name` and `aliases` (including typos and word forms).
   - Update or link existing records; create a new record only when genuinely absent.
   - Keep record `name` canonical and focused on the entity itself; store metadata (dates, owners, categories, sources) in typed fields.
4. **Preserve provenance & link graph**:
   - Attach every derived fact or updated entity/concept back to its `Source` record via `link_instance_relation` or `sources` `ref` field.
   - Update related synthesis pages via `update_page` (`appendMarkdown` or `embedReference` / `embedView`), preserving existing prose and noting contradictions explicitly rather than silently overwriting prior facts.
5. **Triage & stage safely**:
   - For high-confidence, additive updates: apply with `create_instance` / `upsert_instance` / `update_instance` / `link_instance_relation`, then call `transition_instance` to move the `Source` record to `triaged` / `processed`.
   - For ambiguous merges, contradictions, schema changes, or batch updates requiring sign-off: stage with `create_proposal`, leave the source in `needs_review`, and add a short `post_record_comment` explaining what needs human confirmation.
6. **Append changelog entry**: update `Wiki Log` via `update_page` (`appendMarkdown`) with date/timestamp, processed source titles, created/updated records and pages, flagged contradictions, and queued proposals.

## 3. Query from the Compiled Wiki

1. Start from `Wiki Index` (`get_page`) and targeted `search_instances` / `list_instances` queries against compiled wiki classes.
2. Follow `ref` links and `embedReference` targets to gather connected context before opening raw `Source` records.
3. Cite exact wiki page titles and `Source` record titles in the answer, and flag gaps where no compiled source supports a claim.

## 4. Lint & Maintain Wiki Health

Run periodically (or on request) with `readOnly: true` first in `run_workspace_script`:

1. Call `list_pages({ health: true })` to detect stale `view` or `reference` embeds (`staleEmbeds`).
2. Inspect wiki classes for:
   - **Duplicates**: near-identical titles or overlapping `aliases`
   - **Orphans**: records with zero incoming/outgoing links and pages unlinked from `Wiki Index`
   - **Missing provenance**: knowledge records lacking any linked `Source`
   - **Contradictions**: conflicting facts recorded across linked sources
   - **Stuck inbox items**: `Source` records left in `inbox` or `needs_review`
3. Check `list_proposals` for pending reviews.
4. Report a concise health summary; stage merges, archive transitions, and cleanup edits through `create_proposal` rather than deleting records silently.
