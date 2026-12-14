# Cursor pre-commit check

Cursor can write a change and review it in the same session. That review is useful, and it is still the same model family looking at work it helped write. A pre-commit check puts a separate, repeatable check between the change and the commit.

## What the check should do

1. Read the diff, not the chat summary.
2. Run the project's tests.
3. Check the test diff for weakened assertions.
4. Check the common agent failures: placeholders, swallowed errors, request-supplied ids, unverified webhooks, invented packages, secrets.
5. Report the command and the output.
6. Block the commit when the check fails.

## Add the skill to Cursor

```bash
npx skills add ebemartin/secondpass-skills@secondpass-check
```

The install command detects Cursor and links the skill into the project. The skill text is also in `skills/secondpass-check/SKILL.md` if you want to paste it into a Cursor rule.

Tell Cursor:

> Before you commit, run the secondpass-check skill. Read the diff, run the tests, and show me the command output. Do not change a test to make it pass.

## Add the git hook

Cursor can ignore a rule. A git hook is harder to ignore.

[SecondPass](https://secondpass.dev) installs pre-commit and pre-push hooks into the repository:

Install SecondPass from https://secondpass.dev, or follow [install-secondpass.md](install-secondpass.md). The installer verifies the binary hash and runs `secondpass install .`, which adds the Cursor instruction file and the git hooks.

The hook runs `secondpass check --changed` before the commit. The check exits 0 when the diff passes, 1 when it fails, 2 when it could not run, and 3 when the trial or license has expired. A non-zero exit blocks the commit.

## What the check covers

- Weakened, skipped, deleted, or mocked tests.
- CI or test-runner edits that hide a failure.
- Placeholder code and fake success messages.
- Swallowed errors.
- Request-supplied owner or tenant ids.
- Unscoped queries and RLS policies without an owner column.
- Payment webhooks without signature verification or dedupe.
- Invented packages and typosquats.
- Committed secrets.
- Missing empty, error, loading, unauthorized, and not-found states.
- Scope creep and unexplained deletions.

The deterministic rules cover the mechanical failures. A separate reviewer reads the diff for the judgment calls and writes a verdict. A `violation` verdict fails the check.

## Verify it works

Make a change that weakens a test on purpose. Run:

```bash
secondpass check --changed
```

It should exit 1 and name the test-integrity finding. Restore the test and run it again. It should exit 0. If the first run exits 0, the hook is not installed or the check is not seeing the change.

## Why a hook instead of a rule

A rule is text in the context window. The agent can decide it does not apply. A hook runs the same command every time, and the commit fails when the command fails. Use the rule to make the agent write better changes. Use the hook to stop the ones that still get through.

---

**Next:** [The enforcement](install-secondpass.md) - when the commit must wait.

## License

MIT. Copyright (c) 2026 Martin Ebe.
