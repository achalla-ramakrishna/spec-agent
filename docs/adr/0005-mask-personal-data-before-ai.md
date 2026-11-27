# ADR-0005: Mask personal data at intake, before any AI call

- Status: Proposed
- Date: 2026-11-27
- Scope: Privacy

## Context

BRDs and past RCAs can contain customer data: PAN, Aadhaar, mobile numbers,
account numbers, names, often in sample payloads or incident descriptions.
The DPDP Act and Northern Arc's data residency rules apply (NFR-01, NFR-02).
The approved AI provider and cloud are still an open question (PRD §12).

## Decision

1. Masking happens **once, at intake** (INT-04): the stored BRD version holds
   masked text (PRD §7), and only masked text is passed to any later step.
   No agent receives the original file.
2. Masking is **plain code**: pattern rules for PAN, Aadhaar, mobile, account
   and IFSC numbers, plus a name detector, with consistent placeholders
   (`<PAN_1>`, `<NAME_2>`) so references stay linked within one document.
3. Original files stay in Jira and the access-controlled object store; the
   agent service reads them only to mask them.
4. A masking check runs before every AI call and blocks the call if a pattern
   still matches. Masking misses are logged, without the value.
5. The AI provider must be Northern Arc-approved, must not train on the data,
   and must not keep prompts beyond the agreed period (NFR-03). The provider
   choice is a separate ADR once Northern Arc answers the open question.
6. Evaluation BRDs and test fixtures in this repository are masked or synthetic.

## Alternatives considered

- **Rely on the AI provider's no-retention terms, without masking.** Simpler,
  but a single breach or misconfiguration would expose customer data.
- **Mask inside each agent.** Easy to miss in a new agent; one intake step is
  easier to test and audit.

## Consequences

- Masking accuracy is measured in the evaluation (PRD §13 requires a log review
  in the pilot).
- Placeholders can hide useful context (for example a sample PAN format in an
  API section); format examples are kept as patterns (`AAAAA9999A`), not values.
