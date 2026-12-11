<p align="center">
  <img src="./assets/logo.svg" alt="Perigram" width="72" height="72" />
</p>

# Perigram Agent Skills & MCP Plugin

Official agent skills, operational rules, and Streamable HTTP Model Context Protocol (`MCP`) plugin for operating **Perigram** workspaces, typed CTS data models, role-distributed process workflows, procedural graphs, and plugins from **Google Antigravity** (and compatible MCP agents).

## Overview

Connecting Antigravity to your Perigram deployment exposes your organization's live workspace through `/api/mcp` under your own Personal Access Token (`pg_...`) permissions, paired with four domain skills:

- **`perigram-workspace`** — Inspect and author CTS classes, unified access policies, typed records, relations, state transitions, saved views, workspace pages, comments, change proposals, and sandboxed Code Mode scripts.
- **`perigram-processes`** — Design, edit, simulate in memory (`simulate_process_definition`), migrate, and activate role-distributed business workflows.
- **`perigram-graphs`** — Discover, author, validate, patch, and preview reusable parameterized `perigram.graph` procedural graphs.
- **`perigram-plugins`** — Manage installed plugins, publish sandboxed organization-local plugins (`publish_local_plugin`), and author `@perigram/plugin-sdk` packages.

---

## Prerequisites

1. Access to a running **Perigram** deployment (cloud or self-hosted) with the MCP API enabled for your organization.
2. A **Personal Access Token (`pg_...`)** created in **Perigram → Profile Settings → External Agents (MCP)**.
3. Your target workspace handle:
   - `org:<organization-username>` (for example `org:acme`) for a Team organization, or
   - `personal` for your Personal workspace.

---

## Installation

### Option 1 — Install via Antigravity CLI (from GitHub)

```bash
agy plugin install https://github.com/Perigram/skills
```

### Option 2 — Download Pre-Configured Bundle from Perigram

In your Perigram deployment, open **Profile Settings → External Agents (MCP)**:

1. Select your **Workspace** (`org:<username>` or `personal`) and choose **Compact tool profile** (`?tools=compact`, recommended).
2. Create a Personal Access Token (optional — if created right before downloading, the token is embedded directly in browser memory).
3. Click **Download Antigravity plugin** to save `perigram-antigravity-plugin.zip`, then extract it into `~/.gemini/config/plugins/`:

```bash
unzip ~/Downloads/perigram-antigravity-plugin.zip -d ~/.gemini/config/plugins/
```

---

## Configuration

When installed from GitHub or the Antigravity Marketplace, the plugin starts **disabled** until you fill in its three setup variables in **Antigravity → Customizations → Plugins → Perigram**:

| Variable | Required | Description | Example |
| --- | --- | --- | --- |
| `PERIGRAM_MCP_URL` | Yes | Full `/api/mcp` Streamable HTTP endpoint of your Perigram deployment. Append `?tools=compact` to keep the tool schema footprint small. | `https://your-perigram-host/api/mcp?tools=compact` or `http://localhost:3001/api/mcp?tools=compact` |
| `PERIGRAM_API_TOKEN` | Yes | Personal Access Token (`pg_...`) minted in Perigram Profile Settings. | `pg_a1b2c3...` |
| `PERIGRAM_SCOPE` | Recommended | Target workspace scope header (`X-Perigram-Scope`). Required when your account belongs to multiple workspaces. | `org:acme` or `personal` |

After saving the variables, toggle the **Perigram** plugin **on**. Verify active discovery at any time with:

```bash
agy plugin list
```

### Compact vs. Full Tool Profile

| Endpoint URL | Behavior |
| --- | --- |
| `/api/mcp?tools=compact` *(recommended)* | Exposes the core workspace, CTS class, process authoring/simulation, procedural graph, change proposal, plugin publishing, API bridge (`discover_capabilities`, `call_api`), and Code Mode (`run_workspace_script`) tools plus installed plugin tools. Every remaining authorized platform tool stays callable via `run_workspace_script` (`pg.tools()`, `pg.tool()`). |
| `/api/mcp` | Exposes the entire authorized platform and installed plugin tool catalog directly on `tools/list`. |

---

## Bundled Skills & Example Prompts

| Skill | Use when | Example prompt |
| --- | --- | --- |
| [`perigram-workspace`](./skills/perigram-workspace/SKILL.md) | Creating/updating CTS classes, querying or editing records, linking relations, advancing state transitions, building views/pages, or staging change proposals. | *"Inspect my Perigram workspace classes, pages, and pending proposals"* |
| [`perigram-processes`](./skills/perigram-processes/SKILL.md) | Designing or updating role-distributed workflows, running in-memory role/guard/event simulations, resolving status migration gates, and activating definitions. | *"Design a purchase-order approval workflow across Requester and Finance roles and simulate it before activating"* |
| [`perigram-graphs`](./skills/perigram-graphs/SKILL.md) | Reusing catalog graphs, discovering node operations, authoring parameterized `perigram.graph` documents with typed `entityRef` inputs, patching revisions, and previewing outputs. | *"Build and preview a parameterized procedural graph that summarizes open work orders by priority"* |
| [`perigram-plugins`](./skills/perigram-plugins/SKILL.md) | Installing/configuring marketplace plugins, publishing sandboxed organization-local plugins, or authoring `@perigram/plugin-sdk` packages and `surfaceContract: 5` UI surfaces. | *"Publish a local Perigram plugin with a pure pricing calculator node and an agent tool"* |

---

## Security & Governance

- **Delegated principal permissions:** Every MCP tool call executes under the Personal Access Token owner's live organization membership, role assignments, class/record policies, and field-level redaction rules.
- **Organization ceilings:** Organization administrators control which tool groups (`processAuthoring`, `graphAuthoring`, `instances`, `files`, `webSearch`, `externalMcp`) are enabled in AI settings.
- **Human-in-the-loop staging:** High-impact or batch record mutations can be staged through `create_proposal` (`change_proposals`) for human review and approval inside Perigram.
- **Sandboxed Code Mode:** `run_workspace_script` executes inside an isolated Node `worker_threads` + `vm` sandbox with call caps, wall-clock timeouts, optional `readOnly: true` mode, and zero direct network or filesystem access.
- **Revocation:** Revoke any Personal Access Token immediately from **Perigram → Profile Settings → External Agents (MCP)**.

---

## Troubleshooting

- **Plugin stays disabled after install:** Open **Antigravity → Customizations → Plugins → Perigram**, fill in `PERIGRAM_MCP_URL`, `PERIGRAM_API_TOKEN`, and `PERIGRAM_SCOPE`, then switch the plugin on.
- **`401 Unauthorized`:** Confirm `PERIGRAM_API_TOKEN` is a valid, unrevoked `pg_...` token (enter the raw token without a `Bearer ` prefix — `mcp_config.json` adds `Bearer ` automatically).
- **`Organization scope required` error:** Your account has multiple active workspaces (for example a Personal workspace and one or more Team organizations). Set `PERIGRAM_SCOPE` to `org:<organization-username>` or `personal` (using one of the handles listed in the error message).
- **`403 Organization membership is required`:** Verify the organization username in `PERIGRAM_SCOPE` matches an active membership for your account.
- **Transport probes (`GET /api/mcp` returning `405`):** Expected behavior for Perigram's stateless Streamable HTTP MCP endpoint; JSON-RPC traffic runs over `POST /api/mcp`.

---

## License

[MIT](./LICENSE)
