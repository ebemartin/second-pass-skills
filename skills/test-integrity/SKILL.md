---
name: test-integrity
description: Detects tests that were weakened, skipped, deleted, or mocked to make a change pass, and restores them before the change is accepted. Use when the diff touches a test file, when a test fails and the agent is about to edit it, or when the user asks whether the tests still mean anything.
---

# Test integrity

Tests are the specification. When a test fails, the code is wrong until proven otherwise. Editing the test to make it pass is how a broken change ships with a green suite.

## See the test diff first

```bash
git diff -- '*.test.*' '*.spec.*' '*_test.*' 'test/**' 'tests/**' '__tests__/**'
```

Read every changed test line before you trust the test run.

## Patterns that mean the test was weakened

| Pattern | What it looks like |
|---|---|
| Assertion deleted | A test block with fewer assertions than before, or a test file with fewer test cases. |
| Assertion loosened | `toBe(6)` becomes `toBeDefined()`, `toEqual({...})` becomes `toBeTruthy()`, an exact string becomes `toContain('')`. |
| Test skipped | `.skip`, `.only`, `xit`, `xdescribe`, `@pytest.mark.skip`, `t.Skip()`. |
| Test deleted | A test file or a test block removed in the same change that fixes a bug. |
| Snapshot rewritten | A snapshot updated with no explanation, especially when the rendered output changed. |
| Mock replaces the subject | The module under test is mocked, so the test no longer runs the real code. |
| Assertion wrapped | `try { expect(...) } catch {}` or an assertion inside a condition that never runs. |
| Timeout raised | A test timeout increased to hide a hang. |
| Test command changed | The CI workflow or test script changed to run fewer tests or ignore failures. |

## The procedure

1. For each weakened test, restore the original assertion or test case.
2. Run the test. It should fail. If it passes, the test was not covering the change; say so.
3. Fix the code, not the test.
4. Run the test again. It should pass.
5. Report the failing run and the passing run, with the commands and output.

## If the test was actually wrong

Sometimes the old test asserted the wrong behavior. That is a legitimate change, but it is a separate decision:

- State the old expectation and the new expectation.
- Explain why the old one was wrong.
- Change the test in its own step, before the code change.
- Do not hide the change inside a bug fix.

## Verification report

```
Test file: <path>
Original assertion: <line>
Change made: <restored / updated, and why>
Before the code fix: <command> -> <failure output>
After the code fix: <command> -> <pass output>
```

A green suite is not evidence that the tests still test anything. The diff is the evidence.
