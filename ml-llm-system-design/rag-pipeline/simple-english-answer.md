# Simple English Answer

> I would use RAG because the system needs to answer based on private documents.
>
> First, I would ingest the documents. Then I would split them into chunks, create embeddings, and store them in a vector database.
>
> When the user asks a question, the system retrieves relevant chunks. Then it builds a prompt with the question and the retrieved context.
>
> The LLM generates an answer, but I would not trust it directly. I would add validation and return sources when possible.
>
> The main risks are bad retrieval, hallucination, latency, and cost.
>
> I would monitor retrieval quality, groundedness, user feedback, latency, and cost per request.
