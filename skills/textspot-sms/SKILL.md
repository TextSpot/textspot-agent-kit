---
name: textspot-sms
description: Add business text messaging (SMS/MMS) to an app with the TextSpot REST API. Use when the user wants their app to text customers - appointment reminders, order or shipping updates, lead follow-up, alerts, list broadcasts - or to receive replies by webhook. Not for one-time login codes (OTP).
---

# Add SMS to an app with TextSpot

TextSpot is a business texting app with a REST API on top. Contacts, lists, opt-outs, carrier registration, a shared reply inbox and content review already exist in the account, so the app only has to decide **when** to text and **what** to say.

## Before writing code, check fit

Use TextSpot when the app texts customers on the business's behalf and replies matter.

Do **not** use TextSpot for one-time passcodes or phone login. Every send passes content review before it reaches carriers, so codes that must arrive in seconds belong on a verification service. Say this to the user instead of building it.

Other limits to tell the user up front:

- U.S. and Canada numbers only.
- The API is a version 1 beta. Tokens are issued on request to accounts on a paid plan: https://textspot.io/sms-api/
- There is no sandbox. Every send reaches real phones and uses real credits. Test with the preview endpoint, then with the user's own phone number.

## Setup

1. Ask the user for their TextSpot API token and store it as the environment variable `TEXTSPOT_TOKEN`. Never hard-code it, never expose it to browser code. All calls go from the server.
2. Base URL: `https://app.textspot.io/api/v1`
3. Auth header: `Authorization: Bearer $TEXTSPOT_TOKEN`
4. JSON in, JSON out.

## The send flow: preview, then send

Always preview first. A preview sends nothing and returns who would get the text, the encoding, the segment count and the credit cost.

```bash
curl -X POST https://app.textspot.io/api/v1/messages/preview \
  -H "Authorization: Bearer $TEXTSPOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": { "contact_ids": ["c_YOUR_CONTACT_ID"] },
    "body": "Hi {firstName}, your appointment is tomorrow at 9:30am. Reply C to confirm or R to reschedule."
  }'
```

Read `data.can_send`, `data.errors`, `data.recipients.sendable`, `data.message.segments` and `data.credits.estimated`. If `can_send` is false, stop and surface the errors.

Then send the same body with an `Idempotency-Key` header, so a retried request cannot text someone twice:

```bash
curl -X POST https://app.textspot.io/api/v1/messages \
  -H "Authorization: Bearer $TEXTSPOT_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: appt-48213-reminder" \
  -d '{ "to": { "contact_ids": ["c_YOUR_CONTACT_ID"] }, "body": "..." }'
```

- Derive the idempotency key from the business event (`appt-<id>-reminder`), not from a random value, so retries of the same event reuse it.
- To send to a list, use `"to": { "list_id": "g_..." }`.
- A new send usually starts as `pending_review`. That is normal; do not treat it as a failure or retry it.
- A send that would exceed the plan's credits fails with `overage_confirmation_required`. Surface that to the user; do not auto-confirm.
- Rate limits: 120 requests a minute per account, 30 sends a minute. On `429`, wait for the `Retry-After` header.

## Conventions

- IDs are prefixed: `c_` contact, `g_` list, `d_` send.
- Phone numbers are accepted in any U.S. or Canadian format and returned in E.164.
- Lists page with a cursor, up to 100 items at a time.
- Errors carry a stable `code`. Match on the code, not the message text.
- Merge tags such as `{firstName}` are filled in by TextSpot from the contact record.
- An emoji or curly quote switches a text from GSM-7 (160 characters per segment) to UCS-2 (70). Keep templates plain unless the user wants otherwise, and show the previewed segment count.

## Consent rules the code must respect

- The API can opt a contact **out**, never **in**. Do not build an "opt in" call; consent comes from the contact.
- Opted-out and undeliverable contacts are skipped automatically. The preview reports how many.
- A reply of STOP opts the contact out everywhere, and a `contact.opted_out` webhook fires. Mirror that in the app's own database.

## Receiving replies and status: webhooks

Register an HTTPS endpoint in TextSpot. Events: `message.received`, `message.status_updated`, `contact.opted_out`, `contact.opted_in`, `link.visited`, `web_form.signup`.

- Verify the `TextSpot-Signature` header: a SHA-256 HMAC of the **raw** request body made with the webhook's signing secret. Read the raw body before any JSON parsing.
- Dedupe on the event ID header.
- Answer 2xx within 10 seconds; do slow work after responding. An endpoint that keeps failing is switched off.

## What the docs here do not cover

This skill is written from TextSpot's public pages. Exact request and response fields beyond the examples above (sending to raw phone numbers, scheduling, MMS media, contact upserts, webhook payload shapes and header names) are in the full reference at https://app.textspot.io/docs/api, which requires a TextSpot login. If a field is not shown here, ask the user to paste the relevant part of the reference. Do not guess field names.

More detail: `docs/api-quickstart.md`, `docs/webhooks.md` and `docs/mcp-server.md` in this repository.
