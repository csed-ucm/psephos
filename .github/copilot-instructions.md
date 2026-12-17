# Psephos — Copilot Instructions

> Psephos is the open-source survey/polling backend (FastAPI + MongoDB/Beanie + Redis, ABAC, REST v1/v2, WebSockets, plugins, streams).

## Sources of truth (read before proposing changes)

*   **Wiki:** [`wiki/Home.md`](https://github.com/csed-ucm/psephos/wiki) — main usage + development documentation today (API Overview, Quick Start, Auth, Permissions, Configuration, Deployment, API Reference, OpenAPI, Dev Quick Start, Project Structure, Libraries, Testing, Release Process, Changelog).
*   **Docs site:** [`docs/index.md`](docs/index.md) and the page set under `docs/` (rendered by Zensical at https://csed-ucm.github.io/psephos/) — slim front door: architecture, infrastructure, features, roadmap.
*   **ADRs:** [`docs/adr/index.md`](docs/adr/index.md) — MADR format; **read before proposing architecture changes**; decisions are proposed/accepted in [GitHub Discussions](https://github.com/csed-ucm/psephos/discussions) (category *ADRs*), then materialized.

## Rules

*   **ABAC permissions are correctness-critical:** every resource action goes through `check_permissions` (workspace → group → poll permission sets, member + policy resolution). Never bypass permission checks; a change that weakens `UserNotAuthorized` behavior is a security regression.
*   **v1/v2 coexist:** v2 is the default (no prefix), v1 is mounted under `/v1`. Keep both routes working — do not remove or rename v1 endpoints; versioning/deprecation policy is an open ADR topic ([#79](https://github.com/csed-ucm/psephos/issues/79)).
*   **Token store is MongoDB (Beanie `AccessToken`) — Redis is the pub/sub bus** (`PUSH_NOTIFICATIONS_CHANNEL`) for streams/push. Issue [#81](https://github.com/csed-ucm/psephos/issues/81) proposes moving tokens/permissions to Redis; until decided, keep DB tokens + Redis pub/sub as-is.
*   **No student data / personal data leaks:** never log or return tokens, secrets, or personal data; keep CORS origins and secrets out of defaults (dev-only `changeme` values must never be promoted).
*   Do **not** duplicate project info into the README — it stays thin; point to `docs/` and the wiki.
*   New ADR: create a Discussion (MADR template, status `proposed`); after acceptance, run `scripts/adr-sync.py pull`.
*   `docs/adr/` is generated content — never hand-edit ADR files; edit via the Discussion or the sync script.
*   Diagrams: Mermaid; keep sources in `docs/`.
