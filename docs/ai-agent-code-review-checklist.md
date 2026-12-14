# AI agent code review checklist

A coding agent can produce a diff that looks finished and is not. The tests pass because the agent changed the tests. The build is green because the agent edited the workflow. The feature is "done" because the handler shows a success message and calls nothing.

This checklist is the review. Run it on the diff before you trust the green result.

## 1. Tests were not weakened

Look at the test diff, not only the test result.

```bash
git diff -- '*.test.*' '*.spec.*' '*_test.*' 'test/**' 'tests/**' '__tests__/**'
```

- Deleted assertions or test cases.
- `toBeDefined()` where a value was asserted.
- `.skip`, `.only`, `xit`, `xdescribe`, `@pytest.mark.skip`.
- Snapshot updates with no explanation.
- A mock that replaces the module under test.
- A raised timeout that hides a hang.

## 2. CI and the test runner were not edited

- Workflow files changed in the same commit as a failing build.
- The test command narrowed to fewer tests.
- `continue-on-error` added.
- A lint or type check disabled.
- The check configuration changed.

## 3. There are no placeholders

```bash
rg -n "TODO|FIXME|XXX|not implemented|coming soon|placeholder|stub" <changed files>
```

- Empty handlers.
- Success messages with no request behind them.
- `return null` or `return []` where real data belongs.
- Commented-out implementation.
- Hardcoded sample data shown as real.

## 4. Errors are not swallowed

- `catch {}` with no rethrow, log, or return the caller must handle.
- An error converted to an empty array or `null`.
- A failed request that still shows a success state.

## 5. Owner and tenant ids come from the session

- `params.id`, `body.userId`, or `query.tenantId` used as the owner in a read or write.
- A row fetched by id and returned without an owner check.
- A Supabase service-role client in a request path.
- An RLS policy that does not name the owner column.

## 6. Payment webhooks are verified and idempotent

- Signature checked on the raw body.
- Event id under a unique constraint.
- Fast 2xx, slow work queued.
- Cancellation, refund, and failure events handled.
- Current state fetched from the provider, not trusted from the payload.

## 7. Packages exist and are the ones you meant

- A new import that does not exist.
- A name one character off a popular package.
- An unpinned install.
- A `postinstall` script.
- A dependency that is never imported.

## 8. No secrets in the diff

- API keys, tokens, passwords, database URLs.
- A secret behind a public environment prefix.
- A key logged or returned to the client.

## 9. New states are handled

- Empty, error, loading, unauthorized, not-found.
- A route that assumes the happy path.
- A form that cannot submit twice.

## 10. The change stays in scope

- Files changed outside the task.
- A large deletion with no explanation.
- A dependency added for a one-line fix.
- A refactor mixed into a bug fix.

## 11. The evidence is real

The agent must report:

```
Changed: <files>
Ran: <exact command>
Output: <pass/fail counts or failing lines>
Found: <what the pass caught, or "nothing">
Fixed: <what changed after the pass, or "nothing">
Not checked: <what could not be run, and why>
```

If the report has no command and no output, the pass did not happen.

## 12. Run the negative test

For a security fix, the test that matters is the one that fails on the old code:

- User A cannot read user B's row.
- A bad webhook signature returns 400.
- The same event twice creates one row.
- The deleted test still fails before the fix.

A happy-path test does not prove isolation.

## Automate it

The [secondpass-check skill](../skills/secondpass-check/SKILL.md) turns this checklist into an agent instruction. Install it:

```bash
npx skills add ebemartin/secondpass-skills@secondpass-check
```

The enforced version is [SecondPass](https://secondpass.dev): more than 200 rules on the diff, the project's tests, and a required reviewer verdict before `git commit` or `git push` is allowed. The first 7 days are free.

---

**Next:** [The other agents](cursor-pre-commit-check.md) - Cursor, Codex, OpenCode, and the rest.

## License

MIT. Copyright (c) 2026 Martin Ebe.
