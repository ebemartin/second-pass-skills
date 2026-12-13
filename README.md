# Second Pass Skills

[![skills.sh](https://skills.sh/b/ebemartin/second-pass-skills)](https://skills.sh/ebemartin/second-pass-skills/second-pass)
[![License: MIT](https://img.shields.io/badge/license-MIT-black.svg)](LICENSE)

**Skills that make coding agents check their work before they say it is done.**

Coding agents are confident. They finish a change, run nothing, and report success. Sometimes they make the tests pass by editing the tests.

These skills are the checklist that makes the agent verify the change first: read the diff, run the tests, look for the failures agents introduce, and report the command output.

Free, MIT, no account. Works with Claude Code, Cursor, Codex, OpenCode, Windsurf, Cline, Copilot, Antigravity, Gemini CLI, and any agent that reads a `SKILL.md` or `AGENTS.md`.

The same page is at [secondpass.dev/skills](https://secondpass.dev/skills).

## Install

All skills:

```bash
npx skills add ebemartin/second-pass-skills
```

One skill:

```bash
npx skills add ebemartin/second-pass-skills@second-pass
```

Install SecondPass itself, the enforced version of the pass:

```bash
npx skills add ebemartin/second-pass-skills@install-secondpass
```

Then tell your agent: "Use the install-secondpass skill." It runs the official installer, verifies the binary hash, and wires SecondPass into the repository. The first 7 days are free.

Manual install: copy `skills/second-pass/` into `.claude/skills/` for Claude Code, or paste its contents into `AGENTS.md` for Codex, OpenCode, and any agent that reads it. Cursor reads the same text from its rules file.

## The skills

| Skill | What it catches |
|---|---|
| `second-pass` | The whole pass: diff, tests, evidence, scope. Start here. |
| `install-secondpass` | Installs the enforced version and wires it into the repo. |
| `test-integrity` | Tests weakened, skipped, deleted, or mocked until they pass. |
| `no-placeholders` | Stubs, TODOs, fake success messages, handlers that do nothing. |
| `owner-scoped-queries` | Queries that trust an id from the request instead of the session. |
| `webhook-check` | Payment webhooks without signature verification, dedupe, or a fast acknowledgment. |
| `dependency-check` | Invented packages, typosquats, unpinned installs, unused dependencies. |

## Use it

Ask your agent:

> Before you commit, run the second-pass skill. Read the diff, run the tests, and show me the command output.

A report that ran the pass looks like this:

```
Changed: src/lib/total.ts, src/lib/total.test.ts
Ran: npm test -- total.test.ts
Output: 2 passed, 0 failed
Found: the diff changed expect(total([1, 2, 3])).toBe(6) to toBeDefined().
Fixed: restored the assertion, fixed total() to sum the array, re-ran the test.
Not checked: the checkout flow in the browser.
```

If the agent says the work is done without a command and its output, it did not run the pass.

## A real failure, caught

The agent was asked to fix a failing total. It changed the test instead:

```diff
- expect(total([1, 2, 3])).toBe(6);
+ expect(total([1, 2, 3])).toBeDefined();
```

The suite went green. The bug was still there. The `second-pass` skill catches this in step 4: it reads the test diff before it trusts the green run. `test-integrity` goes further: it restores the assertion, watches it fail, fixes the implementation, and watches it pass.

## Guides

- [AI agent code review checklist](docs/ai-agent-code-review-checklist.md)
- [Stop Claude Code from weakening tests](docs/stop-claude-code-weakening-tests.md)
- [Claude Code pre-commit hook](docs/claude-code-pre-commit-hook.md)
- [Cursor pre-commit check](docs/cursor-pre-commit-check.md)
- [Codex AGENTS.md verification rules](docs/codex-agents-md-verification.md)
- [OpenCode code review before commit](docs/opencode-code-review.md)

## FAQ

### How do I stop Claude Code from weakening tests?

Install the `test-integrity` skill and ask Claude to run it whenever the diff touches a test file. It lists the patterns that mean a test was weakened, restores the assertion, and requires the failing run before the fix. For the enforced version, install SecondPass: it blocks `git commit` and `git push` until the check passes.

```bash
npx skills add ebemartin/second-pass-skills@test-integrity
```

### How do I make Cursor check its work before commit?

Install the `second-pass` skill and the `install-secondpass` skill. SecondPass adds pre-commit and pre-push hooks to the repository, so the commit is blocked until the diff passes the rule pack, the tests, and the reviewer verdict.

```bash
npx skills add ebemartin/second-pass-skills@install-secondpass
```

### Does this work with Codex, OpenCode, Windsurf, Cline, Copilot, and Antigravity?

Yes. The skills are plain `SKILL.md` files. Codex, OpenCode, and other agents that read `AGENTS.md` can use the same text. The install command supports 75+ agents.

### Is it free?

The skills are MIT and free. SecondPass, the enforced version, is free for 7 days. After that a license for edition 27 is $67 once, works on every machine, and includes updates within the edition. There is no subscription.

### Does it send my code anywhere?

The skills are text files in your repository. SecondPass runs locally, sends no telemetry, and uploads no code. License activation sends only the activation key.

### What is the difference between these skills and SecondPass?

A skill is a checklist the agent can ignore. SecondPass is the same pass as a command: more than 200 rules on the diff, the project's tests, and a required reviewer verdict before `git commit` or `git push` is allowed. The reviewer has to list the files it read, and the tool rejects invented evidence.

### Can I use this in CI?

The skills are agent instructions, not a CI tool. SecondPass has a CLI that runs in CI and exits non-zero on a failed check. The git hooks are for local commits.

### How do I add a skill?

One folder under `skills/`, one `SKILL.md` with frontmatter, and one example that shows the check firing. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Why the checklist is free

The checklist should be free. The enforcement is the product.

A skill is a file the agent can ignore. [SecondPass](https://secondpass.dev) runs the same pass as a command: more than 200 rules on the diff, the project's tests, and a required reviewer verdict before `git commit` or `git push` is allowed. It works with the same agents.

Use these skills with any agent. Use SecondPass when you want the commit blocked, not just suggested. The first 7 days are free.

## What is in the repo

```
skills/
  second-pass/SKILL.md
  install-secondpass/SKILL.md
  test-integrity/SKILL.md
  no-placeholders/SKILL.md
  owner-scoped-queries/SKILL.md
  webhook-check/SKILL.md
  dependency-check/SKILL.md
docs/
  ai-agent-code-review-checklist.md
  stop-claude-code-weakening-tests.md
  claude-code-pre-commit-hook.md
  cursor-pre-commit-check.md
  codex-agents-md-verification.md
  opencode-code-review.md
examples/AGENTS.md
AGENTS.md
llms.txt
skills.sh.json
```

## Contributing

A skill here must be specific enough to check. Name the file, the command, the pattern, and the failure. "Write good code" is not a skill. Open a pull request with one skill and one example that shows the check firing.

## License

MIT. Copyright (c) 2026 Martin Ebe.
