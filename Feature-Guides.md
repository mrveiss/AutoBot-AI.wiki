# Feature Guides

A practical guide to using AutoBot's core features.

---

## Chat Interface

The chat interface is the primary way to interact with AutoBot. It supports multi-turn conversations, function calling, streaming responses, and optional knowledge base context.

### Starting a Conversation

1. Open AutoBot in your browser (`http://localhost`)
2. Click **New Chat** in the left sidebar
3. Type your message and press Enter

AutoBot responds using the configured model — a local model via Ollama, or an external provider routed through the LLM gateway. Responses stream in real-time.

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

## Voice Conversations

Talk to AutoBot instead of typing. Voice is available as a full-screen overlay or a docked side-panel alongside the chat.

1. Click the **microphone** control in the chat interface
2. Speak your request; AutoBot transcribes it and responds
3. Replies can be spoken back and are also shown as text in the transcript

Voice uses the same agent, knowledge bases, and tools as text chat — you can switch between voice and typing at any point in a conversation.

---

## Browser Automation (Vision-in-the-Loop)

AutoBot can drive a real Chromium browser to complete web tasks, using vision to decide each step.

- The agent navigates to a page, captures what it sees, reasons over the rendered result, and chooses the next action
- Useful for tasks that have no API — filling forms, extracting data, checking a dashboard, multi-step web flows
- Runs in the backend browser worker; you watch progress from the UI

Because the loop is vision-driven, AutoBot adapts to pages it hasn't seen before rather than following a brittle fixed script.

---

## Human-in-the-Loop Approvals

Long-running or sensitive automations can pause and wait for a person before continuing.

- An agent or workflow hits an **approval interrupt** and suspends
- You see the proposed action and can **approve** (resume) or **reject** (stop)
- Execution picks up exactly where it left off once approved

Use approval interrupts to keep a human in control of high-impact steps — deployments, destructive commands, or anything you want to review before it runs.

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

## Visual Workflow Builder

Workflows let you chain operations together into repeatable automation, composed visually on a node-graph canvas.

### Creating a Workflow

1. Go to **Workflows** in the sidebar
2. Click **New Workflow**
3. Drag nodes onto the canvas (chat prompt, fleet operation, knowledge base query, wait/delay, approval interrupt)
4. Wire the nodes together to define the flow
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

## Codebase Analytics *(work in progress)*

Analyze code repositories for structure, risks, and dependencies. This module is under active development.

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

Vision runs through your configured model provider. With a local model, your screenshots never leave the host; if you have plugged in an external provider through the LLM gateway, images are sent only to that provider you configured.

---

## Multi-User & Access Control

AutoBot is multi-user, with role-based access control (RBAC). Single-user mode has been retired.

- **User management** — Admins create and manage user accounts
- **Roles & RBAC** — Each user has a role that governs what they can see and do; permissions are enforced on every request
- **Shared workspace** — Chats, knowledge bases, fleet, and workflows are scoped and shared according to role

The first admin account is created during setup; additional users are added from the user-management area.

---

## Desktop / Computer Control

Beyond the browser, AutoBot can drive a desktop by looking at the screen and acting on it.

- Captures screenshots and locates on-screen elements (computer-vision template matching)
- Moves the pointer, clicks, and types to operate GUI applications
- Useful for automating tools that have neither an API nor a web interface

---

## Knowledge Graph

In addition to RAG over documents (Knowledge Bases), AutoBot builds a **knowledge graph** of entities and the relationships between them.

- Captures structured connections (who/what relates to what) rather than just text chunks
- Lets the agent answer relationship-style questions and traverse links between items
- Complements vector search: knowledge bases find relevant text, the graph supplies structure

---

## Modules

AutoBot ships as a core platform plus optional modules:

- **AutoBot LLC** — Work-item coordination: check out items, track status, and follow a governed task workflow
- **Codebase Analytics** *(work in progress)* — Repository structure, risk, and dependency analysis (see the section above)
- **Transcriber** — Turns audio into text transcripts

Modules can be enabled per deployment depending on what your team needs.
