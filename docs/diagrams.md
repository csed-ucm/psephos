---
title: Diagrams
---

# Diagrams

Mermaid sources (kept in this docs tree, rendered by the docs site).

## Context diagram

```mermaid
flowchart LR
    subgraph Users
        R[Researcher]
        I[Instructor]
        S[Student]
        D[Client developer]
    end
    subgraph Apps
        WEB[Web app]
        MOB[Mobile app]
        DASH[Live dashboard]
    end
    Users --> Apps
    Apps -->|HTTP REST / WS| API[Psephos API\napi.unipoll.cc]
    API --> MONGO[(MongoDB)]
    API --> REDIS[(Redis)]
    API --> PYPI[(PyPI unipoll-api)]
    API --> DH[(Docker Hub unipoll/api)]
```

## Container diagram

```mermaid
flowchart TB
    subgraph Docker Compose
        subgraph API["api container (python:3.11-alpine)"]
            UV[Uvicorn: FastAPI app]
            PM[Plugin manager]
        end
        subgraph DB["mongodb container"]
            MONGO[(MongoDB)]
        end
    end
    REDIS[Redis: pub/sub] -. optional .- API
    CLI[unipoll-api CLI] --> UV
    UV --> MONGO
```

## Sequence: permission check (ABAC)

```mermaid
sequenceDiagram
    participant C as Client
    participant D as set_active_user
    participant P as actions/permissions
    participant M as MongoDB
    C->>D: token
    D->>M: resolve Account/AccessToken
    D->>M: load resource (Workspace/Group/Poll)
    D->>P: check_permissions(account, resource, action)
    P->>M: load Member + Policy
    alt permitted
        P-->>C: proceed to action
    else denied
        P-->>C: UserNotAuthorized (HTTP 403)
    end
```

## ERD (resources)

```mermaid
erDiagram
    ACCOUNT ||--o{ MEMBER : is
    WORKSPACE ||--o{ GROUP : contains
    WORKSPACE ||--o{ MEMBER : has
    GROUP ||--o{ MEMBER : has
    WORKSPACE ||--o{ POLL : has
    GROUP ||--o{ POLL : has
    POLICY ||--o{ MEMBER : grants
    POLICY ||--o{ GROUP : grants
    RESOURCE ||--o{ EVENT : emits
    ACCOUNT ||--o{ ACCESSTOKEN : owns
    ACCOUNT {
        string email
        string first_name
        string last_name
    }
    WORKSPACE {
        string name
    }
    POLL {
        string name
        list questions
    }
    POLICY {
        string holder_type
    }
    EVENT {
        string resource_id
        datetime ts
    }
```

Full data models: [`documents.py`](../src/unipoll_api/documents.py) and the
[wiki Project Structure](https://github.com/csed-ucm/psephos/wiki/Project-Structure).
