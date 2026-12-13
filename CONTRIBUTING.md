# Contributing

A skill here must be specific enough to check.

## What a good skill has

1. Frontmatter with a `name` and a `description` that tells an agent when to use it.
2. The rule in one or two sentences.
3. The command or pattern that finds the failure.
4. The procedure to fix it.
5. A verification step with a command and an expected result.
6. The limits: what the check does not cover.

## What a bad skill looks like

- "Write clean code."
- "Be careful with security."
- A checklist with no commands.
- A claim the skill cannot verify.

## Adding a skill

1. Create `skills/<name>/SKILL.md`.
2. Add the skill to the table in `README.md`.
3. Add it to `llms.txt`.
4. Add it to the right group in `skills.sh.json`.
5. Open a pull request with one skill and one example that shows the check firing.

## Before you open the pull request

Run the `second-pass-check` skill on your own diff. Read the diff, run the tests, and include the command output in the pull request.

## License

By contributing, you agree that your contribution is licensed under the MIT license in this repository.
