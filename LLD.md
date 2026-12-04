# Low-Level Design

## API routes
- `GET /`: serves the browser interface.
- `GET /health`: returns a health response.
- `POST /analyze`: accepts a PDF and returns its analysis result.
- `POST /compare`: accepts reference and actual PDFs and returns page-level comparison rows plus a session ID.
- `POST /chat/index`: accepts supported documents and indexing options; returns a session ID and index details.
- `POST /chat/query`: accepts a question and, by default, requires a session ID. It returns the answer, session ID, configured `k` value, and engine label.

## Analysis
PDF text is extracted with PyMuPDF. The analysis module requests structured metadata and summary output and parses it against a schema. It can attempt output repair. A Groq fallback is initialized for analysis when Groq is configured and the primary provider is not already Groq; if model processing still fails, the workflow can use heuristic extraction.

## Comparison
The comparator extracts text page by page, normalizes whitespace, and uses line-level differences to produce Added, Removed, Modified, or Unchanged results. It does not use an LLM to assess semantic importance.

## Chat indexing and retrieval
- Supported chat file types: PDF, DOCX, and TXT.
- Documents are split with a recursive character splitter; current defaults are 1,000-character chunks and 200-character overlap.
- Gemini embeddings are indexed in FAISS and saved under a session directory by default; session-based directories can be disabled.
- The retriever uses similarity search. The chat query route defaults to `k=5`; the response’s `k` field reports the configured retrieval count, not necessarily the number of chunks returned.
- The answer prompt directs the model to use retrieved context and admit when the answer is absent. The query route passes an empty history, so conversation context is not retained across requests.

## Runtime and configuration
The Docker image runs the FastAPI service with Uvicorn. Provider keys and model settings are loaded from configuration and environment settings. Gemini and Groq have configured per-call output limits; these are output caps, not total request budgets.

## Known implementation limits
- No authentication or per-user session authorization.
- Local FAISS loading uses pickle-backed index data; indexes should be treated as trusted application data.
- The CloudFormation deployment does not configure durable shared storage for uploads or indexes, so persistence across task replacement or scaling is not guaranteed.
- Existing tests cover selected comparison, model-loader, and route behavior; they are not an answer-quality benchmark.
- No measured latency, cost, or answer-quality metric is available.