# Security Policy

**Status**: Draft
**Owner**: Head of Platform
**Applies to**: Infrastructure, repositories, services, data, and organization accounts

## 1. Purpose

This policy establishes minimum safeguards for protecting organization systems, users, source code, credentials, and confidential information.

## 2. Security Ownership

The Head of Platform owns security operations, including secret and vulnerability checks, access reviews, incident triage, and proposed remediations. The Head of Engineering owns secure implementation practices for software and data changes.

All work remains under human authority. Agents may detect, report, and draft fixes, but must not make unilateral security decisions or publish security-sensitive changes.

## 3. Secrets and Credentials

- Never commit passwords, API keys, private certificates, tokens, or credentials to source control.
- Use the approved secrets mechanism for environments and CI/CD.
- Rotate a credential immediately if exposure is suspected.
- Report secret or credential exposure without attempting to conceal or silently repair it.
- Access keys must be scoped to the minimum required service and environment.

## 4. Dependency and Vulnerability Management

Manifests and lockfiles must be scanned for known vulnerabilities. Security findings must be triaged, recorded, and assigned for remediation. Critical exposure is handled through the incident process.

Dependency updates must preserve license, compatibility, and supply-chain requirements. Automated pull requests for dependencies require the same review standards as other code.

## 5. Access and Least Privilege

Accounts and service identities must receive only the permissions required for their duties. Access is reviewed and removed promptly when roles or contributors change. Shared accounts are prohibited except where a platform limitation requires a documented exception approved by the Curator or Head of Platform.

## 6. Secure Development

Services must:

- Validate and sanitize untrusted input.
- Apply authentication and authorization at every protected boundary.
- Avoid logging secrets or unnecessary personal data.
- Handle failures without exposing internal details.
- Use transport encryption and approved encryption practices for sensitive data.
- Preserve audit information needed to investigate incidents.

## 7. Incident Triage

The Head of Platform or a designated responder must classify incidents by severity, route the incident to the responsible head, and coordinate containment and recovery.

Any incident that may affect users, credentials, production availability, or public trust must be escalated promptly to the Curator. A postmortem must document impact, root or contributing causes, corrective actions, and follow-up owners.

## 8. Public Release

Security-sensitive releases require human approval. Nothing goes public until the change has passed required testing, review, and security checks.
