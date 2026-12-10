# SLIET Unslopped

An independent student-built campus platform for **Sant Longowal Institute of Engineering and Technology (SLIET)**. It puts official notices, academic deadlines, peer discussions, real-time campus chat, and a citation-backed AI assistant in one web application.

Live product: [https://sliet.xyz](https://sliet.xyz)

Built for current SLIET students across ICD (Integrated Certificate & Diploma), Undergraduate, Postgraduate, and Ph.D. programmes, plus prospective applicants looking for verified institute information.

![SLIET Unslopped homepage](assets/screenshots/homepage.png)

## The problem

Official announcements at SLIET are published on `sliet.ac.in` as scattered WordPress posts linking to PDF circulars, many of which are multi-page or scanned documents. Students often have to open each PDF manually to figure out whether a circular applies to their programme, department, semester, or hostel. Meanwhile, exam questions, hostel updates, and placement discussions get split across informal messaging groups where useful answers disappear quickly.

## The solution

SLIET Unslopped puts official circulars and student communication in one place:

1. Automated notice ingestion collects circulars from `sliet.ac.in`, archives the original PDFs, extracts summaries and target groups, and turns deadlines into downloadable `.ics` calendar events.
2. Academic profile filtering lets students personalize notices by qualification, department, trade, and semester.
3. Nyan (labeled SLIET AI on the homepage and in the assistant header) answers SLIET questions using indexed official documents, structured exam result tables, and live web search, streaming replies with clickable citations.
4. Community boards and Campus Group Chat (`GC`) separate long-lived academic threads from real-time daily conversation.

## Product walkthrough

### Official Notice Centre

![SLIET Notice Centre](assets/screenshots/notice-centre.png)

The Notice Centre aggregates circulars from `sliet.ac.in`, archives attached PDFs in object storage so links stay reachable, and surfaces structured metadata including issuing office, dates, and target audience. All visitors can switch between `All campus` and `For me`, filter circulars (including through a native filter sheet on mobile), and export extracted deadlines to a calendar as `.ics` files. Signed-in users can also mark circulars as read and save items for later.

### Nyan (SLIET AI): Evidence-backed campus assistant

![Nyan SLIET AI assistant](assets/screenshots/ai-assistant.png)

Nyan answers questions about SLIET notices, examinations, semester results, admissions, fees, hostels, and campus policies for signed-in users. It retrieves relevant passages from indexed circulars, structured exam result tables, and official SLIET pages, streams the reply over Server-Sent Events (SSE), and attaches numbered citations (`[1]`, `[2]`) that link directly to the underlying source. Conversations persist in threads with rolling summaries so follow-up questions keep context across turns.

### Student community boards

![SLIET Student Community](assets/screenshots/campus-community.png)

Community boards organize student discussions into four topic areas: `Academics & Examinations`, `General Campus`, `Hostel & Campus Life`, and `Placements, Internships & Events`. Threads are publicly readable so prospective and current students can browse past answers, while signing in with Google lets users post, comment, and vote. New official notices also sync into the corresponding board so students can ask follow-up questions in context.

### Mobile experience and Campus Group Chat

<p align="center">
  <img src="assets/screenshots/mobile-view.png" alt="SLIET Unslopped mobile view" width="340" />
</p>

The mobile layout uses a thumb-zone bottom navigation bar, a compact header, and keyboard-safe full-height views (backed by `useVisualViewport`) for Ask Nyan and Campus Group Chat, plus mobile filter sheets and board chips. The app can also be installed as a PWA. For day-to-day campus conversation, signed-in users have access to Campus Group Chat (`GC`), a single real-time room with reactions, read receipts, a mobile message action sheet, and file sharing backed by moderation reporting and bounded audit-log retention. Public guides for admissions, semester results, and placements are also available for search visitors.

## Technical architecture

SLIET Unslopped is a full-stack Next.js App Router application deployed on Vercel, using modular backend services over a unified Neon PostgreSQL database, Upstash Redis / Vercel KV for distributed rate limiting, and Cloudflare R2 object storage.

![SLIET Unslopped high-level system architecture](assets/diagrams/system-architecture.png)

1. The Next.js App Router handles server-rendered pages and API route handlers behind a request proxy that enforces canonical host redirects and origin checks on mutating requests.
2. Backend domain modules separate notice polling, PDF ingestion, structured exam-result parsing, RAG retrieval and synthesis, community discussions, real-time group chat, and profile management.
3. Neon PostgreSQL (via Drizzle ORM) stores relational records, structured exam result sheets, chat threads, full-text search indexes, and `pgvector` document embeddings in a single database.
4. Upstash Redis (via Vercel KV / Upstash REST env config) handles distributed rate limiting and locks, with an in-memory fallback for local development.
5. Neon Realtime streams live messages, reactions, and read-state updates to Campus Group Chat clients.
6. Cloudflare R2 archives official PDF circulars permanently and stores group chat media via presigned upload URLs.
7. Scheduled cron endpoints poll `sliet.ac.in` for new notices and purge expired Campus Group Chat moderation audit records and archived audit media.
8. Better Auth manages Google OAuth sessions, while Resend delivers one-time passcodes for optional `@sliet.ac.in` email verification.

For a fuller breakdown of component boundaries and data flows, see [Architecture overview](docs/architecture-overview.md).

## AI engineering: Nyan

Nyan uses a retrieval-augmented generation (RAG) pipeline built around institutional SLIET documents and structured exam result tables so answers stay grounded in verifiable sources.

```mermaid
flowchart TD
    Q["Student question + thread history"] --> Plan{"LLM turn planner"}
    Plan -->|"Converse or out-of-scope"| Direct["Direct reply or refusal (skips retrieval)"]
    Plan -->|"SLIET search"| Cache{"In-memory cache hit for user, scope, and index version?"}
    Cache -->|"Yes"| ReturnCached["Stream cached answer with citations"]
    Cache -->|"No"| Parallel["Parallel lookup: pgvector + full-text search, exam results DB, optional web search"]
    Parallel --> Synthesis["Grounded SSE synthesis (Gemini)"]
    Synthesis --> Gaps["Cite matched sources or state unverified gaps"]
```

1. Scheduled ingestion fetches new circulars from `sliet.ac.in`, validates and archives PDFs in Cloudflare R2, and extracts text page by page.
2. When a PDF contains scanned pages with little selectable text, only those pages are batched to Google Gemini for multimodal transcription into Markdown.
3. Personal details such as non-`sliet.ac.in` email addresses, Indian phone numbers, and Aadhaar-formatted numbers are redacted during PDF chunking and before notice analysis.
4. Incoming questions, along with recent thread messages and a rolling thread summary, go through an LLM turn planner first. The planner either replies directly to casual conversation, refuses out-of-scope requests, or outputs a rewritten search query with flags for live web search and structured exam-result lookup.
5. For search turns, Nyan checks a version-keyed in-memory cache first. On a miss, it runs retrieval in parallel: hybrid search inside PostgreSQL (`pgvector` semantic similarity plus full-text keyword matching, with a ranking boost when chunks match the student's academic profile), structured SQL lookup against parsed exam result tables via a live database catalog, and Brave Search web fallback with a soft fetch deadline when needed.
6. Gemini streams the final answer over SSE strictly from the retrieved excerpts and maps numbered citations back to the source URLs. If the retrieved evidence does not confirm a date, figure, or policy, Nyan states what could not be verified.

## Technology stack

| Layer | Technologies | Role in the project |
| --- | --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Lucide | Server-rendered pages, mobile-first navigation and sheets, streaming Q&A, boards, and chat UI |
| Backend & Auth | Next.js Route Handlers, Zod, Better Auth, Resend, Upstash Redis | API endpoints, strict input validation, distributed rate limiting, Google OAuth sessions, and optional SLIET email verification |
| Database & Realtime | Neon PostgreSQL, Drizzle ORM, `pgvector`, Neon Realtime | Relational persistence, structured exam result tables, hybrid semantic + keyword search, and live group chat updates |
| AI & Search | Vercel AI SDK, Google Gemini API, Brave Search API | Turn planning, query/document embeddings, selective OCR, notice summarization, streaming grounded Q&A, and live web fallback |
| Documents & Storage | `unpdf`, `pdf-lib`, Cloudflare R2 (`@aws-sdk/client-s3`) | Digital PDF parsing, page subsetting for scanned OCR, and S3-compatible object storage |
| Infrastructure & Testing | Vercel, Vercel Cron, Vitest | Hosting, scheduled notice polling and audit cleanup jobs, and unit/UI test suites |

## Engineering decisions and challenges

Several architectural trade-offs shaped the implementation:

1. Storing relational data, structured exam results, full-text indexes, and `pgvector` embeddings in one PostgreSQL database instead of running a separate vector store.
2. Combining `pgvector` semantic search with PostgreSQL full-text search, and applying student profile attributes as a ranking boost so students can still query general campus notices.
3. Running multimodal OCR selectively on scanned PDF pages while keeping text-based PDFs on a fast parser path.
4. Using an LLM-first turn planner with persistent thread summaries and a live database catalog for structured exam-result queries, paired with SSE streaming and version-keyed caching.
5. Running local retrieval, structured result lookups, and soft-deadlined live web search in parallel so external fetches do not stall grounded answers.
6. Separating persistent Community boards in PostgreSQL from real-time Campus Group Chat (`GC`) over Neon Realtime with distributed rate limiting and bounded moderation audit retention.

Each decision, its rationale, and its trade-offs are documented in [Engineering decisions](docs/engineering-decisions.md).

## My contribution

I independently designed, built, and deployed SLIET Unslopped end to end:

- Product design and responsive UI architecture across the homepage, Notice Centre, Nyan streaming Q&A interface, community boards, real-time group chat, mobile navigation and sheets, and informational guides.
- Relational database modeling and migrations in Drizzle ORM for notices, deadlines, document chunks, parsed exam results, AI chat threads, community moderation, and group chat audit logs.
- Backend domain logic for scheduled `sliet.ac.in` polling, hybrid digital/OCR PDF processing, exam-result parsing, PII redaction, `.ics` calendar export, distributed rate limiting, and REST/SSE APIs.
- Nyan's RAG orchestration pipeline (LLM turn planning, profile-boosted hybrid retrieval, structured exam-result lookup, live web fallback, SSE streaming, and citation mapping) built on PostgreSQL `pgvector`, PostgreSQL full-text search, Google Gemini, and Brave Search.
- Authentication integration with Better Auth (Google OAuth) and optional `@sliet.ac.in` email OTP verification via Resend, plus production deployment on Vercel, Neon, Upstash Redis, and Cloudflare R2.

Core infrastructure primitives (vector similarity indexing, full-text ranking, LLM inference and embeddings, OAuth session handling, distributed rate limiting, and realtime transport) come from PostgreSQL with `pgvector`, Google Gemini, Better Auth, Upstash Redis, and Neon Realtime.

## Future improvements

Planned areas for further iteration (not yet implemented):

- Automated evaluation datasets for measuring Nyan retrieval quality and citation accuracy across SLIET query categories.
- Opt-in browser push or email reminders for upcoming department-specific deadlines.
- Expanded student academic utilities such as structured syllabus and timetable lookups.

## Links and repository notice

- Live application: [https://sliet.xyz](https://sliet.xyz)
- GitHub profile: [https://github.com/Ichiroulol](https://github.com/Ichiroulol)

This repository is a public product and architecture overview containing documentation and sanitized visual assets only. The application source code is maintained separately in a private repository. SLIET Unslopped is an independent student project and is not the official website of Sant Longowal Institute of Engineering and Technology (`sliet.ac.in`).
