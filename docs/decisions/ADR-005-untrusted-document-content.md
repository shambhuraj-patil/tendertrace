# ADR-005: Uploaded documents are untrusted input

- **Status:** Accepted
- **Context:** Documents may contain prompt injection, malicious files or sensitive data.
- **Decision:** Validate files, isolate parsing, treat extracted text as data rather than instructions, and minimize provider disclosure.
- **Consequences:** Security and privacy checks are required in ingestion and AI workflows.
