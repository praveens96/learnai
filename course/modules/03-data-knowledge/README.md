# Module 3 — Data, Knowledge and Context Architecture

- Weeks: 5–6
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Design enterprise knowledge systems that retrieve the right information and assemble trustworthy, permission-aware context for a specific task. Retrieval is one input to context engineering, not the whole context architecture.

## Week 5 — Ingestion, indexing and retrieval

1. Data sources, connectors and source-of-truth ownership.
2. Parsing PDF, Office, Markdown and HTML; extraction quality and normalisation.
3. Stable document identity, metadata, versions and provenance.
4. Chunking, overlap and structure-aware splitting.
5. Embeddings, lexical search and vector representations.
6. Hybrid retrieval, rank fusion, reranking and query transformation.
7. Incremental updates, deletion propagation and stale-index detection.
8. Metadata filters and document-level permissions.

## Week 6 — Context engineering and ContextOps

1. Context engineering versus prompt wording: assemble the information a task needs, not just a longer prompt.
2. A runtime context envelope: governing instructions, retrieved knowledge, task/user/session state, relevant application state, memory, tool outputs and prior feedback.
3. Source trust, provenance, freshness, authority and conflict resolution.
4. Permission-aware context assembly and protection against cross-user or cross-tenant leakage.
5. Context selection, just-in-time retrieval, token budgets, prioritisation and compression.
6. Short-term task memory versus durable user, workflow or organisational memory.
7. Context quality: relevance, completeness, freshness, provenance, permission correctness and usefulness to the task.
8. ContextOps lifecycle: creation, refresh, invalidation, governance, observability and evaluation of context sources and assembly policies.

## Planned notebooks

21. document_ingestion_and_provenance.ipynb
22. chunking_and_metadata.ipynb
23. embedding_and_retrieval.ipynb
24. hybrid_search_and_reranking.ipynb
25. runtime_context_assembly.ipynb
26. contextops_memory_and_permissions.ipynb

## Core resource candidates

- [LlamaIndex documentation](https://docs.llamaindex.ai/)
- [Elasticsearch hybrid search](https://www.elastic.co/what-is/hybrid-search)
- [Reciprocal Rank Fusion research](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [Sentence Transformers documentation](https://www.sbert.net/)
- [Qdrant documentation](https://qdrant.tech/documentation/)

The specific chapters, version choices and exercises require verification before approval. Context engineering examples should remain architecture-led and should not be tied to one retrieval or orchestration framework.

## Exit assessment

Given a task and a set of enterprise sources, design the context assembly policy. Demonstrate how source provenance, freshness, conflicts, token budgets, memory and permissions affect the final context. Show how you detect and correct stale, irrelevant or unauthorised context.

## Capstone contribution

Enterprise ingestion, retrieval, context assembly, memory boundaries and ContextOps controls.
