# Release Notes

## `v2.0` (2026-12) — Manuscript Revision Alignment Release

Synchronized the repository data splits, documentation, and reported result tables with the revised manuscript (Tables 1–12):

- **Added document-disjoint splits (`experiments/data/train_docsplit.json`, `experiments/data/eval_docsplit.json`)**: Strictly partitioned by source document `pos[0]` (`seed=42`) into `9,627` training triples (`3,209` QA IDs / `1,099` unique source documents) and `1,698` evaluation triples (`566` QA IDs / `194` unique source documents) with **zero source-document overlap** and **zero QA-ID overlap**.
- **Added revised manuscript result tables (`results/tables/revision_results.md`)**: Documented the main cross-document 24-candidate mixed pool results (Table 6), difficulty proxy correlation & inversion-rate analysis (Table 8), document-disjoint `BGE-Align` vs. `BGE-Align-QDiff` curriculum ablation (Table 9), and stratified query-aware quadruple false-negative quality audit ($N=500$, Section 4.6).
- **Updated documentation & metadata**: Aligned `README.md`, `docs/DATA_CARD.md`, `docs/REPRODUCIBILITY.md`, `docs/validation_summary.json`, and `SHA256SUMS` (now covering all 10 released data and evaluation JSON files) with the revised manuscript terminology and evaluation protocols.
- **Preserved `v1.0` assets**: Retained `train_split.json`, `eval_split.json`, and `results/evaluations/*.json` byte-for-byte for historical traceability.

---

## `v1.0` — Initial Public Release

- Packaged source inputs (`NHMil_QA.txt`, `NHMil_event.txt`), `11,325` constructed counterfactual triples (`train_dataset.json`), initial question-ID splits (`train_split.json`, `eval_split.json`), three aggregate evaluation JSON logs, manuscript figures (`assets/Fig1.png`–`Fig3.png`), and SHA-256 checksums.
- Excluded model checkpoints, remote embedding caches, and private API credentials.
