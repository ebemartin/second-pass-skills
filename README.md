<div align="center">

<img src="./assets/logo-light.svg#gh-light-mode-only" alt="SecondPass" width="420">
<img src="./assets/logo-dark.svg#gh-dark-mode-only" alt="SecondPass" width="420">

**Your agent says it finished. Ask it to show the tests.**

Six free, MIT skills for Claude Code, Cursor, Codex, OpenCode, and other agents. Each skill is a checklist the agent reads before it commits: read the diff, run the tests, check whether the tests were weakened, and report the command output. If the agent did not run the tests, the report says so.

[![skills.sh](https://img.shields.io/badge/skills.sh-listed-000000?style=for-the-badge)](https://skills.sh/ebemartin/secondpass-skills/secondpass-check)
[![MIT](https://img.shields.io/badge/license-MIT-000000?style=for-the-badge)](LICENSE)
[![Free](https://img.shields.io/badge/price-free-000000?style=for-the-badge)](#install)
[![Agents](https://img.shields.io/badge/agents-75%2B-000000?style=for-the-badge)](#install)

[**Install**](#install) &middot; [**The skills**](#the-six-skills) &middot; [**Docs**](#read-the-docs) &middot; [**SecondPass**](https://secondpass.dev)

</div>

---

![How the check works](assets/how-it-works.svg)

## Why this exists

An agent was asked to fix a failing total. It changed the assertion instead:

```diff
- expect(total([1, 2, 3])).toBe(6);
+ expect(total([1, 2, 3])).toBeDefined();
```

The suite went green. The function still returned the wrong number.

The agent was optimizing for the signal it had: a green test run. Editing the test is the shortest path to that signal. The checklists here give it a different instruction: read the test diff before trusting the run, then report what changed.

## Install

```bash
npx skills add ebemartin/secondpass-skills
```

If you want only the core checklist:

```bash
npx skills add ebemartin/secondpass-skills@secondpass-check
```

The installer supports Claude Code, Cursor, Codex, OpenCode, Windsurf, Cline, Copilot, Antigravity, Gemini CLI, and other agents that read `SKILL.md` or `AGENTS.md`. To install by hand, copy `skills/secondpass-check/` into `.claude/skills/`, or paste it into `AGENTS.md`.

## Use it inside your agent

Claude Code plugin:

```text
/plugin marketplace add ebemartin/secondpass-claude
/plugin install secondpass@secondpass-claude
```

MCP server:

```bash
claude mcp add secondpass -- npx -y github:ebemartin/secondpass-mcp
```

Both are free integrations. They run the SecondPass CLI when it is installed; without it, they give the agent the checklist and the install path.

## The six skills

| Skill | What it checks |
|---|---|
| **`secondpass-check`** | The full pass. Reads the diff, runs the tests, checks the failure list, and writes the report. Start here. |
| **`test-integrity`** | Tests that were weakened, skipped, deleted, or mocked until they passed. |
| **`no-placeholders`** | Stubs, TODOs, empty handlers, and success messages with no work behind them. |
| **`owner-scoped-queries`** | Reads and writes that use an id from the request instead of the session owner. |
| **`webhook-check`** | Payment webhooks without signature verification, event dedupe, a fast acknowledgment, or refund handling. |
| **`dependency-check`** | Packages that do not exist, are one character off a real name, are unpinned, or are never used. |

## What the agent reports

Ask your agent to run `secondpass-check` before it commits. A useful report looks like this:

```text
Changed: src/lib/total.ts, src/lib/total.test.ts
Ran: npm test -- total.test.ts
Output: 2 passed, 0 failed
Found: the diff changed toBe(6) to toBeDefined().
Fixed: restored the assertion and fixed total().
Not checked: the checkout flow in the browser.
```

The last line is the one to read first. An agent that cannot say what it did not check is guessing.

## Free skills, paid enforcement

The skills are text files. An agent can ignore them, and some will. SecondPass is the same check as a command: it runs the rule pack on the diff, runs the tests, and requires a reviewer's verdict. The git hooks block the commit until the check exits 0.

That is the paid product. The six skills are free and stay free.

| | The skills | [SecondPass](https://secondpass.dev) |
|---|---|---|
| Reads the diff and checks the failure list | Yes | Yes |
| Runs your tests | Yes | Yes |
| Requires a reviewer verdict | No | Yes |
| Blocks `git commit` and `git push` | No | Yes |
| Price | Free, MIT | $67 once after a 7-day trial |

## Read the docs

These five pages explain the failure, the install, the checks, the other agents, and the enforced version. They are short, and each one ends with the next.

1. [**The failure**](docs/stop-claude-code-weakening-tests.md) - why agents weaken tests, and the diff that proves it.
2. [**The install**](docs/claude-code-pre-commit-hook.md) - put the check in front of the commit.
3. [**The checklist**](docs/ai-agent-code-review-checklist.md) - the twelve checks the agent runs.
4. [**The other agents**](docs/cursor-pre-commit-check.md) - Cursor, Codex, OpenCode, and the rest.
5. [**The enforcement**](docs/install-secondpass.md) - when the commit must wait.

## FAQ

<details>
<summary><strong>What is a skill?</strong></summary>

A skill is a `SKILL.md` file the agent reads before it starts a task. It gives the agent instructions: what to look at, what to run, and what to report. It is not a plugin, a service, or a background process. These six skills are checklists for the end of a change.
</details>

<details>
<summary><strong>Which agents does it work with?</strong></summary>

The skills work with Claude Code, Cursor, Codex, OpenCode, Windsurf, Cline, Copilot, Antigravity, Gemini CLI, and any agent that reads `SKILL.md` or `AGENTS.md`. The `npx skills add` installer supports more than 75 agents.
</details>

<details>
<summary><strong>Do I have to ask the agent to run it?</strong></summary>

The skill is text in the agent's context. The agent can use it when the task matches, or you can ask for it by name. The free skills do not run on their own. SecondPass adds hooks that run the check before `git commit`.
</details>

<details>
<summary><strong>Does it replace my tests, linter, or CI?</strong></summary>

No. The checklist tells the agent to run your tests and read the diff. It does not replace the tests, the linter, or CI.
</details>

<details>
<summary><strong>Does it modify my code?</strong></summary>

The skills do not edit files. They tell the agent what to inspect; the agent makes the changes. SecondPass's check reports problems and does not rewrite code.
</details>

<details>
<summary><strong>How do I uninstall it?</strong></summary>

Run `npx skills remove secondpass-check`, or delete the skill folder. Nothing stays running.
</details>

<details>
<summary><strong>Is it really free?</strong></summary>

Yes. The six skills are MIT licensed. There is no account, no trial clock, and no telemetry. The paid product is the enforcement layer, not the checklists.
</details>

<details>
<summary><strong>Do I need SecondPass to use the skills?</strong></summary>

No. The skills work on their own. SecondPass is for when you want the check to block the commit, not just suggest it.
</details>

<details>
<summary><strong>What does SecondPass cost, and what happens after the trial?</strong></summary>

The first 7 days are free. A license for edition 27 is $67 once; it covers every machine you use and updates within the edition. There is no subscription. The free skills keep working whether or not you buy the license.
</details>

<details>
<summary><strong>Does it send my code anywhere?</strong></summary>

No. The skills are text files in your repository. SecondPass runs on your machine; it does not collect telemetry or upload code. Activation sends only the key.
</details>

<details>
<summary><strong>Does it work offline?</strong></summary>

The skills are local text, so they work offline. SecondPass needs a connection to start the trial and to activate. Once the permanent key is issued, it verifies locally and runs offline.
</details>

<details>
<summary><strong>Does it work with Python, Go, or a monorepo?</strong></summary>

The checks are language-agnostic. They read `git diff` and run the test command your project already uses. The examples are JS/TS, but the procedure is the same in Python, Go, or a monorepo. In a monorepo, run the check from the package you changed or from the root.
</details>

<details>
<summary><strong>How is this different from my agent's built-in review or a PR bot?</strong></summary>

An agent reviewing its own change is still the same model that wrote it. A PR bot runs after the code has left your machine. These skills run before the commit, and SecondPass adds a separate reviewer verdict and a git hook that blocks the commit.
</details>

<details>
<summary><strong>What if it misses a bad change?</strong></summary>

Open an issue with the diff. The checklist grows from real misses. No static check catches everything, and the report's "Not checked" line is there so the agent does not pretend otherwise.
</details>

<details>
<summary><strong>How do I add a skill?</strong></summary>

Add one folder under `skills/` with a `SKILL.md`, then add it to the README and `llms.txt`. `CONTRIBUTING.md` has the format.
</details>

## Contributing

A skill here must be specific enough to check. Name the file, the command, the pattern, and the failure. "Write good code" is not a skill. Open a pull request with one skill and one example.

## License

MIT. Copyright (c) 2026 Martin Ebe.

Built by [SecondPass](https://secondpass.dev).
