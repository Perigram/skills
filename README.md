<p align="center">
  <img src="./assets/logo.svg" alt="Perigram" width="72" height="72" />
</p>

# Perigram Agent Skills & MCP Plugin

Official agent skills, operational rules, and Streamable HTTP Model Context Protocol (`MCP`) plugin for operating **Perigram** (`https://perigram.co`) workspaces, typed CTS data models, role-distributed process workflows, procedural graphs, and plugins from **Google Antigravity** (and compatible MCP agents).

## Overview

Connecting Antigravity to Perigram exposes your active workspace over `https://perigram.co/api/mcp?tools=compact` under your own Personal Access Token (`pg_...`) permissions, paired with four domain skills:

- **`perigram-workspace`** — Inspect and author CTS classes, unified access policies, typed records, relations, state transitions, saved views, workspace pages, comments, change proposals, and sandboxed Code Mode scripts.
- **`perigram-processes`** — Design, edit, simulate in memory (`simulate_process_definition`), migrate, and activate role-distributed business workflows.
- **`perigram-graphs`** — Discover, author, validate, patch, and preview reusable parameterized `perigram.graph` procedural graphs.
- **`perigram-plugins`** — Manage installed plugins, publish sandboxed organization-local plugins (`publish_local_plugin`), and author `@perigram/plugin-sdk` packages.

---

## Prerequisites

1. A **Perigram** account on [perigram.co](https://perigram.co) (or a self-hosted Perigram deployment) with the MCP API enabled.
2. A **Personal Access Token (`pg_...`)** created in **Perigram → Profile Settings → External Agents (MCP)**.

---

## Installation

### Option 1 — Install via Antigravity CLI (Perigram Cloud — `perigram.co`)

```bash
agy plugin install https://github.com/Perigram/skills
```

### Option 2 — Install via Codex CLI

```bash
export PERIGRAM_API_TOKEN="pg_..."
codex plugin marketplace add Perigram/skills
codex plugin add perigram@perigram
```

### Option 3 — Self-Hosted Perigram or Pre-Filled Workspace Bundle

In any Perigram deployment (cloud or self-hosted), open **Profile Settings → External Agents (MCP)**:

1. Select your **Workspace** and **Compact tool profile** (`?tools=compact`, recommended).
2. Create a Personal Access Token (optional — if created right before downloading, the token is embedded directly in browser memory).
3. Click **Download Antigravity plugin** (`perigram-antigravity-plugin.zip`) or **Download Codex plugin** (`perigram-codex-plugin.zip`):

```bash
# Antigravity
unzip ~/Downloads/perigram-antigravity-plugin.zip -d ~/.gemini/config/plugins/

# Codex
unzip ~/Downloads/perigram-codex-plugin.zip -d ~/.codex/marketplaces/
codex plugin marketplace add ~/.codex/marketplaces/perigram
codex plugin add perigram@perigram
```

---

## Configuration

When installed from GitHub or the Antigravity Marketplace, the endpoint (`https://perigram.co/api/mcp?tools=compact`) and workspace resolution are pre-configured automatically. The plugin starts **disabled** until you paste a single field in **Antigravity → Customizations → Plugins → Perigram**:

| Variable | Required | Description | Example |
| --- | --- | --- | --- |
| `PERIGRAM_API_TOKEN` | Yes | Personal Access Token (`pg_...`) minted in Perigram Profile Settings → External Agents (MCP). | `pg_a1b2c3...` |

After saving `PERIGRAM_API_TOKEN`, toggle the **Perigram** plugin **on**. Your active Team organization (or Personal workspace when you have no Team organizations) is resolved automatically by `/api/mcp`.

Verify active discovery at any time with:

```bash
agy plugin list
```

### Compact vs. Full Tool Profile

| Endpoint URL | Behavior |
| --- | --- |
| `/api/mcp?tools=compact` *(default)* | Exposes the core workspace, CTS class, process authoring/simulation, procedural graph, change proposal, plugin publishing, API bridge (`discover_capabilities`, `call_api`), and Code Mode (`run_workspace_script`) tools plus installed plugin tools. Every remaining authorized platform tool stays callable via `run_workspace_script` (`pg.tools()`, `pg.tool()`). |
| `/api/mcp` | Exposes the entire authorized platform and installed plugin tool catalog directly on `tools/list`. |

---

## Bundled Skills & Example Prompts

| Skill | Use when | Example prompt |
| --- | --- | --- |
| [`perigram-workspace`](./skills/perigram-workspace/SKILL.md) | Creating/updating CTS classes, querying or editing records, linking relations, advancing state transitions, building views/pages, or staging change proposals. | *"Inspect my Perigram workspace classes, pages, and pending proposals"* |
| [`perigram-processes`](./skills/perigram-processes/SKILL.md) | Designing or updating role-distributed workflows, running in-memory role/guard/event simulations, resolving status migration gates, and activating definitions. | *"Design a purchase-order approval workflow across Requester and Finance roles and simulate it before activating"* |
| [`perigram-graphs`](./skills/perigram-graphs/SKILL.md) | Reusing catalog graphs, discovering node operations, authoring parameterized `perigram.graph` documents with typed `entityRef` inputs, patching revisions, and previewing outputs. | *"Build and preview a parameterized procedural graph that summarizes open work orders by priority"* |
| [`perigram-plugins`](./skills/perigram-plugins/SKILL.md) | Installing/configuring marketplace plugins, publishing sandboxed organization-local plugins, or authoring `@perigram/plugin-sdk` packages and `surfaceContract: 5` UI surfaces. | *"Publish a local Perigram plugin with a pure pricing calculator node and an agent tool"* |
| [`perigram-wiki-curator`](./skills/perigram-wiki-curator/SKILL.md) | Triaging raw inbox items (notes, links, transcripts, files, messages) into typed CTS wiki classes with provenance links, change proposals, and periodic lint audits. | *"Process all unprocessed inbox items into our wiki and flag any contradictions for review"* |

---

## Security & Governance

- **Delegated principal permissions:** Every MCP tool call executes under the Personal Access Token owner's live organization membership, role assignments, class/record policies, and field-level redaction rules.
- **Organization ceilings:** Organization administrators control which tool groups (`processAuthoring`, `graphAuthoring`, `instances`, `files`, `webSearch`, `externalMcp`) are enabled in AI settings.
- **Human-in-the-loop staging:** High-impact or batch record mutations can be staged through `create_proposal` (`change_proposals`) for human review and approval inside Perigram.
- **Sandboxed Code Mode:** `run_workspace_script` executes inside an isolated Node `worker_threads` + `vm` sandbox with call caps, wall-clock timeouts, optional `readOnly: true` mode, and zero direct network or filesystem access.
- **Revocation:** Revoke any Personal Access Token immediately from **Perigram → Profile Settings → External Agents (MCP)**.

---

## Troubleshooting

- **Plugin stays disabled after install:** Open **Antigravity → Customizations → Plugins → Perigram**, paste `PERIGRAM_API_TOKEN`, then switch the plugin on.
- **`401 Unauthorized`:** Confirm `PERIGRAM_API_TOKEN` is a valid, unrevoked `pg_...` token (enter the raw token without a `Bearer ` prefix — `mcp_config.json` adds `Bearer ` automatically).
- **Switching between multiple Team organizations:** `/api/mcp` auto-selects your active Team organization by default. To pin a specific organization or self-hosted server, download the pre-configured `.zip` from **Perigram → Profile Settings → External Agents (MCP)**, which sets an immutable `X-Perigram-Scope: org:<id>` header.
- **Transport probes (`GET /api/mcp` returning `405`):** Expected behavior for Perigram's stateless Streamable HTTP MCP endpoint; JSON-RPC traffic runs over `POST /api/mcp`.

---

## License

[MIT](./LICENSE)
