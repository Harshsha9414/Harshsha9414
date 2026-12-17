<div align="center">

# Harsh Sharma

**Full-stack and AI engineer.** Go, TypeScript, real-time voice, LLM agents.

Jaipur, India &nbsp;·&nbsp; open to remote roles outside India

<a href="mailto:harsh941445@gmail.com"><img alt="Email" src="https://img.shields.io/badge/harsh941445@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
<a href="https://github.com/Harshsha9414"><img alt="GitHub" src="https://img.shields.io/badge/Harshsha9414-181717?style=for-the-badge&logo=github&logoColor=white"></a>

</div>

<div align="center">

| **4** | **3+** | **25** |
|:---:|:---:|:---:|
| production platforms<br>built solo, end to end | years building<br>and shipping | people led across<br>dev, design and media |

</div>

---

## Stack

<div align="center">

<img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white">
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white">
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">

<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white">
<img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
<img alt="Cloudflare R2" src="https://img.shields.io/badge/Cloudflare_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white">

<img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square">
<img alt="Groq" src="https://img.shields.io/badge/Groq-F55036?style=flat-square">
<img alt="RAG" src="https://img.shields.io/badge/RAG-6E4AFF?style=flat-square">
<img alt="LiveKit" src="https://img.shields.io/badge/LiveKit-000000?style=flat-square">
<img alt="WebRTC" src="https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white">
<img alt="SIP" src="https://img.shields.io/badge/SIP-0B7285?style=flat-square">

</div>

---

## What I build

Most of my work is client work, so the code stays private. Each of these was built solo, shipped, and used by real people.

### 🎙 AI voice calling platform

> Ordinary phone numbers become programmable AI call lines. Used in house and resold to other businesses.

- **Hard problem** — a phone call has to become a real-time conversation inside a web stack, with latency low enough that nobody talks over the agent
- **How it works** — a commercial Indian SIP trunk is bridged to WebRTC through LiveKit rooms, so a PSTN call lands in a room the agent pipeline joins. The loop runs real-time VAD, RAG, LangGraph tool orchestration, Groq for the LLM turn, and TTS for the reply
- **Multi-tenant** — users register, admins assign numbers and set concurrent call limits, and one user can call from several numbers at once

<img alt="SIP" src="https://img.shields.io/badge/SIP-0B7285?style=flat-square"> <img alt="LiveKit" src="https://img.shields.io/badge/LiveKit-000000?style=flat-square"> <img alt="WebRTC" src="https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white"> <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square"> <img alt="Groq" src="https://img.shields.io/badge/Groq-F55036?style=flat-square"> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">

### 💬 WhatsApp Business and AI automation platform

> A business connects WhatsApp, uploads its own knowledge base, and gets AI answers to customers.

- **Hard problem** — business owners do not think in workflows. They describe what they want in plain language, and the system has to turn that into something that runs the same way every time
- **How it works** — three layers: a RAG auto-reply engine over the business's own documents, a no-code chatbot builder, and a natural-language automation builder that compiles plain instructions into workflows, with a compliance layer for connecting third-party apps
- **Under it** — a messaging backend designed for high message throughput

<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"> <img alt="RAG" src="https://img.shields.io/badge/RAG-6E4AFF?style=flat-square"> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"> <img alt="Redis" src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white"> <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white">

### 🎬 LMS and e-commerce platform with a tokenised media proxy

> A learning platform plus store, with the video delivery locked down.

- **Hard problem** — selling video courses means the video URL is the product. If the browser can copy it, the product leaks
- **How it works** — no storage URL ever reaches the browser. The player asks for a stream, the backend issues a one-time token, a Go worker pulls the object from Cloudflare R2 and streams it back, and the browser only sees a backend URL bound to the platform's domain
- **Around it** — server-side auth on public APIs and JWT on every dashboard API, payment gateways with one-click refunds, an R2-synced file manager, and per-dashboard Redis cache controls

<img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"> <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"> <img alt="Cloudflare R2" src="https://img.shields.io/badge/Cloudflare_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white"> <img alt="JWT" src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"> <img alt="Redis" src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white">

---

## Public code

<div align="center">

<img alt="Vocalflow demo" src="https://raw.githubusercontent.com/Harshsha9414/vocalflow-crm/main/docs/assets/demo.gif" width="720">

<sub>vocalflow-crm: the voice console, dashboard, ledger and activity timeline</sub>

</div>

### [`vocalflow-crm`](https://github.com/Harshsha9414/vocalflow-crm) &nbsp; <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" height="20"> <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" height="20">

Voice-first CRM for Indian shops. An LLM drafts money writes, a deterministic verifier checks them, then a transactional audited committer writes. Demo video and design docs in the repo.

### [`s3mcp`](https://github.com/Harshsha9414/s3mcp) &nbsp; <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" height="20">

Go MCP server and CLI for presigned multipart uploads to any S3-compatible storage. Control plane only, so file bytes never pass through the server.

### [`linkedin-mcp`](https://github.com/Harshsha9414/linkedin-mcp) &nbsp; <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" height="20">

Go MCP server for LinkedIn posting and profile automation. Some tools use unofficial endpoints; the README is explicit about the tradeoff.

---

<div align="center">

**Open to remote full-stack, backend and AI engineering roles.**

<a href="mailto:harsh941445@gmail.com"><img alt="Email" src="https://img.shields.io/badge/harsh941445@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>

</div>