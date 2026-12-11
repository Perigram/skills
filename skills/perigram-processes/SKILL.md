---
name: perigram-processes
description: Design, edit, simulate, migrate, and activate role-distributed Perigram process definitions and business workflows over CTS classes, state machines, CEL guards, actions, and triggers.
---

# Perigram Process & Workflow Authoring

Follow the draft-first `vocabulary → compose → simulate → migrate → activate` loop whenever creating or modifying Perigram workflows.

## 1. Load Vocabulary & Existing Definitions

1. Call `get_authoring_vocabulary` first to load organization roles, class laws (`item`, `group`, `process`), field bases, quantity `units`, and gesture grammar. Request `detail: "palette"` when wiring installed plugin services or `detail: "configSchema"` when configuring specialized process nodes.
2. Call `list_process_definitions` and `list_roles` (plus `list_process_templates` when starting from a built-in domain pack) to align with active organization roles and existing CTS classes (`list_types`).

## 2. Compose or Edit Draft Definitions

1. For new workflows or structural designs, call `compose_process_definition` with a declarative `blueprint` (`applyAndValidate: true` by default):
   - Distribute actions and state transitions across real organization roles (creating missing roles via `create_role` when the domain requires distinct responsibilities).
   - Model containment hierarchies with `group` parent classes (`children` / `parent`) and peer references with `ref` / `person` fields.
   - Author explicit state machines (`initialState`, role-gated transitions with `guard` CEL expressions, `assign` handoffs, and per-state `fieldPolicy` visibility/editability rules).
   - Use `perigram.processes/value.evaluate@1` for single expressions and `perigram.processes/value.script@1` (`{ code, inputs, outputs }`) for pure scripted workflow dataflow transforms.
2. For surgical edits to an existing workflow, read its compact digest with `get_process_definition` (passing `nodeIds` or `section` as needed) and apply targeted gesture `steps` via `edit_process_definition` (`applyAndValidate: true`).
3. Call `sync_process_declarations` when reconciling manual CTS registry edits back onto the process canvas.

## 3. Simulate & Verify Before Activation

1. Run `simulate_process_definition` over representative `fixtures` to verify the compiled `roleMatrix`, record `access` assertions, `transition` legality and CEL `guard` outcomes, and dry-run `event` execution traces in memory.
2. Run `preview_process_definition` to inspect pure dataflow outputs, or `replay_process_definition` (`dryRun: true`) to test against stored `process_events` payloads.
3. Iterate on the draft until `validate_process_definition` and `simulate_process_definition` report zero errors.

## 4. Resolve Migration Gates & Activate

1. Ask for confirmation before calling `activate_process_definition` on workflows affecting live production records.
2. When `activate_process_definition` returns `{ activationBlocked: true, gate }` for status migrations on live instances, review the mapping options with the user, record the mapping via `declare_status_mappings`, and re-run `activate_process_definition`.
3. Inspect execution history post-activation with `list_workflow_runs` and `inspect_workflow_run`, and manage snapshots with `list_process_history` / `restore_process_version`.
