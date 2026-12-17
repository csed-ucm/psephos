---
title: Infrastructure
---

# Infrastructure

Where Psephos runs and how it is packaged and delivered.

## Containerization

* **Dockerfile**: multi-stage build — builds the sdist from `pyproject.toml` (Python 3.11-alpine), installs it, and runs `unipoll-api run`.
* **docker-compose.yaml**: `mongodb` (mongo:latest, root/changeme — dev only) + `api` (build ., port `80:8000`, `MONGODB_URL` env). Redis is expected at `localhost:6379` for pub/sub.

## Deployment (production)

The deployed instance is **<https://api.unipoll.cc/>**:

* Swagger UI: <https://api.unipoll.cc/docs> (default v2) and `/v1/docs`, `/v2/docs`
* ReDoc: <https://api.unipoll.cc/redoc>
* Per-version OpenAPI: `/v1/openapi.json`, `/v2/openapi.json`

Deployment details (env vars, host config): see the
[wiki Deployment](https://github.com/csed-ucm/psephos/wiki/Deployment) and
[Configuration](https://github.com/csed-ucm/psephos/wiki/Configuration) pages.

## Distribution channels

| Channel | Name | Link |
|---|---|---|
| PyPI | `unipoll-api` | <https://pypi.org/project/unipoll-api/> |
| Docker Hub | `unipoll/api` | <https://hub.docker.com/repository/docker/unipoll/api/tags> |
| GitHub releases | `csed-ucm/psephos` | <https://github.com/csed-ucm/psephos/releases> |
| Postman collection | community docs | <https://documenter.getpostman.com/view/19614303/2s9YR6ZDRA> |

## CI/CD (GitHub Actions)

* `.github/workflows/tests.yaml` — tox test matrix.
* `.github/workflows/release.yaml` — python-semantic-release on `workflow_dispatch` (build → GitHub release; PyPI upload disabled).
* `.github/workflows/labeler.yaml` — auto-labeler; `postman.yaml` — Postman collection sync.
* `.github/workflows/docs.yaml` — dispatches an `update_submodules` event to docs consumers when the wiki/changelog changes.
* `.github/workflows/update_changelog.yaml` — regenerates `CHANGELOG.md` after releases.

## Observability

No Prometheus/Grafana or metrics exporter today — see
issue [#86](https://github.com/csed-ucm/psephos/issues/86) and the real-time
observability ADR proposal (Docs → [ADRs](adr/index.md)).
