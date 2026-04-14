# AutoBot Wiki

> **Self-Hosted AI Automation Platform** — Chat-driven fleet management, knowledge bases, and infrastructure automation. Own your data. No vendor lock-in.

---

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Getting Started & Installation]] | Docker quickstart, native install, system requirements |
| [[Architecture & System Design]] | Component overview, data flows, tech stack |
| [[Feature Guides]] | Chat, knowledge bases, fleet management, workflows |
| [[API Documentation]] | REST endpoints, auth, request/response examples |
| [[Configuration Reference]] | All environment variables and config options |
| [[Deployment Guide]] | Production deployments, SSL, scaling, monitoring |
| [[Development Guide]] | Dev setup, testing, contributing, git workflow |
| [[Troubleshooting Guide]] | Common issues and fixes |

---

## What is AutoBot?

AutoBot is a **self-hosted infrastructure automation platform** that combines conversational AI with distributed automation. Deploy it on your own hardware and keep complete control over your data and infrastructure.

### Key Capabilities

- **Natural Language Control** — Issue commands in plain English; AutoBot handles the complexity locally
- **Chat Interface** — Multi-turn conversations with function calling and streaming responses
- **Knowledge Bases** — RAG-powered retrieval from your documents, runbooks, and infrastructure docs — all stored locally
- **Fleet Management** — Ansible-powered multi-server orchestration and monitoring
- **Codebase Analytics** — Code structure analysis, risk detection, dependency insights
- **Vision Processing** — Analyze screenshots and diagrams locally
- **Complete Data Privacy** — Runs entirely on your hardware, no cloud dependencies

---

## Quick Start (3 Steps)

```bash
# 1. Clone
git clone https://github.com/mrveiss/AutoBot-AI.git
cd AutoBot-AI

# 2. Configure & Start
cp .env.example .env
docker compose up -d

# 3. Open
# Visit http://localhost in your browser
```

See [[Getting Started & Installation]] for full details.

---

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | 4 cores | 8+ cores |
| RAM | 8 GB | 16+ GB |
| Storage | 20 GB SSD | 50+ GB SSD |
| GPU | None (CPU-only) | NVIDIA for faster inference |
| OS | Ubuntu 20.04+ / Debian 11+ | Ubuntu 22.04 LTS |
| Docker | 24.0+ | 25.0+ |

---

## Getting Help

- **GitHub Issues** — Bug reports and feature requests: [github.com/mrveiss/AutoBot-AI/issues](https://github.com/mrveiss/AutoBot-AI/issues)
- **GitHub Discussions** — Questions, ideas, community: [github.com/mrveiss/AutoBot-AI/discussions](https://github.com/mrveiss/AutoBot-AI/discussions)
- **[[Troubleshooting Guide]]** — Common issues and fixes
- **Contributing** — See [[Development Guide]] and [CONTRIBUTING.md](https://github.com/mrveiss/AutoBot-AI/blob/main/CONTRIBUTING.md)
