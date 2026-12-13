---
name: webhook-check
description: Checks payment and event webhooks for signature verification, idempotent event handling, a fast acknowledgment, and correct handling of cancellation, refund, and failure events. Use when a change adds or edits a Stripe, Polar, or similar webhook route.
---

# Webhook check

A payment webhook runs real money changes. It must verify the sender, process each event once, and acknowledge before the sender times out.

## The four checks

1. **Signature verified on the raw body.** Parse the JSON only after the signature check. A framework that parses the body first can destroy the bytes the signature covers.
2. **Event id deduplicated atomically.** A unique constraint on the event id, or an insert that fails on duplicate. A `findFirst` followed by `create` is a race, not a dedupe.
3. **Fast acknowledgment.** Do the minimum before returning 2xx. Move email, provisioning, and slow writes to a queue or a background job.
4. **Current state fetched, not trusted.** The payload can be stale or out of order. Fetch the subscription, order, or invoice from the provider before granting or revoking access.

## Patterns

| Pattern | What it looks like |
|---|---|
| Parse before verify | `const event = JSON.parse(await req.text())` before `constructEvent`. |
| No signature check | The handler trusts the body because the URL is secret. |
| No dedupe | No unique index on the event id, or a check-then-insert. |
| Slow work before the 2xx | Sending email, calling a provisioning API, or writing many rows before the response. |
| Trusting the payload amount | Granting a plan based on `amount_total` or `status` in the payload instead of fetching the object. |
| Only the happy event | `checkout.session.completed` handled, but not cancellation, refund, payment failure, or subscription deletion. |
| Retry unsafe | The same event delivered twice creates two grants or two charges. |

## The procedure

1. Read the route from the first line to the response.
2. Verify the signature with the provider's library and the raw body.
3. Insert the event id under a unique constraint. If the insert conflicts, return 2xx and stop.
4. Fetch the current object from the provider.
5. Apply the state change idempotently.
6. Return 2xx quickly. Queue the slow work.
7. Handle the events that remove access, not only the ones that grant it.

## Verification

- Send a request with a bad signature. Expect 400 or 401, and no state change.
- Send the same valid event twice. Expect one row and one side effect.
- Send a valid event for a cancellation or refund. Expect access removed.
- If you cannot send a real event, say so and show the code path instead.
