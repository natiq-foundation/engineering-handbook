# Git & GitHub Policy

**Status**: Draft

## 1. GitHub is our git server

GitHub is the **single source of truth** for all source code, documentation,
and technical collaboration. No other git host is used.

- All repositories live in the `natiq-foundation` organization.
- All work is tracked in issues and pull requests.
- CI runs in GitHub Actions.

## 2. Repository naming

- Lowercase, hyphen-separated: `project-name`.
- No version suffixes (`-v2`, `-new`) — use git history.
- Archived repos get the suffix `-archive` before being archived.
- Organization-wide docs: `engineering-handbook`.
- Company operating model: `operating-model`.
- GitHub-wide defaults: `.github`.

## 3. Visibility and creation

- **Private by default.** Public requires CEO approval.
- **Only org owners create repositories.** Requests go through an issue in
  `engineering-handbook`.
- Every new repo must include: `README.md`, `CODEOWNERS`, branch protection
  on `main`, and the standard CI workflow.

## 4. Default branch and protection

- Default branch is `main`.
- `main` is **protected**:
  - No direct pushes.
  - At least **one human approval** required.
  - Required status checks must pass.
  - Force pushes and deletion are disabled.
- Agent-authored PRs are subject to the same protection.

## 5. Branch naming

| Prefix | Use |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fix |
| `docs/` | Documentation only |
| `chore/` | Maintenance, dependencies, config |
| `refactor/` | Code restructuring, no behavior change |

Branch names are lowercase, hyphenated: `feature/book-ingestion`.

### Forks

- Contributors may work in a personal fork and open a pull request from
  the fork's `main` branch to the organization repository's `main`.
- The branch naming rules apply to working branches; a personal fork's
  `main` is exempt.
- Direct pushes to the organization repository's `main` remain prohibited.

## 6. Commits

- Use **Conventional Commits**: `type(scope): summary`.
- Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`.
- One logical change per commit; do not mix refactor and feature.
- Reference the issue where relevant: `feat(api): add pagination (#42)`.

## 7. Archiving and deletion

- Repositories are **archived, never deleted**.
- Deletion requires CEO approval and a recorded reason.
- Archived repos are renamed with the `-archive` suffix and made read-only.

## 8. Tags and releases

- Tags only for **approved, final** versions (`v1.2.0`).
- Create releases as **draft** first; publish only when approved.
- Drafts are never tagged.

## 9. Large files

- Do not commit binaries or datasets to git.
- Use the designated object store; link to it from the repo.
