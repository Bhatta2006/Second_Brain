# 🧠 SecondBrain: AI-Native Personal Knowledge Management

> **"Save anything in seconds. Find everything forever."**

SecondBrain is a personal knowledge management (PKM) app that replaces scattered "save-to-self" habits (WhatsApp chats, browser bookmarks, gallery dumps) with one self-organising knowledge store. You drop in a link, a note or a file; an AI pipeline titles, summarises, tags and files it, and every item becomes a node in an interactive knowledge graph you can explore or ask questions of.

**Status:** Phases 0–2 are implemented: ingestion, the AI pipeline, the knowledge graph and chat. Hybrid search is in progress (see [Roadmap](#-roadmap)).

---

## ✨ Features

### 📥 Universal inbox
Add a **URL, a text note or a file** from one drop zone. Items show up immediately as "processing…" and turn into rich cards within a few seconds.

### 🤖 AI auto-organisation
A background pipeline (Celery workers) processes every item:
1. **Extracts** content. URLs are fetched and cleaned with BeautifulSoup; files are read as text.
2. **Classifies** it with **GPT-4o**, producing a title, summary, tags, entities (people / places / orgs / concepts), a suggested folder and a confidence score. **GPT-4o-mini** writes the summary when the classifier returns none.
3. **Embeds** it with `text-embedding-3-large` (1536 dimensions) into **pgvector**.
4. **Syncs** it to the knowledge graph.

### 🕸️ Knowledge graph
An Obsidian-style, force-directed graph of the whole library (`react-force-graph-2d`), with hover-to-spotlight, click-to-zoom, edge inspection and search filtering. Five relationship types connect items:

| Edge | How it's created |
|---|---|
| `SEMANTIC` | pgvector cosine similarity ≥ 0.75 (top-5 nearest) |
| `SHARED_TAG` | items share a rare tag (frequent tags become cluster labels instead) |
| `TEMPORAL` | uploaded within 30 minutes of each other, with exponential decay |
| `ENTITY_MATCH` | both items mention the same person, place, org or concept |
| `USER_LINK` | linked manually by the user |

PostgreSQL is the source of truth. **Neo4j** is an eventually consistent copy built for traversal, kept in sync by Celery tasks with retries and checked by a nightly drift job. Graph responses are cached in **Redis**.

### 💬 Chat with your library
Ask questions in natural language. The assistant builds its context from your recent items, items that match your question's keywords, and any items you pin, and it keeps chat sessions. You can choose the model provider: GitHub Models, OpenAI, Anthropic, Gemini or a custom endpoint.

### 🔍 Library and search
Browse items by folder, and filter by content type, folder and tags. Keyword search covers titles, AI summaries and extracted text.

---

## ⚡ Performance

Measured on a development setup with the free tier of GitHub Models (details in [`docs/phase 1`](docs/phase%201/IMPLEMENTATION.md) and [`docs/phase 2`](docs/phase%202/IMPLEMENTATION.md)):

| Metric | Result |
|---|---|
| Ingestion to organised item (one item, end to end) | ~2–4 s |
| Graph API response | ~50 ms uncached, ~5 ms cached (target < 300 ms p95) |
| Graph build + render (6–30 items) | < 200 ms, 60 fps interaction |

---

## 🛠️ Tech Stack

| Layer | Tech |
|---|---|
| Web app | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Zustand, TanStack Query |
| Graph UI | react-force-graph-2d |
| API | FastAPI (Python 3.12), SQLAlchemy (async) + Alembic |
| Background jobs | Celery + Celery Beat, Redis |
| Databases | PostgreSQL 16 + pgvector, Neo4j 5 |
| Cache | Redis |
| AI | GitHub Models: GPT-4o (classification), GPT-4o-mini (summaries), text-embedding-3-large (embeddings) |
| Auth | Supabase Auth (JWT verified by the API) |
| File storage | Any S3-compatible store (Supabase Storage, AWS S3, Cloudflare R2, MinIO) |
| Tooling | Turborepo + pnpm monorepo, Docker Compose |

---

## 🏗️ Architecture

```mermaid
graph TD
    Web[Next.js web app] -->|Supabase JWT| API[FastAPI]
    Web --> SupaAuth[Supabase Auth]
    API --> PG[(PostgreSQL + pgvector)]
    API --> Redis[(Redis: cache + broker)]
    API --> S3[(S3-compatible storage)]
    API -->|enqueue| Worker[Celery workers]
    Worker --> LLM[GitHub Models: GPT-4o / embeddings]
    Worker --> PG
    Worker -->|sync nodes + edges| Neo4j[(Neo4j)]
    Beat[Celery Beat: nightly drift check] --> Worker
    API -->|graph queries| Neo4j
    API -->|chat| Providers[LLM provider of choice]
```

---

## 📁 Repository Structure

```
second_brain/
├── apps/
│   ├── api/          # FastAPI app: routers, models, AI pipeline, Celery tasks, Alembic migrations
│   └── web/          # Next.js app: inbox, library, search, graph and chat pages
├── docs/             # PRD and per-phase implementation notes
├── infra/            # Database init scripts
├── docker-compose.yml
└── SETUP.md          # Full local setup guide
```

---

## 🚀 Getting Started

Everything except Supabase runs locally in Docker. Follow **[SETUP.md](SETUP.md)** for the full step-by-step guide, including environment variables and common errors.

---

## 🗺️ Roadmap

- [x] **Phase 0: Foundation.** Monorepo, auth, database schema, Docker setup
- [x] **Phase 1: Ingestion & AI pipeline.** URL/text/file ingestion, GPT-4o classification, embeddings, auto-filing
- [x] **Phase 2: Knowledge graph.** Five edge types, Neo4j sync, interactive graph view, chat assistant
- [ ] **Hybrid search.** Elasticsearch BM25 + pgvector with reciprocal rank fusion (in progress on the `fix/issue-resolutions` branch)
- [ ] **Semantic retrieval for chat.** Use vector search instead of keyword matching to build chat context
- [ ] **Ecosystem.** Mobile app, browser extension, WhatsApp/Telegram bots, Notion/Obsidian sync

---

## 👥 Team

- **Hemanthkumar Bhat** ([@Aesthetic002](https://github.com/Aesthetic002))
- **Sathish Dath**
- **Ramakrishna**
