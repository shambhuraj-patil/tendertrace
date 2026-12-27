# TenderTrace

**Tender Requirement, Evidence & Compliance Intelligence**

TenderTrace converts tender and RFP document packages into structured requirements and links each requirement to verifiable evidence in a company's document library. It identifies missing, uncertain, expired or potentially contradictory evidence and tracks the impact of amendments.

## Product status

- Stage: 60-day MVP
- Initial users: MSMEs and bid/proposal teams handling tender submissions
- Initial stack: Python 3.12, FastAPI, Pydantic v2, PostgreSQL, SQLAlchemy 2.0, pgvector, React, Docker
- Initial scope: one tender package and one organization's evidence library

## Core capabilities

1. PDF and scanned-document ingestion.
2. OCR and page-aware text extraction.
3. Structured requirement extraction.
4. Company evidence library.
5. Semantic candidate matching.
6. Source-page citations.
7. Missing/uncertain/expired evidence review.
8. Amendment comparison and revalidation.
9. Human-reviewed compliance report.

## Important limitation

TenderTrace supports document analysis and evidence organization. It does not provide legal advice, certify eligibility or guarantee tender compliance. Final decisions require qualified human review.

## Documentation

- [Product brief](docs/PRODUCT_BRIEF.md)
- [Architecture](docs/ARCHITECTURE.md)
- [MVP acceptance criteria](docs/MVP_ACCEPTANCE.md)
- [Implementation plan](docs/IMPLEMENTATION_PLAN.md)
- [Architecture decisions](docs/decisions/)
