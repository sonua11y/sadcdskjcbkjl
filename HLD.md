# High-Level Design

## Architecture
The application is a Python service built with FastAPI and Uvicorn. It serves a browser interface and exposes endpoints for PDF analysis, PDF comparison, document indexing, and document questions.

## Main components
- **API layer (`api/main.py`):** Accepts uploads and requests, invokes workflow modules, and returns JSON.
- **Document handling:** Uses PyMuPDF for PDF text extraction in analysis and comparison. Chat ingestion supports PDF, DOCX, and TXT through document loaders.
- **Analysis workflow:** Extracts PDF text, requests structured metadata and summary output from a language model, and parses the response. The structured-output parser can attempt to repair malformed output. If the primary model fails, the workflow can retry with Groq; if that also fails, it uses local heuristic extraction.
- **Comparison workflow:** Extracts text by page and compares normalized text to classify changes. Comparison is deterministic and does not use an LLM.
- **Chat ingestion and retrieval:** Splits documents into chunks, creates Gemini embeddings, stores vectors in FAISS, and retrieves matching chunks. Session-based directories are the default for chat indexing, but can be disabled.
- **RAG chain:** Includes a history-aware question-rewriting step and uses retrieved passages in the answer prompt. The current query endpoint passes an empty history, so conversation context is not retained between requests.
- **Model configuration:** Gemini is the default language-model provider; Groq can be selected as an alternative. Gemini embeddings are used for indexing and retrieval.
- **Deployment:** Docker packages the service. CloudFormation defines AWS ECR, ECS Fargate, Secrets Manager, and CloudWatch resources.

## Request flow
1. The browser sends an upload or question to FastAPI.
2. The relevant workflow extracts document text or loads a session index.
3. For chat, retrieved passages are supplied to the RAG chain before answer generation.
4. FastAPI returns the result to the browser.

## Storage and deployment boundaries
Uploads and FAISS indexes use local filesystem paths. The CloudFormation template does not configure durable shared storage for these files, so their availability across task replacement or scaling is not guaranteed. The service also does not provide account authentication or enforce that a session belongs to a particular user.