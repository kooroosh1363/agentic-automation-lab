# 08 — AI Lead Scoring & Qualification

![Level](https://img.shields.io/badge/Level-Foundation-6C757D) ![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71) ![Status](https://img.shields.io/badge/Status-Educational%20Reference-64748B)

An educational n8n workflow for B2B lead intake, external enrichment, LLM-assisted scoring, lead routing, email follow-up, and Google Sheets logging.

> **Implementation boundary:** The committed workflow is a reference template, not a verified production CRM or reliable scoring engine. It lacks intake authentication, strict score validation, consent enforcement, a durable deduplication store, and robust error recovery. Only connect authorized test systems until these controls have been implemented.

## Workflow overview

![Workflow diagram](screenshots/workflow-diagram.png)

```mermaid
flowchart TD
 A[POST /new-lead] --> B[HTTP Lead Enrichment]
 B --> C[GPT-4 Lead Scoring]
 C --> D{Overall score >= 80?}
 D -->|Yes| E[Slack hot-lead alert]
 E --> F[Personal email]
 D -->|No| G{Overall score >= 50?}
 G -->|Yes| H[Nurture email]
 G -->|No| I[Generic email]
 F --> J[Append Google Sheets Leads]
 H --> J
 I --> J
 J --> K[Respond to Webhook]
```

### Actual routing thresholds

| Valid overall score | Route | External actions |
|---|---|---|
| 80–100 | Hot | Slack alert, then personal email |
| 50–79 | Warm | One nurture email |
| 0–49 | Cold | One generic acknowledgment email |

These ranges assume integer scores in 0–100. The exported IF conditions actually compare `>= 80` and `>= 50` without checking the score's range, type, or consistency with the claimed `lead_grade`. A missing or malformed model result can error; an invalid numeric value may route incorrectly.

## What is implemented (and what is not)

| Node | Exported behavior | Limitation |
|---|---|---|
| Lead Webhook | POST to `new-lead`, response through response node | No configured caller authentication, payload limits or anti-abuse logic. |
| Enrich Lead Data | HTTP request to Clearbit-style person lookup | Placeholder bearer key is embedded in node configuration; current endpoint and API availability must be independently checked. |
| AI Lead Scoring | GPT-4 prompt requests several scores, grade, action and concerns | The prompt is not an enforced JSON schema and does not specify reproducible scoring weights. |
| Check Hot Lead | IF `overall_score >= 80` | Does not validate score or policy. |
| Slack Hot Lead Alert | Alert to `#hot-leads` | Only hot leads trigger Slack; a failed alert stops its path before email/CRM. |
| Check Warm Lead | IF `overall_score >= 50` after non-hot condition | All other values reach generic email, including some invalid ones. |
| Send Personal/Nurture/Generic Email | Sends a fixed email based on route | No verified marketing permission, suppression list, or per-lead send idempotency. |
| Save to CRM | Google Sheets append to `Leads` | Not a transaction-backed CRM, and route/status field mapping is unreliable. |
| Respond to Webhook | Returns success and score fields after sheet append | Success cannot prove inbox delivery or downstream sales follow-up. |

## Input and output examples

**Illustrative incoming request (not validated by current export):**

```json
{
  "lead_id": "DEMO-008",
  "name": "Example Prospect",
  "email": "prospect@example.com",
  "company": "Example Co",
  "message": "Please share a product demonstration."
}
```

**Expected model response shape (not guaranteed):**

```json
{
  "fit_score": 85,
  "intent_score": 75,
  "engagement_score": 70,
  "overall_score": 78,
  "lead_grade": "B",
  "recommended_action": "nurture",
  "key_strengths": ["Clear product interest"],
  "concerns": ["Timeline not confirmed"]
}
```

Validate each score as a finite number between 0 and 100, grade against its defined bands, action against an enum, and arrays against length/content limits. Calculate a documented weighted score deterministically if reproducibility is required rather than asking the model to invent an unexplained weighted average.

## Findings from the checked-in workflow

### 1. Data context is not reliably preserved after enrichment

The enrichment HTTP Request asks for a full response. Downstream AI expressions read `$json.name`, `$json.email`, `$json.company`, `$json.message`, and `$json.enrichment`, although the item may contain only an HTTP response envelope. A verified normalization/merge step is missing. The Google Sheets node references `$('Enrich Lead Data').item.json.enrichment`, which is also not guaranteed by the configured response.

### 2. Secret placeholder is stored in the export

The HTTP node contains an `Authorization` header with the literal value `Bearer YOUR_CLEARBIT_API_KEY` despite also selecting an HTTP header credential type. Never replace that placeholder with a real secret directly in an exported workflow. Configure provider credentials in n8n, remove any duplicated hard-coded authorization header, and check the actual enrichment API contract before use.

### 3. CRM status misuses object truthiness

The `status` mapping tests `$('Check Hot Lead').item.json ? 'Hot - Immediate Action' : $('Check Warm Lead').item.json ? 'Warm - Nurturing' : 'Cold - General'`. An n8n item object is not a branch decision flag. Because this reference may be truthy for every routed record, cold or warm leads can be incorrectly labeled as hot. Compute and persist an explicit route, such as `HOT`, `WARM`, or `COLD`, once after validated scoring.

### 4. The CRM write occurs after outbound communication

Hot leads take Slack then email; warm and cold leads send email; all paths append to Google Sheets afterward. If a message is sent and the sheet write fails, the lead may have no durable record, and a replay can send duplicates. Persist a unique lead identity and classification before sending, and record each delivery attempt independently.

### 5. Personal email contains an unenforced promise

The hot-lead email says a salesperson will contact the prospect within 24 hours, but there is no assignment engine, SLA timer or monitoring in the graph. The `assigned_to` Sheet value is the fixed text `Auto-assigned based on region`, not the result of actual assignment logic. Replace promises and statuses with verified business processes before live outreach.

### 6. Webhook IDs are not durable deduplication keys

The response generates `lead_id` with `$now.toMillis()`, which is a timestamp and is not persisted as a unique record constraint. Retried or simultaneous requests can create multiple lead rows and multiple messages. Use an immutable lead/event ID and enforce uniqueness in a durable store.

## Test-only setup

1. Import [`workflow.json`](workflow.json) into a disposable n8n instance; leave it inactive.
2. Attach OpenAI and restricted Slack, Google Sheets, and SMTP test credentials.
3. Inspect the webhook item format (`$json.body` versus top-level fields) and normalize the lead before enrichment.
4. Review and update the enrichment provider's current documentation, authorized endpoint, and authentication. Keep real API credentials in n8n's credential manager.
5. Create a Google Sheet with a tab named `Leads`. Headers: `timestamp`, `name`, `email`, `company`, `industry`, `company_size`, `message`, `fit_score`, `intent_score`, `engagement_score`, `overall_score`, `lead_grade`, `recommended_action`, `status`, `assigned_to`.
6. Replace `YOUR_GOOGLE_SHEET_ID`. Confirm mapping from enrichment and model output, including actual item linking across branches.
7. Restrict all email recipients to a controlled test address; do not send unsolicited marketing messages.
8. Manually test hot, warm, cold, malformed JSON, enrichment errors and Sheets failures before enabling scheduled/real requests.

## Proposed safer architecture (not implemented)

```mermaid
flowchart TD
 A[Authenticated webhook] --> B[Normalize, validate, deduplicate]
 B --> C[Persist RECEIVED with stable lead ID]
 C --> D[Authorized enrichment and consent check]
 D --> E[LLM signals plus validated schema]
 E --> F{Validation and policy pass?}
 F -->|No| G[Manual review]
 F -->|Yes| H[Deterministic score and route]
 H --> I[Persist classification]
 I --> J[Send opted-in communication]
 J --> K[Record provider receipt and ownership]
 G --> K
```

### Operational acceptance matrix

| Scenario | Safe expected result in a hardened version |
|---|---|
| Scores 49, 50, 79, 80 | Correct boundary routing and explicit CRM status. |
| Missing or malformed JSON | Manual review, not an automatic marketing email. |
| Score outside 0–100 | Schema rejection. |
| Enrichment 404, 429, timeout | Controlled fallback or review, with no lost lead. |
| Webhook body nested under `body` | Correct normalized input and company context. |
| Duplicate lead submission | One durable lead identity, no duplicate outreach. |
| Email succeeds, CRM append fails | Recoverable state and no blind resend. |
| Marketing opt-out or missing permission | Suppress promotional messages. |
| Slack fails for hot lead | Preserve lead, escalate via operator recovery. |
| Input includes model-directed instructions | Treat as data; reject prompt-injection attempts in evaluation. |

These are **test objectives**, not executed pass results.

## Security and privacy

- Authenticate intake and enforce field limits, anti-spam controls, and HTTPS.
- Restrict enrichment to authorized data and minimize personally identifiable information sent to AI or Slack.
- Use consent/legitimate-basis checks and unsubscribe/suppression handling where required.
- Keep OAuth tokens, SMTP secrets, and API keys in the n8n credential manager.
- Set retention rules for Sheets and n8n execution logs, including deleted/withdrawn lead records.
- Keep CRM routing, scoring, and sales assignment auditable and human-reviewable.

## Files

- [workflow.json](workflow.json) — original n8n export, unchanged by this README update.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — workflow illustration.

**Documentation-only change:** No live outreach, credentials, workflow nodes, or external CRM records are modified.
