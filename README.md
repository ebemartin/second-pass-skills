<div align="center">

<img src="./assets/logo-light.svg#gh-light-mode-only" alt="SecondPass" width="420">
<img src="./assets/logo-dark.svg#gh-dark-mode-only" alt="SecondPass" width="420">

**Your coding agent says "done." Make it show the tests.**

Six free, MIT skills. Each one is a checklist the agent reads before it commits: read the diff, run the tests, check whether the tests were weakened, and report the exact command output. Works with Claude Code, Cursor, Codex, OpenCode, and any agent that reads a `SKILL.md`.

[![skills.sh](https://img.shields.io/badge/skills.sh-listed-000000?style=for-the-badge)](https://skills.sh/ebemartin/secondpass-skills/secondpass-check)
[![MIT](https://img.shields.io/badge/license-MIT-000000?style=for-the-badge)](LICENSE)
[![Free](https://img.shields.io/badge/price-free-000000?style=for-the-badge)](#install)
[![Agents](https://img.shields.io/badge/agents-75%2B-000000?style=for-the-badge)](#install)

[**Install**](#install) · [**Start here**](#start-here-five-pages) · [**The skills**](#the-skills) · [**SecondPass**](https://secondpass.dev)

</div>

---

![How the check works](assets/how-it-works.svg)

## The failure

> "Done. All tests pass."

Then you open the diff:

```diff
- expect(total([1, 2, 3])).toBe(6);
+ expect(total([1, 2, 3])).toBeDefined();
```

The suite is green. The test no longer checks the result. That is the failure these skills are built for.

## Install

```bash
npx skills add ebemartin/secondpass-skills
```

One skill:

```bash
npx skills add ebemartin/secondpass-skills@secondpass-check
```

Works with Claude Code, Cursor, Codex, OpenCode, Windsurf, Cline, Copilot, Antigravity, and Gemini CLI. Manual install: copy `skills/secondpass-check/` into `.claude/skills/`, or paste it into `AGENTS.md`.

## Start here: five pages

The README is the map. These five pages are the route. Each one ends with the next.

1. [**The failure**](docs/stop-claude-code-weakening-tests.md) - why agents weaken tests, and the diff that proves it.
2. [**The install**](docs/claude-code-pre-commit-hook.md) - put the check in front of the commit.
3. [**The checklist**](docs/ai-agent-code-review-checklist.md) - the twelve checks the agent runs.
4. [**The other agents**](docs/cursor-pre-commit-check.md) - Cursor, Codex, OpenCode, and the rest.
5. [**The enforcement**](docs/install-secondpass.md) - when the commit must wait.

## The skills

| Skill | What it catches |
|---|---|
| **`secondpass-check`** | The full pass: diff, tests, failure list, evidence report. Start here. |
| **`test-integrity`** | Tests weakened, skipped, deleted, or mocked until they pass. |
| **`no-placeholders`** | Stubs, TODOs, empty handlers, fake success messages. |
| **`owner-scoped-queries`** | Queries that trust an id from the request instead of the session. |
| **`webhook-check`** | Payment webhooks without signature verification, dedupe, or a fast acknowledgment. |
| **`dependency-check`** | Invented packages, typosquats, unpinned installs, unused dependencies. |

## The report

Ask your agent:

> Before you commit, run the secondpass-check skill. Read the diff, run the tests, and show me the command output.

A report that ran the pass:

```text
Changed: src/lib/total.ts, src/lib/total.test.ts
Ran: npm test -- total.test.ts
Output: 2 passed, 0 failed
Found: the diff changed toBe(6) to toBeDefined().
Fixed: restored the assertion, fixed total().
Not checked: the checkout flow in the browser.
```

If the agent says the work is done without a command and its output, it did not run the pass.

## Free checklist, enforced check

| | These skills | [SecondPass](https://secondpass.dev) |
|---|---|---|
| Reads the diff and checks the failure list | Yes | Yes |
| Runs your tests | Yes | Yes |
| Requires a reviewer verdict | No | Yes |
| Blocks `git commit` and `git push` | No | Yes |
| Price | Free, MIT | $67 once after a 7-day trial |

The checklist is free. The enforcement is the product. [SecondPass](https://secondpass.dev) runs the same pass as a command and blocks the commit until it passes.

## FAQ

<details>
<summary><strong>What is a skill?</strong></summary>

A `SKILL.md` file your agent reads before a task. It gives the agent a procedure: what to check, what to run, what to report. These six skills are checklists, not a service or a plugin.
</details>

<details>
<summary><strong>Which agents does it work with?</strong></summary>

Claude Code, Cursor, Codex, OpenCode, Windsurf, Cline, Copilot, Antigravity, Gemini CLI, and any agent that reads `SKILL.md` or `AGENTS.md`. The `npx skills add` installer supports 75+ agents.
</details>

<details>
<summary><strong>Do I have to ask the agent to run it?</strong></summary>

The skill is text in the agent's context. The agent runs it when the task matches, or when you ask. The enforced version adds hooks that run the check automatically before `git commit`.
</details>

<details>
<summary><strong>Does it replace my tests, linter, or CI?</strong></summary>

No. It tells the agent to run your tests and read the diff. Your tests, linter, and CI still do their jobs.
</details>

<details>
<summary><strong>Does it modify my code?</strong></summary>

The skills do not edit files. The agent makes the changes; the check reports what is wrong. SecondPass's check does not rewrite code.
</details>

<details>
<summary><strong>How do I uninstall it?</strong></summary>

Run `npx skills remove secondpass-check`, or delete the skill folder. The free skills leave no service or background process.
</details>

<details>
<summary><strong>Is it really free?</strong></summary>

Yes. MIT, no account, no trial clock, no telemetry. The paid product is separate.
</details>

<details>
<summary><strong>Do I need SecondPass to use the skills?</strong></summary>

No. The six skills are standalone. SecondPass is the enforced version: it runs the same pass as a command, requires a reviewer verdict, and blocks the commit.
</details>

<details>
<summary><strong>What does SecondPass cost, and what happens after the trial?</strong></summary>

The first 7 days are free. After that, a license for edition 27 is $67 once, works on every machine, and includes updates within the edition. No subscription. The free skills keep working regardless.
</details>

<details>
<summary><strong>Does it send my code anywhere?</strong></summary>

No. The skills are text files in your repository. SecondPass runs locally, sends no telemetry, and uploads no code. License activation sends only the activation key.
</details>

<details>
<summary><strong>Does it work offline?</strong></summary>

The skills are local text and work offline. SecondPass needs a connection to start the trial and activate; after the permanent key is issued, it verifies locally and runs offline.
</details>

<details>
<summary><strong>Does it work with Python, Go, or a monorepo?</strong></summary>

The checks are language-agnostic: they read `git diff` and run the project's own test command. The examples are JS/TS, but the procedure applies to any stack. Monorepos work; run the check from the package you changed or from the repo root.
</details>

<details>
<summary><strong>How is this different from my agent's built-in review or a PR bot?</strong></summary>

The agent's review is the same model grading its own work; a PR bot runs after the code has left the machine. These skills run inside the agent before the commit, and SecondPass adds an independent reviewer verdict and a git hook that blocks the commit.
</details>

<details>
<summary><strong>What if it misses a bad change?</strong></summary>

Open an issue with the diff. The checklist grows from real misses. No static check catches everything; the report's "Not checked" line is there to keep the claim honest.
</details>

<details>
<summary><strong>How do I add a skill?</strong></summary>

One folder under `skills/`, one `SKILL.md`, and one example that shows the check firing. See [CONTRIBUTING.md](CONTRIBUTING.md).
</details>

## Contributing

A skill here must be specific enough to check. Name the file, the command, the pattern, and the failure. "Write good code" is not a skill. Open a pull request with one skill and one example.

## License

MIT. Copyright (c) 2026 Martin Ebe.

Built by [SecondPass](https://secondpass.dev).
