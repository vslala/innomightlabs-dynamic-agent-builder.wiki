# Owner-scoped security exceptions for REST destinations

| Field | Value |
| --- | --- |
| Status | 📝 Proposed — research only; no runtime changes or grants created |
| Owner | InnomightLabs API / platform security |
| Last reviewed | 2026-10-28 |
| Depends on | Immutable identities, account ownership, REST Template platform guard, public outbound transport |
| Scope | Backend-managed exceptions; REST Template automation calls first |

> **Summary:** Introduce a small `security_exceptions` domain module that stores operator-approved grants for an immutable resource owner in an account. Its first capability permits an exact HTTPS origin for REST Template automation calls, optionally restricted to one automation. Keep public-network validation, DNS pinning, TLS, Host-header restrictions, redirect checks, and explicit infrastructure CIDR denials mandatory. Do not implement a blanket “trusted user skips security” switch.

## Context and problem

BidSignal automation `1e89bb83-484f-4917-a75c-e6401b1575fe` calls `https://api-bidsignal.innomightlabs.com/ingest/run`. Production run `7c6565e1-fe1d-40f6-af6c-7db659aecb43` (2026-10-28, approximately 21:18 UTC) returned `ok: false`, `status_code: null`, and `REST Template cannot call InnomightLabs platform destinations`. The inspected earlier scheduled and manual runs had the same error. This is a local refusal, not a BidSignal HTTP response.

The user wants backend-configured exceptions for a particular user, initially `varunshrivastava007@gmail.com`. Email is an operator lookup input, not the runtime authorization key. Do not infer that email's immutable ID or account from a run's legacy email/actor fields; provisioning must resolve and verify them.

### Existing seams and findings

All paths below are repository-relative. References describe the code inspected on 2026-10-28.

| Existing code | Finding / implementation implication |
| --- | --- |
| `api/src/skills/rest_template/actions.py:25–34` | GET and POST discard `context`. Consume backend identity here rather than adding tool arguments or install settings. |
| `api/src/skills/rest_template/actions.py:50–74` | One guard is built per action; request hooks and socket checks are already wired. Reuse these integration points. |
| `api/src/skills/rest_template/security.py:39–91` | Blocks platform hostname suffixes, configured platform hosts, platform DNS addresses, and explicit CIDRs. A hostname-only exception is insufficient when the approved host shares a protected CDN address. |
| `api/src/common/outbound.py:78–94` | Rejects internal names/non-public DNS answers before the REST-specific callback, then connects to the checked address. Leave this layer unchanged. |
| `api/src/automations/runner.py:469–502` | Smart-value arguments and backend-built context are separate. Context includes owner/account and automation IDs. |
| `api/src/skills/runtime_context.py:63–68` | Existing `run_owner(context)` returns `Owner`; it requires owner/account and does not use email as identity. |
| `api/src/automations/access.py:60–65` | Automation execution owner comes from the persisted automation, not the person pressing Run. |
| `api/src/identity/repository.py:25–31` | Existing `find_by_email()` resolves an email to an immutable identity; do not use `find_or_create()` for grants. |
| `api/src/settings/agent2agent_policy.py:75–114` | Good example of a direct policy/repository module, but its account-user-editable allowlist is not an administrative security-exception control. Do not reuse its settings endpoint. |
| `api/tests/test_rest_template_security.py` | Covers pre-DNS host rejection, aliases, mixed DNS, protected CIDRs, Host headers, redirects, and pinned transport. Extend, do not replace, these tests. |

No existing general per-user administrative security-exception module was identified in this research. Existing skill consent and audience permissions remain separate checks, not substitutes for network policy.

## Goals and non-goals

**Goals**

- Backend operators can grant/revoke a specific public platform-subdomain exception for one owner in one account without a deployment.
- One well-defined domain module owns grant storage, validity, and matching; the existing REST guard owns network enforcement.
- Default-deny behavior remains identical when no grant exists.
- Grants are revocable, expiring, attributable, and not exported with automations or skills.
- No new package dependency, table, GSI, public endpoint, or SPA change for the first version.

**Non-goals**

- Access to localhost, Railway private services, cloud metadata, private IPs, arbitrary platform APIs, or internal-only BidSignal addresses.
- A generic policy engine, arbitrary Python predicates, plug-in registry, or replacement for IAM/consent.
- Giving account admins or resource owners permission to approve their own exceptions.
- Chat/guest/visitor exceptions in v1; enabling that later needs explicit delegation review.
- Fixing the separate skill-result/run-status contract as part of this proposal.

## Design

### Module boundary

Add `api/src/security_exceptions/` with `__init__.py`, `models.py`, `repository.py`, and `service.py`. Follow existing model/repository/service conventions and default collaborator injection. No router until there is a real platform-operator authentication model for one.

- **Models:** a typed `RestDestinationException` record, serialization, and pure matching of principal, automation scope, origin, and time. Start with one capability, `rest_platform_destination`; no speculative strategy framework. Do not name this `exceptions.py`, which would obscure its distinction from ordinary Python errors.
- **Repository:** strongly consistent point reads and conditional grant/revoke writes in the existing table. No scans on the request path.
- **Service:** read current grant, enforce active identity/account membership and grant validity, provide operator grant/revoke operations, and return the matching grant or no grant. Network and request objects stay out of persistence.
- **REST guard:** accepts the trusted execution scope and policy collaborator, checks the current request origin, and decides exactly which platform restriction the grant relaxes.
- **Operator script:** `api/scripts/security_exceptions.py` supports `show`, `grant`, and `revoke`, with explicit environment/table/account and a dry-run default. Uses the domain service rather than direct table writes.

The module is reusable by future backend policies, but only REST Template consumes it initially. Adding a second exception capability must add a typed contract and explicit consumer; never interpret a stored string as arbitrary executable policy.

```mermaid
flowchart TD
    A[Existing automation owner and runtime context] --> B[REST Template action]
    B --> C[Existing request guard]
    C --> D[New owner-scoped exception service]
    D --> E[New grant records in existing DynamoDB table]
    C --> F[Existing public outbound transport]
    F --> G[Existing REST-specific address check]
    G --> H[Connect to validated public address]
    I[New operator-only script] --> D
```

Existing components keep enforcement; new components provide narrowly scoped administrative grants.

### Identity and delegation

1. Provisioning resolves the supplied email using `IdentityRepository.find_by_email()`, rejects absent/inactive identities, verifies active membership in the explicitly selected account, and verifies that a named automation belongs to that owner/account. Store immutable IDs, not an email match rule.
2. Runtime scope is built only from backend context: `owner_id`, `account_id`, `orchestrator_type`, and `automation_id`. Never read these from REST arguments, headers, skill config, or trigger input.
3. For v1 require `orchestrator_type == "automation"`. Missing/incomplete context receives no exception and retains ordinary REST behavior; do not globally require owner context just to make an external request.
4. Re-derive or assert canonical automation ownership at execution boundaries. `AutomationRunner.execute_run()` currently takes an `Owner` and loads the graph in its account; add an assertion/re-resolution against the persisted automation before using that identity for elevated policy. Cover local, scheduled, and Lambda paths.
5. Authorized collaborators running or editing a shared automation can exercise its owner's grant. This matches today's execution semantics, but is a deliberate delegation of network access. Restrict the first grant to the BidSignal automation, review who can update it, and obtain explicit acceptance of this consequence.
6. An invoked agent executes under the agent's owner, not necessarily the automation owner. REST calls inside that agent remain ineligible in v1. Never infer exception rights from a parent automation ID alone.
7. If the requirement instead becomes “only Varun personally can initiate the call,” owner-based scope is insufficient: add authenticated initiator identity and a delegation policy across manual, scheduled, and async paths. `actor_id` is not a substitute; direct automation calls currently put the owner's email there.

### Grant scope and matching

Match `(account_id, owner_id, capability, canonical_origin, automation_scope)`. V1 origin is exactly HTTPS + normalized DNS hostname + effective port 443. Reject IP literals, wildcard hosts, userinfo, non-HTTPS schemes, other ports, and paths/query/fragments in administrative origin input. Normalize with the same HTTP URL semantics used by the guard, including lowercase, IDNA, and trailing-dot handling; reject ambiguous encoded host spellings rather than inventing a separate permissive URL parser.

For the first grant:

- Principal lookup: `varunshrivastava007@gmail.com`; actual user/account IDs resolved during provisioning.
- Origin: `https://api-bidsignal.innomightlabs.com`.
- Automation scope: `1e89bb83-484f-4917-a75c-e6401b1575fe`.
- Capability: `rest_platform_destination`.
- Mandatory expiry, operator identifier, and business reason.

Allow an explicit all-automations scope only as an operator choice; an automation-specific grant is the recommended default. It must not mean all execution surfaces. Do not silently widen a narrow grant when its expiry or matching fails.

Origin scope permits all paths and supported REST methods at that origin; `/ingest/run` is the motivating endpoint, not a promised path ACL. If path/method restrictions are required, add them deliberately with normalized-path and redirect tests; avoid a naive string-prefix security rule.

### Enforcement and precedence

1. Retain the Host-header equality check for **every** request, including excepted requests.
2. Direct self-hosts in `DEFAULT_PROTECTED_HOSTS` and hosts from configured platform URLs remain non-exemptible in v1. Reject such grants at provisioning and at use, so changing a platform URL cannot turn an old grant into self-call access.
3. For a protected subdomain, require a current exact-origin grant for this owner/account/automation before relaxing suffix denial. Other platform hosts retain the old rejection path.
4. Keep `outbound.async_client()` unchanged: public-only DNS answers, mixed-public/private answer rejection, pinned IP, TLS verification, no environment proxy, no Unix sockets, and redirect limit remain mandatory.
5. In `check_addresses`, explicit `REST_TEMPLATE_BLOCKED_IP_RANGES` always wins. A grant must not bypass these infrastructure ranges.
6. A valid grant may relax **automatically discovered platform-IP overlap only for its exact approved hostname**. This is necessary when BidSignal shares a CDN address with platform hosts. It must not remove that address from a global denylist or authorize an IP literal/alias. Because the socket callback has no method/path and may lack scheme/port, bind the relaxation to origins authorized by the per-request hook for this client, not an arbitrary host-only allowlist.
7. Preserve protected DNS inventory lookup/fail-closed behavior; distinguish explicit CIDRs from discovered addresses rather than returning early from `check_addresses` and skipping everything.
8. On every redirect request hook, independently match the new origin and current grant validity. Reuse of a pooled connection must not bypass this check. Keep current cross-origin secret-header stripping and httpx Authorization handling.
9. A request-scoped guard can hold the current authorization decision only between its request hook and corresponding socket check. Do not share it between concurrent skill calls or users.

**Shared-CDN tradeoff:** allowing the approved hostname even when its public IP overlaps platform CDN IPs trusts DNS, TLS, and hostname-based routing for that hostname. Require operator verification that the origin is a distinct application, not a reverse proxy into the platform. A grant is not proof of network isolation. An explicit CIDR conflict stays denied and requires separate infrastructure review, not an automatic wider exception.

## Data model and contracts

Use one item per owner/account/scope/origin. Proposed keys:

```text
pk = Account#{account_id}#Member#{owner_id}
sk = SecurityException#rest_platform_destination#{automation_id_or_all}#{origin_digest}
```

`origin_digest` is a SHA-256 digest of the canonical origin, with full origin stored and compared. The all-automations scope uses a reserved marker disjoint from validated automation IDs. This permits two strongly consistent point reads (specific scope, then explicitly configured all-automations scope) without a GSI. Paginated prefix queries are only for operator listing.

Fields: `entity_type`, `exception_id`, `capability`, `account_id`, `owner_id`, `origin`, `automation_id` (null only for explicit all-automations scope), `status`, `reason`, `created_by`, `created_at`, `updated_by`, `updated_at`, `expires_at`, `version`. Use explicit active/revoked status and UTC timestamps. Keep revoked rows for attribution; no TTL initially, to avoid erasing the audit record. If TTL is added later, never depend on physical deletion for expiry.

Grant/revoke writes must use version conditions to prevent lost updates; no read-then-unconditional-put for these invariants. Log every successful administrative mutation and every exceptional request authorization with exception ID, immutable principal, automation/run ID, canonical origin, and policy version. Do not log headers, tokens, body, full query URL, or email unnecessarily. Application structured logs are the initial mutation/use trail; compliance-grade immutable history would require an additional append-only audit design.

Suggested interfaces (design signatures, not implemented):

```python
class SecurityExceptionService:
    async def rest_destination_grant(
        self, *, owner: Owner, automation_id: str, origin: str,
    ) -> RestDestinationException | None: ...

class PlatformDestinationGuard:
    def __init__(
        self, *, scope: RestAutomationScope | None = None,
        exceptions: SecurityExceptionService | None = None,
    ) -> None: ...
```

`RestAutomationScope` is a small typed value carrying trusted owner and automation/run attribution, not a generic bag of flags. Service storage calls use `asyncio.to_thread` around the existing synchronous boto3 repository; do not block the event loop during redirect checks.

No process-global grant cache in v1. Read current state per exceptional request hop, check expiry in code, and fail closed on repository/identity/membership errors. A failure must not fall back to a previously granted policy; public non-platform traffic should not acquire a dependency on grant storage unnecessarily. Revocation blocks future authorization checks, not already transmitted requests; document this unavoidable in-flight boundary. Async jobs store identity, not an authorized-grant snapshot, and resolve policy when they actually execute.

## Backend configuration and operational control

Use an operator CLI first, not a dashboard/provider-setting endpoint. Operator authorization comes from restricted production infrastructure access; account admin IAM is not platform operator authority. The application process necessarily reads grant records, so document that DynamoDB permissions for the single table are not per-module isolation. A later internal administration API needs separate platform-operator authorization, audit, and threat review.

The script should require explicit target environment/table/account, display resolved immutable owner and canonical scope without credentials, dry-run by default, require `--apply` for a mutation, and read back the saved version. It must reject a nonexistent email instead of creating an identity. Do not create the requested production grant during implementation or research without explicit approval of the scope.

This design introduces no new environment variables: the existing table and AWS configuration suffice. An environment-file alternative would require settings validation and deploy-script wiring, and every grant/revoke would need a configuration rollout; it is not the recommended backend-management mechanism.

## Implementation map and sequence

| Area | Change |
| --- | --- |
| New `api/src/security_exceptions/{models,repository,service}.py` | Typed grant, deterministic keys, consistent reads, conditional mutation, validity/matching, audit. Add a short contribution contract. |
| New `api/scripts/security_exceptions.py` | Operator-only dry-run/show/grant/revoke workflow and identity/account/automation verification. |
| `api/src/skills/rest_template/actions.py` | Stop discarding context; construct eligible typed scope and inject it into the guard. Keep request/response and secret-handling contracts intact. |
| `api/src/skills/rest_template/security.py` | Per-hop exception lookup; exact-origin authorization; selective hostname/discovered-IP relaxation; unconditional hard-deny checks. |
| `api/src/automations/runner.py` and execution entry points | Canonical owner invariant, not a REST-specific conditional inside the runner. |
| New `api/tests/test_security_exceptions.py` | Moto-backed persistence, operator validation, scope/expiry/revocation/conditional-write tests. |
| `api/tests/test_rest_template_security.py` | Allowed/denied transport and redirect matrix with actual transport seams. |
| `api/tests/test_rest_template_skill_actions.py`, automation access/runner tests | Trusted scope delivery, missing-context compatibility, ownership and forged-input regressions. |
| Existing REST LLD and wiki copy | On approval/implementation, revise unconditional-denial statement with exact new precedence. This proposal does not declare that behavior implemented. |

Estimated engineering effort, not a commitment: roughly 3–5 working days for module/operator tooling, transport integration, security regression coverage, documentation, and controlled rollout. Operator API/UI, chat delegation, path ACLs, and immutable audit storage would be separate scope.

## Validation

Research baseline executed from `api/`:

```bash
uv run pytest tests/test_rest_template_security.py tests/test_rest_template_skill_actions.py -q
# 54 passed in 0.33s
```

Implementation acceptance matrix:

- Approved owner + account + automation + exact origin succeeds; different user/account/automation and missing context do not gain rights.
- Forged identity/allow flags in arguments, config, headers, or input never confer rights; email changes do not move rights to another user.
- Grant/revoke conditional races, repeated commands, expiry boundary, inactive identity/membership, storage failure, and persisted revoked records behave fail-closed.
- Shared automation run uses canonical owner; shared editing implications are explicit. Invoked agents, ordinary chat, guests, and visitors do not inherit automation-only exceptions.
- Schedule, local task, and Lambda execution resolve the same canonical ownership and current policy. Queued-before-revoke calls are denied when execution starts after revocation.
- Exact HTTPS origin normalization; alternate ports, userinfo, IP literals, suffix lookalikes, encoded host tricks, and wildcards cannot widen scope.
- Allowed host on a discovered protected CDN address is accepted; alias or direct IP to that same address is denied. Explicit blocked CIDR always denies.
- Loopback/private/link-local/metadata/IPv4-mapped private IPv6/mixed DNS/rebinding remain denied for granted users.
- Cross-origin and same-origin redirects recheck policy before sending, including reused connections; redirect to ungranted platform host is denied; secret stripping still holds.
- Core self-host and Host override cannot be enabled by a grant. Existing protected DNS failure and default external-request tests still pass.
- Audit output and script output contain no credentials. Store test credentials using configured secret placeholders, not real values.

Then run focused lint/type checks and the full API suite (`uv run pytest -q`) before implementation is called done. Research does not validate the unimplemented design with tests.

## Rollout and compatibility

1. Approve scope/delegation semantics and selective discovered-IP overlap exception.
2. Implement default-deny behavior and tests; deploy with **no grants**. No backfill or public API schema change.
3. Operator dry-run resolves the named user, target account, automation ownership, expiry, and exact origin; verify the destination is a separate public service.
4. With explicit authorization, create only the BidSignal automation-specific grant and read it back.
5. With separate approval to trigger ingestion, execute one controlled run and inspect the REST result, not just overall run status. Verify destination receipt. Authentication/body requirements remain untested by the earlier refusal.
6. Revoke and confirm a subsequent attempt is denied. Restore the approved grant only if requested. Expiry/revoke is the first rollback; code rollback restores the blanket deny.

A separate issue remains: `api/src/automations/runner.py:509–516` reports non-throwing skills as succeeded even when REST returns `ok: false`. Do not blindly interpret every skill's arbitrary `ok` field as a universal failure contract. Define a typed/manifest-supported skill failure outcome or a REST-specific adapter in a separate change. It is not necessary to make an exception work, but reliable verification requires inspecting REST output until fixed.

## Alternatives and decisions

| Alternative | Decision |
| --- | --- |
| Hardcode the operator email in `security.py` | Reject: mutable email, hidden policy, deployment needed, no expiry/revocation model. |
| Exempt the entire user from outbound security | Reject: grants private-network and unrelated platform access beyond the demonstrated need. |
| Use skill config/automation arguments or ordinary account settings | Reject: users/LLMs/editors could self-grant a platform-security exception. |
| One JSON environment variable with owner/origin rules | Viable smaller static alternative, but weaker backend operations/audit and rollout-bound revocation; choose only if runtime management is not required. |
| Move BidSignal to a separate domain | Can avoid suffix denial but not necessarily protected CDN-IP denial; does not provide the requested modular per-user control. |
| New generic policy engine/proxy or transport-wide bypass flag | Reject for v1: unnecessary surface and potential weakening of unrelated fetchers. |

## Related documentation

- Existing REST design: `api/docs/LLD-rest-template-skill.md` (wiki: [REST Template](https://github.com/vslala/innomightlabs-dynamic-agent-builder/wiki/LLD-rest-template-skill)).
- Ownership and IAM: `docs/LLD-shared-accounts-and-iam.md`.
- Skill consent: `docs/LLD-action-consent.md`.
- [Architecture Index](https://github.com/vslala/innomightlabs-dynamic-agent-builder/wiki/Architecture-Index).
