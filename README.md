# AspireAI — LinkedIn Content Generator

An AI-powered tool that turns a raw achievement (a certificate, project, internship, hackathon, or learning milestone) into a polished, high-engagement LinkedIn post — complete with formatting, hooks, and visual/photo suggestions.

**Live demo:** https://linkedin-content-generator-black.vercel.app/
**Backend API:** https://aspireai-linkedin.onrender.com

---

## Part of AspireAI

This module is one piece of **AspireAI**, a larger career-prep platform built by [@harshadgajwaindia](https://github.com/harshadgajwaindia).

**Full AspireAI platform:** https://aspire-ai-pink.vercel.app/login

AspireAI's mission is to give students at Tier-3 colleges — who often don't have access to structured placement guidance or mentorship — a clear, practical path toward job readiness. It does this through four connected pillars:

1. **Skill-gap analysis** — comparing a student's current skills against what target roles actually require
2. **Resume analysis** — evaluating and improving resumes against real hiring standards
3. **Mock interview practice** — AI-driven interview sessions with feedback
4. **LinkedIn Content Generator** *(this module)* — helping students build a visible, credible personal brand while they prepare, since recruiters increasingly look at LinkedIn presence alongside resumes

AspireAI as a whole is built on a Java/Spring Boot backend with a React frontend. The **LinkedIn Content Generator was independently designed, built, and is maintained by me** on a separate, lighter-weight stack (Python/FastAPI), and is integrated into the platform as a standalone feature.

Because the two modules use different tech stacks for different reasons — this one needed fast iteration on LLM prompting and a lightweight backend, not a full relational schema — it's deployed separately from the main platform, with its own repo path, backend service, and frontend, and linked into AspireAI as a connected feature.

---

## How It Works

1. **Input** — The user describes their achievement in plain text (e.g. "I just completed my AWS Cloud Practitioner certification") and optionally uploads a supporting PDF (a certificate, offer letter, etc.).

2. **Document parsing** — If a PDF is attached, its text is extracted using `pypdf` and passed along as additional context.

3. **In-memory retrieval (RAG)** — The system matches the user's input against a small curated dataset of high-engagement example LinkedIn posts (`data/sample_posts.json`), using keyword-based type detection (certificate, project, event, internship, learning). The 1-2 best-matching examples are pulled in as style references.

   *Note: this started as a ChromaDB + vector-embedding implementation. On the free tier, every retrieval call triggered a fresh embedding API request, which burned through API quota fast. Since the reference dataset is small and already well-labeled, I replaced it with a lighter in-memory, keyword-matched retrieval approach — same underlying RAG concept, without the embedding API cost.*

4. **Prompt construction** — The user's achievement, the extracted document context, and the retrieved example posts are combined into a single structured prompt with explicit formatting guidelines (hook, scannable structure, clean bullet points, authentic tone, no spammy hashtags).

5. **Generation — dual-provider strategy** — The prompt is sent to **Groq (Llama 3.3 70B)** as the primary provider. If that call fails for any reason, the system automatically falls back to **Gemini** to ensure the user still gets a response. This resilience pattern also protects against provider-side outages or model deprecations.

6. **Photo/visual suggestions** — A second, focused prompt asks the model for exactly 3 short, concrete visual ideas to accompany the post, returned as a clean structured list rather than a single unformatted paragraph.

7. **Output** — The generated post and photo suggestions are returned to the frontend and rendered in a LinkedIn-style preview card.

---

## Tech Stack

- **Backend:** Python, FastAPI
- **LLMs:** Groq (Llama 3.3 70B) — primary, Google Gemini — fallback
- **Retrieval:** In-memory keyword-based matching over a curated post dataset
- **PDF parsing:** pypdf
- **Frontend:** HTML, CSS, JavaScript
- **Deployment:** Backend on Render, frontend on Vercel

---

## Why a Dual-LLM Strategy

Relying on a single LLM provider means a single point of failure — rate limits, outages, or model deprecations can take the whole feature down. Routing through Groq first (fast, reliable) with Gemini as an automatic fallback means the app keeps working even if one provider has issues, without the user ever noticing a failure.

---

## Ownership

This module — architecture, backend, prompt design, RAG pipeline, and frontend — was independently built and is maintained by me, integrated into the broader AspireAI platform built by my teammate.
