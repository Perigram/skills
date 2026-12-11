---
name: perigram-workspace
description: Query, author, and organize Perigram workspace data — CTS classes and policies, typed records, relations, state transitions, saved views, workspace pages, comments, change proposals, and sandboxed Code Mode scripts.
---

# Perigram Workspace, Data & Pages

Use this workflow whenever inspecting or mutating records, schemas, pages, views, comments, or proposals in a connected Perigram workspace.

## 1. Survey Workspace Context

1. Call `list_types` to read declared CTS classes, field descriptors (`unit`, `values`, `accepts`, `identifier`), state vocabularies, containment `children`, and unified `policy` rules.
2. Call `list_pages` (pass `{ health: true }` when auditing stale embeds) and `list_my_work` to inspect the workspace page tree, assigned records, and pending change proposals.
3. Address classes, fields, states, relations, roles, members, views, and pages by human display names across all tool calls.

## 2. Author or Update CTS Classes

1. Call `upsert_class` (`organizations:admin`) to create or evolve an organization class (`class: "item" | "group" | "process"`, `name`, `glyph`, `fields`, `stateVocabulary`, `stateMachine`, `policy`, and optional `migrate` steps when changing live schemas).
2. Choose exact semantic field bases:
   - `string` (mark one primary human title field `identifier: true`), `number`, `boolean`, `instant`
   - `quantity` paired with a valid CTS `unit`
   - `enum` paired with `values`
   - `person` for organization member assignments
   - `ref` paired with `accepts` naming target class display names or slugs
   - `blob` for file attachments
3. Call `update_class_policy` for standalone access-rule updates across `org`, `role`, `dynamic`, and `user` tiers.

## 3. Operate Records, Relations & State Machines

1. Read records via `list_instances` (supports `query`, `state`, `lineage.<key>`, `fields.<key>`, and `includeCount: true`), `search_instances` (includes record overlay prose), and `get_instance` (returns fields, overlay markdown/embeds, and recent comments).
2. Mutate single records via `create_instance`, `upsert_instance`, `update_instance`, `link_instance_relation`, and `unlink_instance_relation` — linking real members (`list_members`) and target records by title or handle.
3. Advance record lifecycles by checking `list_transitions` (or compiled `list_actions` → `run_action`) and calling `transition_instance` (supplying `assignUserIds` when a transition declares handoff assignment).
4. Stage reviewable mutations via `create_proposal` (`list_proposals` to inspect queue state) whenever the user asks for proposed changes or human sign-off.

## 4. Compose Workspace Pages & Saved Views

1. Create or update saved collection views (`create_view`, `update_view`) with `projection`, `filters`, `sort`, `fields`, and `groupBy` before embedding live tables or boards.
2. Build rich operational documents with `create_page` and `update_page` combining `markdown` / `appendMarkdown` with live workspace blocks (`embedView`, `embedGraph` with `parameters`, `embedReference`, `embedFile`, `embedChat`, `appendBlocks`).

## 5. Run Multi-Step Audits & Bulk Edits in Code Mode

For multi-record audits, cross-class joins, bulk edits above three records, or calling long-tail platform routes under `?tools=compact`, invoke `run_workspace_script`:

```javascript
const { types } = await pg.tool('list_types', {});
const catalog = await pg.tools('proposal');
return { classCount: types.length, matchingTools: catalog.map(t => t.name) };
```

Pass `readOnly: true` during inspection passes, and wrap per-record mutations inside `try { ... } catch (err) { ... }` blocks so partial errors return structured summaries.
