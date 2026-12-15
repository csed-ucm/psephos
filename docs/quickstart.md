---
title: Quick Start
---

# Quick Start

5-minute developer setup. Full walkthroughs (usage + deployment) live in the
[wiki](https://github.com/csed-ucm/psephos/wiki/Home).

## Prerequisites

* Python >= 3.11
* MongoDB (local, or via Docker)
* Redis (for pub/sub push notifications; optional for basic REST usage)

## Install

```sh
git clone https://github.com/csed-ucm/psephos.git
cd psephos
python -m venv .venv && source .venv/bin/activate
pip install -e .
```

## Configure

Create `.env` (defaults in `src/unipoll_api/config.py`):

```env
MONGODB_URL=mongodb://localhost:27017
REDIS_HOST=localhost
REDIS_PORT=6379
SECRETE_KEY=change-me
```

## Run

```sh
unipoll-api run
# or
python main.py
```

API listens on `http://localhost:9000` by default.

## First success

```sh
curl http://localhost:9000/docs
```

Swagger UI (per-version docs under `/docs`, `/v1/docs`, `/v2/docs`).

## Tests

```sh
pip install -e ".[dev]"
pytest
```

## Docker

```sh
docker compose up --build
```

See [Infrastructure](infrastructure.md) and the
[wiki Deployment](https://github.com/csed-ucm/psephos/wiki/Deployment) page.
