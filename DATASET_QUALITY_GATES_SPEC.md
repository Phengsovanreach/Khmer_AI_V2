# Dataset Quality Gates Specification

## Blocking Failures
* **Duplicate Sources/Pairs**: Any detection of non-unique source or record.
* **Semantic Mismatch**: Low semantic score vs source.
* **Missing Evaluation**: If a record skips QA, it is rejected.
* **Linguistic Invalidity**: Gibberish or nonsensical translations.

## Evaluation Protocol
* **Automated QA**: Mandatory for all records.
* **AI-assisted Review**: Spot checks for linguistic nuanced errors.
* **Human Review**: Final verification for high-risk datasets.
* **Metadata Integrity**: Required fields must be complete.
