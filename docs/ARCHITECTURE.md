# TenderTrace — Architecture Specification

**Version:** 0.1
**Architecture:** Modular monolith with asynchronous document-processing workers

## 1. Architecture overview

TenderTrace has a trusted application/control plane and a document-processing pipeline. Uploaded documents are untrusted inputs. Parsing and OCR should run in bounded worker processes rather than blocking API requests.

The initial product focuses on a single organization/workspace and its tender/evidence records, while the data model remains tenant-aware.

## 2. Logical components

### API and workspace management
- FastAPI.
- Authentication and tenant/workspace authorization.
- Tender workspace CRUD.
- Document upload and processing status.
- Requirement and evidence review endpoints.
- Report export.

### Document ingestion
- File type and size validation.
- Malware scanning integration point.
- PDF text extraction.
- Page boundary preservation.
- OCR fallback for scanned pages.
- File checksum and version tracking.
- Secure object storage abstraction.

### Extraction service
- Page-aware text normalization.
- Clause and requirement segmentation.
- Requirement type classification.
- Structured Pydantic outputs.
- Confidence and source provenance.
- Human correction workflow.

### Evidence library
- Company document metadata.
- Document versions and expiry metadata.
- Page-aware chunks and source excerpts.
- Embedding generation.
- PostgreSQL + pgvector retrieval.
- Filters for workspace, document type, entity and validity where available.

### Matching service
- Candidate retrieval using vector similarity and metadata filters.
- Optional keyword retrieval for exact identifiers and phrases.
- Bounded LLM assessment of candidate relevance.
- Structured match rationale.
- Explicit uncertainty and human review status.

### Amendment service
- Store each tender version as immutable.
- Compare extracted clauses/requirements.
- Identify added, removed and modified requirements.
- Mark previous matches as requiring revalidation when affected.
- Preserve original and amended source locations.

### Reporting
- Compliance matrix.
- Requirement-to-evidence traceability.
- Missing/uncertain evidence summary.
- Amendment impact report.
- Export to CSV or PDF after format selection.

## 3. Data model (initial logical entities)

- `organizations`
- `users`
- `organization_memberships`
- `workspaces`
- `documents`
- `document_versions`
- `document_pages`
- `document_chunks`
- `processing_jobs`
- `requirements`
- `requirement_sources`
- `evidence_records`
- `evidence_matches`
- `amendments`
- `requirement_change_events`
- `review_decisions`
- `audit_events`

Every tenant-owned record must be authorized through its organization/workspace relationship. Document retrieval must always apply tenant/workspace filters.

## 4. Document lifecycle

1. User uploads a document.
2. API validates file type, size and workspace permission.
3. File is stored through a storage abstraction with checksum and immutable version metadata.
4. Processing job is created.
5. Worker extracts text page by page.
6. OCR is applied only where text extraction is insufficient or page is image-based.
7. Page-aware text and processing metadata are stored.
8. For tender documents, extraction service proposes structured requirements.
9. User reviews/corrects requirements.
10. For company evidence, chunking and embeddings are generated.
11. Matching service retrieves candidate evidence for each requirement.
12. Match status and source references are persisted.
13. Amendment comparison identifies changed clauses and invalidates affected review assumptions.
14. User reviews findings and exports a compliance matrix.

## 5. API surface (proposed MVP)

- `POST /api/v1/workspaces`
- `GET /api/v1/workspaces/{workspace_id}`
- `POST /api/v1/workspaces/{workspace_id}/documents`
- `GET /api/v1/documents/{document_id}`
- `GET /api/v1/documents/{document_id}/processing-status`
- `POST /api/v1/workspaces/{workspace_id}/requirements/extract`
- `GET /api/v1/workspaces/{workspace_id}/requirements`
- `PATCH /api/v1/requirements/{requirement_id}`
- `POST /api/v1/requirements/{requirement_id}/match-evidence`
- `GET /api/v1/requirements/{requirement_id}/evidence-matches`
- `POST /api/v1/workspaces/{workspace_id}/amendments/compare`
- `GET /api/v1/workspaces/{workspace_id}/compliance-report`

Exact schemas and upload behavior will be defined before implementation.

## 6. Storage and retrieval

- PostgreSQL is the system of record.
- pgvector stores embeddings initially.
- Original files use an object-storage abstraction; local development may use a local volume.
- Chunks retain document version, page number, offsets and source excerpt.
- Every retrieval query must filter by tenant/workspace before ranking.
- Exact identifiers, certificate numbers and dates may require keyword/metadata retrieval in addition to vector search.
- Similarity scores are candidate-ranking signals, not compliance decisions.

## 7. Security and privacy

- Validate file types, sizes and content signatures.
- Treat document text as untrusted input and potential prompt injection.
- Do not follow instructions embedded in uploaded documents.
- Keep document content separate from system instructions.
- Apply tenant/workspace authorization to every document and chunk query.
- Encrypt transport and use managed encryption at rest in deployment.
- Keep provider credentials in a secret manager.
- Redact unnecessary personal and sensitive information before provider calls.
- Define retention and deletion behavior.
- Audit document access and review decisions.
- Apply upload and processing quotas.

## 8. Reliability and observability

- Asynchronous jobs for OCR and LLM extraction.
- Explicit states: uploaded, queued, processing, partially_processed, succeeded, failed.
- Retry only transient failures.
- Preserve page-level processing errors.
- Idempotent document processing using checksum/version and pipeline version.
- Structured logs and correlation IDs.
- Measure pages processed, OCR fallback rate, extraction latency, token usage and cost.
- Track human correction and review rates.

## 9. Evaluation

Build a manually labeled evaluation corpus containing:
- Clean text PDFs.
- Scanned PDFs.
- Tables and multi-column layouts.
- Mandatory and conditional requirements.
- Similar but non-matching evidence.
- Expired and contradictory documents.
- Tender amendments.

Measure:
- Requirement extraction precision/recall.
- Page citation accuracy.
- Retrieval precision@k and recall@k.
- Match classification quality.
- Amendment change detection quality.
- OCR error rate on selected samples.

## 10. Known limitations

- OCR may misread tables, stamps, handwriting or low-quality scans.
- Page numbering can differ between PDF index and printed page label.
- Tender language may be ambiguous or jurisdiction-specific.
- A document may be relevant but insufficient to satisfy a requirement.
- Semantic similarity is not proof of compliance.
- Missing evidence in the uploaded library does not prove the organization lacks it.

The UI and exported report must preserve these distinctions.
