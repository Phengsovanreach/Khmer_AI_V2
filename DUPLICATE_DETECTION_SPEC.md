# Duplicate Detection Specification

## Detection Scopes
1. **Exact Source Duplicates**: Identical Chinese source texts across records.
2. **Exact Translation Duplicates**: Identical Khmer target texts across records.
3. **Source-Target Pair Duplicates**: Identical pairs of (source, target).
4. **Normalized Duplicates**: Duplicates detected after whitespace, punctuation, and casing normalization.
5. **Near-Duplicate Detection**: Semantic or token-level similarity (e.g., Jaccard similarity ≥ 0.40 or embedding cosine similarity ≥ 0.92).
6. **Cross-Genre Duplicates**: Duplicates appearing across different genres.

## Prevention & Enforcement
* Automatic rejection of any batch exceeding 1.0% duplicate rate.
* Mandatory global index check against historical datasets before ingestion.
