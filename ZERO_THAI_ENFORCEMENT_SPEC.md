# Zero-Thai Enforcement Specification

## Detection Rules
* **Unicode Range**: Detection of Khmer / other content must strictly exclude Thai characters in the range `U+0E00–U+0E7F`.
* **Scope**: Scan all in-scope text files, JSONL datasets, metadata reports, and deliverables.
* **Reporting**: Exact file paths, line numbers, and character counts must be reported upon any match.

## Prevention & Validation
* Pre-commit and CI pipeline check failing on any detected Thai character.
* Elimination of false negatives by scanning raw byte sequences and decoded strings.
* Strict prohibition of undocumented exceptions.
