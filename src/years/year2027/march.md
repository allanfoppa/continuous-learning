---
layout: month
title: March
permalink: /2027/march/
---

## Focus: RAG Fundamentals

The month ends with an end-to-end RAG implementation using pgvector and an initial set of 30 questions with expected answers.

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Embeddings and semantic search: models, similarity, dimensions, and cost | Script that indexes and searches 100 documents |
| 2 | Ingestion and chunking: PDF, Markdown and HTML parsing, chunking strategies, and metadata | Idempotent ingestion pipeline |
| 3 | Vector databases: pgvector, HNSW parameters and trade-offs, metadata filters, and index interaction | Semantic search with pgvector exposed through a NestJS API |
| 4 | Context-aware generation: prompt assembly, citations, unanswerable responses, and retrieval metrics | End-to-end RAG with 30 questions, Recall@K, and MRR baseline |

### Reference Materials

- pgvector documentation
- RAG chapters in *AI Engineering* by Chip Huyen
- Pinecone and Weaviate search concepts
- Embedding provider documentation selected in January
