# ADR-0002: Read nPOS partner settings through the configuration API and packages, not the database

- Status: Proposed
- Date: 2026-11-27
- Scope: Integration

## Context

The difference check compares a new partner's extracted profile with every live
partner of the same business (DIF-01, DIF-02). The PRD asks for live partner
settings to be read "directly from the nPOS database (read-only)" in v1
(DIF-03), and lists "read-only views, no customer tables" as the access needed
(PRD §9).

Two worlds exist:

- **Current nPOS.** Partner rules are hand-coded per partner in Python files,
  often duplicated (discovery, Vignesh session). There is no clean
  configuration store to read from.
- **Target nPOS** (`southernarc-npos`). Partner configuration is owned by one
  `partner-config-service` (nPOS ADR-0006). No service reads another's tables
  (nPOS ADR-0002). Configuration is exposed through a versioned read API with
  `asOf` (nPOS ADR-0007) and exported as signed configuration packages (nPOS
  ADR-0010). Every live partner has a stored package.

## Decision

1. The Spec Agent never reads nPOS database tables, current or target.
2. **MVP:** partner setups are hand-curated YAML files in the lending context
   (ADM-01), each with an owner and an `effective_from`. They are taken from the
   current system with the DO and CF tech leads.
3. **v1 (DIF-03):** partner settings come from the target nPOS
   `partner-config-service`, through its **configuration packages** (for
   comparison of whole partners) or its **read API** with `asOf` (for single
   lookups). The Spec Agent uses a read-only client registered in Keycloak.
4. An adapter turns nPOS configuration into the same partner-profile schema the
   extraction step produces (EXT-01), so the difference check compares like
   with like and does not depend on nPOS internals.
5. If v1 starts before the target `partner-config-service` is live, the
   adapter reads a configuration export agreed with Northern Arc engineering,
   never the tables.

## Alternatives considered

- **Read-only database views over nPOS** (as written in DIF-03). Fast to set
  up, but couples the Spec Agent to table layout, breaks nPOS ADR-0002, and
  carries a risk of reaching customer data.
- **Subscribe to nPOS configuration events** (nPOS ADR-0007). Gives a live
  local copy, but the Spec Agent only needs settings when a BRD is reviewed;
  a Kafka consumer is more to run than the read API for that need.

## Consequences

- DIF-03 is met through the API and packages; the PRD wording should change
  from "database" to "configuration service" when this ADR is accepted.
- The Spec Agent's v1 depends on the nPOS read API and package format being
  stable; both are already versioned public contracts in nPOS.
- MVP partner files can drift from production; each carries an owner and a
  review date, and the difference report states which context version it used
  (NFR-12).
