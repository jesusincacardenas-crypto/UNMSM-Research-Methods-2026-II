# 07 · Model Card + Dataset Datasheet (Deliverable No. 7)

| | |
|---|---|
| **Course** | Research Methods and Scientific Integrity in AI and Advanced Technologies |
| **Program** | Doctoral Program in Deep Tech, AI & Emerging Technologies — UNMSM |
| **Student** | Eng. Jesús Vicente Inca Cárdenas |
| **Instructor** | Dr. Loveleen Gaur |
| **Term** | 2026-II |
| **Current version** | **v0.1** (20 December 2026), aligned with Deliverable 11 |

## Deliverable
Session 7 deliverable: a **Model Card** (Mitchell et al., 2019) for the doctoral research artefact, and a **Datasheet** (Gebru et al., 2021) for its planned evaluation dataset.

### Research artefact
**VeriClause-HITL v0.1** is a verifiable, human-in-the-loop clause-recommendation assistant for one clause family in one SBS-supervised fiduciary institution. Every candidate clause cites precedent clauses and normative provisions in force. Candidates without support are withheld, and a legal analyst makes the decision.

## Evidence status
**Pre-implementation specification.** The artefact has not been built or evaluated, and no thesis result is claimed. As of December 2026, no contract has been extracted or de-identified for research purposes. Fields that are still open are marked `UNKNOWN — to investigate`.

## What changed in v0.1 (20 December 2026)
v0.1 aligns the documentation with the Data Management Plan of [Deliverable 11](../11_Responsabible_Data_Management/README.md). **No result was added or changed.**

| Section | v0.0 (22 Oct 2026) | v0.1 (20 Dec 2026) |
|---|---|---|
| 2.1 Generation model | UNKNOWN | Candidates: Qwen3 / Mistral Small (Apache 2.0), BGE-M3 embeddings (MIT). Frozen before the formative evaluation |
| 2.1 License | UNKNOWN | Code MIT; docs CC BY 4.0; LEDGAR proxy CC BY 4.0 |
| 2.5 Preprocessing | UNKNOWN pipeline | Pattern rules + Spanish NER + manual review. Threshold: 0 residual identifiers in ≥300 clauses (95% upper bound ≈ 1%) |
| 2.6 Training data | Provider data UNKNOWN | Documented from the selected model's card when it is frozen |
| 3.3 Timeframe | Months 19–24, dates UNKNOWN | De-identification in Q1 2027 (months 7–12). Evaluation data in months 19–24 |
| 3.6 License / restrictions | UNKNOWN | Public materials CC BY 4.0 / MIT. Contract-derived data have no public licence (D11 §6) |
| 3.7 Retention / deletion | UNKNOWN | On-premise in Peru. Retained 5 years after the defence, then deleted with a signed record by the IT Development team (D11 §7) |
| Crosswalk EU IV(2) | LLM not fixed | LLM candidates named but not frozen |

## Files
| File | Content |
|---|---|
| [`model_card.md`](model_card.md) | Model Card, 9 sections (v0.1) |
| [`datasheet.md`](datasheet.md) | Datasheet, 7 sections (v0.1) |
| [`documentation_scorecard.md`](documentation_scorecard.md) | Self-audit, **8/8** |
| [`regulatory_crosswalk.md`](regulatory_crosswalk.md) | Educational gap analysis against EU AI Act Annex IV and Peru's Supreme Decree No. 115-2025-PCM (4 COVERED, 5 PARTIAL, 1 GAP) |
| [`REPRODUCIBILITY_REPORT.md`](REPRODUCIBILITY_REPORT.md) | Environment, evidence status and integrity boundary |
| [`results_summary.json`](results_summary.json), `fig_*.png` | Results of the proxy exercises (seed variance, compute-matched comparison, ablation) |
| [`Notebook_HandsOn_Inca.ipynb`](Notebook_HandsOn_Inca.ipynb) / [`Notebook_HandsOn_Executed_Inca.ipynb`](Notebook_HandsOn_Executed_Inca.ipynb) | Customised Session 7 notebook, clean and executed |
| [`D7_Model_Card_Datasheet_Jesus_Inca.pdf`](D7_Model_Card_Datasheet_Jesus_Inca.pdf) / [`.docx`](D7_Model_Card_Datasheet_Jesus_Inca.docx) | Report (v0.1) |

## Key content
- **Intended use:** advisory recommendation of 2–3 candidate clauses with citations. **Not** for autonomous adoption, legal advice, decisions about individuals, regulatory reporting or evaluating employees.
- **Metrics:** attribution quality (citation P/R + AIS), hallucination rate by type, and legal correctness (non-inferiority, max-severity rubric). Variation comes from k seeded runs, mixed-effects models and Holm–Bonferroni correction.
- **Proxy component evidence (D5):** the LEDGAR clause-type recogniser reaches macro-F1 **92.39% ± 0.11%** over 7 seeds, against 0.48% for the majority baseline. Per-class F1 ranges from 0.98+ (Governing Laws) to 0.68 (General).
- **Independence rule** (from the D6 audit): queries and gold passages are created without access to the artefact's segmentation or outputs.

## Data used by the notebook
Exercises 1–3 and 7–10 run on the public **LEDGAR clause subset** versioned in Deliverable 05 (MD5 `bc995ef9bacb814a07d06dbecad47ad0`). Retrieve it first:

```bash
cd ../05_Reproducible_ML_Pipeline && python -m dvc repro prepare && cd ../07_Model_Card_Datasheet
jupyter nbconvert --to notebook --execute Notebook_HandsOn_Inca.ipynb
```

> The D5 DVC remote is a local directory on the author's machine. Anyone else rebuilds the subset from the pinned Hugging Face revision (`dvc repro prepare`) and DVC checks it against the MD5 in `dvc.lock`. On the author's machine, `python -m dvc pull` also works.

## Integrity boundary
The LEDGAR results are **course demonstrations on a public English-language proxy**. They are not evidence about the attribution, hallucination or legal correctness of the artefact.
