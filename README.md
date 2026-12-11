# Perigram Agent Skills & MCP Plugin

Official agent skills and Streamable HTTP Model Context Protocol (`MCP`) plugin for operating **Perigram** workspaces, typed CTS data, role-distributed process workflows, procedural graphs, and plugins.

## Install in Google Antigravity

```bash
agy plugin install https://github.com/Perigram/skills
```

Or download a pre-configured `perigram-antigravity-plugin.zip` directly from **Perigram → Profile Settings → External Agents (MCP)** with your deployment URL, workspace scope, and Personal Access Token pre-filled.

## Setup

1. In your Perigram deployment, open **Profile Settings → External Agents (MCP)** and create a Personal Access Token (`pg_...`).
2. In Antigravity, open **Customizations → Plugins → Perigram** and fill in:
   - `PERIGRAM_MCP_URL` — full `/api/mcp` endpoint URL of your Perigram instance (for example `https://your-perigram-host/api/mcp?tools=compact` or `http://localhost:3001/api/mcp?tools=compact`)
   - `PERIGRAM_API_TOKEN` — your `pg_...` Personal Access Token
   - `PERIGRAM_SCOPE` — `org:<organization-username>` for a Team organization, or `personal` for your Personal workspace
3. Enable the **Perigram** plugin.

## Bundled Skills

| Skill | Capabilities |
| --- | --- |
| `perigram-workspace` | CTS classes and access policies, typed records, relations, state transitions, saved views, workspace pages, change proposals, and sandboxed Code Mode (`run_workspace_script`). |
| `perigram-processes` | Draft-first role-distributed workflow composition (`compose_process_definition` blueprints), in-memory simulation (`simulate_process_definition`), status migrations, and activation. |
| `perigram-graphs` | Parameterized procedural `perigram.graph` catalog reuse, port discovery, preflight validation, revision-checked patching, and effect-free server previews. |
| `perigram-plugins` | Marketplace/installed plugin management, sandboxed organization-local plugin publishing (`publish_local_plugin`), and `@perigram/plugin-sdk` package authoring. |

## License

MIT
