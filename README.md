---
title: Museum Backend
emoji: 🏛️
colorFrom: blue
colorTo: green
sdk: docker
app_port: 7860
pinned: false
---

# Museum AI Assistant

Bilingual voice and text guide for the Bibliotheca Alexandrina Antiquities Museum: visitors ask about the collection and get grounded answers by typing, speaking, or pointing a camera at an artifact.

**Live demo:** https://museum-ai-assistant.vercel.app

## What it does
- Answers questions about museum artifacts with retrieval-augmented generation over an artifact catalogue, in Arabic and English (language detected per message).
- Matches a photo of an artifact to catalogue entries using DINOv2 embeddings.
- Real-time voice: speech in, spoken answer out (edge-tts), with face-landmark detection (MediaPipe) for the kiosk camera.
- Drives a small Arduino robot from chat commands.
- Serves the web UI and a LiveKit voice agent from one Docker image.

## Architecture
```
Next.js frontend (forntent/)  ->  FastAPI (backend/main.py)
                                     |- LangGraph agent (app/graph)
                                     |- RAG: pgvector + multilingual MiniLM embeddings
                                     |- DINOv2 image matching (app/dinov2.py)
                                     `- LiveKit voice agent (app/agent.py)
```
Artifacts are indexed from a CSV into the vector store; the API logs the indexed count at startup. Chat, token and artifact routes are rate-limited (slowapi).

## How to run
```bash
cd backend
cp .env.example .env                  # add GROQ_API_KEY
pip install -r requirements.txt
python scripts/index_artifacts.py     # build the vector store
uvicorn main:app --host 0.0.0.0 --port 7860
```
`start.sh` starts the LiveKit agent and the API together. Frontend:
```bash
cd forntent
npm install
npm run dev
```
`Dockerfile` builds the API image for Hugging Face Spaces (port 7860).

## Tech stack
Python, FastAPI, LangGraph, Groq, Supabase pgvector, sentence-transformers, DINOv2, MediaPipe, edge-tts, LiveKit, Docker; Next.js 16, React 19, TypeScript, Tailwind, Supabase auth.
