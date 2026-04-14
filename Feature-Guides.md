# Feature Guides

A practical guide to using AutoBot's core features.

---

## Chat Interface

The chat interface is the primary way to interact with AutoBot. It supports multi-turn conversations, function calling, streaming responses, and optional knowledge base context.

### Starting a Conversation

1. Open AutoBot in your browser (`http://localhost`)
2. Click **New Chat** in the left sidebar
3. Type your message and press Enter

AutoBot responds using the configured local LLM model. Responses stream in real-time.

### Attaching a Knowledge Base

To ground answers in your own documents:

1. Click the **KB** icon in the chat toolbar
2. Select a knowledge base from the dropdown
3. Continue chatting — AutoBot will retrieve relevant context automatically

### Example Prompts

```
# Infrastructure queries
"What's the current status of all fleet nodes?"
"Show me servers that haven't been updated in the last 30 days"

# Runbook assistance
"Walk me through the database failover procedure"
"What are our rollback steps for a failed deployment?"

# Code help
"Explain how the auth middleware works in this codebase"
"Find any potential security issues in the upload handler"
```

### Chat History

All conversations are saved automatically. Access previous chats from the left sidebar. You can:
- Rename conversations
- Delete conversations
- Export conversation history (plain text or JSON)

---

## Knowledge Bases

Knowledge bases let AutoBot search and reason over your documents, code, and runbooks using RAG (Retrieval Augmented Generation).

### Creating a Knowledge Base

1. Navigate to **Knowledge Bases** in the sidebar
2. Click **New Knowledge Base**
3. Give it a name and optional description
4. Click **Create**

### Adding Documents

Supported file types:
- **Text:** `.txt`, `.md`, `.rst`
- **Documents:** `.pdf`, `.docx`
- **Code:** `.py`, `.js`, `.ts`, `.go`, `.rs`, `.yaml`, `.json`, and most other code files
- **Web:** Paste a URL to scrape and index a web page

To upload:
1. Open a knowledge base
2. Click **Upload Documents** or drag files in
3. AutoBot automatically chunks and indexes them (usually takes seconds)

### Searching a Knowledge Base

You can search directly from the Knowledge Base view, or use it through chat. Direct search:

1. Open a knowledge base
2. Type a query in the search bar
3. Results show the most relevant chunks with source references

### Managing Documents

- **Delete:** Click the trash icon next to any document
- **Re-index:** If a document changes, delete and re-upload
- **Bulk upload:** Drag multiple files at once

---

## Fleet Management

Fleet management lets you monitor and orchestrate multiple Linux servers from a single dashboard using Ansible under the hood.

### Adding a Node

1. Go to **Fleet** in the sidebar
2. Click **Add Node**
3. Enter the hostname/IP, SSH user, and port
4. AutoBot tests the connection and enrolls the node

**Requirement:** AutoBot needs SSH key access to the node. Copy the AutoBot SSH public key (shown in the UI) to `~/.ssh/authorized_keys` on the target node.

### Node Dashboard

Once nodes are enrolled, the Fleet dashboard shows:
- Online/offline status
- CPU, RAM, disk usage
- OS version and uptime
- Last seen timestamp

### Running Operations

From the Fleet view, you can:
- **Run a playbook** — Choose from built-in playbooks (update packages, restart service, check disk)
- **Open a terminal** — SSH directly into a node from the browser
- **Bulk operations** — Select multiple nodes and run operations across all of them

### Chat-Driven Fleet Ops

Use natural language from the chat interface:

```
"Restart nginx on all web servers"
"Update packages on staging nodes"
"Check disk usage on production database servers"
"Deploy version 2.4.1 to app-server-01 through app-server-03"
```

AutoBot translates these into Ansible playbooks, shows you the plan, and asks for confirmation before executing.

### Job History

All fleet operations are logged:
1. Go to **Fleet → Job History**
2. Click any job to see full stdout/stderr output
3. Failed jobs show the exact error and which nodes were affected

---

## Workflow Builder

Workflows let you chain operations together into repeatable automation.

### Creating a Workflow

1. Go to **Workflows** in the sidebar
2. Click **New Workflow**
3. Add steps (chat prompt, fleet operation, knowledge base query, wait/delay)
4. Connect steps in order
5. Save and name the workflow

### Running a Workflow

- **Manual:** Click **Run** from the workflow list
- **Scheduled:** Set a cron schedule on any workflow
- **Triggered:** Run via API (`POST /api/v1/workflows/{id}/run`)

### Example: Weekly Fleet Health Check

```
Step 1: Fleet — Run "check-disk-usage" playbook on all nodes
Step 2: Chat — "Summarize the disk usage results and flag any nodes above 80%"
Step 3: Chat — "Draft a brief status report suitable for Slack"
```

---

## Codebase Analytics

Analyze code repositories for structure, risks, and dependencies — all locally.

### Running an Analysis

1. Go to **Analytics** in the sidebar
2. Enter the path to a local repository or paste a GitHub URL
3. Choose analysis type:
   - **Structure** — File/module breakdown, LOC, complexity
   - **Risk** — Potential bugs, security patterns, dead code
   - **Dependencies** — Import graph, dependency health

### Chat-Driven Analytics

From the chat interface:
```
"What are the most complex files in this repository?"
"Are there any potential SQL injection risks in the codebase?"
"Summarize the dependency tree for the backend service"
```

---

## Vision / Screenshot Analysis

AutoBot can analyze images and screenshots for infrastructure troubleshooting.

### Using Vision

1. In the chat interface, click the **Image** icon (paperclip)
2. Upload a screenshot (dashboard, error message, diagram, etc.)
3. Ask a question:

```
"What's wrong with this error screenshot?"
"Explain this architecture diagram"
"What does this Grafana alert mean?"
```

Vision processing is done locally — your screenshots are not sent to any external service.
