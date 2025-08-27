# 🎬 n8n AI Agent Orchestration – VEO 3 Product Videos  

This repository contains an **AI-powered workflow** built with [n8n](https://n8n.io/) to generate cinematic product videos using **Google VEO 3**.  
The workflow integrates multiple services (AI, cloud storage, messaging) to provide an end-to-end automation pipeline.  

---

## ✨ Features  

- 🎤 **Voice Input via Telegram** → send an idea as a voice note.  
- 📝 **Transcription with OpenAI** → voice converted into text.  
- 🤖 **AI Agents (LangChain + Gemini)** → expand raw ideas into cinematic video concepts.  
- 🎥 **Google Vertex AI VEO** → generates high-quality preview videos from structured prompts.  
- ☁️ **Google Drive Integration** → auto-upload generated videos.  
- 📲 **Telegram Bot Delivery** → sends back the final video to the user.  
- 📊 **Google Sheets Logging** → stores ideas, captions, and statuses.  

---

## 🗂 Project Structure  

├── workflows/
│ └── VEO 3 Product VIdeos (1).json # sanitized n8n workflow (safe to share)
├── .env.example # environment variable template
├── .env.local # local development copy (ignored by Git)
├── .gitignore # ensures secrets and build files aren’t pushed
└── README.md # project documentation****


---

## 🔑 Environment Variables  

All credentials are stored securely in environment variables.  
Copy `.env.example` → `.env.local` and fill with your keys.  

```ini
GOOGLE_SHEETS_CREDENTIAL_ID=
GOOGLE_PALM_CREDENTIAL_ID=
GOOGLE_DRIVE_CREDENTIAL_ID=
TELEGRAM_CREDENTIAL_ID=
OPENAI_CREDENTIAL_ID=

PROJECT_ID=
MODEL_VERSION=veo-3.0-generate-preview
LOCATION=us-central1
ACCESS_TOKEN=
API_ENDPOINT=us-central1-aiplatform.googleapis.com
