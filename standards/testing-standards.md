# Testing Standards

**Status**: Draft

## 1. Levels

| Level | Purpose | Must exist for |
|---|---|---|
| Unit | One function or module in isolation | Business logic |
| Integration | Modules together, real boundaries | API and data layers |
| End-to-end | Critical user paths | Core flows |

## 2. Expectations

- New behavior ships with tests.
- Bug fixes ship with a test that fails before the fix.
- Coverage is a **signal**, not a target — do not chase a number.

## 3. CI gates

A PR cannot merge unless:

- Lint passes.
- Unit and integration tests pass.
- The build succeeds.

## 4. Flaky tests

- A flaky test is a bug; fix or quarantine it within **2 business days**.
- Quarantined tests are tracked in an issue and must not stay ignored.

## 5. Test data

- Never use production data in tests.
- Fixtures are small, readable, and committed.