# Local AI Automations (n8n + Ollama + Docker)

A collection of **zero-cost, self-hosted AI automation workflows** built with **n8n**, **Ollama**, and **Docker** on Ubuntu 24.04 with local GPU acceleration (NVIDIA RTX 4050).

Everything runs 100% locally with **no paid LLM API keys**, proving how businesses can automate triage, document Q&A, tool-calling agents, and multilingual customer support while keeping private data off third-party clouds.

---

## Tech Stack

- **Orchestration:** [n8n](https://n8n.io/) (self-hosted via Docker)
- **Local LLM Inference:** [Ollama](https://ollama.com/) (`OLLAMA_HOST=0.0.0.0` accessible from Docker via `host.docker.internal:11434`)
- **Models Used:**
  - `qwen2.5-coder:7b` — structured JSON extraction & fast local tasks
  - `gemma4:12b` — reliable native tool calling & Taglish/English/Tagalog nuance
  - `nomic-embed-text` — lightweight local text embeddings for RAG
- **Integrations:** Webhooks, JavaScript Code nodes, Telegram Bot API, Cloudflare Tunnel (`cloudflared`), In-Memory Vector Store
- **Environment:** Ubuntu 24.04 LTS · Docker · NVIDIA RTX 4050

---

## Workflows Included

### 1. Taglish Customer-Support Triage Bot (`workflows/taglish-support-triage-bot.json`)
A live Telegram bot tailored for Filipino e-commerce and BPO-style customer support. Reads English, Tagalog, or Taglish messages (even with typos), classifies intent, drafts a polite reply in the customer's language, and escalates refunds/complaints to a human agent.

**Pipeline:**
`Telegram Trigger` → `HTTP Request (Ollama gemma4:12b)` → `Code (JSON Parse)` → `IF (needs_human)` → `Auto-Reply to Customer` / `Human Escalation Alert`

**What it does:**
- Receives live messages via Telegram webhook (exposed securely over HTTPS via Cloudflare Tunnel).
- Classifies messages into `order_status`, `complaint`, `refund`, `inquiry`, or `other`, detects language (`English`, `Tagalog`, `Taglish`), assigns a `confidence` score (`0–100`), and decides `needs_human`.
- **Auto-Reply Branch (`false`):** Replies directly to the customer in the same language/tone.
- **Escalation Branch (`true`):** Sends an instant `🚨 HUMAN ESCALATION NEEDED` alert with category, confidence score, original message, and a suggested draft reply.

**Live Test Results:**
- *Taglish Inquiry (`"hi po, open po ba kayo bukas? need ko po sana magorder confirmation."`)* → Classified `inquiry` · `Taglish` · `98%` confidence · Auto-replied in Taglish.
- *Taglish Refund w/ Typos (`"hello limang araw na wala pa rin ang parcel ko, peede ba irefund na lang yan kasi wala na akong trust saimyo"`)* → Classified `refund` · `Taglish` · `95%` confidence · Escalated to human with empathetic Taglish draft.

![Taglish Support Triage Demo](assets/taglish-triage-demo.jpg)

---

### 2. Smart Note & Lead Triage (`workflows/smart-note-tagger-ollama.json`)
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

