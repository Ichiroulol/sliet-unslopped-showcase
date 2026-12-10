# Architecture overview

SLIET Unslopped is a full-stack Next.js web application deployed on Vercel. It combines an automated notice ingestion pipeline, an evidence-backed AI assistant named Nyan (also labeled SLIET AI in the interface), student community boards, and a real-time campus group chat inside a single codebase backed by PostgreSQL, Upstash Redis, and object storage.

![SLIET Unslopped high-level system architecture](../assets/diagrams/system-architecture.png)

## Application structure

The application uses the Next.js App Router to serve server-rendered pages and API route handlers from one repository. Pages handle layout and initial server-side data loading, while API routes delegate business logic to domain modules covering notices, document processing, exam result parsing, retrieval-augmented generation (RAG), community discussions, group chat, and user profiles.

On mobile viewports, the shell switches to a thumb-zone bottom navigation bar (`MobileBottomNav`), a compact top bar, native filter sheets, and keyboard-safe full-height layouts (`useVisualViewport`) for Ask Nyan and Campus Group Chat.

Before requests reach pages or API routes, a request proxy enforces canonical host redirects and checks request origins on state-changing API calls. Shared helpers handle session verification, optional institutional email verification, bounded request body parsing, and distributed rate limiting (via Upstash Redis / Vercel KV, with an in-memory fallback for local development).

## Notice and document ingestion

Official SLIET announcements on `sliet.ac.in` frequently arrive as WordPress posts linking to PDF circulars, including scanned image PDFs. A scheduled background job polls the official site for new or updated posts and runs them through an ingestion pipeline.

```mermaid
flowchart LR
    Poll["Scheduled poll of sliet.ac.in"] --> Fetch["Validate URL and fetch PDF"]
    Fetch --> Archive["Archive PDF in Cloudflare R2"]
    Archive --> Text["Extract digital text per page"]
    Text --> ScanCheck{"Low-text scanned pages?"}
    ScanCheck -->|"No"| Redact["Redact email, phone, and Aadhaar PII"]
    ScanCheck -->|"Yes"| OCR["Transcribe scanned pages (Gemini)"]
    OCR --> Redact
    Redact --> Index["Chunk and embed into PostgreSQL + pgvector"]
    Index --> Analyze["Summarize notice, audience, and deadlines"]
```

1. External URLs are validated and fetched with safety checks against private network addresses, IP pinning, redirect hop limits, file size limits, and PDF file headers before any processing happens.
2. Original PDFs are archived in Cloudflare R2 so students can still open documents even if official links change or go down.
3. Digital text is extracted page by page using a PDF parser. If a page contains too little extractable text (typical of scanned circulars), only that subset of pages is sent to Gemini for multimodal transcription into Markdown.
4. Personal information such as non-`sliet.ac.in` email addresses, Indian phone numbers, and Aadhaar-formatted numbers is redacted during PDF chunking and before notice analysis.
5. An LLM extraction step summarizes each notice, identifies target departments, programmes, or semesters, and pulls out structured deadlines that students can export as `.ics` calendar files.
6. Exam result PDFs can also be parsed into structured PostgreSQL tables (sheets, student records, subject grades, and academic programme mappings) so Nyan can query result data directly.

## Nyan RAG pipeline

Nyan answers questions about SLIET Longowal and the SLIET Unslopped platform using retrieved institutional evidence, structured exam result tables, and optional live web search.

```mermaid
flowchart TD
    Ask["Authenticated user question + thread history"] --> Plan{"LLM turn planner"}
    Plan -->|"Converse or out-of-scope"| FastReply["Direct reply or refusal (skips retrieval)"]
    Plan -->|"SLIET search"| Cache{"In-memory cache hit for user, scope, and index version?"}
    Cache -->|"Hit"| Out["Stream answer + numbered citations (SSE)"]
    Cache -->|"Miss"| Parallel["Parallel lookup: hybrid pgvector/FTS, exam results DB, optional web search"]
    Parallel --> LLM["Grounded SSE synthesis (Gemini)"]
    LLM --> Gaps["Cite matched sources or state unverified gaps"]
    Gaps --> Out
```

When a signed-in user submits a question, the backend loads recent messages and any rolling summary for the active chat thread, then runs an LLM turn planner (`planTurn`). Casual conversation receives a direct reply in that same call, and off-topic prompts are refused without touching embeddings or the database. Institutional questions proceed through retrieval and synthesis:

1. On a warm server instance, repeated questions for the same user, academic scope, and retrieval index version can be served from an in-memory cache that invalidates automatically when new notices bump the index version.
2. On a cache miss, Nyan runs retrieval steps in parallel: generating a 768-dimensional Gemini query embedding for PostgreSQL hybrid search (`pgvector` cosine similarity plus full-text keyword ranking), querying structured exam result tables when the planner flags `needs_results`, and running Brave Search with a soft fetch deadline when `needs_web` is set or local coverage is weak.
3. Public SLIET documents and notices remain readable by every student (only `admin_only` and `quarantined` records are excluded). When a student has completed their academic profile (programme, department, trade, semester, and batch), matching chunks receive a small ranking boost instead of hiding general campus notices.
4. For exam result queries, Nyan loads a live catalog of indexed result sheets, trade codes, academic programmes, semesters, and sessions from PostgreSQL, builds a Zod-validated query plan (`records`, `sheet_catalog`, or `stats`), and runs parameterized SQL queries to answer lookups by registration number, name, subject code, backlogs, or toppers.
5. External web results from Brave Search are separated into official SLIET domains (`sliet.ac.in`) and validated public HTTPS pages (checked against private-network addresses).
6. Gemini streams the final answer over Server-Sent Events (SSE) using only the supplied source excerpts and attaches numbered citations (`[1]`, `[2]`) linking back to the underlying documents. Uncited factual answers are rejected, and if the evidence does not confirm a detail, Nyan states what could not be verified. After the turn completes, the exchange is saved to the thread and the rolling thread summary refreshes when needed.

## Community boards and campus group chat

SLIET Unslopped separates persistent campus discussions from fast-moving live chat.

Community boards (`Academics & Examinations`, `General Campus`, `Hostel & Campus Life`, and `Placements, Internships & Events`) live in PostgreSQL. Threads are publicly readable, while signed-in users can post, comment, vote, and report content. New official notices also sync into the relevant boards so students can discuss circulars in context.

Campus Group Chat (`GC`) gives signed-in users a single real-time room. Neon Realtime pushes live message, reaction, and read-state updates to active participants, while image and file attachments upload directly to Cloudflare R2 using presigned URLs. Moderation actions and message audit logs are recorded with a scheduled retention cleanup job (`gc-audit`) that removes expired audit records and archived audit media after their retention window (defaulting to one year).

## Authentication and access control

User accounts are managed through Better Auth with Google OAuth sign-in. Google sign-in is sufficient to use Nyan, Community boards, and Campus Group Chat. Completing an academic profile personalizes notice matching and Nyan's retrieval ranking, while `@sliet.ac.in` email verification (via one-time passcodes sent through Resend) is an optional institutional verification step.

## Data and infrastructure summary

Neon PostgreSQL (accessed through Drizzle ORM) holds relational data, parsed exam result tables, AI chat threads, full-text search indexes, and vector embeddings in one database. Upstash Redis (via Vercel KV) backs distributed rate limiting and locks. Cloudflare R2 stores archived official PDFs and group chat attachments. Google Gemini powers turn planning, embeddings, selective PDF transcription, notice structuring, and streaming grounded answer generation, while Brave Search supplies live web fallback. The Next.js app and scheduled cron jobs run on Vercel.
