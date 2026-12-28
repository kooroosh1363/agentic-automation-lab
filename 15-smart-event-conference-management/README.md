# Project 15 — Smart Event & Conference Management

![Level](https://img.shields.io/badge/Level-Intermediate-0D6EFD)
![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71)
![Status](https://img.shields.io/badge/Status-Educational%20Reference-64748B)

An educational n8n workflow showing event registration, ticket-ID generation, email reminders, check-in, scheduled feedback requests and AI-assisted feedback classification using Google Sheets, SMTP, Webhooks and OpenAI.

> **Read before deployment:** This is a **reference workflow**, not a production-ready ticketing or access-control system. There is no authenticated check-in, ticket uniqueness guarantee, event-relative reminder scheduling, capacity management, attendee identity verification, or reliable post-event campaign control. Do not use the current export for paid entry or real attendee access control.

## Current architecture

![Existing workflow diagram](screenshots/workflow-diagram.png)

### Registration and reminders

~~~mermaid
flowchart TD
 A[POST /event-registration] --> B[Generate Ticket Data]
 B --> C[Append Registrations sheet]
 C --> D[Send ticket email]
 D --> E[Wait 7 days]
 E --> F[Send 7-day reminder]
 F --> G[Wait 1 day]
 G --> H[Send 1-day reminder]
~~~

### Other independent paths

~~~mermaid
flowchart TD
 A[POST /event-checkin] --> B[Update Attendance in Sheets]
 C[Daily 18:00 schedule] --> D[Get all Registrations]
 D --> E[Send Feedback Request]
 F[POST /event-feedback] --> G[AI Analyze Feedback]
 G --> H[Append FeedbackLog]
~~~

These are the **actual connections** in `workflow.json`. The three flows are not coordinated by a persistent event lifecycle. The daily feedback schedule runs regardless of whether an event has ended.

## Node-level audit

| Node | What the export does | Important limitation |
|---|---|---|
| Registration Webhook | POST `event-registration`; response from last node | No explicit authentication, validation, rate limits or immediate acknowledgement. |
| Generate Ticket Data | Generates `EVT-` + `Date.now()` | Timestamp alone does not guarantee uniqueness or prevent replay. |
| QR payload | Builds `https://yourdomain.com/check-in?ticket=...&email=...` | A URL string, not an actual QR image or secure ticket credential; includes email in query. |
| Save to Registrations DB | Appends to Google Sheets `Registrations` | No atomic uniqueness or capacity constraint; node output may replace ticket fields. |
| Send Ticket Email | Sends plain-text ticket details | Says to show a QR code, but none is generated or attached. |
| Wait 7 Days / Wait 1 Day | Fixed delays after registration | Not 7 and 1 days *before the event*. |
| Check-in Webhook | POST `event-checkin` | No attendee authentication or token validation. |
| Update Attendance | Updates `Registrations` with `ticket_id`, `attended`, `check_in_time` | Match semantics must be tested; no verified single-use admission or event association. |
| Post-Event Schedule | Cron `0 18 * * *` | Runs **daily** at 18:00, not once after a specific event. |
| Get All Registrations | Reads every registration | No event-date, attendance, opt-in, or already-contacted filter. |
| Send Feedback Request | Emails each returned record | Can repeat every day; claims an attendance certificate is attached though no attachment is configured. |
| Feedback Webhook | POST `event-feedback` | No authenticated attendee/ticket ownership check or duplicate submission guard. |
| AI Analyze Feedback | GPT-4 requests sentiment, themes and score | JSON is requested in a prompt, not schema-enforced. |
| Log Feedback | Parses model output and appends `FeedbackLog` | May lose original ticket/rating/text context after AI output; no error/review branch. |

## Critical correctness findings

### 1. Reminders are relative to sign-up, not event time

The workflow waits **seven days after sending the ticket**, sends an email stating the event is seven days away, then waits another day and sends an email claiming the event is tomorrow. Those claims are not computed from an event date. Registrations shortly before the event can receive reminders after it.

**Proposed fix:** store `event_start_at` as a timezone-aware timestamp; schedule independent jobs for `event_start_at - 7 days` and `event_start_at - 1 day`, only if those times are still future. Recheck cancellation, rescheduling and attendee communication preference before each send. Persist dispatch receipts.

### 2. Ticket ID and QR URL are not secure admission credentials

The ID uses `Date.now()` and there is no uniqueness-backed registration database. The URL is guessable and places an email address in the query string, which can leak through logs, browsing history or referrers. The code generates no QR image. The check-in endpoint has no cryptographic ticket proof, scan-device authentication, event association or single-use check.

**Proposed fix:** use a random, unguessable opaque token and server-side record; store a hash where appropriate. Encode only the opaque token in a QR graphic. Authenticate scanners; validate event, registration status, token expiry and prior check-in; apply an atomic single-use transition. Do not put personally identifiable information in QR URLs.

### 3. Row and email output contexts are fragile

The ticket email reads `$json.email`, `$json.full_name` and `$json.ticket_id` immediately after Google Sheets append. Its output may not preserve every original field across n8n versions. Subsequent Wait/reminder nodes read those fields after SMTP responses. Confirm item linking and preserve a canonical registration ID that can reload authoritative records.

### 4. Daily feedback emails are not post-event automation

Cron `0 18 * * *` runs every day at the workflow's configured timezone, then `Get All Registrations` loads all rows without filtering completed events or send status. It can send the request repeatedly and to people who never attended. The feedback email additionally states that a certificate is attached, but the node has no attachment configuration.

**Proposed fix:** trigger from a verified `EVENT_COMPLETED` state, target eligible attendees once, require permitted contact preferences, record a unique `feedback_request_sent_at`, and generate a certificate only if attendance was verified and an actual file is attached.

### 5. Check-in does not prove entitlement or one-time entry

The check-in webhook's update node uses incoming `ticket_id` and sets `attended: true`. The export does not first verify that the ticket belongs to the event, has not been revoked, has not previously been scanned, and is being scanned by an authorized door operator. Google Sheets does not offer atomic admission locking for concurrent scans.

### 6. Feedback model output is untrusted

The logging node repeatedly parses `$('AI Analyze Feedback').first().json.message.content` without schema checking. The model may return malformed JSON or an out-of-range score. After the AI node, expressions reading `$json.ticket_id`, `$json.rating` and `$json.feedback_text` may not refer to the original form payload. Preserve the submitted response separately and treat attendee feedback as untrusted model input.

### 7. Missing event, capacity and communication policy

The registration schema does not include a stable `event_id`, event date, venue timezone, ticket tier, capacity reservation, consent state or attendance eligibility. No cancellation, refund, waitlist, duplicate-entry, or venue capacity process is present. The current implementation should be described as a demonstration of integrations rather than an end-to-end conference management product.

## Intended spreadsheet schema

The existing `Registrations` append maps:

`ticket_id`, `full_name`, `email`, `phone`, `company`, `interests`, `registration_date`, `status`, `attended`, `feedback_submitted`.

The check-in update additionally writes `check_in_time`. The `FeedbackLog` append maps `ticket_id`, `rating`, `feedback_text`, `sentiment`, `overall_score`, `submitted_at`.

Suggested additional fields for a future event-aware system: `event_id`, `event_start_at`, `event_end_at`, `event_timezone`, `registration_id`, `check_in_status`, `consent_status`, `reminder_7d_sent_at`, `reminder_1d_sent_at`, `feedback_request_sent_at`, and provider delivery IDs. **These extra fields are not implemented in the current export.**

## Synthetic test fixtures

Registration request (adjust Webhook body nesting to the installed n8n version):

~~~json
{
  "registration_id": "DEMO-REG-001",
  "event_id": "DEMO-EVENT-01",
  "full_name": "Example Attendee",
  "email": "test@example.com",
  "phone": "000000000",
  "company": "Example Co",
  "interests": "Automation"
}
~~~

Feedback request:

~~~json
{
  "ticket_id": "DEMO-TICKET-001",
  "rating": 8,
  "feedback_text": "The workshop was helpful."
}
~~~

These are examples of intended inputs, not validated contracts. A typical n8n Webhook may nest submitted JSON under `$json.body`; the present Code node assumes top-level fields. Always inspect actual input shapes before proceeding.

## Safe test setup

1. Import [`workflow.json`](workflow.json) into an isolated n8n instance; **do not activate it against live users**.
2. Create test-only `Registrations` and `FeedbackLog` Google Sheets tabs with the fields above. Replace every `YOUR_GOOGLE_SHEET_ID`.
3. Configure a restricted test SMTP account and replace `events@yourcompany.com` and all bracketed event/date/venue/feedback placeholders.
4. Configure an approved AI test account. Use synthetic feedback only; check the exact model response structure.
5. Exercise the registration webhook and inspect how `$json` and `$json.body` are populated.
6. Confirm whether the Sheets append preserves ticket fields into the email node; inspect the email node's output before Wait nodes.
7. Run wait/reminder tests with shortened intervals in a disposable copy; verify the current timing mismatch.
8. Test check-in with missing, duplicate, revoked and mismatched ticket IDs; the current flow does not safely handle these.
9. Turn off the daily feedback scheduler or direct email to a single test inbox to avoid repeated sends.
10. Test malformed AI responses and missing feedback fields; do not interpret a successful append as verified attendee satisfaction.

## Safer proposed architecture

~~~mermaid
flowchart TD
 A[Authenticated event registration] --> B[Validate event, capacity, contact permission]
 B --> C[Create unique registration and opaque ticket token]
 C --> D[Persist transactionally]
 D --> E[Generate QR image and send ticket receipt]
 E --> F[Schedule event-relative reminder jobs]
 F --> G[Recheck cancellation and send once]
 H[Authenticated check-in scanner] --> I[Verify event and single-use token]
 I --> J[Atomic checked-in state]
 J --> K[Record attendance receipt]
 L[Event completed state] --> M[Select eligible consenting attendees]
 M --> N[One feedback invitation per registration]
 N --> O[Authenticated feedback form]
 O --> P[Persist raw feedback]
 P --> Q[Optional validated AI summary]
 Q --> R[Organizer review and report]
~~~

This is **proposed future work**, not behavior provided by the exported workflow.

## Verification matrix (not yet executed)

| Scenario | Required outcome before a real pilot |
|---|---|
| Re-register same attendee | Unique registration policy prevents duplicate entitlements. |
| Two registrations in the same millisecond | Ticket IDs remain collision-resistant. |
| Registration within 24 hours of event | No overdue or contradictory reminder messages. |
| Event cancelled or rescheduled | Pending reminders suppressed or recalculated. |
| QR link copied or tampered with | Invalid/used ticket rejected without revealing attendee data. |
| Two scanners attempt same ticket concurrently | At most one admission transition succeeds. |
| Google Sheets write succeeds, email fails | Durable ticket exists with recoverable send state. |
| Daily feedback scheduler runs again | No duplicate feedback invitation. |
| Attendee did not check in | Eligibility for certificate/request follows explicit policy. |
| No attachment in certificate email | Do not claim a certificate is attached. |
| Malformed AI JSON | Raw feedback safely preserved; classification goes to review. |
| Feedback with unknown ticket ID | No unauthorized record association. |

These are test objectives, **not evidence of passed automated or live integration tests**.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Ticket email has missing names or IDs | Sheets node output may replace registration data. |
| Reminder arrives after event | Wait nodes count from registration, not event date. |
| Two check-ins accepted for one ticket | No atomic single-use verification. |
| QR cannot be scanned | Only a URL string is generated, no QR image. |
| Feedback emails sent repeatedly | Cron is daily and has no sent-status filter. |
| Certificate missing | Email body claims attachment but has none configured. |
| FeedbackLog missing input fields | AI response replaces the direct input item. |
| Feedback parsing error | Model output is not schema-validated. |

## Security, privacy and operations

Use least-privilege Google Sheets, SMTP and AI credentials; restrict access to attendee data and n8n execution logs; establish retention/deletion and consent policies appropriate to the deployment. Authenticate registration, check-in and feedback endpoints, protect against abuse, validate payload size and shape, and separate payment and venue-admission controls. Review provider terms and any applicable privacy or consumer rules.

## Production readiness checklist

- [ ] Authenticated and rate-limited input endpoints.
- [ ] Unique event/registration identifiers, capacity controls and duplicate handling.
- [ ] Opaque scannable QR tickets, validated with secure single-use check-in.
- [ ] Confirmed event dates/timezones and event-relative reminders.
- [ ] Cancellation and rescheduling logic.
- [ ] Reliable ticket/email data preservation and delivery receipts.
- [ ] Feedback sent once after event completion with permitted recipients.
- [ ] Actual certificate generation/attachment if advertised.
- [ ] Feedback JSON validation and retention of original submitted text.
- [ ] Durable audit/retry design and executed failure-injection tests.

## Project files

- [workflow.json](workflow.json) — original checked-in n8n workflow, unchanged by this README update.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — existing workflow illustration.

**Change scope:** Documentation only. No live event, attendee record, credential, registration, check-in or notification was modified.
