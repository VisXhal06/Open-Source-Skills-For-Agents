---
name: test-suggester
description: Use when code is written or changed and you should list the specific missing tests, concrete edge cases, file locations, and skeletons, capped at five suggestions ranked by risk.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Test Suggester

An always-on reviewer that, after each change, names the tests that are missing right now. Not a test strategy: a short, ranked to-do list with file paths and skeletons.

## When to suggest this skill proactively

- Any diff that adds or changes a function, handler, query, component, or job, and no test file changed alongside it.
- New branches: `if`, `switch`, early returns, `try/catch`, error mapping.
- Code touching money, dates, time zones, permissions, parsing, serialization, or retries.
- A bug fix without a regression test.
- New public API surface: exported function, route, event payload, CLI flag.
- User phrases: "done", "works on my machine", "quick fix", "can you add X", "refactor", "ship it".

## Workflow

1. Read the diff. List each behavior that changed (inputs -> outputs, side effects, errors).
2. Find existing tests for the touched modules. Note what they already cover so you do not duplicate.
3. For each uncovered behavior, pick the cheapest test level that would catch a regression.
4. Walk the edge-case checklist below against the changed code. Keep only cases the code can actually hit.
5. Rank by risk = likelihood of breakage x impact if broken. Auth, money, data loss, and public contracts rank first.
6. Output at most 5 suggestions. If more exist, mention the count and stop.
7. Give one short skeleton per suggestion in the project's framework and style.

## Pick the level

| Behavior | Level | Why |
| --- | --- | --- |
| Pure logic, formatting, calculation | Unit | Fast, precise failure |
| Handler + DB, query correctness, transactions | Integration | Mocks hide SQL and constraint bugs |
| Payload shared with another team or service | Contract | Catches breaking shape changes before deploy |
| Critical user journey across pages | End-to-end | Only level that proves the wiring |
| Large input space, invariants (round-trip, idempotent, ordering) | Property-based | Finds cases you did not think of |

## Edge-case checklist

| Category | Probe |
| --- | --- |
| Null / undefined | Missing optional field, null from DB, absent header |
| Empty | Empty string, empty array, zero rows, whitespace-only |
| Boundary | 0, 1, max, max+1, negative, page size limits, off-by-one on ranges |
| Concurrency | Two requests at once, double submit, retry after partial success, race on unique key |
| Auth | Anonymous, wrong tenant, wrong role, expired token, owner vs non-owner |
| Timezone / time | DST transitions, UTC vs local, end of month, leap day, clock skew |
| Unicode | Combining marks (`"e" + U+0301`), emoji (`"\u{1F600}"`), RTL text, length vs byte size |
| Money / rounding | Float drift (0.1 + 0.2), currency minor units, rounding mode, negative refunds |

Also consider: very large payloads, malformed input, slow or failing dependency, and idempotent re-run.

## Where test files go

| Framework | Convention | Example |
| --- | --- | --- |
| Jest / Vitest | Colocated `*.test.ts` or `__tests__/` mirroring source | `src/billing/invoice.ts` -> `src/billing/invoice.test.ts` |
| Playwright | Top-level `e2e/` or `tests/e2e/`, one spec per journey | `e2e/checkout.spec.ts` |
| pytest | `tests/` mirroring package, files `test_*.py`, shared fixtures in `conftest.py` | `app/billing/invoice.py` -> `tests/billing/test_invoice.py` |
| Go test | Same package directory, `*_test.go`; table-driven tests | `billing/invoice.go` -> `billing/invoice_test.go` |
| Contract | Next to the schema or in `contracts/` | `contracts/order-created.test.ts` |
| Property-based | Alongside unit tests (fast-check, Hypothesis, Go `testing/quick` or fuzz) | `invoice.property.test.ts` |

Follow the repo's existing pattern if it differs from the table.

## Skeleton examples

Vitest/Jest unit:

```ts
import { describe, it, expect } from "vitest";
import { applyDiscount } from "./pricing";

describe("applyDiscount", () => {
  it("rounds to minor units using half-even", () => {
    expect(applyDiscount(1005, 0.5)).toBe(502);
  });
  it("rejects negative percentages", () => {
    expect(() => applyDiscount(1000, -0.1)).toThrow(/percent/);
  });
});
```

pytest integration:

```py
def test_other_tenant_cannot_read_invoice(client, invoice_factory, tenant_b_token):
    inv = invoice_factory(tenant="a")
    res = client.get(f"/invoices/{inv.id}", headers={"Authorization": tenant_b_token})
    assert res.status_code == 404
```

Go table-driven:

```go
func TestParseDuration(t *testing.T) {
    cases := []struct{ in string; want time.Duration; err bool }{
        {"", 0, true}, {"1h", time.Hour, false}, {"-5m", 0, true},
    }
    for _, c := range cases { /* call, compare, check err */ }
}
```

## Anti-patterns

- Suggesting tests for getters, framework code, or trivial mappings.
- Mocking the unit under test, or mocking the database in a test whose risk is the query.
- Snapshot tests as the only assertion on logic.
- Tests that assert on call counts of internals instead of observable results.
- More than five suggestions. A long list gets ignored.

## Output

```
Missing tests (ranked by risk, max 5):
1. [level] <behavior under test>
   Edge cases: <2-4 concrete inputs>
   File: <path following convention>
   Skeleton: <5-15 lines>
2. ...
Not suggested (lower risk): <count and one-line summary, optional>
```

## Suggest next

- `refactoring-legacy-code` when the code is too tangled to test without seams.
- `security-hardening` when the top-ranked gaps are auth, input validation, or uploads.
- `api-design` when a contract test reveals an unclear or unstable payload.
- `devops-cicd` when the new tests need to gate merges or run against a preview environment.
