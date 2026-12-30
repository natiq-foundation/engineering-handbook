# API Design Standards

**Status**: In Progress

## Style

- RESTful by default; GraphQL or gRPC need a recorded decision.
- JSON request and response bodies.
- Paths are nouns, plural, lowercase: `/books`, `/books/{id}`.

## Versioning

- Version in the path: `/v1/books`.
- Breaking changes require a new major version.
- Old versions are deprecated with a documented sunset date.
- Backend serves active versions in parallel until sunset; clients pin the version in their base URL and switch deliberately on deprecation.

## Naming

- `snake_case` for JSON fields (`camelCase` only if the stack mandates it);
  pick one and use it everywhere, with the same name for the same concept
  across endpoints.
- Booleans: **omit `false` in responses** (clients read absence as `false`),
  but **always send them explicitly in requests** (`false` is `false`, never
  omitted).

## Errors

- Use standard HTTP status codes.
- Error body shape:

```json
{
  "error": {
    "code": "book_not_found",
    "message": "No book with that ID.",
    "details": {}
  }
}
```

- Never leak stack traces or internal identifiers.

## 5. Pagination

- Offset-based: `?limit=50&offset=0`.
- `limit` has a server-enforced maximum (default 50, max 100).
- Responses include `total` and `next_offset` (`null` on the last page).
- Clients must send a deterministic `sort` parameter when paginating;
  without it, page boundaries are undefined.

Example request: GET /v1/books?limit=50&offset=0&sort=book_id

Example response:

```json
{
  "data": [ { "book_id": 1, "title": "..." } ],
  "total": 1240,
  "limit": 50,
  "offset": 0,
  "next_offset": 50
}
```
- Next page: GET /v1/books?limit=50&offset=50&sort=book_id.
- Last page: next_offset is null.

## Authentication

- Bearer tokens over HTTPS only.
- Scopes are explicit and minimal.
- Tokens are never logged.

## Documentation

- Document endpoints in `docs/api/` **only if the framework doesn't already
  generate standard docs** (e.g. DRF does; no manual doc needed).
- Manual docs **must be an OpenAPI (Swagger) spec**, not free-form markdown.
- Each operation defines: method, path, description, auth + scopes, request
  schema, response schema, and a working example.