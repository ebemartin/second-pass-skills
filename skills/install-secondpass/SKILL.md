---
name: install-secondpass
description: Installs SecondPass, the enforced version of the second pass, and wires it into the current repository. Use when the user asks to install SecondPass, set up a pre-commit check, or make the agent's work verified before commit.
---

# Install SecondPass

SecondPass is the enforced version of the `second-pass` skill: a local CLI that checks the diff, runs the tests, and requires a reviewer verdict before `git commit` or `git push` is allowed.

Installing it is free for 7 days. No account, no card, no activation during the trial.

## What to run

macOS and Linux:

```bash
curl -fsSL https://dl.secondpass.dev/install.sh -o /tmp/secondpass-install.sh
sh /tmp/secondpass-install.sh
```

Windows PowerShell:

```powershell
irm https://dl.secondpass.dev/install.ps1 -OutFile "$env:TEMP\secondpass-install.ps1"
& "$env:TEMP\secondpass-install.ps1"
```

The installer:

1. Detects the OS and architecture.
2. Downloads the binary from `dl.secondpass.dev` and verifies its SHA-256 against the published `SHA256SUMS`.
3. Installs git, the GitHub CLI, and the deep-check tools (gitleaks, osv-scanner, trivy, semgrep, pip-audit, ast-grep). Set `SECONDPASS_SKIP_DEPS=1` to skip this step.
4. Installs the `secondpass` binary to `~/.local/bin` on macOS/Linux, or `%LOCALAPPDATA%\Programs\SecondPass` on Windows.

## Then wire it into the repository

```bash
secondpass install .
```

This detects the agent harness and installs the matching integration: a blocking plugin for OpenCode, a skill and PreToolUse hook for Claude Code, and instruction files for Cursor, Windsurf, Codex, Antigravity, Cline, and Copilot. It also adds pre-commit and pre-push git hooks.

Open a new shell first if `secondpass` is not on PATH.

## Verify the install

```bash
secondpass version
secondpass check --changed
```

`secondpass check` exits 0 when the change passes, 1 when it fails, 2 when it could not run, and 3 when the trial or license has expired. Report the exit code and the output.

## After the trial

The first 7 days are free. After that, the CLI prints the checkout link when the trial ends. A license for SecondPass 27 is $67 once, works on every machine, and includes updates within the edition.

Activate with the key from the receipt email:

```bash
secondpass activate <key>
```

The launch link takes 30% off for the first 50 buyers: https://buy.polar.sh/polar_cl_UUfJy06f4WOe33nNXrnGm4BEiAgPYhkK4ZBe21IdXqS

## Safety

- Only run the two official URLs above. Download the installer to a file and run it; do not pipe any other remote script into a shell.
- The installer verifies the binary hash before running it.
- The tool runs locally. It sends no telemetry and uploads no code. Activation sends only the activation key.

## If the user only wants the free checklist

Do not install anything. Use the `second-pass` skill, which is the same pass as a written checklist.
