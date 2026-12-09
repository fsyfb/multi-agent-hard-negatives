# Data Card (`v2.0`)

## Provenance and scope

This release contains Chinese news event records, the `NHMil_QA` complex question–answering benchmark, 11,325 constructed counterfactual hard negative triples, and fixed training/evaluation splits aligned with the revised manuscript.

- **Source benchmark**: Shuyang Feng and Haiping Yang, *Construction and empirical evaluation of a retrieval-augmented generation benchmark based on South China Sea news updates* (English rendering of the Chinese title), 2026. [Original publication record](https://link.cnki.net/urlid/61.1167.g3.20260728.1418.010).
- **Event coverage**: October 2018 – February 2025 (`1,293` unique source news documents across retained QA items).
- **Source QA composition**: `3,882` QA pairs comprising `1,295` factual, `1,294` synthesis (summarization), and `1,293` reasoning questions. The construction workflow retains `3,775` QA identifiers (`11,325` triples), each with three requested difficulty targets (`Easy`, `Medium`, `Hard`).
- **Presentation note**: The released JSON/TXT files preserve original Chinese texts, identifiers, labels, and similarity scores; desensitized examples shown in the manuscript are strictly for presentation clarity.

## Files and encoding

All files use UTF-8 encoding. `NHMil_QA.txt` is formatted as a JSON array despite its `.txt` extension; `NHMil_event.txt` is plain event text; all `.json` datasets are JSON arrays.

- **Recommended (`v2.0`, Manuscript Revision Standard)**: Use `experiments/data/train_docsplit.json` for training and `experiments/data/eval_docsplit.json` for evaluation. Source news documents are strictly disjoint (`0` overlap).
- **Legacy (`v1.0`, Historical Archive)**: `experiments/data/train_split.json` and `experiments/data/eval_split.json` split by `original_id` only and are retained solely for backward compatibility with `v1.0` checksums and archived logs.

## Record schema

| Field | Type | Meaning |
| --- | --- | --- |
| `query` | string | Original complex news question |
| `pos` | array of strings | Positive source evidence document (single element in this release) |
| `neg` | array of strings | Constructed counterfactual hard negative document (single element) |
| `metadata` | object | Construction, difficulty, and verification metadata |

| Metadata field | Meaning |
| --- | --- |
| `original_id` | QA identifier |
| `attack_strategy` | Legacy code key for the candidate generation strategy |
| `affected_axis` | Assigned perturbation category prior to generation |
| `similarity_score` | Dual-embedding weighted similarity $S(D^+, D^-) = 0.7 S_{\text{Qwen}} + 0.3 S_{\text{BGE}}$, rounded to four decimals |
| `sim_gap` | $1 - S(D^+, D^-)$, rounded to four decimals |
| `adversarial_turns` | Selected candidate's inner refinement turn index |
| `verifier_is_contradictory` | Verification pass indicator |
| `difficulty` | Requested target difficulty: `Easy`, `Medium`, or `Hard` |
| `actual_difficulty` | Observed difficulty tier used for curriculum scheduling and stratified evaluation |
| `difficulty_matched` | Agreement between requested and observed difficulty |
| `quality_status` | Selection status (`target_hit` or `out_of_range_kept`) |
| `answer_anchor_changed` | Surface answer-anchor change indicator |
| `answer_anchor_status` | Anchor screening status string |
| `changed_answer_anchors` | Up to five reference answer spans altered in the candidate |

## Difficulty and perturbation groupings

Observed difficulty uses the unrounded dual-embedding weighted similarity: Easy $[0.50, 0.75)$, Medium $[0.75, 0.85)$, Hard $[0.85, 0.95)$.

| Group | Full dataset (`11,325`) | `v2.0` Train (`train_docsplit.json`) | `v2.0` Eval (`eval_docsplit.json`) |
| --- | ---: | ---: | ---: |
| Easy | 3,276 | 2,789 | 487 |
| Medium | 1,719 | 1,461 | 258 |
| Hard | 6,330 | 5,377 | 953 |
| **Total triples** | **11,325** | **9,627** | **1,698** |
| **Unique QA IDs** | **3,775** | **3,209** | **566** |
| **Unique source docs** | **1,293** | **1,099** | **194** |

There are `8,042` target hits (`71.01%`) and `3,283` retained out-of-target candidates within the global $[0.50, 0.95)$ range. Recorded task categories map to the four perturbation axes in the manuscript as follows:

- `Factual`: Entity axis
- `Reasoning`: Relation / logic axis (including synthesis questions routed here)
- `Temporal`: Temporal axis
- `Spatial` and `Temporal_Spatial`: Geographical / spatiotemporal axis

## Document-disjoint split (`v2.0`) and evidence boundary

1. **Cross-document isolation (`v2.0`)**: `train_docsplit.json` and `eval_docsplit.json` are constructed by grouping all records by exact source document `pos[0]`, deterministically shuffling document groups (`seed=42`), and reserving `194` documents (`566` QA IDs / `1,698` triples) for evaluation and `1,099` documents (`3,209` QA IDs / `9,627` triples) for training. Both **source-document overlap** and **QA-ID overlap** are strictly `0`.
2. **Evidence taxonomy (Manuscript Section 3.2)**: Under single-document evidence retrieval, a positive document $D^+$ must satisfy the necessary core condition set for the reference answer. Perturbing a necessary premise, entity attribution, causal direction, or spatiotemporal boundary converts the document into contradictory/invalid evidence (negative). Based on sentence-level alignment and lead-sentence core-premise rules over multi-point synthesis and reasoning items (`6,666` triples), `99.32%` undergo lead-sentence spatiotemporal premise perturbation (`49.61%`) or global relation/multi-sentence logic restructuring (`49.71%`), with only `0.68%` localized to a single sub-point (conservative partial-support residual estimate: `1.65%`).

## Quality audit summary (Manuscript Section 4.6)

- **Manual inspection**: `200` stratified samples (30% Easy / 20% Medium / 50% Hard) achieved `95.50%` pass rate.
- **Query-aware quadruple audit ($N=500$, 12-cell stratified, `seed=42`)**: Evaluating full `(query, answer, D+, D-)` quadruples with explicit text diffs yields `61.80%` core condition broken (Type A), `14.20%` reasoning/logic premise impaired (Type B; combined effective disruption `76.00%`), `3.60%` partial sub-point retention (Type C), **`3.80%` strictly irrelevant peripheral edit false negatives (Type D1)** (`2.05%` Easy / `2.74%` Medium / `4.98%` Hard; `0.00%` Geo / `2.94%` Entity / `3.31%` Relation / `5.19%` Temporal; reweighted non-peripheral rate `96.34%`), and `16.60%` high-similarity semantic paraphrase boundary cases (Type D2).

Negative documents are synthetic training data and must not be treated as factual news reports.
