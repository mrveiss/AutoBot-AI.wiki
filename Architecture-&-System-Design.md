# Architecture & System Design

## High-Level Overview

AutoBot is a microservices-based platform where a Vue.js frontend communicates with a FastAPI backend. The backend orchestrates AI inference, vector search, relational data, caching, fleet operations, and browser automation as separate concerns.

```mermaid
graph TB
    User["User (Browser)"]
    Frontend["Frontend (Vue.js)"]
    Backend["Backend (FastAPI)"]

    Redis["Redis (Cache/Queue)"]
    PostgreSQL["PostgreSQL (Data)"]
    ChromaDB["ChromaDB (Vectors)"]

    SLM["Small LLM (Ollama)"]

    Ansible["Ansible (Fleet Ops)"]
    Browser["Browser Automation (Chromium)"]

    User -->|HTTP/WebSocket| Frontend
    Frontend -->|REST API| Backend

    Backend -->|Read/Write| Redis
    Backend -->|Query| PostgreSQL
    Backend -->|Vector Search| ChromaDB
    Backend -->|Inference| SLM

    Backend -->|Execute Playbooks| Ansible
    Backend -->|Control| Browser
```

---

## Components

### Frontend (`autobot-frontend`)
- **Framework:** Vue.js 3 with Composition API
- **Build:** Vite
- **UI:** Custom component library, xterm.js for terminal views
- **Served by:** nginx (also handles TLS termination and reverse proxy)
- **Communicates with:** Backend via REST and WebSocket

### Backend (`autobot-backend`)
- **Framework:** FastAPI (Python)
- **Async:** Full async/await with asyncio
- **Auth:** JWT tokens + RBAC middleware
- **Key modules:**
  - `api/` — REST route handlers
  - `agents/` — AI agent loop and orchestration
  - `agent_loop/` — Multi-turn conversation management
  - `advanced_rag_optimizer.py` — RAG retrieval and reranking

### Database (`autobot-database`)
- **Engine:** PostgreSQL
- **Stores:** Users, sessions, fleet inventory, knowledge base metadata, workflow definitions, audit logs

### Redis
- **Role:** Task queue (Celery/background jobs) + caching layer
- **Used for:** Chat session state, async job results, rate limiting

### ChromaDB
- **Role:** Vector database for RAG (Retrieval Augmented Generation)
- **Stores:** Embeddings for knowledge base documents, code, runbooks
- **Used for:** Semantic search across all indexed content

### Ollama (Small LLM)
- **Role:** Local AI inference
- **Runs:** Open-source models (Llama, Mistral, etc.) entirely on your hardware
- **No external API calls** — all inference stays local

### Ansible (`autobot-infrastructure`)
- **Role:** Fleet operations engine
- **Executes:** Playbooks for multi-server deployments, updates, configuration management
- **Driven by:** Backend API commands triggered from chat or workflows

### Browser Worker (`autobot-browser-worker`)
- **Role:** Browser automation via Chromium
- **Used for:** Web scraping, screenshot capture, vision-based infrastructure troubleshooting

---

## Data Flows

### Chat Request Flow

```
User types message
    → Frontend (WebSocket)
    → Backend: agent_loop receives message
    → Backend: RAG query to ChromaDB (if knowledge base attached)
    → Backend: context assembled (history + retrieved docs)
    → Ollama: inference request
    → Backend: streams response tokens back
    → Frontend: renders streaming response to user
```

### Knowledge Base Indexing Flow

```
User uploads document
    → Backend: file received, stored in PostgreSQL (metadata)
    → Backend: document chunked and embedded
    → ChromaDB: embeddings stored
    → Available for RAG queries immediately
```

### Fleet Operation Flow

```
User issues fleet command in chat
    → Backend: intent parsed by agent
    → Backend: Ansible playbook selected or generated
    → Ansible: executes against target nodes
    → Backend: captures stdout/stderr, updates job status
    → Frontend: shows real-time progress
    → PostgreSQL: audit log written
```

---

## Tech Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | Vue.js 3, Vite, nginx |
| Backend | FastAPI, Python 3.11+, asyncio |
| Relational DB | PostgreSQL 15+ |
| Cache / Queue | Redis 7+ |
| Vector DB | ChromaDB |
| AI Inference | Ollama (local models) |
| Fleet Ops | Ansible |
| Browser | Chromium (headless) |
| Containers | Docker Compose |
| Infrastructure | Ansible (deployment) |

---

## Security Model

- All inter-service traffic stays on the internal Docker network
- Only ports 80/443 are exposed externally
- JWT-based authentication with configurable expiry
- RBAC middleware on all backend routes
- No data leaves the host — inference, storage, and search are all local

---

## Scalability

For larger deployments:
- Backend can run multiple replicas behind a load balancer
- Redis handles distributed task queuing
- PostgreSQL supports read replicas for analytics workloads
- ChromaDB can be replaced with a managed vector DB for very large corpora

See [[Deployment Guide]] for production topology examples.
