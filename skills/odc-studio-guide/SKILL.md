---
name: odc-studio-guide
description: Write an HTML build guide that a developer follows in ODC Studio to make a change by hand — required for OutSystems Mobile apps (Mentor cannot load them) and for work only ODC Studio or the Portal can do (managing dependencies). Ships a template (click any value to copy it, copy progress kept per browser, automatic index), a checker that catches broken expressions and pages before hand-over, and a headless screenshot helper.
---

# ODC Studio build guide

Files of this skill (`<skill-dir>` = the base directory shown when this skill loads):
- `<skill-dir>/assets/template.html`: start every guide from it.
- `<skill-dir>/scripts/check_guide.py`: run it before you hand the guide over.
- `<skill-dir>/scripts/shot.py`: screenshot a guide or preview with a timeout.
- A filled example: `<skill-dir>/../../examples/sample-guide.html`.

## When to use
- Any change to a **MobileApplication**: `mentor_load_asset` accepts only WebApplication, Agent, Library, Workflow.
- Work only ODC Studio or the Portal can do: managing an app's dependencies, end-user groups, settings, and anything Mentor failed to do. (A library can be released from the Mentor session: skill `odc-workflow`.)
- Web apps and libraries: edit through Mentor by default (skill `odc-workflow`); write a guide only when the user wants to build it themselves or Mentor cannot do it.

## Steps
1. **Read the current model** with skill `odc-graph` (`context_graph`, `root` = the screen, block or action you will change). Take real names from it: widget names, actions, variables, events, Style Classes, placeholders. Never invent names. Where the graph prints `?` (client variables, static entities, other modules), use an earlier guide or ask the user.
2. **Read the spec** (and any earlier guide for the same area). Map every requirement to a build step.
3. **Copy the template** to the project: `<topic>-guide.html`.
4. **Write in build order**: spec and current app (app name, **revision**, date you read the graph) → remove the old version → structures, entities, server actions → client functions → blocks → screens (data actions, handlers, widget tree) → CSS → test scenarios and open questions. Drop sections you do not need; keep h2 numbers consecutive and h3 numbers as `<h2>.<n>`.
5. Every Studio step answers three questions: **where** (flow, screen or block, then placeholder, then parent widget), **what** (add, delete, rename, change a property), **value** (a copy cell).
6. **Check**: `python <skill-dir>/scripts/check_guide.py <topic>-guide.html` must report 0 ERROR. Read every warning. Add `--conventions` when the project follows the optional conventions of `odc-workflow` section 10. The checker validates syntax and page structure only: it does not know whether a name exists in the app (that is step 1 and step 9), and its "replaced by" check reads English only.
7. New UI: build a preview page with the app's real CSS and look at it (section "Preview").
8. **Hand over**: the file path, a short list of what the user must do, and the open questions with the assumption you built on.
9. **After the user builds and publishes**: read the new revision's graph and compare it with the guide, item by item (names, expressions, Style Classes, node order). When the guide has a CSS section, also compare the theme's style sheet with the CSS the guide gives (`context_themes`, skill `odc-graph` section 5). Report differences.
10. **Changing a guide that was already handed over**: update it in place (no "replaced by" notes), then, when the project follows the optional conventions of `odc-workflow` section 10, also write `fix_<guide-name>.html` from the template with only the delta (what changed, what to do or undo, tests for the changed parts) and check it like any guide.

## Components (all in the template)

| Component | Use |
|---|---|
| `div.legend` | The flow in one paragraph, or a general note |
| `ol.order` | Build order; each item links to an h2 (the id must exist) |
| Requirement table | Spec requirement → section |
| "Where / What it does now / Change" table | Current app, from the graph (revision + date) |
| "Where / Remove" table | Delete the old version before building |
| Attribute table + `codebar` JSON | Structure. "Copy JSON" and "Copy as text literal" (a one-line OutSystems literal for a Default Value) |
| Parameter table (Input / Output / Local / Event) | Action, block, screen |
| Flow table `# / Node / Value` | Every node of an action, in flow order; values are `code.cc` |
| `pre.code.cc` | Multi-line expression |
| Widget grid (`table.grid`, tree in `td.gl` with `├─ │ └─`, `div.prop` rows) | Widget tree with one copy cell per property; `prop is-note` rows for where-in-Studio hints |
| `span.tag` ("new") | New input, local or event |
| `div.card.ask` | Open questions with a "Building as" column |

A copy cell is any element with class `cc`. The template's first script gives ids (`cc-1`, `cc-2` …) to copy cells that have none; set an id by hand only on an element a `.copy` button targets (`data-target`). Click copies, the value turns green, Shift+click unmarks it; progress is kept in the browser's localStorage per page.

The template marks every value to fill as `{{...}}`; the checker reports any that are left. The scripts' few UI strings (Index, Expand all, Collapse, Jump to last copied, Reset, copied, the filter placeholder) are English; translating those strings to the guide's language is fine, but leave the logic as it is.

## Writing values (small mistakes this prevents)
- A copy cell must paste into Studio as-is: valid OutSystems syntax, ASCII outside literals (no `−` `–` `“ ”`), literals as `"..."` with `""` for a quote inside.
- OutSystems literals have no escapes: `\` is a plain backslash. Use `Chr(92)`, `Chr(34)`, `NewLine()` for special characters.
- Escape HTML inside values: `&lt;` `&gt;` `&amp;`. The copy script reads `textContent`, so the clipboard gets the real characters.
- One cell, one property. Use the property names Studio shows: Style Classes, Visible, Enabled, Value, Condition, Variable, Source, Prompt, On Click, On Change, Events (Properties → Events → + → pick `onblur`), Attributes (`aria-label`, `role`, `inputmode`), screen destinations (`MainFlow\Orders`).
- Use the right widget: an **Expression** holds an expression; a **Text** holds plain typed text (no quotes). Mark plain-text cells `data-kind="text"` and JavaScript cells `data-kind="js"` when the checker guesses wrong.
- Block instances: name the block, then each input and event handler. If widgets: the Condition, then the True and False branches.
- Client actions: say where each one lives, then inputs / outputs / locals, Function = Yes when it is a function, then every node. A **screen or block action has no output parameters** (inputs and locals only): anything that must return a value is a Logic → Client Actions action, and a guide step never says "screen action, output Result". When a client action calls the server, add an Exception Handler so a lost connection does not leave the UI locked.
- JavaScript that calls `$actions.X(...)`: pass every input of X. A callback that runs later (listener, timer, navigation handler) must not rely on the node's `$parameters` (a copy from when the node ran): it calls a screen action that reads the current variables (skill `odc-workflow`, section 9, "Client actions and JavaScript").
- An Exception Handler's path shares no node with the main path or with another handler of the same flow: Studio rejects it ("Flow path of exception handler '<A>' can't cross main path or other in flow '<Flow>'", *observed*). When a guide adds a branch to one handler that must do what another handler already does, tell the user to copy those nodes (select, Ctrl+C, Ctrl+V) and list every argument of the copies that must point at the copied nodes (`<Node>2.<Output>`), since the pasted names are Studio's choice; never write "connect to <node of the other handler>", and never add a shared empty Assign as a join point there.
- Write every If branch as "True →" and "False →" in the flow table, and check them in the graph after the build: a swapped branch compiles and silently does the opposite (*observed*).
- Server actions: say which version is a **mock** (now) and which is the **real** one (when the API exists).
- `Max` / `Min` return Decimal. Assigning to an Integer truncates implicitly; `DecimalToInteger(...)` rounds half to even. Write the one you mean.
- Roles: use the generated `Check<RoleName>Role()` functions (for example `CheckManagerRole()`), never invented variables.
- CSS: Expression and Text render as `<span>`, so a class that needs vertical margin, width, text-align, ellipsis or its own line must set `display`. Layout placeholders (Title, HeaderRight …) wrap their content in their own `div`; inside the header's flex row that div keeps its content width, so an ellipsis inside it only works once the placeholder div gets `min-width: 0` (*observed*). Do not reuse OutSystems UI class names (`main-content`, `sidebar`, `header`, `content`, `footer`, `main`, `layout`); link colours need `!important`.
- Mobile apps have no app Settings: extensibility settings replace them (docs-odc `building-apps/mobile/configuring-mobile-apps.md`). Do not design a mock or a switch around a Setting in a Mobile app.
- Write in the reader's language; keep widget, action and property names exactly as Studio shows them.

## Preview (when the change adds UI)
- A `<topic>-preview.html` that loads the app's real CSS and uses the tags ODC renders: Expression / Text = `span`, Container = `div`, Link = `a`, Button = `button`, If = no wrapper, block instance = `div.OSBlockWidget`, Input inside `span.input-text`.
- Let the preview switch states from its URL query (`?role=staff&store=0&closed=1`, `?demo=error`), so each state can be screenshotted without clicking.
- Take a screenshot and look at it: `python <skill-dir>/scripts/shot.py "<topic>-preview.html?role=staff&store=0" out.png --width 500 --height 1200` (about 500 px wide for phone, 820 for iPad, 1400 for desktop). It finds Edge, Chrome or Chromium, stops a browser that hangs after `--timeout` seconds and tries the next one, so the shell never blocks. Write PNGs outside the repository (a scratch folder).
- Do not screenshot a `#fragment`: headless Chrome / Edge paint a page scrolled to an anchor as a blank image (*observed*). For a long guide take one tall shot (`--height 6000`) and crop it.
- A preview can test itself: a `?demo=selftest` state that fires real click / input / blur events and prints the results on the page catches logic slips that a screenshot cannot.
