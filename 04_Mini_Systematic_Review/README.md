# 04 · Mini Systematic Review, PRISMA 2020 Flow Diagram and Gap Analysis (Deliverable No. 4)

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
| [`D4_Mini_Systematic_Review_Jesus_Inca.pdf`](D4_Mini_Systematic_Review_Jesus_Inca.pdf) | Final report: search, selection, 10 included studies, PRISMA flow diagram, gap analysis, limitations |
| [`D4_screening_log_Inca.xlsx`](D4_screening_log_Inca.xlsx) | Full screening log (corrected version), described below. This is the file name cited in the report |

### Screening log sheets
| Sheet | Content |
|---|---|
| `LEEME` | Instructions and codebook (in Spanish) |
| `Search_Log` | Date, fields, limits and record count per source |
| `Registros` | All 2,913 records retrieved from the databases |
| `Cribado` | 2,582 unique records with automation rules (A1, A2), title/abstract and eligibility decisions and exclusion codes |
| `Otros_metodos` | 27 records from SSRN, Consensus and the D3 seed studies |
| `Revision_150` | **Human verification sample**: 150 records stratified across every stage, drawn with seed 2026 |
| `PRISMA` | Counts behind the flow diagram |

## Summary

### Review question (PICOC)
What does the peer-reviewed literature (January 2020 – October 2026) report about generative AI (LLMs, RAG) applied to legal, contractual or regulatory text? How do these studies evaluate **verifiability, hallucination and legal correctness**? What remains unstudied for a Spanish-language, human-in-the-loop clause-recommendation artefact in an SBS-supervised fiduciary institution?

### Search
- Three concept blocks, joined with AND: **generative model** (LLM, generative AI, RAG), **verifiability** (attribution, citation, hallucination, grounding, faithfulness, traceability) and **legal domain** (contract, clause, legal drafting, regulation, fiduciary).
- The strings were run on **18 October 2026** in Scopus (100), IEEE Xplore (907), Semantic Scholar (1,903) and SciELO (3, bilingual string). The Web of Science string is prepared but was not run because of lack of access.
- Other methods: SSRN (2), Consensus (20, not reproducible) and the 5 seed studies from D3.

### PRISMA 2020 flow (databases)
| Phase | n | Remaining |
|---|---:|---:|
| Records identified | 2,913 | 2,913 |
| Duplicates removed | 331 | 2,582 |
| Removed by automation rules (A1 arXiv-only = 468; A2 no legal term = 659) | 1,127 | 1,455 |
| Excluded on title/abstract | 1,303 | 152 |
| Not retrieved (no abstract) | 7 | 145 |
| Excluded at eligibility (E1 = 13, E5 = 14, E6 = 1, E7 = 108) | 136 | 9 |
| **Included** (9 databases + 1 other methods) | | **10** |

### Human verification of AI-assisted screening
Deduplication, the automation rules and the first pass of screening and eligibility were done with an AI assistant (Claude). Following the Session 4 rule, the author checked a **stratified sample of 150 records** (≈6% of the 2,582 unique records, seed 2026). The sample covers all 9 included studies, 33 eligibility exclusions, 2 records not retrieved, 66 title/abstract exclusions and 40 automation removals.
- **Agreement on include/exclude: 100% (150/150).** The specific exclusion codes were not re-verified.
- There was no second human reviewer, so Cohen's κ could not be computed. This is declared as a limitation.

### The ten included studies
| ID | Study | Focus | Context |
|---|---|---|---|
| A1 | Zhou et al. (2024) | Long-document RAG for financial/insurance clauses | English |
| A2 | Kim et al. (2025) | LLM + domain knowledge for construction contract review | South Korea/Oman |
| A3 | Magesh et al. (2025) | Hallucination in commercial legal RAG tools (17–33%) | US |
| A4 | Rivas-Echeverría et al. (2025) | LegalBot-EC, legal chatbot | Ecuador, Spanish |
| A5 | Zhang et al. (2025) | Faithfulness and abstention in legal arguments | US |
| A6 | Figueiredo et al. (2026) | Multi-stage anti-hallucination legal RAG | Brazil, Portuguese |
| A7 | Jove-Ticona et al. (2026) | Metadata-aware RAG over Peruvian labour law | **Peru, Spanish** |
| A8 | Lei (2026) | Rule-guided RAG for clause-level contract review | — |
| A9 | Lu et al. (2026) | Hybrid legal AI for construction disputes | China |
| A10 | Schwarcz et al. (2026) | RCT: RAG vs reasoning models vs no AI | US |

### Gap analysis
| Gap type | Gap | Thesis response |
|---|---|---|
| **Knowledge** | No study evaluates clause *recommendation* with every proposition attributed to normative and contractual sources | RQ1, RQ2 |
| **Methodological** | Verifiability is measured with automatic metrics. Human attribution judgements, inter-annotator agreement, repeated runs, and the separation between attribution and correctness are missing | RQ2: expert gold standard, α, k runs, preregistration |
| **Contextual** | Spanish legal RAG exists only for question answering over statutes. No study covers Spanish contracts or financial/fiduciary regulation | RQ1, RQ3: SBS fiduciary setting |
| **Theoretical** | Studies report architectures, not design principles (coverage vs abstention, citable vs correct, automation vs human authority) | RQ1, RQ3: design principles validated by an expert panel |

**Key finding:** Jove-Ticona et al. (2026) already evaluated legal RAG in Peru, in Spanish. The contextual gap is therefore narrower than the one stated in D1, and easier to defend. The thesis cannot claim novelty for RAG, citations or Spanish legal corpora. Its contribution is the **combination**: clause recommendation, proposition-level attribution to precedents and temporally valid norms, a human baseline (B3), an expert gold standard, and an SBS fiduciary setting.

### Limitations
One human reviewer; Block C lacks the terms *legal*/*law*; eligibility was judged on abstracts; 112 eligible reports were left out by the 10-study cap; Web of Science and ACM were not searched; arXiv preprints were excluded; the Consensus results are not reproducible; the review was not registered.

## Revision history
- **v1:** initial report and screening log.
- **v2:** added the human verification sample of 150 records (sheet `Revision_150`) and updated the report.
- **v3 (current):** corrected screening log. It was briefly stored as `D4_screening_log_Inca_corregido.xlsx` and renamed back to `D4_screening_log_Inca.xlsx`, the name cited in the report (Section 7).

## Role in the research arc
The review replaces the preliminary evidence map of D3, Section 04. Study A7 (Jove-Ticona et al., 2026) is the paper audited in D6.
