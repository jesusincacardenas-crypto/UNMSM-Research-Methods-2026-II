# 11 · Data Management Plan and Legal Compliance Checklist (Deliverable No. 11)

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
| [`Deliverable_11_INCA_Jesus.pdf`](Deliverable_11_INCA_Jesus.pdf) | Final report |
| [`Deliverable_11_INCA_Jesus.docx`](Deliverable_11_INCA_Jesus.docx) | Editable source |

## Evidence status
> **Prospective plan.** As of December 2026, no contract has been extracted or de-identified for research purposes. No pending safeguard is presented as already implemented. De-identification is scheduled for **Q1 2027** and starts only after the gates in Section III are closed. The only data processed so far are public: the LEDGAR proxy subset used in D5 and D7.

## Summary

Session 11 deliverable on responsible data management (FAIR principles, privacy and the law) for **VeriClause-HITL**, the Spanish-language, human-in-the-loop clause-recommendation assistant of the thesis.

### I. Data Management Plan (seven sections)

| # | Section | Key commitments |
|---|---|---|
| 1 | **Research data description** | Five linked components: (A) de-identified precedent clauses from a pool of ~2,700 trust contracts, restricted to one clause family; (B) normative corpus with validity and consultation dates; (C) drafting queries; (D) system outputs, citations and run metadata in MLflow; (E) gold annotations. Formats: JSONL/Parquet, CSV, JSON, with a data dictionary. Planning estimate of 155–231 queries, fixed by power analysis. |
| 2 | **FAIR compliance** | "As open as possible, as closed as necessary." Code, schemas, guideline, synthetic examples and aggregates go on GitHub, versioned with Git/DVC and archived on Zenodo with a DOI per milestone. Licences: **MIT** (code) and **CC BY 4.0** (docs). Candidate models: Qwen3 / Mistral Small (Apache 2.0), BGE-M3 (MIT). |
| 3 | **Anonymisation and privacy** | On-premise de-identification with typed placeholders. The re-identification key is held by the host institution, not by the researcher. Pipeline: pattern rules (DNI, RUC, accounts, amounts, dates) + a Spanish NER + manual review. **Acceptance threshold:** 0 residual direct identifiers in ≥300 clauses reviewed by a second person (95% upper bound ≈ 1%, rule of three). |
| 4 | **Storage, security and backup** | Institutional infrastructure only, with a self-hosted on-premise LLM and no external AI API. MFA, least-privilege roles, encryption at rest and in transit, access logs, 3-2-1 backups. The IT area has confirmed the arrangement in writing. |
| 5 | **Legal and ethical compliance** | Law No. 29733 + Supreme Decree No. 016-2024-JUS. Banking secrecy (Law No. 26702, art. 140) also covers legal-entity clients. SBS Resolution No. 1010-99. Law No. 31814 + Supreme Decree No. 115-2025-PCM: acceptable-risk, with high-risk safeguards adopted voluntarily. UNMSM ethics approval, consent of annotators and analysts, declared conflict of interest, and notification to the ANPD within 48 h of a breach. |
| 6 | **Sharing and access** | Public: code, schemas, normative metadata, LEDGAR proxy. Public after disclosure review: synthetic examples and aggregates. Restricted: de-identified clauses, outputs, annotations. **Never shared:** raw contracts, client data, the re-identification key. |
| 7 | **Retention and deletion** | 5 years after the thesis defence, or longer if required. The deletion date (defence + 5 years) is recorded within 30 days of the defence, and the deletion is documented in a signed record by the host institution's IT Development team. |

### II. Legal compliance checklist (12 items)

| # | Control | Status |
|---|---|---|
| 01 | Lawful basis for processing documented | PENDING |
| 02 | Specific, informed, documented consent | PENDING |
| 03 | Sensitive personal data identified | SPECIFIED IN PLAN |
| 04 | Data minimisation | SPECIFIED IN PLAN |
| 05 | Law No. 29733 obligations mapped | PARTIAL |
| 06 | GDPR applicability assessed (Art. 3) | PRELIMINARY |
| 07 | Cross-border transfer safeguards | N/A BY DESIGN (on-premise) |
| 08 | Storage location, encryption, access controls | CONFIRMED |
| 09 | Personal-data breach-response plan | PENDING |
| 10 | Retention period and secure-deletion date | SPECIFIED IN PLAN |
| 11 | Data Protection Officer consulted | TO BE ASSESSED |
| 12 | CARE principles (Indigenous data) | N/A (justified) |

Decision rule: every item must be "Yes" or a justified "N/A" **before** any contract-derived data are processed. "Specified in plan" does not mean implemented or approved.

### III. Mandatory gates before processing any contract text
1. UNMSM ethics approval and written institutional authorisation.
2. Approved consent and confidentiality agreements.
3. On-premise storage, roles and backup confirmed in writing.
4. De-identification pipeline passes the residual re-identification test.
5. Documented AI impact assessment (art. 32, Supreme Decree No. 115-2025-PCM).
6. All 12 checklist items closed with evidence or a justified N/A.

Only aggregate results and synthetic examples are released, never clause-level records. In a single institution, removing names does not make a clause anonymous.

### IV. Self-assessment
The deliverable maps completeness, specificity, legal reasoning, the anonymisation strategy and feasibility to the evidence in the report.

## Consistency with earlier deliverables
- **D7 Model Card / Datasheet** was updated to **v0.1** (20 December 2026) to match this plan: candidate models and licences, the de-identification pipeline and threshold, the timeframe, and the retention and deletion rules.
- **D5** provides the versioning scaffold (Git + DVC + MLflow). Its DVC remote is local and holds public LEDGAR data only.
- **D3** provides the ethics framework, stopping rules and conflict-of-interest safeguards that this plan puts into operation.

## AI-use declaration
Claude (Anthropic) was used to help format and draft the document from the content of earlier deliverables. The author reviewed and corrected the text. Technical development, validations and experimental settings are the author's own work. Legal and bibliographic references were verified in official sources.
