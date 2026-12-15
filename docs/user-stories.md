---
title: User Stories
---

# User Stories

Epics → stories, mapped to capabilities in [Features](features.md).

## Epic: Researchers run surveys

* **As a** researcher, **I want** to create a survey with questions quickly, **so that** I can start collecting responses this week.
* **As a** researcher, **I want** to organize surveys into workspaces by study, **so that** permissions and data stay scoped per study.
* **As a** researcher, **I want** teammates to access a workspace, **so that** we can collaborate without sharing accounts.

## Epic: Instructors manage course polls

* **As an** instructor, **I want** a group per course section, **so that** I can reuse poll templates and manage members.
* **As an** instructor, **I want** fine-grained permissions per course (e.g. only I delete polls), **so that** students can participate but not tamper.
* **As an** instructor, **I want** real-time updates when students submit, **so that** class discussion can use live results.

## Epic: Developers build clients

* **As a** client developer, **I want** a clean REST API with OpenAPI docs, **so that** I can generate a typed client (Swagger/ReDoc, Postman collection).
* **As a** client developer, **I want** stable v1 while v2 evolves, **so that** existing apps don't break (see [versioning ADR proposal](../#adrs)).
* **As a** client developer, **I want** WebSocket and SSE streams, **so that** I can build live dashboards.
* **As a** client developer, **I want** machine-to-machine auth (OAuth2 client credentials), **so that** services can talk to the API — issue [#7](https://github.com/csed-ucm/psephos/issues/7), [#84](https://github.com/csed-ucm/psephos/issues/84).

## Epic: Admins operate the service

* **As an** operator, **I want** containerized deployment (Docker/compose), **so that** I can self-host on institutional infrastructure.
* **As an** operator, **I want** CLI entry points, **so that** I can run/setup/export OpenAPI from a CLI — issue [#85](https://github.com/csed-ucm/psephos/issues/85).
* **As an** operator, **I want** metrics in Prometheus/Grafana, **so that** I can monitor the service — issue [#86](https://github.com/csed-ucm/psephos/issues/86).
* **As an** operator, **I want** to import students from CSV in bulk, **so that** onboarding courses is fast — issue [#31](https://github.com/csed-ucm/psephos/issues/31).
