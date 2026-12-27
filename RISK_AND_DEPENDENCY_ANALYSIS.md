# Risk and Dependency Analysis

## Risks
1. **Model Drift / Translation Quality**: Translation engine might produce unidiomatic Khmer if prompts/models are uncalibrated.
   * *Mitigation*: Multi-layer linguistic QA gates and terminology consistency checks.
2. **Performance Bottlenecks**: Deep semantic and duplicate checks on large datasets.
   * *Mitigation*: Vector indexing and batched verification.
3. **Data Contamination**: Accidental leakage of test sets into training generation.
   * *Mitigation*: Strict isolated storage partitions and automated overlap checks.

## Dependencies
* Verified Chinese source corpus.
* Canonical Khmer terminology dictionaries.
* Zero-Thai scanning utilities.
