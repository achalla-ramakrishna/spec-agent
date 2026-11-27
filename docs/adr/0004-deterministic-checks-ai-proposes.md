# ADR-0004: Exact checks are plain code; the AI only proposes, with evidence

- Status: Proposed
- Date: 2026-11-27
- Scope: Agents

## Context

The Spec Agent's findings drive credit rules, API contracts and sign-off for a
regulated lender. Some checks need judgement on prose (is a checklist item
covered; has a known failure case been addressed). Others have one right
answer (two rules on the same field that cannot both pass; a risk test case that
fails; a missing required API field). Users will stop trusting the report after
a few wrong answers (PRD §12, adoption risks).

## Decision

1. **Plain code, no AI:** rule conflicts and duplicates (RUL-01, RUL-02), risk
   test cases (RUL-03), rule fields missing from the API (RUL-04), banded-range
   gaps (RUL-05), API contract comparison (API-01, API-02) and the difference
   from the closest partner (DIF-01, DIF-02). Same input, same result (NFR-11).
2. **AI proposes:** profile extraction (EXT-01, EXT-02), checklist and
   compliance coverage (CMP-01, COM-01), failure-case coverage (FAI-01),
   question wording and draft test cases (TST-01).
3. Every AI output is validated against a **JSON Schema**; an invalid reply is
   retried once, then the run records the failure (PRD §10).
4. Every finding carries **evidence**: a BRD quote or a context reference
   (NFR-07). Findings without evidence are dropped, not shown.
5. The AI never closes questions, signs off or moves a Jira item to Ready for
   build. Only people do, on the review screen (REV-02, REV-03).
6. Model name, prompt version and context version are recorded on every run
   (NFR-12). Prompt and checklist changes must not lower evaluation scores
   (EVL-02).

## Alternatives considered

- **One AI agent does every check.** Simpler to build, but rule and contract
  answers would vary between runs and could not be tested to "no false
  negatives" (PRD §13).
- **No AI; rules-only checks on a fixed BRD template.** Deterministic, but BRDs
  arrive in varied formats (PRD §12) and coverage judgement needs language
  understanding.

## Consequences

- The fixed-logic tools get ordinary unit tests; the AI steps are judged by the
  evaluation harness (EVL-01).
- Extraction quality bounds the fixed-logic checks: a wrongly extracted rule
  gives a wrong conflict result. The source quote per rule (EXT-03) and risk
  sign-off are the guard.
