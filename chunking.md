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

#### why not embedding the whole table
If you embed the entire table as a single vector, that embedding represents the overall semantic meaning of the table. Specific information about an individual value may be diluted. So chunking still improves retrieval precision, even though it does not necessarily reduce the context passed to the LLM.

#### Including headers for each row
One reason not to include headers for each row is **embedding noise**, if the table contains many columns with lengthy headers, repeating every header in every chunk can dilute the distinctive semantic information. 

However, for most ordinary tables, I would include the headers in each row-level chunk, even when storing the full table in metadata. Headers improve semantic understanding during retrieval, while the full table provides context during generation.

**These two mechanisms are complementary, not redundant.**

#### conclusion
Amazon Bedrock Knowledge Bases automatically performs context expansion for eligible parsed pages containing tables or figures. It searches using chunk-level embeddings but can return the entire table or page instead of the matching chunk. This preserves structural relationships and reduces information loss. However, if I require precise row-level retrieval or strict control over context size, I would implement custom chunking using Lambda and disable Bedrock's built-in chunking.



Bedrock Knowledge Bases vs. custom RAG
