# Git and GitHub Policy

**Status**: Draft
**Owner**: Head of Engineering
**Applies to**: Humans and agents working with organization repositories

## 1. Purpose

This policy establishes a consistent, reviewable, and accountable way to develop and publish organization work through Git and GitHub.

## 2. Principles

- Work must be traceable to an owner, project, issue, or approved task.
- Changes must be made through GitHub Pull Requests except when a repository owner has explicitly approved another workflow.
- Human approval is required before work becomes public or is released to production.
- Agents may draft changes, but a human must review and merge them.
- Repository history must preserve the rationale and outcome of changes.

## 3. Roles

The **Curator** holds final organizational accountability. The **Head of Engineering** owns engineering changes, the **Head of Platform** owns deployment and infrastructure, and the other heads own changes within their domains. Every agent and agent group must be owned by one of these positions.

## 4. Repository Requirements

- The default branch must be protected.
- Direct pushes to the default branch are prohibited.
- Pull Requests must include a clear title, summary, and relevant test or verification details.
- CI checks must pass before merge.
- Secrets, credentials, generated credentials, and private data must not be committed.
- A repository must have an appropriate CODEOWNERS configuration or equivalent review assignment.

## 5. Branches and Pull Requests

Create a short-lived branch for each independent change. Use a descriptive name that identifies the work, such as `fix/quran-search-timeout` or `docs/update-access-policy`.

Each Pull Request must:

1. Describe the problem and the intended change.
2. Link the relevant issue, charter, or approved task.
3. Identify behavioral or configuration changes.
4. Include test evidence or a clear explanation of why testing was not applicable.
5. Use the smallest coherent scope possible.

Draft Pull Requests may be used for work in progress. A Draft Pull Request is not approval to merge or publish.

## 6. Approval and Merge

At minimum, the applicable repository owner or designated reviewer must approve engineering changes. A human must perform the merge for agent-drafted work. Where policy assigns a specialized approval, such as platform, security, legal, or content approval, it must be obtained before merge or publication.

The merger is responsible for confirming:

- Required reviews are complete.
- Required checks pass.
- The change matches the approved scope.
- No confidential or prohibited content is included.
- The merge method is appropriate for the repository.

## 7. Publication and Deployment

Nothing becomes public without human approval. This includes code, documentation, catalogs, content, marketing, and other externally visible assets.

Staging deployment may be performed by the Head of Platform or a delegated operator. Production deployment requires explicit approval and must follow a recorded deployment process with rollback and health verification.

## 8. Security and Dependency Changes

Dependency updates, infrastructure changes, and security fixes must follow the same review process and must not bypass required scanning or approval. Security-sensitive work must follow the Security Policy.

## 9. Agent Work

Agents may draft Pull Requests, run tests, report results, and propose fixes. Agents must not merge code, publish content, approve production deployments, or grant access unless a human authorization explicitly permits the action.
