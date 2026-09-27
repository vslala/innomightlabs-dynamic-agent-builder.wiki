# Low Level Design: GitHub Wiki Documentation Hub

Date: 2026-09-21  
Status: ✅ Implemented. The wiki keeps each document's own file name (`LLD-*`, `PLAN-*`) instead of the domain-prefixed page names proposed below; the navigation shape, indexes, template, and paired-maintenance rule shipped as designed.  
Owner: InnomightLabs Engineering  
Scope: `wiki/` submodule, documentation currently under `api/docs/`, `spa/docs/`, and `docs/`

## Summary

Maintain architecture, product, and low-level design (LLD) documentation in paired code-local and GitHub Wiki copies. The wiki is the curated reader hub; the copies under `api/docs/`, `spa/docs/`, and `docs/` keep designs close to their implementation. The `wiki/` submodule is already connected to the repository wiki at:

- Main repository: `https://github.com/vslala/innomightlabs-dynamic-agent-builder`
- Wiki repository: `https://github.com/vslala/innomightlabs-dynamic-agent-builder.wiki.git`

The current wiki contains only `Home.md`. The main worktree contains 36 API documents, 4 SPA LLDs, and 4 top-level plans/designs. The existing documents already follow a useful `Date` / `Status` / `Owner` convention, but their physical location makes cross-cutting designs hard to discover.

The recommended solution is a **curated, flat GitHub Wiki page set** with a hand-authored `_Sidebar.md`, `_Footer.md`, architecture landing pages, and a standard LLD template. The sidebar supplies the hierarchy GitHub Wikis do not natively provide; individual LLD pages remain detailed implementation records and link back to exact code in the main repository.

Do not attempt custom CSS, JavaScript, or a documentation-site generator in the wiki. GitHub's supported wiki-branding surface is Markdown pages, including `_Sidebar.<extension>` and `_Footer.<extension>`. A disciplined visual language in Markdown is more durable and works on GitHub-hosted public and private wikis.

## Current State and Findings

### Documentation inventory

| Source | Count | Primary content |
| --- | ---: | --- |
| `api/docs/` | 36 | Agent runtime, memory, automations, skills/integrations, API/platform delivery |
| `spa/docs/` | 4 | Automation UI and design-system LLDs |
| `docs/` | 4 | Product plans and multi-tenancy foundation |
| `wiki/` | 1 | Placeholder `Home.md` |

The source docs use different lifecycle states, such as `Draft`, `Implemented`, and `Superseded`. The migration must preserve these states rather than presenting every historical design as current behavior.

### GitHub Wiki constraints that shape the design

1. A wiki is a separate Git repository. The `wiki/` directory is a submodule pinned to a wiki commit, so wiki changes require a commit in the wiki repository and then a submodule-pointer update in the main repository.
2. GitHub determines a page title from its filename. Wiki titles must not contain `\`, `/`, `:`, `*`, `?`, `"`, `<`, `>`, or `|`.
3. GitHub does not provide a true folder/sub-page navigation model for readers. Use a flat page namespace and express hierarchy with indented links in `_Sidebar.md`.
4. `_Sidebar.md` and `_Footer.md` are supported local wiki files. They are the appropriate mechanisms for persistent navigation and lightweight branding.
5. A wiki page is rendered in the wiki repository, not the application repository. Relative links such as `../api/src/...` will not reach the main codebase. Main-repository source links must be absolute GitHub URLs.
6. Browser-friendly brand elements are limited to Markdown, headings, tables, callouts/quotes, images, badges that GitHub permits, and Mermaid diagrams. Logo images should be hosted in a stable repository location or GitHub-managed wiki attachment location and have meaningful alt text.

## Goals

- Give a new developer a clear path from product overview to architecture, then to an individual design and its implementation.
- Make every maintained LLD easy to find by domain and lifecycle state.
- Retain design rationale, historic decisions, and implementation status.
- Establish a reliable paired-document workflow so the local LLD and matching wiki page are updated together.
- Make code references reliable and easy to review from a wiki page.
- Keep editing simple: Git, Markdown, Mermaid, and no new hosted service.

## Non-Goals

- Replacing code-adjacent contributor guides, runbooks, or API package documentation that belongs beside the code it explains.
- Building a custom documentation portal, search index, or custom GitHub theme.
- Making the wiki the system of record for secrets, operational credentials, or private customer data.
- Moving all Markdown indiscriminately. `README.md`, `CONTRIBUTING.md`, package-level contracts, and scripts' operational READMEs remain alongside their code unless separately reviewed.

## Recommended Information Architecture

Use page-name prefixes only as a stable source-file convention. The visible hierarchy is driven by `_Sidebar.md`; filenames remain flat to conform to GitHub Wiki behavior.

```mermaid
flowchart TD
    Home[Home: documentation front door]
    Home --> Start[Start Here]
    Home --> Product[Product and foundations]
    Home --> Platform[Platform architecture]
    Home --> Domains[Domain designs]
    Home --> Delivery[Delivery and operations]
    Home --> Reference[Reference and governance]

    Start --> Overview[System Overview]
    Start --> Guide[Documentation Guide]
    Product --> Roadmap[Product Plans]
    Product --> Tenancy[Multi-Tenancy]
    Platform --> Runtime[Agent Runtime]
    Platform --> Memory[Memory]
    Domains --> Automations[Automations]
    Domains --> Skills[Skills and Integrations]
    Domains --> Experience[SPA and Experience]
    Delivery --> Infra[Infrastructure and Releases]
    Reference --> Archive[Archive]
```

*The sidebar exposes the reader hierarchy; LLD pages stay flat, independently linkable wiki files.*

### Top-level sections

| Sidebar section | Reader question answered | Core pages |
| --- | --- | --- |
| **Start Here** | What is InnomightLabs and where should I start? | `Home`, `System Overview`, `Documentation Guide`, `Architecture Decision Records` (when introduced) |
| **Product and Foundations** | What business/product direction and cross-cutting constraints guide the platform? | product plans, `Multi-Tenancy Foundation`, marketplace concepts |
| **Platform Architecture** | How do agents, conversations, memory, and background work operate? | runtime, async turns/tools, durable orchestration, memory, scheduler |
| **Automations** | How are workflows modeled, authored, run, and observed? | backend module, action execution, foreach, heartbeats, SPA editor and smart values |
| **Skills and Integrations** | How do skills, OAuth, A2A, and artifacts work? | skill actions, Google, OpenAI, A2A, CLI, templates, file/report/artifact skills |
| **Experience** | How is the dashboard and end-user experience designed? | design system, canvas artifacts, multimodal, frontend LLDs |
| **Delivery and Operations** | How is the product deployed, released, and operated? | Railway migration, plugin download release, scheduler, production runbooks |
| **Reference and Archive** | What conventions govern documentation and which designs are historical? | glossary, LLD template, contribution guide, superseded/historical index |

### Recommended wiki file layout

This is a Git file listing, not a reader-facing directory hierarchy. It intentionally uses no nested paths.

```text
wiki/
├── Home.md
├── _Sidebar.md
├── _Footer.md
├── System-Overview.md
├── Documentation-Guide.md
├── Architecture-Index.md
├── Automations-Index.md
├── Skills-and-Integrations-Index.md
├── Experience-Index.md
├── Delivery-and-Operations-Index.md
├── LLD-Template.md
├── Glossary.md
├── Product-Plan-First-Revenue-Wedge.md
├── Foundation-Multi-Tenancy.md
├── Platform-Agent-Runtime-Refactor.md
├── Platform-Async-Chat-Turns.md
├── Platform-Dream-Framework.md
├── Automation-Backend-Module.md
├── Automation-Workflow-Editor-Redesign.md
├── Skill-Google-Drive-v1.md
├── Integration-OpenAI-OAuth-Provider.md
└── Archive-Index.md
```

The actual migration will add the complete current inventory, not only the representative files shown above. The prefixes (`Platform-`, `Automation-`, `Skill-`, and so on) help maintainers locate pages in Git while the sidebar gives readers friendly titles.

## Branding Plan

### Brand system

Use a restrained, developer-oriented presentation that works with GitHub light and dark themes:

1. **Identity**: start `Home.md` with an InnomightLabs logo (if an approved asset exists), the name **InnomightLabs Engineering Handbook**, and a one-sentence promise: _How the agent platform is designed, built, and operated._
2. **Section language**: use the same eight top-level labels everywhere—sidebar, Home cards/table, index pages, and page metadata.
3. **Page metadata**: place `Status`, `Owner`, `Last reviewed`, `Scope`, and optional `Tracker` directly below the H1. Use plain Markdown, not a metadata parser that GitHub Wiki does not provide.
4. **Lifecycle signals**: show a prominent text label near the top of each page:
   - `✅ Implemented` — design describes the shipped behavior; include an “As built” delta where needed.
   - `🚧 In progress` — implementation is actively underway.
   - `📝 Proposed` — design decision has not yet been implemented.
   - `📦 Historical` — retained for context; link to its replacement.
   - `↪ Superseded` — link first to the authoritative replacement.
5. **Visual rhythm**: use a single H1, a short summary, a metadata table, clear H2 sections, and Mermaid only where it clarifies a flow or model. Avoid decorative emoji in navigation; reserve the lifecycle symbols for page status.
6. **Accessible assets**: give the logo alt text, never encode critical information only in an image or color, and keep image widths reasonable for mobile readers.

### `Home.md` content

Home is a landing page, not a document dump. It should contain:

- A short platform introduction and approved logo/banner.
- A “Choose your path” table for **New engineer**, **Feature developer**, **Architecture reviewer**, and **Operator**.
- A “Current architecture” section linking to `System Overview`, the core domain indexes, and the current foundations.
- A “Recently changed” hand-maintained list (maximum five links, date and one-sentence context).
- A lifecycle legend and link to `Documentation Guide`.

### Proposed `_Sidebar.md`

```markdown
## InnomightLabs

- [Home](Home)
- [System Overview](System-Overview)
- [Documentation Guide](Documentation-Guide)

## Product and Foundations

- [Product Plans](Product-Plans-Index)
  - [First Revenue Wedge](Product-Plan-First-Revenue-Wedge)
  - [OEM Agent Platform](Product-Plan-OEM-Agent-Platform)
  - [Agent-Operated Infrastructure](Product-Plan-Agent-Operated-Infrastructure)
- [Multi-Tenancy Foundation](Foundation-Multi-Tenancy)

## Platform Architecture

- [Architecture Index](Architecture-Index)
  - [Agent Runtime Refactor](Platform-Agent-Runtime-Refactor)
  - [Async Chat Turns](Platform-Async-Chat-Turns)
  - [Async Tool Runtime](Platform-Async-Tool-Runtime)
  - [Durable Agent Orchestration](Platform-Durable-Agent-Orchestration)
- [Memory](Memory-Index)
  - [User-Scoped Memory Blocks](Memory-User-Scoped-Blocks)
  - [Dream Framework](Memory-Dream-Framework)

## Automations

- [Automations Index](Automations-Index)
  - [Backend Module](Automation-Backend-Module)
  - [Skill Actions](Automation-Skill-Actions)
  - [Unified Skill Actions](Automation-Unified-Skill-Actions)
  - [Foreach Construct](Automation-Foreach)
  - [Run Heartbeats](Automation-Run-Heartbeats)
  - [Workflow Editor Redesign](Automation-Workflow-Editor-Redesign)
  - [Smart Values](Automation-Smart-Values)
  - [Original Builder — Historical](Archive-Automation-Builder-Frontend)

## Skills and Integrations

- [Skills and Integrations Index](Skills-and-Integrations-Index)
  - [Google Drive v1](Skill-Google-Drive-v1)
  - [Google Mail Actions](Skill-Google-Mail-Actions)
  - [OpenAI OAuth Provider](Integration-OpenAI-OAuth-Provider)
  - [Agent2Agent](Integration-Agent2Agent-Index)
  - [CLI Executor](Skill-CLI-Executor)
  - [REST Template](Skill-REST-Template)
  - [Artifacts and Reports](Skill-Artifacts-and-Reports-Index)

## Experience

- [Experience Index](Experience-Index)
  - [Design System Hardening](Experience-Design-System-Hardening)
  - [Canvas Artifacts](Experience-Canvas-Artifacts)
  - [Multimodal Image Generation](Experience-Multimodal-Image-Generation)

## Delivery and Operations

- [Delivery and Operations Index](Delivery-and-Operations-Index)
  - [Scheduler Architecture](Operations-Scheduler-Architecture)
  - [Railway API Migration](Delivery-Railway-API-Migration)
  - [Plugin Downloads Release](Delivery-Plugin-Downloads-Release)

## Reference

- [Glossary](Glossary)
- [LLD Template](LLD-Template)
- [Architecture Decision Records](Architecture-Decision-Records)
- [Archive Index](Archive-Index)
```

### Proposed `_Footer.md`

```markdown
---

**InnomightLabs Engineering Handbook** · [Source repository](https://github.com/vslala/innomightlabs-dynamic-agent-builder) · [Documentation guide](Documentation-Guide) · [Report an issue](https://github.com/vslala/innomightlabs-dynamic-agent-builder/issues)

Documentation is maintained with the code. Check each page’s status and last-reviewed date before relying on a design as current behavior.
```

This footer makes the main repository and the documentation ownership model discoverable on every page without adding clutter to the sidebar.

## Standard LLD Page Contract

Use this template for every net-new LLD and normalize migrated pages opportunistically. Do not rewrite technical content merely to fit headings; preserve important implementation and historical context.

```markdown
# <Design title>

| Field | Value |
| --- | --- |
| Status | 📝 Proposed / 🚧 In progress / ✅ Implemented / 📦 Historical / ↪ Superseded |
| Owner | <team or role> |
| Last reviewed | YYYY-MM-DD |
| Scope | [`api/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/tree/main/api) |
| Tracker | <issue or `—`> |
| Replaces | <wiki link or `—`> |

> **Summary:** <Two to four sentences: problem, decision, and expected outcome.>

## Context and problem

## Goals and non-goals

## Design

## Data model and contracts

## Implementation map

| Area | Main-repository code | Responsibility |
| --- | --- | --- |
| API route | [`api/src/example/router.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/example/router.py) | HTTP boundary |

## Rollout and compatibility

## Validation

## Alternatives and decisions

## Related documentation

- [Parent domain index](Domain-Index)
- [Related design](Related-Design)
```

### Code reference policy

- Link to source with absolute URLs: `https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/<path>`.
- Link to a directory with `/tree/main/<path>`.
- Link to a line or tight range only when the page is documenting the code as it existed at review time. Use a commit-pinned GitHub permalink for that historical claim.
- Prefer branch links for living implementation maps, because they keep the wiki useful after routine refactors. Do not state that a branch link proves historical behavior.
- Put code links in a dedicated “Implementation map” table so readers can distinguish current code from proposed snippets.
- Never put credentials, live tokens, production endpoints containing secret material, or customer identifiers into wiki pages.

## Migration Plan

### Phase 0 — Decide ownership and safeguards

1. Retain LLDs and plans under `api/docs/`, `spa/docs/`, and `docs/`; maintain matching wiki pages as the curated reader hub.
2. Retain code-local execution contracts: `api/src/skills/SKILL_MANIFEST.md`, `api/src/skills/CONTRIBUTION.md`, `api/src/agents/architectures/CONTRIBUTING.md`, script READMEs, and package READMEs.
3. Define a documentation review rule: feature work that changes an approved design updates both its local document and wiki counterpart in the same pull request, or explicitly records why no design change is necessary.
4. Decide the wiki’s visibility deliberately. A public wiki makes every design and code link public; use a private repository/wiki if these designs should be internal.

### Phase 1 — Build the documentation shell

In the wiki submodule, add `Home.md`, `_Sidebar.md`, `_Footer.md`, the domain index pages, `Documentation-Guide.md`, `Glossary.md`, and `LLD-Template.md` before migrating long designs.

Acceptance criteria:

- Every sidebar link resolves.
- Every index page states its audience and shows current/proposed/historical designs separately.
- Home provides a path for readers who do not know the internal module names.
- Navigation is usable without relying on GitHub’s automatically generated page list.

### Phase 2 — Migrate current documents by domain

Copy each document to its assigned wiki page, then normalize only the top metadata block, cross-links, and source links. Preserve original dates, owners, status statements, diagrams, code blocks, and decisions.

| Current source | Wiki destination / treatment |
| --- | --- |
| `docs/PLAN-revenue-wedge-v1.md` | `Product-Plan-First-Revenue-Wedge.md` |
| `docs/PLAN-oem-agent-platform-v1.md` | `Product-Plan-OEM-Agent-Platform.md` |
| `docs/PLAN-infra-agent-wedge-v1.md` | `Product-Plan-Agent-Operated-Infrastructure.md` |
| `docs/LLD-multi-tenancy-foundation.md` | `Foundation-Multi-Tenancy.md` |
| `api/docs/LLD-agent-runtime-refactor.md`, `LLD-async-chat-turns.md`, `LLD-async-tool-runtime.md`, `LLD-durable-agent-orchestration.md` | `Platform-*` pages under Platform Architecture |
| `api/docs/LLD-memory-block-user-scoping.md`, `LLD-dream-framework.md` | `Memory-*` pages under Memory |
| `api/docs/LLD-automations-module.md`, `LLD-async-automation-test-run.md`, `LLD-automation-foreach-construct.md`, `LLD-automation-run-heartbeats.md`, `LLD-automation-skill-actions.md`, `LLD-unified-skill-automation-actions.md`, `LLD-automation-marketplace.md` | `Automation-*` pages |
| `spa/docs/LLD-automation-smart-values.md`, `LLD-automation-workflow-editor-redesign.md` | `Automation-Smart-Values.md`, `Automation-Workflow-Editor-Redesign.md` |
| `spa/docs/LLD-automation-builder-frontend.md` | `Archive-Automation-Builder-Frontend.md`; mark historical because the current editor design explicitly retires the React Flow canvas |
| `api/docs/LLD-google-drive-skill-v1.md`, `LLD-google-mail-skill-actions.md`, `LLD-cli-executor-skill-architecture.md`, `LLD-rest-template-skill.md`, `LLD-tool-command-execution.md`, `LLD-upload-file-artifact-skill.md`, `LLD-html-report-skill.md`, `LLD-league-insights-html-report-skill.md` | `Skill-*` pages and an artifacts/reports index |
| `api/docs/LLD-openai-oauth-provider.md`, `BLOG-openai-oauth-codex-integration.md` | `Integration-OpenAI-OAuth-Provider.md` and `Explainers-OpenAI-OAuth-Codex.md` |
| `api/docs/LLD-agent2agent-client-dcr-oauth-plan.md`, `LLD-agent2agent-client-skill.md`, `LLD-agent2agent-domain-allowlist-settings.md`, `LLD-agent2agent-public-discovery.md` | Individual `Integration-Agent2Agent-*` pages plus `Integration-Agent2Agent-Index.md` |
| `api/docs/LLD-canvas-artifacts.md`, `LLD-multimodal-image-generation-v1.md`, `spa/docs/LLD-frontend-design-system-hardening.md` | `Experience-*` pages |
| `api/docs/LLD-scheduler-architecture.md`, `LLD-railway-api-migration.md`, `LLD-plugin-downloads-release.md` | `Operations-*` / `Delivery-*` pages |
| `api/docs/LLD-agent-marketplace.md`, `LLD-automation-marketplace.md`, `LLD-tender-matching-mvp.md` | Product/domain pages; status must be confirmed before public prominence |
| `api/docs/code-review-agents-module-2026-08-28.md` | `Archive-Code-Review-Agents-Module-2026-08-28.md` or retain only as a linked review artifact |

### Phase 3 — Validate and establish paired maintenance

1. Review every migrated page for broken relative links. Convert cross-page links to wiki links and implementation links to absolute main-repository URLs.
2. Run a manual link check from GitHub’s rendered wiki, including sidebar/footer on mobile width.
3. Confirm Mermaid diagrams render. Fix only syntax/rendering incompatibilities; retain diagrams as Mermaid instead of replacing them with images.
4. Keep every source document in place and add a short wiki-hub link near the local documentation index where useful.
5. Keep the root `AGENTS.md` documentation index as the codebase navigation reference; add the wiki home/index URL as the reader-facing handbook link.
6. Update `README.md`, `api/README.md`, and `spa/README.md` to explain that local and wiki copies are maintained together.

Treat the local page and its wiki counterpart as a paired change. Review their title, status, decisions, code references, and Mermaid diagrams together before merging.

### Phase 4 — Maintain the handbook

- Each wiki page has an owner and `Last reviewed` field.
- Quarterly, review the Home “recently changed” list and page lifecycle labels.
- A new LLD starts in the appropriate local docs directory and is added to the wiki from `LLD-Template.md` in the same change.
- When an LLD is superseded, retain it, change its status to `↪ Superseded`, and place the replacement link immediately beneath metadata.
- Keep `_Sidebar.md` deliberately curated. Do not add every page to the first navigation level.

## Git Workflow

The separate repository relationship is intentional and must be visible in contributor workflow:

```bash
# 1. Update the local LLD under api/docs/, spa/docs/, or docs/.
# 2. Update the matching wiki page in the submodule.
cd wiki
# edit matching Markdown files, indexes, or navigation as needed
# review, commit, and push the wiki repository's default branch

# 3. Record both the local document and the new wiki commit in the application repository.
cd ..
git add api/docs spa/docs docs wiki
# commit the paired documentation update
```

Only the wiki default branch is live to readers. For reviewed changes, use a branch in the wiki repository, open a pull request if repository policy supports it, merge to the default branch, then update the main repository submodule pointer in the associated application pull request.

## Alternatives Considered

| Alternative | Decision | Reason |
| --- | --- | --- |
| Keep LLDs only under `api/docs/` and `spa/docs/` | Reject | Code-local documents are valuable, but alone they do not provide cross-cutting reader navigation and presentation. |
| Use GitHub Wiki as a flat, uncurated page list | Reject | It does not provide a coherent reader journey or lifecycle visibility at the current documentation volume. |
| Use nested wiki folders as sub-pages | Reject | GitHub wiki page titles disallow `/`; navigation must be modeled through page links and `_Sidebar.md`. |
| Add custom CSS/JS or an external generator for branding | Reject for v1 | Unsupported or operationally expensive relative to the need; GitHub Wiki Markdown, sidebar, footer, and asset conventions are sufficient. |
| Maintain paired LLDs in code and wiki | Accept | Local copies keep designs close to implementation; the wiki provides discoverability. Drift is controlled by requiring both copies to change in the same pull request. |
| Move all documentation to the wiki | Reject | Code-local contribution contracts and operational instructions are more maintainable adjacent to their executable context. |

## Definition of Done

- `wiki/` contains the navigation shell, template, glossary, domain indexes, and all selected LLD/plan pages.
- The wiki Home, sidebar, and footer make sense to a first-time reader.
- Every maintained LLD includes lifecycle status, owner, review date, summary, and an implementation map.
- All code links resolve to the main repository.
- Historical/superseded designs visibly point to their successor.
- Every migrated LLD has a maintained local copy and matching wiki page, with matching status, decisions, code references, and diagrams.
- Root/API/SPA entry-point READMEs direct readers to both the local documentation and the wiki handbook.
