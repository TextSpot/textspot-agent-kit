# TextSpot webhooks

Sources: https://textspot.io/sms-api/ and the API reference at https://app.textspot.io/docs/api (read December 15, 2026).

| Event | Fires when |
|---|---|
| `message.received` | A contact texts your number |
| `message.status_updated` | An outbound text reaches its final status (delivered, undelivered, failed and so on) |
| `contact.opted_out` | A contact opts out, for example by replying STOP |
| `contact.opted_in` | A contact opts back in on their own, for example by texting START |
| `link.visited` | A contact taps a tracked link |
| `web_form.signup` | Someone joins through a TextSpot web form |

## Subscribe

`POST /webhooks` with an https `url`, an `events` array (at least one event from the table) and an optional `description`. The token needs the `webhooks:manage` scope.

The response contains a `secret` that starts with `whsec_`. It is shown only here and when you rotate it (`POST /webhooks/{id}/rotate-secret`), so store it.

## What a delivery looks like

Each delivery is a POST with this body:

```json
{ "id": "evt_...", "type": "message.received", "created_at": "...", "account_id": "...", "data": { } }
```

Two headers come with it:

- `TextSpot-Signature: sha256=<hex>`, an HMAC-SHA256 of the raw request body keyed with the webhook's secret.
- `TextSpot-Event-Id`, the same value as the body's `id`.

## Rules for a handler

- **Verify the signature.** Compute the HMAC over the raw bytes, before JSON parsing, hex-encode it, prefix it with `sha256=`, and compare in constant time.

  ```js
  const expected = 'sha256=' + crypto.createHmac('sha256', secret).update(rawBody).digest('hex');
  const got = req.get('TextSpot-Signature') || '';
  const valid = expected.length === got.length &&
    crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(got));
  ```

- **Dedupe.** Failed deliveries are retried with backoff, so the same event can arrive twice. Use the body `id` (also sent as `TextSpot-Event-Id`) to ignore duplicates.
- **Answer fast.** Return a 2xx within 10 seconds and do slow work afterwards.
- **Auto-disable.** A webhook that keeps failing is switched off. Fix the endpoint, then turn it back on with `PATCH /webhooks/{id}` and `{"enabled": true}`.
- **Test first.** `POST /webhooks/{id}/test` sends a `webhook.test` event to your handler. It cannot send a sample of another event type.

## What is not documented

The reference documents the envelope above, not the fields inside `data` for each event. Log a real event and read it before relying on a field in `data`. Do not guess field names.
