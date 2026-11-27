# Architecture decision records

Each record states one decision that is costly to reverse: the context, the
decision, the alternatives considered, and the consequences. Records are never
edited after they are accepted; a later record supersedes them instead.

Status values: **Proposed** (under review), **Accepted**, **Superseded by ADR-nnnn**.

| ADR | Title | Scope | Status |
|---|---|---|---|
| [0001](0001-separate-repository-and-technology.md) | Separate repository; Python for the agent service | Product | Proposed |
| [0002](0002-reading-npos-partner-settings.md) | Read nPOS partner settings through the configuration API and packages, not the database | Integration | Proposed |
| [0003](0003-partner-spec-format.md) | Partner spec: a versioned, schema-checked document that maps onto nPOS configuration | Spec | Proposed |
| [0004](0004-deterministic-checks-ai-proposes.md) | Exact checks are plain code; the AI only proposes, with evidence | Agents | Proposed |
| [0005](0005-mask-personal-data-before-ai.md) | Mask personal data at intake, before any AI call | Privacy | Proposed |

Template: Context → Decision → Alternatives considered → Consequences.
