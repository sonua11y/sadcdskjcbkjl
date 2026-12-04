# Product Requirements Document

## Product
AI-Powered Document Portal and Analysis System

## Purpose
A web application for analyzing PDFs, comparing two PDF versions, and asking questions about uploaded documents.

## Users
Users who need to review document content, identify changes between PDF versions, or find information across uploaded files.

## Core workflows
1. **PDF analysis:** Upload a PDF and receive structured metadata and a summary. Text is extracted before analysis; there is no OCR step.
2. **PDF comparison:** Upload reference and actual PDFs and view page-level text differences labeled Added, Removed, Modified, or Unchanged.
3. **Document chat:** Upload PDF, DOCX, or TXT files, create a local FAISS index, and ask questions answered from retrieved document passages.

## Functional requirements
- Provide a browser interface and FastAPI endpoints for the three workflows.
- Use session IDs to organize uploaded files and chat indexes.
- Split chat documents into configurable chunks; current defaults are 1,000 characters with 200-character overlap.
- Retrieve a configurable number of chunks; the chat endpoint’s default is five.
- Use Gemini embeddings for chat indexing and retrieval.
- Use the configured Gemini or Groq language model for chat. The analysis workflow has its own output-repair and fallback handling; chat does not use that same fallback chain.
- Return structured API responses for analysis, comparison, and chat.

## Constraints and limitations
- Uploaded documents and FAISS indexes are stored on disk.
- No OCR is performed, so scanned PDFs may not produce useful text.
- Comparison uses extracted page text and deterministic text differences; it does not assess semantic similarity or use an LLM.
- The chat endpoint currently supplies an empty chat history for each question; it does not retain multi-turn conversation context.
- The application does not implement user authentication or session ownership checks.
- Quality, latency, and cost have not been measured by a project evaluation. Configuration values, logs, and token limits are not measured performance results.