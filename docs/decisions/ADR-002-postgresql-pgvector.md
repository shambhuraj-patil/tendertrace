# ADR-002: PostgreSQL and pgvector for initial persistence and semantic retrieval

- **Status:** Accepted
- **Context:** TenderTrace needs relational records and vector retrieval with strict tenant/workspace filters.
- **Decision:** Use PostgreSQL as the system of record and pgvector for initial embeddings.
- **Consequences:** One primary data platform initially. Retrieval quality and indexing performance must be measured before considering a separate vector database.
