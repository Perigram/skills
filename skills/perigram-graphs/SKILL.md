---
name: perigram-graphs
description: Discover, author, patch, validate, and preview parameterized procedural graphs (perigram.graph) in Perigram across CTS queries, pure math/script nodes, lacing transforms, and installed plugin node providers.
---

# Perigram Procedural Graphs

Use this workflow whenever building, modifying, previewing, or embedding canonical `perigram.graph` documents.

## 1. Reuse Catalog Graphs & Discover Operations

1. Call `list_graph_catalog` first to check existing saved graphs (`graph-document` records). Reuse an existing parameterized graph via `preview_graph` (`inputBindings`) or `update_page` (`embedGraph`) whenever its interface already fits the task.
2. Call `discover_operations` (optionally filtered by `query`, or passing `operation: "provider/id@version"` with `config` for dynamic port schemas) to inspect exact input/output port shapes, units, nullability, and `configSchema` across `perigram.core`, `perigram.processes`, and installed plugins.

## 2. Design Parameterized, Reusable Graphs

1. Declare explicit `interface.inputs` and `interface.outputs` on every saved graph:
   - Expose target records as typed `entityRef` inputs (`typeId` set to the CTS class name or slug) wired into `instance.decompose` or `instance.field`.
   - Expose tunable dimensions, thresholds, and filters as typed scalar inputs (`number`, `quantity` + `unit`, `string`, `boolean`) so every `GRAPH_HARDCODED_INSTANCE`, `GRAPH_HARDCODED_VALUES`, and `GRAPH_UNWIRED_INPUT` reusability check passes cleanly.
2. Combine core CTS read nodes (`query.instances`, `instance.decompose`, `instance.field`), pure formula/script nodes (`perigram.processes/value.evaluate@1`, `perigram.processes/value.script@1` with `{ code, inputs, outputs }`), collection/tree operators, lacing (`config.matching`, `config.inputTransforms`), and installed plugin compute/lint nodes.

## 3. Preflight, Save & Transactionally Patch

1. Run `validate_graph` over candidate graph JSON to verify port compatibility, unit conversion hints, lacing rules, and `executionProfile` (pass `allowBrowserFallback: true` when using browser-targeted plugin runtimes).
2. Create new graphs via `create_graph` (supplying optional `parentId` to place the graph under a workspace page or section).
3. Modify existing graphs by reading `get_graph` (recording `revision`), checking downstream impact via `list_graph_usages`, and applying `apply_graph_patch` with `expectedRevision` (`addNode`, `updateNode` including in-place `operation` swaps, `removeNode`, `addEdge`, `removeEdge`, `setInterface`, or `replace`).

## 4. Preview & Inspect Provenance

1. Execute effect-free server previews with `preview_graph`, passing `inputBindings` (resolving `entityRef` inputs by record title, handle, or `{ type, id }`) and `includeTrace: true` when inspecting `nodeTrace` and `edgeValues`.
2. Audit historical runs via `list_graph_executions` and `inspect_execution`, and surface live or manual outputs on workspace pages via `update_page` (`embedGraph: { graphDocumentInstanceId, outputId, parameters, resultPolicy }`).
