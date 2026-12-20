# UNMSM Research Methods 2026-II

Repository of deliverables for the course **Research Methods and Scientific Integrity in AI and Advanced Technologies**, part of the **Doctoral Program in Deep Tech, Artificial Intelligence & Emerging Technologies** at Universidad Nacional Mayor de San Marcos (UNMSM).

| | |
|---|---|
| **Course Instructor** | Dr. Loveleen Gaur |
| **Student** | Eng. Jesús Vicente Inca Cárdenas |
| **Term** | 2026-II |

## Research topic

All the course deliverables build the same doctoral proposal, one step at a time:

> *"A Verifiable, Human-in-the-Loop Generative AI Model for Contractual Clause Recommendation in Regulated Fiduciary Institutions"*

The project designs and evaluates **VeriClause-HITL**, a Spanish-language generative AI artefact for an SBS-supervised fiduciary institution. It recommends 2–3 candidate contractual clauses for a legal analyst. Every recommendation is **traceable to a contrastable normative or contractual source** (verifiability), and any candidate without support is withheld. The artefact is compared against a no-retrieval baseline (B0), standard RAG (B1) and current institutional practice (B3) on attribution quality, hallucination rate and legal correctness. The approach is **Design Science Research grounded in critical realism**.

> **Evidence status (December 2026):** the artefact is a pre-implementation specification. No thesis result is claimed, and no institutional contract has been extracted or de-identified for research. The only data processed so far are public (a LEDGAR subset used as a reproducibility proxy).

## Repository structure

| Folder | Deliverable | Content | Key output |
|---|---|---|---|
| [`01_Paradigm_Justification`](01_Paradigm_Justification/README.md) | D1 | Epistemological statement | DSR + critical realism; operationalisation of *verifiability* |
| [`02_Method_Fit_Matrix`](02_Method_Fit_Matrix/README.md) | D2 | Method fit matrix (4 candidates × 5 weighted criteria) | **DSR selected** (4.65/5); scope: 1 prototype, 1 institution, 1 task |
| [`03_Research_Protocol`](03_Research_Protocol/README.md) | D3 | Full ten-component research protocol | RQ1–RQ3, H1–H3, conditions B0–B3, gold standard, 36-month timeline |
| [`04_Mini_Systematic_Review`](04_Mini_Systematic_Review/README.md) | D4 | PRISMA 2020 mini systematic review + screening log | 2,913 records → **10 studies**; 4 gaps; human check of 150 records (100% agreement) |
| [`05_Reproducible_ML_Pipeline`](05_Reproducible_ML_Pipeline/README.md) | D5 | Reproducible ML pipeline (Git + DVC + MLflow + Docker) | Clause-type macro-F1 **0.9239 ± 0.0011** over 7 seeds; automated stranger test |
| [`06_Reproducibility_Audit`](06_Reproducibility_Audit/README.md) | D6 | Reproducibility audit of Jove-Ticona et al. (2026) | Score **8/18**; full analytical but low computational reproducibility |
| [`07_Model_Card_Datasheet`](07_Model_Card_Datasheet/README.md) | D7 | Model Card + Datasheet (**v0.1**, aligned with D11) | 9 + 7 sections; scorecard 8/8; EU AI Act / Peru Supreme Decree 115-2025-PCM crosswalk |
| [`11_Responsible_Data_Management`](11_Responsible_Data_Management/README.md) | D11 | Data Management Plan + 12-item legal compliance checklist | FAIR "as open as possible, as closed as necessary"; 6 mandatory gates before processing |
| [`13_Publication_Ethics_and_Integrity`](13_Publication_Ethics_and_Integrity/README.md) | D13 | Retracted-paper analysis + personal AI use policy | Case of AI-fabricated references (5 of 15 real); GREEN / AMBER / RED policy |
| [`14_Reviewers_Chair`](14_Reviewers_Chair/README.md) | D14 | Calibration review, rigor lab, protocol self-review | Power analysis: **≈155–231 queries**; self-review score 3.60/5 |

Each folder has its own `README.md` that summarises the corresponding report and lists its files.

## How the research progresses across deliverables

1. **D1 — Paradigm.** Adopts Design Science Research under critical realism. States the preliminary research question and operationalises *verifiability* as attribution (citation precision/recall and span-level judgements). Notes the open tension that verifiability is not correctness.
2. **D2 — Method.** Scores four methods against weighted criteria and selects **DSR** as the governing method. Mixed methods are kept as an evaluation strategy inside the DSR cycle.
3. **D3 — Protocol.** Turns the design into a full protocol: refined title, three RQs, three testable hypotheses (including non-inferiority in legal correctness), a seven-component artefact, conditions B0–B3, an expert gold standard (Krippendorff's α ≥ 0.67), preregistration, the legal framework (Law No. 26702, Law No. 29733, Law No. 31814) and a 36-month timeline.
4. **D4 — Systematic review.** Replaces the preliminary evidence map with a PRISMA 2020 review. It finds that legal RAG in Spanish already exists in Peru, which narrows the contextual gap. The thesis contribution is reframed as the *combination* of clause recommendation, proposition-level attribution, a human baseline and an SBS fiduciary setting. AI-assisted screening was checked by hand on a stratified sample of 150 records.
5. **D5 — Reproducibility in practice.** Builds a fully reproducible pipeline for a candidate component (a clause-type recogniser on public LEDGAR data). It reports mean ± SD over 7 seeds and pins data, code and environment.
6. **D6 — Auditing others.** Audits the closest antecedent (study A7 of D4). The lessons (independent gold standard, unit of analysis, repeated runs, a frozen package) are carried back into the protocol.
7. **D7 — Documentation.** Documents the planned artefact and dataset with a Model Card and a Datasheet, keeping specification, proxy evidence and course demonstrations apart. **v0.1** fills the earlier "UNKNOWN" fields using D11.
8. **D11 — Responsible data management.** Data Management Plan (7 sections) and legal compliance checklist (12 items). It covers on-premise de-identification with a residual re-identification test, the access levels, retention and deletion rules, and the gates that must be closed before any contract text is processed.
9. **D13 — Publication ethics.** Analyses a paper retracted for AI-fabricated references and sets a signed personal AI use policy (GREEN / AMBER / RED zones, disclosure statement, prompt log). The policy governs how AI is used in the thesis.
10. **D14 — The reviewer's chair.** Calibrates the author's reviewing against an instructor key. Runs a rigor lab (seeds, independence, power) and applies it to the thesis: 155–231 queries for 80% power, with sample size counted in queries rather than runs. Reviews the author's own protocol (3.60/5) and names the fatal risk to watch (knowledge-base/query leakage).

## Recent updates (December 2026)

- **D13 and D14 added:** publication ethics and AI use policy; reviewer's chair (calibration, rigor lab, self-review).

- **D11 added:** Data Management Plan and Legal Compliance Checklist (`.pdf` + `.docx`).
- **D7 updated to v0.1:** the report and the Markdown files (`model_card.md`, `datasheet.md`, `regulatory_crosswalk.md`, `documentation_scorecard.md`, `REPRODUCIBILITY_REPORT.md`) now match D11. They add candidate models and licences, the de-identification pipeline and threshold, the timeframe, and the retention and deletion rules. No result was changed.
- **D4 updated:** a human verification sample of 150 records (sheet `Revision_150`) was added, together with a corrected screening log. The log keeps the name the report cites (`D4_screening_log_Inca.xlsx`).
- READMEs were added or completed for every deliverable.
- Added `LICENSE` (MIT), `LICENSE-docs.md` (CC BY 4.0) and the AI-use log `docs/ai-use/prompt_log.md`. Renamed the D11 folder to `11_Responsible_Data_Management`.

## Licences

- **Code** (scripts, pipeline, notebooks): MIT. See [`LICENSE`](LICENSE).
- **Documentation** (reports, READMEs, Model Card, Datasheet, figures): CC BY 4.0. See [`LICENSE-docs.md`](LICENSE-docs.md).
- **Third-party material keeps its own licence.** The LEDGAR subset is CC BY 4.0 (LexGLUE release). The audited paper in `06_Reproducibility_Audit/` belongs to its authors and publisher (IJACSA, open access).

The licences follow the proposal in D11, Section 2.

## AI-use disclosure

Use of generative AI in preparing these deliverables is logged in [`docs/ai-use/prompt_log.md`](docs/ai-use/prompt_log.md), as declared in D4 and D11.

## Confidentiality note

All content is for an academic assignment and uses public, regulatory or example data. No real, non-anonymised client, contract or transaction information is included, in line with the corporate data-use policy and the D11 Data Management Plan. Nothing derived from contracts will ever be uploaded to this repository.
