# OpenCode code review before commit

OpenCode runs plugins and skills from the repository. The check can run in the same loop as the agent: the skill gives it the procedure, and the plugin blocks the commit until the check passes.

## The problem

OpenCode can finish a change, run nothing, and report success. It can also make a failing test pass by editing the test. The commit goes through because nothing between the agent and git asks for evidence.

## Add the skill

```bash
npx skills add ebemartin/second-pass-skills@second-pass
```

Then tell OpenCode:

> Before you commit, run the second-pass skill. Read the diff, run the tests, and show me the command output.

The skill installs into `.agents/skills/` and the OpenCode skill directory. It gives the agent the pass: read the diff, run the tests, check the failure list, report the evidence.

## Add the blocking plugin

[SecondPass](https://secondpass.dev) installs an OpenCode plugin and the git hooks:

```bash
npx skills add ebemartin/second-pass-skills@install-secondpass
```

Then tell OpenCode: "Use the install-secondpass skill." The skill runs the official installer, verifies the binary hash, and runs `secondpass install .` in the repository.

The install adds:

- An OpenCode plugin that runs the check before a commit command.
- The skill with the rules.
- Pre-commit and pre-push git hooks.
- A reviewer subagent and the review file.

## What the check does

`secondpass check --changed`:

1. Reads the diff.
2. Runs the rule pack.
3. Runs the project's tests.
4. Requires a reviewer verdict in `.secondpass/reviews/review.json`.
5. Exits 0 only when everything passes.

Exit codes: 0 pass, 1 fail, 2 could not run, 3 trial or license expired. The plugin and the git hooks block the commit on a non-zero exit.

## Verify it

1. Make a change that weakens a test.
2. Run `secondpass check --changed`. It should exit 1 and name the test-integrity finding.
3. Restore the test and run it again. It should exit 0.
4. Try to commit with a failing check. The hook should block it.

## Limits

- The check covers the diff and the tests. It does not prove the feature works in a browser or a deployed environment.
- The reviewer is a model. The deterministic rules run first and catch the mechanical failures; the review covers the judgment calls.
- The agent can still try to skip the check. `SECONDPASS_SKIP=1` is announced.

## License

MIT. Copyright (c) 2026 Martin Ebe.
