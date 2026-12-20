# 13 · Publication Ethics and Integrity: Retracted Paper Analysis and Personal AI Use Policy (Deliverable No. 13)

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
| [`Deliverable_13_INCA_Jesus.pdf`](Deliverable_13_INCA_Jesus.pdf) | Final report |
| [`Deliverable_13_INCA_Jesus.docx`](Deliverable_13_INCA_Jesus.docx) | Editable source |

## Summary
Session 13 deliverable with two parts. Both will go in the front matter of the final protocol.

### Part 1 — Forensic analysis of a retracted AI paper
| Field | Content |
|---|---|
| Paper | Letter to the editor on AI support for haemodynamic monitoring in intensive care (~750 words, 15 references) |
| Venue | *Intensive Care Medicine* (ESICM; Springer Nature), DOI [10.1007/s00134-024-07752-6](https://doi.org/10.1007/s00134-024-07752-6) |
| Timeline | Published December 2024; editor's note 4 November 2025; retracted 29 November 2025; covered by Retraction Watch on 28 January 2026 |
| Violation | **Fabricated references produced through generative AI** (used to turn PubMed IDs into a reference list), combined with a peer review that did not follow journal policy |
| Detection | Not caught in peer review. Concerns reached the publisher about one month after publication. Retraction Watch could locate only **5 of 15** references |
| System analysis | (1) The policy exempts "AI-assisted copy editing" from disclosure, but turning identifiers into citations is content generation. (2) Short letters receive light review, and nobody resolved the references. (3) The investigation took 11 months |
| Forensic check | Not run: the letter reports no numbers, so Benford/GRIM-type tests do not apply. The test that fits is reference resolution |
| Personal transfer | Every reference is resolved by DOI, PMID or official URL and opened before submission. The check is recorded in `references_check.csv` |

### Part 2 — Personal AI Use Policy (signed and dated)
| Zone | Content |
|---|---|
| **D0 Tools** | Claude (Anthropic): formatting, drafting support, EN↔ES translation, AI-assisted screening in D4. Consensus: study discovery |
| **D1 GREEN** (no permission needed) | Grammar, clarity, formatting and translation of the author's own text; discovering papers that are then read in full |
| **D2 AMBER** (approval + disclosure + prompt log) | AI-assisted screening with human verification (D4); drafting course documents from earlier deliverables (D7 v0.1, D11, D13); formatting reference lists. Logged in [`docs/ai-use/prompt_log.md`](../docs/ai-use/prompt_log.md) and kept until 5 years after the defence. *"If I cannot produce the log entry, the use was RED."* |
| **D3 RED** (never) | Analysis and interpretation of data; abstract, discussion and conclusions; signed peer reviews; inventing or adjusting data, seeds or results; citing unopened references; uploading confidential institutional or client data to external AI services; disguising AI text |
| **D4 Disclosure** | Ready-to-paste disclosure statement for the thesis |

## Relation to other deliverables
- It formalises the AI-use declarations of **D4** and **D11** and the prompt log in `docs/ai-use/`.
- The retraction case illustrates the failure the thesis is designed to prevent: fluent text whose sources do not exist (the *verifiability* construct of **D1–D3**).
