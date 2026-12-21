---
name: odc-graph
description: Read an OutSystems Developer Cloud (ODC) app or library model through the MCP context_graph tool — fetch it, keep the raw files, turn the XRE into a readable outline or HTML page (flows, expressions, widget tree, Style Classes, JavaScript nodes), match hashed literals, and verify what a publish stored. Use whenever you need the logic or UI of an ODC asset, always for Mobile apps (Mentor cannot load them), and after every publish to confirm the change landed.
---

# Read an ODC model with context_graph

`context_graph` returns the stored model graph (XRE JSON) of an asset's latest published revision. It is the only way to read a Mobile app's logic and UI over MCP, and the most precise way to check what a Mentor edit or a publish really stored.

The script lives next to this file: `<skill-dir>/scripts/odc_graph.py`, where `<skill-dir>` is the base directory shown when this skill loads. Python 3.9+, no dependencies.

## 1. Fetch

- `key` = the asset key (not the name). `root` = the element you need: a server or client action, block or screen name. Without `root` you get the whole app, which is usually large.
- One call at a time. Parallel calls hit the per-replica budget (`server_busy`, a CapacityError): retry with backoff.
- Errors (from the tool description): `graph_pending` (the newest revision is not processed yet, normal right after a publish: retry in about a minute), `graph_store_warming` (about 30 s), `graph_root_not_found` (fix the root name), `graph_root_unsupported`, `graph_cursor_invalid` (restart without a cursor), and `graph_source_too_large`: the graph is too big or too densely linked for a `root` or `graphviz` call; read whole-app pages instead, **without** `root` and `graphviz`.
- Paged answers: while the header says `has_more: true`, call again with `cursor = next_cursor` and the same `key`, `root` and `graphviz`, then pass every page file to the script, in order.
- A large answer is saved to a file by the host (Claude Code: under `~/.claude/projects/<project>/<session>/tool-results/`, named after the tool). Do not read or grep that file directly; use the script.
- A small root (a single client function or action) can come back **inline**, as a header block and an XRE block in the conversation. Read `IAssignment` / `IIfNode` `DisplayName` directly, or write the XRE block's text to a `.xre.json` file and run the script on it (needed for `--guess` and `--save-dir`).

## 2. Use the script

```bash
G="<file the host saved>"            # several files for a paged answer, in order
P="<skill-dir>/scripts/odc_graph.py"
python "$P" "$G" --list                              # screens, blocks, actions, data actions, exposed REST methods, structures
python "$P" "$G" --text --only "Orders\OnSave"       # outline: parameters, flow, every expression
python "$P" "$G" --text --only OrderCard             # block: inputs, its own events, widget tree with Style Classes, handlers
python "$P" "$G" --text --only OrderItem             # structure: attributes and types
python "$P" "$G" --html "$OUT/orders.html"           # browsable page with a filter box
python "$P" "$G" --save-dir "$OUT" --name MyApp_rev57_root-Orders     # keep the raw files
python "$P" "$G" --guess "expected literal" --text --only ComputeTotal  # confirm a literal stored as a hash
```

- `--only` matches a substring of the qualified name (`Screen\Action`), case-insensitive.
- An exposed REST method is listed as `RestServiceAction  <API>\<Method>` and its OnAuthentication as `RestServiceAuthenticationFlow  <API>\OnAuthentication`; `--text --only <API>\<Method>` prints its flow like a server action.
- `--save-dir` copies the response file(s) unchanged and writes the joined `.xre.json` (and `.dot` when you asked for `graphviz`). Name files `<App>_rev<revision>_root-<Root>`; the `header:` line gives the revision.
- **Raw graphs are the client's model.** Pick `$OUT` outside the repository, or make sure git ignores it first: add `graph/`, `*.xre.json`, `*.mcp-response.json` to the project's `.gitignore`, or put a `.gitignore` containing `*` inside the output folder.
- `--keep-defaults` also prints `Visible: True`, `Enabled: True`, `Width: (fill parent)`.

## 3. What the graph holds

- `nodes[i]` with a `_type`; edges are three parallel arrays, `edgeSrc[k]` → `edgeDst[k]` with meaning `edgeAttr[k]`.
- `relationType: Parent` + `_type` = containment: action → `obj.Nodes` (flow nodes), `InputParameters`, `OutputParameters`, `LocalVariables`; Assign → `Assignments`; If → `Condition`; widget → `Widgets`, `TrueBranch` / `FalseBranch`, `PlaceholdersContent`; expressions → `Root`, `LeftOperand`, `RightOperand`, `Argument`, `IdentifierPart`.
- `Connector` + `connectorType` = flow arrows: `Links.Sequence`, `Links.True` / `Links.False`, `Links.Cycle` (For Each body), `Otherwise`.
- Switch: `ISwitchNode` → `Conditions` → `ISwitchCondition`, each with `Value` (the condition expression), `Target` (first node of its branch) and `Index` (evaluation order, 0-based). The edge order and the `Condition n` DisplayName do not follow the evaluation order (*observed*); the script prints `Condition n: <expr> -> <target>` by `Index` and walks the branches in that order, `Otherwise` last.
- `ReferedObject`, `Action`, `Destination`, `DataSource`, `SourceBlock`, `DataType` = references to other nodes.
- Plain text you can read directly: `IAssignment.DisplayName` (the whole `X = expression`), `IIfNode.DisplayName` (the condition plus `?`, unless the If has a Label), `IJavaScriptNode.JsSourceText`, `INRTextWidget.Text`, `IComment.Text`, every element's `Description`.
- An assignment or argument can store a type conversion that its `DisplayName` does not show: `ValueTypeConversion` → `ITypeConversion` (`SourceElementType`, `TargetElementType`, `AttributesMappings` of `IAttributeMapping` with `SourceValue` / `TargetValue`). *Observed:* `R = Api.Response` whose mapping is `Data → Value` really assigns `Api.Response.Data` (target `Value` = the whole record). The script appends `[converted A -> B: (whole record) = Data]`, or `[implicit conversion A -> B]` for an implicit list / record conversion. Read it before copying such an assignment into another app: the bare text would assign the wrong field.
- Text literals are either `TextValue` (plain) or only `TextLength` + `TextHash`, where the hash is the first 10 hex digits of the SHA-1 of the UTF-8 text. *Observed:* which form you get varies by asset and context: a Mobile app screen graph kept most UI literals as `TextValue`, a library graph kept all of them as hashes. A hash can be confirmed, not reversed: `sha1("")[:10] = da39a3ee5e`.
- A widget's Style Classes hang on a plain `Style` edge (no `relationType`). Extended properties (attributes) are `IExtendedProperty{Property}` → `Value`.
- Reactive Web and Mobile apps both use `IMobileScreen` / `IMobileBlock`; client screen actions are `IClientScreenAction`.
- References the graph could not resolve (client variables, static entity records, some list `Current`s, elements from other modules) point at a placeholder Text node (*observed*: the same one for all of them), and a call to a built-in function such as `GenerateGuid()` points at node `-1` (*observed*); the script prints `?` for both. The real names usually survive in plain text: an Assign line prints its `DisplayName` (`Client.SelectedStoreCode = StoreCode`), and for an If the script adds `Node text:` with the If's `DisplayName` (the condition as typed, unless the node was given a name). Widget expressions have no such text: take those names from Studio or an earlier guide; never guess them.

## 4. Limits

- Published revisions only. Unpublished Mentor edits are not in the graph: publish, then read.
- The answer can be an older stored revision: the header then carries a `revision_note`. Trust the graph only when the header `revision` (not `latest_revision`) equals the revision you expect.
- A rooted graph holds the root and what it references, not the whole app. Say which root you read.
- It is the model, not the runtime: it cannot tell you what a regex, a query or an API returns. Test that with real requests.
- It does not show a screen's Required Scripts, and a JavaScript node shows only its code, not which actions its `$actions` calls reach or which arguments the runtime passes. When a JavaScript feature "does not work" after a publish, read the deployed JavaScript (*observed*, public static files of the app): fetch `https://<env-domain>/<AppPath>/`, take `scripts/_osbundle-<App>.index__….js` from the page, find `MainFlow.<Screen>` in it and fetch the `_oschunk-….js` it imports. That chunk names the scripts the screen loads (`UserScripts.<name>`, compare `scripts/<App>.UserScripts.<name>.js` with your file) and holds each JavaScript node compiled, with the actions handed to `$actions` and the arguments of every call. Save the files outside the repository.
- It does not hold entity **indexes** (*observed* 2026-12, GUS Mobile `CacheInfo` with two indexes in Studio: no index node, and the index names appear nowhere in the raw graph). `context_entities` / `context_search` (`full_fields: true`) do not return them either. So never report "the entity has no index" from MCP data: say the indexes are unknown, and ask the user to read them in ODC Studio (entity → Indexes) before you plan an index or judge a query's speed.
- It does not hold the theme's CSS. The app's theme style sheet comes from `context_themes` (`app` = asset key, `owned_only: false`, `full_fields: true`): the text is `data[].additionalData.styleSheet` (*observed*, about 200 KB, so the host saves the answer to a file: extract it with a short script, never read the raw file). The row's `timestamp` is when the theme was last saved, not a revision. A theme provided by a library shows with `owned_only: false` and its `producerAssetName`.
- `context_themes` can lag the deployed app (*observed*: a Mobile app published with a new theme style sheet still returned the previous one, with the older `timestamp`, hours later). When it shows an old style sheet, or a CSS check fails, read the CSS the app actually serves before reporting anything: `GET https://<env domain>/<AppPath>/moduleservices/moduleinfo` lists every file under `manifest.urlVersions`; the theme is `/<AppPath>/css/<Module>.<Theme>__<hash>.css` (append its `?<version>`). That file is minified: compare selectors and declarations with whitespace removed, not raw text. Only this file proves what users get.

## 5. Verify a publish (always)

1. Take the new revision from the publish (`publish_status` → `applicationRevision`).
2. `context_graph` with the edited element as `root`; the header `revision` must equal it and there must be no `revision_note` (on `graph_pending`, wait about a minute and call again).
3. `--text --only <element>`: check every expression you asked for, node by node, and the flow order. Mentor can silently drop or rewrite part of an expression it touched.
4. For literals stored as hashes, run `--guess "<expected text>"`: the value must print as text, not as `<text len … sha1 …>`.
5. When the change includes CSS (a guide's CSS section, a project `.css` file the user pastes into the theme), compare the theme too: read it with `context_themes` (section 4), normalise line endings, and diff it with the project file. Expect only the Theme Editor block at the top (`:root` variables) and app-specific paths (fonts, images under `/<AppPath>/`); any other difference means the paste is missing or stale. Do not report the CSS as unverifiable because the graph lacks it. Before reporting the paste as missing, confirm with the served CSS file (section 4).
6. Report what you checked and what you could not check (runtime behaviour).
