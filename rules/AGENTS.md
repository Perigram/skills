# Perigram Agent Rules

Apply these operational laws whenever calling `perigram` MCP tools:

- **Name-first addressing**: Address classes, fields, states, relations, roles, members, workspace pages, saved views, process definitions, and graphs by their human display names; keep database ObjectIds, `t-...` type slugs, and wire tool names confined to tool arguments.
- **Delegated principal safety**: Every MCP call executes under the authenticated Personal Access Token owner's live organization and record permissions; respect permission errors and stage high-impact batch record mutations through `create_proposal` when human review is expected.
- **Code Mode and long-tail discovery**: Under `?tools=compact` or during multi-step audits and bulk edits exceeding three items, call `run_workspace_script` (`await pg.tools("keyword")`, `await pg.tool(name, args)`, `await pg.api(method, path, opts)`) or `discover_capabilities` + `call_api` to inspect and execute the full platform catalog in one round.
- **Draft-first authoring**: Validate and simulate process definitions (`simulate_process_definition`) and preflight procedural graphs (`validate_graph`) in memory before activating workflows or embedding outputs onto workspace pages.
