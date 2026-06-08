# LLM Design: RAG Pipeline

## Problem

Design a retrieval augmented generation system that answers user questions using private documents.

## Functional Requirements

- Ingest documents.
- Retrieve relevant context for a user question.
- Generate an answer grounded in retrieved context.
- Return sources or citations when possible.

## Non-Functional Requirements

- Answers should be relevant and grounded.
- Latency and cost should be controlled.
- Unsafe or unsupported answers should be reduced.

## High-Level Design

```mermaid
flowchart LR
  Docs["Documents"] --> Chunking["Chunking"]
  Chunking --> Embed["Embedding Model"]
  Embed --> VectorDB["Vector Database"]
  User["User Question"] --> Retriever["Retriever"]
  Retriever --> VectorDB
  Retriever --> Rerank["Optional Reranker"]
  Rerank --> Prompt["Prompt Builder"]
  Prompt --> LLM["LLM"]
  LLM --> Validate["Output Validation"]
  Validate --> Answer["Answer with Sources"]
```

## Key Design Choices

- Chunk documents before embedding.
- Store embeddings in a vector database.
- Retrieve top-k chunks for each question.
- Optionally rerank chunks before generation.
- Validate the answer before returning it.

## Risks

- Bad chunking can lose important context.
- Retrieval may return irrelevant chunks.
- The model can hallucinate even with context.
- Long context increases latency and cost.

## Monitoring

- Retrieval quality.
- Answer groundedness.
- Latency.
- Cost per request.
- User feedback.
- Unsafe or unsupported answer rate.

## Simple English Summary

> I would use RAG when the answer depends on private or changing documents. The system first retrieves relevant context, then gives that context to the LLM. The main risks are bad retrieval, hallucination, latency, and cost. I would add evals, validation, and user feedback to monitor answer quality.
