---
name: api-design
description: Use when designing or changing a REST, GraphQL, or RPC contract, covering resource naming, versioning, pagination, errors, idempotency keys, auth scopes, OpenAPI specs, or checking backward compatibility.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# API Design

Design contracts that are easy to use correctly, hard to misuse, and safe to evolve. The contract outlives the implementation, so get it right before the code.

## When to suggest this skill proactively

- New or edited files: `routes/`, `api/`, `controllers/`, `handlers/`, `*.proto`, `schema.graphql`, `openapi.yaml`, `*.openapi.json`.
- A diff renames, removes, or changes the type of a response field, query param, or enum value.
- A new list endpoint without `limit`/`cursor`, or a POST that creates money movement or records without an idempotency key.
- Error responses built ad hoc (`res.status(500).send("oops")`).
- Webhooks, public SDKs, partner integrations, or mobile clients that cannot be force-upgraded.
- User phrases: "add an endpoint", "expose this", "breaking change?", "v2", "public API", "webhook".

## Workflow

1. Name the consumers (web, mobile, partner, internal service) and their upgrade speed.
2. Choose the style (table below). Do not mix styles within one surface without reason.
3. Model resources and operations. Write the spec first (OpenAPI, GraphQL SDL, or IDL).
4. Define errors, pagination, auth scopes, and idempotency for every operation.
5. Check backward compatibility against the previous spec with a diff tool in CI.
6. Generate types/clients from the spec; add a contract test for each consumer-critical shape.
7. Document examples for the happy path and the two most likely errors.

## Choose the style

| Style | Pick when | Watch out for |
| --- | --- | --- |
| REST + JSON | Public or partner APIs, cacheable reads, broad tooling | Over/under-fetching, chatty clients |
| GraphQL | Many client shapes over one graph, product teams iterating fast | Query cost limits, N+1 in resolvers, caching |
| RPC (gRPC, typed RPC) | Internal service-to-service, streaming, strict typing | Browser support, human debuggability |
| Events / webhooks | Notify others of state changes, decouple writers | Ordering, retries, signature verification |

## Naming and shape

- Plural nouns for collections: `/invoices`, `/invoices/{id}`, `/invoices/{id}/lines`.
- Actions that are not CRUD become sub-resources or explicit verbs: `POST /invoices/{id}/void`.
- One casing convention for fields (`snake_case` or `camelCase`) across the whole API.
- IDs are opaque strings; never expose sequential integers for tenant data.
- Timestamps in RFC 3339 UTC; money as integer minor units plus currency code.
- Wrap lists in an object (`{ "data": [...], "next_cursor": "..." }`) so you can add metadata later.
- Use enums for closed sets and document that clients must tolerate unknown values.

## Pagination

| Method | Use when | Notes |
| --- | --- | --- |
| Cursor (opaque) | Default; large or changing sets | Stable under inserts; encode sort key + id |
| Offset/limit | Small, static, admin-only lists | Slow at depth, skips/duplicates under writes |
| Keyset by field | Time-ordered feeds | Needs a unique tiebreaker |

Defaults: `limit` default 20-50, hard max 100-200, reject larger values with a 400.

## Errors

- Use a single error envelope everywhere, for example Problem Details style: `type`, `title`, `status`, `detail`, `instance`, plus a machine-readable `code` and a `request_id`.
- 400 validation (with per-field errors), 401 unauthenticated, 403 forbidden, 404 not found (also for resources the caller may not know exist), 409 conflict, 422 semantic error if the team uses it consistently, 429 rate limited with `Retry-After`, 5xx only for server faults.
- Never leak stack traces, SQL, or internal hostnames.

## Idempotency and concurrency

- Accept `Idempotency-Key` on POST operations that create or charge. Store key + request hash + response for 24h or more; replay the stored response on retry, reject a reused key with a different body.
- Use `ETag` + `If-Match` (or a `version` field) for optimistic concurrency on updates; return 412 or 409 on mismatch.
- PUT and DELETE must be idempotent by design.

## Auth and scopes

- Authenticate at the edge; authorize per resource in the handler or service, never only in the UI.
- Scopes follow `resource:action` (`invoices:read`, `invoices:write`). Least privilege by default.
- Check object-level ownership on every `{id}` route. Missing it is the most common API flaw.
- Rate limit per credential and per tenant; document limits in headers.

## Versioning and compatibility

| Change | Compatible? |
| --- | --- |
| Add optional field or endpoint | Yes |
| Add enum value | Only if clients were told to tolerate unknown values |
| Make optional field required (request) | No |
| Remove or rename field, change type or meaning | No |
| Tighten validation | Usually no |

- Prefer additive evolution. When breaking is unavoidable, version at the path or header level, run both, announce deprecation with a `Deprecation`/`Sunset` header and a date, and measure old-version traffic before removal.
- GraphQL: deprecate fields with `@deprecated(reason:)`; never reuse a field name with a new meaning.

## Anti-patterns

- Returning 200 with `{ "error": ... }` in the body.
- Booleans that will become states (`is_active` -> later needs `suspended`).
- Endpoints that mirror database tables one to one.
- Unbounded lists, unbounded GraphQL depth, or no query cost limit.
- Spec written after the code and never checked in CI.

## Output

- The spec fragment (OpenAPI path, SDL type, or IDL message) for the new or changed operations.
- A table: operation, auth scope, idempotency, pagination, error codes.
- A compatibility verdict versus the previous version, with migration notes if breaking.
- Two example requests/responses (success, most likely error).

## Suggest next

- `security-hardening` for object-level authorization, input validation, and rate limits.
- `database-design` when the resource model needs new tables, indexes, or constraints.
- `test-suggester` to add contract and authorization tests for the new operations.
- `technical-writing` to turn the spec into reference docs and a changelog entry.
