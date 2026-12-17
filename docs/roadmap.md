---
title: Roadmap
---

# Roadmap

Sources: open issues (16 open today) and the unreleased July 2025 feature burst
on `main` (v2, WebSockets, streams, plugin manager — merged in PRs #90–#95,
**no release yet**).

## Phase 0 — Catch-up release

- [ ] Release the 2025 feature burst (v2 REST, WebSockets, streams, plugins) as v0.13+ with changelog.
- [ ] Add tests for API v2 — [#83](https://github.com/csed-ucm/psephos/issues/83)

## Phase 1 — API contract hardening

- [ ] Decide API versioning policy (v1/v2 coexistence, deprecation path) — [#79](https://github.com/csed-ucm/psephos/issues/79) · [ADR proposal #96](https://github.com/csed-ucm/psephos/discussions/96)
- [ ] Update API v1 to parity with v2 — [#82](https://github.com/csed-ucm/psephos/issues/82)
- [ ] Fix account request schema — [#89](https://github.com/csed-ucm/psephos/issues/89)
- [ ] Beanie BackLink multiple-type support fix — [#75](https://github.com/csed-ucm/psephos/issues/75)

## Phase 2 — Auth & scalability

- [ ] OAuth2 authorization (machine-to-machine) — [#7](https://github.com/csed-ucm/psephos/issues/7)
- [ ] Client ID / Client Secret — [#84](https://github.com/csed-ucm/psephos/issues/84)
- [ ] Redis for access tokens and permissions — [#81](https://github.com/csed-ucm/psephos/issues/81) · [ADR proposal #97](https://github.com/csed-ucm/psephos/discussions/97)
- [ ] Async database sync/refresh — [#33](https://github.com/csed-ucm/psephos/issues/33)

## Phase 3 — Real-time & observability

- [ ] WebSocket vs HTTP streams decision — [ADR proposal #98](https://github.com/csed-ucm/psephos/discussions/98)
- [ ] Prometheus and Grafana support — [#86](https://github.com/csed-ucm/psephos/issues/86)

## Phase 4 — DX & features

- [ ] CLI entry points (run/setup/get-openapi cleanups) — [#85](https://github.com/csed-ucm/psephos/issues/85)
- [ ] Plugin manager work — [#87](https://github.com/csed-ucm/psephos/issues/87)
- [ ] Default workspace per account — [#51](https://github.com/csed-ucm/psephos/issues/51)
- [ ] Bulk import students from CSV — [#31](https://github.com/csed-ucm/psephos/issues/31)

## Non-goals (until ADR/repo owner decides)

* Renaming the package (`unipoll-api`) or Docker image (`unipoll/api`) — the repo
  is now `csed-ucm/psephos`, but distribution names are unchanged.
* Migrating the wiki docs into `docs/` (wiki remains the expanded docs source).
