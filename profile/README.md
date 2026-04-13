<div align="center">

<br/>

```
███████╗ ██████╗ ██╗   ██╗██╗      █████╗ ██╗
██╔════╝██╔═══██╗╚██╗ ██╔╝██║     ██╔══██╗██║
███████╗██║   ██║ ╚████╔╝ ██║     ███████║██║
╚════██║██║   ██║  ╚██╔╝  ██║     ██╔══██║██║
███████║╚██████╔╝   ██║   ███████╗██║  ██║██║
╚══════╝ ╚═════╝    ╚═╝   ╚══════╝╚═╝  ╚═╝╚═╝
```

### **Intelligence-Native Hospitality Infrastructure**

<br/>

[![Status](https://img.shields.io/badge/Status-Active_Development-22c55e?style=for-the-badge&labelColor=0a0a0a)](https://github.com/soyl-ai)
[![Focus](https://img.shields.io/badge/Focus-Hospitality_AI-6366f1?style=for-the-badge&labelColor=0a0a0a)](https://github.com/soyl-ai)
[![Stack](https://img.shields.io/badge/Stack-LangGraph_·_FastAPI_·_LLaMA-f59e0b?style=for-the-badge&labelColor=0a0a0a)](https://github.com/soyl-ai)
[![Location](https://img.shields.io/badge/📍_Bengaluru-India-ec4899?style=for-the-badge&labelColor=0a0a0a)](https://github.com/soyl-ai)

<br/>

---

</div>

<br/>

## ◈ The Problem

> *Most hotel PMS platforms are systems of record. SOYL AI is a system of intelligence.*

The hospitality industry runs on software that was never designed for the age of AI:

- **40,000+** enterprise properties still operate on legacy on-premise systems with 24-month upgrade cycles
- Hotels miss **20–40%** of incoming calls due to staffing shortages — revenue that simply evaporates
- **61%** of guests will pay more for a personalized stay — but most PMS systems can't deliver it without manual staff effort
- Only **2.9%** of hospitality workers have AI skills, compared to 21% in tech — the software needs to be intelligent *by default*

Existing players bolt AI onto legacy architecture as an afterthought. We build with the LLM as the operating core.

<br/>

---

## ◈ What We're Building

A fully **agentic Property Management System** — where agents handle reservations, guest communication, upsell workflows, and internal task routing through a unified intelligence layer, not a patchwork of disconnected modules.

<br/>

```
┌─────────────────────────────────────────────────────────────────┐
│                        SOYL AI PLATFORM                         │
├──────────────────┬──────────────────┬───────────────────────────┤
│   VOICE LAYER    │   AGENT LAYER    │      MEMORY LAYER         │
│                  │                  │                           │
│  Asterisk PBX    │  LangGraph       │  Guest Profile Graph      │
│  Twilio SIP      │  Multi-Agent     │  Personalization Engine   │
│  Whisper STT     │  Orchestration   │  pgvector + Supabase      │
│  Fine-tuned TTS  │  RAG Pipeline    │  Cross-stay Continuity    │
│  < 3s latency    │  LLaMA 3.1 8B    │                           │
├──────────────────┴──────────────────┴───────────────────────────┤
│                        EDGE INFERENCE                            │
│              AMD Ryzen AI NPUs · On-device LLM · Low Latency    │
└─────────────────────────────────────────────────────────────────┘
```

<br/>

---

## ◈ Repositories

<br/>

### 🏨 Core Product

| Repository | Visibility | Description | Stack |
|---|---|---|---|
| [`pms_ai_soyl`](https://github.com/soyl-ai/pms_ai_soyl) | 🔒 Private | Core multi-agent Property Management System with LangGraph orchestration, reservation management, and agentic task routing | Python · LangGraph · FastAPI |
| [`ai_rag_agent`](https://github.com/soyl-ai/ai_rag_agent) | 🔒 Private | RAG pipeline powering contextual retrieval for hotel data, guest history, and property knowledge bases | Python · pgvector · LangChain |

<br/>

### 🎙️ Voice & Language

| Repository | Visibility | Description | Stack |
|---|---|---|---|
| [`speech_pipeline_v1`](https://github.com/soyl-ai/speech_pipeline-v1) | 🔒 Private | End-to-end voice pipeline: Whisper STT → LLM → TTS, integrated with Twilio SIP and Asterisk PBX. Target latency < 3s | Python · Twilio · Asterisk |
| [`soyl-llm`](https://github.com/soyl-ai/soyl-llm) | 🔒 Private | Base LLM serving infrastructure — inference endpoints, model management, and prompt engineering layer | Python |
| [`hospitality_llm_finetune`](https://github.com/soyl-ai/hospitality_llm_finetune) | 🔒 Private | QLoRA fine-tuning pipeline for LLaMA 3.1 8B on hospitality-domain data — check-in dialogues, service requests, complaint handling | Python · PEFT · QLoRA |

<br/>

### 🌐 Web & Interface

| Repository | Visibility | Description | Stack |
|---|---|---|---|
| [`soyl-website`](https://github.com/soyl-ai/soyl-website) | 🌐 Public | Official SOYL AI marketing website and product landing page | TypeScript |
| [`soyl-agency-website`](https://github.com/soyl-ai/soyl-agency-website) | 🌐 Public | Agency services website | — |
| [`web_gen`](https://github.com/soyl-ai/web_gen) | 🔒 Private | AI-powered website generation system for hospitality businesses — multi-agent pipeline producing deployable Next.js sites from structured input | TypeScript · Next.js |
| [`cost-graph-ai`](https://github.com/soyl-ai/cost-graph-ai) | 🔒 Private | Cost analytics and financial intelligence layer — tracking operational spend, LLM API costs, and FinOps dashboards | TypeScript |

<br/>

---

## ◈ Technical Architecture

<br/>

**Agent Orchestration**
```
LangGraph Graph → [ retrieve_context ] → [ generate_response ] → [ route_action ] → [ format_output ]
                         ↑                                                ↓
                    pgvector RAG                              PMS Action Execution
                   (property data,                        (booking, upsell, escalate)
                    guest history)
```

**Voice Pipeline**
```
Incoming Call (Twilio SIP / Asterisk PBX)
      ↓
Whisper STT  →  RAG Context Retrieval  →  LangGraph Agent  →  LLaMA 3.1 8B
                                                                     ↓
User ← Audio Playback ← Fine-tuned TTS ← Response Text ←──────────┘
         [ < 3 seconds end-to-end ]
```

**Fine-tuning Track**
```
Hospitality Dataset  →  QLoRA  →  LLaMA 3.1 8B  →  Merged Model  →  GGUF / ONNX Export
     (curated)           4-bit       (base)          (adapter)         (edge deployment)
```

<br/>

---

## ◈ Core Stack

<br/>

| Layer | Technologies |
|---|---|
| **Agent Framework** | LangGraph, LangChain, LangSmith |
| **LLM** | LLaMA 3.1 8B (QLoRA fine-tuned), OpenAI (fallback) |
| **Voice** | Asterisk PBX, Twilio SIP, OpenAI Whisper, ElevenLabs |
| **Backend** | FastAPI, WebSockets, Docker, Redis, BullMQ |
| **Database** | PostgreSQL, pgvector, Supabase |
| **Frontend** | Next.js 14, TypeScript, Tailwind CSS |
| **Edge** | AMD Ryzen AI NPUs, ONNX Runtime |
| **Infrastructure** | AWS, GitHub Actions, Vercel |
| **Fine-tuning** | PEFT, QLoRA, bitsandbytes, Hugging Face Transformers |

<br/>

---

## ◈ Team

<br/>

### Leadership

<table>
<tr>
<td align="center" width="260">
<b>Ryan Gomez</b><br/>
Founder & CTO<br/>
<a href="https://linkedin.com/in/ryan-gomez-a1a216276">LinkedIn</a> · <a href="https://github.com/Ryan-gomezzz">GitHub</a><br/>
<sub>LangGraph · Voice AI · Edge Inference · LLM Fine-tuning</sub>
</td>
</tr>
</table>

<br/>

### 🤖 Artificial Intelligence (AI) Team

<table>
<tr>
<td align="center" width="160"><b>Renya</b><br/><sub>AI Developer</sub></td>
<td align="center" width="160"><b>Nysa</b><br/><sub>AI Developer</sub></td>
<td align="center" width="160"><b>Samyuktha</b><br/><sub>AI Developer</sub></td>
<td align="center" width="160"><b>Yashas</b><br/><sub>AI Developer</sub></td>
</tr>
</table>

<br/>

### 🌐 Web Development Team

<table>
<tr>
<td align="center" width="160"><b>Ahad</b><br/><sub>Web Developer</sub></td>
<td align="center" width="160"><b>Rishab</b><br/><sub>Web Developer</sub></td>
</tr>
</table>

<br/>

### ⚙️ Embedded Systems Team

<table>
<tr>
<td align="center" width="160"><b>Anusha</b><br/><sub>Embedded Systems</sub></td>
<td align="center" width="160"><b>Sukanya</b><br/><sub>Embedded Systems</sub></td>
</tr>
</table>



---

## ◈ Current Status

<br/>

```
[ ██████████░░░░░░░░░░ ]  PMS Core Agent Graph          ·  In Progress
[ ████████████████░░░░ ]  RAG Pipeline                  ·  Active
[ ████████░░░░░░░░░░░░ ]  Voice Pipeline v1             ·  In Progress
[ ██████████████░░░░░░ ]  Hospitality LLM Fine-tune     ·  Running
[ ████░░░░░░░░░░░░░░░░ ]  Edge NPU Deployment           ·  Planned
[ ██░░░░░░░░░░░░░░░░░░ ]  Guest Memory Graph            ·  Planned
```

<br/>

---

<div align="center">

<br/>

*"Hotels that have prepared their data infrastructure, trained their workflows around agentic interaction,*
*and integrated voice AI natively will capture direct bookings.*
*Properties still bolting on AI as an afterthought will remain dependent on OTAs."*

<br/>

**SOYL AI** · Bengaluru, India · 2025–present

<br/>

[![Website](https://img.shields.io/badge/Website-soylai.com-22c55e?style=flat-square&labelColor=0a0a0a)](https://github.com/soyl-ai)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ryan_Gomez-6366f1?style=flat-square&labelColor=0a0a0a)](https://linkedin.com/in/ryan-gomez-a1a216276)

<br/>

</div>
