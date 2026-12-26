# API Design Standards

## 1. Style

- RESTful by default; GraphQL or gRPC need a recorded decision.
- JSON request and response bodies.
- Paths are nouns, plural, lowercase: `/books`, `/books/{id}`.

## 2. Versioning

- Version in the path: `/v1/books`.
- Breaking changes require a new major version.
- Old versions are deprecated with a documented sunset date.

## 3. Naming

- `snake_case` for JSON fields; `camelCase` only if the stack mandates it —
  pick one and stay consistent.
- Use consistent field names across endpoints.

## 4. Errors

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

- Cursor-based by default: `?limit=50&cursor=...`.
- Responses include `next_cursor`.

## 6. Authentication

- Bearer tokens over HTTPS only.
- Scopes are explicit and minimal.
- Tokens are never logged.

## 7. Documentation

- Every endpoint is documented in the code repo `docs/api/`.
- For each endpoint: method, path, description, auth, request schema,
  response schema, and a working example.