---
title: Use Cases
---

# Use Cases

Concrete scenario flows. Endpoint details: the
[wiki API Reference](https://github.com/csed-ucm/psephos/wiki/API-Reference)
and live OpenAPI (<https://api.unipoll.cc/docs>).

## UC-1: Researcher creates a workspace and a poll

**Main flow**

1. Researcher registers/logs in → receives `access_token`/`refresh_token`.
2. `POST /workspaces` → workspace created.
3. `POST /polls` (workspace context) → poll created with questions.
4. `GET /polls/{id}` returns the poll to clients.

**Alternates**

1. Unauthenticated call → 401.
2. User not a member/without `create_polls` permission → `UserNotAuthorized` (ABAC, see [Architecture](architecture.md)).

## UC-2: Instructor adds students and controls permissions

**Main flow**

1. Instructor creates a course `Group` (`POST /groups`).
2. Members are added to the workspace/group (`/members` v2), optionally with a `Policy`.
3. A policy grants/prescribes permissions per member or group (e.g. `get_poll` only).
4. Students authenticate and can only access permitted polls.

**Alternates**

1. Member added to a non-existent resource → `ResourceNotFound`.
2. Policy references an unknown holder → validation error (`Policy` exceptions).

## UC-3: Live updates with WebSockets and streams

**WebSocket flow**

1. Client connects to `/ws` (cookie or `token` query).
2. Server sends welcome; client sends `{action: ..., data: {...}}`.
3. `WebSocketManager` dispatches to the matching action handler; JSON result (or `{'error': ...}`) returned.

**SSE/stream flow**

1. An action publishes `{recipient_id, timestamp, message}` to Redis `PUSH_NOTIFICATIONS_CHANNEL`.
2. `listen_to_channel` filters by user; `EventSourceResponse` streams events.
3. Event history persisted as `Event` documents; `GET /updates/{resource_id}?since=<iso>` replays them.

**Alternates**

1. Redis offline → publisher logs a connection error; consumers degrade gracefully.
2. Client disconnects → `asyncio.CancelledError` cleanly closes the generator.

## UC-4: Client developers consume the API

1. Developer reads `/v{1,2}/openapi.json` or Postman collection.
2. Generated client calls the default (v2) endpoints; older apps keep calling `/v1/...`.
3. Breaking evolution lands in v2; v1 stays stable until the deprecation path is decided (see [versioning ADR proposal](../#adrs)).
