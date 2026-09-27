# Plan: Agent-Operated Infrastructure (Revenue Wedge v2)

Date: 2026-09-19
Status: Proposal
Supersedes: the first revenue wedge plan (`PLAN-revenue-wedge-v1`, since removed)
Constraints assumed: 6–12 months runway; founder willing to do client work and enterprise sales calls.

## Recommendation

**Build an agent that operates a company's cloud infrastructure under an explicit command policy,
with approval gates and a complete audit trail. Sell it to platform/DevOps teams. Fund it with paid
audit engagements to the same buyer.**

The asset this is built on is `infra-cli-runner` plus the skill policy engine — the hardest thing in
this repository to reproduce. Data sovereignty (BYO keys, region-pinned Bedrock, Ollama) is not a
separate product; it is how these deals clear security review.

### Why this and not the alternatives

| Candidate | Verdict |
| --- | --- |
| **Agent-operated infrastructure** | Demand is already funded — every company trying to give an LLM access to production hits exactly the problem this sandbox solves. Hardest asset to copy. Matches a sales-call motion. The missing piece is one well-scoped feature, not a new subsystem. |
| A2A / Atlassian Rovo | Demoted. The Rovo work is a notebook proving the *client* direction (our agent calling Atlassian). An Atlassian Marketplace app needs a Forge/Connect app, Atlassian review, and IT-admin buyers — roughly 20% overlap, not 80%. A2A adoption is itself an unproven bet. Rare is not the same as in demand. Keep it warm as a differentiator in enterprise conversations and a later integration. |
| Data sovereignty as the product | It is a moat, but not a purchase reason on its own. Nobody buys "sovereignty" — they buy an outcome and then demand sovereignty before signing. Fold it into this product as the trust package. |
| Generic website chat / lead capture | Correctly abandoned. Undifferentiated, and it uses none of the assets above. |
| Memory-as-a-service | Mem0 and Zep own the category; developer willingness to pay is low. |
| VS Code extension | Drop. v0.0.1, five commands, no publisher, competing with Copilot and Cursor. |
| Marketplace payments | Needs traffic before it needs a payment rail. |

## What already exists

Verified in the codebase, not aspirational:

- **Brokered execution sandbox** (`infra-cli-runner/`): never accepts shell command strings; typed
  allowlisted operations only; fresh `uv` venv per run; startup audit policy rejecting filesystem
  writes outside the run directory and blocking child processes; unprivileged container user;
  bounded stdout/stderr with paging.
- **Declarative command policy** (`api/src/skills/aws_cli/models.py`): `AwsCliPolicy` with
  per-service argv-prefix allowlists, timeout/output clamps, and STS duration bounds.
- **Least-privilege credentials**: `_create_sts_session` mints short-lived STS credentials per call
  (`api/src/skills/aws_cli/actions.py:64`); long-lived keys stay in encrypted skill config.
- **Audit trail**: tool-call audit rows written on *every* tool call under an `AUDIT#{timestamp}`
  key prefix, with a dedicated read path `find_audit_by_conversation`
  (`api/src/messages/repositories/dynamodb.py:35`).
- **Durable long runs**: `api/docs/LLD-durable-agent-orchestration.md` plus the scheduler
  (leases, heartbeats, checkpoints) — required for multi-step infrastructure work.
- **Deliverable rendering**: `html_canvas` and the HTML report skills produce durable,
  browser-openable artifacts.
- **Sovereignty**: per-user encrypted provider credentials (`api/src/llm/credentials.py`), Ollama and
  region-pinned Bedrock providers.

## The two gaps

1. **No write operations.** `AwsCliPolicy.normalize` raises on any category other than `read`:
   `"v1 supports only read command policy entries"`. The `aws_cli` manifest says so explicitly —
   mutation "requires a separate explicit-permission runtime feature."
2. **No approval gating anywhere.** A repo-wide search for approval/human-in-the-loop concepts
   returns one unrelated hit (A2A origin allowlisting). There is no way for an agent to pause and ask
   a human to authorize a specific action.

Gap 2 is the product. Everything else is plumbing that is already laid.

```mermaid
flowchart LR
  AG["Agent / Automation"] --> SK["Skill action<br/>cli_executor.run_*"]
  SK --> POL{"Command policy<br/>read | write"}
  POL -->|read| STS["STS short-lived creds"]
  POL -->|write| APPR{"Approval gate<br/>NEW"}
  APPR -->|approved| STS
  APPR -->|denied / expired| STOP["Refuse + audit"]
  STS --> RUN["infra-cli-runner<br/>allowlisted argv only"]
  RUN --> OUT["Bounded output"]
  OUT --> AUD["Audit row<br/>AUDIT#ts"]
  OUT --> REP["HTML report artifact"]

  classDef new fill:#fde68a,stroke:#b45309,color:#1f2937
  classDef have fill:#d1fae5,stroke:#047857,color:#1f2937
  class APPR new
  class AG,SK,POL,STS,RUN,OUT,AUD,REP have
```
Amber is the only new component on the critical path; green is shipped. The write branch is what does
not exist today.

## Phases

### Phase 0 — Ship the read-only product (no runtime work)

The policy engine is read-only *by design*. Do not fight that for v1 — sell it.

**Product: scheduled AWS investigation and reporting.** The agent inspects a customer's account
read-only and produces a recurring HTML report: cost drivers and month-over-month deltas, idle and
untagged resources, security posture findings, drift from expectations.

Why this first:
- It needs **zero** new execution features. `aws_cli` read + scheduler + HTML report + durable runs.
- Read-only means no write liability, which clears security review in days instead of months.
- It is a paid engagement *and* a product trial, so it doubles as the design-partner funnel.
- It proves value before asking for write access — the correct order of trust.

Work required is packaging, not engineering: expand the read policy beyond `s3api`/`sts`/`dynamodb`
(add `ce`, `ec2`, `iam`, `cloudwatch`, `rds`), a report template, an onboarding path that creates a
scoped read-only IAM role instead of pasted access keys, and a findings summary page.

**Note the credential model.** The `aws_cli` form currently takes `aws_access_key_id` and
`aws_secret_access_key`. No enterprise will paste long-lived root-ish keys. Switch onboarding to
customer-created cross-account role assumption with an external ID. This is a prerequisite for every
deal, and it is small.

### Phase 1 — Approval-gated writes (the actual product)

This is the differentiator and the reason the price goes up.

- Extend `AwsCliPolicy` with a `write` category alongside `read`, keeping argv-prefix allowlisting.
  Writes are opt-in per service and per command prefix.
- Add an **approval record**: agent proposes an action (resolved argv, target account, blast-radius
  summary, reason); a human approves, denies, or lets it expire. Runs stay durable across the wait,
  which the orchestration work already supports.
- Approval surfaces: dashboard, email, and — reusing what exists — the interactive-form mechanism
  from `lead_capture`, which is already a generic structured-input renderer. That abandoned skill
  turns out to be the approval UI.
- Bind every approval to the existing `AUDIT#` rows so the trail answers: who approved what, when,
  under which policy, with what output.
- Default-deny, time-boxed approvals, and a dry-run requirement for destructive prefixes.
- Ship a scoped set first — tagging, scaling, restarts, cleanup of idle resources. Not IAM, not
  deletes, not anything in the data path.

### Phase 2 — The enterprise trust package

Required to close the deals the sales calls will generate:

- **Teams, orgs, and roles.** Now genuinely blocking: the buyer is a team, and approval requires a
  second person. Everything is currently keyed by `user_email`.
- **SSO** (SAML/OIDC).
- **Sovereignty as a checkbox**: region-pinned Bedrock, Ollama, and a self-hosted deployment using
  the existing Terraform. "Your credentials and data never leave your account" is the answer to the
  hardest question in the room, and the architecture already supports it.
- **Audit export** to S3/SIEM, with retention controls.

### Phase 3 — Widen the surface

The runner was designed for this: `CliRunnerService._python_command_argv` is documented as the policy
extension point. Add CLIs through policy plus container image rather than new code —
`kubectl` (read, then scale/rollout), `terraform plan` (plan-only is a strong wedge on its own),
`gh`, `psql` read-only. Each new CLI is a new set of customers with no new architecture.

## Go-to-market

Two motions, same buyer, running in parallel:

1. **Paid audit engagements now.** Sell a fixed-price AWS cost and reliability audit, delivered by the
   Phase 0 agent. It pays this quarter, and every engagement is a design partner and a case study.
   Cost savings found are the ROI number that justifies the subscription.
2. **Subscription from Phase 1.** Price on connected accounts/environments and run volume, not seats —
   the value scales with infrastructure, not headcount. Mid-market lands around $500–2,500/mo;
   enterprise custom. This is an order of magnitude above the current $5–20 tiers, and correctly so:
   the buyer compares it to an engineer's time and to the cost of one bad incident.

The existing consumer pricing tiers stay as a self-serve developer funnel. Do not spend more time on
them.

## Risks

- **Liability.** An agent with write access to production can cause an outage. Mitigation is the whole
  Phase 1 design: default-deny, narrow prefixes, approvals, dry-runs, audit. Do not ship writes for
  IAM, deletion, or data-path resources in v1. Carry insurance before the first write customer.
- **Trust barrier.** Nobody grants write access to a new vendor on day one. This is exactly why Phase 0
  is read-only: earn it in that order.
- **Incumbents.** Cloud vendors and observability players will move here. The defense is the policy and
  approval layer plus sovereignty, not the LLM.
- **Scope discipline.** The failure mode that produced the current situation was building capability
  without a buyer. Every item above should be traceable to a named design partner before it is built.

## What to stop doing

- Generic website chat and lead capture as a product — though the form renderer gets reused for
  approvals.
- The VS Code extension.
- New skills for their own sake; there are ~15 and the constraint is distribution.
- `api/src/research_workspaces/` is an empty package. Delete it.
- Adding dashboard features without a customer asking for them by name.
