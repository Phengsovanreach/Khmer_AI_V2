# Translation Quality Engine Specification

## Evaluation Dimensions
1. **Semantic Preservation**: Comparison of Chinese source intent against Khmer output.
2. **Negation Preservation**: Detection of negated structures in source and output.
3. **Numerical Fidelity**: Verification of numbers/entities matching.
4. **Question Intent**: Identification of question-type matching.
5. **Natural Khmer**: Grammar, syntax, and cultural idiom evaluation.
6. **Terminology Consistency**: Compliance with canonical terminology dictionaries.
7. **English Leakage**: Detection of untranslated English characters.
8. **Abnormal Length**: Filtering of extreme length ratios.

## Scoring
* Scores are computed, not hardcoded.
* Failure in any gate leads to rejection.
* Evidence (e.g., error logs) must be linked to each record.
