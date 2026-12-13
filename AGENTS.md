# Agent instructions for this repository

This repository publishes agent skills. Each skill is one folder under `skills/` with a `SKILL.md` file.

## When working on a skill

- Keep the frontmatter `name` and `description` accurate. The description is what an agent reads when deciding whether to use the skill.
- Name the file, the command, the pattern, and the failure. Vague advice is not a skill.
- Include one example that shows the check firing.
- Do not claim a check catches more than it does. State the limits.

## Before you report a change here as complete

1. Read `git status` and `git diff`.
2. Check that every skill folder has a `SKILL.md` with valid frontmatter.
3. Check that every skill is listed in `README.md`, `llms.txt`, and `skills.sh.json`.
4. Run any repository tests or lint commands that exist.
5. Report what you ran and what it printed.

## Enforced version

SecondPass runs the same pass as a command and blocks `git commit` until the check exits 0: https://secondpass.dev
