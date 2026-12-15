---
title: ADR Index
---

# Architecture Decision Records

Psephos follows the CSED **MADR** convention: decisions are **proposed and
accepted in GitHub Discussions** (category *ADRs*), then materialized by
`scripts/adr-sync.py` into `docs/adr/NNNN-slug.md`.

There are **no accepted ADRs yet** — see the proposed topics below (each links
to its proposal Discussion once created).

## Index

| Number | Status | Title | Discussion |
|---|---|---|---|
| — | `proposed` | API versioning — v1/v2 coexistence & deprecation path | *(proposal being drafted)* |
| — | `proposed` | Auth model — OAuth2 client-credentials migration vs ABAC + Redis sessions | *(links #7, #84)* |
| — | `proposed` | Real-time layer — WebSocket vs HTTP streams + observability | *(links #86)* |

## How to add a decision

1. **Propose:** open a Discussion in the **ADRs** category using the MADR template
   ([`kb/templates/adr-template.md`](https://github.com/csed-ucm/kb/blob/main/templates/adr-template.md)).
2. **Discuss/refine** the proposal (comments, reactions; labels: `proposed` → `accepted` / `rejected` / `superseded`).
3. **Accept:** label it `accepted`.
4. **Materialize:** run `scripts/adr-sync.py pull` to write `docs/adr/NNNN-slug.md`
   and regenerate this index, then commit.

> **Note:** `docs/adr/` is generated content — never hand-edit ADR files.
