# Upwork Automation Workflow (n8n + Apify + Groq + Airtable)

## Project Overview
This project is a production-ready automation workflow built using **n8n** that automatically scrapes Upwork job listings, evaluates them using AI, and stores qualified leads in Airtable for proposal readiness.

The workflow demonstrates real-world automation concepts including API orchestration, asynchronous job handling, AI-based scoring, debugging, and production reliability.

---

## Workflow Features
- Scrapes Upwork jobs using **Apify**
- Handles asynchronous actor execution using `waitForFinish`
- Extracts structured job data (title, description, URL)
- Uses **Groq LLM** to:
  - Score jobs (1–10)
  - Assign priority (High / Medium / Low)
  - Generate human-readable reasoning
- Pushes evaluated jobs into **Airtable**
- Runs automatically on a schedule

---

## Tech Stack
- n8n (self-hosted)
- Apify API
- Groq LLM
- Airtable
- Docker (optional)

---

## Workflow Logic
1. Trigger runs every 8 hours
2. Apify actor scrapes Upwork jobs
3. Workflow waits for actor completion
4. Dataset items are fetched
5. Jobs are normalized and cleaned
6. AI evaluates job relevance
7. Results are saved to Airtable

---

## Setup Instructions

### 1. Install n8n
```bash
docker run -it --rm \
  -p 5678:5678 \
  -e N8N_BASIC_AUTH_ACTIVE=false \
  n8nio/n8n


2. Import Workflow

Open n8n UI
Import Upwork-Automation.json

3. Configure Credentials

Apify API Token
Groq API Key
Airtable API Key / OAuth