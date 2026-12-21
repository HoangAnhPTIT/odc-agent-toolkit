# Changelog

## 0.1.25 (2026-12-21)

- `odc-graph`: the outline shows the type conversion stored on an assignment or argument (`[converted A -> B: (whole record) = Data]`, `[implicit conversion A -> B]`). Observed on a Mobile app: `R = Api.Response` with mapping `Data -> Value` really assigns `Api.Response.Data`; the DisplayName hid it. Test added.

## 0.1.24 (2026-12-21)

- `odc-graph` section 4 and `odc-workflow` section 8: entity indexes are not in the stored graph nor in the context lookups; an index you cannot see is unknown, not missing. Ask the user to check in ODC Studio. Observed on a Mobile app entity with two indexes.

## 0.1.23 (2026-12-18)

- `odc-workflow` section 9: exceptions raised in a library cannot be public; a consumer app catches them only with All Exceptions and reads `ExceptionMessage` (technical text such as a REST `Response.StatusLine`). Show a fixed text in the last branch of the app's `OnException`. Observed in ODC Studio; docs-odc `handle-exceptions.md` for service actions.

## 0.1.22 (2026-12-11)

- `odc-workflow` section 5 and `odc-studio-guide` "Writing values": Exception Handlers of one flow cannot share nodes (Studio: "Flow path of exception handler ... can't cross main path or other", "Ambiguous paths to Assign"). No join-point Assign across handlers; copy the nodes per handler or call a shared action.

## 0.1.21 (2026-12-01)

- `odc-workflow` section 9: one instance of each Timer runs at a time (waking a running Timer queues the next run), so a Timer working a queue needs no self-lock; Events run concurrently and still need a claim. Sources: docs-odc `timers/intro.md`, `timers/timer-create-run.md`, `batch-integration/parallel.md`.

## 0.1.20 (2026-11-17)

- `odc-graph` sections 4–5: `context_themes` can return an older theme style sheet than the one deployed (observed hours after a Mobile publish). Before reporting a CSS paste as missing, read the served file: `/<AppPath>/moduleservices/moduleinfo` → `manifest.urlVersions` → `/<AppPath>/css/<Module>.<Theme>__<hash>.css` (minified: compare without whitespace).

## 0.1.19 (2026-11-12)

- `odc-graph` script: a Switch node now prints each condition (`Condition n: <expr> -> <target>`) and walks its branches in evaluation order (`ISwitchCondition.Index`), `Otherwise` last. Before, conditions were missing and branches followed the edge order, so two revisions with the same Switch could look reordered in a diff. SKILL.md section 3 documents the structure.

## 0.1.18 (2026-11-11)

- `odc-graph` sections 4–5, `odc-studio-guide` step 9, `odc-workflow` section 4: the theme CSS is not in `context_graph`; read it with `context_themes` (`full_fields: true`, `additionalData.styleSheet`) and diff it with the project CSS whenever a change or guide includes CSS. Expected differences: the Theme Editor `:root` block and per-app paths.

## 0.1.17 (2026-11-03)

- `odc-workflow` section 9, SQL nodes: a Boolean attribute is not a PostgreSQL `boolean`; `COALESCE({E}.[Flag], FALSE)` fails at runtime (42804) while validation passes. Always compare `{E}.[Flag] = TRUE`. New rule: every new SQL node / server action gets a test that runs it on the real database before it is called done; move role checks out of the tested actions.
- `odc-workflow` section 9: the app template's layout placeholders carry class `ph`, which collides with the Phosphor icon CSS (`.ph { font-family: Phosphor !important }`) and breaks their text; theme fix `.ph:not([class*="ph-"]) { font-family: inherit !important; }`.

## 0.1.16 (2026-11-03)

- `odc-workflow` section 9: an exposed REST API has one Send Default Values switch (`DefaultValueBehavior` on the `RestService`); with `DontSend` a response field holding `0` / `false` / `[]` is left out (observed: an API created by Mentor had `DontSend`). Check it when callers or tests read every field.

## 0.1.15 (2026-11-02)

- `odc-workflow` section 5: a CloudFront WAF in front of `mentor_prompt` returns 403 "Request blocked" for SQL that looks like injection (`'' || '|' || CASE WHEN … THEN '1' ELSE '0' END`); how to find the trigger with no-change probes, and rewrites that pass.
- `odc-workflow` section 9: no NULL in OutSystems; observed `JSON Serialize` (Serialize Default Values No drops every default attribute incl. `false` / `0` / `[]`, Yes writes `""` / `1900-01-01T00:00:00`); per-attribute Send Default Value (`DefaultValueBehavior`) only on structures owned by a consumed REST API, and `DontSend` leaves the attribute out, it does not send `null`.
- `odc-workflow` section 9, SQL: `replace()` on column-derived text fails at runtime with 0A000 (nondeterministic collation); a Boolean in `json_build_object` comes out 0 / 1.

## 0.1.14 (2026-10-30)

- `odc_graph.py` 0.1.5: a For Each prints its `Start Index` and `Maximum Iterations` when set (before, only `Record List` showed, so an in-memory page over a list could not be checked from the outline).

## 0.1.13 (2026-10-30)

- `odc-workflow` section 9, transactions: check before you write. Every check that can reject the request runs before the first write; how to spot a write followed by `If …Failed` → `AbortTransaction` in the outline, and what moving a check-and-log helper up does to log order.
- `odc-workflow` section 9: a single-entity aggregate's `List` converts implicitly to `<Entity> List`; pass it directly instead of copying it with For Each + `ListAppend` (observed: stored as `mapTo { }`, 0 errors).

## 0.1.12 (2026-10-30)

- `odc-workflow` section 5: readable flows. Ask Mentor for named empty Assign nodes as join points (one per phase, plus one before a loop's return), the main path in one column and branches to the right; a far `<- back to X` in the outline is the sign of a flow that needs it.

## 0.1.11 (2026-10-29)

- `odc-workflow` section 9, transactions: `Get<Entity>` / `Get<Entity>ForUpdate` raise an exception for a missing Id (observed message `... with key 'inParamId' was not found.`), so they cannot check existence; lock and check in one SQL node `SELECT ... FOR UPDATE` instead of an aggregate plus `Get<Entity>ForUpdate` or a catch-all handler.

## 0.1.10 (2026-10-29)

- `odc-graph` script: an indexed list in an expression (`Agg.List[Pos].X`) keeps its `[Pos]`; before, expressions rendered from the tree (arguments, conditions) dropped it and read like `Agg.List.X`.

## 0.1.9 (2026-10-29)

- `odc-graph` script: exposed REST methods and their OnAuthentication flow (namespaced `OutSystems.Plugin.RESTService.*` types) are listed and outlined like server actions, named `<API>\<Method>`. Before, `--list` / `--text` skipped them.

## 0.1.8 (2026-10-28)

- `odc-workflow` section 9, transactions: commit only after the whole unit of work (an early commit after creating a parent record leaves it behind on a later error); a unique-index race needs no early commit on PostgreSQL; a service action commits when it ends; unit tests roll back with `AbortTransaction` in the test endpoint instead of a commit switch on the production action.

## 0.1.7 (2026-10-28)

- `odc-workflow` section 9, new "Transactions" fact: one transaction per request, `CommitTransaction` / `AbortTransaction` system actions (AbortTransaction has no docs-odc page), return a business error with assign + `AbortTransaction` + End instead of raising and catching a user exception in the same action, keep handlers for errors you cannot test for first (`DatabaseException`).

## 0.1.6 (2026-10-28)

- `odc-workflow` section 10, new optional convention: a change to a guide already handed over also produces `fix_<guide-name>.html` with only the delta (baseline revisions, what changed, steps to do or undo, tests for the changed parts).
- `odc-studio-guide` step 10: how to change a handed-over guide (in place, plus the fix file under that convention).

## 0.1.5 (2026-10-26)

- `odc-workflow` section 9, new "SQL nodes: write Aurora PostgreSQL": queries on the app's own entities run PostgreSQL syntax (ANSI-92 only with external entities); names, `LIMIT`, `||`, INSERT / UPDATE without entity prefix, case- and accent-insensitive collation (`LIKE` needs `caseaccent_normalize`), list parameters as JSON expanded with `json_array_elements_text` and cast to the column type, empty list as `[]`, bounded results, indexes, no query in a loop, Test Query differs from runtime. Section 5: give Mentor the whole PostgreSQL text and read the stored SQL back.

## 0.1.4 (2026-10-23)

From a field mistake that cost a Studio round trip (a "leave without saving?" guard on a Mobile app screen).

- `odc-workflow` section 9, new "Client actions and JavaScript": screen and block client actions have no output parameters; pass every input when JavaScript calls `$actions.X()` (missing mandatory Booleans ran as False, no error); a JavaScript node's `$parameters` are a copy, so a callback that needs live screen state calls a synchronous screen action that answers through the script; how ODC routes every navigation (history POP from the Android back button included) through `registerNavigationHandler`, then the back-handler queue.
- `odc-studio-guide`: say where each client action lives and never give a screen action an output; JavaScript calling `$actions` passes every input; write and verify both If branches.
- `odc-graph`: read the deployed JavaScript (bundle → screen chunk) to check Required Scripts and compiled JavaScript nodes when a JavaScript feature does not work.

## 0.1.3 (2026-10-22)

- `odc-workflow`: a library can be released from the Mentor session (prompt "Release the published revision N as version X.Y.Z…"), checked with the revision's `tag` in `app_revisions`; Mentor's answer may call a successful release uncertain (observed). Mentor may drop requested node Labels; a publish can auto-merge another user's revision (`publishAutoMerged`).
- `odc-studio-guide`, README, rule: releasing a library is no longer listed as Portal-only.

## 0.1.2 (2026-10-22)

From a blind field test: an agent rebuilt a real Mobile-app feature guide using only this plugin.

- `odc_graph.py --text`: prints a block's own events with their inputs, prints structures (`--only <Structure>`), and adds `Node text:` (the If's DisplayName) when a condition holds unresolved names.
- `shot.py`: keeps a `?query` on file paths (preview states), refuses a missing file, warns that `#fragment` shots come out blank in headless browsers.
- `odc-graph`: what to do with small inline answers; where real client-variable names survive; nested `.gitignore` option.
- `odc-workflow` / `odc-studio-guide`: Mobile apps have no app Settings; Layout placeholders wrap content in their own `div` (ellipsis needs `min-width: 0`); check which flows set a client variable; preview states from the URL query and a self-test state; the checker's limits stated; template UI strings may be translated.

## 0.1.1 (2026-10-22)

Fixes from an independent review against the ODC docs and the OutSystems MCP tool descriptions.

- `odc-workflow`: always confirm right before publish, deploy and rollback, as the tool descriptions require; publish verification now goes `publish_status` → `env_app` revision → graph; Workflow deployments need `build_key` + `revision`; Mentor cannot manage dependencies; regex advice explains the `[a-z0-9]` trade-off and the `Chr(92)` way; Decimal → Integer truncates while `DecimalToInteger` rounds half to even; server-specific details marked *observed*; conventions are opt-in.
- `odc-graph`: correct remedy for `graph_source_too_large`; check the header `revision` (not `latest_revision`) and `revision_note`; literal storage varies by asset; advice to keep raw graphs out of repositories.
- `odc_graph.py`: reads files with a UTF-8 BOM, exits cleanly on unreadable input, safe file names for roots such as `Screen\Action`, `--save-dir` on a joined `.xre.json` keeps its type.
- `check_guide.py`: convention warnings are opt-in (`--conventions`), BOM pages no longer report a missing doctype, `{{}}` placeholders are caught, URLs in literals are not mistaken for JavaScript, one-word prose such as `Continue?` is not checked as an expression.
- New `shot.py`: headless screenshot with a per-browser timeout that stops hung browsers and tries the next one (Windows, macOS, Linux).
- Plugin icon.

## 0.1.0 (2026-10-22)

First release.

- Skill `odc-workflow`: MCP capability matrix per asset type, Mentor edit → confirm → publish → verify loop, Mobile app handling, Mentor prompt rules, polling, confirmations, library release, ODC facts.
- Skill `odc-graph` with `odc_graph.py`: `--list`, `--text`, `--html`, `--save-dir`, `--guess`, paged answers, graphviz blocks, Reactive Web and Mobile widget trees.
- Skill `odc-studio-guide` with `assets/template.html` and `check_guide.py`.
- Optional always-on rule `rules/odc-workflow.md`, example guide, tests.
