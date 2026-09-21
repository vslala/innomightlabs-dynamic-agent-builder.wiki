# LLD: Tender Matching MVP (InnomightLabs Integration)

## Context

UK tender data (ingestion, storage, structured + semantic search) is owned by a separate standalone
service — see `bidsignal-tender-service/docs/LLD-tender-service.md` — backed by its own Postgres +
pgvector, not by InnomightLabs' DynamoDB. This document covers only InnomightLabs' side: user
accounts, preferences, orchestration, LLM relevance judgment, and notification, built entirely on
infrastructure that already exists in this repo (scheduler, automations graph, `send_email` skill,
pluggable LLM providers). InnomightLabs' role toward the tender service is that of a client: it is
the clock that triggers ingestion and the caller that fetches search candidates, nothing more.

**Flag before proceeding**: three sibling documents — `docs/PLAN-infra-agent-wedge-v1.md`,
`docs/PLAN-oem-agent-platform-v1.md`, `docs/PLAN-revenue-wedge-v1.md` (all dated 2026-09-19/20) —
propose three different revenue wedges for this same 6-12 month runway window. None mention tender
matching. This is either a fourth, uncoordinated bet, or a deliberate "vertical SaaS built on the
platform" proof point for the OEM-platform thesis. Worth an explicit decision, not a default.

## Goal (MVP)

- A user can sign up, describe what they're looking for (UK regions/localities, CPV codes or
  free-text keywords, optional value range), and receive a periodic email digest of newly-published
  or newly-updated Find a Tender notices that match.
- InnomightLabs' existing scheduler and automations graph orchestrate two periodic jobs: trigger the
  tender service's ingestion, and run per-user matching against its search API, using a local Ollama
  model for the one step that needs judgment (relevance confirmation + a short "why this matches"
  blurb) and the existing `send_email` skill for delivery.

## Non-Goals (MVP)

- Anything the tender service already owns: ingestion, storage, checkpointing, semantic search.
- Paid tiers, SMS/push, in-app notification center, manual "browse tenders" UI.
- Any multi-tenancy rework — build against today's `owner_email`-rooted model
  (`docs/LLD-multi-tenancy-foundation.md` is still Draft/unimplemented) and accept a later migration.

## Recommendation

Add a new module, `api/src/tenders/`, inside the existing FastAPI/DynamoDB monolith, following the
conventions of `automations`/`scheduler`/`settings`. It holds only user-scoped state — preferences
and match/notification history — and two scheduled Automations that call out to the tender service
over HTTP. No tender data itself is ever stored in DynamoDB.

## High-Level Shape

```mermaid
flowchart LR
    subgraph InnomightLabs[InnomightLabs]
        Ingest[Ingest Tenders automation<br/>every 6 hours]
        Match[Match Tenders automation<br/>daily per active preference]
        Search[rest_template skill action<br/>search API call]
        Review[invoke_agent<br/>Ollama 7–8B relevance review]
        Decision{Confirmed matches?}
        Email[send_email skill action<br/>TENDER_MATCH_DIGEST]
        Audit[(DynamoDB TenderMatch<br/>deduplication and audit)]
    end

    Tender[BidSignal Tender Service<br/>separate repository, Postgres and pgvector]
    Ingest -->|POST /ingest/run with shared secret| Tender
    Tender -->|GET /tenders/search per user and run| Match
    Match --> Search
    Search --> Review
    Review --> Decision
    Decision -->|yes| Email
    Decision -->|confirmed match records| Audit
    Decision -->|no| Audit
```

*BidSignal owns tender ingestion and search; InnomightLabs owns user-scoped matching, notification, and audit state.*

## Data Model (DynamoDB — user-scoped state only)

- `TenderPreferences` — one per user. `regions: list[str]`, `cpv_prefixes: list[str]`,
  `keywords: list[str]` (also usable as the free-text semantic query sent to the tender service's
  search API), `min_value`/`max_value`, `notify_frequency: daily|weekly`, `enabled: bool`.
- `TenderMatch` — one per (user, ocid) confirmed match. `score`, `reason` (LLM-generated blurb),
  `notified: bool`, `notified_at`. Existence of this item is the dedup key — a tender already
  matched to a user is never re-scored or re-emailed, and never needs to be re-fetched from the
  tender service either.

## DynamoDB Shape

- `TenderPreferences`: `pk=User#{email}`, `sk=TenderPreferences#Metadata`
- `TenderMatch`: `pk=User#{email}`, `sk=TenderMatch#{ocid}`

No `Tender` item type exists here at all — that data lives entirely in the external service.

## Matching Pipeline

1. **"Ingest Tenders" automation** (schedule trigger, 6h cron, `AUTOMATION_RUN` target): a single
   `skill_action` node using the `rest_template` skill calls the tender service's
   `POST /ingest/run` with the shared secret. InnomightLabs does not know or care about the
   checkpoint — that's entirely the tender service's concern.
2. **"Match Tenders" automation** (schedule trigger, daily/weekly per preference): for each active
   `TenderPreferences`, a `skill_action` (`rest_template`) calls the tender service's
   `GET /tenders/search` with the user's regions/CPV/value filters and keywords as the semantic
   query, getting back a small, already-ranked candidate list — the heavy filtering (structured +
   vector similarity) happens server-side on the tender service, not here.
3. **LLM relevance + blurb**: an `invoke_agent` node calls a local Ollama-backed agent with each
   candidate's title/description and the user's preference description, asking for
   `{relevant: bool, reason: str}`. This is a second, cheap confirmation pass on top of the tender
   service's own ranking — worth keeping since structured+vector filters still produce false
   positives, and the blurb text is needed for the email regardless.
4. **Dedup + notify**: skip any candidate with an existing `TenderMatch` item; write new confirmed
   matches; a `condition` node checks "any new unnotified matches this run" →
   `send_email` skill_action with a `TENDER_MATCH_DIGEST` template → mark `notified=true`.

## Local LLM

Dev/test machine is an Apple M4 with 16GB unified memory, already running the API, SPA dev server
and esbuild concurrently — headroom matters.

| Model | Quantized size (Q4_K_M) | Fit on 16GB dev box | Notes |
| --- | --- | --- | --- |
| Qwen2.5/3 **7-8B** Instruct | ~4.5-5GB | Comfortable | Recommended for MVP — bool relevance + a short blurb doesn't need 14B-class reasoning |
| Qwen2.5 **14B** Instruct | ~8.5-9GB | Tight alongside other dev processes | Hold in reserve if 7-8B's quality proves insufficient |

**Production caveat, not optional**: `api/main.py` deploys via Mangum to Lambda (Railway as a
secondary target) — neither can host a multi-GB model inside the request/automation-run process.
Production "local LLM" means a small, persistently-running Ollama host reachable at a stable URL,
registered via the existing per-user `ProviderSettings` pattern (just pointed at a service account
instead of an individual user) — no code change, only hosting. The tender service also needs a
reachable Ollama endpoint for embeddings (see its LLD); co-locating both on one box avoids running
two separate always-on inference hosts.

## API

New router, `api/src/tenders/router.py`, mounted at `/tenders`:

- `GET /tenders/preferences`, `PUT /tenders/preferences` — the current user's preference set.
- `GET /tenders/matches` — paginated list of the current user's confirmed matches.

## Automation Graph (concrete node mapping)

Using existing `AutomationActionType` values, no new enum members required:

- Ingest: `start` → `action(skill_action: rest_template → POST tender-service/ingest/run)` → `final`.
- Match: `start` → `action(skill_action: rest_template → GET tender-service/tenders/search)` →
  `action(invoke_agent: tender-relevance-agent)` →
  `condition(expression: "$.nodes.relevance.output.has_matches == true")` →
  `action(skill_action: send_email, template=TENDER_MATCH_DIGEST)` → `final`.

`webhook_call` exists in the `AutomationActionType` enum but its executor is unconfirmed as fully
wired — use `rest_template` (confirmed working, generic outbound HTTP) for both service calls
instead.

## Open Questions / Risks

1. **Reconcile with the three existing PLAN docs** before building — is this the 4th bet, or the
   OEM-platform thesis's first proof customer?
2. Where does the always-on Ollama host live, and who pays for/maintains it — new infrastructure
   class for InnomightLabs (everything else today is BYO-key or serverless).
3. Shared-secret auth between InnomightLabs and the tender service is fine for one internal caller;
   revisit if the tender service ever gets a second consumer.
4. Region matching is string/code-based (region name/code sent as a filter param to the tender
   service's search API) — a user targeting "Durham" needs to enter the right locality string or
   region code (`UKC14`); Find a Tender has no server-side region filter of its own (confirmed
   against the API docs), which is exactly why the tender service does this filtering itself.

## Phases

- **Phase 0 (this doc)**: Find a Tender only (via the tender service), scheduler-driven ingestion +
  matching, single local LLM relevance+blurb step, daily/weekly email digest, no paid tiers.
- **Phase 1**: tender service adds Contracts Finder; notification-frequency granularity; in-app
  match list in the SPA.
- **Phase 2**: paid tiers (more regions/keywords, higher frequency, competitor/award-history
  analytics), integrate with the multi-tenancy foundation once it ships.
