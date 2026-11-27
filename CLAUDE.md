# CLAUDE.md

Guidance for Claude Code sessions in this repository.

- Start with `README.md`, then `docs/prd.md` for the full product requirements.
- The design is agreed before code. Do not write implementation code for a
  capability until its scope, data model and ADRs in `docs/` are agreed.
- Use the PRD's requirement IDs (INT-01, RUL-03, NFR-02 …) so documents and code
  stay traceable. Outside this repository, prefix them with `SA-`.
- Record decisions that are costly to reverse as ADRs in `docs/adr/`, numbered
  sequentially, using the format of the existing records.
- Checks that must be exact (rule conflicts, risk test cases, API contract,
  partner difference) are plain code, never AI judgement (ADR-0004, NFR-11).
- Personal data is masked before any text reaches an AI model (ADR-0005,
  INT-04, NFR-02). Never put real BRDs or customer data in this repository;
  test fixtures are synthetic or masked.
- Checklists, lessons, standard fields and partner context are data, not code
  (NFR-15). The same rule as nPOS: partner-specific behaviour is configuration.
- The nPOS platform lives in `achalla-ramakrishna/southernarc-npos`. Integrate
  with it only through its published APIs and configuration packages
  (ADR-0002, ADR-0003), never its database tables.
