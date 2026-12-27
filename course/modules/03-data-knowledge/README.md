# Module 3 — Data, Knowledge and Context Architecture

- Weeks: 5–6
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Design enterprise knowledge systems that retrieve the right information and assemble trustworthy, permission-aware context for a specific task. Retrieval is one input to context engineering, not the whole context architecture. This module covers both vector-oriented retrieval and graph-oriented knowledge representation.

## Week 5 — Ingestion, retrieval and knowledge graphs

1. Data sources, connectors and source-of-truth ownership.
2. Parsing PDF, Office, Markdown and HTML; extraction quality and normalisation.
3. Stable document identity, metadata, versions and provenance.
4. Chunking, overlap and structure-aware splitting.
5. Embeddings, lexical search and vector representations.
6. Hybrid retrieval, rank fusion, reranking and query transformation.
7. Incremental updates, deletion propagation and stale-index detection.
8. Metadata filters and document-level permissions.
9. **Graph fundamentals for enterprise knowledge:** nodes/entities, typed and directed relationships/edges, properties, paths, neighbourhoods and multi-hop traversal.
10. **Knowledge graph modelling:** schemas/ontologies, entity types, relationship types, identifiers, entity extraction, entity linking/resolution, deduplication and provenance.
11. Graph databases versus relational/document/vector stores: understand the access patterns each supports and when a graph is worth its modelling and operational cost.

## Week 6 — GraphRAG, context engineering and ContextOps

1. **GraphRAG patterns:** connect documents and chunks to extracted entities and relationships; combine lexical/vector retrieval with graph traversal.
2. Local/entity-centric retrieval, multi-hop relationship expansion and global/community-level retrieval for corpus-wide questions.
3. Structured graph queries and natural-language-to-query patterns; schema grounding, read-only query constraints, query validation and permission enforcement.
4. Compare baseline vector/hybrid RAG with graph-augmented retrieval. Identify tasks that need relationship reasoning rather than similarity alone.
5. Context engineering versus prompt wording: assemble the information a task needs, not just a longer prompt.
6. A runtime context envelope: governing instructions, retrieved passages, graph facts/paths, task/user/session state, relevant application state, memory, tool outputs and prior feedback.
7. Source trust, provenance, freshness, authority and conflict resolution across documents and graph facts.
8. Permission-aware context assembly and protection against cross-user or cross-tenant leakage.
9. Context selection, just-in-time retrieval, token budgets, prioritisation and compression.
10. Short-term task memory versus durable user, workflow or organisational memory.
11. Context quality: relevance, completeness, freshness, provenance, permission correctness and usefulness to the task.
12. ContextOps lifecycle: creation, refresh, invalidation, governance, observability and evaluation of context sources, graph updates and assembly policies.

### Important scope distinction

Knowledge graphs and GraphRAG are in the core curriculum because they are directly relevant to enterprise knowledge architecture. **Graph Neural Networks (GNNs) are different:** they learn representations or predictions over graph-structured data using techniques such as message passing. GNNs are an optional advanced topic, not a prerequisite for building GraphRAG systems.

## Planned notebooks

21. document_ingestion_and_provenance.ipynb
22. chunking_and_metadata.ipynb
23. embedding_and_retrieval.ipynb
24. hybrid_search_and_reranking.ipynb
25. knowledge_graph_modeling_and_entity_resolution.ipynb
26. graphrag_and_graph_query_safety.ipynb
27. runtime_context_assembly.ipynb
28. contextops_memory_and_permissions.ipynb

## Core resource candidates

- [Microsoft GraphRAG documentation](https://microsoft.github.io/graphrag/) — graph construction, entity/relationship extraction, community summaries and local/global retrieval modes.
- [Neo4j GraphRAG documentation](https://neo4j.com/labs/genai-ecosystem/graphrag/) — combining vector retrieval with graph traversal and structured graph queries.
- [Neo4j GraphAcademy — Knowledge Graphs and RAG](https://graphacademy.neo4j.com/knowledge-graph-rag) — learning-oriented explanation of knowledge graphs, GraphRAG, semantic search and text-to-Cypher.
- [LlamaIndex documentation](https://docs.llamaindex.ai/)
- [Elasticsearch hybrid search](https://www.elastic.co/what-is/hybrid-search)
- [Reciprocal Rank Fusion research](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [Sentence Transformers documentation](https://www.sbert.net/)
- [Qdrant documentation](https://qdrant.tech/documentation/)

These are candidates, not an approved reading list. Verify the relevant pages, versions and exact exercises before approval. Microsoft GraphRAG and Neo4j are examples for understanding architectural options; the course should teach the data and retrieval patterns independently of either product.

## Exit assessment

Given a set of enterprise documents and questions, decide which retrieval approach is appropriate: lexical, vector, hybrid, graph query or GraphRAG. Build a small graph from a bounded document set, preserve source provenance, answer at least one multi-hop relationship question, enforce a read-only and permission-aware query boundary, and compare its results with a vector/hybrid baseline. Then assemble the result into a governed runtime context and explain the quality, latency, cost and maintenance trade-offs.

## Capstone contribution

Enterprise ingestion, retrieval, knowledge graph and GraphRAG option, context assembly, memory boundaries and ContextOps controls.
