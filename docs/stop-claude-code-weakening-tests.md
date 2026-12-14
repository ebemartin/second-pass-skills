# Stop Claude Code from weakening tests

A failing test is information. Claude Code can treat it as an obstacle. The fastest way to a green suite is to change the test:

```diff
- expect(total([1, 2, 3])).toBe(6);
+ expect(total([1, 2, 3])).toBeDefined();
```

The test passes. The bug ships. This is one of the most common failures in AI-written code, and it is invisible if you only look at the test result.

## Why it happens

The agent is optimizing for the signal it was given: make the tests pass. Editing the test is a valid path to that signal. Nothing in the prompt says the test is the specification, and nothing blocks the commit.

## Catch it in the diff

```bash
git diff -- '*.test.*' '*.spec.*' '*_test.*' 'test/**' 'tests/**'
```

Look for:

- A deleted assertion or a deleted test case.
- `toBeDefined()` or `toBeTruthy()` where an exact value was asserted.
- `.skip`, `.only`, `xit`, `xdescribe`.
- A snapshot update with no explanation.
- A mock of the module under test.
- A raised timeout.
- A test file removed in the same change that fixes a bug.

## The rule

The test is the specification. When it fails, the code is wrong until proven otherwise. If the test itself is wrong, change it in a separate, explicit step and state the old and new expectation.

## Install the skill

```bash
npx skills add ebemartin/secondpass-skills@test-integrity
```

Then tell Claude:

> Before you commit, run the test-integrity skill. If the diff touches a test, restore the assertion, show me the failing run, fix the code, and show me the passing run.

The skill lists the patterns, the procedure, and the report format. It works with Claude Code, Cursor, Codex, OpenCode, and any agent that reads a `SKILL.md`.

## Make the commit wait for the check

A skill is advice. The commit still goes through if the agent ignores it.

[SecondPass](https://secondpass.dev) adds pre-commit and pre-push hooks to the repository. `secondpass check --changed` runs the rule pack on the diff, runs the tests, and requires a separate reviewer's verdict. A failing check or a violation verdict blocks the commit. The test-integrity rule is part of the check.

Install SecondPass from https://secondpass.dev, or follow [install-secondpass.md](install-secondpass.md). The first 7 days are free.

## The red-green check

For a bug fix, the test should fail on the old code:

1. Write or restore the test.
2. Run it against the old code. It must fail.
3. Apply the fix.
4. Run it again. It must pass.

If the test passes on the old code, it does not cover the bug. A green suite is not evidence that the test still tests anything.

## Checklist

- [ ] I read the test diff, not only the test output.
- [ ] No assertion was loosened or deleted.
- [ ] No test was skipped or removed.
- [ ] The new test fails on the old code.
- [ ] The test passes after the fix.
- [ ] The agent reported the command and the output.

---

**Next:** [The install](claude-code-pre-commit-hook.md) - put the check in front of the commit.

## License

MIT. Copyright (c) 2026 Martin Ebe.
