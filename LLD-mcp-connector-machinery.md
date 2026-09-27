# MCP Connector Machinery: Transports, Auth, and Credential Delivery

| Field | Value |
| --- | --- |
| Status | 🚧 In progress: implemented on `feature/mcp-connector-machinery`, pending live provider testing |
| Owner | InnomightLabs API / infra-cli-runner / SPA |
| Last reviewed | 2026-09-26 |
| Scope | [`api/src/connectors/mcp/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/tree/main/api/src/connectors/mcp), [`infra-cli-runner/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/tree/main/infra-cli-runner), [`spa/src/pages/dashboard/ConnectorsPage.tsx`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/spa/src/pages/dashboard/ConnectorsPage.tsx) |
| Tracker | — |
| Replaces | The earlier *Stdio MCP Connectors on the Sidecar* draft (paste-config stdio). Its sidecar runtime is kept here; its runtime `pipx`/`uvx` installs, launcher grammars, and paste import are dropped. |

> **Summary:** Today's MCP connector already supports three ways to authenticate a Streamable HTTP server: static
> headers, OAuth with a user-supplied client, and OAuth with dynamic client registration (DCR), all with stored refresh
> tokens. This design keeps that machinery. It adds **stdio** as a second transport, hosted on the `infra-cli-runner`
> sidecar, and makes every auth source work over both transports. The one genuinely new concept is **credential
> delivery**: how a credential reaches the server. That is a header for HTTP, and an env var or credential file for a
> stdio process. Every connection resolves to one runtime type, `ResolvedConnection`, so the
> [MCP Provider Catalog](LLD-mcp-provider-catalog) is only a set of presets over this machinery.

## Context and problem

### What already works

| Capability | Where |
| --- | --- |
| Streamable HTTP JSON-RPC client (`initialize` → `notifications/initialized` → RPC, JSON or SSE responses) | `StreamableHTTPMCPClient`, `api/src/connectors/mcp/client.py:34` |
| Static credentials: one or more auth headers | `MCPApiKeyAuthConfig`, `models.py:43`; `_auth_headers_for_connection`, `service.py:454` |
| OAuth with a user-supplied client id/secret: PKCE, encrypted state, code exchange | `start_oauth` / `complete_oauth`, `service.py:303-354`; `oauth.py:76-131` |
| OAuth with DCR: RFC 9728 resource metadata, then RFC 8414 server metadata, then client registration | `discover_oauth_provider`, `oauth.py:133-184`; `_register_client`, `oauth.py:304` |
| Refresh on expiry with the stored refresh token | `_ensure_valid_oauth_credentials`, `service.py:465-513` |
| Per-agent enablement and the agent tools `list_mcp_tools` / `call_mcp_tool` | `AgentMCPConnection`; `api/src/agents/tool_runtime/handlers.py:94-127` |

DCR today is part of discovery. The SPA's "Fetch auth" calls `POST /connectors/mcp/oauth/discover`, which registers a
client and pre-fills the form (`ConnectorsPage.tsx:287-309`). The registered id/secret are then stored exactly like a
typed-in client.

### What is missing

Many MCP servers ship only as a local stdio process (Google Ads MCP, for example). A stdio server differs from HTTP on
exactly two axes:

1. **Where it runs.** It needs a host process. The API must not spawn third-party code; the
   [CLI Executor LLD](LLD-cli-executor-skill-architecture) already rejected that. The private, token-guarded
   `infra-cli-runner` sidecar is the host we already operate, reached over Railway private networking
   (`scripts/deploy_prod_railway.sh:150`).
2. **How credentials reach it.**
   - An HTTP server gets a fresh `Authorization` header on every request.
   - A stdio process reads its env and files **once, at start**.
   - It also has no URL to discover OAuth metadata from.

   So every auth source needs an explicit way to be delivered into the process.

Everything else (the OAuth flow, token storage, refresh, the JSON-RPC client, agent tools) is transport-independent and
is reused as-is.

## Goals and non-goals

**Goals**

- **Every auth source on every transport:**

  | Auth source | Streamable HTTP | Stdio (sidecar) |
  | --- | --- | --- |
  | None | new (`auth_type: none`) | ✓ |
  | Static credentials | headers (today) | env vars / credential files |
  | OAuth, user-supplied client | today | new |
  | OAuth, dynamic client registration | today; discovered from the MCP server URL | new; discovered from the authorization server (issuer) URL |

- **Credential delivery as a small strategy list.** Adding a new way to hand credentials to a server means adding one
  class, not branching through the service.
- **One runtime path.** Both custom connectors and catalog presets resolve to `ResolvedConnection`, and the session is
  opened in one place.
- **Hosted stdio packages are baked into the sidecar image** at pinned, reviewed versions. Nothing is installed at
  runtime.
- Existing HTTP connectors keep working with no data migration.

**Non-goals (v1)**

- Running arbitrary commands or runtime package installs (`pipx run`, `uvx`, `npx`). Stdio targets name a **baked
  package**.
- InnomightLabs-owned ("platform") OAuth clients. Every OAuth client is the user's own, either typed in or dynamically
  registered, and is stored encrypted on the connection exactly as today. See *Alternatives and decisions*.
- Server-to-client MCP features (sampling, roots, elicitation). The façade answers such requests with `-32601`.
- Horizontal scaling of the sidecar. The process pool is in memory, so it runs **one replica, one worker**.
- Per-tenant quotas.

## Design

### The three axes

A connection is the combination of a **target** (where the server is), an **auth source** (how we obtain a credential),
and a **delivery** (how the credential reaches the server). The first two exist today. Delivery was implicit in the one
HTTP case, the Bearer header, and becomes explicit here.

```mermaid
flowchart LR
    subgraph Target["Target"]
        HttpT["HttpTarget<br/>url + headers"]:::existing
        StdioT["StdioTarget<br/>package + args + env + files"]:::new
    end

    subgraph Auth["Auth source"]
        NoneA["none"]:::new
        Static["static credentials<br/>headers · env · files"]:::existing
        subgraph OAuth["OAuth (one flow)"]
            Manual["client: manual"]:::existing
            DCR["client: dynamic (DCR)"]:::existing
        end
    end

    subgraph Delivery["Credential delivery (OAuth)"]
        Bearer["BearerHeader"]:::existing
        TokEnv["AccessTokenEnv"]:::new
        GFile["GoogleAuthorizedUserFile"]:::new
    end

    Static -- "headers" --> HttpT
    Static -- "env / files" --> StdioT
    OAuth -- "credentials" --> Delivery
    Bearer -- "Authorization header, per call" --> HttpT
    TokEnv -- "env var at start; restart on rotation" --> StdioT
    GFile -- "ADC file; server self-refreshes" --> StdioT

    classDef new fill:#e6f4ea,stroke:#2e7d32,color:#1b3d1f
    classDef existing fill:#eef2f7,stroke:#51606f,color:#1f2a36
```

*Grey is existing and green is new. Static credentials are part of the target itself (headers or env). Only OAuth
credentials, which change over time, need a delivery strategy.*

### 1. `ResolvedConnection`: the single runtime type

```python
# api/src/connectors/mcp/resolved.py
@dataclass(frozen=True)
class HttpTarget:
    url: str
    headers: dict[str, str] = field(default_factory=dict)

    def with_header(self, name: str, value: str) -> "HttpTarget":
        return replace(self, headers={**self.headers, name: value})


@dataclass(frozen=True)
class StdioTarget:
    package: str                                           # a baked package in infra-cli-runner/mcp_packages/
    args: tuple[str, ...] = ()
    env: dict[str, str] = field(default_factory=dict)
    files: dict[str, str] = field(default_factory=dict)    # env name -> file content; sidecar writes 0600, env holds path

    def with_env(self, name: str, value: str) -> "StdioTarget":
        return replace(self, env={**self.env, name: value})

    def with_file(self, name: str, content: str) -> "StdioTarget":
        return replace(self, files={**self.files, name: content})


MCPTarget = HttpTarget | StdioTarget


@dataclass(frozen=True)
class OAuthBinding:
    auth: MCPOAuthAuthConfig          # provider config + stored credentials (existing model)
    delivery: "OAuthDelivery"


@dataclass(frozen=True)
class ResolvedConnection:
    target: MCPTarget                 # with static credentials already applied
    oauth: OAuthBinding | None = None
```

Whatever produces a `ResolvedConnection` decides everything about a connection. The code that opens it doesn't care
where it came from. There are two producers:

- `CustomResolver` (this LLD) builds it from a user-configured `MCPConnection` row.
- `ProviderResolver` (the [catalog](LLD-mcp-provider-catalog)) builds it from a provider preset plus the values the user
  entered.

The service picks the resolver with `resolver_for(connection)`: `ProviderResolver` when `connection.provider_key` is
set, otherwise `CustomResolver`. That is the only place the two meet.

```python
# api/src/connectors/mcp/resolvers.py
class ConnectionResolver(Protocol):
    def resolve(self, connection: MCPConnection) -> ResolvedConnection: ...
    def store_oauth_credentials(self, connection: MCPConnection, credentials: MCPOAuthCredentials) -> str: ...
```

`resolve` is pure: it decrypts and derives, with no I/O. `store_oauth_credentials` returns the new
`encrypted_auth_config`, so the OAuth callback and token refresh write credentials back to wherever that kind of
connection keeps them.

### 2. Opening a session: one function, two targets

```python
# api/src/connectors/mcp/service.py
async def _session(self, connection: MCPConnection) -> tuple[MCPConnection, dict[str, str]]:
    resolved = self._resolver(connection).resolve(connection)
    target = resolved.target
    if resolved.oauth:
        credentials = await self._fresh_credentials(connection, resolved.oauth)
        target = resolved.oauth.delivery.apply(target, resolved.oauth.auth.provider, credentials)

    match target:
        case HttpTarget(url=url, headers=headers):
            return connection.model_copy(update={"server_url": url}), headers
        case StdioTarget() as stdio:
            status = await self.sidecar.ensure(connection.mcp_id, stdio, wait_seconds=RUNTIME_START_WAIT_SECONDS)
            if status.state != "running":
                raise MCPClientError(status.failure_message())
            return (
                connection.model_copy(update={"server_url": self.sidecar.endpoint_url(connection.mcp_id)}),
                self.sidecar.auth_headers(),
            )
```

`list_runtime_tools` / `call_runtime_tool` (`service.py:220-301`) replace their `auth_headers` +
`self.client.*(connection, …)` pair with `target, headers = await self._session(connection)` followed by the existing
`self.client.list_tools(target, headers)` / `call_tool(...)`. `StreamableHTTPMCPClient` addresses servers by
`connection.server_url` and logs `mcp_id`/`name`, which is why the target is a copy with the URL swapped. The client
itself doesn't change, apart from the pagination fix in §7.

**The one branch on transport** is this two-case `match`. The only thing it decides is *where to send JSON-RPC*.
Authentication is fully settled before it runs.

### 3. Auth sources

#### None and static credentials

- `MCPAuthType.NONE` is new, for public HTTP servers and stdio servers that need no secret.
- Static credentials are part of the stored target:
  - **HTTP:** `MCPApiKeyAuthConfig.headers`, unchanged.
  - **Stdio:** env entries marked `secret: true`, as plain values or uploaded files. A stdio target carries its env
    anyway, so its static credentials don't need a separate model. All of it is encrypted, and secret values are never
    returned.

#### OAuth: one flow, two client sources

The flow is today's, unchanged: PKCE, the encrypted state session (`oauth.py:51`), the callback at
`MCP_OAUTH_REDIRECT_URI` (`settings.py:408`), the code exchange, `build_credentials`, and refresh. The only thing that
varies is where the **client** comes from. That is recorded on the existing provider config:

```python
# api/src/connectors/mcp/models.py
class MCPOAuthProviderConfig(BaseModel):
    authorization_url: HttpUrl
    token_url: HttpUrl
    client_id: str = ""
    client_secret: str = ""
    scope: str = ""
    resource_url: str = ""
    client_registration: Literal["manual", "dynamic"] = "manual"   # new; records where the stored client came from
    authorization_params: dict[str, str] = {}     # new; e.g. Google's access_type=offline & prompt=consent
```

| `client_registration` | Client id/secret come from | Set by |
| --- | --- | --- |
| `manual` | typed by the user, stored encrypted (today) | custom connector form |
| `dynamic` | the DCR response, stored encrypted (today, labelled explicitly now) | discovery with a `registration_endpoint` |

In both cases the client id and secret belong to the user: the OAuth app registered in *their* Google Cloud project,
Canva Developer Portal, and so on. They are stored in the connection's encrypted config and read back whenever the flow
or a refresh needs them, exactly like today's `_decrypt_oauth_auth` (`service.py:449`). Each user's refresh token is
issued to their own client, so no connector depends on an app we operate.

#### Discovery: from a server URL or an issuer URL

The existing discovery walks from an MCP server URL (resource metadata) to its authorization server. A stdio server has
no URL, so discovery gets a second entry point that starts at the authorization server:

```python
# api/src/connectors/mcp/oauth.py
async def discover_oauth_provider(server_url: str, *, register_client: bool = True) -> MCPOAuthDiscoveryResponse:
    """HTTP: RFC 9728 resource metadata → authorization server → (optional) DCR. Existing behavior."""
    resource_url = canonical_resource_url(server_url)
    # … existing challenge + resource metadata lookup, unchanged …
    return await discover_authorization_server(
        authorization_server, scope_hint=scope, resource_url=resource_url, register_client=register_client
    )


async def discover_authorization_server(
    issuer_url: str, *, scope_hint: str = "", resource_url: str = "", register_client: bool = True
) -> MCPOAuthDiscoveryResponse:
    """RFC 8414 server metadata → (optional) DCR. Also the entry point for stdio, which has no resource URL."""
```

`discover_oauth_provider` is split at its existing seam (`oauth.py:145`), so its behavior for HTTP connectors doesn't
change. `POST /connectors/mcp/oauth/discover` accepts `{server_url}` (today) **or** `{issuer_url}` (new). For an issuer
without a `registration_endpoint`, the response has `registered_client: false`, and the form asks for a manual client,
exactly as today (`ConnectorsPage.tsx:309`).

Other `oauth.py` changes:

- `authorization_params` is merged into the authorize URL.
- `resource` is sent only when `resource_url` is non-empty (`oauth.py:89`, `108`, `125`). HTTP connectors always have
  one, so their requests don't change. Stdio connectors have none, and servers such as Google reject or ignore RFC 8707
  resource indicators.

### 4. Credential delivery

Static credentials are already inside the target. OAuth credentials change over time, so how they are delivered is a
strategy. Each strategy is selected by name from a list, following the house preference for strategies over repeated
conditionals:

```python
# api/src/connectors/mcp/delivery.py
class OAuthDelivery(Protocol):
    kind: str
    refresh_buffer_seconds: int          # how early to refresh before handing the credential over
    def apply(self, target: MCPTarget, provider: MCPOAuthProviderConfig, credentials: MCPOAuthCredentials) -> MCPTarget: ...


@dataclass(frozen=True)
class BearerHeader:
    """HTTP: today's behavior, `Authorization: Bearer <access token>` on every request."""
    kind: str = "bearer_header"
    refresh_buffer_seconds: int = 60

    def apply(self, target, provider, credentials):
        return _require(target, HttpTarget).with_header(
            "Authorization", f"{_normalize_token_type(credentials.token_type)} {credentials.access_token}"
        )


@dataclass(frozen=True)
class AccessTokenEnv:
    """Stdio: the access token in an env var. The process can't refresh it, so a new token restarts the process."""
    env_name: str
    kind: str = "access_token_env"
    # Refresh well before expiry so a token handed to a (re)started process outlives the calls it serves.
    refresh_buffer_seconds: int = 300

    def apply(self, target, provider, credentials):
        return _require(target, StdioTarget).with_env(self.env_name, credentials.access_token)


@dataclass(frozen=True)
class GoogleAuthorizedUserFile:
    """Stdio: a Google ADC `authorized_user` file. google-auth refreshes access tokens itself; the file is stable."""
    env_name: str = "GOOGLE_APPLICATION_CREDENTIALS"
    kind: str = "google_authorized_user_file"
    refresh_buffer_seconds: int = 60

    def apply(self, target, provider, credentials):
        if not credentials.refresh_token:
            raise ValueError("The provider did not return a refresh token. Sign in again.")
        # The user's own OAuth client, as stored on the connection. Our secrets never reach the sidecar.
        return _require(target, StdioTarget).with_file(self.env_name, json.dumps({
            "type": "authorized_user",
            "client_id": provider.client_id,
            "client_secret": provider.client_secret,
            "refresh_token": credentials.refresh_token,
        }))


OAUTH_DELIVERIES: dict[str, type[OAuthDelivery]] = {
    delivery.kind: delivery for delivery in (BearerHeader, AccessTokenEnv, GoogleAuthorizedUserFile)
}
```

`_require(target, HttpTarget)` raises a clear error if a delivery is paired with the wrong transport. Stored configs are
also validated at create/update, so a mismatch is rejected there, not at runtime.

**Refresh** uses one path for every delivery. `_fresh_credentials(connection, oauth)` is today's
`_ensure_valid_oauth_credentials`, with two changes:

- it takes the buffer from `oauth.delivery.refresh_buffer_seconds` (`MCPOAuthCredentials.is_expiring_soon` already
  accepts one, `models.py:96`);
- it writes refreshed credentials back through `resolver.store_oauth_credentials`, instead of calling
  `_encrypt_oauth_auth` directly.

**How rotation plays out on stdio.** The sidecar fingerprints the full spec (sha256 of package, args, env, and files):

- **`AccessTokenEnv`:** a refreshed token changes the env, so the fingerprint changes and the next `ensure` restarts the
  process. That happens about once per token lifetime, and only when the connector is actually used. The sidecar
  replaces the process after in-flight requests drain, waiting at most 30s; new requests wait for the replacement.
- **`GoogleAuthorizedUserFile`:** the file holds only the client and the refresh token, so an access-token refresh
  doesn't change the fingerprint and the process is never restarted. Signing in again does change it.

```mermaid
sequenceDiagram
    autonumber
    participant Svc as MCPConnectorService
    participant IdP as Token endpoint
    participant Car as Sidecar
    participant Proc as stdio MCP process

    Svc->>Svc: resolve() → StdioTarget + OAuthBinding(AccessTokenEnv)
    alt token expires within 300s
        Svc->>IdP: refresh_token grant (existing refresh_access_token)
        IdP-->>Svc: new access token
        Svc->>Svc: store_oauth_credentials()
    end
    Svc->>Car: PUT /v1/mcp/servers/{id} {spec with TOKEN env}
    alt fingerprint changed
        Car->>Proc: drain in-flight (≤30s), stop
        Car->>Proc: start with new env, initialize
    end
    Car-->>Svc: running
    Svc->>Car: POST …/mcp tools/call
```

*The `alt` branches run about once per token lifetime. Otherwise the `PUT` compares fingerprints and returns
immediately.*

Adding a delivery later (for example an access token written to a file, or a provider-specific config file) means one
class and one entry in `OAUTH_DELIVERIES`.

### 5. Sidecar: baked packages, a process pool, and a Streamable HTTP façade

#### Packages are baked, not installed at runtime

```
infra-cli-runner/mcp_packages/
└── google_ads/
    ├── package.toml         entrypoint = "google-ads-mcp"      # optional: args = [...]
    └── requirements.txt     google-ads-mcp @ git+https://github.com/googleads/google-ads-mcp.git@<reviewed-sha>
```

The convention: the package key is the directory name, the venv is `/opt/mcp/<key>/`, and the command is
`/opt/mcp/<key>/bin/<entrypoint>`. A multi-stage build installs every package, so `git` exists only in the build stage:

```dockerfile
FROM python:3.13-slim AS mcp-packages
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/
RUN apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*
COPY mcp_packages /src/mcp_packages
RUN set -eux; for dir in /src/mcp_packages/*/; do \
      key="$(basename "$dir")"; \
      uv venv "/opt/mcp/$key" --python /usr/local/bin/python3.13 --no-python-downloads; \
      uv pip install --python "/opt/mcp/$key/bin/python" --requirements "$dir/requirements.txt" --no-config; \
    done

FROM python:3.13-slim
# … existing runtime stage …
COPY --from=mcp-packages /opt/mcp /opt/mcp
COPY mcp_packages ./mcp_packages
```

Both stages share a base image, so each venv's interpreter path is valid at runtime.

```text
Need: run stdio-only MCP servers with pinned, reviewed code and fast starts.
Why the existing stack is insufficient: the image has uv but no MCP packages; runtime installs are slow, need network, and pull unreviewed code.
Why this choice is the smallest adequate solution: uv (already present) builds one venv per package in a build stage; no new runtime tools.
New operational/conceptual cost: ~100–200 MB image per Python package; adding or upgrading a package is a sidecar redeploy.
```

The sidecar can only run what is in its image. That removes the runtime-install hazards the earlier draft had to police:
launcher flags, index overrides, fork commits, and proxy variables. Node-based packages get a `runtime = "node"` key in
`package.toml` and a Node build stage, added when the first one is needed.

#### Spec, routes, and façade

```python
# infra-cli-runner/src/infra_cli_runner/models.py
class HostedMCPServerSpec(BaseModel):
    package: str = Field(pattern=r"^[a-z][a-z0-9_]*$")      # must exist in mcp_packages/, else 400
    args: list[str] = Field(default_factory=list)           # CommandRequest.validate_argv hygiene
    env: dict[str, str] = Field(default_factory=dict)       # reserved names rejected
    files: dict[str, str] = Field(default_factory=dict)     # env name -> content

    def fingerprint(self) -> str:
        return hashlib.sha256(self.model_dump_json().encode()).hexdigest()


RESERVED_ENV_NAMES = {"PATH", "HOME", "TMPDIR", "SHELL", "USER", "PWD"}
RESERVED_ENV_PREFIXES = ("LD_", "DYLD_", "PYTHON", "NODE_", "CLI_RUNNER_", "INFRA_CLI_RUNNER_")
```

Custom stdio connectors let users name their env vars, so the sidecar still rejects names that change how the process
loads. Because nothing is installed at runtime, installer-related variables no longer matter.

| Route (bearer `CLI_RUNNER_SHARED_TOKEN`) | Behavior |
| --- | --- |
| `GET /v1/mcp/packages` | Baked packages: `key`, `entrypoint`, and the `version` from the requirements pin. |
| `PUT /v1/mcp/servers/{server_id}` `{spec, wait_seconds: 0..60}` | Idempotent ensure. Nothing happens if the server is running with the same fingerprint; a new fingerprint means drain and restart; a missing server (redeploy, idle reap, crash) is started. It returns immediately when `wait_seconds=0`, otherwise it waits until `running` or `failed`. |
| `GET /v1/mcp/servers/{server_id}` | Status: `state`, `started_at`, `last_used_at`, `exit_code`, `error`, the stderr tail, and `server_info`. `404` means stopped. |
| `DELETE /v1/mcp/servers/{server_id}` | Stops the server and removes its directory, including secret files. |
| `POST /v1/mcp/servers/{server_id}/mcp` | Streamable HTTP façade, see below. |

`server_id` is the connection's `mcp_id` (a UUID), validated as `^[0-9a-f-]{36}$`.

```mermaid
stateDiagram-v2
    [*] --> starting: PUT ensure (missing or new fingerprint)
    starting --> running: child answered initialize
    starting --> failed: exit / startup timeout (60s)
    running --> starting: new fingerprint (drain ≤30s, restart)
    running --> failed: process exited / oversize message
    running --> stopped: idle 15 min / LRU eviction
    failed --> starting: PUT ensure
    stopped --> starting: PUT ensure
    stopped --> [*]: DELETE
```

*A server counts as `running` only after the child has answered `initialize`, so a tool call never reaches a
half-started process.*

**Façade semantics.** One stdio process serves many HTTP sessions, and it gets exactly one handshake.

| Incoming JSON-RPC | Behavior |
| --- | --- |
| `initialize` | Returns the child's cached `InitializeResult` with the caller's `id`. No `Mcp-Session-Id` is issued, so the façade is stateless. |
| `notifications/initialized` | `202`, empty body. `_send_initialized_notification` checks only the status. |
| Other request | Forwarded with a remapped `id`, so concurrent callers can't collide, and the response is mapped back. `200 application/json`. |
| Other notification | Forwarded. `202`. |
| Server → client request | Answered by the sidecar with `-32601`. Server notifications are dropped. |
| Batch, or server not `running` | `400` / `409`. |

#### Process mechanics

```python
# infra-cli-runner/src/infra_cli_runner/mcp_servers.py
STARTUP_TIMEOUT_SECONDS = 60
REQUEST_TIMEOUT_SECONDS = 120
DRAIN_TIMEOUT_SECONDS = 30
IDLE_TIMEOUT_SECONDS = 15 * 60
MAX_RUNNING_SERVERS = 8             # ~100 MB per Python server on the current Railway plan
MAX_MESSAGE_BYTES = 8 * 1024 * 1024 # asyncio's 64 KiB StreamReader default truncates real tools/list results
STDERR_TAIL_BYTES = 16 * 1024
```

- **One `StdioMCPServer` per `server_id`.**
  - It is spawned with `start_new_session=True` and `limit=MAX_MESSAGE_BYTES`, with `cwd` and `HOME` set to its own
    directory.
  - A reader task decodes newline-delimited JSON from stdout. Banner lines that aren't JSON are logged and skipped.
  - Responses resolve pending futures by internal id. A stdin write lock serializes frames.
  - A request that times out sends `notifications/cancelled`.
  - Stop closes stdin, then sends SIGTERM and then SIGKILL to the process group, the same escalation as
    `_terminate_and_collect` (`service.py:407`).
- **`StdioMCPServerPool`** is a module-level singleton, which is why the sidecar stays single-worker.
  - A lock per `server_id` stops concurrent `ensure` calls from double-spawning.
  - At the cap, it evicts the least recently used server that has no in-flight requests, or returns `503`.
  - A `lifespan` in `infra-cli-runner/main.py` runs the idle reaper every 60s and stops every child on shutdown.
- **Directories:** `/tmp/infra-cli-runner/mcp/<server_id>/home/` is `HOME`, `TMPDIR`, and `XDG_*`.
  `/tmp/infra-cli-runner/mcp/<server_id>/secrets/` is `0700`; file-kind values are written `0600` at start and deleted
  at stop.
- **Child env:** `BASE_ENV` (`service.py:29`), plus the directories above, plus the spec's env. It never inherits the
  sidecar's own environment, so `CLI_RUNNER_SHARED_TOKEN` is not passed down.

#### Trust boundary

All children run as the container's single `runner` uid, and on Linux a process can read `/proc/<pid>/environ` of other
processes with the same uid. So any hosted server could read:

- the sidecar's shared token,
- other servers' credentials,
- the workspaces.

v1 accepts this because **only baked, pinned, reviewed packages run**. That boundary is the reason arbitrary commands
are a non-goal. The next steps are per-server uids (the sidecar starts as root and drops each child with
`create_subprocess_exec(user=…)`) and a token broker for refresh tokens; both are in *Alternatives and decisions*.

### 6. Custom connector dialog

The dialog in `ConnectorsPage.tsx` stays bespoke (lines 544–743), and gains two choices in the same toggle style:

- **Transport:** *Remote (HTTP)* or *Hosted (stdio)*.
  - **HTTP** shows today's server URL field.
  - **Stdio** shows:
    - a **Package** select, populated from `GET /connectors/mcp/stdio/packages` (proxied from the sidecar);
    - optional **Arguments**, one per line;
    - **Environment** rows with a name, a value, a *Secret* toggle, and a *File* toggle (a file row reads the upload
      with `FileReader`).
- **Authentication:** *None*, *Credentials*, or *OAuth*.
  - **Credentials:** HTTP shows today's header rows. Stdio needs no extra fields, because its secrets are the env rows
    marked secret.
  - **OAuth:**
    - Discovery: HTTP uses today's "Fetch auth" on the server URL. Stdio shows an **Authorization server URL** field
      with "Fetch auth" (issuer discovery, plus DCR when offered). Manual endpoint fields remain as a fallback.
    - Client: "Registered automatically" when DCR succeeded, otherwise client id and client secret, as today.
    - Stdio only: a **Deliver token as** select (*Access token in env var*, or *Google ADC credential file*), plus the
      env var name. The file option defaults the name to `GOOGLE_APPLICATION_CREDENTIALS`.
- **Card:**
  - HTTP cards show `server_url`; stdio cards show the package and args.
  - OAuth connectors keep today's Connect button (`auth_type === "oauth"`, `oauth_connected`).
  - Stdio cards add a runtime badge (`Starting` / `Running` / `Failed`, with the error and a collapsible stderr tail)
    and **Restart**. The page polls `GET …/runtime` every 2s while the server is starting.
  - After a successful OAuth callback for a stdio connector, the page calls restart, so the server starts with the new
    credential.

Edit behaves as today: secrets stay blank, and blank keeps the stored value (`ConnectorsPage.tsx:167`). Stdio env rows
are merged by name.

### 7. Fix: tokens that never expire

`build_credentials` (`oauth.py:390`) turns a missing `expires_in` into a one-hour expiry
(`int(tokens.get("expires_in") or 3600)`). Some providers issue tokens that don't expire and come without a refresh
token; GitHub OAuth App tokens are the main example. With the one-hour default, `_ensure_valid_oauth_credentials`
(`service.py:471-479`) treats such a token as expired after an hour and forces a reconnect, even though it is still
valid.

- `MCPOAuthCredentials.expires_at` becomes `Optional[datetime]`. `None` means the provider did not say the token
  expires.
- `build_credentials` leaves `expires_at=None` only when the response has **no `expires_in` and no refresh token**. With
  a refresh token it keeps the one-hour default, so the token is still refreshed proactively.
- `is_expiring_soon` returns `False` when `expires_at is None`, and the "expired without refresh token" branch checks
  `expires_at` only when it is set.
- Stored credentials that already have an `expires_at` behave as today.

A revoked non-expiring token surfaces as the server's `401` on the next call. The connector then shows *Sign in again*,
the same error path a failed refresh uses today.

### 8. Client fix: tools pagination

`StreamableHTTPMCPClient.list_tools` sends one `tools/list` and ignores `nextCursor`. Large servers (Atlassian, for
example) paginate. The fix is to loop on `nextCursor` and concatenate `tools`, bounded at 20 pages. It is spec
compliance that benefits every transport, since the façade forwards cursors unchanged.

## Data model and contracts

### `MCPConnection` (existing row, `pk=User#{email}`, `sk=MCPConnection#{mcp_id}`)

| Attribute | Streamable HTTP | Stdio |
| --- | --- | --- |
| `transport` | `streamable_http` | `stdio` |
| `server_url` | remote URL | `""` |
| `auth_type` | `none` \| `api_key` \| `oauth` | `none` \| `api_key` \| `oauth` (`api_key` = at least one secret env row) |
| `provider_key` | `null` (custom); set by the [catalog](LLD-mcp-provider-catalog) | same |
| `encrypted_auth_config` | `MCPApiKeyAuthConfig` \| `MCPOAuthAuthConfig` \| `{}` (unchanged) | `MCPStdioStoredConfig` |

Legacy rows with no `transport`/`auth_type` read as `streamable_http`/`api_key`, as `from_dynamo_item` does today
(`models.py:249-250`). HTTP rows are not rewritten.

```python
# api/src/connectors/mcp/models.py
class MCPAuthType(str, Enum):
    NONE = "none"          # new
    API_KEY = "api_key"
    OAUTH = "oauth"


class MCPTransport(str, Enum):
    STREAMABLE_HTTP = "streamable_http"
    STDIO = "stdio"        # new


class MCPStdioEnvVar(BaseModel):
    name: str = Field(pattern=r"^[A-Za-z_][A-Za-z0-9_]*$", max_length=128)
    value: str = ""                              # blank on update = keep stored value
    kind: Literal["value", "file"] = "value"
    secret: bool = False                         # secret values are never returned


class MCPStdioTargetConfig(BaseModel):
    package: str = Field(pattern=r"^[a-z][a-z0-9_]*$")
    args: list[str] = Field(default_factory=list, max_length=64)
    env: list[MCPStdioEnvVar] = Field(default_factory=list, max_length=64)

    def keeping_values_from(self, previous: "MCPStdioTargetConfig") -> "MCPStdioTargetConfig": ...
    def to_target(self) -> StdioTarget: ...      # splits env into env/files by kind


class MCPOAuthDeliveryConfig(BaseModel):
    kind: Literal["access_token_env", "google_authorized_user_file"]
    env_name: str = Field(pattern=r"^[A-Za-z_][A-Za-z0-9_]*$")

    def strategy(self) -> OAuthDelivery:
        return OAUTH_DELIVERIES[self.kind](env_name=self.env_name)


class MCPStdioStoredConfig(BaseModel):
    target: MCPStdioTargetConfig
    oauth: Optional[MCPOAuthAuthConfig] = None                 # provider config + credentials, as for HTTP
    oauth_delivery: Optional[MCPOAuthDeliveryConfig] = None    # required when oauth is set
```

`CustomResolver.resolve` maps these to `ResolvedConnection`:

- **HTTP:** `HttpTarget(server_url, static headers)`, with `OAuthBinding(auth, BearerHeader())` when the auth type is
  OAuth.
- **Stdio:** `stored.target.to_target()`, with `OAuthBinding(stored.oauth, stored.oauth_delivery.strategy())` when set.

### Requests

`MCPConnectionCreateRequest` gains:

- `transport` (default `streamable_http`), with `server_url` becoming optional;
- `stdio: Optional[MCPStdioTargetConfig]`;
- `oauth_delivery: Optional[MCPOAuthDeliveryConfig]`.

Validation, all in the model:

- HTTP requires `server_url`. Stdio requires `stdio`, and the package must exist in the sidecar's package list; the
  service checks this on create.
- `api_key` requires headers on HTTP, or at least one secret env row on stdio.
- `oauth` requires provider config. On stdio it also requires `oauth_delivery`, whose `env_name` must not duplicate a
  target env row.
- Requests without `transport` behave exactly as today.

`MCPConnectionUpdateRequest` gains `stdio` and `oauth_delivery`. The transport can't change on update.

### Responses

`MCPConnectionResponse` gains `stdio: Optional[{package, args, env: [{name, kind, secret, value?}]}]`, where `value` is
present only for non-secret rows, and `oauth_delivery: Optional[{kind, env_name}]`.

### New and changed API routes (`api/src/connectors/mcp/router.py`)

| Route | Behavior |
| --- | --- |
| `GET /connectors/mcp/stdio/packages` | Proxies the sidecar's package list. |
| `POST /connectors/mcp/oauth/discover` | Accepts `{server_url}` (today) or `{issuer_url}` (new). |
| `GET /connectors/mcp/{mcp_id}/runtime` | Stdio only: the sidecar status (`404` → `stopped`). |
| `POST /connectors/mcp/{mcp_id}/runtime/restart` | Stdio only: sidecar `DELETE`, then `ensure(wait_seconds=0)`. |
| `DELETE /connectors/mcp/{mcp_id}` | Existing route. Stdio also sends sidecar `DELETE`, best effort. |

The existing `oauth/start`, `oauth/callback`, and agent routes are unchanged. They now reach OAuth config through the
resolver. Disabling a stdio connector (`enabled=false`) also sends sidecar `DELETE`.

## Implementation map

| Area | Main-repository code | Responsibility |
| --- | --- | --- |
| Runtime types | `api/src/connectors/mcp/resolved.py` *(new)* | `HttpTarget`, `StdioTarget`, `OAuthBinding`, `ResolvedConnection` |
| Resolvers | `api/src/connectors/mcp/resolvers.py` *(new)* | `ConnectionResolver`, `CustomResolver` (catalog adds `ProviderResolver`) |
| Delivery | `api/src/connectors/mcp/delivery.py` *(new)* | `BearerHeader`, `AccessTokenEnv`, `GoogleAuthorizedUserFile`, `OAUTH_DELIVERIES` |
| Sidecar client | `api/src/connectors/mcp/sidecar.py` *(new)* | `packages` / `ensure` / `status` / `delete` / `endpoint_url` / `auth_headers` over the `CLI_RUNNER_*` settings |
| Models | [`models.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/connectors/mcp/models.py) | `NONE`, `STDIO`, stdio configs, provider config fields, request validation |
| OAuth | [`oauth.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/connectors/mcp/oauth.py) | `discover_authorization_server`, `register_client` flag, `authorization_params`, optional `resource` |
| Service | [`service.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/connectors/mcp/service.py) | `_session`, `_fresh_credentials` (generalized refresh), OAuth via resolver, stdio create/update/delete, runtime |
| Routes | [`router.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/connectors/mcp/router.py) | packages, discover by issuer, runtime |
| Client | [`client.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/connectors/mcp/client.py) | `tools/list` pagination |
| Credentials | [`models.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/connectors/mcp/models.py), [`oauth.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/connectors/mcp/oauth.py) | Optional `expires_at` for non-expiring tokens |
| Sidecar | `infra-cli-runner/src/infra_cli_runner/mcp_servers.py` *(new)*, [`models.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/infra-cli-runner/src/infra_cli_runner/models.py), [`router.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/infra-cli-runner/src/infra_cli_runner/router.py), [`main.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/infra-cli-runner/main.py) | Package registry, pool, façade, lifespan |
| Sidecar packages / image | `infra-cli-runner/mcp_packages/` *(new)*, [`Dockerfile.railway`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/infra-cli-runner/Dockerfile.railway) | Pinned packages, build stage |
| SPA | [`connectors.ts`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/spa/src/types/connectors.ts), [`ConnectorApiService.ts`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/spa/src/services/connectors/ConnectorApiService.ts), [`ConnectorsPage.tsx`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/spa/src/pages/dashboard/ConnectorsPage.tsx) | Transport/auth/delivery choices, runtime badge |

No agent-runtime changes: `handlers.py:94-127` already goes through `MCPRuntime`.

## Rollout and compatibility

1. **Refactor, with no behavior change.**
   - Introduce `ResolvedConnection`, `CustomResolver`, `BearerHeader`, and `_session`, and route HTTP through them.
   - Add `MCPAuthType.NONE`, the `oauth.py` changes, and tools pagination.
   - The existing `test_mcp_connectors.py` must pass unchanged. This step proves the seam before stdio exists.
2. **Sidecar.** The package build stage (one package: `google_ads`), pool, façade, routes, and lifespan. It is safe to
   deploy on its own. Confirm the service has one replica and `hypercorn` still runs no `--workers`.
3. **API stdio.** Models, validation, the sidecar client, `AccessTokenEnv`, `GoogleAuthorizedUserFile`, issuer
   discovery, and the runtime routes.
4. **SPA.** Transport, auth, and delivery choices, plus the runtime badge.
5. **Catalog.** [MCP Provider Catalog](LLD-mcp-provider-catalog) adds `ProviderResolver` and presets on top.

Existing HTTP rows need no migration.

## Validation

**API** (`uv run pytest -v`) covers:

- **Existing HTTP OAuth and API-key tests pass unchanged**, going through `CustomResolver` + `BearerHeader`.
- **Resolver matrix:** for each transport × auth combination (none, api_key, oauth with each delivery),
  `CustomResolver.resolve` produces the expected target and binding. Mismatched deliveries are rejected at validation
  time.
- **Deliveries:**
  - `BearerHeader` sets the header.
  - `AccessTokenEnv` sets the env var and uses a 300s refresh buffer.
  - `GoogleAuthorizedUserFile` renders `authorized_user` JSON with the effective client, and raises without a refresh
    token.
- **Refresh:**
  - an expiring token is refreshed and written back through `store_oauth_credentials`, for both HTTP and stdio rows;
  - with `AccessTokenEnv`, the spec sent to the sidecar changes;
  - with the Google file delivery, it doesn't.
- **Discovery:**
  - an issuer URL with a `registration_endpoint` registers a client (`client_registration: dynamic`);
  - an issuer without one returns `registered_client: false`;
  - server-URL discovery behaves exactly as today.
- **OAuth parameters:** stdio authorize, exchange, and refresh calls omit `resource`, and HTTP calls still send it.
  `authorization_params` appear in the authorize URL.
- **Client storage:** the client id and secret round-trip through the connection's encrypted config for both
  `manual` and `dynamic`, and are never returned in responses.
- **Stdio lifecycle:** create validates the package against a faked sidecar list; update merges blank secret env by
  name; responses never include secret values; delete and disable call sidecar `DELETE`.
- **Runtime:** stdio list/call goes through a sidecar `ensure` and façade faked with `httpx.MockTransport`, and a
  `failed` status surfaces its error.
- **Pagination:** `tools/list` follows `nextCursor`.
- **Non-expiring tokens:** a token response with no `expires_in` and no refresh token stores `expires_at=None` and is
  never treated as expired; with a refresh token the one-hour default still applies; legacy stored credentials are
  unaffected.

**Sidecar** (`uv run python -m unittest discover -s tests -v`). A fake package under a temporary `mcp_packages` root,
whose entrypoint is a small Python MCP server, exercises:

- one handshake per process, with the façade returning the cached `initialize`;
- concurrent requests that reuse caller ids, answered correctly through id remapping;
- server → client requests answered with `-32601`;
- a crash moving the server to `failed` with the stderr tail, and pending requests failing fast;
- a fingerprint change draining and then restarting, and an unchanged fingerprint doing nothing;
- idle reap and LRU eviction skipping servers with in-flight requests;
- `400` for unknown packages and reserved env names;
- secret files written 0600 and removed on delete;
- a message over `MAX_MESSAGE_BYTES` failing clearly;
- `401` without the token.

**SPA:**

- `yarn lint`, `yarn build`, and `yarn test`;
- visual checks: the HTTP dialog unchanged, the stdio dialog with each auth choice, and the runtime badge.

**End to end on Railway:** a stdio `google_ads` connector with OAuth, a manual client, and `GoogleAuthorizedUserFile`,
connected, enabled on an agent, and answering a read question.

## Alternatives and decisions

| Option | Decision | Reason |
| --- | --- | --- |
| Separate code paths per transport, each with its own auth | Rejected | Auth would be duplicated across transports and drift. Keeping auth sources and delivery as separate axes means each is written once. |
| Treat static stdio credentials as a separate auth config | Rejected | A stdio target carries env anyway. Marking env rows `secret` covers static credentials with no second model. |
| Always restart stdio processes on any credential change | Rejected, as the only mode | That is correct for `AccessTokenEnv`, but servers that refresh themselves (Google ADC) should never restart. Delivery strategies let each case do the right thing. |
| Runtime installs (`pipx`/`uvx`/`npx`) with a launcher allowlist | Rejected | Slow cold starts, network dependency, and unreviewed code at start. It also needed argv grammars and env block lists. Baked packages remove all of that. |
| Off-the-shelf stdio→HTTP bridges (`supergateway`, `mcp-proxy`) | Rejected | We still need the pool, lifecycle, secrets, and fingerprinting. The multiplexing is about 30 lines. |
| Store runtime state in DynamoDB | Rejected | The sidecar owns process state. A copy would go stale on every redeploy, and fingerprinted `ensure` self-heals instead. |
| InnomightLabs-owned ("platform") OAuth clients kept in settings | Rejected | One app could serve every user, since each user still gets their own refresh token. But the app, consent screen, quota, and Google's sensitive-scope verification would all be ours, which conflicts with bring-your-own keys for OEM buyers. Our client secret would also end up in credential files on the sidecar. User-owned clients reuse today's storage and need no settings. |
| Per-server uids (the sidecar drops each child to its own uid) | Deferred | Real isolation between servers, and from the parent. It needs a root parent and a uid pool. Required before hosting packages we don't review. |
| Token broker (credential file with a handle and a `token_uri` pointing at our API) | Deferred | It keeps refresh tokens and client secrets off the sidecar. It needs a spike on `google-auth` honoring a custom `token_uri`. |

## Implementation notes (2026-09-26)

Where the code differs from the design above, and what was verified.

- **Package validation happens at start, not at create.** `create_connection` stays synchronous; the existing tests
  and callers depend on that. An unknown package surfaces as the sidecar's `400` in the runtime status, and the SPA
  only offers packages returned by `GET /connectors/mcp/stdio/packages`.
- **`update_connection` and `delete_connection` are async**, so they can stop hosted processes (on disable and
  delete). Only the router and the new tests called them.
- **Runtime routes are `GET …/runtime` and `POST …/runtime/restart`.** There is no separate stop route: disabling or
  deleting a connector stops its process.
- **Issuer discovery never requests the authorization server's `scopes_supported`.** Scopes come from the resource
  (remote MCP) or the caller. HTTP discovery is unchanged, including a missing-scope result.
- **The sidecar spec is `{package, args, env, files}`**, with the env block list reduced to process-loading and
  runner-owned names, because nothing is installed at runtime.
- **Verified:**
  - `test_mcp_connectors.py` passes unchanged.
  - Live `tools/list` through the refactored path works against the stored GitHub (45 tools) and Atlassian (41 tools)
    connectors, including token refresh and write-back.
  - The pinned Google Ads server (v0.0.4) completes the handshake and lists its 3 tools through the pool natively and
    in the amd64 image, including API → sidecar → server end to end.
  - The server reads the `authorized_user` file: with fake credentials Google answers `invalid_client`.
- **Known local issue:** on Apple Silicon machines whose CPU reports SME (M4-class), the arm64 `cryptography` wheel
  crashes with SIGILL inside Docker. Use `--platform linux/amd64` locally; Railway builds amd64.

## Related documentation

- [Skills and Integrations](Skills-and-Integrations-Index)
- [MCP Provider Catalog](LLD-mcp-provider-catalog): presets built on this machinery
- [CLI Executor Skill Architecture](LLD-cli-executor-skill-architecture): the sidecar security boundary
- [Async Tool Runtime](LLD-async-tool-runtime): Railway request limits
