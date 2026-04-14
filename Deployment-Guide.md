# Deployment Guide

## Deployment Options Summary

| Option | Use Case | Effort |
|--------|----------|--------|
| Docker Compose (single node) | Home lab, small teams | Low |
| Native installer | Bare-metal production | Medium |
| Multi-node | Large teams, high availability | High |

---

## Single-Node Docker Deployment

The quickest path to a production-ready instance.

### 1. Prepare the Host

```bash
# Ubuntu 22.04 recommended
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-plugin

# Add your user to the docker group
sudo usermod -aG docker $USER
newgrp docker
```

### 2. Clone and Configure

```bash
git clone https://github.com/mrveiss/AutoBot-AI.git
cd AutoBot-AI

cp .env.example .env
# Edit .env — at minimum set:
#   AUTOBOT_SECRET_KEY (generate with: openssl rand -hex 32)
#   POSTGRES_PASSWORD
#   AUTOBOT_ADMIN_PASSWORD
nano .env
```

### 3. Start Services

```bash
docker compose up -d
docker compose ps   # Verify all services are healthy
```

### 4. Verify

```bash
curl http://localhost/api/v1/health
# Expected: {"status": "ok", ...}
```

---

## SSL / HTTPS Setup

### Using Let's Encrypt (Certbot)

```bash
# Install certbot
sudo apt install -y certbot

# Obtain certificate (stop nginx first)
docker compose stop autobot-frontend
sudo certbot certonly --standalone -d your-domain.com

# Copy certs to AutoBot volume
sudo cp /etc/letsencrypt/live/your-domain.com/fullchain.pem ./certs/
sudo cp /etc/letsencrypt/live/your-domain.com/privkey.pem ./certs/

# Update .env
echo "TLS_CERT_PATH=/certs/fullchain.pem" >> .env
echo "TLS_KEY_PATH=/certs/privkey.pem" >> .env

# Start with TLS
docker compose up -d
```

### Auto-Renewal

```bash
# Add to crontab
0 3 * * * certbot renew --quiet && docker compose -f /opt/autobot/docker-compose.yml restart autobot-frontend
```

---

## Native Installer (Bare-Metal)

For production deployments on dedicated hardware.

### Requirements

- Debian 11+ or Ubuntu 22.04+
- Root access
- Internet access during install

### Run Installer

```bash
# One-liner
curl -fsSL https://raw.githubusercontent.com/mrveiss/AutoBot-AI/main/install.sh | sudo bash

# Or clone and run locally
git clone https://github.com/mrveiss/AutoBot-AI.git
cd AutoBot-AI
sudo ./install.sh
```

The installer takes 10–20 minutes. All output is logged to `/var/log/autobot/install-<timestamp>.log`.

### Post-Install Service Management

```bash
# Check status
sudo systemctl status autobot-backend
sudo systemctl status nginx

# Restart
sudo systemctl restart autobot-backend

# View logs
sudo journalctl -u autobot-backend -f
```

---

## Firewall Configuration

```bash
# Allow HTTP and HTTPS only
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# All other ports (PostgreSQL, Redis, ChromaDB) should NOT be exposed
```

---

## Backups

### Database Backup

```bash
# Docker
docker compose exec autobot-database pg_dump -U autobot autobot > backup-$(date +%Y%m%d).sql

# Native
sudo -u postgres pg_dump autobot > backup-$(date +%Y%m%d).sql
```

### Automated Daily Backups

```bash
# Add to crontab
0 2 * * * docker compose -f /opt/autobot/docker-compose.yml exec -T autobot-database pg_dump -U autobot autobot > /backups/autobot-$(date +\%Y\%m\%d).sql
```

### ChromaDB (Vector Data)

```bash
# ChromaDB data is stored in the chroma_data Docker volume
docker run --rm -v autobot_chroma_data:/data -v $(pwd):/backup alpine tar czf /backup/chroma-$(date +%Y%m%d).tar.gz /data
```

---

## Monitoring

### Health Check Endpoint

```bash
curl http://localhost/api/v1/health
```

Returns status for all services: database, Redis, ChromaDB, Ollama.

### Docker Stats

```bash
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

### Log Aggregation

Logs go to stdout by default (Docker) or journald (native). To ship to a log aggregator:

```bash
# Add to docker-compose.yml logging section:
logging:
  driver: "json-file"
  options:
    max-size: "100m"
    max-file: "5"
```

---

## Updating AutoBot

### Docker

```bash
git pull
docker compose pull
docker compose up -d
# Migrations run automatically on backend startup
```

### Native

```bash
cd /opt/autobot/code_source
sudo git pull
sudo systemctl restart autobot-backend
```

---

## Multi-Node Setup

For teams that need higher availability or horizontal scaling:

1. **Database:** Run PostgreSQL on a dedicated host or managed service (RDS, Cloud SQL)
2. **Redis:** Run Redis Sentinel or Redis Cluster for HA
3. **Backend:** Run 2+ backend replicas behind a load balancer (nginx upstream / HAProxy)
4. **ChromaDB:** Dedicated host or replace with a managed vector DB
5. **Ollama:** Run on GPU-equipped nodes; configure backend to point to the inference host

Update `.env` with external service hostnames before deploying multiple backend replicas.

---

## Security Hardening

- **Change default passwords** before first run (set in `.env`)
- **Use HTTPS** in production — never expose plain HTTP
- **Rotate `AUTOBOT_SECRET_KEY`** periodically — this invalidates all active sessions
- **Restrict SSH access** to the host — use key-based auth only
- **Keep Docker and OS updated** — `sudo apt update && sudo apt upgrade -y`
- **Limit outbound traffic** — AutoBot does not need internet access after models are pulled
