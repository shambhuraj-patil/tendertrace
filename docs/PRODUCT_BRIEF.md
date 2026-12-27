# TenderTrace — Product Brief

**Version:** 0.1
**Status:** Initial specification
**Product category:** Enterprise document intelligence / tender compliance

## 1. Vision

Help organizations understand what a tender requires, identify which company documents may satisfy each requirement, and track what remains missing or uncertain.

TenderTrace creates a traceable relationship between tender clauses and company evidence. It also detects changes introduced by tender amendments so previously reviewed evidence can be revalidated.

## 2. Problem

Tender and RFP packages can contain lengthy instructions, eligibility conditions, technical specifications, forms, annexures and amendments.

The difficult work is not simply extracting text. Bid teams must:
- Identify every applicable requirement.
- Understand whether it is mandatory or conditional.
- Locate supporting company evidence.
- Verify validity dates, entities, values and scope.
- Identify missing or contradictory evidence.
- Reassess requirements after amendments.
- Produce a reviewable compliance record.

Missing one critical condition or relying on outdated evidence can cause a bid to be incomplete.

## 3. Product promise

For a supported tender package and a company's uploaded evidence library, TenderTrace will:
1. Extract candidate requirements with source locations.
2. Convert them into structured, reviewable records.
3. retrieve potentially relevant supporting evidence.
4. show exact document/page/snippet references.
5. classify evidence as found, uncertain, missing or requiring human review.
6. compare amendments and mark affected requirements/evidence for revalidation.
7. produce an exportable compliance matrix.

It will not decide legal eligibility or guarantee bid success.

## 4. Initial target users

- MSMEs responding to government and enterprise tenders.
- Bid and proposal managers.
- Procurement documentation teams.
- Infrastructure and engineering contractors.
- Compliance and administrative teams.

## 5. Differentiation

The MVP is not a tender discovery engine or generic document chatbot.

Its core workflow is **requirement-to-evidence traceability**:
- Each requirement has a source clause and page.
- Each proposed match has supporting evidence and page references.
- Uncertain matches are clearly separated from verified matches.
- Amendments identify which requirement records must be revisited.
- Human review status and rationale are preserved.

## 6. MVP scope

### In scope
- Create a tender workspace.
- Upload PDF tender documents and amendments.
- Upload company evidence documents.
- Extract page-aware text; OCR scanned PDFs where needed.
- Extract candidate requirements into structured fields.
- Allow users to review and correct extracted requirements.
- Store document/page/chunk provenance.
- Generate embeddings and retrieve candidate evidence.
- Match requirements with candidate evidence using rules and bounded LLM assistance.
- Display source passages and page citations.
- Classify each match as `evidence_found`, `needs_review`, `missing_evidence` or `not_assessed`.
- Track evidence expiry where dates can be reliably extracted and verified.
- Compare original tender clauses with amendments.
- Mark affected requirements and evidence matches for revalidation.
- Export a compliance matrix.

### Out of scope for the first 60 days
- Tender discovery and bid marketplace.
- Automated submission to procurement portals.
- Legal eligibility certification.
- Financial bid pricing or bid strategy.
- Guaranteed OCR of every layout/language.
- Autonomous generation and submission of final bid responses.
- Full ERP/document-management integrations.
- Complex multi-company consortium workflows.

## 7. Requirement data model

Each requirement should include:
- `requirement_id`
- `workspace_id`
- `requirement_text`
- `requirement_type`
- `mandatory_status` (`mandatory`, `conditional`, `informational`, `unknown`)
- `source_document_id`
- `source_page`
- `source_excerpt`
- `extraction_confidence`
- `review_status`
- `amendment_version`
- `created_at`

Requirement extraction must preserve the original clause and location. Normalized summaries must never replace the source text.

## 8. Evidence model

Each evidence candidate should include:
- `evidence_id`
- `document_id`
- `page_number`
- `source_excerpt`
- `evidence_type`
- `valid_from` / `valid_until` when reliably supported
- `entity_name` when reliably supported
- `match_score`
- `match_rationale`
- `verification_status`
- `reviewer_id`
- `reviewed_at`

A high semantic similarity score is not proof that evidence satisfies a requirement.

## 9. Matching and status rules

Initial statuses:
- `evidence_found`: a candidate document and supporting passage were located; still subject to review where necessary.
- `needs_review`: a plausible candidate exists, but relevance, scope, validity or entity needs verification.
- `missing_evidence`: no candidate was found within the searched library; this does not prove the company lacks the evidence.
- `not_assessed`: extraction or processing is incomplete or failed.

Do not label a company legally eligible or non-eligible based solely on model output.

## 10. AI responsibilities

AI may:
- Extract candidate requirements into a validated schema.
- Classify requirement type with confidence and source citation.
- Suggest evidence candidates.
- Summarize differences between tender versions.
- Explain why a candidate document may be relevant.
- Draft a reviewable compliance summary.

AI must not:
- Invent document content or page citations.
- treat similarity as proof.
- silently convert missing evidence into evidence found.
- certify legal compliance or eligibility.
- approve a bid or submit it automatically.
- hide extraction uncertainty.

All extracted and generated data must remain linked to original source pages and human review status.

## 11. Success measures

- Requirement extraction quality on a manually labeled sample.
- Page citation accuracy.
- Evidence retrieval precision at a selected cutoff.
- False-positive and false-negative rates for evidence matching.
- Amendment change detection quality.
- Processing time and cost per document/page.
- Human correction rate.
- Successful export of a traceable compliance matrix.

Metrics must be measured on a documented sample; do not advertise unsupported accuracy.

## 12. Long-term evolution

- Phase 1: requirement/evidence MVP.
- Phase 2: better OCR, tables, layout-aware extraction, contradiction detection and richer amendment handling.
- Phase 3: assisted response drafting, approval workflows and team collaboration.
- Phase 4: company-wide evidence intelligence, multiple tender workspaces, integrations and enterprise audit capabilities.
