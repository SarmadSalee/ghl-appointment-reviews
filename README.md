# Appointments and Reviews (GoHighLevel / n8n)

An n8n workflow that handles the full appointment lifecycle: a booking creates a Google Calendar event, confirmations go out, a reminder is sent the day before, contact status is updated after the visit, and a review is requested.

## How it works

```
Booking Webhook
  → Parse Booking
  → Create Calendar Event (Google Calendar)
  → Send Confirmation SMS
  → Send Confirmation Email
  → Calculate Wait Times
  → Wait Until Day Before
  → Send Pre-Visit Reminder
  → Update Status After Visit → Final Status Update
  → Wait Until After Visit (post-appointment)
  → Request Review SMS ─┐
  → Request Review Email ┘ → Tag Review Requested
```

1. **Webhook** — accepts `POST /webhook/ghl-appointment-booked` from GHL (or any booking source)
2. **Parse Booking** — extracts contact ID, name, times, service, timezone
3. **Google Calendar** — creates an event with email reminders at 24h and 1h, storing GHL IDs in private extended properties
4. **Confirmations** — SMS + email to the customer immediately
5. **Wait Until Day Before** — scheduled wait to `startTime − 24h`
6. **Pre-visit reminder** — SMS with the appointment details and a cancel keyword
7. **After the visit** — contact tagged `appointment-completed` / `review-pending`
8. **Wait Until After Visit** — scheduled wait to `startTime + 2h`
9. **Review request** — SMS + email with your review link, then tag `review-requested`

## Import

1. Open n8n → **Workflows → Import from File**
2. Select `workflow.json`
3. Set environment variables (below)
4. Activate and point your booking webhook / GHL automation at the webhook URL

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `GHL_API_KEY` | Yes | GoHighLevel API key (v2) |
| `GHL_FROM_EMAIL` | No | From address for confirmation / review emails |
| `GOOGLE_CALENDAR_ACCESS_TOKEN` | Yes | Google OAuth2 access token with `calendar.events` scope |
| `REVIEW_LINK` | No | Google / Trustpilot / etc. review URL |
| `REVIEW_LINK` used in SMS and email | | |

## Example payload

```json
{
  "contactId": "ghl_contact_123",
  "firstName": "Hassan",
  "lastName": "Raza",
  "email": "hassan@example.com",
  "phone": "+92 333 5556677",
  "startTime": "2026-12-15T10:00:00+05:00",
  "endTime": "2026-12-15T10:30:00+05:00",
  "timezone": "Asia/Karachi",
  "serviceName": "Consultation Call",
  "status": "booked"
}
```

## Tech stack

- n8n (workflow engine)
- Google Calendar API
- GoHighLevel Contacts / Messages / Emails API (`2021-07-28`)

## License

MIT
