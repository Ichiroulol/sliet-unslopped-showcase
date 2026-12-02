# Architecture overview

SLIET Unslopped is a full-stack Next.js web application deployed on Vercel. It combines an automated notice ingestion pipeline, an evidence-backed AI assistant named Nyan (also labeled SLIET AI in the interface), student community boards, and a real-time campus group chat inside a single codebase backed by PostgreSQL and object storage.

![SLIET Unslopped high-level system architecture](../assets/diagrams/system-architecture.png)

## Application structure

The application uses the Next.js App Router to serve server-rendered pages and API route handlers from one repository. Pages handle layout and initial server-side data loading, while API routes delegate business logic to domain modules covering notices, document processing, retrieval-augmented generation (RAG), community discussions, group chat, and user profiles.

Before requests reach pages or API routes, a request proxy enforces canonical host redirects and checks request origins on state-changing API calls. Shared helpers handle session verification, optional institutional email verification, and basic rate limiting.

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

1. External URLs are validated and fetched with safety checks against private network addresses, file size limits, and PDF file headers before any processing happens.
2. Original PDFs are archived in Cloudflare R2 so students can still open documents even if official links change or go down.
3. Digital text is extracted page by page using a PDF parser. If a page contains too little extractable text (typical of scanned circulars), only that subset of pages is sent to Gemini for multimodal transcription into Markdown.
4. Personal information such as non-`sliet.ac.in` email addresses, Indian phone numbers, and Aadhaar-formatted numbers is redacted during PDF chunking and before notice analysis.
5. An LLM extraction step summarizes each notice, identifies target departments, programmes, or semesters, and pulls out structured deadlines that students can export as `.ics` calendar files.

## Nyan RAG pipeline

Nyan is designed to answer questions about SLIET Longowal and the SLIET Unslopped platform using retrieved institutional evidence.

```mermaid
flowchart TD
    Ask["Authenticated user question"] --> Intent{"Intent filter"}
    Intent -->|"Greeting, off-topic, or unclear"| FastReply["Immediate reply (skips retrieval)"]
    Intent -->|"SLIET-related"| Profile["Scope by academic profile"]
    Profile --> Cache{"In-memory cache hit for user and scope?"}
    Cache -->|"Hit"| Out["Return answer + numbered citations"]
    Cache -->|"Miss"| Search["Query embedding + PostgreSQL hybrid search (pgvector + full-text)"]
    Search --> Web{"Weak local evidence, recent info, or comparison?"}
    Web -->|"Yes"| Brave["Live web search (Brave Search: official SLIET + public HTTPS)"]
    Web -->|"No"| LLM["Grounded synthesis (Gemini)"]
    Brave --> LLM
    LLM --> Gaps["Cite matched sources or state unverified gaps"]
    Gaps --> Out
```

When a signed-in user submits a question, the backend runs an intent check first. Casual greetings, off-topic questions, and ambiguous prompts are handled directly without running query embeddings or database searches. Institutional questions proceed through retrieval and synthesis:

1. If the user has completed their academic profile (programme, department, trade, semester, and batch), those attributes filter retrieved chunks so answers stay relevant to their track.
2. Repeated questions within the same user session and academic scope on a warm server instance can return an in-memory cached answer, avoiding duplicate model calls while invalidating automatically if the document index version changes.
3. On a cache miss, the user's question is converted into an embedding vector via the Google Gemini API.
4. PostgreSQL searches indexed document chunks using both `pgvector` semantic similarity and built-in full-text keyword search, combining both result lists into one ranked set of sources.
5. If local indexed chunks do not have enough coverage, or if the question asks for recent status or a comparison with another university, Nyan falls back to Brave Search with SLIET Longowal context. Returned links are classified into official SLIET portals (`sliet.ac.in` domains) and public HTTPS pages (checked against private-network addresses).
6. Gemini generates the final answer using only the supplied source excerpts and attaches numbered citations (`[1]`, `[2]`) linking back to the underlying documents. If the evidence does not contain an answer, Nyan tells the user what could not be verified.

## Community boards and campus group chat

SLIET Unslopped separates persistent campus discussions from fast-moving live chat.

Community boards (`Academics & Examinations`, `General Campus`, `Hostel & Campus Life`, and `Placements, Internships & Events`) live in PostgreSQL. Threads are publicly readable, while signed-in users can post, comment, vote, and report content. New official notices also sync into the relevant boards so students can discuss circulars in context.

Campus Group Chat (`GC`) gives signed-in users a single real-time room. Neon Realtime pushes live message, reaction, and read-state updates to active participants, while image and file attachments upload directly to Cloudflare R2 using presigned URLs. Moderation actions and message audit logs are recorded with a scheduled retention cleanup job (`gc-audit`) that removes expired audit records and archived audit media after their retention window (defaulting to one year).

## Authentication and access control

User accounts are managed through Better Auth with Google OAuth sign-in. Google sign-in is sufficient to use Nyan, Community boards, and Campus Group Chat. Completing an academic profile personalizes notice matching and Nyan's retrieval scope, while `@sliet.ac.in` email verification (via one-time passcodes sent through Resend) is an optional institutional verification step.

## Data and infrastructure summary

Neon PostgreSQL (accessed through Drizzle ORM) holds relational data, full-text search indexes, and vector embeddings in one database. Cloudflare R2 stores archived official PDFs and group chat attachments. Google Gemini powers embeddings, selective PDF transcription, notice structuring, and grounded answer generation, while Brave Search supplies live web fallback. The Next.js app and scheduled cron jobs run on Vercel.
