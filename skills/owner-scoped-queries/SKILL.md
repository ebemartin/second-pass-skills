---
name: owner-scoped-queries
description: Checks that every read and write on a user-owned table is scoped to the verified session, not to an id from the request. Use when a change adds a query, a route, a server action, an RLS policy, or an admin path.
---

# Owner-scoped queries

The owner or tenant id comes from the verified session. It never comes from `params`, `body`, `query`, a header, or a cookie the client can set.

## Find the queries

For every changed route, action, or data function, list the queries and writes on tables that belong to a user or tenant.

## Patterns

| Pattern | What it looks like |
|---|---|
| Id from the request | `where: { id: req.params.id }` with no `userId` in the predicate. |
| Fetch then forget | `findUnique({ where: { id } })`, then return the row without checking `row.userId === session.user.id`. |
| Scoped after the fact | Fetch the row, then check the owner in JavaScript. The query itself was not scoped, and another caller can reuse it. |
| Service role in a request path | A Supabase service-role client used where the user's session client should be. |
| RLS policy without an owner | `using (true)` or a policy that does not name the owner column. |
| Drizzle without the predicate | `.where(eq(table.id, id))` with no `and(eq(table.userId, session.user.id))`. |
| Raw SQL interpolation | `WHERE id = '${id}'` with an id from the request. |
| Admin check inverted | `if (user) return 403` instead of `if (!session) return 401`, then the role check. |

## The procedure

1. Add the session predicate to the query itself, not after the fetch.
2. For writes, scope the update or delete the same way. A row that cannot be read must not be writable.
3. For Supabase, check the RLS policy on the table names the owner column and applies to select, insert, update, and delete.
4. Add a negative test with two users: user A requests user B's row. Expect 404, 403, 401, or an empty result, never the row.
5. Add the positive test: user A can read and write their own row.

## Verification

Run the negative test and the positive test. Report the commands and the output. A passing happy-path test says nothing about tenant isolation.

## The rule in one line

Tenant ids come from the session. A policy or query that does not name the owner column is open to every user.
