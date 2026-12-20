# 03 · Research Protocol — Initial Draft (Deliverable No. 3)

**File:** [`Deliverable_03_Research_Protocol_Jesus_Inca.pdf`](Deliverable_03_Research_Protocol_Jesus_Inca.pdf)

| | |
|---|---|
| **Course** | Research Methods and Scientific Integrity in AI and Advanced Technologies |
| **Program** | Doctoral Program in Deep Tech, AI & Emerging Technologies — UNMSM |
| **Student** | Eng. Jesús Vicente Inca Cárdenas |
| **Instructor** | Dr. Loveleen Gaur |
| **Term** | 2026-II |

## Summary

Full ten-component research protocol (title, abstract, introduction, literature review, research questions/hypotheses/objectives, methodology, ethics, expected results, timeline & budget, references). It carries forward the paradigm of Deliverable 1 and the method decision of Deliverable 2, incorporating the instructor's feedback.

### Refined title
> *A Verifiable, Human-in-the-Loop Generative AI Model for Contractual Clause Recommendation in Regulated Fiduciary Institutions*

The title now makes explicit two commitments: the artefact is **advisory** (human authority over every clause) and its central quality is **verifiability** (traceability of every recommendation to a contrastable normative or contractual source).

### Problem statement
- Peruvian trusts are governed by Law No. 26702 and SBS Resolution No. 1010-99. The three SBS-supervised fiduciary service companies administered about **S/ 78.1 billion** in trust assets (July 2026).
- Commercial legal RAG tools still hallucinate in **17–33%** of responses (Magesh et al., 2025). RAG alone does not guarantee verifiability.
- In the host institution's as-is process, analysts draft from typology-specific templates. No explicit step checks each clause against the applicable norms.
- Law No. 31814 and Supreme Decree No. 115-2025-PCM (in force since January 2026) require human oversight and risk-based classification of AI uses.

### Research questions and hypotheses

| Code | Question / hypothesis |
|---|---|
| **RQ1 — Design** | What design principles govern a clause-recommendation artefact whose outputs are attributable, at proposition level, to identified and temporally valid sources? |
| **RQ2 — Evaluation** | Does it achieve higher attribution and lower hallucination than B0, B1 and B3, while staying non-inferior in legal correctness? |
| **RQ3 — Risk & ethics** | Which confidentiality, automation-bias, outdated-source and accountability risks emerge, and which safeguards manage them? |
| **H1** | B2 achieves higher citation precision and recall than standard RAG (B1). |
| **H2** | B2 produces a lower proportion of hallucinated propositions than B1 and B0. |
| **H3 (non-inferiority)** | The share of queries with ≥1 legally acceptable suggestion under B2 is not lower than B1 by more than a prespecified margin Δ. |

### Methodology
- **Approach:** Design Science Research (Peffers et al., 2007) grounded in critical realism. Evaluation episodes are planned with FEDS (Venable et al., 2016), from formative/artificial to summative/naturalistic.
- **Artefact (7 components):** de-identification pipeline · versioned knowledge base of precedents and norms · query autocompletion · hybrid retrieval · generation with a self-hosted LLM · proposition-level **verifiability layer** (support + in-force check + abstention) · human review interface (accept / edit / reject).
- **Bounded task:** one clause family within one trust type, in one SBS-supervised institution.
- **Conditions:** B0 no retrieval · B1 standard RAG · **B2 proposed artefact** · B3 current institutional practice. B0–B2 share the same base model.
- **Gold standard:** 2–3 external lawyers (≥5 years of experience), a written guideline, Krippendorff's α ≥ 0.67 (≥ 0.80 preferred) and senior adjudication. The researcher does not annotate.
- **Analysis:** k seeded runs per query, mixed-effects logistic regression, paired bootstrap CIs, Holm–Bonferroni correction, and a one-sided CI for the non-inferiority margin. Sample size comes from an a priori power analysis, and the study is preregistered on OSF.

| Measure | Role |
|---|---|
| Attribution quality (citation P/R + AIS span judgements) | Primary |
| Hallucination rate (unsupported / misattributed) | Primary |
| Legal correctness (max-severity rubric) | Primary (non-inferiority) |
| Citation faithfulness, outdated-source rate, abstention, review effort | Secondary |
| Accepted / edited / rejected suggestions | Process |

### Ethics and legal framework
- Approval from the UNMSM ethics committee and written institutional authorisation are required **before** any data are processed.
- The study applies banking secrecy (Law No. 26702, art. 140), data protection (Law No. 29733; Supreme Decree No. 016-2024-JUS, which replaces the Supreme Decree No. 003-2013-JUS cited in D1) and AI rules (Law No. 31814; Supreme Decree No. 115-2025-PCM).
- The artefact is provisionally classified as **acceptable-risk** (art. 22.2). The study voluntarily adopts the high-risk safeguards: human oversight (art. 31.4), a record of operating principles (art. 31.1) and an impact assessment (art. 32).
- Processing is on-premise with a self-hosted model. Stopping rules apply to data leaks or highest-severity recommendations. The researcher's insider position is declared.

### Timeline (36 months)
| Months | Milestone |
|---|---|
| 1–6 | Approved protocol, ethics submission, PRISMA review, selection of trust type and clause family |
| 7–12 | De-identification pipeline, knowledge base, prototype alpha, annotator calibration |
| 13–18 | Verifiability layer, formative evaluation, AI impact assessment, preregistration |
| 19–24 | Frozen knowledge-base snapshot, gold standard, summative evaluation B0–B2 + B3 |
| 25–30 | Statistical analysis, naturalistic demonstration, external expert panel |
| 31–36 | Design principles, manuscripts, dissertation and defence |

A preliminary budget lists the cost items and their sources: legal annotators, adjudicator/panel, on-premise compute, secure data management and literature access.

## Role in the research arc
This protocol is the reference document for the rest of the course. D4 replaces its preliminary literature review with a PRISMA review. D5 and D7 apply its reproducibility and documentation commitments. D11 turns its data-protection section into a full Data Management Plan.
