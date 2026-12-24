# Hi, I'm Anas 👋 · BabaYaga0010

**Engineering student who builds his own AI.** Not wrapping APIs for the sake of it — designing agentic systems end to end: tools, long-term memory, voice, and grounded answers.

## 🧠 What I build

- **A.N.A.S.** — my own JARVIS-style AI assistant on **Hermes Agent** (Nous Research) and **OpenClaw**: self-hosted on my own Proxmox stack, multi-profile sub-agents, OpenAI-compatible APIs everywhere, long-term memory via **OpenViking**. It runs 24/7 where I live and actually knows me across sessions.
- **Virtual Teacher** — AI study assistant that attends your online classes and answers strictly from what was actually taught — RAG over BigBlueButton recordings (chat + Whisper/Parakeet ASR + screen frames → NVIDIA NIM VLM), FastAPI + React, every answer cited to séance timestamps.

These two are the point of everything I do. Everything else is practice.

## ⚡ The stack I run

- **Agents:** Hermes Agent (self-improving, skills, sub-agent delegation) · OpenClaw (self-hosted gateway, WhatsApp/Telegram) · multi-agent orchestration (frontend/backend/researcher profiles)
- **Long-term memory:** OpenViking — cross-session memory, semantic recall, user modeling
- **Inference:** **NVIDIA NIM** (`integrate.api.nvidia.com` — Nemotron 3 Super VL, Nemotron 3.5 Bolt, Parakeet ASR for French speech) · **Ollama** (local, 100% offline inference) · **LiteLLM** as a unified OpenAI-compatible gateway across providers
- **Voice:** Whisper (local STT) · Parakeet ASR · Piper (local TTS)
- **Infra:** Proxmox VE, Linux VMs/LXC, Docker, Ansible, self-hosted Cloud Rif VPS

## 🧪 Training ground (learning projects, not polished products)

- **Rental Car v2** — full-stack car rental (NestJS + frontend) — actively used to test full-stack patterns
- **Smart CMC** — smart-campus web app (Next.js, Azure Static Web Apps) — coursework
- **Inventory** — Spring Boot 3 / Java 17 inventory manager — coursework
- **PFC Immo Prestige** — Laravel real-estate platform — coursework

## 🛠️ Stack

**AI / Agents:** LLMs, RAG, prompt engineering, multi-agent orchestration, agent memory · **Backend:** Python (FastAPI), PHP (Laravel), Java (Spring Boot) · **Frontend:** React, Next.js, TypeScript, Tailwind · **Infra:** Linux, Docker, Ansible, Proxmox, self-hosted VPS (Cloud Rif)

## 🌱 Now

Deep in agentic AI — tool use, long-term memory, grounded/cited answers — making A.N.A.S. as capable and self-reliant as possible.
