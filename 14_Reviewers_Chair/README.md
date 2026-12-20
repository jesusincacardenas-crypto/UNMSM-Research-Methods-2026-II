# 14 · The Reviewer's Chair: Calibration Review, Rigor Lab and Protocol Self-Review (Deliverable No. 14)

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
| [`Deliverable_14_INCA_Jesus.docx`](Deliverable_14_INCA_Jesus.docx) | Report (editable source) |

## Summary
Session 14 deliverable with three outputs.

### 1. Calibration review
Anonymised sepsis-model excerpt (lines L1–L9), scored with the session rubric before the author saw the instructor key.

| Criterion (weight) | Mine | Key | Gap |
|---|:-:|:-:|:-:|
| Scientific rigor (25%) | 1 | 1 | 0 |
| Ethical compliance (20%) | 2 | 3 | −1 |
| Reproducibility (20%) | 1 | 2 | −1 |
| Clarity (20%) | 2 | 2 | 0 |
| Feasibility (15%) | 3 | 4 | −1 |
| **Weighted total** | **1.70** | **2.25** | **−0.55** |

Both scores lead to *reject or major revision*. The author matched the key on the two fatal flaws (L4 target leakage, L8 causal claim from AUC alone). **Lesson:** a fatal flaw in rigor should not spill into other criteria, so each criterion is scored on its own question.

### 2. Rigor lab results
| Test | Result | Lesson |
|---|---|---|
| Stranger test | Unseeded reruns gave accuracies of 0.47–0.52; seeds and a pinned split made them identical | No seed and no fixed split means the number is not reproducible |
| Independence trap | Naive t-test false-positive rate 0.325 (n = 120) and 0.323 (n = 480), against a target of 0.05; 0.063 with the effective n ≈ 29 | A structural flaw does not shrink with more data |
| Power check | d = 0.3 with 25 per group gives power 0.18; 80% power needs ≈ 176 per group | Underpowered designs miss real effects |

**Applied to the thesis (H2: hallucination 25% → 15%):**
| Design assumption | Queries for 80% power |
|---|---|
| Paired (McNemar), α = .05 | ≈ 155 |
| Paired, Holm worst case α = .01 | ≈ 231 (simulated exact McNemar power 0.78) |
| Treated as independent groups | ≈ 253 per group |

With k = 3 runs per query and ICC ≈ 0.7, each query is worth about 1.25 independent observations. The sample size is therefore set in **queries, not runs**, and runs are modelled with item and run effects (D3; D7 §2.4). This is the source of the 155–231 estimate cited in D11.

### 3. Self-review of the protocol (D3, D7 v0.1, D11)
| Criterion (weight) | Score | Main reason |
|---|:-:|---|
| Scientific rigor (25%) | 3 | Sound B0–B3 design and preregistration, but Δ is not fixed, there is no gold standard yet, and the only evidence so far is an English proxy |
| Ethical compliance (20%) | 4 | Banking secrecy, Law 29733, on-premise processing, 12-item checklist; approvals still pending |
| Reproducibility (20%) | 4 | Seeds, DVC, MLflow, Docker, fresh-clone test; contract data can never be shared |
| Clarity (20%) | 4 | Hypotheses, metrics and conditions defined; AS-IS process still preliminary |
| Feasibility (15%) | 3 | Demanding for one person: 155–231 queries × 3 systems × k runs, external lawyers |
| **Weighted total** | **3.60** | Minor-to-major revision |

- **Fatal risk to watch:** leakage between the knowledge base and the evaluation queries. It is controlled by design and must be verified, starting with the pending LEDGAR duplicate check.
- **Fixable:** fix Δ, freeze the model (Qwen3 / Mistral Small), map the AS-IS process, run Web of Science, verify amendment A of the review.
- **Genuine strength:** verifiability and legal correctness are measured as different constructs, and no thesis result is claimed before it exists.

## Relation to other deliverables
The power analysis feeds the sample-size estimate in **D11** and the preregistration planned in **D3**. The self-review uses **D3**, **D7 v0.1** and **D11** as its object.
