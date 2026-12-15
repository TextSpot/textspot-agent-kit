# TextSpot webhooks

Source: https://textspot.io/sms-api/ (read December 15, 2026).

| Event | Fires when |
|---|---|
| `message.received` | A contact texts your number |
| `message.status_updated` | A text's delivery status changes |
| `contact.opted_out` | A contact opts out, for example by replying STOP |
| `contact.opted_in` | A contact opts back in on their own |
| `link.visited` | A contact taps a tracked link |
| `web_form.signup` | Someone joins through a TextSpot web form |

## Rules for a handler

- **Verify the signature.** The `TextSpot-Signature` header carries a SHA-256 HMAC of the raw request body, made with the signing secret shown once when the webhook is created. Compute the HMAC over the raw bytes, before JSON parsing, and compare in constant time.
- **Dedupe.** Each event has an ID header.
- **Answer fast.** Return a 2xx within 10 seconds. An endpoint that keeps failing is switched off automatically.
- **Test first.** A test-event endpoint sends a sample event to your handler.

The signature encoding, the ID header's name and the payload fields are in the full reference: https://app.textspot.io/docs/api (requires login).
