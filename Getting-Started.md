> **Generated** from [`docs/user/getting-started.md`](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/docs/user/getting-started.md) at `274f84944f63`. Edit the source, not this page -- the next merge to main overwrites any change here.

# Getting Started with AutoBot

The canonical getting-started guide is [INSTALL.md](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/INSTALL.md). It holds the
requirements table ([Requirements](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/INSTALL.md#requirements)), the one-line installer,
the Docker quickstart and the Setup Wizard. This page does not repeat them.

- **Dedicated Ubuntu host:** the one-line installer, see
  [Quick Start](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/INSTALL.md#quick-start).
- **Anything else:** Docker, see [Docker Deployment](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/INSTALL.md#docker-deployment).
- **README overview:** [README Quick Start](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/README.md#quick-start), including
  [First login](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/README.md#first-login).

## What is AutoBot?

AutoBot is a self-hosted AI platform. It provides:

- **AI Chat** -- converse with an AI assistant that can answer questions, run
  commands, and coordinate specialized agents.
- **Knowledge Base** -- upload documents so the AI can reference them in
  conversations.
- **Workflow Automation** -- build visual workflows that automate repetitive
  tasks. Workflows live inside a Company OS company, see the
  [Workflows guide](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/docs/user/guides/workflows.md).
- **Analytics** -- view codebase analytics, conversation insights, and more.

## After You Log In

The header navigation holds **Home**, **Chat**, **Knowledge**, **Company OS** and
**Analytics**. **Automation** sits in the overflow menu and is hidden in Minimal UI mode.

To check that everything works, open **Chat**, type a greeting such as "Hello, AutoBot!"
and press **Enter**. If you receive a reply, a model is connected. If not, see the LLM step
in the [README Quick Start](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/README.md#quick-start): in Docker the bundled model server
only starts with `--profile ollama`.

## Next Steps

- [Quick Start: Your First Conversation](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/docs/user/quick-start-chat.md)
- [Quick Start: Knowledge Base](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/docs/user/quick-start-knowledge.md)
- [Full User Guide Index](https://github.com/mrveiss/AutoBot-AI/blob/274f84944f63ccd548326602f254658d45de5b8f/docs/user/README.md)
