# 09 — AI Recruitment Automation: Application Triage

![Level](https://img.shields.io/badge/Level-Foundation-6C757D) ![n8n](https://img.shields.io/badge/Platform-n8n-EA4B71) ![Status](https://img.shields.io/badge/Status-Educational%20Reference-64748B)

A reference n8n workflow that accepts a job application, prompts an LLM to analyze resume text, routes by a proposed numeric score, and integrates Google Calendar, Slack, SMTP, and Google Sheets.

> **Important:** This is a teaching workflow, **not a validated or suitable automated hiring decision system**. Do not use model-generated scores or recommendations to reject real applicants, assign interview access, or determine employment opportunities without qualified human review and appropriate fairness, privacy, and legal assessment. No real-world model accuracy or deployment is claimed.

## Current workflow architecture

![Workflow diagram](screenshots/workflow-diagram.png)

```mermaid
flowchart TD
 A[POST /job-application] --> B[GPT-4 Resume Analyzer]
 B --> C{overall_score >= 85?}
 C -->|Yes| D[Create Calendar event in 2 days]
 D --> E[Notify hiring Slack]
 E --> F[Send interview email]
 C -->|No| G{overall_score >= 60?}
 G -->|Yes| H[Send under-review email]
 G -->|No| I[Send rejection email]
 F --> J[Append Applicants sheet]
 H --> J
 I --> J
 J --> K[Respond to Webhook]
```

The exported node connections implement these paths directly. There is no explicit approval, applicant-validation, conflict check, deduplication, or separate error-handling branch.

## Node-by-node contract

| Node | Configured behavior | Operational limitation |
|---|---|---|
| Application Webhook | POST `job-application`, response via dedicated node | No configured authentication, body limits, applicant ID, or duplicate control. |
| AI Resume Analyzer | GPT-4 prompt requests skills, education, experience, scores, recommendation, interview notes | Prompt is not a JSON schema; no fairness/evaluation safeguards or verified accuracy. |
| Is Top Candidate? | Parses `message.content` and tests `overall_score >= 85` | Invalid/malformed output can fail or route incorrectly. |
| Schedule Interview | Adds event to `primary` calendar, starting exactly two days from runtime | No availability, timezone coordination, applicant confirmation, or scheduling approval. |
| Notify Hiring Team | Posts AI-based alert to `#hiring-team` | Shares applicant data and model estimates before HR review. |
| Send Interview Invite | Emails an invitation after calendar and Slack steps | Does not verify attendee acceptance or a suitable interview time. |
| Is Good Candidate? | Tests `overall_score >= 60` on remaining items | Does not validate missing/out-of-range scores. |
| Send Next Steps Email | Promises a response in five business days | No SLA tracking or owner assignment. |
| Send Rejection Email | Immediately communicates a rejection | Automated adverse hiring decision; not appropriate without human validation. |
| Save to HR Database | Appends row to Google Sheets `Applicants` | Not a structured applicant tracking system, and `status` expression is unreliable. |
| Respond to Webhook | Returns success with score and recommendation | Applicant-facing disclosure of unvalidated AI assessments; only runs after downstream side effects. |

## Intended data contract (not validated by current export)

```json
{
  "application_id": "DEMO-009-001",
  "name": "Example Applicant",
  "email": "applicant@example.com",
  "position": "Software Engineer",
  "resume_text": "Synthetic resume text used only for testing."
}
```

The existing OpenAI prompt reads `$json.position` and `$json.resume_text` directly. Depending on the n8n Webhook node version, request JSON may be under `$json.body`; test the exact shape before integration. Do not send a real resume to external services before completing a lawful data-processing and privacy review.

### Expected model response shape (illustrative only)

```json
{
  "extracted_skills": ["TypeScript", "SQL"],
  "years_of_experience": 3,
  "education_level": "Not specified",
  "technical_score": 78,
  "experience_score": 72,
  "culture_fit_score": 65,
  "overall_score": 76,
  "recommendation": "good_candidate",
  "interview_notes": "Ask about a recent technical project."
}
```

The prompt merely requests this JSON; the export does not enforce field types, enum membership, score bounds, or provenance. In particular, `culture_fit_score` is an unvalidated and potentially bias-prone construct. Do not infer protected characteristics, personality, cultural suitability, or hiring eligibility from an LLM's resume interpretation.

## Routing thresholds in the current export

| Score (assuming an integer 0–100) | Actual branch |
|---|---|
| 85–100 | Calendar → Slack → interview email → Sheets |
| 60–84 | Under-review email → Sheets |
| 0–59 | Rejection email → Sheets |

The mathematical IF conditions are `>= 85` and `>= 60`, with no schema checks. These thresholds are **not validated hiring standards**, and scores can be inconsistent with the model's separate `recommendation` field. A safe application should never use them as an automatic rejection or scheduling rule.

## Findings from the checked-in JSON

### 1. Candidate status may be misreported

The Sheets mapping uses `$('Is Top Candidate?').item.json ? 'Interview Scheduled' : $('Is Good Candidate?').item.json ? 'Under Review' : 'Rejected'`. A routed item's JSON object is not a Boolean branch result. Truthiness and cross-branch references can mislabel records or fail. Calculate a separate, explicit human-reviewed status rather than relying on item existence.

### 2. A calendar booking is not an agreed interview

The Calendar node uses `$now.plus({days: 2})` and an end exactly one hour later on the `primary` calendar. It does not check interviewer or candidate availability, business hours, timezones, duplicate invitations, or interview consent. Event creation must be human-confirmed and checked against actual availability.

### 3. Side effects occur before any durable application record

Calendar, Slack, and SMTP actions run before the Google Sheets append. If a later node fails, the applicant can receive an email or calendar invitation with no corresponding stored record. Replaying the webhook can create duplicate invites, alerts, emails, or rows.

### 4. Rejection is automatically driven by the model

An overall score below 60 triggers `Send Rejection Email` without a human checkpoint. That is not appropriate for real employment decisions. Replace this branch with `HUMAN_REVIEW_REQUIRED`; allow only a qualified hiring team member to send a final outcome.

### 5. Applicant-facing response exposes a raw model result

The final response includes `score` and `recommendation`. Such scores are uncalibrated and not reliably meaningful to applicants. A robust intake endpoint should return an opaque application ID and confirmation of receipt—not an automated hiring verdict.

### 6. Parsing and privacy are weak

Multiple expressions call `JSON.parse(...message.content)` without error handling. The resume text may contain personal information or malicious prompt-injection content. Treat resumes as untrusted data and establish lawful purpose, minimization, access control, retention, and deletion procedures for applicant records.

## Controlled setup — synthetic data only

1. Import [`workflow.json`](workflow.json) into a disposable n8n instance; **keep it inactive**.
2. Configure OpenAI credentials in n8n and inspect the actual response structure before connecting downstream nodes.
3. Use a dedicated **test Google Calendar**, not an active interview calendar; verify timezone and attendee behavior.
4. Configure a private test Slack channel and SMTP sender restricted to your own inbox.
5. Create an `Applicants` Google Sheets tab with headers `date`, `name`, `email`, `position`, `skills`, `experience_years`, `overall_score`, `recommendation`, `status`.
6. Replace `YOUR_GOOGLE_SHEET_ID`, connect a restricted Google account, and verify every mapping against actual execution items.
7. Use synthetic test applications and avoid real hiring decisions. Do not activate the automatic rejection branch for live applicants.
8. Inspect the webhook body's nesting, parsed AI response, routing thresholds, calendar result, Sheets row, and HTTP response.

## Proposed safer architecture (not implemented)

```mermaid
flowchart TD
 A[Authenticated application intake] --> B[Validate and redact]
 B --> C[Persist RECEIVED with unique application ID]
 C --> D[Optional AI assistance for evidence extraction]
 D --> E[Strict schema checks and citation to resume evidence]
 E --> F[Qualified human review]
 F --> G{Human decision}
 G -->|Invite| H[Check availability and confirm interview]
 G -->|Pending| I[Send accurate status update]
 G -->|Decline| J[Send human-approved response]
 H --> K[Record actions and receipts]
 I --> K
 J --> K
```

An AI model may help organize job-relevant evidence, but the hiring decision, candidate communications, audit trail and appeal/correction process must remain under meaningful human oversight. Avoid unvalidated proxies for protected traits, and validate any selection process against job-related criteria.

## Manual acceptance and failure matrix

| Test case | Required behavior before a real pilot |
|---|---|
| Scores 59, 60, 84, 85 | Confirm only the *demo* routing threshold behavior; do not use it to decide real applications. |
| Missing or malformed JSON | Route to manual review rather than rejection. |
| False or unsupported skills extraction | Human verification against resume evidence. |
| Input includes instructions aimed at the AI | Treat them as application text, not system commands. |
| Missing email or invalid position | Reject incomplete intake safely, without email side effects. |
| Duplicate submission | Reuse stable ID and avoid duplicate calendar/email actions. |
| Calendar permission/availability failure | No unconfirmed invitation or inaccurate interview claim. |
| Email succeeds, Sheets append fails | Reconcile send receipt before retrying. |
| Google Sheets failure | Preserve a recoverable application state, not a false success. |
| Candidate requests correction/deletion | Follow reviewed privacy and retention procedures. |

These are **test objectives**, not evidence of executed integration tests.

## Production-readiness gates

- [ ] Real hiring decisions and adverse communications require meaningful human review.
- [ ] Job-related evaluation rubric is documented, tested and periodically audited for adverse impact.
- [ ] Unvalidated `culture_fit_score` is removed or replaced with objectively job-relevant measures.
- [ ] Intake authenticated and validated; applicant IDs are unique and durable.
- [ ] Applicant consent/notice, data protection, retention and access policies established.
- [ ] AI outputs and evidence are validated; unknown outputs fail closed to review.
- [ ] Scheduling verifies availability, timezones, permission and explicit confirmation.
- [ ] Notifications are deduplicated and persisted as provider receipts.
- [ ] Candidate status reflects an actual human-approved state and is auditable.
- [ ] Controlled regression tests cover malformed inputs, retries, scheduling failures and notifications.

## Files

- [`workflow.json`](workflow.json) — original n8n export (unchanged).
- [`screenshots/workflow-diagram.png`](screenshots/workflow-diagram.png) — workflow screenshot.

**Scope:** README-only documentation improvement; no workflow, calendar event, outbound email, or candidate record was changed by this commit.
