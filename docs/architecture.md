---
title: Architecture
---

# Architecture

Psephos is a single FastAPI application backed by MongoDB (via Beanie ODM) and
Redis (pub/sub). The deployed service is `api.unipoll.cc`; source layout lives
under `src/unipoll_api/` (see the
[wiki Project Structure](https://github.com/csed-ucm/psephos/wiki/Project-Structure)).

```mermaid
flowchart LR
    subgraph Clients
        HTTP[REST clients]
        WS[WebSocket clients]
        SSE[SSE consumers]
    end

    subgraph App["Psephos API (FastAPI + Uvicorn)"]
        R["routes/"]
        A["actions/ (business logic)"]
        WSM["websocket_manager"]
        PM["plugin_manager"]
        VER["utils/api_versioning"]
    end

    subgraph Data
        MONGO[(MongoDB\nBeanie ODM)]
        REDIS[(Redis\npub/sub)]
    end

    HTTP --> R
    WS --> R
    SSE --> R
    R --> A
    A --> MONGO
    A --> PM
    A -->|publish| REDIS
    R --> WSM
    WSM --> MONGO
    R -->|subscribe| REDIS
    VER --> R
```

## REST API: v1 and v2 coexistence

`create_router()` mounts both versions side by side (v2 is the **default**,
no prefix; v1 under `/v1`), plus WebSockets (`/ws`) and stream routes:

* **v1** (`routes/v1/`): `/auth`, `/accounts`, `/workspaces`, `/groups`, `/polls` — original 2023 surface.
* **v2** (`routes/v2/`): `/auth`, `/accounts`, `/workspaces`, `/groups`, `/members`, `/policies`, `/permissions`, `/polls` — 2025 rework with dedicated member/policy/permission routers.
* Versioned OpenAPI is generated per router and served at `/v{1,2}/openapi.json` with `/docs`, `/redoc` (default = v2) and `/v{1,2}/docs`, `/v{1,2}/redoc`; operation IDs are namespaced `api-v{version}-{tag}-{name}` so generated clients don't collide.

### Request flow

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router (v1|v2)
    participant D as Dependencies
    participant A as Actions
    participant M as MongoDB
    C->>R: HTTP request (Bearer token)
    R->>D: set_active_user / resource deps
    D->>M: resolve Account (token → user)
    D-->>R: active user
    R->>A: action (workflow/poll/etc.)
    A->>M: Beanie CRUD + permission checks
    A-->>R: output model
    R-->>C: JSON response
```

## Authentication and tokens

* Built on **fastapi-users** with a custom `DatabaseStrategy` (`utils/auth_strategy.py`) and `BearerTransport`.
* Login (`/auth/jwt/login` style, via token URL) returns `access_token` + `refresh_token`.
* Tokens are stored in **MongoDB** (Beanie `AccessToken` document, `utils/token_db.py`) — not Redis. Redis is currently the pub/sub bus for push notifications/streams (`redis.py`, channel `PUSH_NOTIFICATIONS_CHANNEL`); moving tokens/permissions to Redis is issue [#81](https://github.com/csed-ucm/psephos/issues/81).
* WebSocket auth: session cookie or `token` query param (`dependencies.websocket_auth`).

## ABAC permission model

Attribute-based access control (`utils/permissions.py`, `actions/permissions.py`):

* Resource types: **Workspace** → **Group** → **Poll**, each with an `IntFlag` permission set (e.g. `get_poll`, `create_polls`, `add_members`, `get_policies`).
* Memberships: `Account` is a `Member` of a workspace/group; **Policies** attach permission grants to a policy holder (member or group).
* `check_permissions` raises `UserNotAuthorized` when the action is not permitted; every v2 router depends on `set_active_user`.

## WebSockets and streams

* **WebSocket endpoint** (`/ws`, `routes/websocket.py`): authenticated connection via cookie/token; client sends JSON `{action, data}` messages; `WebSocketManager` dispatches to `actions/websocket.py` handlers. Errors are returned as `{'error': ...}`.
* **Streams** (`routes/streams.py`, `utils/events.py`): SSE-style `EventSourceResponse` (`sse-starlette`) over Redis `publish_message` / `listen_to_channel`; resource events are also persisted in MongoDB (`Event` documents) with `GET /updates/{resource_id}?since=`.

## Plugin manager

`plugin_manager.py` discovers installed modules listed in `settings.plugins`
(currently `timer`, `test_plugin`) and wraps each action (`actions/__init__.py
@plugins`) so plugins can intercept/transform action results. See
issue [#87](https://github.com/csed-ucm/psephos/issues/87).

## Document model (Beanie)

`documents.py`: `Account` (fastapi-users user), `Resource` (base), `Workspace`,
`Group`, `Poll`, `Policy`, `Member`, `Event`, `AccessToken`. Polls/questions
live in `schemas/` (v1 `schemas/poll.py`, v2 `schemas/`). See
[wiki Libraries and Dependencies](https://github.com/csed-ucm/psephos/wiki/Libraries-and-Dependencies)
for the full stack.
