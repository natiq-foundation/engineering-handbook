# Architecture Standards

**Status**: Draft

## 1. Principles

- **Simple over clever.** Prefer the boring, readable solution.
- **One service, one responsibility.** Do not grow a monolith by accident.
- **Explicit dependencies.** No hidden coupling.
- **Reversible decisions.** Record significant choices in an ADR.

## 2. Services

- Each service has a single owner (a human position).
- Each service documents its purpose, interfaces, and data in its repo
  `docs/`.
- Services communicate over documented APIs, not shared databases.

## 3. Data

- Every service owns its data; no cross-service database access.
- Schema changes are versioned and reviewed.
- An Entity Relationship Diagram and data dictionary live in the code repo
  `docs/database/`.

## 4. Dependencies

- Pin dependencies in lockfiles.
- Prefer fewer dependencies; justify new ones in the PR.
- Security scanning is required (see [security-policy.md](../policies/security-policy.md)).

## 5. Observability

- Every service emits structured logs, metrics, and traces.
- Health endpoints are required.
- Alerts are defined for availability and error rate.

## 6. Decisions

- Significant decisions are recorded as ADRs using
  [adr-template.md](../templates/adr-template.md).
- Decisions are **superseded, never edited**.