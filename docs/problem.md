---
title: Problem
---

# Problem

## Who has the problem

Academic researchers, instructors, and student project teams who need to
collect structured survey/polling data — and client developers who need a
simple backend to build those experiences on (from quick polls to longitudinal
research studies).

## Why existing tools fall short

* **Commercial survey platforms** are closed, opaque, and not designed for
  research-grade access control, extensibility, or self-hosting on institutional
  infrastructure.
* **Ad-hoc backends** (per-course Flask/Node apps) duplicate storage,
  authentication, permission logic, and poll/question schemas on every project.
* **Open-source polling apps** typically target one product shape (chat poll,
  one-page form) — not a reusable API with groups, workspaces, fine-grained
  permissions, and real-time updates that client apps can build upon.

## What Psephos is

A single, open, self-hostable backend ("pebble" = the stone used to vote) that
owns the data and logic for surveys/polls and exposes it as a clean REST/WebSocket
API:

* RESTful by design — easy for client applications to consume and extend.
* Attribute-based access control — per-resource permissions (workspace, group,
  poll) instead of global roles.
* Real-time (WebSockets + event streams) so clients stay current without polling.
* Plugin hooks so the engine can be extended without forking.

## Constraints and context

* Academic environment: **no student/personal data may leak** — permissions and
  token handling are correctness-critical (see
  [Copilot instructions](../.github/copilot-instructions.md)).
* Container-friendly (Docker) and self-hostable; currently deployed at
  `api.unipoll.cc` as reference infrastructure.
* Maintenance mode: the core is stable, but the 2025 v2/WebSocket/streams burst
  is merged without a release — future work is tracked in
  [Roadmap](roadmap.md).
