# Chunking

There are three strategies:

1. Fixed-size chunking: Splits documents based on token count, optionally with overlap. Simple and predictable.
2. Semantic chunking: Splits content according to semantic boundaries. Better suited to documents containing distinct topics.
3. Hierarchical chunking: Searches smaller child chunks for retrieval precision and returns broader parent context when appropriate.

## Tables and figures in parsed content

### Context Expansion 

AWS Bedrock is implementing automatic context expansion for pages containing tables or figures, regardless of your selected chunking strategy (except no chunking)

#### What problem is it solving
During chunking, a table may be split into multiple chunks, limiting or even eliminating our ability to accurately answer questions that require table-wide context, such as determining the maximum value of a specific column.

#### How is the problem being solved
It still creates small chunks and uses their embeddings for similarity search. However, it attaches the broader context to those chunks during ingestion.

The important distinction is:
- Embedding and searching: Small chunk.
- Returning and generating: Full table or page context.
It is conceptually similar to parent-child retrieval, even if you selected fixed-size chunking.

You might receive fewer results than requested, since multiple chunks may belong to the same table.

#### character limitation
AWS only attaches the broader context if it contains no more than 10,000 characters.

Also pay attention that your configured maximum chunk size is not necessarily the maximum size of a returned retrieval result.
