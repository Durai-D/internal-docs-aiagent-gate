# internal-docs-aiagent-gate

Governance-first internal search and BA-copilot prototype designed around synthetic documents (PDF, PPTX, DOCX, and process maps).

## Scope & Data Boundary
- Synthetic fixtures only; no employer documents, customer PII, or internal system exports.
- Designed to separate **grounded retrieval** (exact document/page/slide citations and strict abstention) from **derived drafting** (user stories, briefs, and emails tagged with explicit assumptions).

## Core Controls
- **Entitlement / ACL Gating:** Pre-retrieval role/group filtering so restricted sources never leak into answers.
- **Staleness & Supersession:** Prioritizes current/approved documents over older decks or drafts and flags conflicts.
- **Abstention & Negative Testing:** Explicitly reports when keywords or answers are absent, stale, or out of scope.
- **Guarded Drafting:** Generates user stories, Gherkin acceptance criteria, and email drafts tied to cited sources, marking gaps as `ASSUMPTION` / `TBD`.

## Planned Structure
- `SPEC.md` — Output contract (`status`, `locations`, `citations`, `abstain_reason`, `draft_assumptions`)
- `fixtures/` — Synthetic mixed-format document metadata
- `src/` — Lookup, ACL/freshness gating, and draft formatting modules
- `evals/` — Regression and negative-test cases
- `tests/` — Unit tests enforcing zero-citation-leakage on abstentions
