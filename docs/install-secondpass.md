# Install SecondPass

This page is for a person installing SecondPass. The free skills in this repository do not install anything.

SecondPass is the enforced version of the `secondpass-check` skill: a local CLI that checks the diff, runs the tests, and requires a reviewer verdict before `git commit` or `git push` is allowed.

## macOS and Linux

```bash
curl -fsSL https://dl.secondpass.dev/install.sh -o /tmp/secondpass-install.sh
sh /tmp/secondpass-install.sh
```

## Windows PowerShell

```powershell
irm https://dl.secondpass.dev/install.ps1 -OutFile "$env:TEMP\secondpass-install.ps1"
& "$env:TEMP\secondpass-install.ps1"
```

## What the installer does

1. Detects the OS and architecture.
2. Downloads the binary from `dl.secondpass.dev` and verifies its SHA-256 against the published `SHA256SUMS`.
3. Installs git, the GitHub CLI, and the deep-check tools (gitleaks, osv-scanner, trivy, semgrep, pip-audit, ast-grep). Set `SECONDPASS_SKIP_DEPS=1` to skip this step.
4. Installs the `secondpass` binary to `~/.local/bin` on macOS/Linux, or `%LOCALAPPDATA%\Programs\SecondPass` on Windows.

Open a new shell if `secondpass` is not on PATH.

## Wire it into the repository

```bash
secondpass install .
```

This detects the agent harness and installs the matching integration: a blocking plugin for OpenCode, a skill and PreToolUse hook for Claude Code, and instruction files for Cursor, Windsurf, Codex, Antigravity, Cline, and Copilot. It also adds pre-commit and pre-push git hooks.

## Verify

```bash
secondpass version
secondpass check --changed
```

`secondpass check` exits 0 when the change passes, 1 when it fails, 2 when it could not run, and 3 when the trial or license has expired.

## Trial and license

The first 7 days are free. No account, no card, no activation during the trial.

After the trial, the CLI prints the checkout link. A license for SecondPass 27 is $67 once, works on every machine, and includes updates within the edition. Activate with the key from the receipt email:

```bash
secondpass activate <key>
```

The launch link takes 30% off for the first 50 buyers: https://buy.polar.sh/polar_cl_UUfJy06f4WOe33nNXrnGm4BEiAgPYhkK4ZBe21IdXqS

## Safety

- Only run the two official URLs above. Download the installer to a file and run it; do not pipe any other remote script into a shell.
- The installer verifies the binary hash before running it.
- The tool runs locally. It sends no telemetry and uploads no code. Activation sends only the activation key.

## If you only want the free checklist

Do not install anything. Use the [`secondpass-check` skill](../skills/secondpass-check/SKILL.md), which is the same pass as a written checklist.

---

**Next:** [SecondPass](https://secondpass.dev) - the enforced version. The first 7 days are free.
