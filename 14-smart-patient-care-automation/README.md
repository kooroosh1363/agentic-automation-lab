# Project 14 — Smart Patient Care Automation (Reference Workflow)

![n8n](https://img.shields.io/badge/Platform-n8n-EA4B71) ![Level](https://img.shields.io/badge/Level-Intermediate-0D6EFD) ![Status](https://img.shields.io/badge/Status-Educational%20Only-64748B)

An educational n8n workflow exploring appointment intake, AI-assisted symptom categorization, calendar and spreadsheet integrations, Telegram reminders, and post-visit follow-up.

> **Safety-critical limitation:** This workflow is **not a clinically validated triage, emergency-response, appointment-booking, or patient-monitoring service**. Do not activate it with real patients. Emergency requests must receive explicit instructions to use local emergency services and prompt human clinical assessment—not be silently scheduled for a later appointment. No clinical accuracy, regulatory compliance, HIPAA readiness, or live integration testing is claimed.

## Workflow overview

![Existing n8n diagram](screenshots/workflow-diagram.png)

### Appointment and reminder chain (current export)

~~~mermaid
flowchart TD
 A[POST appointment-request] --> B[AI Medical Triage]
 B --> C[Google Calendar getAll]
 C --> D[Schedule Appointment Code]
 D --> E[Append Appointments Sheet]
 E --> F[Create Calendar Event]
 F --> G[Telegram confirmation]
 G --> H[Wait 24 hours]
 H --> I[Telegram 24h reminder]
 I --> J[Wait 22 hours]
 J --> K[Telegram 2h reminder]
 K --> L[Wait 48 hours]
 L --> M[Telegram follow-up questionnaire]
~~~

### Follow-up classification chain (current export)

~~~mermaid
flowchart TD
 A[POST follow-up-response] --> B[AI Analyze Follow-up]
 B --> C{doctor_alert_needed?}
 C -->|true| D[Telegram doctor alert]
 C -->|false| E[Telegram patient response]
 D --> F[Append FollowUpLog]
 E --> F
~~~

**Wiring caveat:** The checked-in JSON also connects **Send Follow-up Questionnaire → Follow-up Response Webhook**. A Webhook node is normally an independent trigger, not a continuation that waits for a patient to reply. Its incoming edge should not be treated as an implemented reply listener or a reliable resumption mechanism. The follow-up endpoint must be independently called by an authorized source, correlated to the correct appointment, and tested in the deployed n8n version.

## What the nodes actually do

| Node / stage | Checked-in behavior | Major limitation |
|---|---|---|
| Appointment Request Webhook | POST `appointment-request`, responseMode `lastNode` | No authentication, strict request schema, explicit acknowledgment contract, or rate limit. |
| AI Medical Triage | GPT-4 asked for urgency, score, specialty and risk factors | Model output is not clinically validated or schema-checked. |
| Check Calendar Availability | Reads events for next seven days | No actual overlap comparison is performed by scheduling code. |
| Schedule Appointment | Emergency +2h, urgent +24h, normal +48h | Uses fixed offsets, ignores existing appointments and clinical availability. |
| Save Appointment to Database | Appends to Google Sheets `Appointments` | Not a clinical database; no unique constraint, access policy, or atomic reservation. |
| Create Calendar Event | Creates event from incoming item | Sheets output may replace appointment fields; no conflict guard. |
| Send Appointment Confirmation | Telegram to supplied chat ID or placeholder | Output of Calendar node may not contain original patient fields; privacy and destination verification missing. |
| Wait / reminders | Wait 24h, then 22h, then 48h | Delays are relative to execution, not actual appointment time or confirmed visit completion. |
| Follow-up Response Webhook | POST `follow-up-response`, responseMode `lastNode` | No appointment ownership verification or secure link to appointment ledger. |
| AI Analyze Follow-up | GPT-4 classifies symptom changes and risk | Invalid or dangerous model results have no fail-closed clinical escalation route. |
| Check if Doctor Alert Needed | Reads `doctor_alert_needed` boolean | No independent red-flag criteria, urgent safety policy or verified clinical review. |
| Alert Doctor / Patient response | Mutually exclusive Telegram routes | High-risk branch does not itself send a patient safety message; no proof the doctor read alert. |
| Log Follow-up to Database | Appends `FollowUpLog` | Logging occurs after the notification; failures can leave untracked alerts. |

## Critical safety and correctness findings

### 1. Emergency care cannot be deferred to an AI-booked slot

The scheduling Code node explicitly sets `appointmentTime = now + 2 hours` when the model returns `urgency_level = emergency`. This is **not emergency triage or an emergency response**. An actual implementation must present immediate local emergency-service instructions and route to a qualified clinician/dispatcher according to approved protocols. A model classification must not decide that a potentially life-threatening condition can wait.

### 2. Calendar availability is fetched but not used

The Code node reads `calendarEvents` but never checks whether the chosen time overlaps an existing appointment, falls in opening hours, matches clinician specialty, or respects consultation duration. Timestamp-derived `APT-<Date.now()>` identifiers do not enforce uniqueness. Concurrent requests can double-book.

### 3. Wait durations do not align with booked times

The system schedules appointments at +2h, +24h or +48h, but then always waits 24h after confirmation before announcing that the appointment is “24 hours away,” waits another 22h before saying “2 hours away,” and waits a further 48h before sending the post-visit questionnaire. For a +2h emergency slot, the first reminder would occur **after** the appointment; for a +48h normal slot, the messages do not match the remaining interval.

**Safer scheduling rule:** calculate reminders from the stored, timezone-aware appointment timestamp (e.g., appointment minus 24h / minus 2h). Recheck appointment status and cancellation/rescheduling before each send. Trigger post-visit follow-up from a **clinician-confirmed completed visit**, not merely a fixed timer.

### 4. Item data may disappear after Sheets, Calendar and Telegram

The calendar event uses `$json.appointment_time` after the Google Sheets append. Telegram confirmation then references patient fields after Calendar creation. External nodes may return their own payload instead of the full canonical appointment object. Preserve and load the original appointment by stable ID; do not rely on incidental pass-through or item linking.

### 5. Follow-up Webhook is not linked to the questionnaire reply

A Telegram questionnaire does not automatically cause an HTTP POST to `follow-up-response`. There is no demonstrated Telegram reply trigger, signed response link, appointment token, consent check, or association with the correct patient. The incoming connection to the Webhook node cannot provide these guarantees.

### 6. The doctor alert decision is model-only

The IF condition parses `JSON.parse($json.message.content).doctor_alert_needed` and compares it with `true`. There is no strict JSON validation, no timeout/outage handling, no independent clinical escalation criteria, and no on-call acknowledgment or fallback route. A false-negative model response may lead to a reassuring patient message, including the claim that no follow-up visit is needed. Such medical reassurance is not supported by the workflow.

### 7. Patient identifiers and sensitive health details are exposed

The Calendar event description includes symptoms, urgency, risk factors and triage notes. The Google Sheet contains patient contact data and symptoms. Telegram messages may disclose clinical details, and the fallback chat ID is a placeholder. Patient consent, access controls, recipient identity verification, retention/deletion rules and approved healthcare processing arrangements are not established by the export.

### 8. There is no durable clinical process state

The Sheets insert happens before Calendar creation; notification follows Calendar creation. Failures can leave a row without an event, an event without a delivered confirmation, or a clinical alert without a follow-up log. The HTTP endpoint's `lastNode` response mode is also a poor fit for a workflow that can wait for days. Use early validated acknowledgment and durable asynchronous processing.

## Data contracts for a safe test environment

The current Google Sheets `Appointments` tab expects the mapped columns:

`appointment_id`, `patient_name`, `patient_email`, `patient_phone`, `age`, `symptoms`, `specialty`, `urgency_level`, `priority_score`, `appointment_time`, `estimated_duration`, `status`, `created_at`.

`FollowUpLog` expects:

`appointment_id`, `patient_name`, `follow_up_response`, `symptom_improvement`, `risk_level`, `doctor_alert_needed`, `needs_follow_up_visit`, `processed_at`.

These are **example spreadsheet columns, not a compliant patient-record schema**.

Synthetic request example:

~~~json
{
  "request_id": "DEMO-14-001",
  "patient_name": "Example Patient",
  "age": 35,
  "specialty": "General practice",
  "preferred_date": "2027-01-11",
  "symptoms": "Synthetic test text only",
  "telegram_chat_id": "TEST_CHAT_ID"
}
~~~

Confirm whether your n8n Webhook exposes POST JSON beneath `$json.body`. The current prompt and scheduling code read fields directly from `$json` and from the Webhook item's JSON; depending on the actual shape this may produce undefined values. Never use actual patient histories in a test execution.

## Controlled setup and verification

1. Import [workflow.json](workflow.json) into an isolated n8n instance, and **leave it inactive** for real requests.
2. Configure test-only Google Calendar and Sheets credentials; replace `YOUR_GOOGLE_CALENDAR_ID` and `YOUR_GOOGLE_SHEET_ID`.
3. Create the `Appointments` and `FollowUpLog` tabs using the headers above, with synthetic records.
4. Configure a private test Telegram bot and explicitly test chat IDs; do not use placeholders as destinations.
5. Use an approved test AI account. Verify JSON output types and edge cases, including empty, malformed and inconsistent responses.
6. Test appointment webhook data shape and confirm that no live public-facing endpoint is exposed without authentication.
7. Verify that the current scheduling logic fails to prevent overlaps; do not advertise it as live availability checking.
8. Disable real reminders/medical messages. Test Wait nodes with synthetic short-lived scenarios and inspect persisted item data across node outputs.
9. Exercise the follow-up webhook **separately** with synthetic test data; verify it cannot impersonate another appointment.
10. Review all stored/logged information and external provider permissions before considering any clinical integration.

## Proposed safer architecture (not implemented)

~~~mermaid
flowchart TD
 A[Authenticated appointment request] --> B[Validate, minimize and persist REQUESTED]
 B --> C{Emergency symptoms or uncertain triage?}
 C -->|Yes| D[Immediate local emergency guidance and clinician escalation]
 C -->|No| E[Human-reviewed administrative priority]
 E --> F[Check provider availability and reserve slot atomically]
 F --> G[Persist confirmed appointment and receipt]
 G --> H[Send minimal confirmation to verified contact]
 H --> I[Schedule reminder jobs relative to appointment time]
 I --> J{Completed visit confirmed?}
 J -->|Yes| K[Send consented follow-up questionnaire]
 K --> L[Authenticate and correlate response]
 L --> M[Clinician-led escalation policy and review]
 M --> N[Persist decisions, acknowledgments and follow-up outcomes]
 J -->|No| O[Cancel follow-up jobs]
~~~

The proposed architecture includes explicit safeguards, confirmed scheduling, and clinical review. **None of these should be inferred from the current exported workflow.**

## Test matrix and failure scenarios

| Scenario | Required safe outcome in a hardened implementation |
|---|---|
| Possible emergency symptoms | Immediate emergency instructions, not automated appointment delay. |
| Overlapping calendar event | No double booking. |
| Appointment in two hours | No reminder after the appointment claiming it is 24h away. |
| Appointment moved or cancelled | Old reminders and questionnaires suppressed. |
| No completed visit | No post-visit questionnaire. |
| Malformed AI JSON or provider outage | Human review, no clinical reassurance. |
| Unverified patient chat ID | No clinical information sent. |
| Unauthorized follow-up webhook | Reject before processing data. |
| Doctor alert not acknowledged | Escalate using approved on-call fallback. |
| Sheets insert succeeds but Calendar fails | Recoverable status; no false confirmed booking. |
| Duplicate request | One stable appointment identity and no duplicate events. |
| Sensitive logs retained | Access, encryption, retention and deletion rules verified. |

These are **acceptance criteria**, not tests already executed.

## Troubleshooting

| Symptom | First check |
|---|---|
| AI prompt sees undefined fields | Webhook body nesting and canonical input normalization. |
| Appointment conflicts with existing booking | Calendar events are read but not checked by scheduling code. |
| Event creation has no start time | Sheets node may have replaced item data. |
| Telegram confirmation missing details | Calendar node may have replaced appointment fields. |
| Reminders arrive late or early | Wait nodes use fixed relative delays, not appointment timestamps. |
| Follow-up responses never appear | Questionnaire does not have a functional Telegram-to-webhook response bridge. |
| Emergency case booked for later | The Code node hardcodes +2h; disable live use. |
| Doctor alert absent despite concerning input | Model-only decision, parse failures, destination configuration or provider failure. |

## Security, privacy, and clinical governance

Medical information is highly sensitive. Any real deployment requires an approved legal basis, patient notice/consent where applicable, least-privilege access, healthcare-appropriate processor agreements, data minimization, encryption, retention and deletion policies, audit logging, incident response and human clinical accountability. Requirements depend on jurisdiction; this repository does not establish regulatory compliance.

**Never interpret model-produced triage notes, risk scores, or follow-up recommendations as medical diagnoses, treatment instructions, or clearance to defer care.** Configure immediate escalation through approved local services and licensed clinicians.

## Release checklist

- [ ] Emergency bypass and human clinical escalation implemented.
- [ ] Strict intake authentication, identity validation and structured-output checking.
- [ ] Provider calendar availability, overlap prevention, timezones and atomic booking verified.
- [ ] Appointment state persists across Sheets/Calendar/Telegram outputs.
- [ ] Reminder jobs use confirmed appointment timestamps and honor cancellations.
- [ ] Post-visit workflow starts only after confirmed visit completion.
- [ ] Follow-up replies are authenticated, correlated, and clinically reviewed.
- [ ] Clinician alerts have acknowledgment, escalation and fallback procedures.
- [ ] Customer/patient message content cannot falsely reassure or imply medical clearance.
- [ ] Privacy, retention, third-party processors and audit controls approved.
- [ ] Real integration and failure-injection tests documented before deployment.

## Project files

- [workflow.json](workflow.json) — checked-in n8n workflow, unchanged.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — existing diagram.

**Change scope:** README documentation only; no patient data, workflows, appointments, credentials, messages or live clinical systems were changed.
