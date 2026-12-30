# Access & Permissions Policy

**Status**: Draft

## 1. Principle

**Least privilege.** Access is granted for a specific task and reviewed
regularly.

## 2. Access levels

| Role | Can |
|---|---|
| Read | View and clone |
| Triage | Manage issues and PRs |
| Write | Push branches, open PRs |
| Maintain | Manage repo settings within rules |
| Admin | Manage access and settings |

## 3. Granting access

- Requests go through an issue in this repo.
- Access is granted by an org owner.
- Every grant records: who, what, why, and when it expires.
- Default grant is **Write** on the specific repo — not org-wide.

## 4. Reviews

- Access is reviewed every **365 days**.
- Access unused for **90 days** is revoked.
- Admin access is reviewed every **30 days**.

## 5. Offboarding

- Access is revoked within **1 business day** of departure.
- Any credentials the person held are rotated.
- Owned repositories and CODEOWNERS entries are reassigned.

## 6. Machine and agent access

- Every token or credential belongs to a **named human owner**.
- Credentials are scoped per repository and purpose.
- Credentials are revoked on retirement of the agent or service.