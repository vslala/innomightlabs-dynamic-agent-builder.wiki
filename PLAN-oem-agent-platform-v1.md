# Plan: Recurring Revenue via an Embedded (OEM) Agent Platform

Date: 2026-09-20
Status: Proposal
Relates to: `docs/PLAN-infra-agent-wedge-v1.md` (the vertical alternative)
Constraints assumed: 6–12 months runway; founder willing to do sales calls; goal is recurring revenue.

## The question

Can the platform become repeatable revenue by exposing ready-to-use agent APIs — customer logs in,
adds their own LLM provider, and consumes agents with knowledge bases, the skill engine, and
automations?

The recurring-revenue goal is right. The proposed **buyer** is wrong. Sell the same platform to
software vendors who need to embed AI features, not to individual developers.

## Current state: the API product does not exist yet

This is a build, not a repositioning:

- `AgentApiKey` is documented as "API key for agent **widget** authentication"
  (`api/src/apikeys/models.py:54`) and is scoped to a single `agent_id`.
- `WidgetAuthMiddleware` validates API keys only for paths beginning `/widget`
  (`api/src/widget/middleware.py:39`).
- All substantive routers — agents, knowledge, skills, automations, memory, scheduler — sit behind
  `AuthMiddleware` and a JWT bearer (`api/main.py:124`, `api/src/auth/jwt_utils.py:10`).
  They are dashboard-session endpoints, not a public API.
- No versioned prefix (`/v1`), no committed OpenAPI artifact, no client SDK.
- Tenancy does not exist: `user_id = user_email` (`api/src/agents/router.py:176`), and
  `api/src/middleware/` contains only `request_id.py`.

## Why a developer-facing agent API is the weakest option

1. **Commoditized from above and below.** AWS Bedrock AgentCore, Google Vertex AI Agent Engine, and
   Azure AI Foundry Agent Service ship managed agent runtimes with memory, tools, and sandboxes.
   Funded startups (LangGraph Platform, Letta, Mastra, CrewAI) sit alongside; free open source
   (Dify, Flowise, n8n) sits underneath. One founder cannot fight all three tiers.
2. **BYO-key removes the expanding meter.** Inference is what grows with customer success. If the
   customer supplies the key, revenue is flat while vector storage, orchestration, scheduler runs,
   and support costs scale with their usage. Seats are resisted by developers; per-request pricing
   feels arbitrary. The existing tiers already show the problem: $20/mo for 50,000 messages.
3. **API-first conceals the moat.** The differentiators — brokered sandbox, command policy, STS
   scoping, per-tool audit rows — are invisible behind a "chat + RAG + tools" API surface.
4. **Motion mismatch.** Self-serve developer infrastructure requires large top-of-funnel volume.
   A $49/mo API cannot be sold on sales calls, which is the stated strength.
5. **No switching cost.** Replacing a generic agent API with LangGraph is a weekend of work.

## The reframe: ISV / OEM buyer

**Buyer:** a B2B SaaS company that must ship AI agent features and does not want to build agent
infrastructure — knowledge bases, memory, a skill engine, automations, multi-tenancy, scheduling.

What changes versus the developer API, with the same core technology:

| Dimension | Developer API | OEM platform |
| --- | --- | --- |
| BYO provider key | Neutral; kills the meter | **Requirement.** Vendor controls COGS and keeps data in their own account |
| ACV | $20–99/mo | $20k–100k+/yr, annual contracts |
| Meter that compounds | Inference (given away) | Platform fee + per-end-tenant, grows with *their* customer base |
| Switching cost | A weekend | A rewrite of their AI features |
| Sales motion | Self-serve funnel | Sales calls |
| Platform breadth | Unused surface area | The feature checklist they would otherwise build |
| Competition | Hyperscalers + startups + OSS | Thin — hyperscalers do not white-label; OSS does not sell multi-tenancy or SLAs |

The existing dashboard is not overhead in this model; it becomes the vendor's admin console.

```mermaid
flowchart TD
  ISV["ISV / SaaS vendor<br/>(the paying customer)"]
  subgraph plat["InnomightLabs platform"]
    TEN["Tenant / org model<br/>NEW"]
    API["Versioned public API<br/>key auth, all routers<br/>NEW"]
    MET["Per-tenant metering<br/>+ dollar attribution<br/>NEW"]
    CORE["Agents · memory · dream<br/>KB · skills · automations<br/>scheduler · sandbox"]
    WL["White-label<br/>theme, domain, widget"]
  end
  EU1["Their customer A"]
  EU2["Their customer B"]
  PROV["ISV's own LLM provider account<br/>(BYO key — their COGS, their data)"]

  ISV -->|"annual contract"| plat
  ISV --> TEN
  TEN --> API --> CORE
  CORE --> PROV
  MET --> ISV
  CORE --> WL
  WL --> EU1
  WL --> EU2
  EU1 --> MET
  EU2 --> MET

  classDef new fill:#fde68a,stroke:#b45309,color:#1f2937
  classDef have fill:#d1fae5,stroke:#047857,color:#1f2937
  class TEN,API,MET new
  class CORE,WL have
```
Amber is new; green is shipped. The compounding meter is end-tenant count, not tokens.

## Gap list for OEM readiness

**Blocking (no deal closes without these)**

1. **Tenant/org model.** Replace `user_id = user_email` with an org entity; users belong to orgs;
   every resource is org-scoped. Touches agents, knowledge, skills, automations, memory,
   rate limits, and analytics. This is the largest single item and everything else depends on it.
2. **Public API surface.** Extend API-key auth beyond `/widget` to all routers, scoped to an org
   rather than one `agent_id`. Add a `/v1` prefix and a stability contract.
3. **Per-tenant isolation guarantees.** Verify the memory scoping in
   `api/docs/LLD-memory-block-user-scoping.md` holds across orgs, not just widget users.
4. **Per-tenant metering with dollar attribution.** `api/src/token_usage/` aggregates tokens per
   `(agent, period, model)` with no price table and no org rollup. Required to invoice and to let the
   vendor bill their own customers.
5. **Quotas and rate limits per tenant.** `api/src/rate_limits/` keys off `user_email` today.

**Required to be credible in procurement**

6. SSO (SAML/OIDC) and roles.
7. Committed OpenAPI spec plus at least one SDK (TypeScript first, then Python).
8. Webhooks and idempotency keys for programmatic integration.
9. Audit log export (the per-tool `AUDIT#` rows already exist — expose and export them).
10. White-label: theming, custom domain, branding removal in the widget and emails.
11. Data residency options — region-pinned Bedrock and Ollama already support the story.
12. SLA, status page, and a support tier.

**Deliberately excluded from v1**

- Marketplace payments, consumer pricing tiers, the VS Code extension,
  `api/src/research_workspaces/` (empty package — delete it).

## Phasing

**Phase 1 — Tenancy and metering.** Items 1, 4, 5. This is the no-regret build: it is equally
required by the infra-agent vertical, by approval workflows, and by any business that charges an
organization rather than an individual. Nothing else can be sold until it exists.

**Phase 2 — Design-partner OEM deal.** Do not build the full API surface on spec. Find one ISV,
sign a paid pilot, and build items 2, 3, and 6–8 against their actual integration. One real
integration will define the API better than any amount of design work.

**Phase 3 — Productize.** Items 9–12, reference docs, a second and third customer. Only now is the
self-serve developer tier worth adding, as a funnel into OEM conversations rather than as the product.

**Phase 4 — Flagship vertical as proof.** Ship the infra-agent from
`docs/PLAN-infra-agent-wedge-v1.md` *on* the platform. It becomes the reference implementation and
the case study — "this product is built on our platform" — rather than a second business to sell in
parallel.

## Pricing structure

Price the two things that grow: end-tenants and run volume. Do not price seats, and do not price
tokens you do not pay for.

- **Platform fee**, annual, by tier — covers the vendor's own use and the admin console.
- **Per-end-tenant** fee above an included allowance — this is the compounding meter.
- **Run/automation volume** overage for heavy workloads.
- **Add-ons**: self-hosted deployment via the existing Terraform, data residency, SSO, premium SLA.

Category norms put the platform fee in the low tens of thousands per year for mid-market ISVs, with
enterprise custom. Verify against two or three real quotes before publishing anything.

## Risks

- **Tenancy migration is invasive.** Identity is an email string throughout the codebase. Do this
  once, deliberately, with tests, before selling anything that depends on it.
- **Concentration.** The first one or two OEM customers will be most of the revenue and will steer
  the roadmap. Accept it early; resist it by customer three.
- **Long sales cycles.** OEM deals involve security review and procurement. With 6–12 months of
  runway, start conversations during Phase 1, not after Phase 3.
- **Support burden.** An ISV's outage becomes the platform's outage. Price the SLA accordingly and
  do not promise one before the durable-orchestration work is proven under load.
- **The recurring failure mode.** Building capability without a named buyer produced the current
  situation. Phase 2 exists specifically to prevent repeating it — no API surface without a design
  partner's integration driving it.

## The honest fork

Two coherent businesses, not one:

- **Vertical (infra-agent):** narrow, defensible, own the whole outcome, $500–2,500/mo, faster to
  first revenue, uses maybe 30% of what has been built.
- **OEM platform:** higher ACV, sales-driven, thin competition, uses nearly everything that has been
  built, but needs the tenancy migration before any deal can close.

Both need Phase 1. Build that first, and start OEM conversations while it is in progress — the
conversations are free and they will tell which of the two to commit to.
