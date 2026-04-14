# Getting Started & Installation

## Deployment Options

| Method | Best For |
|--------|----------|
| **Docker Compose** | Quick start, single-node, most users |
| **Native Installer** | Production bare-metal, full control |
| **Development Mode** | Contributing to AutoBot |

---

## Docker Compose (Recommended)

### Prerequisites

- Docker 24.0+
- Docker Compose v2
- 8 GB RAM minimum
- 20 GB free disk

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/mrveiss/AutoBot-AI.git
cd AutoBot-AI

# 2. Copy and configure environment
cp .env.example .env
# Edit .env to set your preferences (optional for quickstart)

# 3. Start all services
docker compose up -d

# 4. Check services are healthy
docker compose ps

# 5. Open the dashboard
# Visit http://localhost in your browser
```

Default credentials are printed in the terminal on first run. Change them in `.env` before going to production.

### Stopping & Starting

```bash
# Stop
docker compose down

# Start again (preserves data)
docker compose up -d

# Restart a specific service
docker compose restart autobot-backend

# View logs
docker compose logs -f autobot-backend
```

### Updating

```bash
git pull
docker compose pull
docker compose up -d
```

---

## Native Installer

The installer script (`install.sh`) performs a Virtualmin-style deployment onto a blank Debian/Ubuntu host. It installs all dependencies, configures services, and leaves AutoBot running under systemd.

### System Requirements

| Requirement | Minimum |
|-------------|---------|
| OS | Debian 11+ / Ubuntu 22.04+ |
| RAM | 4 GB |
| Disk | 20 GB free |
| Access | Root or sudo |
| Network | Internet access for downloads |

### One-Line Install

```bash
curl -fsSL https://raw.githubusercontent.com/mrveiss/AutoBot-AI/main/install.sh | sudo bash
```

### Or Clone First

```bash
git clone https://github.com/mrveiss/AutoBot-AI.git
cd AutoBot-AI
sudo ./install.sh
```

### Installer Phases

| Phase | Description |
|-------|-------------|
| 1/6 Pre-flight | Checks OS, disk, memory, internet, existing installs |
| 2/6 System Setup | Installs system packages, creates `autobot` user, sets up directories |
| 3/6 Code Deployment | Clones repo to `/opt/autobot/code_source`, creates Python venv |
| 4/6 Ansible Deployment | Runs `deploy-slm-manager.yml` (PostgreSQL, backend, nginx, monitoring) |
| 5/6 Service Verification | Waits for backend health (up to 2 minutes) |
| 6/6 Finalize | Writes install marker, prints access URL and credentials |

### Installer Options

```bash
sudo ./install.sh              # Interactive install
sudo ./install.sh --unattended # Skip all prompts (CI/automation)
sudo ./install.sh --reinstall  # Re-run on already-installed system
sudo ./install.sh --help       # Show help
```

Logs: `/var/log/autobot/install-<timestamp>.log`

---

## Development Mode

For contributors who want to run a hot-reloading dev environment:

```bash
git clone https://github.com/mrveiss/AutoBot-AI.git
cd AutoBot-AI
cp .env.example .env

# Start dev stack (hot reload enabled)
docker compose -f docker-compose.dev.yml up -d
```

The dev compose file mounts source directories for live reloading. See [[Development Guide]] for full contributor setup.

---

## Services & Ports

| Service | Role | Default Port |
|---------|------|-------------|
| autobot-frontend | Vue.js UI + nginx | 80, 443 |
| autobot-backend | FastAPI application | 8000 (internal) |
| autobot-database | PostgreSQL | 5432 (internal) |
| Redis | Cache / task queue | 6379 (internal) |
| ChromaDB | Vector database | 8001 (internal) |
| Ollama | Local LLM inference | 11434 (internal) |

Only ports 80 and 443 are exposed by default. All other services communicate on the internal Docker network.

---

## First-Time Setup Wizard

After installation, visit `http://localhost` (or your server's IP). The setup wizard walks you through:

1. Creating your admin account
2. Adding fleet nodes (optional — can skip for single-node)
3. Testing node connections
4. Enrolling agents on remote nodes
5. Choosing a default AI model

---

## Next Steps

- [[Feature Guides]] — Learn how to use chat, knowledge bases, and fleet management
- [[Configuration Reference]] — Configure models, storage, auth, and more
- [[Deployment Guide]] — Harden for production with SSL, backups, monitoring
- [[Troubleshooting Guide]] — If something went wrong
