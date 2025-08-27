# n8n AI Agent Orchestration – VEO 3 Product Videos

This repo contains a **sanitized n8n workflow** that turns a voice idea into a cinematic **VEO3 video**:
- Telegram → OpenAI (transcribe) → Idea Agent → Prompt Agent → Vertex AI VEO → Google Drive upload → Telegram reply.
- All credentials are referenced via **environment variables**.

## Files
- \workflows/VEO 3 Product VIdeos (1).json\ – sanitized workflow (safe to publish)
- \.env.example\ – placeholders for required env vars (commit this)
- \.env.local\ – your local copy (ignored by git)
- \.gitignore\ – prevents secret files from being pushed

## Quickstart
1. Duplicate \.env.example\ → \.env\ (or \.env.local\) and fill values.
2. In n8n: **Workflows → Import from File** → select the JSON in \workflows\.
3. Start n8n and run the flow (send a voice note to your Telegram bot).

## Safety
No secrets are in this repo. The original secret JSON is intentionally **kept outside** the repo.
