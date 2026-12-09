# Reproducibility Guide (`v2.0`)

## 1. Verify released data integrity

All released data files and evaluation logs are checksummed in `SHA256SUMS`:

```bash
sha256sum -c SHA256SUMS
```

Check `docs/validation_summary.json` for exact record counts, difficulty breakdowns, and zero-overlap verification metrics of the `v2.0` document-disjoint splits (`train_docsplit.json` and `eval_docsplit.json`).

## 2. Multi-agent counterfactual construction workflow

The construction pipeline coordinates four decoupled components:

1. **Candidate generation agent**: Receives `(query, answer, D+)` and perturbation-axis/difficulty constraints to produce counterfactual candidate documents `D-`.
2. **Dual-embedding similarity feedback**: Computes weighted cosine similarity $S(D^+, D^-) = 0.7 S_{\text{Qwen3-8B}} + 0.3 S_{\text{BGE-large-zh}}$ to guide iterative refinement toward target intervals (`Easy [0.50, 0.75)`, `Medium [0.75, 0.85)`, `Hard [0.85, 0.95)`) while preventing query-stuffing and single-model self-bias.
3. **Rule screening**: Enforces the global similarity bound $[0.50, 0.95)$ and answer-anchor perturbation checks.
4. **Blind semantic verification agent**: Operates in a context-isolated blind-review state (without generation prompts or reasoning traces) to mitigate confirmation bias and verify factual divergence and topical/terminological retention.

## 3. Curriculum fine-tuning protocol

All `BGE-Align` and `BGE-Align-QDiff` runs use the same base encoder (`BAAI/bge-large-zh-v1.5`) and identical hyperparameters:

| Hyperparameter | Value |
| --- | --- |
| Base encoder | `BAAI/bge-large-zh-v1.5` |
| Epochs | `3` |
| Max sequence length | `512` |
| Effective batch size | `32` (microbatch `8` × gradient accumulation `4`) |
| Learning rate | `2e-5` (AdamW, weight decay `0.01`, cosine schedule, `10%` warmup) |
| Gradient clipping | `1.0` |
| Random seed | `42` |
| Curriculum sampling ratios (Easy : Medium : Hard) | Epoch 1 `0.6 : 0.3 : 0.1` → Epoch 2 `0.2 : 0.6 : 0.2` → Epoch 3 `0.1 : 0.3 : 0.6` |

### Difficulty scheduling variants

- **`BGE-Align` (Primary method)**: Partitions `train_docsplit.json` by observed dual-embedding document similarity $S(D^+, D^-)$ into Easy (`2,789`), Medium (`1,461`), and Hard (`5,377`).
- **`BGE-Align-QDiff` (Ablation, Manuscript Table 9)**: Uses identical `train_docsplit.json` triples and identical tier proportions, replacing $S(D^+, D^-)$ with zero-shot query relative matching difficulty $\Delta s_{\text{qdiff}} = s(q, D^-) - s(q, D^+)$ computed strictly on the training split.

## 4. Evaluation protocols

Two complementary protocols are reported in the revised manuscript:

1. **Pairwise fine-grained discrimination (`N = 1,698`)**: Computes cosine similarities $s(q, D^+)$ and $s(q, D^-)$ on normalized embeddings, reporting Fact Discrimination Rate (FDR, proportion of strict positive wins $s(q, D^+) > s(q, D^-)$) and Average Margin ($\mathbb{E}[s(q, D^+) - s(q, D^-)]$).
2. **24-candidate mixed retrieval pool (`N = 1,698` cases)**: For each evaluation triple, ranks the positive document $D^+$ against a 24-document candidate pool consisting of `1` positive document + `1` paired counterfactual hard negative + `22` top-ranked BM25 distractor news documents retrieved from the full `1,293`-document corpus, reporting `P@1 / Recall@1`, `Recall@5`, and `MRR@10`.

## 5. Summary table regeneration

To regenerate the archived `v1.0` summary tables from the saved JSON logs without GPU/API dependencies:

```bash
python results/summarize_results.py
```

The `v2.0` revised-manuscript tables (Tables 6, 8, 9, and Section 4.6 quality audit) are recorded in `results/tables/revision_results.md`.
