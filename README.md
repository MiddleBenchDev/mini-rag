# mini-rag

A RAG (Retrieval-Augmented Generation) application that lets you upload documents, ask questions about them, and get grounded answers with inline citations. Built with React, TypeScript, Supabase, pgvector, and Gemini.

## What it does

- Upload `.md` and `.txt` documents through the Documents panel
- Documents are split into topic-based chunks and embedded as 768-dimensional vectors using Gemini (`gemini-embedding-2`)
- Vectors are stored in Postgres with the `pgvector` extension
- Ask questions in natural language — semantic search finds the most relevant chunks, and the model answers using only your documents
- Answers include clickable citation markers (`[1]`, `[2]`, …) that reveal the exact source chunk underneath
- Sample documents included in `demo-docs/northwind/` (a fictional company handbook: travel policy, IT helpdesk guide, and more)

## Project structure

```
mini-rag/
├── src/
│   ├── main.tsx              # React entry point
│   ├── App.tsx               # App layout: Documents panel + Chat panel
│   ├── index.css             # Tailwind v4 styles + theme colors (dark/light)
│   ├── api.ts                # Supabase client and backend function wrappers
│   └── components/
│       ├── Documents.tsx     # Left panel: upload box + document list
│       └── Chat.tsx          # Right panel: chat messages + citation chips
├── demo-docs/
│   ├── northwind/            # Sample company handbook documents
│   └── globest/              # Second company documents (multi-tenant examples)
├── .env                      # Environment variables (gitignored — never commit)
├── vite.config.ts            # Vite + React + Tailwind v4
├── tsconfig.json
├── package.json
└── README.md
```

## How the workflow works

### 1. Document ingestion
1. You upload a `.md` or `.txt` file from the Documents panel.
2. `src/api.ts` → `uploadDocument()` calls the `ingest` Edge Function with the file name and text.
3. The `ingest` function splits the document into chunks using heading-aware markdown splitting, embeds all chunks in one batched call to Gemini's `gemini-embedding-2` model, and stores them in Postgres with `pgvector`.

### 2. Asking a question (RAG loop)
1. You type a question in the Chat panel.
2. `src/api.ts` → `askQuestion()` calls the `chat` Edge Function.
3. The `chat` function embeds your question using the same Gemini embedding model, then finds the closest chunks by cosine distance using the `match_chunks()` database function.
4. The top chunks are numbered `[1]`, `[2]`, … and passed as context to Gemini with a strict system prompt: answer only from the provided context, cite sources inline, and say "I don't know" if the answer isn't in your documents.
5. The answer returns with citation markers. Clicking a citation chip reveals the source chunk underneath.

## Setup

### Prerequisites
- A [Supabase](https://supabase.com) project
- A [Google AI Studio](https://aistudio.google.com) API key for Gemini

### Step 1 — Environment variables

Your `.env` file already exists and is gitignored. It needs three values:

```
VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_<your-publishable-key>
GEMINI_API_KEY=<your-gemini-api-key>
```

> **Never share or commit `.env`.** It is already listed in `.gitignore` (`*.env.*` and `.env` are excluded). The Supabase publishable key is safe in the browser — it can only do what you explicitly grant to the `anon` role. The Gemini key is used server-side by Edge Functions only.

Where to get each value:

| Key | Where to get it |
|-----|----------------|
| `VITE_SUPABASE_URL` | Supabase dashboard → Settings → API → Project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase dashboard → Settings → API → `anon public` key |
| `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com) → Get API key |

### Step 2 — Database setup

In the Supabase SQL Editor, run your schema (tables, `match_chunks()` function, pgvector extension, and grants for the `anon` role).

### Step 3 — Deploy Edge Functions

Deploy three Edge Functions in your Supabase project (**Edge Functions → Deploy a new function → Via Editor**):

| Function | Purpose |
|----------|---------|
| `embed` | Text → 768-number vector via Gemini |
| `ingest` | File → chunks → embeddings → database |
| `chat` | Question → retrieve → answer with citations |

After deploying each function, open its **Settings** tab and turn **off** "Verify JWT with legacy secret", then save.

Add `GEMINI_API_KEY` as a secret in **Edge Functions → Secrets**.

### Step 4 — Run the app

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Upload documents and start asking questions.

## Live demo

Deployed at: [https://rag-by-mbd.netlify.app/](https://rag-by-mbd.netlify.app/)

## Keys and secrets summary

| Key | Where it lives | How it's used |
|-----|---------------|---------------|
| `VITE_SUPABASE_URL` | `.env` (frontend, gitignored) | Connects the browser to your Supabase project API |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | `.env` (frontend, gitignored) | Authenticates frontend requests as the `anon` role |
| `GEMINI_API_KEY` | `.env` + Supabase Edge Functions → Secrets | Authenticates Edge Function calls to Gemini (server-side only) |

None of these are your database password or a direct PostgreSQL connection string. The frontend talks to Supabase's REST API; the Edge Functions handle Gemini calls on Supabase's servers.

## Tech stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4
- **Backend:** Supabase Edge Functions (Deno), `@supabase/supabase-js`
- **Database:** Postgres + `pgvector` extension
- **Embeddings:** Gemini `gemini-embedding-2` (768 dimensions)
- **Answers:** Gemini
