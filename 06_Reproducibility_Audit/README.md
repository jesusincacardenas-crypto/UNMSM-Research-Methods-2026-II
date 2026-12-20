# 06 · Reproducibility Audit of a Published Legal RAG Study (Deliverable No. 6)

| | |
|---|---|
| **Course** | Research Methods and Scientific Integrity in AI and Advanced Technologies |
| **Program** | Doctoral Program in Deep Tech, AI & Emerging Technologies — UNMSM |
| **Student** | Eng. Jesús Vicente Inca Cárdenas |
| **Instructor** | Dr. Loveleen Gaur |
| **Term** | 2026-II |

## Files
| File | Content |
|---|---|
| [`D6_Reproducibility_Audit_Jesus_Inca.pdf`](D6_Reproducibility_Audit_Jesus_Inca.pdf) | Audit report |
| [`Paper_68-A_New_Metadata_Aware_Retrieval_Augmented_Generation.pdf`](Paper_68-A_New_Metadata_Aware_Retrieval_Augmented_Generation.pdf) | Audited paper (open access, IJACSA) |

## Audited paper
Jove-Ticona, A. V., Duarte-Coaquera, L. J., Chaparro-Cruz, I. N., Cabana-Yupanqui, S. B., & Chaparro-Guerra, A. (2026). *A new metadata-aware retrieval-augmented generation (RAG) architecture for trustworthy legal question answering.* IJACSA, 17(8), 741–751. https://doi.org/10.14569/IJACSA.2026.0170868

It is the **closest published antecedent** to the thesis: a legal RAG system in Spanish, built and evaluated in Peru (study A7 in D4). The paper compares naive RAG with metadata-aware RAG on Peruvian labour law, using 150 question–answer pairs, 3 open-weight LLMs (Llama-3.1-8B, GPT-OSS-20B, Gemma-3-27B) and 4 RAGAS metrics. It reports gains of 13.1–28.2%, t(11) = 15.49 and Cohen's d = 4.47.

**Audit scope:** the article, a snapshot of the public repository (commit `a0cda0fd`), and a re-computation of the reported statistics from Table II with SciPy. The LLM pipeline was not re-executed because the evaluation set is not public.

## Reproducibility scorecard (Yes = 2, Partial = 1, No = 0)

| Item | Rating | Key evidence |
|---|---|---|
| Seeds / repeated runs | **NO** | Single run per configuration, stochastic decoding, no seed |
| Splits described | PARTIAL | 150-pair test set described but not released; no separate dev set |
| Leakage checked | **NO** | Pairs generated from corpus chunks; verbatim single-passage answers; co-author validator |
| Tuning separated | PARTIAL | Final hyperparameters reported, but not how they were chosen |
| Statistical test named | YES | Shapiro–Wilk, paired t-test, regression. The 12 pooled units are not independent |
| Effect size and CI | YES | d and 95% CI reproduce exactly. No per-metric or per-model CIs |
| External validation | **NO** | One corpus, one synthetic evaluation set, no real queries |
| Compute documented | PARTIAL | Hardware documented. Library, RAGAS and Ollama tag versions missing |
| Code and data available | PARTIAL | Code and corpus public. Evaluation set, RAGAS scripts and results are git-ignored |

**Score: 8/18 (44.4%).** This is a descriptive heuristic, not a validated index.

## Main findings
- **Analytical reproducibility: full.** Every reported statistic (mean difference 0.164, SD 0.0367, Shapiro–Wilk, t-test, CI [0.141, 0.187], d = 4.47, regression slope) was recomputed exactly from Table II.
- **Computational reproducibility: low.** The evaluation set, the evaluation code and per-question results are missing.
- **Paper–repository drift:** temperature, chunk size, top-k and the embedding-model defaults in the code differ from the values reported in the paper. `requirements.txt` has no versions.
- **Unit-of-analysis problem:** the 12 "paired observations" are 3 models × 4 metrics averaged over the same questions, so they are not independent, and this inflates the evidence.

**Overall judgment: PARTIAL.** Methodological transparency is moderate and analytical reproducibility is full, but computational reproducibility is low and external validity is limited.

## Three priority recommendations
1. **Release a frozen evaluation package:** the 150 pairs with source IDs, the generating model and prompt, the RAGAS configuration, the scripts, per-question scores, pinned dependencies and a tagged release with a licence.
2. **Fix the unit of analysis and quantify variance:** seeded repeated runs, and question-level paired bootstrap or mixed-effects models with correction for multiple comparisons.
3. **Build an independent gold standard and validate externally:** questions created without access to the proposed segmentation, external validators with reported agreement, human attribution and correctness judgements, and real queries.

## Implications for the thesis
- **Gold standard:** external lawyers, a written guideline and Krippendorff's α ≥ 0.67.
- **Independence rule:** queries and gold passages are created without access to the artefact's segmentation or metadata. This rule was carried into the D7 Model Card.
- **Attribution ≠ correctness:** human attribution judgements plus a separate legal-correctness rubric.
- **Unit of analysis:** the drafting query, with k seeded runs and mixed-effects models.
- **Frozen executable package:** the D5 scaffold (pinned environment, DVC, MLflow, stranger test). Each parameter is read from one config file.
- **Temporal validity:** validity dates per provision and evaluation on a dated snapshot.
