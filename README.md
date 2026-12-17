# Harsh Sharma

Full-stack and AI engineer in Jaipur, India. I build production systems end to end: real-time voice and telephony, LLM automation, and the parts that make them safe in front of paying users (auth, payments, media delivery, transactional writes).

Most of my work is client work, so the code stays private. Here is what each system is, how it is put together, and the problem that made it worth building.

**Go · TypeScript · NestJS · Next.js · Postgres · Redis · Docker · LangGraph · Groq · LiveKit / WebRTC · Cloudflare R2**

## AI voice calling platform

A multi-tenant platform that turns ordinary phone numbers into programmable AI call lines, for internal calling and for resale to other businesses. Built solo.

**The hard problem.** A phone call has to become a real-time conversation inside a web stack, with latency low enough that people do not talk over the agent.

**How it works.** A commercial Indian SIP trunk is bridged to WebRTC through LiveKit rooms, so a PSTN call lands in a room the agent pipeline can join. The agent loop runs real-time voice activity detection, retrieves context with RAG, orchestrates tools with LangGraph, calls Groq for the LLM turn, and speaks back through TTS.

Admin is multi-tenant: users register, an admin assigns phone numbers and sets concurrent call limits per user, and one user can call from several numbers at once.

**Stack:** SIP, LiveKit, WebRTC, VAD, RAG, LangGraph, Groq, TTS, NestJS, Postgres.

*Client work. Code private.*

## WhatsApp Business and AI automation platform

A platform where a business connects WhatsApp, uploads its own knowledge base, and gets AI answers to customers, plus builders for chatbots and automations.

**The hard problem.** Business owners do not think in workflows. They describe what they want in plain language, and the system has to turn that into something that runs the same way every time.

**How it works.** Three layers. An auto-reply engine answers from the business's own knowledge base with RAG. A chatbot builder lets a business assemble conversation flows without code. A natural-language automation builder compiles plain instructions into workflows, with a compliance layer for connecting third-party apps into those automations. The messaging backend was designed for high message throughput.

**Stack:** Next.js, NestJS, Postgres, Redis, Prisma, MongoDB Atlas, Docker, RAG.

*Client work. Code private.*

## LMS and e-commerce platform with a tokenised media proxy

A learning platform plus store. Next.js public site and admin dashboard on a NestJS backend, with nearly all front-end content driven from the backend.

**The hard problem.** Selling video courses means the video URL is the product. If the browser can copy it, the product leaks.

**How it works.** No storage URL ever reaches the browser. The player asks for a stream, NestJS issues a one-time token, a Go worker pulls the object from Cloudflare R2 and streams it back, and the browser only ever sees a backend URL bound to the platform's domain.

Around that: server-side auth on public APIs and JWT on every dashboard API, payment gateway integration with one-click refunds and real-time updates, a file manager synced to Cloudflare R2 (folders, upload, rename, move), and per-dashboard Redis cache controls in the admin.

**Stack:** Next.js, NestJS, Postgres, Redis, Go, Cloudflare R2, JWT.

*Client work. Code private.*

## Public code

**[vocalflow-crm](https://github.com/Harshsha9414/vocalflow-crm)**: voice-first CRM for Indian shops, Go and Next.js. An LLM drafts money writes, a deterministic verifier checks them against what was actually said, and only then does a transactional, audited committer write. Demo video and design docs are in the repo.

**[s3mcp](https://github.com/Harshsha9414/s3mcp)**: Go MCP server and CLI for presigned multipart uploads to any S3-compatible storage.

**[linkedin-mcp](https://github.com/Harshsha9414/linkedin-mcp)**: Go MCP server for LinkedIn posting and profile automation. Some tools use unofficial endpoints; the README is explicit about the tradeoff.

## Elsewhere

Email: harsh941445@gmail.com