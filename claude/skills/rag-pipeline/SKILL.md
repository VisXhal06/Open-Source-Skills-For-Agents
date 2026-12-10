---
name: rag-pipeline
description: Use when building or debugging retrieval-augmented generation, including chunking, embeddings, vector or hybrid search, reranking, metadata filters, citations, index freshness, or measuring retrieval quality.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# RAG Pipeline

Most RAG failures are retrieval failures. Get the right passages into context, prove it with metrics, then worry about the generation prompt.

## When to suggest this skill proactively

- Code that imports a vector store client or embedding API (`pgvector`, `faiss`, a hosted vector database, or a search engine with knn support).
- Files named `ingest.*`, `chunk*.py`, `embed*.ts`, `retriever.*`, `index_docs.*`.
- User phrases: "chat with our docs", "the bot makes things up", "it can't find the answer but it's in the PDF", "add citations", "knowledge base".
- Fixed-size chunking with no overlap or structure awareness; top-k pasted straight into a prompt.
- No retrieval metric exists, only end-answer vibes.

## Workflow

1. Collect 30-100 real questions with the doc passages that answer them (the retrieval golden set).
2. Inventory sources: formats, size, update rate, access control, and owners.
3. Parse to clean text with structure kept (headings, tables, lists, page numbers, URLs).
4. Chunk by structure, attach metadata, and store a stable chunk id and source hash.
5. Embed with a dedicated embedding model; index dense plus sparse (BM25) for hybrid search.
6. Retrieve wide (top 30-100), apply metadata and ACL filters, rerank to top 5-10.
7. Generate with an instruction to answer only from context and cite chunk ids; allow "not found".
8. Measure recall@k and MRR on the golden set, then answer faithfulness; iterate on the weakest stage.
9. Wire incremental ingestion and deletion so the index tracks the source of truth.

## Chunking defaults

| Content | Strategy | Size guide |
| --- | --- | --- |
| Prose docs, wikis | Split on headings, then paragraphs | 300-800 tokens, 10-15% overlap |
| API reference, FAQs | One entry or Q/A per chunk | Natural unit |
| Code | Split by function or class, include file path and signature | Natural unit |
| Tables | Keep table whole or row groups with header repeated | Under model limit |
| Transcripts, chats | Window by turn or time with speaker labels | 200-500 tokens |

- Prepend context to each chunk: document title, section path, date. This often beats bigger chunks.
- Store parent document id so you can expand to neighbors or the full section at answer time.

## Retrieval decisions

| Symptom | Fix |
| --- | --- |
| Misses exact terms, codes, names | Add BM25 and fuse with dense (reciprocal rank fusion) |
| Right doc, wrong passage | Smaller chunks plus parent expansion; add a reranker |
| Results from wrong tenant, product, or version | Metadata pre-filters, enforced server side |
| Vague user queries | Query rewriting or multi-query expansion; keep the original too |
| Multi-hop questions | Decompose into sub-queries, or iterative retrieval in an agent loop |
| Stale answers | Freshness metadata, recency boost, and deletion propagation |

Rerankers (cross-encoders or reranking APIs) are usually the highest-leverage single upgrade after hybrid search.

## Embeddings and index

- Use one embedding model per index; record model name and dimension in index metadata.
- Changing embedding model means a full re-embed into a new index, then swap an alias.
- Normalize vectors if the store expects cosine; pick HNSW for most cases, tune `ef` and `M` against recall.
- Start with Postgres plus a vector extension if you already run Postgres and have under tens of millions of chunks.
- Keep raw text and metadata alongside vectors; you will need them for reranking, citations, and debugging.

## Access control and freshness

- Enforce ACLs at query time with filters derived from the authenticated user, never from the prompt.
- Ingest via change feeds or modified-time polling; upsert by chunk id; delete tombstoned sources.
- Track `ingested_at`, `source_updated_at`, and content hash; skip unchanged docs.
- Alert when ingestion lag exceeds the freshness SLO.

## Citations and grounding

- Pass chunks with ids and titles in delimited blocks; require citations per claim as `[id]`.
- Validate citations post-generation: every cited id must exist in the provided context.
- If no chunk clears a relevance threshold, answer "not found" and offer the closest sources.
- Show source title, section, and link in the UI; let users open the exact passage.

## Evaluating retrieval

| Metric | Measures | Target to start |
| --- | --- | --- |
| Recall@k | Did any relevant chunk appear in top k | Over 0.85 at the k you pass to the model |
| MRR / nDCG | How high relevant chunks rank | Track trend, compare variants |
| Context precision | Share of passed chunks that are relevant | Higher means less noise and cost |
| Faithfulness | Answer claims supported by context | Judge-scored, over 0.9 |
| Answer correctness | Matches reference answer | Task-dependent |

Evaluate each stage separately: parser, chunker, retriever, reranker, generator. A single end-to-end score hides where it broke.

## Anti-patterns

- Tuning the prompt when recall@k is 0.5.
- Stuffing 50 chunks into context instead of reranking to 5-10.
- Embedding PDFs with headers, footers, and page numbers left in every chunk.
- Filtering by tenant inside the prompt instead of the query.
- No deletion path, so removed documents keep appearing in answers.

## Output

Hand back:
- Pipeline diagram or list: sources, parser, chunker, embedder, index, retriever, reranker, generator.
- Chosen defaults (chunk size, k values, fusion, reranker) with reasons.
- Retrieval golden set location and current recall@k, MRR, faithfulness.
- Ingestion and freshness plan including deletes and ACLs.
- Ranked list of next improvements tied to the weakest metric.

## Suggest next

- `llm-evals` - to turn the golden set into a CI regression gate.
- `llm-app-engineering` - for caching, streaming, fallbacks, and cost budgets around the generator.
- `data-engineering-pipelines` - when ingestion becomes a scheduled, multi-source pipeline.
- `database-design` - when choosing or modeling the vector and metadata store.
