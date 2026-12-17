---
title: Psephos
short_description: Open-source survey and polling backend for academic research and data collection.
status: maintenance (last feature burst 2025-07-29; latest release v0.12.2)
stack: FastAPI, Uvicorn, MongoDB/Beanie, Redis, ABAC, REST v1+v2, WebSockets
links:
  - name: Docs site
    url: https://csed-ucm.github.io/psephos/
  - name: Repository
    url: https://github.com/csed-ucm/psephos
  - name: Wiki
    url: https://github.com/csed-ucm/psephos/wiki
  - name: Live API
    url: https://api.unipoll.cc/
tags: [fastapi, mongodb, beanie, redis, survey, polling, abac, websockets]
---

# Psephos

**Psephos** (Greek for *pebble* — the Ancient Greeks cast pebbles to vote) is an
open-source backend for building survey and polling applications in academic
environments. It stores and manages all data and logic and exposes it through a
RESTful API (HTTP or WebSockets) designed to be simple, extensible, and easy to
maintain.

> The **main docs live in the project wiki** today (usage + development
> documentation). This docs site is the slim front door: architecture,
> infrastructure, and decision records, plus pointers into the wiki.

## Status

* **Maintenance mode** — stable v1/v2 REST core, latest release `v0.12.2` (2023-12).
* **2025 feature burst** landed on `main` (2025-07-29): API v2, WebSockets,
  event streams, plugin manager — merged but **not yet released**.
* Project idle since; 16 open issues (see [roadmap](roadmap.md)).

## Project docs

The wiki holds the expanded documentation:

* **Usage:** [API Overview](https://github.com/csed-ucm/psephos/wiki/API-Overview) ·
  [Quick Start](https://github.com/csed-ucm/psephos/wiki/Quick-Start-Guide) ·
  [Authentication](https://github.com/csed-ucm/psephos/wiki/Authentication) ·
  [Permission System](https://github.com/csed-ucm/psephos/wiki/Permission-System) ·
  [Configuration](https://github.com/csed-ucm/psephos/wiki/Configuration) ·
  [Deployment](https://github.com/csed-ucm/psephos/wiki/Deployment) ·
  [API Reference](https://github.com/csed-ucm/psephos/wiki/API-Reference) ·
  [OpenAPI](https://github.com/csed-ucm/psephos/wiki/OpenAPI-Documentation)
* **Development:** [Dev Quick Start](https://github.com/csed-ucm/psephos/wiki/Development-Quick-Start) ·
  [Project Structure](https://github.com/csed-ucm/psephos/wiki/Project-Structure) ·
  [Libraries and Dependencies](https://github.com/csed-ucm/psephos/wiki/Libraries-and-Dependencies) ·
  [Testing](https://github.com/csed-ucm/psephos/wiki/Testing) ·
  [Release Process](https://github.com/csed-ucm/psephos/wiki/Release-Process)
* **Changelog:** [`CHANGELOG.md`](../CHANGELOG.md) (full history in the repo)
  · [wiki changelog](https://github.com/csed-ucm/psephos/wiki/CHANGELOG)

## Links

* Live API: <https://api.unipoll.cc/> — Swagger `/docs`, ReDoc `/redoc`
* Packages: PyPI [`unipoll-api`](https://pypi.org/project/unipoll-api/) · Docker Hub [`unipoll/api`](https://hub.docker.com/repository/docker/unipoll/api/tags)
* Discussions (ADRs are proposed/accepted here): <https://github.com/csed-ucm/psephos/discussions>
* [Architecture](architecture.md) · [Infrastructure](infrastructure.md) ·
  [Features](features.md) · [Roadmap](roadmap.md) · [ADRs](adr/index.md)
