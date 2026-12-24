# Code Review Policy

**Status**: Draft
**Owner**: Head of Engineering
**Applies to**: Code changes in organization repositories

## 1. Purpose

Code review protects correctness, maintainability, security, and alignment with agreed engineering standards.

## 2. Mandatory Review

Every change to a protected branch requires at least one human reviewer, except for narrowly delegated repository automation that does not change production behavior. The author must not approve their own change.

The Head of Engineering is responsible for code review and may assign sub-groups or agents to assist. An agent may post review comments and identify failures, but only an authorized human may approve and merge.

## 3. Review Scope

Reviewers should assess:

- Correctness and behavior against requirements.
- Test coverage and reproducible verification.
- Backward compatibility and migration safety.
- Security, privacy, and secret handling.
- Performance, scalability, and failure behavior.
- Readability and maintainability.
- Compliance with applicable architecture and language standards.
- Documentation for new behavior or changed interfaces.

## 4. Review Outcomes

Reviewers may:

- **Approve** the change as complete.
- **Request changes** for a specific defect or required improvement.
- **Comment** for non-blocking observations or follow-up ideas.

Comments should identify the affected behavior and, where possible, suggest a practical resolution. Blocking concerns must be clearly distinguished from optional suggestions.

## 5. Author Responsibilities

Authors must:

- Respond to or resolve every blocking comment.
- Add or update tests for corrected or newly introduced behavior.
- Re-run relevant checks after substantive changes.
- Keep review iterations focused and avoid unrelated cleanup.
- Escalate unresolved disagreements to the Head of Engineering or the Curator.

## 6. Special Review

Security-sensitive, infrastructure, data migration, or public API changes require review by the appropriate head or delegate. Production-affecting changes require explicit human approval and a documented rollback plan.

## 7. Merge Readiness

A change is ready to merge only when:

- Required approval is present.
- CI and required repository checks pass.
- Blocking comments are resolved or explicitly accepted by the authorized reviewer.
- Deployment or migration prerequisites are documented.
- Required publication or release approval is recorded.
