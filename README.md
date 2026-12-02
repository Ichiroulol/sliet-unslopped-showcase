# SLIET Unslopped

An independent student-built campus platform for **Sant Longowal Institute of Engineering and Technology (SLIET)**, bringing official notices, academic deadlines, peer discussions, real-time campus chat, and a citation-backed AI assistant into one web application.

Live product: [https://sliet.xyz](https://sliet.xyz)

Designed for current SLIET students across ICD (Integrated Certificate & Diploma), Undergraduate, Postgraduate, and Ph.D. programmes, as well as prospective applicants looking for verified institute information.

![SLIET Unslopped homepage](assets/screenshots/homepage.png)

## The problem

Official announcements at SLIET are published on `sliet.ac.in` as scattered WordPress posts linking to PDF circulars, many of which are multi-page or scanned documents. Students often have to open each PDF manually to figure out whether a circular applies to their programme, department, semester, or hostel. Meanwhile, exam questions, hostel updates, and placement discussions get split across informal messaging groups where useful answers disappear quickly.

## The solution

SLIET Unslopped centralizes official circulars and student communication in a single interface built around practical campus workflows:

1. Automated notice ingestion collects circulars from `sliet.ac.in`, archives the original PDFs, extracts summaries and target groups, and turns deadlines into downloadable `.ics` calendar events.
2. Academic profile filtering lets students personalize notices by qualification, department, trade, and semester.
3. Nyan (labeled SLIET AI on the homepage and in the assistant header) answers SLIET questions using indexed official documents and live web search, attaching clickable citations to every claim.
4. Community boards and Campus Group Chat (`GC`) separate long-lived academic threads from real-time daily conversation.

## Product walkthrough

### Official Notice Centre

![SLIET Notice Centre](assets/screenshots/notice-centre.png)

The Notice Centre aggregates circulars from `sliet.ac.in`, archives attached PDFs in object storage so links stay reachable, and surfaces structured metadata including issuing office, dates, and target audience. All visitors can switch between `All campus` and `For me` and export extracted deadlines to a calendar as `.ics` files, while signed-in users can also mark circulars as read and save items for later.

### Nyan (SLIET AI): Evidence-backed campus assistant

![Nyan SLIET AI assistant](assets/screenshots/ai-assistant.png)

Nyan answers questions about SLIET notices, examinations, admissions, fees, hostels, and campus policies for signed-in users. It retrieves relevant passages from indexed circulars and official SLIET pages, then attaches numbered citations (`[1]`, `[2]`) that link directly to the underlying source.

### Student community boards

![SLIET Student Community](assets/screenshots/campus-community.png)

Community boards organize student discussions into four topic areas: `Academics & Examinations`, `General Campus`, `Hostel & Campus Life`, and `Placements, Internships & Events`. Threads are publicly readable so prospective and current students can browse past answers, while signing in with Google lets users post, comment, and vote. New official notices also sync into the corresponding board so students can ask follow-up questions in context.

### Mobile-responsive experience and Campus Group Chat

<p align="center">
  <img src="assets/screenshots/mobile-view.png" alt="SLIET Unslopped mobile view" width="340" />
</p>

The interface adapts cleanly to mobile viewports and supports installation as a web app. For day-to-day campus conversation, signed-in users have access to Campus Group Chat (`GC`), a single real-time room with reactions, read receipts, and file sharing backed by moderation reporting and bounded audit-log retention. Public informational guides for admissions, semester results, and placements are also available for search visitors.

## Technical architecture

SLIET Unslopped is built as a full-stack Next.js App Router application deployed on Vercel, using modular backend services over a unified Neon PostgreSQL database and Cloudflare R2 object storage.

![SLIET Unslopped high-level system architecture](assets/diagrams/system-architecture.png)

1. The Next.js App Router handles server-rendered pages and API route handlers, sitting behind a lightweight request proxy that enforces canonical host redirects and origin checks on mutating requests.
2. Backend domain modules separate notice polling, PDF ingestion, RAG retrieval and synthesis, community discussions, real-time group chat, and profile management.
3. Neon PostgreSQL (via Drizzle ORM) stores relational records, full-text search indexes, and `pgvector` document embeddings in a single database.
4. Neon Realtime streams live messages, reactions, and read-state updates to Campus Group Chat clients.
5. Cloudflare R2 archives official PDF circulars permanently and stores group chat media via presigned upload URLs.
6. Scheduled cron endpoints poll `sliet.ac.in` for new notices and purge expired Campus Group Chat moderation audit records and archived audit media.
7. Better Auth manages Google OAuth sessions, while Resend delivers one-time passcodes for optional `@sliet.ac.in` email verification.

For a fuller breakdown of component boundaries and data flows, see [Architecture overview](docs/architecture-overview.md).

## AI engineering: Nyan

Nyan uses a retrieval-augmented generation (RAG) pipeline built around institutional SLIET documents so answers stay grounded in verifiable sources.

```mermaid
flowchart TD
    Q["Student question"] --> Intent{"Intent check"}
    Intent -->|"Small talk, off-topic, or ambiguous"| Direct["Direct response without retrieval"]
    Intent -->|"Institutional SLIET question"| Scope["Apply academic profile scope"]
    Scope --> Cache{"In-memory cache hit for user and scope?"}
    Cache -->|"Yes"| ReturnCached["Return cached answer with citations"]
    Cache -->|"No"| Embed["Generate query embedding (Gemini)"]
    Embed --> Hybrid["Hybrid search in PostgreSQL (pgvector + full-text)"]
    Hybrid --> Fallback{"Weak local evidence, recent info, or comparison?"}
    Fallback -->|"No"| Synthesis["Grounded synthesis (Gemini)"]
    Fallback -->|"Yes"| WebSearch["Live web search (Brave Search: official SLIET + public HTTPS)"]
    WebSearch --> Synthesis
    Synthesis --> Gaps["Cite matched sources or state unverified gaps"]
```

1. Scheduled ingestion fetches new circulars from `sliet.ac.in`, validates and archives PDFs in Cloudflare R2, and extracts text page by page.
2. When a PDF contains scanned pages with little selectable text, only those specific pages are batched to Google Gemini for multimodal transcription into Markdown.
3. Personal details such as non-`sliet.ac.in` email addresses, Indian phone numbers, and Aadhaar-formatted numbers are redacted during PDF chunking and before notice analysis.
4. Incoming user questions pass through an intent filter first so greetings, off-topic questions, and ambiguous queries are handled without running database vector searches.
5. For institutional questions, Nyan converts the query into an embedding and runs a hybrid search inside PostgreSQL combining `pgvector` semantic similarity and full-text keyword matching, filtered by the student's academic profile when available.
6. Repeated questions within the same user session and academic scope on a warm server instance can be served from an in-memory answer cache keyed to the retrieval index state.
7. When local indexed chunks do not cover a question, or when the user asks about recent events or comparisons with other institutes, Nyan falls back to live Brave Search queries with SLIET Longowal context, separating official SLIET portals from validated public HTTPS sources.
8. Gemini synthesizes the answer strictly from the retrieved excerpts and maps numbered citations back to the source URLs. If the retrieved evidence does not confirm a date, figure, or policy, Nyan states what could not be verified.

## Technology stack

| Layer | Technologies | Role in the project |
| --- | --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Lucide | Responsive server-rendered pages, interactive Q&A, boards, and chat UI |
| Backend & Auth | Next.js Route Handlers, Zod, Better Auth, Resend | API endpoints, input validation, Google OAuth sessions, and optional SLIET email verification |
| Database & Realtime | Neon PostgreSQL, Drizzle ORM, `pgvector`, Neon Realtime | Relational persistence, hybrid semantic + keyword search, and live group chat updates |
| AI & Search | Vercel AI SDK, Google Gemini API, Brave Search API | Query/document embeddings, selective OCR, notice summarization, grounded Q&A, and live web fallback |
| Documents & Storage | `unpdf`, `pdf-lib`, Cloudflare R2 (`@aws-sdk/client-s3`) | Digital PDF parsing, page subsetting for scanned OCR, and S3-compatible object storage |
| Infrastructure & Testing | Vercel, Vercel Cron, Vitest | Hosting, scheduled notice polling and audit cleanup jobs, and unit/integration test suites |

## Engineering decisions and challenges

Several architectural trade-offs shaped the implementation:

1. Storing relational data, full-text indexes, and `pgvector` embeddings in one PostgreSQL database instead of maintaining a separate vector store, keeping profile-scoped retrieval in a single query.
2. Combining `pgvector` semantic search with PostgreSQL full-text search so Nyan handles both paraphrased questions and exact circular codes or hostel names.
3. Running multimodal OCR selectively on scanned PDF pages while keeping text-based PDFs on a fast parser path.
4. Filtering intent before retrieval and using a scoped, index-versioned in-memory cache to avoid redundant model calls within a session.
5. Pairing pre-indexed circulars with a live web search fallback across official SLIET portals and validated public HTTPS sources so Nyan stays useful between scheduled polling runs.
6. Separating persistent Community boards in PostgreSQL from real-time Campus Group Chat (`GC`) over Neon Realtime with bounded moderation audit retention.

Each decision, its rationale, and its trade-offs are documented in [Engineering decisions](docs/engineering-decisions.md).

## My contribution

I independently designed, built, and deployed SLIET Unslopped end to end:

- Product design and UI architecture across the homepage, Notice Centre, Nyan Q&A interface, community boards, real-time group chat, and informational guides.
- Relational database modeling and migrations in Drizzle ORM for notices, deadlines, document chunks, community moderation, and group chat audit logs.
- Backend domain logic for scheduled `sliet.ac.in` polling, hybrid digital/OCR PDF processing, PII redaction, `.ics` calendar export, and REST APIs.
- Nyan's RAG orchestration pipeline (intent filtering, profile-scoped hybrid retrieval flow, live web fallback, and citation mapping) built on top of PostgreSQL `pgvector`, PostgreSQL full-text search, Google Gemini, and Brave Search.
- Authentication integration with Better Auth (Google OAuth) and optional `@sliet.ac.in` email OTP verification via Resend, plus production deployment on Vercel, Neon, and Cloudflare R2.

Core infrastructure primitives (vector similarity indexing, full-text ranking, LLM inference and embeddings, OAuth session handling, and realtime transport) come from PostgreSQL with `pgvector`, Google Gemini, Better Auth, and Neon Realtime.

## Future improvements

Planned areas for further iteration (not yet implemented):

- Automated evaluation datasets for measuring Nyan retrieval quality and citation accuracy across SLIET query categories.
- Opt-in browser push or email reminders for upcoming department-specific deadlines.
- Expanded student academic utilities such as structured syllabus and timetable lookups.

## Links and repository notice

- Live application: [https://sliet.xyz](https://sliet.xyz)
- GitHub profile: [https://github.com/BhavyaJyotiSingh](https://github.com/BhavyaJyotiSingh)
- LinkedIn: `[Add LinkedIn URL]`
- Contact: `[Add contact email]`

This repository is a public product and architecture showcase containing documentation and sanitized visual assets only. The application source code is maintained separately in a private repository. SLIET Unslopped is an independent student project and is not the official website of Sant Longowal Institute of Engineering and Technology (`sliet.ac.in`).
