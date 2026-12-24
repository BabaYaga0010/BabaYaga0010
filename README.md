# Hi, I'm Anas 👋 · BabaYaga0010

**Engineering student who builds his own AI.** Not wrapping APIs for the sake of it — designing agentic systems end to end: tools, long-term memory, voice, and grounded answers.

## 🧠 What I build

- **A.N.A.S.** — my own AI assistant project. Self-hosted on my Proxmox stack on the **OpenClaw** gateway (WhatsApp / desktop), with long-term memory via **OpenViking**, pluggable models (local via **Ollama**, cloud via **NVIDIA NIM**), and voice in/out. Built and run entirely by me — my own hardware, my own data.
- **Virtual Teacher** — AI study assistant that attends your online classes and answers strictly from what was actually taught — RAG over BigBlueButton recordings (chat + Whisper/Parakeet ASR + screen frames → NVIDIA NIM VLM), FastAPI + React, every answer cited to séance timestamps.

These two are the point of everything I do. Everything else is practice.

## 🧰 How I work

- **Hermes Agent (Nous Research)** — my daily-driver agent for engineering: multi-profile sub-agents (frontend / backend / researcher) with per-profile models, skills, long-term memory, and unattended automation. It's the tool I use to build, ship and operate my projects — not one of my projects.
- **OpenViking** — shared long-term memory across sessions and agents

## ⚡ The stack I run

- **Inference:** **NVIDIA NIM** (`integrate.api.nvidia.com` — Nemotron 3 Super VL, Nemotron 3.5 Bolt, Parakeet ASR for French speech) · **Ollama** (local, 100% offline inference) · **LiteLLM** as a unified OpenAI-compatible gateway across providers
- **Memory:** OpenViking — cross-session memory, semantic recall, user modeling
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
