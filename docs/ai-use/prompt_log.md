# AI-Use Prompt Log

This log records how generative AI tools were used to prepare the course deliverables. It
backs the AI-use declarations in Deliverable 4 (Section 3, "Use of an AI assistant") and
Deliverable 11 ("Declaration on the use of AI").

**Rules applied to every entry**
- AI output is reviewed and corrected by the author before it is used.
- No confidential, institutional, client or contract data are entered in any prompt. Only public
  sources, the author's own drafts and anonymised or fictitious examples are used.
- The AI is not used to define seeds or experimental settings, or to run validations.
  References are checked in the original sources.

## Log

| Date | Deliverable | Tool | Purpose | Input given to the tool | Output and how it was used | Author verification |
|---|---|---|---|---|---|---|
| Oct 2026 (search run on 18 Oct) | D4 | Claude (Anthropic) | Deduplication, automation rules A1/A2, first pass of title/abstract screening and eligibility | Bibliographic exports from Scopus, IEEE Xplore, Semantic Scholar and SciELO (public metadata); criteria in Table 4 | Include/exclude decisions with exclusion codes, logged in `D4_screening_log_Inca.xlsx` | Stratified sample of 150 records checked by hand (seed 2026): 100% agreement on include/exclude (sheet `Revision_150`) |
| _TO COMPLETE_ | D11 | Claude (Anthropic) | Formatting and drafting support for the DMP and checklist | Content of deliverables D1–D7 (author's own work) | _TO COMPLETE: list the prompts used_ | Text reviewed and corrected; legal references checked in El Peruano, gob.pe and SBS |
| 2026-12-20 | Repository (all) | Claude Code (Anthropic) | Write and complete the README files; sync the D7 Markdown files to v0.1; add licence files and this log | Text extracted from the author's own deliverable PDFs (D3, D4, D6, D7, D11) | Every README; `model_card.md`, `datasheet.md` and related files updated to match the D7 v0.1 report | Reviewed by the author before submission |

| _TO COMPLETE_ | D13 | Claude (Anthropic) + web search | Drafting the retracted-paper analysis and the policy document; locating the retraction case | Author's instructions, earlier deliverables, Session 13 materials | _TO COMPLETE: list the prompts used_ | Case chosen by the author; quotes and metadata checked against the retraction notice |
| _TO COMPLETE_ | D14 | Claude (Anthropic) | Lab notebook, first draft of the calibration scoring sheet, and the report | Author's instructions, Session 14 materials, earlier deliverables | _TO COMPLETE: list the prompts used_ | Scores, lab results and self-review reviewed by the author |

> Entries marked _TO COMPLETE_ must be filled in by the author with the actual prompts or a
> faithful summary of them. Do not reconstruct prompts that were not recorded.
