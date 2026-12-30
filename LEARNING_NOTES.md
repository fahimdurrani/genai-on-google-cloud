# GenAI on Google Cloud — Learning Record & Production Notes

A living record of hands-on builds, core chapter takeaways, and production "zero room for error" guardrails.

---

## Chapter 1: Foundation Models, Prompting & Agent Anatomy

### What I Built (`chapter-1/colabs/ch1_practice.ipynb`)
1. Benchmarked `thinking_config` (`MINIMAL` → `HIGH`) for latency vs. thought-token cost.
2. Steered tone & policy with `system_instruction` + multi-turn few-shot `contents`.
3. Locked output into guaranteed JSON using a Pydantic `BaseModel` schema (`Literal`).
4. Wired a real multi-step Agent Loop (Model + Tools + State + `MAX_AGENT_STEPS` Orchestration).

### Core Concepts Proved
- Save `HIGH` thinking for hard problems; use `MINIMAL` for fast, high-volume tasks.
- Put few-shot examples in `contents` for one-off classifiers, and inside `system_instruction` for multi-turn chatbots.
- Use **RAG / Tools** for changing facts, **Schemas** for strict formatting, and **Fine-tuning** only for specialized style/skills.
- LLMs never run code directly—your Python loop runs the tools and feeds results back into `state`.
- Production agents always need hard step caps (`MAX_AGENT_STEPS`) and rate limits so loops can't run wild.

### Production Deep Dive: Runaway Agent Loops (`while True:` is Forbidden)
An unbounded agent loop (`while True:`) in a notebook is annoying; in an automated backend it can cause a multi-thousand-dollar bill or a self-inflicted outage within minutes.

#### Where It Turns Catastrophic
- **Event-Driven Autoscaling (Pub/Sub + Cloud Run)**: A burst of 1,000 queued events spawns 1,000 concurrent agent containers. A stuck loop on a frontier model with `HIGH` thinking multiplies ~$0.50/5-min by 1,000x + Pro pricing → **$2,000+ every 5 minutes** ($24,000+/hr).
- **Quadratic Context Growth (`state.append`)**: Because every agent turn re-sends the entire `state` history, cumulative input tokens grow quadratically ($O(N^2)$) until hitting the 1M-token context ceiling (crossing into higher >200k long-context pricing tiers along the way).
- **Agent-to-Agent Webhook Ping-Pong**: Agent A writes to Slack/Jira/DB → webhook triggers Agent B → triggers Agent A. Per-agent step caps (`max_steps=5`) **do not** stop cross-service event loops!
- **Expensive or Mutating Tools Inside the Loop**: Often worse than LLM token spend—e.g., triggering unpartitioned BigQuery scans ($6.25/TB per tool call), paid 3rd-party APIs, duplicate customer emails/refunds, or exhausting Postgres connection pools.
- **Shared Quota Starvation (Self-DDoS)**: Stuck background workers consume 100% of a GCP project's Vertex AI Tokens-Per-Minute (TPM) quota, causing `429 RESOURCE_EXHAUSTED` errors for live customer traffic.

#### Mandatory Production Circuit Breakers
1. **Hard Step Cap (`for step in range(MAX_STEPS):`)**: Never write `while True:`. Cap every ReAct loop (typically 5–15 steps) and fail closed/escalate if exceeded.
2. **Per-Run Token & Wall-Clock Budget**: Track cumulative `usage_metadata.total_token_count` inside the loop and enforce strict request timeouts (e.g., Cloud Run timeout + SDK HTTP timeout).
3. **Tool Idempotency & Blast-Radius Limits**: Mutating tools must require idempotency keys (or human-in-the-loop approval for high-stakes actions), and data tools (like BigQuery) must set `maximum_bytes_billed`.
4. **Loop Prevention on Event Buses**: Tag agent-authored events/comments (`actor: bot` / correlation IDs + hop count TTL) and drop self-triggered webhooks at ingress.
5. **Quota Isolation & GCP Billing Alerts**: Separate batch/background agents into their own GCP project (or separate Vertex AI quota pool) from latency-sensitive user traffic, with automated GCP Budget Alerts.

---

## Chapter 2: Data Readiness, Document Processing & RAG

### What I Built
1. **Lab 01 (`01_data_exploration_bigquery.ipynb`)**: Scouted BigQuery schemas (`INFORMATION_SCHEMA`), audited null completeness, and profiled article length distributions to pick RAG chunking bounds.
2. **Lab 02 (`02_document_processing.ipynb`)**: Extracted PDF/image metadata directly from GCS (`gs://`) via Gemini multimodal, chunked text with sentence-boundary overlap, and explored BigQuery + Document AI (`ML.PROCESS_DOCUMENT`).
3. **Lab 03 (`03_embeddings_vector_search.ipynb`)**: Generated 768-dim embeddings (`text-embedding-005`), measured cosine similarity, wired a live BigQuery `CLOUD_RESOURCE` connection (`vertex_ai_conn`), and ran `ML.GENERATE_EMBEDDING` + `VECTOR_SEARCH` in SQL.
4. **Lab 04 (`04_rag_context_assembly.ipynb`)**: Assembled grounded RAG prompts with `[Source | Section]` citations, context-budget caps, similarity thresholds, and out-of-scope refusal guardrails.
5. **Lab 05 (`05_vertex_ai_rag_engine.ipynb`)**: Provisioned a managed Vertex AI RAG Corpus (`RagManagedDb` + `text-embedding-005`), auto-ingested & chunked GCS files (`rag.import_files`), and grounded Gemini via `VertexRagStore` retrieval tools.
6. **Lab 06 (`06_enterprise_rag_knowledge_engine.ipynb`)**: Built a 2-tier Enterprise RAG Knowledge Engine—batch unstructured-to-structured JSON extraction & sentence embedding in **BigQuery** (`ML.GENERATE_TEXT`, `ML.GENERATE_EMBEDDING`), low-latency operational serving in **Cloud SQL for PostgreSQL + `pgvector` (HNSW)** via `cloud-sql-python-connector`, and an autonomous **Google ADK** Financial Analyst agent (`LlmAgent` + `Runner`), then cleaned up Cloud SQL & BigQuery resources.
7. **Lab 07 (`07_graph_rag_spanner.ipynb`)**: Extracted `(Node) ─[Relationship]─▶ (Node)` Knowledge Graphs from raw text into **Cloud Spanner Graph** (`LLMGraphTransformer` + `SpannerGraphStore`), combined `COSINE_DISTANCE` vector entity resolution (`KgNode`) with GQL graph traversal (`SpannerGraphQAChain`), wired a multi-agent **ADK** fallback to live **Google Search**, and tested **Vertex AI Agent Engine (`AdkApp`)** locally.
8. **Lab 08 (`08_agentic_rag_mcp_adk.ipynb`)**: Decoupled Spanner GraphRAG into a standalone **MCP (Model Context Protocol v2) Streamable HTTP Server** (`MCPServer` + `@mcp.tool()`), connected an **ADK `LlmAgent`** over HTTP via `MCPToolset` with zero database code inside the agent, and cleaned up both the local MCP server and Cloud Spanner instance.

### Core Concepts Proved
- Never assume a table schema—verify columns, check empty/null rows, and filter out "too short" stubs and "too long" unchunked docs before embedding.
- Chunk overlap (`overlap=200`) preserves context across split sentences; metadata attached per chunk enables filtered search later.
- **Document AI vs. Embedding Models**: Document AI only turns messy PDFs into clean text/fields; `text-embedding-005` only turns clean text into 768-number vectors; math/DBs (`VECTOR_SEARCH`) compute similarity/distance.
- **Python vs. BigQuery SQL RAG**: Use **BigQuery SQL** for heavy offline/batch parsing & vector search over 100K–100M rows; use **Python** for live interactive chat assembly, Pydantic schemas, streaming, and Agent loops.
- **`TOP_K` Shortlist vs. Final Judge**: Vector search is just a fast librarian narrowing 1M chunks down to `TOP_K` candidates; **Gemini is the final judge** reading all `TOP_K` chunks to pick the real answer (if `TOP_K` is too small, broad words like `"RAG"` can crowd out the real answer at `#4`—solved in production via Hybrid Search + Re-ranking).
- **Why Not Dump Everything into a 1M-Token Window?**: Long context works great for `<30` shared pages, but enterprise data needs RAG for **1,000x lower cost**, **~1s latency**, **>1M-token scale**, **row-level user permissions**, and avoiding **"Lost in the Middle" context noise/outdated policy collisions**.
- **DIY RAG vs. Managed Vertex AI RAG Engine**: DIY gives full custom chunking/filtering/DB control; Vertex AI RAG Engine eliminates chunking/embedding/index plumbing for fast deployment (watch out for regional co-location of `VertexRagStore` + model endpoint and cap/stream long responses!).
- **2-Tier Enterprise Data Architecture (BigQuery vs. Cloud SQL Postgres vs. Cloud Spanner)**:
  - **BigQuery** = analytical warehouse for massive batch crunching (~1–3s query spin-up).
  - **Cloud SQL for PostgreSQL** = Google-managed Postgres with `pgvector` (HNSW nearest-neighbor index) + `google_ml_integration` for millisecond operational lookups; `cloud-sql-python-connector` + `SQLAlchemy` connection pools (`engine`) keep warm IAM-encrypted tunnels open without IP whitelisting or manual SSL certs.
  - **Cloud Spanner (`Spanner Graph`)** = globally distributed, horizontally scalable operational DB with a native Property Graph engine (`GQL`), storing SQL tables + vectors + relationship graphs in one place.
- **GCP "Data\*" Movement Cheat Sheet**:
  - **Datastream** = `Cloud SQL ──▶ BigQuery` (one-way CDC log replication *into* BigQuery).
  - **Dataform** = `BigQuery ──▶ BigQuery` (Git + DAG + SQL assertions *inside* BigQuery, like `dbt`).
  - **Dataflow** = `Anywhere ──▶ Python/AI/Streaming ──▶ Anywhere` (e.g. `BigQuery ──▶ Vertex AI Embeddings ──▶ Cloud SQL`, or 24/7 Pub/Sub/Kafka streams).
- **Google ADK Mapped to DIY Chapter 1 Loop**:
  - Tool (`def knowledge_lookup(...)`) = Python function + docstring/type hints Gemini reads.
  - `LlmAgent` = `model` + `instruction` + `tools=[...]`.
  - `InMemorySessionService` = multi-user `state` memory; `Runner` = automatic tool-calling loop streaming events (`event.is_final_response()`) as `Runner` invokes your tool and your tool queries Cloud SQL.
- **Hybrid GraphRAG (Why Vector + Graph Beats Either Alone)**:
  - *Pure Graph* fails when users type nicknames (*"Larry Page"*) instead of exact node IDs (*"Lawrence Edward Page"*).
  - *Pure Vector* fails when the fact chunk uses pronouns (*"He has also invested..."*) or requires multi-hop relationships.
  - *Hybrid GraphRAG* uses **Vectors** to resolve fuzzy wording to canonical entities (`KgNode`), then **Graph GQL** (`MATCH (p)-[:INVESTMENT]->(o)`) for exact relationship traversal.
- **MCP (Model Context Protocol = "USB-C for AI Tools")**:
  - Wrapping data tools in a standalone MCP HTTP server (`MCPServer` + `@mcp.tool()`) decouples database logic from agent code so *any* agent (`ADK` via `MCPToolset`, microservices, IDEs) can discover and call tools over standard HTTP.
- **Always Set Explicit `thinking_budget=0` on Extraction/RAG Pipelines**:
  - Wrapper libraries (like LangChain `ChatVertexAI` / `LLMGraphTransformer`) leave Gemini 3 thinking uncapped by default, turning a 4.7s extraction into a 2+ minute hidden token burn ($2,000+ wasted per 100K docs!).

### Production Deep Dive: Verifying PDF Extraction Quality & How Document AI Works
1. **3-Layer Extraction Verification (Before Embedding at Scale)**:
   - **Layout Parsers + Confidence Thresholds**: Never pay a chat LLM to re-type 90-page PDFs word-for-word. Use Document AI Layout/Form Parsers and auto-flag blocks/entities with confidence `< 0.85` for human review (HITL).
   - **Golden Set Retrieval Eval (20–50 SME Questions)**: Test tricky PDF spots (tables, footnotes, multi-column text) and measure **Hit Rate / Recall@K** before indexing 10,000 docs.
   - **Data Sanity Checks**: Flag suspiciously short extractions (e.g., a 20-page PDF yielding `< 200` chars = broken scan/OCR).
2. **How Document AI Parses & Scores Internally**:
   - **Stage 1 — Vision + OCR**: Detects character/word bounding boxes (`x, y` pixel coordinates) on rendered page images, producing per-token recognition probabilities.
   - **Stage 2 — Spatial Layout Transformer (DocFormer / LayoutLM-style)**: Combines **3 signals at once**—*text tokens + 2D `(x, y)` coordinates + visual page pixels*—to reconstruct reading order, multi-column flows, headers, and table rows/cells.
   - **Stage 3 — Entity Tagging & Calibrated Confidence Score (`0.0–1.0`)**: Classifies spans (e.g., `contract_value`, `effective_date`) and combines OCR clarity + entity classification probability (`softmax`) into a calibrated `confidence` score per field.
