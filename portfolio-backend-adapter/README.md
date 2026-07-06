# FinRAG Portfolio Intelligence Assistant

An AI-powered Retrieval-Augmented Generation (RAG) application that extends a Stock Portfolio Management System with intelligent financial document retrieval, portfolio-aware question answering, semantic search, and source-cited responses.

The project demonstrates how modern AI applications can integrate traditional backend systems with Large Language Models (LLMs) to build trustworthy and explainable enterprise solutions.

---

# Project Overview

FinRAG Portfolio Intelligence Assistant is a production-style AI application that combines an existing Spring Boot stock portfolio backend with a Python-based RAG service.

Instead of relying solely on an LLM's internal knowledge, the assistant retrieves relevant financial documents, portfolio policies, transaction information, and portfolio holdings before generating responses. Every answer is grounded in retrieved context and includes citations to improve transparency and reliability.

The project is designed as an AI Engineering portfolio project and showcases backend integration, Retrieval-Augmented Generation, vector databases, semantic search, evaluation, and Docker-based deployment.

---

# Problem Statement

Investors often manage information across multiple systems:

- Portfolio holdings
- Buy/Sell transactions
- Financial policies
- Annual reports
- Market FAQs
- Investment guidelines

Searching through these documents manually is time-consuming and inefficient.

Traditional chatbots also struggle because they generate answers without access to private portfolio data or internal financial documents.

The goal of this project is to bridge that gap by combining portfolio data with document retrieval to provide accurate, explainable, and context-aware answers.

---

# Solution

FinRAG introduces a Retrieval-Augmented Generation (RAG) pipeline that:

- Ingests financial documents
- Chunks and indexes document content
- Generates vector embeddings
- Stores embeddings in PostgreSQL using pgvector
- Retrieves relevant document chunks through semantic search
- Combines retrieved context with portfolio information
- Generates answers using an LLM
- Returns source citations for every response
- Includes financial safety guardrails to avoid personalized investment advice

---

# Architecture

```
                User
                  │
                  ▼
      Spring Boot Portfolio Backend
                  │
        Portfolio Snapshot API
                  │
                  ▼
          FastAPI RAG Service
      ├── Document Ingestion
      ├── Chunking
      ├── Embedding Generation
      ├── Vector Search
      ├── Prompt Construction
      └── Answer Generation
                  │
                  ▼
      PostgreSQL + pgvector
                  │
                  ▼
          OpenAI Language Model
```

---

# Tech Stack

## Backend

- Java
- Spring Boot
- JWT Authentication
- REST APIs
- Swagger / OpenAPI

## AI Service

- Python
- FastAPI
- LangChain
- OpenAI API

## Database

- PostgreSQL
- pgvector

## Infrastructure

- Docker
- Docker Compose
- GitHub Actions

## Evaluation

- Ragas
- pytest

---

# Features

## Document Ingestion

- Upload financial documents
- Parse Markdown documents
- Store document metadata

---

## Intelligent Chunking

- Split documents into semantic chunks
- Preserve section headings
- Maintain document metadata

---

## Vector Embeddings

- Generate OpenAI embeddings
- Store embeddings in PostgreSQL using pgvector

---

## Semantic Search

- Retrieve relevant document chunks using vector similarity
- Support Top-K retrieval

---

## Portfolio-aware Retrieval

- Retrieve portfolio snapshot
- Combine holdings with retrieved financial documents

---

## Cited Responses

Every answer includes:

- Source document
- Section name
- Chunk ID

making responses explainable and verifiable.

---

## Financial Safety Guardrails

The assistant:

- Does not provide financial advice
- Does not recommend buying or selling stocks
- Does not predict future prices
- Responds only using retrieved context

---

## Evaluation

Evaluate the RAG pipeline using:

- Recall@K
- Context Precision
- Context Recall
- Faithfulness
- Citation Presence
- Latency

---

# Folder Structure

```
finrag-portfolio-intelligence/

├── docs/
├── sample-data/
│   ├── documents/
│   └── portfolios/
│
├── rag-service/
│   ├── app/
│   ├── requirements.txt
│   └── Dockerfile
│
├── portfolio-backend-adapter/
│
├── docker-compose.yml
├── README.md
├── .env.example
├── Makefile
└── .gitignore
```

---

# Local Setup

> **Coming Soon**

The setup guide will include:

- Docker installation
- PostgreSQL setup
- pgvector configuration
- OpenAI API configuration
- Environment variables
- FastAPI startup
- Spring Boot backend integration
- Running the complete RAG pipeline

---

# Future Roadmap

## Phase 1

- Project bootstrap
- Sample financial corpus
- Docker environment

---

## Phase 2

- Document ingestion
- Chunking
- Metadata storage

---

## Phase 3

- Embedding generation
- pgvector integration
- Semantic search

---

## Phase 4

- RAG question answering
- Portfolio-aware retrieval
- Source citations

---

## Phase 5

- Spring Boot integration
- Portfolio snapshot API

---

## Phase 6

- Evaluation framework
- Metrics dashboard
- Automated testing

---

## Phase 7

- Streamlit/React UI
- Authentication
- Production deployment
- Monitoring
- CI/CD pipeline

---

# Project Status

🚧 Work in Progress

This project is being developed as a 7-day production-style AI Engineering portfolio project. Each day introduces a new milestone, from repository setup to a fully functional Retrieval-Augmented Generation system integrated with a stock portfolio backend.

---

# License

This project is intended for educational and portfolio purposes.