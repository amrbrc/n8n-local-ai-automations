# Local AI Automations (n8n + Ollama + Docker)

A collection of **zero-cost, self-hosted AI automation workflows** built with **n8n**, **Ollama**, and **Docker** on Ubuntu 24.04 with local GPU acceleration (NVIDIA RTX 4050).

Everything runs 100% locally with **no paid LLM API keys**, proving how businesses can automate triage, document Q&A, and tool-calling agents while keeping private data off third-party clouds.

---

## Tech Stack

- **Orchestration:** [n8n](https://n8n.io/) (self-hosted via Docker)
- **Local LLM Inference:** [Ollama](https://ollama.com/) (`OLLAMA_HOST=0.0.0.0` accessible from Docker via `host.docker.internal:11434`)
- **Models Used:**
  - `qwen2.5-coder:7b` — structured JSON extraction & fast local tasks
  - `gemma4:12b` — reliable native tool calling inside AI Agents
  - `nomic-embed-text` — lightweight local text embeddings for RAG
- **Integrations:** Webhooks, JavaScript Code nodes, Telegram Bot API, In-Memory Vector Store
- **Environment:** Ubuntu 24.04 LTS · Docker · NVIDIA RTX 4050

---

## Workflows Included

### 1. Smart Note & Lead Triage (`workflows/smart-note-tagger-ollama.json`)
Automates turning messy incoming text into structured, actionable alerts.

**Pipeline:**
`Webhook (POST)` → `HTTP Request (Ollama qwen2.5-coder:7b)` → `Code (JSON Parse)` → `IF Branching` → `Telegram Alert`

**What it does:**
- Accepts raw notes or inquiries via a live `POST` webhook (`/webhook-test/note-triage`).
- Uses `qwen2.5-coder:7b` with `"format": "json"` to extract `task`, `category`, and `urgency`.
- Parses the response into clean fields via JavaScript.
- Routes items containing `urgent` (or `high`) to the **True** branch and pushes an instant alert via Telegram Bot API.

**Test with `curl`:**
```bash
curl -X POST http://localhost:5678/webhook-test/note-triage \
  -H "Content-Type: application/json" \
  -d '{"raw_note": "Client server is down right now, need a fix immediately, super urgent!"}'
