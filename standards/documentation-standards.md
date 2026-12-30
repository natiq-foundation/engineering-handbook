# Documentation Writing Standard

**Status**: In Progress

## Purpose

This standard defines how documentation in the Engineering Handbook should be written so that it is clear, consistent, and easy to maintain.

## Language

- All documentation must use clear, professional English and Markdown.
- Use plain, direct English. Avoid idioms, slang, and ambiguous wording.
- Use consistent terminology across the handbook.
- Prefer short sentences and short paragraphs.

## Structure

- One topic per file.
- Start with a one-line purpose statement.
- Use headings in order; do not skip levels.
- Every document should start with a clear title.
- Use headings to organize content logically.
- Link to related documents instead of duplicating content.
- Keep folder `README.md` files up to date when folder contents change.

## Naming and Formatting

- Use lowercase, hyphen-separated file names, for example: `documentation-writing-standard.md`.
- Use Markdown for all handbook documents.
- Use relative links for links inside this repository.
- Keep line lengths reasonable and avoid overly long paragraphs.

## Code and commands

- Use fenced code blocks with a language tag.
- Commands must be copy-pasteable.

## Content Quality

- Write for the intended audience and state assumptions explicitly.
- Prefer concrete instructions over vague guidance.
- Include examples when they clarify expectations.
- Remove outdated or conflicting guidance when you find it.
- Do not duplicate policies or standards across multiple folders; link to the canonical document instead.

## Maintenance

- Every document has an owner via CODEOWNERS.
- Stale docs are fixed in the same PR that changes the behavior.
- Dead links are treated as bugs.