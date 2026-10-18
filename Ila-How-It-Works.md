# How Ila Works, Step by Step

| Field | Value |
| --- | --- |
| Status | ✅ Implemented (explains the code as built) |
| Owner | InnomightLabs Engineering |
| Last reviewed | 2026-10-15 |
| Code | [`api/src/builder/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/builder), [`vishwakarma.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/agents/architectures/vishwakarma.py), [`blueprints/book.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/blueprints/book.py) |

Ila is the solution builder. This page follows four things people ask about her, each as a short sequence of
steps with what runs in the backend. Design background: `docs/LLD-solution-blueprints.md` and `docs/LLD-ila-capabilities.md`.

## The three ideas that explain everything

1. **Ila is not a stored agent.** Every message builds an `Agent` object for that one turn
   (`builder/ila.py:ila_agent`) and runs it on the Vishwakarma architecture.
2. **Ila only writes YAML and talks.** Validating, asking the person for settings, approving and building are done
   by tools and the system. A model can't write a user message, so it can't approve its own plan.
3. **What she knows is a book, generated from code.** Her prompt carries the book's index; she opens pages when
   she needs the detail.

Between turns the only memory of her work is the `BuilderSession` row: the draft YAML, the `plan_id`, which book
pages are open, and the turn number. Chat history keeps messages but not tool calls, so the row carries the rest.

```mermaid
flowchart LR
    subgraph SPA["Dashboard (SPA)"]
        chat["Build page chat"]
    end
    subgraph API["API"]
        router["builder/router.py"]
        arch["VishwakarmaArchitecture\n(one turn)"]
        tools["builder/tools.py\nBuilderTools"]
        book["blueprints/book.py\nthe book"]
        engine["blueprints/ engine\nvalidate, plan, apply"]
    end
    llm[("LLM provider\nthe person's own")]
    session[("BuilderSession\nDynamoDB")]

    chat -- "send-message (SSE)" --> router
    router --> arch
    arch <-- "prompt, tool calls" --> llm
    arch -- "runs tool calls" --> tools
    tools --> book
    tools --> engine
    arch <-- "load / save the draft" --> session
    tools <--> session
    arch -- "text, form, canvas events" --> chat

    classDef box fill:#e8f1ff,stroke:#2b5cab,color:#10243f
    classDef store fill:#fff4d6,stroke:#b07d00,color:#3d2c00
    class router,arch,tools,book,engine box
    class llm,session store
```

*The person's provider runs the model; our API runs everything else. Solid arrows into the SPA are the streamed
events described in section 2.*

---

## 1. "What can you build?"

The person types a message. Ila has no list of capabilities written into her prompt. She reads the **book index**
that was generated for this turn.

### Steps

1. The SPA posts the message to `POST /builder/{conversation_id}/send-message`. The router loads the session
   in the caller's own partition (404 if it isn't theirs) and refuses with 409 if a turn is still running.
2. `start_turn` runs `VishwakarmaArchitecture._run_turn`. It bumps `session.turn`, drops book pages opened too
   long ago, and saves the person's message.
3. It builds the system prompt: persona, workflow rules, the **book index** (every page, one line each), any open
   pages, the current draft.
4. The model reads the index. For "what can you build?" the workflow tells her to call `show_form` with one
   choice field listing the **recipes** from the book, plus "Something else".
5. `show_form` returns a form payload. The architecture turns it into a `UI_FORM_RENDER` event, so the chat shows
   the choices under her one-line message.
6. The person's pick comes back as their next message, and the turn cycle starts again.

```mermaid
sequenceDiagram
    actor P as Person
    participant R as router.py
    participant V as Vishwakarma turn
    participant B as Book (generated)
    participant L as LLM
    participant T as show_form tool

    P->>R: "What can you build?"
    R->>V: start_turn(ila_agent(session))
    V->>B: build_vishwakarma_system_prompt
    B-->>V: index: kinds, skills, recipes
    V->>L: system prompt + chat history
    L->>T: show_form(choice: recipe titles + Something else)
    T-->>V: ui_form_render payload
    V-->>P: SSE: form event, then Ila's one line
    P->>R: picks "Lead qualifier" (form answer as a message)
```

*She only calls `show_form`; she doesn't open any page yet. Opening is for building, not browsing.*

### Who does what

| Step | Ila | Backend |
| --- | --- | --- |
| Know what exists | Reads the index in her prompt | `blueprints/book.py` generates it each turn |
| Offer choices | Calls `show_form` | `skills/lead_capture/actions.py:render_custom_form` shapes the form |
| Show the choices | Nothing | Chat renders the form from `UI_FORM_RENDER` |

---

## 2. How Ila plans a blueprint

This is the main flow. Ila drafts; the system checks and asks; the person approves; the system builds.

### Tool order

| # | Tool | Ila's part | The tool's part |
| --- | --- | --- | --- |
| 1 | `open_pages` | Asks for the pages for the closest recipe and the kinds and skills she will use | Stores them in `session.opened_pages`; the prompt is rebuilt so they appear under `<open_pages>` |
| 2 | `show_form` | Asks the questions the draft still needs (params, at most two design questions) | Returns the form for the chat |
| 3 | `plan_blueprint` | Sends the whole YAML and param values | Validates, asks for what only the person can give, plans, and returns one answer (below) |
| 4 | *(the person)* | Describes the plan in two or three sentences | Chat shows a drawing and an approval form |
| 5 | `apply_blueprint` | Calls it only after the person chose "Apply this plan" | Checks the approval, builds, records a kit version |
| 6 | `get_build_status` | Answers "is it ready?" | Reports crawl progress, resources and outputs |

### Inside `plan_blueprint`

The tool runs the same steps every time, then walks a list of **gates**. The first gate with an answer is the
tool's result, and the last gate always answers.

```mermaid
flowchart TD
    start["plan_blueprint(yaml, params)"] --> pin["Pin ids from the kit and fill in\nthe person's earlier skill answers"]
    pin --> req["REQUIREMENTS: what is still missing\nfrom the person?\n(account connection, skill settings)"]
    req --> val["validate_blueprint"]
    val --> g1{"AuthorIssues:\nmistakes in the YAML?"}
    g1 -- yes --> r1["issues + the book page that explains each\n(Ila fixes and plans again)"]
    g1 -- no --> g2{"NeedsPerson:\nconnection or setting missing?"}
    g2 -- yes --> r2["needs_connection card or needs_input form\n(Ila says one line and stops)"]
    g2 -- no --> plan["plan against the account"]
    plan --> g3{"Blocked:\nname taken, plan limit,\nprovider not set up?"}
    g3 -- yes --> r3["blockers (Ila explains)"]
    g3 -- no --> g4{"NothingToChange:\nplan equals what exists?"}
    g4 -- yes --> r4["nothing_to_change (no approval asked)"]
    g4 -- no --> g5["AwaitApproval: set plan_id,\nsave the drawing, build approval form"]
    g5 --> r5["ok + plan_id + form + canvas"]

    classDef gate fill:#e8f1ff,stroke:#2b5cab,color:#10243f
    classDef answer fill:#e6f6ea,stroke:#2f7d3f,color:#0f2e17
    class g1,g2,g3,g4,g5 gate
    class r1,r2,r3,r4,r5 answer
```

*Gates live in `builder/plan_gates.py` (`PLAN_GATES`), requirements in `builder/requirements.py`
(`REQUIREMENTS`). A new check is a new list entry, not a new `if` in the tool.*

### From "ok" to a built solution

```mermaid
sequenceDiagram
    actor P as Person
    participant L as Ila (LLM)
    participant T as BuilderTools
    participant S as BuilderSession
    participant E as Blueprint engine
    participant C as Chat (SPA)

    L->>T: plan_blueprint(yaml, params)
    T->>S: save draft, clear plan_id
    T->>E: validate, plan
    E-->>T: plan (create / update / keep)
    T->>S: plan_id = hash(yaml + params)
    T-->>C: approval form + blueprint drawing
    T-->>L: ok, plan_id, steps
    L-->>C: "Here is what I'll build..." (text)
    P->>C: chooses "Apply this plan"
    C->>L: next message is the form submission
    L->>T: apply_blueprint(plan_id)
    T->>S: is plan_id the current one?
    T->>T: does the person's latest message approve it?
    T->>E: deploy_blueprint (apply with undo log, record kit version)
    E-->>T: Deployed (resource ids, outputs)
    T->>S: pin the draft to the real ids
    T-->>C: "built" drawing
    T-->>L: outputs, resources
    L-->>C: what was built, and steps to try it
```

*`plan_id` is a hash of the exact YAML and params. A different draft has a different id, so Ila can't apply
something other than what the person saw.*

### Who paints the final output on the screen

Not Ila. Her words are text; the form and the drawing come from tool results.

1. A tool returns JSON. `plan_blueprint` returns the approval form payload (`type: ui_form_render`) and a nested
   `canvas` (a saved HTML artifact drawn by `builder/canvas.py` and
   `builder/templates/blueprint_canvas.html.j2`).
2. `agents/tool_results.py:interpret_tool_result` recognises each payload. `UiFormRender` becomes a
   `UI_FORM_RENDER` event. `AttachedCanvas` becomes a `CANVAS_ARTIFACT_READY` event and is also added to the
   message's `canvases`.
3. The architecture streams those events to the SPA, and `ConversationDetail.tsx` renders the form under the
   message and the canvas in a sandboxed iframe.
4. When the turn ends, the assistant message is saved with its `canvases`, so the drawing survives a reload.

```mermaid
flowchart LR
    tool["Tool result (JSON)\nform payload + canvas"] --> interp["interpret_tool_result\nagents/tool_results.py"]
    interp -- "UI_FORM_RENDER" --> sse["SSE stream"]
    interp -- "CANVAS_ARTIFACT_READY" --> sse
    interp -- "canvas added to message" --> msg[("Assistant message\nwith canvases")]
    sse --> spa["ConversationDetail.tsx\nform + sandboxed canvas iframe"]
    llm["Ila's text"] --> sse
```

*The drawing is decoration: if saving it fails, the plan and build go on without it.*

**Before / after.** When a plan rewrites a long text, such as an agent's instructions, the drawing opens on a
**Before / after** tab: each changed line struck through or highlighted, with two unchanged lines around it. The
person approves the exact words, not Ila's description of them. `canvas.text_diffs` compares what the plan found
(`Change.existing.observed`) with the new spec, for any long text field of any kind.

### Side paths

- **Skill settings.** When a skill needs values only the person knows (where emails go), `NeedsPerson` returns
  `needs_input` and the chat shows a form built from the skill's manifest. The next message is the answer;
  `requirements.absorb_answers` puts it into the draft before Ila sees the turn.
- **Connecting an account.** A missing MCP sign-in becomes a Connect card (`needs_connection`). The person's
  click calls `POST /builder/{id}/connect`; Ila never does that herself.
- **Changing something that exists.** She reads it under **Your account** in the book (section 4), then calls
  `add_to_draft` with its page id. That puts the resource in the draft with its `id`, so the plan updates it rather
  than building a second copy.

---

## 3. How Ila knows which resources to include

She isn't given a rule table. Three things in the book route her, and the engine catches what she gets wrong.

### Steps

1. **The index says when each kind fits.** Every kind declares a `use_when` line in the person's words, e.g.
   *"Capture leads or any details from the people an agent talks to"* for `LeadForm`, or *"Put an agent on a
   website as a chat bubble"* for `WidgetKey`. It is shown in the index next to the page id.
2. **Recipes are worked examples.** Each file in `blueprints/examples/*.yaml` is a recipe page showing which
   kinds go together (a docs assistant is a knowledge base, an agent and a widget). She starts from the closest
   recipe and adapts it.
3. **She opens the pages she will write.** The workflow says: open a kind or skill page before writing it. The
   page lists the fields, references (an agent names its knowledge base by resource name) and an example.
4. **The system checks her choices.** Missing references, unknown kinds, wrong fields and skills that aren't
   ready are caught by `validate_blueprint`. Each issue returns the page id that explains it, and that page is
   opened for the next attempt.
5. **If no page covers the request**, the book intro tells her to say plainly what she can't build yet and offer
   the closest recipe.

```mermaid
flowchart TD
    ask["Person: 'I want a chat assistant that answers\nfrom my docs and collects demo requests'"] --> idx["Index lines with use_when:\nKnowledgeBase, Agent, WidgetKey, LeadForm,\nrecipe/docs-assistant, skill/lead_capture"]
    idx --> pick["Ila picks the kinds and the closest recipe"]
    pick --> open["open_pages for each one"]
    open --> write["Writes resources and references\n(widget -> agent -> knowledge base, lead form)"]
    write --> plan["plan_blueprint"]
    plan --> ok{"valid?"}
    ok -- "no: missing reference,\nunknown field" --> fix["issue + page id, page opened"]
    fix --> write
    ok -- yes --> next["gates, then approval"]
```

*Search is the fallback: `search_book` scores titles and ids highest, then index lines, then page text, and
returns page ids for her to open. It covers the person's resources too (by name), and takes a `prefix` such as
`account/Agent` or `skill/` to search one part of the book; a narrow prefix reads only that kind from the account.*

---

## 4. How the book is shown to Ila

The book is built in code on every turn, not stored.

### Steps

1. `VishwakarmaArchitecture._book(state)` asks `SkillService.list_catalog` which skills are actually usable
   for this account (an account to connect, a skill that's off), and calls `blueprint_book(ready=..., owner=...)`.
   It is rebuilt whenever a tool changes the prompt, since a build may have changed the account.
2. `blueprint_book` assembles **page sources**, each producing one chapter:

   | Chapter | Source | One page per | Generated from |
   | --- | --- | --- | --- |
   | Guides | `GuidePages` | the document | the `Blueprint` model |
   | Resource kinds | `KindPages` | entry in `RESOURCE_KINDS` | the kind's spec model, `use_when`, an example resource |
   | Skills (four chapters by setup tier) | `SkillPages` | skill manifest | the manifest, split into READY, SETTINGS, ACCOUNT, SECRETS |
   | Recipes | `RecipePages` | file in `blueprints/examples/` | the example's metadata and YAML |
   | Your account | `AccountPages` | kind, then each resource, then its long texts | the person's account, read when a page is opened |

3. The prompt template `sections/book.j2` prints every chapter's title and intro, then one line per page:
   `` `kind/Agent`: Agent. <summary> Use when: <use_when> <note> ``. This **index** is always in the prompt.
4. When Ila calls `open_pages`, the ids go into `session.opened_pages` with the current turn. The tool is marked
   `mutates_prompt_context`, so the loop rebuilds the prompt and the full pages appear under `<open_pages>`.
5. A page stays in the prompt for `ILA_PAGE_RETENTION_TURNS` turns (default 3, this one included). Each new turn
   drops older pages from the session. Opening again restarts the count.

```mermaid
flowchart LR
    subgraph sources["Page sources (generated from code)"]
        g["GuidePages\nBlueprint model"]
        k["KindPages\nRESOURCE_KINDS"]
        s["SkillPages x4\nskill manifests"]
        r["RecipePages\nexamples/*.yaml"]
    end
    sources --> book["Book\nchapters of pages"]
    book --> index["Index lines\nalways in the prompt"]
    book --> pages["Page bodies"]
    session[("session.opened_pages\npage id -> turn")] --> view["pages_in_view\nlast N turns"]
    pages --> view
    index --> prompt["System prompt"]
    view -- "under open_pages" --> prompt
    tool["open_pages tool"] --> session
    tool -- "PromptRefreshNeeded:\nrebuild the prompt" --> prompt
```

*Add a resource kind, a skill manifest or an example blueprint and its page appears in the index with no change
to the prompt or to `builder/`. Don't write capability lists into her prompt by hand.*

### Pages nest, and some are made when opened

A page can have children, and its id is its place: `account/Agent/<id>/instructions` is under
`account/Agent/<id>`. The index lists only each chapter's own pages. An open page lists the pages under it, so Ila
digs only where the question leads.

The **Your account** branch can't be written ahead of time, because it shows the person's own data. A
`PageResolver` makes those pages when they are opened, through each kind's `existing()`, `read()` and `observe()`,
so a turn reads only what she asks for. A new resource kind becomes readable here with no new tool.

```mermaid
sequenceDiagram
    participant L as Ila (LLM)
    participant T as open_pages
    participant B as Book
    participant A as AccountPages (resolver)
    participant K as AgentKind

    L->>T: open_pages(["account/Agent"])
    T->>B: get("account/Agent")
    B->>A: resolve("account/Agent")
    A->>K: existing(owner)
    K-->>A: id, name, one line each
    A-->>B: list page, one child per agent
    Note over L: Next prompt shows the list under open_pages
    L->>T: open_pages(["account/Agent/a-1"])
    B->>A: resolve("account/Agent/a-1")
    A->>K: read(owner, "a-1"), observe(record)
    A-->>B: its YAML, long texts as children
    L->>T: open_pages(["account/Agent/a-1/instructions"])
    Note over L: The full instructions, then add_to_draft("account/Agent/a-1") to change it
```

*Reading is pages; changing is one tool, `add_to_draft`. An agent becomes the whole draft (with its knowledge,
skills and widgets); a lead form or automation joins the draft.*

### Why pages, not one big prompt

A full schema for every kind and skill would crowd out the conversation. The index costs one line per page, and
only the pages in use cost their full size, and only for a few turns.

---

## Where to read the code

| Question | Start here |
| --- | --- |
| Entry points | `api/src/builder/router.py` |
| The turn loop | `api/src/agents/architectures/vishwakarma.py` |
| Prompt pieces | `api/src/agents/architectures/vishwakarma_prompt.py`, `api/src/agents/prompt_templates/vishwakarma/sections/` |
| Tools | `api/src/builder/tools.py` |
| Gates and requirements | `api/src/builder/plan_gates.py`, `api/src/builder/requirements.py` |
| Approval | `api/src/blueprints/approval.py` |
| The book | `api/src/agents/book.py` (mechanism), `api/src/blueprints/book.py` (pages), `api/src/blueprints/account_pages.py` (Your account) |
| What reaches the screen | `api/src/agents/tool_results.py`, `spa/src/pages/dashboard/ConversationDetail.tsx` |
| The engine | `api/src/blueprints/service.py`, `planner.py`, `executor.py`, `kits.py` |

## Related documentation

- [Experience Index](Experience-Index)
- [Canvas Artifacts](LLD-canvas-artifacts)
