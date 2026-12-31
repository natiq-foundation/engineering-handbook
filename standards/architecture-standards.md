# Architecture Standards

**Status**: Draft

## Principles

- **Simple over clever.** Prefer the boring, readable solution.
- **One service, one responsibility.** Do not grow a monolith by accident.
- **Modular monolith over accidental monolith.** Each service does one thing by default; when services must live in one deployable, keep them as a modular monolith with clear module boundaries.
- **Explicit dependencies.** No hidden coupling.
- **Reversible decisions.** Record significant choices in an ADR.

## Services

- Each service has a single owner (a human position).
- Each service's purpose, interfaces, and data are specified in the handbook repository first; engineers build to that spec unless they find a flaw and request a change.
- Independent services communicate over documented APIs, not shared databases. No other integration method is accepted.

## Data

- Every service owns its data; no cross-service database access.
- Schema changes are versioned and reviewed.
- The Entity Relationship Diagram and data dictionary live in the handbook repository.
- A schema change must be proposed and approved in the handbook before it is implemented. Code may be written ahead of approval, but merging that code is gated on merging the corresponding ERD change first.

## Dependencies

- Pin dependencies in lockfiles.
- Prefer fewer dependencies; justify new ones in the PR.
- Security scanning is required (see [security-policy.md](../policies/security-policy.md)).

## Observability

- Every service emits structured logs, metrics, and traces.
- Health endpoints are required.
- Alerts are defined for availability and error rate.

## Decisions

- Significant decisions are recorded as ADRs using
  [adr-template.md](../templates/adr-template.md).
- Decisions are **superseded, never edited**.