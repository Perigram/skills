---
name: perigram-wiki-curator
description: Process raw inbox items (notes, links, transcripts, files, messages) into a structured, interlinked Perigram wiki using typed CTS classes, real ref links, provenance, change proposals, and periodic lint audits.
---

# Perigram Wiki Curator (Inbox to Wiki)

Use this workflow when triaging an inbox into a compounding Perigram knowledge base, defining or refining a wiki ontology, answering questions from compiled wiki pages, or auditing wiki health.

## Architecture (3 Layers in Perigram)

Map the LLM-Wiki pattern onto native Perigram primitives:

1. **Inbox / Raw Sources** — Immutable source records (e.g., `Source` class with lifecycle `inbox` → `triaged` | `needs_review` | `archived`), linked by typed fields:
   - `ref` (`accepts: ["page"]`) for internal Perigram pages — store real page references, not plain-text page titles.
   - `url` / `string` only for external URLs or raw external citations.
   - `blob` for attached source files.
   - Preserve raw source content verbatim.
2. **Compiled Ontology & Wiki** — Separate real-world domain entities from abstract concepts:
   - Reuse existing workspace classes (`Client`, `Project`, `Supplier`, `City`, `Product`, etc.) instead of duplicating them.
   - Declare a dedicated normalized CTS class for any recurring real-world entity type (e.g., building complex, regulation, partner) with typed fields (`ref`, `enum`, `instant`, `quantity`, `money`) and provenance `ref` links back to `Source`.
   - Keep concept/wiki-term classes strictly for abstract concepts, terms, and procedures — never use catch-all categories (like `Objects` or `Entities`) inside a concept class.
   - Pair classes with workspace pages (`Wiki Index`, synthesis pages, append-only `Wiki Log`) embedding live records via `embedReference` and `embedView`.
3. **Schema & Governance** — Live class declarations (`list_types`) plus an optional `Wiki Schema` page documenting conventions, alias rules, and review thresholds. Stage ambiguous, destructive, or batch edits through `create_proposal` for human sign-off.

## 1. Survey & Propose Ontology (Before Creating Anything)

1. Read **all** existing classes without truncation (`list_types`, falling back to `run_workspace_script` if output truncates) and call `list_pages({ health: true })`.
2. Reuse existing workspace classes and pages. Address every class, field, state, relation, view, and page by its human display name.
3. Propose the exact class list, typed fields (using `ref` for every internal class/page link), state transitions, and sidebar placement (`parentId`) **before** calling `upsert_class` or ingesting records.
4. Keep the set minimal and normalized:
   - `Source` (`item`): `name` (identifier), `type` (`enum`), `page` (`ref`, `accepts: ["page"]`), `url` (`string` for external links), `capturedAt` (`instant`), `rawText` (`string`), `attachment` (`blob`), `summary` (`string`), `stateMachine` (`inbox` → `triaged` | `needs_review` | `archived`).
   - Abstract concept class (concepts, terms, and procedures only): `name` (identifier), `aliases` (`list` of `string`), `summary` (`string`), `sources` (`ref`, `accepts: ["Source"]`, `multiple: true`), and self-relation `related`.
   - Separate typed classes for distinct real-world entities (with typed `ref` links to existing lookup classes such as `City`, `Supplier`, or `Source`).
5. Address any `warnings[]` returned by `upsert_class` (such as `SCHEMA_STRING_MATCHES_EXISTING_CLASS`, `SCHEMA_DUPLICATE_STATUS_FIELD`, or `SCHEMA_PLAIN_NUMBER_QUANTITY_OR_MONEY`) before ingesting records.
6. Create `Wiki Index`, `Wiki Schema`, and `Wiki Log` via `create_page`, and nest wiki class-bound pages cleanly under the `Wiki Index` section page via `update_page({ parentId })` so the sidebar stays organized.

## 2. Ingest Inbox Items

Process unprocessed items in small, verifiable batches (`run_workspace_script` when handling more than three items):

1. **Read unprocessed items** via `list_instances` (filtered to the inbox state), `get_instance`, `read_record_comments`, or `get_page` (using the typed `ref` link).
2. **Classify each extracted item correctly**:
   - Concrete entity → existing domain class or its own typed entity class.
   - Concept, term, or procedure → concept class.
   - Binding rule or policy → decision class.
   - Contradiction or missing verification → flag explicitly, do not silently overwrite.
3. **Deduplicate & converge before creating**:
   - Run `search_instances` (scoped with `types`) and `plugin__ai__retrieve_knowledge` (when workspace embeddings are configured) to catch paraphrases and inflected forms.
   - Match case-insensitively on `name` and `aliases`; update or link existing records rather than duplicating.
   - Keep `name` canonical and concise; put dates, cities, addresses, statuses, and sources in typed fields.
4. **Preserve provenance & link graph**:
   - Attach every derived entity, concept, or decision back to its `Source` record via typed `ref` (`sources`) or `link_instance_relation`.
   - Update synthesis pages via `update_page` (`appendMarkdown`, `embedReference`, `embedView`).
5. **Triage & stage safely**:
   - High-confidence additive updates: apply and transition `Source` to `triaged`.
   - Ambiguous merges, contradictions, schema changes, or batch updates: stage via `create_proposal`, transition `Source` to `needs_review`, and add a short `post_record_comment`.
6. **Append changelog entry**: update `Wiki Log` via `update_page({ appendMarkdown })` with date, processed sources, created/updated records, flagged contradictions, and queued proposals.

## 3. Query from the Compiled Wiki

1. Start from `Wiki Index` (`get_page`), `search_instances`, and `plugin__ai__retrieve_knowledge` (when configured).
2. Follow typed `ref` links and `embedReference` targets before opening raw `Source` records.
3. Cite exact wiki page titles and `Source` record titles, and note gaps where no source supports a claim.

## 4. Lint & Maintain Wiki Health

Run periodically with `readOnly: true` first in `run_workspace_script`:

1. Call `list_pages({ health: true })` to detect stale embeds (`staleEmbeds`).
2. Audit wiki classes for duplicates, misplaced real-world entities inside concept classes, plain-text references that match existing classes, orphans, missing `Source` provenance, contradictions, and stuck `inbox` / `needs_review` items.
3. Check `list_proposals` for pending reviews.
4. Report a concise summary; stage cleanup edits through `create_proposal`.
