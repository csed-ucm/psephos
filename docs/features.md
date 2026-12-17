---
title: Features
---

# Features

Capability inventory. Feature-level user flows are described in
[User Stories](user-stories.md) and [Use Cases](use-cases.md).

## API surface

* **REST API v1** (`/v1`): authentication, accounts, workspaces, groups, polls.
* **REST API v2 (default)**: authentication, accounts, workspaces, groups, members, policies, permissions, polls.
* **WebSocket API** (`/ws`): authenticated message/action protocol (welcome, action dispatch, error frames).
* **Streams / SSE**: Redis-driven event stream + persisted event log (`GET /updates/{resource_id}?since=`, `POST /workspace/{id}/log`), push notifications via `PUSH_NOTIFICATIONS_CHANNEL`.

## Core capabilities

* **Registration and authentication** — fastapi-users accounts, bearer access + refresh tokens (DB-backed), cookie/query auth for WebSockets.
* **Attribute Based Access Control (ABAC)** — workspace/group/poll permission sets, memberships, policies binding permissions to members/groups.
* **User & account management** — accounts, admin/superuser actions.
* **Organization via workspaces and groups** — nested resource trees with members and policies.
* **Survey/poll management** — create, read, update, delete polls with questions; workspace and group scoping.
* **Plugin support** — action-intercepting plugins (`timer`, `test_plugin`).

## Packaging & tooling

* CLI entry point (`unipoll-api run|setup|get-openapi`) — see issue [#85](https://github.com/csed-ucm/psephos/issues/85).
* Swagger UI + ReDoc per API version; Postman collection.
* Config via `.env` / environment (`config.py`; `MONGODB_URL`, `REDIS_HOST`, `REDIS_PORT`, `SECRETE_KEY`, `ORIGINS`, `HOST`, `PORT`, `PLUGINS`).

## Status

Core features ship in releases ≤ v0.12.2; the July 2025 burst (v2, WebSockets,
streams, plugins) is on `main` but unreleased. See [Roadmap](roadmap.md) for
open work.
