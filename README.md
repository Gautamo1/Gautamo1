![Gautam Kumar — AI engineering, backend systems, full-stack development](./assets/banner.svg)

I'm a Computer Science undergraduate at Chandigarh University, graduating in 2027. I build LLM applications, AI engineering systems and backend services, with an emphasis on retrieval, clear boundaries and tests that show what actually works.

**Portfolio:** [gautamo1.github.io](https://gautamo1.github.io) — case studies, architecture diagrams, testing evidence and stated limitations.

## Featured project

### HackRx6.0 — document Q&A API

**Problem:** answering questions about a specific policy or document should not mean pasting the whole file into a chat window. HackRx6.0 takes a public PDF, DOCX or EML URL and 1–50 questions, then answers from the most relevant passages in that document.

**How it works:** a FastAPI endpoint checks a Bearer token and a per-token rate limit, downloads the file through an SSRF guard that validates every redirect hop, and hashes the bytes with SHA-256. PostgreSQL caches the FAISS index as native FAISS bytes and the chunk text as JSONB, so the same content is not parsed or embedded twice. On a cache miss, the service extracts text, splits it into overlapping sentence chunks, embeds them with Gemini and builds a FAISS `IndexFlatL2`. Each question is embedded, searched, optionally reranked and answered by Gemini from the top two chunks.

**Verified:** 179 pytest tests pass locally with PostgreSQL; GitHub Actions CI passes on `main` with a PostgreSQL 16 service. Network and Gemini calls are mocked in tests, and live Gemini calls, real-world PDF/DOCX parsing and a public deployment are not verified.

<p align="center">
  <img src="./assets/hackrx-architecture.svg" alt="HackRx6.0 architecture: API client to FastAPI, guarded download, parser and chunker, Gemini embeddings with FAISS, PostgreSQL cache and Gemini answers" width="100%">
</p>

`Python` `FastAPI` `PostgreSQL` `FAISS` `Gemini API` `pytest` · [Case study](https://gautamo1.github.io/#/projects/hackrx6) · [Source](https://github.com/Gautamo1/HackRx6.0)

## More projects

2. **[SignalDesk](https://github.com/Gautamo1/signaldesk)** — research operations console for sources, a findings inbox, projects and structured briefs. React 19 and TypeScript on the front end, Express and PostgreSQL on the back end, with a simulated monitoring feed and PostgreSQL integration tests that refuse to run against non-test databases.
3. **[Multi-Agent Research Workflow](https://github.com/Gautamo1/multi-agent)** — LangGraph editorial workflow where a manager routes work between a researcher, writer, reviewer and editor, with a configurable revision cap, loop termination and a guarded page-fetch tool.
4. **[Policy RAG Pipeline](https://github.com/Gautamo1/rag_pipeline)** — FastAPI and React service for questions over policy documents, combining BGE embeddings and FAISS with BM25, plus SSRF checks and upload validation. The GPU answer path is not verified in CI.
5. **[Autonomous Software Agent](https://github.com/Gautamo1/autonomous-software-agent)** — bounded LangGraph coding-agent CLI using local Ollama models and MCP tools. Read-only tools run directly; other tool calls need explicit approval, and step and time limits bound each run.
6. **[Car Dealership Inventory System](https://github.com/Gautamo1/car-dealership)** — FastAPI, SQLAlchemy and React inventory and purchasing app with JWT auth and customer/admin roles. Public signup only creates customers; admins are provisioned through a CLI.

<p align="center">
  <img src="https://raw.githubusercontent.com/Gautamo1/Gautamo1.github.io/main/public/images/signaldesk.webp" alt="SignalDesk command center showing sources, a findings chart, priority alerts and an activity timeline" width="88%">
</p>

Also on the portfolio: [Claim Verifier](https://github.com/Gautamo1/Real-Time-Evidence-Based-Claim-Verification-Using-NLP-and-Live-Web-Retrieval) (live retrieval, Sentence-BERT filtering and DistilBERT NLI) and [ElectroHub](https://github.com/Gautamo1/electrohub) (electronics discovery and comparison with Express and PostgreSQL).

## Stack

- **AI and retrieval:** Python, Gemini API, LangGraph, LangChain, FAISS, Sentence-Transformers, BM25, Ollama, MCP
- **Backend and data:** FastAPI, PostgreSQL, Express, Node.js, SQLAlchemy, JWT, pytest
- **Frontend and tooling:** React, TypeScript, Tailwind CSS, Vite, Vitest, Git, GitHub Actions

## Connect

[Portfolio](https://gautamo1.github.io) · [GitHub](https://github.com/Gautamo1) · [LinkedIn](https://linkedin.com/in/dev-gautamkumar) · [Email](mailto:kumargautam802108@gmail.com)

*The portfolio case studies state what is verified, how it was tested and what remains unverified.*
