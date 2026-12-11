---
name: perigram-plugins
description: Install, configure, and author Perigram plugins — both organization-local sandboxed plugins via MCP tools and full @perigram/plugin-sdk packages with CTS types, managed JS runtimes, agent tools, and Nuxt UI surfaces.
---

# Perigram Plugin Management & Authoring

Use this workflow to manage installed plugins in a Perigram organization or to author new organization-local and catalog plugins.

## 1. Manage Installed & Marketplace Plugins

1. Call `list_plugins` to inspect installed organization plugins, catalog listings, versions, dependencies (`requires`), declared CTS types, services, surfaces, and agent tools.
2. Preview impacts and manage lifecycle with `install_plugin` (pass `preview: true` first), `upgrade_plugin` (`preview: true` to inspect §11 type migrations and `serviceDiff`), `uninstall_plugin` (`preview: true` to check live-data drain gates), and `get_plugin_settings` / `update_plugin_settings` (lifecycle `enabled`, `updatePolicy`, external HTTP `connections`, signed `webhooks`, and connection `test`).

## 2. Author Sandboxed Organization-Local Plugins (`scope: "organization"`)

Deliver custom domain CTS types, pure/read/effect managed JavaScript nodes, agent tools, and inline/editor/preview UI surfaces directly into one organization via MCP:

1. Read an existing local plugin with `get_local_plugin` when iterating on an installed local package.
2. Publish or update via `publish_local_plugin` (`organizations:admin`) passing `{ listing, assets }`:
   - **`listing`**: conforms to `@perigram/plugin-sdk` (`pluginId`, `name`, `description`, `version`, `marketplace: { kind: "capability" | "solution" | "engine" | "integration" }`, `requires`, and `declarations`).
   - **`declarations.runtimes`**: JavaScript entry module (`{ id: "main", language: "javascript", version: "1", entry: "runtime/index.mjs", targets: ["server", "browser"] }`) exporting `createRuntime()` → `{ execute(operationId, input, { capabilities, signal }) }`.
   - **`declarations.services`**: typed `signature` (`inputs` / `output` or `outputs`), `palette` (`{ group, label?, keywords?, visible? }`), and `execution` (`{ runtime: "main", targets, kind: "pure" | "read" | "effect", capabilities? }`).
   - **`declarations.tools`**: agent/MCP tool wrappers (`id`, `description`, `service`, `inputSchema`, `readOnly`, optional `access`, `hydrateFile`, `persistFile`) exposed automatically as `plugin__<pluginId>__<toolId>`.
   - **`declarations.surfaces`**: ESM modules targeting `surfaceContract: 5` (`kind: "editor" | "preview" | "block"`), default-exporting `createSurface(ctx)` using `ctx.vue` (`h(...)` render functions), `ctx.components` (Nuxt UI 4 + shared viewers `Scene3DViewer`, `DrawingCanvas`, `DesignerWorkspace`, `TableFrame`, `StandardDialog`, `StateBlock`), `ctx.queries`, `ctx.records`, `ctx.actions`, `ctx.graphs`, and `ctx.workspace`, styled with Nuxt UI semantic tokens (`bg-default`, `bg-elevated`, `border-default`, `text-body`, `text-label`, `text-supporting`, `text-technical`, `rounded-ui`).

## 3. Author Repository / Catalog Packages (`@perigram/plugin-sdk`)

When working in a local filesystem checkout of a Perigram plugin repository:

1. Validate `listing.json` locally with `npx perigram-plugin validate listing.json`.
2. Smoke-test every surface module's ESM import graph and `surfaceContract: 5` factory against the SDK stub context with `npx perigram-plugin surfaces surfaces/<name>.mjs --listing listing.json`.
3. Bundle third-party runtime dependencies with `npx perigram-plugin vendor --listing listing.json` (verifying GPL-free licenses) and publish with `npx perigram-plugin publish listing.json`.
