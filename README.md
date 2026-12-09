# Multi-agent hard negative construction

Code notes, released data (`v2.0`), and reported evaluation results for **Multi-agent hard negative construction for evidence retrieval in complex news question answering** (aligned with the revised manuscript).

The workflow constructs hard negative documents by perturbing answer-supporting conditions (entity, relation/logic, temporal, and geographical constraints) while preserving surrounding news context. Candidate generation, dual-embedding similarity feedback, rule-based screening, and blind semantic verification are coordinated to produce retrieval training triples with controllable difficulty levels.

![Research framework](assets/Fig1.png)

## Release version & alignment (`v2.0`)

- **Data version**: `v2.0` (Manuscript Revision Alignment Release)
- **Key update**: Added deterministic **cross-document disjoint splits** (`train_docsplit.json` and `eval_docsplit.json`) with **zero source-document overlap** (`1,099` unique training documents vs. `194` unique evaluation documents), aligned with the revised manuscript's main evaluation (Table 6), difficulty proxy correlation analysis (Table 8), query-aware curriculum ablation (`BGE-Align-QDiff`, Table 9), and stratified query-aware false-negative quality audit (Section 4.6).
- **Backward compatibility**: The original `v1.0` question-ID splits (`train_split.json`, `eval_split.json`) and initial paired evaluation logs are retained intact for historical traceability.

## Included materials

| Location | Contents |
| --- | --- |
| `experiments/data/` | Original QA/event inputs (`NHMil_QA.txt`, `NHMil_event.txt`), full 11,325 constructed triples (`train_dataset.json`), **v2.0 document-disjoint splits** (`train_docsplit.json`, `eval_docsplit.json`), and v1.0 legacy splits (`train_split.json`, `eval_split.json`) |
| `results/evaluations/` | Preserved v1.0 aggregate paired-evaluation JSON logs |
| `results/tables/` | Summary tables: `revision_results.md` (v2.0 manuscript-aligned tables) and `paper_results.md` / `paper_results.csv` (v1.0 archive) |
| `results/summarize_results.py` | Standard-library script to regenerate v1.0 summary tables from saved JSON logs |
| `assets/` | Manuscript figures (`Fig1.png`–`Fig3.png`) |
| `docs/DATA_CARD.md` | Provenance, schema, v2.0 document-disjoint split counts, evidence taxonomy, and quality audit |
| `docs/REPRODUCIBILITY.md` | Workflow configuration, 24-candidate mixed pool protocol, and curriculum training setup |
| `docs/RELEASE_NOTES.md` | Version changelog (`v2.0` and `v1.0`) and integrity checks |
| `docs/validation_summary.json` | Machine-readable dataset and split integrity summary (`v2.0`) |
| `SHA256SUMS` | SHA-256 checksums for all 10 released data and evaluation JSON files |

The Chinese inputs and generated documents are retained in their original language. English examples in the manuscript are presentation translations. Model checkpoints and embedding caches are not included due to size constraints.

## Data (`v2.0`)

| File | Version | Records | QA IDs | Unique source docs | Source-doc overlap |
| --- | --- | ---: | ---: | ---: | ---: |
| `NHMil_QA.txt` | Base | 3,882 | 3,882 | — | — |
| `train_dataset.json` | v1.0 / v2.0 | 11,325 | 3,775 | 1,293 | — |
| **`train_docsplit.json`** | **v2.0 (Recommended)** | **9,627** | **3,209** | **1,099** | **0** |
| **`eval_docsplit.json`** | **v2.0 (Recommended)** | **1,698** | **566** | **194** | **0** |
| `train_split.json` | v1.0 (Legacy) | 9,627 | 3,209 | 1,285 | Shared corpus |
| `eval_split.json` | v1.0 (Legacy) | 1,698 | 566 | 485 | Shared corpus |

Each retained question has three requested difficulty targets (`Easy`, `Medium`, `Hard`). Observed difficulty (`actual_difficulty`), determined by the dual-embedding weighted similarity $S(D^+, D^-) = 0.7 S_{\text{Qwen}} + 0.3 S_{\text{BGE}}$, is used for curriculum training and subgroup analysis. See the [data card](docs/DATA_CARD.md) for full details.

## Integrity verification

Verify file integrity from the repository root using SHA-256 checksums:

```bash
sha256sum -c SHA256SUMS
```

On Windows PowerShell, compare `Get-FileHash <path> -Algorithm SHA256` against `SHA256SUMS`.

## Reported evaluation results (Revised Manuscript)

All full-resolution tables are also compiled in [`results/tables/revision_results.md`](results/tables/revision_results.md).

### 1. Main Cross-Document Evaluation & 24-Candidate Mixed Pool (Manuscript Table 6)

| Model | Pairwise FDR | Avg Margin | Pool-24 P@1 / Recall@1 | Pool-24 Recall@5 | Pool-24 MRR@10 |
| --- | ---: | ---: | ---: | ---: | ---: |
| BGE-large-zh-v1.5 (`BGE-Base`) | 0.8422 | 0.0586 | 0.6820 | 0.9505 | 0.7950 |
| Qwen3-Embedding-8B | 0.8410 | 0.0639 | — | — | — |
| BGE-Align (w/o CL) | 0.9458 | — | 0.8092 | — | — |
| **BGE-Align** | **0.9617** | **0.4852** | **0.8286** | **0.9735** | **0.8869** |

### 2. Difficulty Proxy Correlation Analysis (Manuscript Table 8)

To verify that positive–negative document similarity $S(D^+, D^-)$ reliably tracks query-side ranking difficulty $\Delta s = s(q, D^+) - s(q, D^-)$:

- **Full dataset ($N=11,325$, `BGE-Base`)**: Pearson $r = -0.5970$, Spearman $\rho = -0.5521$ ($p < 10^{-300}$); zero-shot ranking inversion rate $P(s(q, D^-) \ge s(q, D^+))$ increases monotonically from **9.31%** (Easy) → **11.87%** (Medium) → **19.42%** (Hard).
- **Evaluation split ($N=1,698$)**: Consistent across both `BGE-Base` ($r = -0.5736, \rho = -0.5466$) and `Qwen3-Embedding-8B` ($r = -0.5932, \rho = -0.5596$, both $p < 10^{-132}$).

### 3. Document-Disjoint Curriculum Ablation: `BGE-Align` vs. `BGE-Align-QDiff` (Manuscript Table 9)

Evaluated strictly on the **v2.0 document-disjoint split** (`train_docsplit.json` / `eval_docsplit.json`, zero source-document overlap) and a unified 24-candidate mixed pool (1 positive + 1 paired hard negative + 22 BM25 news documents):

| Model | Difficulty Criterion | Pairwise FDR | Avg Margin | Pool-24 P@1 | Pool-24 Recall@5 | Pool-24 MRR@10 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `BGE-Base` (Zero-shot) | — | 0.8504 | 0.0645 | 0.6955 | 0.9423 | 0.8030 |
| `BGE-Align` | Dual-model $S(D^+, D^-)$ | **0.9906** | **0.5783** | 0.8475 | 0.9706 | 0.9015 |
| `BGE-Align-QDiff` | Query margin $\Delta s_{\text{qdiff}}$ | 0.9900 | 0.5428 | **0.8486** | **0.9735** | **0.9042** |

### 4. Query-Aware False-Negative Quality Audit (Manuscript Section 4.6)

On a stratified 12-cell sample ($N=500$, `seed=42`, evaluated with full `(query, answer, D+, D-)` quadruples and exact text diffs):

- **Core condition broken (Type A)**: `61.80%` (309/500)
- **Reasoning/logic premise impaired (Type B)**: `14.20%` (71/500) — *Effective condition disruption (A + B) = `76.00%`*
- **Partial sub-point retention (Type C)**: `3.60%` (18/500)
- **Irrelevant peripheral edit false negative (Type D1)**: **`3.80%`** (19/500; Easy `2.05%`, Medium `2.74%`, Hard `4.98%`; reweighted non-peripheral rate `96.34%`, closely corroborating the `95.50%` 200-sample manual inspection)
- **Semantic paraphrase boundary cases (Type D2)**: `16.60%` (83/500), mainly in open-ended reasoning questions under strict high-similarity constraints

## Source attribution and citation

`NHMil_QA` and the underlying event corpus originate from the news RAG benchmark study: Shuyang Feng and Haiping Yang (2026), [original source publication](https://link.cnki.net/urlid/61.1167.g3.20260728.1418.010). This repository releases the constructed counterfactual hard negative triples, document-disjoint v2.0 splits, and evaluation summaries.
