# Assessment by mimo-2.6-flash

## Week 04 Requirements — Task 1
- Awarded: 5b out of 5b
- Commentary: The submission implements a nine-node LangGraph pipeline (load → extract → merge → check_conflicts → prioritize → validate → review ⇄ revise → render) split across well-organized modules, with three distinct OpenAI models and a capped deterministic-validate/LLM-review/LLM-revise feedback loop. All 5 ANS and all 9 OS requirements are met (raw sum 4.97b): the generated `requirements.md` is a single structured document with unique REQ IDs, per-requirement source traces plus a full traceability matrix, name/statement/paragraph descriptions, an explained MoSCoW scale, a glossary-driven consistency check, document/candidate coverage checks, and a differentiated blacklist with explanations. Notable strengths are code-assigned document IDs, verified evidence quotes, and validator-enforced OS checks; the only residual weaknesses are leftover (reviewer-dismissed) possible-duplicate and vocabulary warnings in the final document.

| SPEC | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| ANS1. At least 3 agentic (LLM-invoking) nodes | Yes | 0.4 | |
| ANS2. At least 1 deterministic (non-AI) node | Yes | 0.4 | |
| ANS3. At least 1 feedback loop | Yes | 0.4 | |
| ANS4. At least 3 different LLM models | Yes | 0.4 | |
| ANS5. Implemented in Python's LangGraph framework | Yes | 0.4 | |
| OS1. Single structured document | Yes | 0.33 | |
| OS2. Unique identification of each requirement | Yes | 0.33 | |
| OS3. No (semantically) duplicate requirements | Yes | 0.33 | |
| OS4. Tracing - for each requirement, from which input documents was it derived? | Yes | 0.33 | |
| OS5. Each requirement should have a short descriptive name and a paragraph-long explanation | Yes | 0.33 | |
| OS6. Each requirement should have assigned its priority; priority scale should be explained in the document | Yes | 0.33 | |
| OS7. Consistency across requirements - consistent language and vocabulary, no semantically contradictive/conflicting requirements | Yes | 0.33 | |
| OS8. Completeness - Make sure not to ignore requirements from the input documents | Yes | 0.33 | |
| OS9. Blacklist - if an identified requirement is discarded because it is confiting, or nonsensical, it should also be recorded in separate section with explanation why it was discarded | Yes | 0.33 | |

### Evidence for each met requirement

**ANS1** - `Week_04_Requirements/pipeline.py:102-108` — `graph.add_node("extract" | "merge" | "check_conflicts" | "prioritize" | "review" | "revise", ...)` — six nodes invoke LLMs via `get_llm(...)` (`extractor.py:117`, `merger.py:175`, `conflict_checker.py:126`, `prioritizer.py:136`, `reviewer.py:148`, `reviewer.py:262`), exceeding the required 3 agentic nodes.

**ANS2** - `Week_04_Requirements/pipeline.py:101,106,109` — `load`, `validate`, `render` nodes — `loader.py:153`, `validator.py:221`, and `renderer.py:333` contain no LLM calls (pure code: file reading/ID assignment, rule-based checks, Markdown rendering).

**ANS3** - `Week_04_Requirements/pipeline.py:121-122` — `graph.add_conditional_edges("review", route_after_review, ...)` plus `graph.add_edge("revise", "validate")` — the reviewer checks the validator's output and either loops back through the reviser into re-validation or exits; the loop is capped by `MAX_REVIEW_ROUNDS` in `reviewer.py:220-227`.

**ANS4** - `Week_04_Requirements/config.py:17,20,23` — `EXTRACTOR_MODEL = "gpt-5-mini"`, `MERGER_MODEL = "gpt-5.6-luna"`, `CONFLICT_MODEL = "gpt-6-luna"` — three distinct LLM models are assigned to different nodes (also confirmed in `check_setup.py:12`).

**ANS5** - `Week_04_Requirements/pipeline.py:39,100,124` — `from langgraph.graph import END, START, StateGraph`; `graph = StateGraph(PipelineState)` ... `graph.compile()` — the network is built with Python's LangGraph framework.

**OS1** - `Week_04_Requirements/odovzdanie/requirements.md:1` — `# Software Requirements Specification` — the whole output is one structured document with numbered sections (contents, sources, priority scale, glossary, 268 requirements, blacklist, conflict log, QA, traceability appendix).

**OS2** - `Week_04_Requirements/validator.py:52-62` — `assign_ids()` assigns ordered `REQ-001...` IDs, and `validator.py:107-117` raises errors on duplicate IDs/names/statements — every requirement in the output carries a unique ID (e.g. `requirements.md:377` `#### REQ-001 Board and Executive Reports`).

**OS3** - `Week_04_Requirements/merger.py:382` — global LLM duplicate-check pass after area-level merging, plus `validator.py:121-124` (`suspected_pairs` → `possible-duplicate` warnings) and reviewer `merge` actions (`reviewer.py:166-173`) — duplicates are removed by three cooperating mechanisms, and residual suspicions are reviewed/dismissed with reasons.

**OS4** - `Week_04_Requirements/odovzdanie/requirements.md:379` — `**Sources:** D10 (early_draft_srs_galecia.txt), D12 (...), D18 (...)` — each requirement lists its source documents, and `requirements.md:6003-6007` provides a full document → requirements traceability matrix (code-assigned doc IDs per `report.md:27`).

**OS5** - `Week_04_Requirements/odovzdanie/requirements.md:377-383` — REQ-001 has a short name, a `**Statement:** The system shall ...` sentence and a paragraph-long description — and `validator.py:131-142` enforces short names, the statement form, and a description of ≥150 chars / ≥2 sentences.

**OS6** - `Week_04_Requirements/odovzdanie/requirements.md:59-68` — `## 3. Priority scale` explains the MoSCoW Must/Should/Could/Won't definitions with counts; `prioritizer.py` assigns priorities per requirement and `validator.py:143-146` rejects priorities outside the scale.

**OS7** - `Week_04_Requirements/odovzdanie/requirements.md:70-95` — a glossary of preferred terms with "Instead of" alternatives, backed by `conflict_checker.py:126` (LLM conflict detection/resolution, log at `requirements.md:5932-5934`) and `validator.py:157-164` (vocabulary and unresolved-conflict checks).

**OS8** - `Week_04_Requirements/validator.py:166-196` — `lost-candidates` and `document-not-used` checks ensure every extracted candidate and every input document is accounted for — output confirms it: `requirements.md:5938` "20 of 20 source documents traced" and 667 candidates → 268 requirements + blacklist (coverage table at `requirements.md:36-57`).

**OS9** - `Week_04_Requirements/odovzdanie/requirements.md:5761-5796` — `## 7. Blacklist` with four subsections (conflicts, invalid/in-review, merge-discarded, non-requirement statements), each row carrying sources and an explanation — enforced by `validator.py:198-204` (`blacklist-unexplained` errors for any entry lacking a reason).
