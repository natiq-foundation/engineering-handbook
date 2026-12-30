# Code Review Policy

**Status**: Draft

## 1. Requirement

Every change to `main` requires a pull request with **at least one human
approval**. No exceptions — including agent-authored PRs.

## 2. Who reviews

- The **CODEOWNERS** for the changed path are requested automatically.
- The Head of Engineering is the default approver when no owner matches.
- **You may not approve your own PR.**
- An agent may **comment** on a PR but may not approve it.

## 3. What blocks merge

A PR cannot merge while any of these is true:

- No human approval.
- A required status check is failing (lint, tests, build).
- An unresolved review comment exists.
- A requested change is outstanding.
- The branch is behind `main` and conflicts exist.

## 4. What a reviewer checks

1. **Correctness** — does it do what it claims?
2. **Scope** — is the change focused on one thing?
3. **Tests** — are there tests for the behavior?
4. **Security** — no secrets, no unsafe input handling.
5. **Documentation** — were docs updated in the same PR?
6. **Reversibility** — can this be rolled back?

## 5. Review timelines

- First review within **1 business day**.
- If a PR is stale for **3 business days**, ping the owner; after **5**,
  the Head of Engineering reassigns.

## 6. Draft PRs

- Use **Draft Pull Requests** for work in progress.
- A draft signals "not ready for final review" and cannot be merged.
- Convert to ready only when CI is green and the description is complete.

## 7. Agent-authored PRs

- Follow the **same** rules as human PRs.
- The PR description must state which agent produced it and under which
  owner.
- The human owner is accountable for the change.