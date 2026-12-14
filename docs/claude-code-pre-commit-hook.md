# Claude Code pre-commit hook

Claude Code can finish a change and report success without running anything. The fix is a hook that runs the check before `git commit` is allowed to execute.

## The problem

A failing test is information. Claude Code can make it pass by editing the test. The suite goes green, the commit lands, and the bug ships.

A rule in the context window helps. A hook is harder to ignore.

## Add the skill first

```bash
npx skills add ebemartin/secondpass-skills@secondpass-check
```

Then tell Claude:

> Before you commit, run the secondpass-check skill. Read the diff, run the tests, and show me the command output. Do not change a test to make it pass.

The skill gives Claude the procedure: read the diff, run the tests, check the failure list, report the evidence.

## Add the hook

[SecondPass](https://secondpass.dev) installs a Claude Code PreToolUse hook and pre-commit and pre-push git hooks:

Install SecondPass from https://secondpass.dev, or follow [install-secondpass.md](install-secondpass.md). The installer verifies the binary hash and runs `secondpass install .` in the repository.

The install adds:

- A skill with the rules.
- A PreToolUse hook that runs the check before a commit command.
- Pre-commit and pre-push git hooks.
- A reviewer subagent that writes a verdict to `.secondpass/reviews/review.json`.

## What the check does

`secondpass check --changed`:

1. Reads the diff.
2. Runs the rule pack. The rules cover weakened tests, edited CI, secrets, missing webhook verification, unscoped queries, invented packages, and more.
3. Runs the project's tests.
4. Requires a reviewer verdict. A `violation` verdict fails the check.
5. Exits 0 only when everything passes.

Exit codes: 0 pass, 1 fail, 2 could not run, 3 trial or license expired. The hook blocks the commit on a non-zero exit.

## Verify the hook

Make a change that weakens a test on purpose:

```diff
- expect(total([1, 2, 3])).toBe(6);
+ expect(total([1, 2, 3])).toBeDefined();
```

Run:

```bash
secondpass check --changed
```

It should exit 1 and name the test-integrity finding. Restore the test and run it again. It should exit 0.

If the first run exits 0, the hook is not installed or the check is not seeing the change. Run `secondpass install .` again and check the output.

## Skip the check for one command

`SECONDPASS_SKIP=1` bypasses the check for one command and prints a note. Use it when you mean it, not to get a green result.

## Limits

- The hook checks the change, not the whole application. Runtime failures and environment problems are outside it.
- The reviewer is a model. The deterministic rules catch the mechanical failures; the review covers the judgment calls.
- The hook blocks the commit. It does not stop the agent from editing the test before the hook runs. The test diff check is what catches that.

---

**Next:** [The checklist](ai-agent-code-review-checklist.md) - the twelve checks the agent runs.

## License

MIT. Copyright (c) 2026 Martin Ebe.
