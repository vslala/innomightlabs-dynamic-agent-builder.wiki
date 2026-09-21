# Low Level Design: Multi-Tenancy Foundation

Date: 2026-09-20
Status: Draft (first draft — top-level module plan)
Epic: [KAN-44](https://vslala007.atlassian.net/browse/KAN-44)
Owner: InnomightLabs API / SPA
Scope: `api/`, `spa/`, `terraform/`

## Summary

Migrate InnomightLabs from a single-user model, where identity *is* an email string, to a
**tenant-first** model: a tenant registers and owns a workspace; the tenant invites users; users hold
roles; every resource, quota, usage record, and audit entry is scoped to a tenant.

This first draft defines **module boundaries and the seams between them**. Per-module implementation
detail belongs in follow-up LLDs owned by each task.

The organising principle: **tenancy is resolved once, at the edge, and passed down as data.** No
module resolves tenancy itself, and no module reads ambient state to discover who is calling.

## Current State

Evidence from the codebase, not assumption.

### Identity is an email string

```python
# api/src/agents/router.py:175
user_email: str = request.state.user_email
user_id = user_email
```

`User` is keyed by email and conflates principal, credentials, and billing
(`api/src/users/models.py:14`): `email`, `name`, `password_hash`, `stripe_customer_id`.

`create_access_token` mints `{sub: <email>, name, picture, exp, iat}`
(`api/src/auth/jwt_utils.py:13`) — no tenant, no roles, no stable user id.

### Two different key shapes

Top-level entities are **owner-rooted**:

```python
# api/src/agents/models.py:65
@property
def pk(self) -> str:
    """Partition key: User#{created_by} - allows querying all agents by user"""
    return f"User#{self.created_by}"

@property
def sk(self) -> str:
    return f"Agent#{self.agent_id}"
```

Child entities are **entity-rooted** and carry no owner at all — `pk=Agent#{agent_id}` with
`sk=CoreMemory#...`, `MemoryBlockDef#...`, `ApiKey#...`, `Lead#...`, `TokenUsage#...`.

The consequence: **the key structure cannot enforce isolation for child entities.** Today it is
enforced by threading the owner through every call and checking the parent first:

```python
# api/src/memory/router.py:84
user_id: str = request.state.user_email
agent = agent_repo.find_agent_by_id(agent_id, user_id)
if not agent:
    raise HTTPException(status_code=404, detail="Agent not found")
block_defs = memory_repo.get_block_definitions(agent_id, user_id)
```

That discipline is currently correct where sampled, but it is **convention, not structure**. One
forgotten check is a cross-tenant data leak. This is why M13 (isolation harness) is a deliverable
rather than a test chore.

### Blast radius

| Module | Identity refs | Module | Identity refs |
| --- | --- | --- | --- |
| automations | 208 | agent_marketplace | 31 |
| memory | 108 | tools | 24 |
| agents | 99 | apikeys | 22 |
| knowledge | 95 | smart_suggestions | 20 |
| settings | 69 | auth | 20 |
| dream | 68 | crawler | 17 |
| skills | 60 | widget | 16 |
| automation_marketplace | 57 | scheduler | 16 |
| rate_limits | 55 | analytics | 13 |
| conversations | 54 | users | 12 |
| email | 45 | a2a | 11 |
| payments | 37 | messages | 7 |
| connectors | 35 | artifacts | 5 |

**~1,290 references across 28 modules.** Plus 112 backend test files and 21 SPA service modules.

### Other relevant facts

- One GSI only: `gsi2` (`gsi2_pk`/`gsi2_sk`, projection `ALL`) — `terraform/dynamodb.tf:36`.
- Streams enabled with `NEW_AND_OLD_IMAGES` (`terraform/dynamodb.tf:9`) — usable to catch writes
  racing a backfill.
- TTL attribute already enabled (`terraform/dynamodb.tf:44`) — reusable for audit retention.
- `api/src/middleware/` contains only `request_id.py`; auth middleware lives in `api/main.py:124`.
- Rate limits key off `user_email` (`api/src/rate_limits/middleware.py:28`).
- `token_usage` aggregates per `(agent_id, period, period_key, llm_model)` with no tenant rollup and
  no dollar attribution.
- API keys are widget-only and agent-scoped (`api/src/apikeys/models.py:54`).
- No authorization layer exists. A repo-wide search for approval/permission concepts returns one
  unrelated hit (A2A origin allowlisting).

## Target Model

```mermaid
erDiagram
    TENANT ||--o{ MEMBERSHIP : has
    USER ||--o{ MEMBERSHIP : holds
    TENANT ||--o{ ROLE_BINDING : grants
    TENANT ||--o{ AGENT : owns
    TENANT ||--o{ KNOWLEDGE_BASE : owns
    TENANT ||--o{ AUTOMATION : owns
    TENANT ||--o{ TENANT_API_KEY : issues
    TENANT ||--|| SUBSCRIPTION : billed_by
    TENANT ||--o{ USAGE_BUCKET : meters
    TENANT ||--o{ AUDIT_ENTRY : records
    AGENT ||--o{ MEMORY_BLOCK : has
    AGENT ||--o{ CONVERSATION : hosts

    TENANT {
        string tenant_id PK "opaque, not email-derived"
        string name
        string slug UK
        string status "active|suspended|pending_deletion"
        string plan
        string region
    }
    USER {
        string user_id PK "opaque, stable"
        string email UK "login alias only"
        string name
        string password_hash
    }
    MEMBERSHIP {
        string tenant_id PK
        string user_id PK
        string status "invited|active|suspended"
        string role_ids
        string invited_by
    }
    AGENT {
        string agent_id PK
        string tenant_id FK "NEW - authorization key"
        string created_by FK "actor provenance only"
    }
```
`created_by` survives as audit provenance; `tenant_id` becomes the authorization key. Email is
demoted to a login alias on `USER`.

### Three changes that define the migration

1. **`tenant_id` replaces `user_email` as the authorization key.** `created_by` stays, but only as a
   record of who acted.
2. **`tenant_id` is added to every entity** — including entity-rooted children where the key does not
   encode it — so isolation can be asserted defensively at the repository boundary.
3. **Identity splits in two.** `User` is a global principal that may belong to many tenants;
   `Membership` carries the tenant relationship and roles.

## Module Map

Fifteen modules. Green exists and changes; amber is new.

```mermaid
flowchart TD
  subgraph edge["Edge — resolve once"]
    M5["M5 auth + tokens<br/>tenant claims, switching"]
    M6["M6 tenant API keys"]
    M4["M4 RequestContext<br/>THE SEAM"]
  end
  subgraph core["Tenant core"]
    M1["M1 tenants"]
    M2["M2 identity + membership"]
    M3["M3 authz<br/>roles + permissions"]
  end
  subgraph data["Storage"]
    M7["M7 re-keying + backfill"]
    M8["M8 28-module migration"]
  end
  subgraph ops["Commercial + operational"]
    M9["M9 metering + cost"]
    M10["M10 quotas + billing"]
    M11["M11 audit log"]
    M12["M12 platform admin"]
  end
  subgraph assure["Assurance"]
    M13["M13 isolation harness"]
    M15["M15 cutover + rollback"]
  end
  M14["M14 SPA tenant context"]

  M1 --> M2 --> M3 --> M4
  M5 --> M4
  M6 --> M4
  M4 --> M8
  M7 --> M8
  M8 --> M9 --> M10
  M8 --> M11 --> M12
  M13 -.->|"written before, gates"| M8
  M4 --> M14
  M8 --> M15

  classDef new fill:#fde68a,stroke:#b45309,color:#1f2937
  classDef have fill:#d1fae5,stroke:#047857,color:#1f2937
  class M1,M2,M3,M4,M6,M11,M12,M13 new
  class M5,M7,M8,M9,M10,M14,M15 have
```
M4 is the convergence point: every credential type resolves into it, and every module reads from it.
M13 is drawn as a gate because it must exist before M8 lands, not after.

| # | Module | Path | Boundary |
| --- | --- | --- | --- |
| M1 | Tenant core | `api/src/tenants/` | Tenant entity, lifecycle, provisioning, slug reservation, tenant settings |
| M2 | Identity + membership | `api/src/users/`, `api/src/identity/` | Global `User`, `Membership`, invitations, email alias lookup |
| M3 | Authorization | `api/src/authz/` | Permission catalog, roles, one policy evaluator, route guards |
| M4 | Request context | `api/src/context/` | `RequestContext`, principal resolution from all credential types |
| M5 | Auth + tokens | `api/src/auth/` | Tenant claims, tenant selection and switching, role revocation |
| M6 | Tenant API keys | `api/src/apikeys/` | Tenant-scoped hashed keys with scopes; widget keys as a narrow type |
| M7 | Re-keying + backfill | `api/scripts/`, all `models.py` | `User#` → `Tenant#`, `tenant_id` attribute, migration runner |
| M8 | Module migration | 28 modules | Thread tenant scope from `RequestContext` |
| M9 | Metering + cost | `api/src/token_usage/` | Per-tenant rollup, price table, dollar attribution |
| M10 | Quotas + billing | `api/src/rate_limits/`, `api/src/payments/` | Tenant subscription, entitlements, spend ceiling |
| M11 | Audit log | `api/src/audit/` | Tenant-scoped, actor-attributed, exportable |
| M12 | Platform admin | `api/src/admin/` | Tenant ops, entitlement override, audited impersonation |
| M13 | Isolation harness | `api/tests/isolation/` | Cross-tenant matrix, route-coverage gate |
| M14 | SPA tenant context | `spa/src/` | Tenant provider, switcher, members, roles, permission-gated UI |
| M15 | Cutover | runbook | Rehearsal, backup, rollback, legacy decommission |

## Key Design: M4, the Migration Seam

The single most important decision. Land this before M8, because changing its shape later means
touching 1,290 call sites twice.

```python
# api/src/context/models.py
from dataclasses import dataclass
from enum import Enum
from typing import Optional


class ActorKind(str, Enum):
    USER = "user"          # a human via session JWT
    API_KEY = "api_key"    # programmatic caller
    VISITOR = "visitor"    # widget end-user (the tenant's customer)
    AGENT = "agent"        # agent acting via A2A or automation
    SYSTEM = "system"      # scheduler, dream, backfill


@dataclass(frozen=True)
class RequestContext:
    tenant_id: str
    actor_kind: ActorKind
    actor_id: str
    permissions: frozenset[str]
    roles: frozenset[str]
    request_id: str
    acting_user_id: Optional[str] = None   # set when a human is behind the call
    impersonated_by: Optional[str] = None  # platform-admin support sessions (M12)

    def has(self, permission: str) -> bool:
        return permission in self.permissions
```

Resolution is a single middleware ahead of all routers:

```mermaid
flowchart LR
  REQ["Request"] --> DET{"Credential type"}
  DET -->|"Bearer JWT"| J["session → user_id<br/>+ tenant claim"]
  DET -->|"X-API-Key"| K["hash lookup → tenant<br/>+ key scopes"]
  DET -->|"visitor token"| V["widget visitor<br/>→ agent's tenant"]
  DET -->|"A2A OAuth"| A["a2a client<br/>→ agent's tenant"]
  DET -->|"none"| P["public route<br/>or 401"]
  J --> MEM["Membership + roles"]
  K --> SC["Key scopes"]
  V --> SC
  A --> SC
  MEM --> CTX["RequestContext"]
  SC --> CTX
  CTX --> R["Routers · repositories · agent runtime"]

  classDef new fill:#fde68a,stroke:#b45309,color:#1f2937
  class CTX,MEM,SC new
```
Every credential type collapses into one context shape, so no downstream code branches on how the
caller authenticated.

**Non-negotiable rules.**

- `tenant_id` derives from the credential **only**. Never from a header, query parameter, path, or
  body. A tenant-scoped token used against another tenant's resource fails even when the human
  belongs to both.
- Repository methods take `tenant_id` as an explicit parameter. No thread-locals, no context vars, no
  ambient tenant. Explicit arguments are what make the isolation harness able to test anything.
- Background work builds a `SystemActor` context deliberately, naming its tenant. Scheduler, dream,
  and automation runs have no implicit ambient tenant.

Enforcement: a lint rule or test forbidding `request.state.user_email` in `api/src`, so the old
pattern cannot come back.

## Key Design: M3, Authorization

One evaluator, a declarative catalog, and no per-permission conditionals.

```python
# api/src/authz/permissions.py
class Permission(str, Enum):
    AGENT_CREATE = "agent:create"
    AGENT_DELETE = "agent:delete"
    KB_WRITE = "knowledge_base:write"
    AUTOMATION_RUN = "automation:run"
    MEMBER_INVITE = "member:invite"
    BILLING_MANAGE = "billing:manage"
    APIKEY_CREATE = "apikey:create"
    INFRA_APPROVE_WRITE = "infra:approve_write"   # infra-agent approval gate


SYSTEM_ROLES: dict[str, frozenset[Permission]] = {
    "owner":   frozenset(Permission),
    "admin":   frozenset(Permission) - {Permission.BILLING_MANAGE},
    "member":  frozenset({Permission.AGENT_CREATE, Permission.KB_WRITE, Permission.AUTOMATION_RUN}),
    "billing": frozenset({Permission.BILLING_MANAGE}),
    "viewer":  frozenset(),
}
```

Resource-level rules that go beyond "is this permission held" are registered as strategies and
selected once, rather than accumulating an `if` chain per resource type:

```python
# api/src/authz/resource_rules.py
ResourceRule = Callable[[RequestContext, Any], bool]

_RULES: dict[type, ResourceRule] = {}


def rule(resource_type: type) -> Callable[[ResourceRule], ResourceRule]:
    def register(fn: ResourceRule) -> ResourceRule:
        _RULES[resource_type] = fn
        return fn
    return register


def select_rule(resource: Any) -> ResourceRule:
    return _RULES.get(type(resource), _tenant_match_only)


def _tenant_match_only(ctx: RequestContext, resource: Any) -> bool:
    return getattr(resource, "tenant_id", None) == ctx.tenant_id
```

Adding a resource type registers a strategy; it does not extend a conditional. The default is the
tenant-match check, so a new entity is safe before anyone writes a rule for it.

Route guards stay declarative:

```python
@router.post("/agents", dependencies=[RequirePermission(Permission.AGENT_CREATE)])
async def create_agent(ctx: Annotated[RequestContext, Depends(get_context)], ...):
    ...
```

Deny by default. An unknown permission string fails at import, not at request time.

## Key Design: M7, Storage Migration

### Key changes

| Entity class | Today | Target |
| --- | --- | --- |
| Owner-rooted top-level (agent, KB, automation, conversation, settings, subscription) | `pk=User#{email}`, `sk=Agent#{id}` | `pk=Tenant#{tenant_id}`, `sk=Agent#{id}` |
| Entity-rooted children (memory, api keys, leads, usage, runs) | `pk=Agent#{agent_id}` | unchanged key, **plus** `tenant_id` attribute |
| Tenant metadata | — | `pk=Tenant#{id}`, `sk=Tenant#meta` |
| Membership | — | `pk=Tenant#{id}`, `sk=Member#{user_id}`; `gsi2_pk=User#{user_id}` |
| Slug reservation | — | `pk=TenantSlug#{slug}`, conditional write |
| Email alias | `pk=User#{email}` | `pk=UserEmail#{email}` → `user_id` |

Sort keys are unchanged throughout, which keeps every `begins_with` query working.

### Migration strategy

Three-stage, with a dual-read window:

```mermaid
stateDiagram-v2
    [*] --> Stage1
    Stage1: Deploy dual-read
    note right of Stage1
      read Tenant# then fall back to User#
      write BOTH shapes
    end note
    Stage1 --> Stage2: backfill runner (idempotent, resumable)
    Stage2: Verify
    note right of Stage2
      count + checksum per tenant
      stream-based catch-up for races
    end note
    Stage2 --> Stage3: flip
    Stage3: Write Tenant# only
    note right of Stage3
      dual-read still active
      ONE-WAY POINT
    end note
    Stage3 --> Done: quiet period, then drop fallback + legacy rows
    Done --> [*]
```
Stage 3 is where rollback stops being a redeploy. It must be named explicitly in the runbook.

Provisioning for existing data: **every current user becomes a tenant of one**, with that user as
`owner`. `tenant_id` is freshly generated and opaque — deliberately *not* derived from the email,
because email-derived identifiers are the mistake being corrected.

### Beyond DynamoDB

Two stores are easy to forget and are both isolation-critical:

- **Vector store** (`api/src/vectorstore/`, Pinecone/Bedrock): tenant must become part of the
  namespace or a mandatory metadata filter. A KB query that omits the tenant filter returns another
  tenant's chunks — with no DynamoDB involvement and no error.
- **S3 artifacts** (`api/src/artifacts/`, uploads, reports): object prefixes must include
  `tenant_id`, and presigned URL generation must verify tenant before signing.

## Sequencing

Dependency-ordered, not effort-ordered:

1. **M13 first (skeleton).** The harness exists before the code it guards, so each module migration is
   verified as it lands.
2. **M1 → M2 → M3 → M4.** Tenant, membership, authorization, then the context seam.
3. **M5, M6** in parallel — both feed M4.
4. **M7** tooling, rehearsed on a production copy.
5. **M8** module by module, in the order in KAN-52 (`settings` first because everything reads
   provider credentials; `agents` next as the parent of most children).
6. **M9 → M10**, then **M11 → M12**.
7. **M14** tracks M4 and M8; the SPA cannot be finished before the context shape is fixed.
8. **M15** cutover.

## Risks

| Risk | Mitigation |
| --- | --- |
| **Cross-tenant leak** via a missed check in one of ~1,290 sites | M13 written first; route-coverage gate fails CI on unguarded routes; defensive `tenant_id` on children so repositories can assert, not assume |
| **Irreversible backfill** | Dry run, PITR backup, rehearsal on a restored copy, explicit one-way point in the runbook |
| **M4 shape churn** | Freeze `RequestContext` before M8 starts; it is a frozen dataclass and changes need a deliberate review |
| **Vector store / S3 forgotten** | Called out explicitly above and in M13's acceptance criteria |
| **Migration stalls half-done** | Dual-read means both shapes work; the system is never in a broken intermediate state, only a slower one |
| **Scope creep into the public API** | `/v1`, SDKs, SSO, white-labelling are out of scope — separate epic, depends on this one |
| **Role revocation lag** | `membership_version` in the token; revalidate when stale rather than waiting for expiry |

## Open Questions

1. **Can a user belong to multiple tenants at launch?** Designed for (M2 GSI, M5 switching), but it
   adds real UI and token complexity. Deferring to one-tenant-per-user for v1 would simplify M5 and
   M14 significantly — while keeping the data model ready. *Recommendation: build the data model for
   many, ship the UI for one, enable switching when an OEM customer needs it.*
2. **Do tenants share provider credentials, or does each member bring their own?** Currently
   credentials are per-user (`api/src/settings/`). Tenant-level is right for OEM; per-member may
   still be wanted for the developer tier. Decide before M8 migrates `settings`, since it is first.
3. **Custom roles in v1?** System roles cover known cases. Custom roles are a common enterprise
   procurement ask. *Recommendation: catalog and evaluator designed to allow them; do not ship in v1.*
4. **Is `pending_deletion` a soft-delete with TTL, or an immediate purge?** Affects the existing
   deletion hierarchy in `api/scripts/DELETE_USER_ACCOUNT_README.md` and any data-retention promise.
5. **Marketplace visibility rules.** Templates are intentionally cross-tenant. Does publishing default
   to platform-wide, or tenant-private with explicit promotion? This is a product decision that
   changes M8's treatment of `agent_marketplace` and `automation_marketplace`.

## Follow-on Work (explicitly out of scope)

- Public `/v1` API surface, OpenAPI artifact, SDKs — the OEM product, depends on M4/M6.
- SSO (SAML/OIDC), white-labelling, custom domains, data residency enforcement.
- Per-tenant physical isolation (separate tables or accounts). Logical isolation first.
- Infra-agent approval workflow — consumes `Permission.INFRA_APPROVE_WRITE` and M11's audit trail.

## Documentation Debt Created

`api/README.md` documents the single-table ERD with `USER` as the root of ownership, and `AGENTS.md`
indexes it. Both must be updated in M15, or the next contributor will follow the old model.
