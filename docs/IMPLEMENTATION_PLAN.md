# TenderTrace — Implementation Plan

## Delivery strategy

Build a vertical slice early: upload a sample PDF, extract page-aware text, persist document/page records, and retrieve them. Then add requirement extraction, evidence indexing, matching and amendment comparison.

## Milestone 0 — Foundation
- [ ] Python project configuration and dependency strategy.
- [ ] FastAPI application factory and health endpoint.
- [ ] Settings and structured logging.
- [ ] Pytest and CI.
- [ ] Docker Compose with PostgreSQL and pgvector.
- [ ] Document storage abstraction.
- [ ] Local setup documentation.

## Milestone 1 — Workspace and document records
- [ ] Tenant, workspace and membership model.
- [ ] Document and document-version model.
- [ ] Upload endpoint with validation and checksum.
- [ ] Processing-job model and status endpoint.
- [ ] Tenant isolation tests.

## Milestone 2 — Page-aware ingestion
- [ ] Extract text from text-based PDFs.
- [ ] Preserve page numbers and source metadata.
- [ ] Detect low-text/scanned pages.
- [ ] Add OCR adapter and fixture tests.
- [ ] Store processing errors per page.

## Milestone 3 — Requirement extraction
- [ ] Define requirement schema with Pydantic.
- [ ] Build extraction prompt and provider adapter.
- [ ] Require source page and excerpt for every candidate.
- [ ] Validate outputs and reject unsupported citations.
- [ ] Add human review/edit endpoints.
- [ ] Create manually labeled evaluation sample.

## Milestone 4 — Evidence library and retrieval
- [ ] Upload company evidence documents.
- [ ] Chunk with page and version provenance.
- [ ] Configure pgvector.
- [ ] Generate embeddings through an adapter.
- [ ] Implement tenant-filtered semantic retrieval.
- [ ] Add keyword/metadata retrieval for exact identifiers.
- [ ] Evaluate retrieval precision@k.

## Milestone 5 — Evidence matching
- [ ] Define evidence-match schema and statuses.
- [ ] Retrieve candidates for each requirement.
- [ ] Add bounded structured LLM relevance assessment.
- [ ] Preserve source passages and page references.
- [ ] Add review decisions and audit history.
- [ ] Test false-positive and false-negative examples.

## Milestone 6 — Amendment comparison
- [ ] Store immutable tender versions.
- [ ] Compare extracted requirement sets.
- [ ] Detect added, removed and modified requirements.
- [ ] Mark affected matches for revalidation.
- [ ] Add amendment fixtures and regression tests.

## Milestone 7 — Reporting and delivery
- [ ] Compliance matrix endpoint and UI.
- [ ] CSV export initially; PDF if time permits.
- [ ] Cost/latency instrumentation.
- [ ] Docker deployment.
- [ ] Security review and end-to-end tests.
- [ ] Demo fixture package, README and video.

## Working agreement
- Source traceability is mandatory.
- Similarity is not proof of compliance.
- AI extraction must be reviewable.
- Uploaded content is untrusted.
- Tenant filters apply before retrieval ranking.
- Do not claim legal eligibility.
