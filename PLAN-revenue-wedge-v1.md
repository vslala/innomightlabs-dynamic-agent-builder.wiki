# Plan: First Revenue Wedge

Date: 2026-09-19
Status: Proposal
Scope: `api/`, `spa/`, `spa/widget/`, `plugins/wordpress/`

## Summary

The platform is not short of features. It has 34 LLDs, near-zero `TODO`/`NotImplementedError`
markers in `api/src`, live Stripe products with prod price IDs, and a working checkout flow. The
reason no money is arriving is narrower and more fixable than "we need to build more":

1. Every path that reaches a **paying business** is blocked by one small, specific gap.
2. The product asks the buyer to do the assembly work, then charges $5–20 for the privilege.

This plan picks one wedge, names the three gaps that block it, and sequences the work so revenue
becomes possible in weeks rather than quarters.

## Diagnosis: three structural facts

### Fact 1 — the platform pays nothing for inference, and that cuts both ways

`api/src/llm/credentials.py` resolves **per-user, encrypted provider credentials**; OpenAI arrives
via OAuth (`api/src/auth/openai_oauth.py`). Bedrock, Gemini, and Ollama are all wired the same way.

Marginal inference cost to InnomightLabs is therefore ~zero. Pro at $20/mo for 50,000 messages is
not a margin problem at all — a fact worth keeping.

The cost is on the other side: **the buyer must already own an OpenAI/Bedrock/Gemini account before
they experience any value.** That restricts the addressable market to developers, which is precisely
the segment least willing to pay for a builder they believe they could assemble themselves. The
current pricing page is aimed at the one audience the architecture makes hardest to convert.

### Fact 2 — the widget requires visitors to sign in with Google

The widget is the only surface that reaches *a customer's customers* — the only place where the
product generates value a business can measure. It is gated behind OAuth:

- `api/src/widget/models.py:17` — `visitor_id` is documented as "Google user ID or other unique identifier"
- `api/src/widget/models.py:60` — `visitor_email` is a required field on `WidgetConversation`
- `api/src/widget/router.py` `get_visitor_from_request` — hard `401` without a `Bearer` visitor token
- `spa/widget/src/components/Widget.tsx:287` — renders `LoginScreen` whenever `isAuthenticated` is false

A visitor evaluating a product will not sign in with Google to ask a pre-sales question. This single
gate makes the website-agent use case unsellable, regardless of how good the agent is.

Secondary: `GET /widget/config` (`api/src/widget/router.py:199`) is a stub. It returns
`agent_name=api_key.name`, a hardcoded `"Hello! How can I help you today?"`, and `theme={}` — with a
code comment saying as much. A business cannot brand the widget it embeds.

### Fact 3 — leads are write-only

`lead_capture` is the one skill that produces an artifact a business would pay for. It writes a
`LeadSubmission` item at `api/src/skills/lead_capture/actions.py:160`.

`LeadSubmission` appears **exactly once in the entire repository** — that write. There is:

- no list endpoint
- no dashboard page
- no CSV export
- no CRM/webhook push
- no notification to the agent owner (the only email sent goes to the *submitter*)

Captured leads land in DynamoDB and are never seen by the person who wanted them.

### Supporting gaps

- **No teams, orgs, or seats.** Everything is keyed by `user_email`. No business can buy a second
  login, which caps every deal at one person and rules out agency/multi-site buyers.
- **No cost attribution.** `api/src/token_usage/` aggregates tokens per `(agent, period, model)` but
  has no price table and no dollar figure. Fine while BYO-key; a prerequisite the moment inference is
  served on the platform's account.

```mermaid
flowchart LR
  subgraph built["Already built and working"]
    KB["Knowledge base<br/>crawler + vectorstore"]
    AG["Agent runtime<br/>memory + dream"]
    WID["Embeddable widget<br/>+ WordPress plugin"]
    LC["lead_capture skill"]
    AK["Origin-scoped API keys"]
    AN["Analytics<br/>(WIDGET source)"]
    BILL["Stripe checkout<br/>live prod prices"]
  end
  subgraph blocked["The three blockers"]
    B1["Visitor OAuth gate"]
    B2["Leads write-only"]
    B3["BYO-key activation wall"]
  end
  REV(["Paying business"])

  KB --> AG --> WID
  LC --> B2
  WID --> B1
  AG --> B3
  B1 -.->|"blocks"| REV
  B2 -.->|"blocks"| REV
  B3 -.->|"blocks"| REV
  AK --> WID
  AN --> REV
  BILL --> REV

  classDef new fill:#fde68a,stroke:#b45309,color:#1f2937
  classDef have fill:#d1fae5,stroke:#047857,color:#1f2937
  class B1,B2,B3 new
  class KB,AG,WID,LC,AK,AN,BILL have
```
Green is shipped; amber is a blocker. Dotted edges are paths to revenue that currently terminate.

## The wedge

**Stop selling "build an AI agent." Sell "an AI agent on your website that answers from your own
content and hands you qualified leads."**

Why this one:

- **It is the shortest distance from here to a paying customer.** Crawler, KB, vectorstore, widget,
  WordPress plugin, `lead_capture`, origin-scoped API keys, and widget-source analytics all exist.
  The missing pieces are the three gaps above, not new subsystems.
- **It sells an outcome tied to the buyer's revenue.** Leads have an obvious dollar value, so the
  price conversation is "is this cheaper than one missed lead" rather than "is this worth $20."
  Willingness to pay in this category is $50–300/mo, an order of magnitude above current tiers.
- **The buyer is reachable.** The WordPress plugin already exists. WordPress sites are a findable,
  addressable channel with a self-serve install path.
- **It does not throw away the hard work.** Memory, dream, automations, A2A, and the marketplaces
  stay in the product; they become the reason a customer stays and expands rather than the pitch used
  to acquire them.

### Paths considered and deferred

| Path | Why not first |
| --- | --- |
| **A2A / Atlassian Rovo interop** (`api/src/a2a/`, `developer-manual/atlassian-rovo-a2a-dcr-oauth.ipynb`) | Genuinely rare and defensible, and probably the long-term enterprise story. But it is an enterprise sale: no self-serve motion, months-long cycles, and it needs teams/SSO first. Keep it warm; it is not this quarter's revenue. |
| **Memory/dream as a developer API** | Natural fit for BYO-key and technically differentiated. Developer-tool WTP is low and adoption is slow, and it competes with well-funded incumbents. |
| **Marketplace monetization** (paid templates, rev share) | Needs supply and traffic before it needs a payment rail. Monetizing an empty marketplace produces nothing. |
| **Keep the horizontal builder, just market harder** | The category is crowded and the BYO-key wall caps conversion. Better positioning does not fix a structural activation barrier. |

## Phases

### Phase 0 — Unblock the wedge

Nothing here is speculative. Each item removes a named blocker.

**0.1 Anonymous widget visitors** *(the single highest-leverage change in this plan)*

Allow a visitor token to be minted without OAuth, scoped by API key + `Origin`.

- Add an `anonymous` visitor kind. Make `visitor_email` optional on `WidgetConversation`
  (`api/src/widget/models.py:60`) and derive `visitor_id` from a client-generated, cookie-persisted
  UUID instead of a Google subject.
- Add `POST /widget/auth/anonymous` that mints a visitor token from a valid API key, enforcing the
  existing `allowed_origins` check (`api/src/apikeys/models.py:149`) as the abuse boundary.
- In `spa/widget/src/components/Widget.tsx`, skip `LoginScreen` when the agent permits anonymous
  chat; keep Google sign-in as an optional upgrade for continuity across devices.
- Per-agent setting: `anonymous | required | optional`. Default new website agents to `anonymous`.
- Abuse control: per-visitor and per-origin message caps in `api/src/rate_limits/`, which already has
  the middleware seam for this.
- Verify the user-scoped memory work in `api/docs/LLD-memory-block-user-scoping.md` still isolates
  correctly when the actor is anonymous — anonymous visitors must not share a memory scope.

**0.2 Leads inbox**

Make the captured lead visible and exportable.

- `GET /agents/{agent_id}/leads` — query `pk=Agent#{id}`, `sk` prefix `Lead#`. The write already sorts
  by timestamp, so pagination is a range query.
- Dashboard page at `/dashboard/agents/:agentId/leads` alongside the existing agent detail tabs, plus
  a leads count on `AgentOverviewPage`.
- CSV export, and an owner notification email on capture via
  `api/src/email/helpers.py` (add `send_lead_captured_email_safe`).
- Optional outbound webhook per agent so leads can reach a CRM. This is the feature that makes the
  product sticky for anyone already running a sales process.

**0.3 Widget config and branding**

Replace the `GET /widget/config` stub (`api/src/widget/router.py:199`) with real per-agent config:
agent display name, avatar, welcome message, theme colors, launcher position. Resolve the actual agent
record rather than falling back to `api_key.name`. Without this, the embed looks unfinished on a
customer's site — which is the one place it must not.

**0.4 Managed inference for this tier, with a hard ceiling**

An SMB will not create an OpenAI account. For the website-agent product, inference must run on the
platform's account — which means the cost work becomes mandatory:

- A price-per-token table keyed by model, and dollar attribution written alongside the existing
  `TokenUsageRecord` buckets in `api/src/token_usage/`.
- A per-subscription monthly spend ceiling enforced in `api/src/rate_limits/`, degrading to a cheaper
  model and then to a polite refusal rather than an unbounded bill.
- Pin a specific cheap model for this tier and size the message allowance from measured cost per
  conversation, not from the current round numbers.

Keep BYO-key as-is for the developer tiers. The hybrid is the right answer: zero-COGS for developers,
managed and margin-controlled for businesses.

### Phase 1 — Package it

The foundation is general-purpose; the product needs to be narrow.

- **One-screen onboarding:** paste a website URL → crawl it → preview the agent answering questions
  about that site → copy the embed snippet. Everything behind this exists (`api/src/crawler/`,
  `api/src/knowledge/`); it needs to become one flow instead of five dashboard pages.
- **A "Website Agent" marketplace template** that pre-installs `lead_capture` and a support persona,
  using the existing agent marketplace import path (`api/docs/LLD-agent-marketplace.md`).
- **Rewrite the landing page and pricing around the outcome.** Current copy sells "long-term memory,
  custom tools, dynamic behavior" — capability language for builders. Replace with answer-your-
  visitors / capture-leads language, and put the widget demo on the page itself, powered by an agent
  trained on InnomightLabs' own docs. Use the product to sell the product.
- **Ship the WordPress plugin properly** — `plugins/wordpress/innomightlabs-ai-connector.zip` exists
  but is not in a channel. The WordPress plugin directory is a real acquisition surface.

### Phase 2 — Price for businesses

Restructure once the wedge converts. Current tiers ($0 / $5 / $20) are consumer-priced for a
business-value product. Direction:

- Keep a free tier deliberately small — it is a demo, not a product.
- Price the website-agent tiers on **conversations and leads**, the units the buyer cares about, not
  on agents and memory blocks.
- Land in the $49–199/mo range for businesses. A single closed lead pays for a year.
- Keep a cheap BYO-key developer tier to preserve the existing audience and the marketplace supply.

### Phase 3 — Expand

Only after Phase 0–2 produce paying customers:

- **Teams, orgs, and seats.** Required for the agency buyer (one account, many client sites), who has
  the highest WTP and the lowest churn in this category. This is a real migration — everything is
  currently keyed by `user_email` — so it should be paid for by revenue, not done on spec.
- **Automations as the expansion lever.** Route leads, follow up on a schedule, sync to a CRM. The
  automations module and scheduler are already built; they become the upsell.
- **Then revisit A2A/Rovo** as the enterprise motion, with teams and SSO in place.

```mermaid
flowchart TD
  P0["Phase 0 — Unblock<br/>anonymous visitors · leads inbox<br/>widget config · managed inference"]
  P1["Phase 1 — Package<br/>URL-to-embed onboarding<br/>outcome-led positioning · WP plugin"]
  P2["Phase 2 — Price<br/>conversations + leads<br/>$49–199/mo business tiers"]
  P3["Phase 3 — Expand<br/>teams/seats · automations upsell<br/>A2A enterprise motion"]
  FIRST(["First paying business"])
  P0 --> P1 --> FIRST --> P2 --> P3
  classDef gate fill:#fde68a,stroke:#b45309,color:#1f2937
  class FIRST gate
```
Revenue is gated on Phase 0 and 1 only; Phase 2 and 3 are funded by it.

## What deliberately does not get built

Given the stated goal is revenue, these are on hold:

- `api/src/research_workspaces/` is an empty package — delete it or finish it, but do not carry it.
- New skills. There are ~15; the constraint is distribution, not capability.
- Marketplace payments, until the marketplace has traffic.
- Teams/orgs until Phase 3, despite being a real gap — no paying customer is blocked on it yet.

## Success criteria

Phase 0 is done when an anonymous visitor on an external domain can chat with an agent and submit a
lead, and the agent owner sees that lead in the dashboard and receives an email — with a spend ceiling
that cannot be exceeded.

Phase 1 is done when someone who has never used InnomightLabs can go from a URL to a working embedded
agent on their own site without reading documentation.

The business signal to watch is not signups. It is **paid conversions from the website-agent flow**,
and whether they renew in month two.
