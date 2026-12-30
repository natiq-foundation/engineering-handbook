# Documentation Standards

## Structure

- One topic per file.
- Start with a one-line purpose statement.
- Use headings in order; do not skip levels.
- Link to related documents instead of repeating them.
- Do not number headings. Numbering causes unrelated diff lines in pull requests when sections are added or reordered.

## Writing

- Write in plain language; short sentences.
- Use active voice.
- Define acronyms on first use.
- Prefer tables for rules, matrices, and options.
- Prefer bullet lists over long paragraphs.

## Code and commands

- Use fenced code blocks with a language tag.
- Commands must be copy-pasteable.
- Examples must be real and working.

## Links

- Use relative links inside the repo.
- Use full URLs across repos.
- Link text describes the destination, not "here".

## Maintenance

- Every document has an owner via CODEOWNERS.
- Stale docs are fixed in the same PR that changes the behavior.
- Dead links are treated as bugs.