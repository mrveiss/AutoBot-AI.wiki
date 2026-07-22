# API Documentation

The AutoBot backend exposes a REST API at `http://localhost/api/v1` (proxied through nginx). All endpoints require a valid JWT token except `/auth/login` and `/health`.

AutoBot is **multi-user** with role-based access control (RBAC). Any provisioned user can authenticate; the caller's role determines which endpoints are permitted, and calls outside a user's role return `403`. The `admin` account in the examples below is just the first seeded user — it is not the only user.

---

## Authentication

### Login

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "your-password"
}
```

**Response:**
```json
{
  "access_token": "eyJ...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

### Using the Token

Include the token in all subsequent requests:

```http
Authorization: Bearer eyJ...
```

### Refresh Token

```http
POST /api/v1/auth/refresh
Authorization: Bearer eyJ...
```

---

## Health & Status

### Health Check

```http
GET /api/v1/health
```

```json
{
  "status": "ok",
  "services": {
    "database": "ok",
    "redis": "ok",
    "chromadb": "ok",
    "ollama": "ok"
  }
}
```

---

## Chat

### Send Message

```http
POST /api/v1/chat/message
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "session_id": "abc123",
  "message": "How many servers are in the fleet?",
  "knowledge_base_id": "kb-prod-runbooks"  // optional
}
```

**Response (streaming):**
The response is streamed as newline-delimited JSON:
```
data: {"token": "There"}
data: {"token": " are"}
data: {"token": " 12"}
data: {"token": " servers"}
data: {"done": true, "usage": {"prompt_tokens": 120, "completion_tokens": 48}}
```

### Create Session

```http
POST /api/v1/chat/sessions
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "name": "Fleet Review - April",
  "model": "llama3"  // optional, uses default if omitted
}
```

### List Sessions

```http
GET /api/v1/chat/sessions
Authorization: Bearer eyJ...
```

### Get Session History

```http
GET /api/v1/chat/sessions/{session_id}/messages
Authorization: Bearer eyJ...
```

---

## Knowledge Bases

### List Knowledge Bases

```http
GET /api/v1/knowledge-bases
Authorization: Bearer eyJ...
```

```json
{
  "items": [
    {
      "id": "kb-prod-runbooks",
      "name": "Production Runbooks",
      "document_count": 42,
      "created_at": "2026-01-15T10:00:00Z"
    }
  ]
}
```

### Create Knowledge Base

```http
POST /api/v1/knowledge-bases
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "name": "Production Runbooks",
  "description": "Runbooks and SOPs for production infrastructure"
}
```

### Upload Document

```http
POST /api/v1/knowledge-bases/{kb_id}/documents
Authorization: Bearer eyJ...
Content-Type: multipart/form-data

file=@runbook.pdf
```

### Search Knowledge Base

```http
POST /api/v1/knowledge-bases/{kb_id}/search
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "query": "how to restart the auth service",
  "limit": 5
}
```

---

## Fleet Management

### List Nodes

```http
GET /api/v1/fleet/nodes
Authorization: Bearer eyJ...
```

```json
{
  "nodes": [
    {
      "id": "node-001",
      "hostname": "app-server-01.internal",
      "status": "online",
      "os": "Ubuntu 22.04",
      "cpu_cores": 8,
      "ram_gb": 32,
      "last_seen": "2026-04-14T08:00:00Z"
    }
  ]
}
```

### Add Node

```http
POST /api/v1/fleet/nodes
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "hostname": "app-server-02.internal",
  "ssh_user": "autobot",
  "ssh_port": 22
}
```

### Run Playbook

```http
POST /api/v1/fleet/jobs
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "playbook": "update-packages",
  "target_nodes": ["node-001", "node-002"],
  "vars": {
    "packages": ["nginx", "curl"]
  }
}
```

**Response:**
```json
{
  "job_id": "job-xyz",
  "status": "queued",
  "created_at": "2026-04-14T08:30:00Z"
}
```

### Get Job Status

```http
GET /api/v1/fleet/jobs/{job_id}
Authorization: Bearer eyJ...
```

---

## Analytics

### Analyze Repository

```http
POST /api/v1/analytics/code
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "repo_path": "/opt/myapp",
  "analysis_type": "risk"  // "risk", "structure", "dependencies"
}
```

---

## Error Responses

All errors follow a consistent format:

```json
{
  "detail": "Human-readable error message",
  "error_code": "MACHINE_READABLE_CODE",
  "status_code": 400
}
```

| Status Code | Meaning |
|-------------|---------|
| 400 | Bad request — check request body |
| 401 | Unauthorized — missing or expired token |
| 403 | Forbidden — insufficient permissions |
| 404 | Resource not found |
| 422 | Validation error — check field formats |
| 500 | Internal server error — check backend logs |

---

## Additional Endpoints

The endpoints above cover the core surface. The API also exposes routes for the platform's newer capabilities, including:

- **User management & RBAC** — creating users and managing roles/permissions
- **LLM gateway / providers** — configuring inference providers (local Ollama and external providers such as `claude_api`, `openrouter`) and routing/fallback
- **Workflows** — creating and running visual workflows
- **Approval interrupts** — approving or rejecting paused, human-in-the-loop runs
- **Voice** and **browser automation** sessions
- **Modules** — AutoBot LLC, Transcriber, and Codebase Analytics (WIP)

Exact paths and request/response schemas for these vary by build. Use the interactive Swagger UI / OpenAPI spec below as the authoritative, always-current reference rather than hard-coding paths from this page.

## Interactive API Docs

AutoBot ships with built-in Swagger UI and ReDoc:

- **Swagger UI:** `http://localhost/api/docs`
- **ReDoc:** `http://localhost/api/redoc`
- **OpenAPI spec:** `http://localhost/api/openapi.json`
