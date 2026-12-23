# Specification 22: Protocol Adapters (A2A Gateway)

**Version:** 0.3.0 (Draft)
**Status:** Working Draft  
**Supersedes:** 0.2.0  
**Layer:** Adapter  

## 1. Introduction

`POST /v1/decide` (Spec 10) is protocol-agnostic: it evaluates a delegation chain against an action and returns a decision. It says nothing about how that action reached AGF in the first place. A **protocol adapter** is a component that sits in front of a specific wire protocol — MCP, a REST/GraphQL API, A2A, a browser session — translates that protocol's requests into `/v1/decide` calls, and forwards or blocks the underlying traffic based on the result.

Spec 21 defined the first protocol adapter, the MCP Gateway. This spec defines the second: the **A2A Gateway**, which fronts a downstream A2A (Agent2Agent protocol, a2a-protocol.org, version 1.0.0) agent. Both adapters share the same architectural pattern — a registered gateway, an unversioned JSON-RPC proxy route, method classification into decision-gated vs. passthrough, and the same `/v1/decide` pipeline underneath. Other protocols (generic HTTP/REST, browser agents) remain out of scope.

## 2. Core Principle

**The adapter is a proxy, not a policy engine.** All authorization logic still runs through the single `/v1/decide` pipeline (quota, HITL, webhooks, audit — Spec 07). The adapter's only jobs are: (1) recognize which incoming requests represent a governable action, (2) translate that action into a `DecideRequest`, and (3) forward or reject the underlying protocol traffic based on the answer. This is identical to Spec 21 §2 — every adapter for every protocol converges on the same pipeline.

## 3. Gateway Registration

Before any traffic can flow, an org registers a downstream A2A agent as a gateway: `POST /v1/a2a-gateways` (growth tier and above).

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Human-readable label |
| `target_url` | Yes | The upstream A2A agent's JSON-RPC endpoint (`http://` or `https://`) |
| `audience` | Yes | The `aud` value delegation-chain tokens for this gateway must carry — passed as `DecideRequest.audience` |
| `upstream_auth` | No | Bearer token AGF sends upstream as `Authorization: Bearer <token>`. Encrypted at rest, never echoed back in any response |
| `log_message_content` | No, default `false` | Whether raw `message/send` / `message/sendStreaming` message content is captured into the decision's audit context. Default off — message content can carry secrets or PII, so capturing it is an explicit org opt-in, not a default. Analog of MCP Gateway's `log_tool_arguments` — A2A calls its payload "message content" rather than "tool arguments" |
| `timeout_ms` | No, default `30000` | Upstream request timeout |
| `enabled` | No, default `true` | Gateways can be disabled without deleting them |

Full CRUD (`GET`/`POST`/`PATCH`/`DELETE /v1/a2a-gateways/{id}`) follows the same conventions as `/v1/mcp-gateways` (Spec 21 §3). `POST /v1/a2a-gateways/{id}/test` sends an `agentCard/get` probe to the upstream agent and reports reachability — chosen because it is A2A's safe, read-only discovery method, analogous to MCP's `tools/list` probe; it never invokes a decision or writes an audit artifact.

### 3.1 Who May Manage a Gateway

Create, update, delete and test each decide where the stored credential is sent. A user MUST currently hold the `owner` or `admin` role (read at the time of the request, not from the token). An API key MUST be a permanent organisation key: not an expiring or agent-bound (JIT) credential and not a SCIM token. The same rule applies to creating and revoking API keys. All operations are scoped to the caller's organisation; another organisation's gateway is `404`.

### 3.2 Credential Binding

A stored `upstream_auth` belongs to the `target_url` it was entered for. Concurrent updates MUST NOT leave it bound to another destination; an update that loses such a race is refused with `409`. A change to `target_url` without a new `upstream_auth` in the same request MUST remove the stored credential. The response reports `upstream_auth_configured` (boolean), never the value. The gateway MUST NOT follow redirects from the upstream.

## 4. The Proxy Route

`POST /a2a/{gateway_id}` is mounted **unversioned** (not under `/v1/`) — A2A has its own protocol versioning, distinct from AGF's own API versioning, same reasoning as Spec 21 §4. It requires the same authentication as every other AGF route (`X-AGF-Key` or `Authorization: Bearer`); an unauthenticated caller cannot reach any gateway, including passthrough methods.

### 4.0 Request Envelope

The gateway authorizes what it parses and forwards the caller's exact bytes, so it MUST refuse, without forwarding, any request another parser could read differently: a body that is not UTF-8 without a byte-order mark; `NaN`, `Infinity` or a lone surrogate; duplicate keys, or keys differing only in letter case, at any depth; a batch; a top-level member other than `jsonrpc`, `id`, `method`, `params`; `jsonrpc` other than `"2.0"`; an `id` that is not a string, integer or null; `params` that is not an object; and a case variant of `name`, `uri`, `message`, `metadata`, `skill_id` or `configuration` in `params`, `params.message`, `params.message.metadata` or `params.configuration`.

### 4.1 Method Classification

Authorization is the default. Only the methods in the first row are passthrough (exact, case-sensitive); **every other method, including unknown ones, is decision-gated**.

| Methods | Classification | `action.type` | `action.resource` |
|---|---|---|---|
| `tasks/get`, `GetTask`, `agentCard/get`, `agent/getAuthenticatedExtendedCard`, `GetExtendedAgentCard` | Passthrough | — | — |
| `message/send`, `message/stream`, `message/sendStreaming`, `SendMessage`, `SendStreamingMessage` | Decision-gated | `execute` | `message.metadata.skill_id`, or `"message"` |
| `tasks/list`, `ListTasks`, `tasks/subscribe`, `tasks/resubscribe`, `SubscribeToTask`, push-notification config get and list | Decision-gated | `read` | method name |
| every other push-notification method (set, create, update, delete, unrecognised spellings) | Decision-gated | `modify` | method name |
| all others, including `tasks/cancel`, `CancelTask` and unknown methods | Decision-gated | `execute` | method name |

The push-notification config names are `tasks/pushNotificationConfig/{set,create,get,list,delete}`, `taskPushNotificationConfig/{set,create,get,list,delete}` and `CreateTaskPushNotificationConfig`, `GetTaskPushNotificationConfig`, `ListTaskPushNotificationConfigs`, `DeleteTaskPushNotificationConfig`.

Passthrough methods are forwarded once the caller's AGF credentials are validated — no chain, no `/v1/decide` call, no audit artifact. A decision-gated call from a user who currently holds the `viewer` role MUST be refused, as MUST one made with a SCIM token. Other API keys carry no user role; a viewer MUST NOT be able to create or revoke one, JIT credentials included.

**Notification destinations.** A push-notification method that is not a known get, list or delete is a registration. Every callback URL in it MUST use `https`, carry no userinfo and pass the outbound (SSRF) check; a registration with no recognisable URL is refused. A callback configuration carried inline by any other decision-gated request MUST be refused (`message.*` content is not scanned), so that registering a callback always needs scope `modify`.

**`action.resource` derivation is looser than MCP's.** MCP's `tools/call` has a mandated `params.name` field naming exactly what's being invoked. A2A has no equivalent — `Message` objects carry `parts` (text/raw/url/data) but no canonical "what is this a call to" field. This gateway uses `message.metadata.skill_id` as a pragmatic convention: if the caller tags which skill they're invoking via `metadata.skill_id` on the outgoing message, policy can be written against that resource name; otherwise the resource falls back to the literal string `"message"`, meaning policy can only distinguish `message/send` calls by gateway/audience, not by what's being requested within them. Orgs that need finer-grained resource-level policy on A2A traffic should have their calling code populate `metadata.skill_id`.

### 4.2 Delegation Chain Transport

Identical mechanism to Spec 21 §4.2: A2A's JSON-RPC envelope has no field for a delegation chain, so it travels as the same stopgap header:

```
X-AGF-Chain: ["<jwt_1>", "<jwt_2>", ...]
```

Required on every decision-gated call; absent or unparseable on a decision-gated call is rejected before any upstream traffic is sent (§4.4).

Unlike MCP's `Mcp-Session-Id`, A2A's session-continuity concept — `contextId` — lives **inside** the JSON-RPC body (`message.contextId` / `task.contextId`), not as an HTTP header. It therefore needs no special header-relay logic on this gateway: it flows through naturally with the byte-for-byte body forwarding both adapters already do on the allowed path.

### 4.3 Decision Outcome Mapping

For a decision-gated method, the adapter builds a `DecideRequest` (chain from §4.2, `audience` from the gateway's registered audience, `context` including `a2a_method` and, if `log_message_content` is enabled, `a2a_message_content`) and calls the same decision pipeline `/v1/decide` uses internally — full quota, HITL, webhook, and audit-artifact behavior applies identically to A2A-routed decisions.

- **ALLOW / ALLOW_WITH_CAUTION** → the original JSON-RPC request is forwarded upstream verbatim; the response carries an `X-AGF-Artifact-ID` header so the caller can correlate the forwarded response with the audit trail.
- **DENY / REVIEW_REQUIRED / quota-exceeded / service unavailable** → the call is never forwarded upstream. The caller receives a JSON-RPC error (§4.4) whose `error.data` includes `decision`, `artifact_id`, and `approval_request_id` directly, consistent with Spec 21's MCP Gateway.

The gateway emits an Execution Receipt for every mediated decision per Spec 07 §10.3 — `not_executed` for blocked calls, `executed` when the upstream responded, `unknown` on timeout or transport error — and returns its id in an `X-AGF-Receipt-ID` response header alongside `X-AGF-Artifact-ID`. Receipt persistence is best-effort: it never fails or delays the mediated call.

### 4.4 Error Handling

Once a gateway is resolved from the URL, every failure — bad request shape, disabled gateway, missing chain, a non-ALLOW decision, upstream unreachable, upstream timeout, SSRF-blocked — surfaces as a JSON-RPC error object in a `200` response, not an arbitrary HTTP status. Identical posture to Spec 21 §4.4: an A2A client speaks JSON-RPC and needs a JSON-RPC-shaped answer regardless of why authorization failed.

| Condition | Code | Notes |
|---|---|---|
| Unknown `gateway_id` | HTTP 404 | The one exception — this is a URL-routing failure, not a protocol-level one |
| Body not parseable as UTF-8 JSON | -32700 | Parse error |
| Batch or ambiguous envelope (§4.0) | -32600 | Batching is not supported; Invalid Request |
| Refused notification URL or inline callback configuration | -32602 | §4.1 |
| Decision-gated call by a `viewer` or SCIM token | -32001 | §4.1 |
| Gateway `enabled = false` | -32001 | |
| Decision-gated call, missing/unparseable `X-AGF-Chain` | -32001 | |
| Non-ALLOW decision | -32000 | `data.decision` / `data.artifact_id` / `data.approval_request_id` included directly |
| Upstream timeout | -32000 | Reported once; never retried — `message/send` is not known to be idempotent, and AGF cannot assume it is safe to re-execute a message that may already have taken effect upstream |
| Upstream unreachable | -32000 | |
| Upstream blocked by SSRF policy | -32000 | `target_url`'s hostname resolved to a non-globally-routable address (private/loopback/link-local/metadata); checked at request time in addition to the creation-time 422 check, since DNS can change after the gateway is registered. Uses the same `check_outbound_url()` / `SSRFBlocked` guard as the MCP Gateway |

### 4.5 Streaming Limitation (v1)

`message/sendStreaming` is accepted into the decision-gating classification (§4.1) — a caller invoking it still gets a real `/v1/decide` pass — but the actual **SSE streaming response is not implemented in v1**. If the decision is ALLOW, the gateway proxies the call as a normal single POST/response (whatever the upstream agent returns to a non-streaming POST), rather than opening a Server-Sent Events stream back to the caller. This mirrors Spec 21's own "no SSE" limitation for MCP.

Callers that need real streaming behavior should use `message/send` and poll `tasks/get` instead, until real streaming support ships. This is a known, deliberate v1 gap, not a silent one — see §7.

### 4.6 What Is Not Redacted

`tasks/get`, `agentCard/get`, and other passthrough responses are forwarded verbatim, including whatever the upstream agent's own access control already decided to expose. The gateway's `enabled`/`audience`/chain checks gate whether AGF forwards traffic to a given upstream at all; they are not a replacement for the upstream agent's own resource-level access control on non-decision-gated methods. Identical to Spec 21 §4.5.

## 5. Non-Goals

- **Session state.** The gateway does not track A2A task/context lifecycle; `contextId`/`taskId` continuity is the upstream agent's concern (see §4.2 on why no header-relay logic is needed here, unlike MCP's `Mcp-Session-Id`).
- **Protocol translation.** The gateway does not reshape A2A semantics into some AGF-native format — the JSON-RPC envelope is forwarded byte-for-byte on the allowed path.
- **Retries.** Deliberately absent (§4.4) — see the upstream-timeout row.
- **Real SSE streaming.** See §4.5 — `message/sendStreaming` is gated but not actually streamed in v1.
- **Per-agent auth negotiation.** An `AgentCard`'s declared `securitySchemes` (APIKey, HTTP Bearer/Basic, OAuth2, OpenIdConnect, MutualTLS) are not inspected or negotiated; `upstream_auth` is a single static bearer token per gateway, identical to MCP Gateway's stopgap (Spec 21 §7).

## 6. Relationship to Spec 07 (Audit Trail)

A decision-gated A2A call produces exactly the same audit artifact a direct `/v1/decide` call would, with `context.a2a_method` recording which A2A method triggered it (the A2A analog of Spec 21 §6's `context.mcp_method`). No A2A-specific audit schema exists or is needed.

## 7. Open Items

- **Real SSE streaming for `message/sendStreaming`.** Not built (§4.5). Needs a decision on how a decision-gated streaming response should be represented back to the caller — the current single-POST fallback is a stopgap, not a design.
- **Per-agent auth negotiation against `AgentCard.securitySchemes`.** Not built. `upstream_auth` today is a single static bearer token per gateway; real OAuth2/OIDC/mTLS negotiation against what a downstream agent's own `AgentCard` declares is future work (mirrors Spec 21's open OAuth 2.1 item on the MCP side).
- **Registrations made before 0.3.0.** Push-notification configurations already held by an upstream agent are not re-checked, and the upstream makes the callback, so the destination check applies at registration only.
- **`action.resource` convention (`metadata.skill_id`).** This is a project convention, not part of the A2A spec itself — if the A2A ecosystem converges on a different canonical "what is this a call to" field, this gateway's resource derivation should follow it rather than staying attached to `metadata.skill_id` forever.
- **Other protocol adapters** (generic REST/GraphQL, browser agents). None exist. See Spec 21 §7 for the same open item on the MCP side.

## 8. Change Log

| Version | Date | Changes |
|---------|------|---------|
| 0.1.0 | 2026-07-12 | Initial public working draft |
| 0.2.0 | 2026-07-15 | Gateway emits Execution Receipts (Spec 07 §10.3) with `X-AGF-Receipt-ID` response header |
| 0.3.0 | 2026-12-23 | Authorization by default: passthrough reduced to single-task read and agent card; strict request envelope; `read`/`modify`/`execute` action types; viewer refusal; notification destination validation; gateway management restricted; credential bound to `target_url` |
