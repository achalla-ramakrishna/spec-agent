# ADR-0003: Partner spec: a versioned, schema-checked document that maps onto nPOS configuration

- Status: Proposed
- Date: 2026-11-27
- Scope: Spec

## Context

The approved partner spec is the record other teams depend on (PRD §7). In the
MVP it is a YAML file (SPC-01); in v1 a spec store with diff view (SPC-02); in
v2 it generates nPOS configuration (SPC-03) and adds approved test cases to the
per-partner regression suite (TST-03).

Target nPOS models a partner as programs, rule sets, journeys, limits and
commercials in immutable, effective-dated versions (nPOS ADR-0004), changed
only through maker-checker change requests (nPOS ADR-0005) and moved between
environments as configuration packages (nPOS ADR-0010). If the spec's shape is
chosen without regard to that model, v2 needs a rewrite of every stored spec.

## Decision

1. The partner spec is a **document with a published JSON Schema** and a
   `schema_version`. It is stored as YAML in Git for the MVP. Every change is a
   new `version`; approved versions are never edited (same rule as nPOS
   ADR-0004).
2. The spec describes **requirements**, not deployed configuration. It holds
   stages, rules with source quotes (EXT-03), API mapping, KYC, disbursement,
   volumes, failure handling, test cases and sign-offs (PRD §7).
3. Field names follow the nPOS standard field names (EXT-02), and stages and
   rule operators use the vocabulary of the nPOS rule-set and journey model, so
   each spec section maps to one nPOS aggregate. The mapping is kept as a
   document next to the schema and checked by tests once v2 starts.
4. **v2 does not write nPOS configuration directly.** It produces a draft nPOS
   configuration package, which is imported as **change requests** in the
   target environment, so nPOS maker-checker approval still applies.
5. Sign-offs (REV-02) are kept in the spec and in an append-only sign-off log
   (NFR-06); the spec's sign-off section is a copy for readers, not the record.

## Alternatives considered

- **Use the nPOS configuration package format as the spec.** One format, but
  packages hold deployed values and no source quotes, questions or test cases,
  and they would need the nPOS service to exist before the pilot.
- **Free-form Markdown spec.** Easy to read, but cannot be diffed field by
  field (SPC-02) or turned into configuration (SPC-03).

## Consequences

- The spec schema must track the nPOS Module 1 domain model; schema changes in
  either repository are reviewed against the other.
- v2 stays inside nPOS governance: an approved spec speeds up configuration but
  never bypasses nPOS approval.
- Old specs stay readable through `schema_version` and backward-compatible
  readers.
