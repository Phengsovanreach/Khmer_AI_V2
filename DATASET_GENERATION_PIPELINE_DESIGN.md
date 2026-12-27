# Dataset Generation Pipeline Design

## Pipeline Workflow
1. **Source Acquisition**: Fetch unique source records.
2. **Translation**: Execute translation with semantic and linguistic checks.
3. **Automated QA**: Run translation quality engine.
4. **Duplicate Detection**: Run check against canonical store.
5. **Quality Gating**: Validate against thresholds (semantic, linguistic, terminology).
6. **Metadata Assembly**: Populate all fields.
7. **Zero-Thai Scan**: Final block check.
8. **Record Ingestion**: Commit to dataset storage.

## Key Principles
* **Uniqueness**: No source/target pair duplicates.
* **Traceability**: Unique ID per record.
* **Verifiability**: Evidence required for every quality score.
