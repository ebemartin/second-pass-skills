<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg">
  <img src="./assets/logo-light.svg" alt="SecondPass" width="420">
</picture>

**Your coding agent says it is done. These skills make it prove it.**

Six free, MIT skills that make Claude Code, Cursor, Codex, OpenCode, and other agents read the diff, run the tests, and report the evidence before they say a change is complete.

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
<summary>Does it send my code anywhere?</summary>

No. The skills are text files in your repository. SecondPass runs locally, sends no telemetry, and uploads no code. License activation sends only the activation key.
</details>

<details>
<summary>Can I use it in CI?</summary>

The skills are agent instructions. SecondPass has a CLI that runs in CI and exits non-zero on a failed check.
</details>

<details>
<summary>How do I add a skill?</summary>

One folder under `skills/`, one `SKILL.md`, and one example that shows the check firing. See [CONTRIBUTING.md](CONTRIBUTING.md).
</details>

## Contributing

A skill here must be specific enough to check. Name the file, the command, the pattern, and the failure. "Write good code" is not a skill. Open a pull request with one skill and one example.

## License

MIT. Copyright (c) 2026 Martin Ebe.

<div align="center">

Built by [SecondPass](https://secondpass.dev).

</div>
