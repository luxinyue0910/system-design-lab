# RAG Evaluation Notes

RAG systems need evaluation because a fluent answer can still be wrong.

## Eval Set

The eval set should include:

- Common user questions.
- Edge cases.
- Questions with no answer in the documents.
- Previously observed failure cases.

## Metrics

- Relevance: does the answer address the question?
- Groundedness: is the answer supported by retrieved context?
- Citation quality: do sources match the answer?
- Refusal correctness: does the system refuse when it lacks support?
- Latency and cost.

## Regression Testing

Every prompt, retrieval, chunking, or model change can affect quality. Keep a regression set so old failures do not come back.

## Simple English

> I would not only test whether the answer sounds good. I would check whether it is grounded in the retrieved documents. I would keep common cases, edge cases, and past failures in the eval set.
