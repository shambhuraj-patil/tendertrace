# ADR-001: Modular monolith with asynchronous document workers

- **Status:** Accepted
- **Context:** The MVP needs cohesive domain development, while OCR and LLM processing can be slow and resource intensive.
- **Decision:** Use a modular FastAPI application and asynchronous worker process for document processing.
- **Consequences:** Simpler initial deployment; workers can scale separately. Job state and idempotency are required.
