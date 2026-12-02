# Engineering decisions

Building SLIET Unslopped meant making practical trade-offs for an undergraduate-built production app running on managed cloud services and bounded API quotas. Below are the main design choices, why they were made, and what they trade off.

## 1. Storing relational data, full-text search, and vectors in PostgreSQL

Problem: Nyan needs both semantic search (matching meaning when students phrase questions differently from official circulars) and exact keyword matching (for notice codes, course names, and hostel numbers), filtered by a student's programme and semester.

Chosen approach: Use a single Neon PostgreSQL database with `pgvector` for semantic embeddings and PostgreSQL full-text search for keyword matching, alongside relational tables for notices, users, and community posts.

Why and trade-offs: Keeping everything in one database removes the operational overhead of syncing data across a separate vector store and relational database. Profile-based filtering happens in the same query as retrieval, so scoped results stay consistent with notice metadata. The trade-off is that scaling to millions of vectors later would require tuning or moving search to a dedicated vector engine, which is unnecessary at a single campus scale.

## 2. Hybrid retrieval instead of vector search alone

Problem: Pure vector search often struggles with institutional identifiers like subject codes, notice reference numbers, or hostel names, while pure keyword search misses paraphrased student questions.

Chosen approach: Combine `pgvector` similarity results and PostgreSQL full-text search results into a single ranked list before passing context to the language model.

Why and trade-offs: Merging both signals helps surface documents that match either conceptual meaning or exact campus terminology. The trade-off is slightly more complex query logic than single-index search, though it remains straightforward to maintain inside PostgreSQL.

## 3. Selective multimodal transcription for scanned PDFs

Problem: Many official circulars from `sliet.ac.in` are scanned image PDFs with no selectable text layer. Running multimodal OCR on every page of every PDF is slow and consumes significant model quota, while relying on standard text extraction alone misses scanned circulars completely.

Chosen approach: Extract digital text from every page first. Pages that already contain sufficient text stay on the fast text path; only pages with little or no extractable text are split out into smaller batches and sent to Gemini for transcription into Markdown.

Why and trade-offs: This keeps normal text PDFs free of vision-model calls while still making scanned circulars and tables searchable for Nyan and notice summaries. The trade-off is extra PDF preprocessing logic to merge digital and transcribed pages back in order, and handwritten or low-resolution scans can still contain illegible sections.

## 4. Intent filtering and scoped in-memory answer caching

Problem: Sending every user message through query embedding, database retrieval, and answer generation burns API quota and adds wait time even when a user says hello or asks an unrelated general question.

Chosen approach: Classify intent before retrieval so small talk, out-of-scope questions, and ambiguous queries receive immediate lightweight responses. For valid SLIET questions, use a bounded in-memory cache keyed by the user, recent conversation context, question, academic scope, and retrieval index version.

Why and trade-offs: Filtering intent early reserves embedding and retrieval work for institutional questions, and caching avoids repeating identical synthesis work within an active user session on a warm server instance. Because serverless instances do not share in-memory state, cache hits are local to each warm instance, and keying on the retrieval index version prevents stale replies after new notices are ingested.

## 5. Combining indexed documents with live web search

Problem: Pre-indexed documents give Nyan reliable source text and citations, but scheduled polling means very recent updates or comparison questions (such as comparing SLIET with another engineering institute) may not be in the local index yet.

Chosen approach: Search the local document index first, and fall back to Brave Search with SLIET Longowal context when local evidence is weak, the question is time-sensitive, or a comparison involves external institutes. Returned URLs are separated into official SLIET domains and validated public HTTPS sources.

Why and trade-offs: Local retrieval keeps most queries grounded in archived circulars with known provenance, while live search prevents the assistant from going stale between ingestion runs. The trade-off is that external web results depend on third-party search availability and page structure, so Nyan distinguishes official SLIET sources from external pages and states what could not be verified when evidence is missing.

## 6. Resilient external AI service integration

Problem: Both notice ingestion and Nyan depend on third-party AI APIs that enforce rate limits and can return transient errors during bursty traffic or large PDF batches.

Chosen approach: Wrap AI calls behind a shared integration layer that handles transient errors, quota limits, and fallback paths gracefully when non-critical AI steps fail.

Why and trade-offs: Centralizing AI error handling prevents a single quota error from breaking an entire notice ingestion run or leaving the UI stuck. It adds a thin layer of wrapper logic around the Vercel AI SDK, which is easy to adjust as usage grows.

## 7. Separating persistent Community Boards from real-time Campus Group Chat

Problem: Students need both permanent, searchable threads for recurring academic questions and a fast real-time chat room for daily campus coordination with media sharing and moderation oversight.

Chosen approach: Store Community boards in PostgreSQL as structured, publicly readable threads linked to official notices, while running Campus Group Chat (`GC`) over Neon Realtime with direct-to-R2 presigned media uploads and scheduled cleanup of expired moderation audit logs and archived audit media.

Why and trade-offs: Separating these two modes prevents important exam or hostel answers from getting buried in live chat while keeping `GC` responsive with reactions and read receipts. Keeping moderation audit logs on a bounded retention schedule (defaulting to one year) supports accountability without retaining deleted audit artifacts indefinitely.
