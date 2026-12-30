# Documentation Policy

**Status**: Draft

## 1. Source of truth

- Engineering docs live in **this repo**.
- Operating model docs live in
  [operating-model](https://github.com/<org>/operating-model).
- Code-adjacent docs (architecture, ADRs, API) live in **the code repo's
  `docs/`** and are linked from here.

## 2. No duplication

- If a fact lives in one repo, **link to it** from the other; never copy it.
- Duplicated docs drift; links do not.

## 3. Draft vs final

| State | Where it lives |
|---|---|
| Actively written | Feature branch + Draft PR |
| Long-running work-in-progress | `drafts/` with `status: draft` |
| Approved and authoritative | `docs/` on `main` |

- If it is in `docs/` on `main`, it is **final**.
- If it is not final, it does not live in `docs/`.

## 4. Updating docs

- Update documentation **in the same PR** as the change it describes.
- A PR that changes behavior but not docs must say why in the description.

## 5. Structure

- Only `README.md` sits at the repository root.
- All other Markdown lives under `docs/`.
- Standard GitHub community files (`CONTRIBUTING.md`, `SECURITY.md`,
  `CODE_OF_CONDUCT.md`) are the exception.

## 6. Writing

See [documentation-standards.md](../standards/documentation-standards.md).