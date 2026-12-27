# TenderTrace — MVP Acceptance Criteria

**Release target:** Day 60
**Acceptance style:** Verified on a reproducible tender/evidence fixture package.

## A. Workspace and documents
- [ ] A user can create a workspace.
- [ ] Tender and company evidence documents can be uploaded.
- [ ] File type and size limits are enforced.
- [ ] Each document has a checksum and version.
- [ ] Processing status is visible.
- [ ] Unauthorized cross-tenant/workspace access is denied.

## B. Text extraction and OCR
- [ ] Text PDFs are parsed page by page.
- [ ] Scanned pages can be routed to OCR.
- [ ] Extracted text retains page provenance.
- [ ] OCR/parser errors are visible.
- [ ] Duplicate uploads can be detected.
- [ ] Source documents remain retrievable.

## C. Requirement extraction
- [ ] Candidate requirements are extracted into a validated schema.
- [ ] Requirement type and mandatory status are represented.
- [ ] Every requirement retains source document, page and excerpt.
- [ ] Uncertain extraction is marked for review.
- [ ] Users can edit and approve extracted requirements.
- [ ] Original source text is never overwritten by an AI summary.

## D. Evidence library and retrieval
- [ ] Company documents can be indexed.
- [ ] Chunks retain document version and page number.
- [ ] Embeddings can be generated and stored.
- [ ] Retrieval is filtered by tenant/workspace.
- [ ] Exact identifiers can be searched using keyword/metadata methods.
- [ ] Retrieval returns candidate passages with citations.

## E. Evidence matching
- [ ] Each requirement can retrieve candidate evidence.
- [ ] Match rationale references actual source passages.
- [ ] Status distinguishes evidence found, needs review, missing evidence and not assessed.
- [ ] Similarity alone cannot mark a requirement compliant.
- [ ] Expiry and entity checks are only asserted when supported by evidence.
- [ ] Human review decisions are stored with reviewer and timestamp.

## F. Amendments
- [ ] Original and amended tender versions are stored separately.
- [ ] Added, removed and modified clauses are identified for supported fixtures.
- [ ] Changed requirements link to both versions' source locations.
- [ ] Affected evidence matches are marked for revalidation.
- [ ] Uncertain comparisons are flagged for human review.

## G. Reporting
- [ ] Compliance matrix includes every requirement.
- [ ] Each requirement shows source and evidence references.
- [ ] Missing and uncertain items are distinguishable.
- [ ] Export preserves citations and review status.
- [ ] Report does not claim legal certification or guaranteed eligibility.

## H. Security and operations
- [ ] Tenant/workspace isolation tests pass.
- [ ] Upload validation is tested.
- [ ] Document text is treated as untrusted prompt input.
- [ ] Provider credentials are not exposed.
- [ ] Processing jobs have timeouts and bounded retries.
- [ ] Structured logs include correlation IDs.
- [ ] Processing and AI costs are measurable.
- [ ] Docker-based local setup is documented.

## Release gate

The MVP is accepted only when the end-to-end workflow works on a documented fixture package, source-page traceability is preserved, tenant isolation passes, and uncertain results are represented honestly.
