# Spec Agent (Northern Arc requirements validation assistant)

The Spec Agent checks every partner-onboarding BRD against what Northern Arc
already runs and knows. It raises missing answers as tracked Jira questions with
owners, and produces one approved, versioned partner spec before any build
starts. It serves Northern Arc's direct onboarding (DO) and convenience finance
(CF) businesses.

> Status: **design phase**. No code yet. Scope, data model and decisions are
> agreed first; implementation comes after, in small, tested slices.

## Document map

| Document | What it covers |
|---|---|
| [docs/prd.md](docs/prd.md) | Product requirements: problem, goals, users, scope by release, functional and non-functional requirements, data model, architecture, AI guardrails, release plan, risks |
| [docs/implementation-plan.md](docs/implementation-plan.md) | MVP build plan: run walkthrough, code layout, build order, what Northern Arc must provide |
| [docs/adr/](docs/adr/) | Architecture decision records |
| [docs/images/architecture.png](docs/images/architecture.png) | Architecture picture (agent service, lending context, approved spec) |

## Related repository

The Spec Agent sits next to the nPOS target-state platform,
[southernarc-npos](https://github.com/achalla-ramakrishna/southernarc-npos).
It reads partner settings from nPOS, and in v2 its approved spec drives nPOS
configuration. The two meet at the partner-configuration service and its
configuration packages; see [ADR-0002](docs/adr/0002-reading-npos-partner-settings.md)
and [ADR-0003](docs/adr/0003-partner-spec-format.md).

## Requirement IDs

Requirements are numbered by module in the PRD: `INT-01`, `EXT-01`, `CMP-01`,
`COM-01`, `DIF-01`, `RUL-01`, `API-01`, `FAI-01`, `TST-01`, `QUE-01`,
`REV-01`, `SPC-01`, `BOT-01`, `ADM-01`, `EVL-01`, and `NFR-01` to `NFR-15`.

Inside this repository, cite them as written. From anywhere else (nPOS docs,
Jira, shared decks), prefix them with **`SA-`** (for example `SA-DIF-03`,
`SA-NFR-02`). The prefix keeps them apart from the nPOS SRS IDs (`UC-xx.yy`,
`BR-xx.yy-nn`, `NFR-UP01-xx`).

## Release outline

| Release | Timing | What it adds |
|---|---|---|
| MVP pilot | 6–8 weeks from access | Agents on past and live BRDs, Jira polling, basic review screen, YAML spec |
| v1 | about 3 months | Webhook, SSO review screen, Teams/Slack bot, live nPOS settings, dashboard |
| v2 (level C) | about 6 months | Approved spec drives nPOS configuration and regression tests |
