# Dataset Generator Target Architecture

## Overview
This architecture replaces the flawed cyclic generator with a robust, modular, and verifiable dataset generation and evaluation framework.

## Components
1. **Source Manager**: Fetches genuinely unique, diverse Chinese source text from verified corpora (not recycled).
2. **Translation Engine**: Interface for high-fidelity translation, enforcing semantic and numerical consistency.
3. **Quality & Validation Pipeline**: A multi-stage pipeline comprising automated QA, linguistic evaluation, and quality gates.
4. **Metadata & Provenance Store**: Ensures every record is traceable, unique, and has complete metadata.

## Safety & Security
* **Zero-Thai Enforcement**: Integrated scan and block mechanism for U+0E00–U+0E7F.
* **Non-destructive**: Read-only design principles.
* **Deterministic**: All quality metrics must be computable and evidence-based.
