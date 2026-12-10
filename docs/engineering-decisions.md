# Engineering decisions

Building SLIET Unslopped meant making practical trade-offs for an undergraduate-built production app running on managed cloud services and bounded API quotas. Below are the main design choices, why they were made, and what they trade off.

## 1. Storing relational data, exam results, full-text search, and vectors in PostgreSQL

Problem: Nyan needs semantic search (matching meaning when students phrase questions differently from official circulars), exact keyword matching (for notice codes, course names, and hostel numbers), and structured SQL lookups over semester exam results.

Chosen approach: Use a single Neon PostgreSQL database with `pgvector` for semantic embeddings, PostgreSQL full-text search for keyword matching, and normalized tables for notices, exam result sheets, chat threads, users, and community posts.

Why and trade-offs: Keeping everything in one database removes the operational overhead of syncing data across a separate vector store and relational database. Visibility rules and academic profile boosts happen in the same query as retrieval, so results stay consistent with notice metadata. The trade-off is that scaling to millions of vectors later would require tuning or moving search to a dedicated vector engine, which is unnecessary at a single campus scale.

## 2. Hybrid retrieval with profile boosting instead of hard profile walls

Problem: Pure vector search often misses institutional identifiers like subject codes, notice reference numbers, or hostel names, while pure keyword search misses paraphrased student questions. Earlier filtering by academic profile also risked hiding general hostel, admissions, or library notices from students who had not finished onboarding.

Chosen approach: Combine `pgvector` cosine similarity and PostgreSQL full-text search via Reciprocal Rank Fusion (RRF), exclude only `admin_only` and `quarantined` records, and apply student profile attributes (programme, department, trade, semester, batch) as a small ranking boost.

Why and trade-offs: Merging both search signals surfaces documents matching either meaning or exact campus terminology, and boosting instead of hard-filtering keeps general campus notices reachable for every student. The trade-off is slightly more complex ranking SQL than single-index search, though it remains straightforward to maintain inside PostgreSQL.

## 3. Selective multimodal transcription for scanned PDFs

Problem: Many official circulars from `sliet.ac.in` are scanned image PDFs with no selectable text layer. Running multimodal OCR on every page of every PDF is slow and consumes significant model quota, while relying on standard text extraction alone misses scanned circulars completely.

Chosen approach: Extract digital text from every page first. Pages that already contain sufficient text stay on the fast text path; only pages with little or no extractable text are split out into smaller batches and sent to Gemini for transcription into Markdown.

Why and trade-offs: Normal text PDFs stay free of vision-model calls while scanned circulars and tables still become searchable for Nyan and notice summaries. The trade-off is extra PDF preprocessing logic to merge digital and transcribed pages back in order, and handwritten or low-resolution scans can still contain illegible sections.

## 4. LLM-first turn planning, thread memory, and streaming SSE responses

Problem: Deterministic keyword rules struggled with multi-turn follow-up questions ("what about its hostel fees?"), while waiting for a full answer before sending anything back made cold RAG turns feel slow on mobile.

Chosen approach: Run an LLM turn planner (`planTurn`) with recent thread history and a rolling thread summary. Conversational replies return immediately from that single call; search turns run retrieval in parallel and stream grounded answers over Server-Sent Events (SSE) with key-rotation-safe first-chunk handling and a scoped, index-versioned in-memory cache.

Why and trade-offs: A single planner call handles follow-ups, query rewriting, out-of-scope refusals, and tool routing (`needs_web`, `needs_results`) without rigid regex rules, and SSE streaming cuts perceived latency while keeping an animated thinking state on the client. Because serverless instances do not share in-memory cache state, cache hits remain local to each warm instance, and keying on the retrieval index version prevents stale replies after new notices are ingested.

## 5. Structured SQL lookup for exam results using a live database catalog

Problem: Semester exam result PDFs are dense tables of registration numbers, subject grades, and SGPA values. Chunking them as plain text caused inaccurate lookups for specific students, subject codes, backlogs, or branch toppers.

Chosen approach: Parse exam result PDFs into normalized PostgreSQL tables and query them through a live database catalog (`academic_programs`, trade codes, semesters, exam sessions, and result sheets) paired with a Zod-validated LLM query plan (`records`, `sheet_catalog`, or `stats`).

Why and trade-offs: Loading the catalog dynamically from PostgreSQL avoids hardcoded branch or semester lists that go stale each term, and parameterized SQL returns exact counts, toppers, and student records. The trade-off is maintaining a parser for irregular PDF table layouts whenever the institute changes its result sheet format.

## 6. Parallel local retrieval and soft-deadlined live web search

Problem: Pre-indexed documents give Nyan reliable source text and citations, but scheduled polling means recent updates or comparison questions (such as comparing SLIET with another engineering institute) may not be in the local index yet. Running web search sequentially after database retrieval also added avoidable latency.

Chosen approach: Run local retrieval and Brave Search (when flagged by the planner) in parallel with a soft fetch deadline on external pages, separating returned URLs into official SLIET domains and validated public HTTPS sources.

Why and trade-offs: Parallel execution keeps response times predictable even when external sites are slow, while local retrieval keeps most queries grounded in archived circulars with known provenance. External results still depend on third-party search availability, so Nyan distinguishes official SLIET sources from external pages and states what could not be verified when evidence is missing.

## 7. Distributed rate limiting and resilient AI integration

Problem: Serverless instances do not share in-memory counters, and third-party AI APIs enforce strict rate limits and return transient errors during bursty traffic or large PDF batches.

Chosen approach: Back API rate limiting and concurrency locks with Upstash Redis (via Vercel KV / Upstash REST config, falling back to in-memory buckets in local development), and wrap Gemini calls behind a shared key-rotation layer that cools down keys returning quota or auth errors.

Why and trade-offs: Distributed counters prevent abuse across concurrent serverless instances, and centralized AI retry/rotation logic stops a single quota error from breaking a notice ingestion run or leaving an SSE stream stuck. The trade-off is an extra external dependency on Redis in production, handled by explicit unavailability errors where strict limits are required.

## 8. Separating persistent Community Boards from real-time Campus Group Chat

Problem: Students need both permanent, searchable threads for recurring academic questions and a fast real-time chat room for daily campus coordination with media sharing, mobile usability, and moderation oversight.

Chosen approach: Store Community boards in PostgreSQL as structured, publicly readable threads linked to official notices, while running Campus Group Chat (`GC`) over Neon Realtime with direct-to-R2 presigned media uploads, keyboard-safe mobile sheets, and scheduled cleanup of expired moderation audit logs and archived audit media.

Why and trade-offs: Separating these two modes keeps exam and hostel answers searchable instead of buried in live chat, while keeping `GC` responsive with reactions and read receipts. Keeping moderation audit logs on a bounded retention schedule (defaulting to one year) supports accountability without retaining deleted audit artifacts indefinitely.
