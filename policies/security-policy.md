# Security Policy

**Status**: Draft

## 1. Secrets

- **Never** commit secrets to the repository.
- **Never** paste secrets into chat, issues, or prompts.
- Store secrets in the designated secret store; reference them by name.
- Rotate any secret that was exposed, immediately.
- If a secret is committed, treat it as compromised even if the commit is
  later removed — rotate first, then clean history.

## 2. Dependencies

- Dependencies are pinned in lockfiles.
- Automated dependency scanning runs on every PR and on a schedule.
- Critical vulnerabilities are patched within **2 business days**;
  high within **5**.

## 3. Vulnerability handling

- Report suspected vulnerabilities privately via **GitHub Security
  Advisories** or the address in `SECURITY.md`.
- Do not open a public issue for a vulnerability.
- The Head of Platform coordinates remediation; the Head of Engineering
  approves the fix.

## 4. Access

See [access-and-permissions.md](access-and-permissions.md). Least privilege
is the default.

## 5. Data

- Customer data is accessed **on need only**.
- Customer data is never used to train or prompt an agent without recorded
  consent.
- Data handling rules live in
  [operating-model/regulations](https://github.com/natiq-foundation/operating-model).

## 6. Dependencies and licensing

- License acceptance is **never automated**; it is approved by the Head of
  Content.
- Third-party code must carry a recorded license and provenance.
