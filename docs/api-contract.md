# API Contract

## Overview

This document describes the REST APIs exposed by the FinRAG Portfolio Intelligence Assistant.

The APIs are grouped into two categories:

- RAG Service APIs (FastAPI)
- Portfolio Backend APIs (Spring Boot)

---

# 1. Health Check

## Endpoint

```
GET /health
```

### Description

Checks whether the RAG service is running.

### Response

```json
{
  "status": "healthy"
}
```

---

# 2. Ingest Sample Documents

## Endpoint

```
POST /ingest/sample-documents
```

### Description

Loads all sample financial documents from the `sample-data/documents` folder and stores them in the database.

### Response

```json
{
  "documents_ingested": 5,
  "chunks_created": 42,
  "status": "success"
}
```

---

# 3. List Documents

## Endpoint

```
GET /documents
```

### Description

Returns all uploaded documents.

### Response

```json
[
  {
    "id": 1,
    "title": "Portfolio Risk Policy",
    "documentType": "Risk Policy"
  }
]
```

---

# 4. Search Documents

## Endpoint

```
POST /search
```

### Description

Performs semantic search using vector embeddings.

### Request

```json
{
  "query": "What is sector concentration?",
  "top_k": 5
}
```

### Response

```json
{
  "results": [
    {
      "chunkId": 15,
      "source": "portfolio_risk_policy.md",
      "score": 0.91
    }
  ]
}
```

---

# 5. Ask Assistant

## Endpoint

```
POST /ask
```

### Description

Answers portfolio-related questions using Retrieval-Augmented Generation (RAG).

### Request

```json
{
  "userId": "demo-user-1",
  "question": "Why is my portfolio risky?"
}
```

### Response

```json
{
  "answer": "Your portfolio has high exposure to the Banking sector.",
  "citations": [
    {
      "source": "portfolio_risk_policy.md",
      "section": "Sector Concentration"
    }
  ],
  "confidence": "high",
  "disclaimer": "Educational analysis only. This is not financial advice."
}
```

---

# Spring Boot Portfolio Backend API

The FastAPI RAG service will consume the following endpoint from the Spring Boot backend.

## Endpoint

```
GET /api/portfolio/snapshot/{userId}
```

### Description

Returns a snapshot of the user's current portfolio.

### Response

```json
{
  "userId": "demo-user-1",
  "totalValue": 125000,
  "holdings": [
    {
      "symbol": "ALPHA",
      "sector": "Banking",
      "quantity": 20,
      "currentPrice": 510
    }
  ]
}
```

---

# Future APIs

The following endpoints may be added later:

- POST /documents/upload
- DELETE /documents/{id}
- POST /evaluation/run
- GET /evaluation/report
- GET /query-history