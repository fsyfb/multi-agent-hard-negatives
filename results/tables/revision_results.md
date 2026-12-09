# Revised Manuscript Evaluation Summary (`v2.0`)

This summary compiles the key quantitative tables reported in the revised manuscript (Tables 6, 8, 9, and Section 4.6 quality audit).

## 1. Main Cross-Document Evaluation & 24-Candidate Mixed Pool (Table 6)

| Model | Pairwise FDR | Avg Margin | Pool-24 P@1 / Recall@1 | Pool-24 Recall@5 | Pool-24 MRR@10 |
| --- | ---: | ---: | ---: | ---: | ---: |
| BGE-large-zh-v1.5 (`BGE-Base`) | 0.8422 | 0.0586 | 0.6820 | 0.9505 | 0.7950 |
| Qwen3-Embedding-8B | 0.8410 | 0.0639 | — | — | — |
| BGE-Align (w/o CL) | 0.9458 | — | 0.8092 | — | — |
| **BGE-Align** | **0.9617** | **0.4852** | **0.8286** | **0.9735** | **0.8869** |

## 2. Difficulty Proxy Correlation & Inversion Rate (Table 8)

Correlation between dual-embedding positive–negative similarity $S(D^+, D^-)$ and query-side ranking margin $\Delta s = s(q, D^+) - s(q, D^-)$:

| Dataset Scope | Zero-Shot Encoder | Pearson $r$ ($S$ vs. $\Delta s$) | Spearman $\rho$ ($S$ vs. $\Delta s$) | $p$-value | Inversion Rate (Easy / Medium / Hard) |
| --- | --- | ---: | ---: | ---: | --- |
| Full dataset (`N = 11,325`) | `BGE-Base` | `-0.5970` | `-0.5521` | `< 1e-300` | `9.31%` / `11.87%` / `19.42%` |
| Eval split (`N = 1,698`) | `BGE-Base` | `-0.5736` | `-0.5466` | `< 1e-132` | `9.86%` / `12.55%` / `19.71%` |
| Eval split (`N = 1,698`) | `Qwen3-Embedding-8B` | `-0.5932` | `-0.5596` | `< 1e-132` | `9.86%` / `13.77%` / `19.60%` |

## 3. Document-Disjoint Curriculum Ablation: `BGE-Align` vs. `BGE-Align-QDiff` (Table 9)

Strict cross-document disjoint split (`train_docsplit.json`: 9,627 triples / 1,099 docs; `eval_docsplit.json`: 1,698 triples / 194 docs; zero source-document overlap) on a unified 24-candidate mixed pool (1 positive + 1 paired hard negative + 22 BM25 news documents):

| Model | Difficulty Criterion | Pairwise FDR | Avg Margin | Pool-24 P@1 | Pool-24 Recall@5 | Pool-24 MRR@10 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `BGE-Base` (Zero-shot) | — | 0.8504 | 0.0645 | 0.6955 | 0.9423 | 0.8030 |
| `BGE-Align` | Dual-model $S(D^+, D^-)$ | **0.9906** | **0.5783** | 0.8475 | 0.9706 | 0.9015 |
| `BGE-Align-QDiff` | Query margin $\Delta s_{\text{qdiff}}$ | 0.9900 | 0.5428 | **0.8486** | **0.9735** | **0.9042** |

## 4. Stratified Query-Aware False-Negative Quality Audit (Section 4.6, `N = 500`)

Evaluated on a 12-cell stratified sample (`seed = 42`) using full `(query, answer, D+, D-)` quadruples and explicit text diffs:

| Category | Count | Share | Notes |
| --- | ---: | ---: | --- |
| Type A: Core condition broken | 309 | 61.80% | Necessary query/answer constraint directly invalidated |
| Type B: Reasoning/logic premise impaired | 71 | 14.20% | Combined effective condition disruption (A + B) = `76.00%` |
| Type C: Partial sub-point retention | 18 | 3.60% | Localized sub-point change in multi-point answers |
| Type D1: Irrelevant peripheral edit (False Negative) | 19 | **3.80%** | Easy `2.05%`, Medium `2.74%`, Hard `4.98%`; Geo `0.00%`, Entity `2.94%`, Rel `3.31%`, Temp `5.19%` |
| Type D2: Semantic paraphrase boundary | 83 | 16.60% | Concentrated in open-ended reasoning under strict high-similarity constraints |
