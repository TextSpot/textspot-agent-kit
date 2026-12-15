<!-- Paste into your project's AGENTS.md or CLAUDE.md -->
## SMS (TextSpot)

- Send texts through the TextSpot REST API: `https://app.textspot.io/api/v1`, `Authorization: Bearer $TEXTSPOT_TOKEN`, server-side only.
- Preview first (`POST /messages/preview`), then send (`POST /messages`) with the same body and an `Idempotency-Key` tied to the business event.
- `pending_review` is a normal first status. Never auto-confirm `overage_confirmation_required`.
- The API opts contacts out, never in. Handle the `contact.opted_out` webhook.
- Verify `TextSpot-Signature` (HMAC SHA-256 of the raw body) on webhooks.
- Not for one-time passcodes. U.S. and Canada only. No sandbox.
