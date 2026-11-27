# ADR-0001: Separate repository; Python for the agent service

- Status: Proposed
- Date: 2026-11-27
- Scope: Product

## Context

The Spec Agent works on requirements, before build (PRD §1). nPOS, the platform
it feeds, is designed in `southernarc-npos` on Java 25, Spring Boot 4, React,
MySQL, Kafka and Kubernetes (nPOS ADR-0001), with its own release cadence and
on-premise bank installations.

The Spec Agent has a different shape: an 8-week pilot run alongside two live
onboardings (PRD §11), heavy use of AI model SDKs, document parsing (.docx
tables, .pdf), and an evaluation harness that must be re-run after every prompt
or checklist change (EVL-01, EVL-02). It runs only in Northern Arc's cloud, not
in bank installations. It must not block Jira when it fails (NFR-09).

## Decision

1. The Spec Agent is a **separate product in its own repository**
   (`spec-agent`), with its own ADRs and release plan. It depends on nPOS only
   through published contracts (ADR-0002, ADR-0003).
2. The **agent service and fixed-logic tools are Python**, run as a container.
   MVP orchestration is plain Python; the v1 choice between the Claude Agent SDK
   and LangGraph gets its own ADR after the pilot.
3. The MVP review screen is **Streamlit**. The v1 review screen, with SSO and
   audit (REV-04), is **React 19 + TypeScript** over the agent service's API,
   matching nPOS front-end skills.
4. Where the Spec Agent uses shared infrastructure it follows nPOS choices:
   Keycloak for SSO (NFR-04), the Kubernetes runtime, Vault for secrets
   (NFR-05), and Northern Arc's logging stack.
5. MVP storage is files in Git (lending context, specs) plus a small database
   for runs, findings, questions and sign-offs (PRD §7). The database engine is
   MySQL 8.4, to match nPOS operations.

## Alternatives considered

- **A module inside `southernarc-npos` on the Java stack.** One stack to
  operate, but it ties a fast-moving pilot to the platform's design gates and
  release process, and the Java ecosystem for document parsing and model
  evaluation is thinner.
- **Python for everything, including the v1 review screen.** Faster at first,
  but a production screen with SSO and sign-off audit is better built with the
  same front-end stack the nPOS team maintains.
- **A low-code or Jira-native build (Forge app).** Quick to start, but the
  fixed-logic checks, evaluation harness and masking need real code and tests,
  and Forge would tie the product to Jira Cloud (an open question in PRD §12).

## Consequences

- Two stacks to staff: Python for the agent service, Java/React for nPOS. The
  boundary between them is kept narrow and contract-based.
- The pilot can change prompts, checklists and code daily without touching
  nPOS releases.
- If the pilot fails its go/no-go (PRD §11, phase 4), the repository is
  archived with no effect on nPOS.
