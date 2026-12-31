# Charters

Project charters document each project's scope, architecture, goals, and responsibilities.

Each project has its own folder, named after the project repository, and contains:

- `charter.md` — project charter (required).
- `database.md` — database tables and relations (optional).
- `routers.md` — reserved API routes or frontend URLs (optional).
- `ideas.md` — product and feature ideas (optional).

## Creating a New Project

1. Create a folder in this directory named after the project repository.
2. Copy the relevant templates from [`templates/`](../templates/):
   - [`charters-template.md`](../templates/charters-template.md) → `charter.md`
   - [`database-template.md`](../templates/database-template.md) → `database.md`
   - [`routers-template.md`](../templates/routers-template.md) → `routers.md`
   - [`ideas-template.md`](../templates/ideas-template.md) → `ideas.md`
3. Edit the copies, replacing all placeholders and deleting unused sections.
4. Submit the change through a Pull Request.
