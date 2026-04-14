# Troubleshooting Guide

## Quick Diagnostics

Before diving into specific issues, run these commands to get an overview:

```bash
# Check all service statuses
docker compose ps

# Check service health endpoint
curl http://localhost/api/v1/health

# View recent logs for all services
docker compose logs --tail=50

# View logs for a specific service
docker compose logs -f autobot-backend
docker compose logs -f autobot-frontend
docker compose logs -f autobot-database
```

---

## Startup Issues

### Services Won't Start

**Symptom:** `docker compose up -d` exits immediately or services show as `Exited`.

```bash
# Check which containers failed
docker compose ps -a

# See why a specific container failed
docker compose logs autobot-backend
```

**Common causes:**
- `.env` file is missing → `cp .env.example .env`
- Port 80 already in use → `sudo lsof -i :80` then stop conflicting process
- Insufficient disk space → `df -h` — need at least 20 GB free
- Docker not running → `sudo systemctl start docker`

---

### Database Connection Error

**Symptom:** Backend logs show `could not connect to server` or `connection refused`.

```bash
# Check if database is running
docker compose ps autobot-database

# Check database logs
docker compose logs autobot-database

# Manually test connection
docker compose exec autobot-backend python -c "import psycopg2; print('ok')"
```

**Fixes:**
- Database takes 15–30 seconds to initialize on first run — wait and retry
- Wrong `POSTGRES_PASSWORD` in `.env` — ensure it matches in all related vars
- Data volume corrupt: `docker compose down -v && docker compose up -d` (**WARNING: deletes all data**)

---

### Ollama / LLM Not Available

**Symptom:** Chat responses fail with "model not found" or "connection refused" to Ollama.

```bash
# Check Ollama is running
docker compose ps autobot-ai-stack

# List available models
docker compose exec autobot-ai-stack ollama list

# Pull the default model
docker compose exec autobot-ai-stack ollama pull llama3
```

**Note:** The first startup pulls the model (~4 GB for llama3). This can take several minutes on a slow connection. Check progress:
```bash
docker compose logs -f autobot-ai-stack
```

---

### Port 80 Already in Use

**Symptom:** nginx fails to start, logs show `bind() to 0.0.0.0:80 failed`.

```bash
# Find what's using port 80
sudo lsof -i :80
sudo ss -tlnp | grep :80

# Stop Apache if it's running
sudo systemctl stop apache2

# Or change AutoBot's port in docker-compose.yml:
# ports:
#   - "8080:80"   # Map to 8080 instead
```

---

## Chat Issues

### Chat Not Responding

**Symptom:** Messages send but no response appears, or spinner never stops.

1. Check the browser console for WebSocket errors (F12 → Console)
2. Check backend logs:
   ```bash
   docker compose logs -f autobot-backend | grep ERROR
   ```
3. Verify Ollama is healthy:
   ```bash
   curl http://localhost:11434/api/tags
   ```

**Common causes:**
- Model not pulled — pull it: `docker compose exec autobot-ai-stack ollama pull llama3`
- GPU out of memory — try a smaller model (`mistral` instead of `llama3:70b`)
- Backend OOM — check `docker stats`, increase memory limit in `docker-compose.yml`

---

### Slow Responses

**Symptom:** Responses are very slow (>30 seconds per token).

- Running on CPU only — add a GPU or use a smaller model
- Model too large for available RAM — switch to `llama3` (8B) instead of 70B variant
- System is overloaded — check `docker stats` and host CPU/memory usage

Recommended models by hardware:

| Hardware | Recommended Model |
|----------|------------------|
| 8 GB RAM, no GPU | `mistral` (7B) |
| 16 GB RAM, no GPU | `llama3` (8B) |
| 16 GB RAM + GPU 8 GB | `llama3` (8B) fast |
| 32 GB RAM + GPU 16 GB | `llama3:70b` |

---

### Knowledge Base Not Being Used

**Symptom:** Chat ignores attached knowledge base and gives generic answers.

1. Confirm the KB is selected in the chat toolbar (KB icon should be highlighted)
2. Verify documents are indexed:
   ```bash
   curl -H "Authorization: Bearer $TOKEN" http://localhost/api/v1/knowledge-bases
   ```
3. Check ChromaDB is healthy:
   ```bash
   docker compose logs chromadb
   curl http://localhost:8001/api/v1/heartbeat
   ```
4. Re-index documents: delete and re-upload from the Knowledge Base UI

---

## Fleet Management Issues

### Node Shows as Offline

**Symptom:** A fleet node shows "offline" in the dashboard even though it's running.

```bash
# Test SSH from the AutoBot container
docker compose exec autobot-backend ssh -i /etc/autobot/ssh/id_rsa autobot@NODE_IP "echo ok"
```

**Fixes:**
- AutoBot SSH key not authorized on node — add `~/.ssh/authorized_keys` on the node
- Firewall blocking SSH — ensure port 22 is open from AutoBot host to node
- Wrong SSH user in node config — update via Fleet → Edit Node
- Node IP changed — update the hostname/IP in Fleet settings

---

### Playbook Execution Fails

**Symptom:** Fleet job shows as failed, no changes applied to nodes.

```bash
# View full job output
curl -H "Authorization: Bearer $TOKEN" http://localhost/api/v1/fleet/jobs/JOB_ID
```

**Common causes:**
- SSH timeout (slow network) — increase `ANSIBLE_TIMEOUT` in `.env`
- Sudo not configured on node — ensure `autobot` user has passwordless sudo, or adjust playbook
- Ansible not installed in container — check `docker compose logs autobot-backend | grep ansible`

---

## Backend / API Issues

### 401 Unauthorized

```bash
# Get a fresh token
curl -X POST http://localhost/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "your-password"}'
```

Token expiry is controlled by `JWT_EXPIRY_HOURS` in `.env` (default: 24 hours).

---

### 500 Internal Server Error

```bash
# Check backend logs for the traceback
docker compose logs autobot-backend | grep -A 20 "ERROR\|Traceback"
```

Most 500 errors are logged with a full Python traceback. The error message will point to the root cause.

---

## Performance Issues

### High Memory Usage

```bash
# Check memory usage per service
docker stats --no-stream
```

- **Ollama** is the largest consumer — reduce model size or add `--memory` limit in compose
- **ChromaDB** grows with more indexed documents — this is expected
- **Backend** leaking memory — restart: `docker compose restart autobot-backend`

### Disk Space Full

```bash
# Check disk usage
df -h

# Check Docker volumes
docker system df

# Clean unused Docker images (safe to run)
docker image prune -f

# Check AutoBot upload directory
du -sh /var/lib/docker/volumes/autobot_uploads_data
```

---

## Logs Reference

| Service | How to View |
|---------|------------|
| Backend | `docker compose logs -f autobot-backend` |
| Frontend (nginx) | `docker compose logs -f autobot-frontend` |
| Database | `docker compose logs -f autobot-database` |
| Ollama | `docker compose logs -f autobot-ai-stack` |
| ChromaDB | `docker compose logs -f chromadb` |
| All at once | `docker compose logs -f` |

For native installs:
```bash
sudo journalctl -u autobot-backend -f
sudo tail -f /var/log/nginx/error.log
```

---

## Getting Help

If you can't resolve an issue with this guide:

1. **Search existing issues:** [github.com/mrveiss/AutoBot-AI/issues](https://github.com/mrveiss/AutoBot-AI/issues)
2. **Ask in Discussions:** [github.com/mrveiss/AutoBot-AI/discussions](https://github.com/mrveiss/AutoBot-AI/discussions)
3. **Open a new issue** — include:
   - Output of `docker compose ps`
   - Relevant log lines from `docker compose logs`
   - Your OS, Docker version, and hardware specs
   - Steps to reproduce the issue
