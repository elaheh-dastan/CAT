# Graph RAG
Graph RAG is an architecture that uses a graph of entities and their relationships to retrieve relevant information, rather than relying exclusively on semantic similarity between text chunks.

The main problem it solves is that traditional vector-based RAG is good at finding similar information but is not necessarily good at connecting information distributed across multiple documents.

## Why traditional RAG is sometimes insufficient
Imagine you are building an internal insurance assistant with three documents:

- Document A: John purchased insurance policy P123 in 2023.
- Document B: Policy P123 is governed by the Gold insurance plan.
- Document C: The Gold insurance plan covers dental surgery up to €5,000.

The user asks:

Does John's insurance cover dental surgery?

Traditional RAG

<img width="1212" height="900" alt="traditional-rag" src="https://github.com/user-attachments/assets/5c2cd2aa-5e78-4b3e-9a2d-cd1bbec4f4d5" />

Document B may have low semantic similarity to the original question, despite being essential to answering it. The LLM would then lack the evidence connecting John's policy to dental coverage.

## Multi-Hop Retrieval
We represent knowledge as interconnected entities.

<img width="660" height="600" alt="graph-rag-represent" src="https://github.com/user-attachments/assets/bd540f1e-6b25-4272-94ce-cb051f4edd12" />

This is one of the primary advantages of Graph RAG.
