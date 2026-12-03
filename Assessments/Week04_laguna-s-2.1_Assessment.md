# Assessment by laguna-s-2.1

## Week 04 Requirements — Task 1
- Awarded: 5b out of 5b
- Commentary: The student built a nine-node LangGraph pipeline (load → extract → merge → check_conflicts → prioritize → validate → review → revise → render) that refines a 20-document corpus into a single structured 268-requirement specification. The design cleanly separates three deterministic nodes from six LLM-invoking nodes, uses three distinct models (gpt-5-mini, gpt-5.6-luna, gpt-6-luna), and closes a capped validate-review-revise feedback loop. Strengths include deterministic ID/tracing assignment in code, a multi-stage merger with coverage repair, a conflict checker that reasons over document types/dates, and a rendered document with traceability matrix, glossary, priority scale, and a four-part blacklist. All five ANS and all nine OS requirements are met, producing the maximum 4.97b (reported as 5b).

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

**ANS1** - `pipeline.py:101-108` — six nodes call `get_llm(...).with_structured_output(...)`: `extract` (gpt-5-mini), `merge` (gpt-5.6-luna), `check_conflicts` (gpt-6-luna), `prioritize` (gpt-5.6-luna), `review` (gpt-6-luna), `revise` (gpt-5.6-luna) — far exceeds the minimum of 3 LLM-invoking nodes.

**ANS2** - `loader.py:1` ("Deterministic loader node (ANS2 - no AI)"), `validator.py:1` ("deterministic, no AI - ANS2"), `renderer.py:1` ("deterministic, no AI") — `load`, `validate`, and `render` perform only file I/O, ID assignment, and checks without any LLM call.

**ANS3** - `pipeline.py:117-123` — `graph.add_edge("validate", "review")`, `graph.add_conditional_edges("review", route_after_review, {"revise": "revise", "finish": "render"})`, `graph.add_edge("revise", "validate")` form a loop where the reviewer inspects the validator's output and either routes actions back through the reviser or finishes; capped at `MAX_REVIEW_ROUNDS = 4` (`config.py:31`).

**ANS4** - `config.py:17-30` — three distinct models are assigned per node: `EXTRACTOR_MODEL = "gpt-5-mini"`, `MERGER_MODEL = "gpt-5.6-luna"`, `CONFLICT_MODEL = "gpt-6-luna"`; `check_setup.py:12` lists the same three models as the set to be used.

**ANS5** - `pipeline.py:39` (`from langgraph.graph import END, START, StateGraph`), `pipeline.py:100` (`graph = StateGraph(PipelineState)`), `pipeline.py:124` (`return graph.compile()`); `requirements.txt:1` (`langgraph>=1.0`).

**OS1** - `renderer.py:333-348` (`render_document` writes one Markdown file) and `odovzdanie/requirements.md:1-16` — a single document with a contents section, numbered sections, overview table, per-area requirements, blacklist, conflict log, quality assurance, and a traceability appendix.

**OS2** - `validator.py:52-62` (`assign_ids` produces stable `REQ-001`…`REQ-268`) and `schemas.py:174` (`req_id` field); the rendered document (`odovzdanie/requirements.md:99-368`) assigns each requirement a unique ID, with the validator's `duplicate-id` check enforcing uniqueness.

**OS3** - `merger.py:366-447` (`global_dedup` + `merge_areas` merge candidates expressing the same need; `discarded` keeps only non-requirements) and `reviewer.py:188-196` (reviewer flags/judges remaining suspected duplicates); `validator.py:119-124` re-checks with `suspected_pairs` and reports any left over.

**OS4** - `loader.py:135` (stable `D01`…`D20` IDs), `schemas.py:156-183` (`MergedRequirement.source_doc_ids`, `evidence` computed in code from candidates, never invented by the LLM), `renderer.py:60-78` + `299-329` (per-requirement source documents and the appendix traceability matrix); the glossary/term note ("identifiers and tracing fields are added afterwards in code") keeps source IDs reliable.

**OS5** - `schemas.py:43-55` (`LLMExtractedRequirement.name`, `statement`, `details`) and `schemas.py:116-134` (merged `name`, `statement`, paragraph `description`); `validator.py:131-142` enforces a name of at most 10 words and a description of at least 150 chars with ≥2 sentences — every rendered requirement (e.g. `odovzdanie/requirements.md:376-384`) has a name, a "The system shall …" statement, and a paragraph description.

**OS6** - `prioritizer.py:29-40` (`PRIORITY_SCALE` maps Must/Should/Could/Won't to defined meanings), `prioritizer.py:131-175` (assigns a priority + one-sentence justification per requirement), and `odovzdanie/requirements.md:59-68` (section 3 explains the scale and counts).

**OS7** - `merger.py:167-198` (`build_taxonomy` produces canonical areas + a glossary of preferred terms), `conflict_checker.py:130-209` (resolves contradictions using document type/date and agreed status), `validator.py:69-164` (mechanically checks glossary avoid-terms and unresolved conflict notes); the glossary table in `odovzdanie/requirements.md:74-95` shows consistent vocabulary.

**OS8** - `extractor.py:35-46` (system prompt rule "Completeness: extract EVERY … when in doubt, extract it"), `merger.py:265-311` (coverage-repair loop: every candidate must appear in a merged requirement or the `discarded` list, last resort keeps each as its own requirement), `validator.py:166-196` (candidate and document coverage checks); the run extracted 667 candidates from all 20 documents with none lost (`odovzdanie/report.md:52`, `odovzdanie/requirements.md:6007-6026`).

**OS9** - `schemas.py:218-227` (`BlacklistEntry` requires an `explanation`), `renderer.py:54-71` + `214-268` (section 7 with 7.1 conflicts, 7.2 invalid/review, 7.3 discarded candidates, 7.4 ignored statements), `validator.py:198-204` (checks every blacklist/discarded item has an explanation); `odovzdanie/requirements.md:5761-5931` records each discarded item with category and explanation.
