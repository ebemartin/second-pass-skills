---
name: no-placeholders
description: Finds stubs, TODOs, empty handlers, and success messages that claim work the code never does. Use when a change adds a UI action, a form handler, an API route, or any feature the user will believe is finished.
---

# No placeholders

A placeholder in a change that claims to work is a lie to the user. The UI says the file was imported, the task was saved, or the payment went through, and nothing happened.

## Find the candidates

Search the changed files:

```bash
rg -n "TODO|FIXME|XXX|not implemented|coming soon|placeholder|stub|mock" <changed files>
```

Then read every new handler end to end. Do not stop at the function name.

## Trace the path

For every new user action, follow the whole path:

1. The control the user clicks (button, form, menu item).
2. The handler it calls.
3. The request the handler makes.
4. The server route or action that receives it.
5. The database write or external call.
6. The response the user sees.

If any link is missing, the feature is not implemented. A toast is not a database write.

## Patterns

| Pattern | What it looks like |
|---|---|
| Empty handler | `const onSubmit = () => {}` or a handler that only closes a dialog. |
| Success without a request | A toast or alert that says the action worked, with no `fetch`, mutation, or SDK call. |
| Stub return | `return null`, `return []`, or a hardcoded object where real data belongs. |
| Not implemented | `throw new Error("not implemented")` in a path the user can reach. |
| Commented-out code | The only implementation is commented out. |
| Fake data | Sample rows or hardcoded values shown as if they came from the database. |
| Logging instead of acting | `console.log("would save", data)` with no save. |

## The fix

Implement the feature, or tell the truth:

- Disable the control and say the feature is not available in this build.
- Do not show a success message for work that did not happen.
- Do not leave a TODO in a path the user can reach.

## Verification

- Trigger the action and watch the network request. If there is no request, there is no feature.
- Or write a test that asserts the side effect: the row exists, the file was parsed, the API was called.
- Report what you triggered and what you observed.
