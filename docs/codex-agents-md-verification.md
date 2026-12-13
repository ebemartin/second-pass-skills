# Codex AGENTS.md verification rules

Codex reads `AGENTS.md` from the repository. That file is the place to put the verification rules: what the agent must run, what it must report, and what it must not do to get a green result.

## The problem

A coding agent can make the tests pass by editing the tests, edit CI to hide a failure, or report a change as complete without running anything. `AGENTS.md` is the instruction that tells it not to.

## Add the rules

Add this to the repository's `AGENTS.md`:

```markdown
## Before you report a change as complete

1. Read `git status` and `git diff`. List every changed file.
2. Run the project's tests. Record the command and the output.
3. Check the test diff for weakened, skipped, or deleted assertions.
4. Check for placeholder code, swallowed errors, request-supplied owner ids,
   unverified webhooks, invented packages, and committed secrets.
5. Report what you ran, what it printed, and what you did not check.

Never change a test to make it pass. Fix the code. If the test was wrong,
change it in a separate step and state the old and new expectation.

Never edit CI, the test runner, or the check configuration to get a green result.
```

The full checklist is in [AI agent code review checklist](ai-agent-code-review-checklist.md).

## Add the skill

```bash
npx skills add ebemartin/second-pass-skills@second-pass
```

The skill is the same rules with the commands and the report format. Codex reads `AGENTS.md`; the skill installs into the agent directories the skills CLI supports.

## Make the commit wait

An instruction in `AGENTS.md` is text the agent can ignore. [SecondPass](https://secondpass.dev) adds pre-commit and pre-push hooks to the repository:

```bash
npx skills add ebemartin/second-pass-skills@install-secondpass
```

Then tell Codex: "Use the install-secondpass skill." The skill installs the CLI, verifies the binary hash, and runs `secondpass install .`.

`secondpass check --changed` runs the rule pack on the diff, runs the tests, and requires a reviewer verdict. The git hooks block the commit until the check exits 0.

## Verify it works

1. Make a change that weakens a test.
2. Run `secondpass check --changed`. It should exit 1.
3. Restore the test and run it again. It should exit 0.
4. Try to commit with a failing check. The hook should block it.

## What the check does not do

- It does not prove the feature works. It checks the change and runs the tests.
- It does not replace a runtime test or a browser test.
- It does not stop the agent from trying to skip the check. The skip is announced.

## License

MIT. Copyright (c) 2026 Martin Ebe.
