# Module 3 — Data and Knowledge Architecture

- Weeks: 5–6
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Design enterprise document ingestion, indexing and retrieval systems with reliable metadata, ranking and access controls.

## Week 5 — Ingestion and document representation

1. Data sources and connectors.
2. Parsing PDF, Office, Markdown and HTML.
3. Normalisation and extraction quality.
4. Metadata and document identity.
5. Chunking, overlap and structure-aware splitting.
6. Indexing, incremental updates and deletion propagation.

## Week 6 — Retrieval and permissions

1. Embeddings and vector representations.
2. Similarity measures and vector search.
3. Lexical search and BM25.
4. Hybrid retrieval and rank fusion.
5. Reranking and query transformation.
6. Metadata filtering and document permissions.
7. Retrieval failure analysis.

## Planned notebooks

21. document_ingestion.ipynb
22. chunking_and_metadata.ipynb
23. embedding_and_retrieval.ipynb
24. hybrid_search.ipynb
25. reranking_and_query_transformation.ipynb
26. retrieval_permissions.ipynb

## Core resource candidates

- [LlamaIndex documentation](https://docs.llamaindex.ai/)
- [Elasticsearch hybrid search](https://www.elastic.co/what-is/hybrid-search)
- [Reciprocal Rank Fusion research](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [Sentence Transformers documentation](https://www.sbert.net/)
- [Qdrant documentation](https://qdrant.tech/documentation/)

The specific chapters, version choices and exercises require verification before approval.

## Exit assessment

Demonstrate how parsing, chunking, metadata, retrieval strategy, ranking and permission filters affect answer quality and security.

## Capstone contribution

Enterprise knowledge ingestion, indexing and retrieval engine.
