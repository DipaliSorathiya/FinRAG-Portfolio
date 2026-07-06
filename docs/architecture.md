# System Architecture

## Overview

FinRAG Portfolio Intelligence Assistant is a production-style Retrieval-Augmented Generation (RAG) application that combines a traditional backend system with modern AI capabilities.

The application extends an existing **Spring Boot Stock Portfolio Management System** by introducing a dedicated **FastAPI RAG Service** responsible for document retrieval, semantic search, and AI-powered question answering.

Instead of allowing a Large Language Model (LLM) to answer questions solely from its pretrained knowledge, the system retrieves relevant financial documents and portfolio information before generating a response. This approach improves answer accuracy, transparency, and explainability.

---

# High-Level Architecture

```text
                    +----------------------+
                    |        User          |
                    +----------+-----------+
                               |
                               | HTTP Request
                               |
                               v
            +-----------------------------------------+
            | Spring Boot Portfolio Backend           |
            |-----------------------------------------|
            | • Authentication (JWT)                 |
            | • Buy/Sell APIs                        |
            | • Holdings                             |
            | • Transactions                         |
            | • Portfolio Snapshot API               |
            +------------------+----------------------+
                               |
                               | Portfolio Data
                               |
                               v
            +-----------------------------------------+
            | FastAPI RAG Service                     |
            |-----------------------------------------|
            | • Document Ingestion                   |
            | • Document Chunking                    |
            | • Embedding Generation                 |
            | • Semantic Search                      |
            | • Prompt Construction                  |
            | • Citation Generation                  |
            | • AI Response Generation               |
            +------------------+----------------------+
                               |
                  +------------+------------+
                  |                         |
                  |                         |
                  v                         v
      PostgreSQL + pgvector           OpenAI API
      -----------------------         ----------------
      • Documents                    • Embeddings
      • Chunks                       • LLM Responses
      • Embeddings
      • Query Logs
      • Metadata
```

---

# Component Responsibilities

## 1. User

The user interacts with the application by asking portfolio-related questions.

Example questions:

- Why is my portfolio risky?
- Explain my banking sector exposure.
- What does the risk policy say about diversification?
- Which document supports this answer?

The user never communicates directly with the AI model or the database.

---

## 2. Spring Boot Portfolio Backend

### Responsibility

This service manages all portfolio-related business logic.

It already contains:

- User Authentication
- Holdings
- Buy APIs
- Sell APIs
- Portfolio Management
- Transaction History
- Swagger Documentation

### Why it exists

This backend is the system of record for portfolio data.

The RAG service should never maintain its own copy of user holdings because doing so would create duplicated business logic and inconsistent data.

Instead, the RAG service requests a read-only portfolio snapshot whenever needed.

Typical API:

```text
GET /api/portfolio/snapshot/{userId}
```

---

## 3. FastAPI RAG Service

### Responsibility

This service is responsible for all AI-related functionality.

Its responsibilities include:

- Loading financial documents
- Parsing Markdown files
- Chunking documents
- Generating embeddings
- Performing semantic search
- Building prompts
- Calling the OpenAI API
- Returning cited responses
- Applying financial safety guardrails

This service does **not** manage portfolio transactions.

It focuses entirely on Retrieval-Augmented Generation.

---

## 4. PostgreSQL + pgvector

### Responsibility

The PostgreSQL database stores:

- Documents
- Chunk metadata
- Vector embeddings
- Query logs
- Evaluation results

The pgvector extension enables vector similarity search directly inside PostgreSQL.

Instead of searching by keywords, the system searches by semantic meaning.

Example:

User query:

> Why is my portfolio concentrated?

The system retrieves chunks discussing:

- Sector concentration
- Diversification
- Single-stock exposure

even if those exact words are not present.

---

## 5. OpenAI

### Responsibility

OpenAI provides two core AI capabilities.

### Embedding Model

Converts document chunks into high-dimensional vectors.

These vectors are stored inside PostgreSQL.

Example:

```
Document

↓

Embedding Model

↓

1536-dimensional vector

↓

Stored in pgvector
```

---

### Large Language Model

The language model receives:

- User question
- Portfolio snapshot
- Retrieved document chunks

and generates:

- Context-aware explanation
- Source citations
- Risk flags
- Confidence score
- Disclaimer

The model never receives the complete document corpus.

Only retrieved context is provided.

This keeps responses grounded in relevant information.

---

# Request Flow

The following sequence describes how a typical user request is processed.

## Step 1

The user submits a question.

Example:

```
Why is my portfolio heavily exposed to banking?
```

---

## Step 2

The Spring Boot backend retrieves the user's portfolio snapshot.

Example:

- Holdings
- Sector allocation
- Current portfolio value
- Transaction summary

---

## Step 3

The FastAPI RAG service receives:

- User question
- Portfolio snapshot

---

## Step 4

The RAG service performs semantic search.

It searches PostgreSQL for the most relevant document chunks.

---

## Step 5

The retrieved chunks are combined with the portfolio snapshot.

A structured prompt is created.

---

## Step 6

The prompt is sent to OpenAI.

The model generates a grounded response.

---

## Step 7

The FastAPI service validates the response.

It adds:

- citations
- confidence level
- disclaimer
- risk flags

---

## Step 8

The final response is returned to the user.

---

# Data Flow

```
User Question
      │
      ▼
Spring Boot Backend
      │
Portfolio Snapshot
      │
      ▼
FastAPI RAG Service
      │
Semantic Search
      │
      ▼
PostgreSQL + pgvector
      │
Relevant Chunks
      │
      ▼
Prompt Construction
      │
      ▼
OpenAI
      │
Generated Answer
      │
      ▼
FastAPI Response
      │
      ▼
User
```

---

# Why Two Services?

Separating the system into two independent services follows the **Single Responsibility Principle** and makes the architecture easier to maintain and scale.

## Spring Boot Backend

Responsible for:

- Portfolio management
- Authentication
- Transactions
- Business rules
- REST APIs

## FastAPI RAG Service

Responsible for:

- AI workflows
- Document ingestion
- Embeddings
- Semantic retrieval
- Prompt engineering
- LLM interactions

### Benefits

- Independent deployment
- Easier testing
- Technology flexibility (Java + Python)
- Better scalability
- Clear separation of business logic and AI logic
- Easier maintenance

---

# Why PostgreSQL + pgvector?

Several vector databases are available, but PostgreSQL with pgvector is a practical choice for this project.

### Advantages

- Open source
- Easy Docker deployment
- Familiar SQL interface
- Stores structured and vector data together
- Supports vector similarity search
- Suitable for small to medium RAG applications
- Easy integration with SQLAlchemy

Using PostgreSQL also reduces operational complexity because only one database system is required.

---

# Future Improvements

The current architecture is intentionally designed as a Minimum Viable Product (MVP).

Potential future enhancements include:

- Replace local Markdown documents with PDF ingestion.
- Add OCR support for scanned financial reports.
- Integrate real-time market news.
- Support multiple embedding providers.
- Add Redis caching for frequently asked questions.
- Implement asynchronous ingestion pipelines.
- Add document versioning.
- Introduce hybrid search (keyword + semantic search).
- Deploy services using Kubernetes.
- Add monitoring with Prometheus and Grafana.
- Implement role-based access control (RBAC).
- Add support for local LLMs such as Llama or Mistral.
- Build a web interface using React or Streamlit.

---

# Summary

The FinRAG Portfolio Intelligence Assistant demonstrates how a traditional backend system can be enhanced with Retrieval-Augmented Generation to deliver explainable, context-aware, and trustworthy AI responses.

By separating portfolio management from AI processing, the architecture remains modular, scalable, and aligned with modern enterprise software design principles.