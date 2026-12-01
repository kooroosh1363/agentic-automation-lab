# Exercise 3: AI Support System — Smart Ticket Routing

![Level](https://img.shields.io/badge/Level-Foundation-6C757D)
![Platform](https://img.shields.io/badge/Platform-n8n-FF6D5A)
![Status](https://img.shields.io/badge/Status-Educational_Reference-6C757D)

> **Implementation boundary:** This is an educational n8n workflow, not a production-ready ticketing service. This README describes the exported workflow and its limitations; it does not claim that the workflow has been deployed or successfully executed.

## Overview

The workflow accepts a support-ticket POST request, asks an OpenAI node (configured with model ID GPT-4) to classify the ticket, routes urgent tickets to Slack and non-urgent tickets to an email acknowledgment, appends the ticket to Google Sheets, and returns a webhook response.

Its central idea is to use an AI-generated priority label to select a notification path while retaining a shared ticket record.

**Important routing behavior:** Only the urgent branch reaches Slack. Both normal and low priorities use the non-urgent email branch. The current workflow does not send the customer-confirmation email on the urgent path.

## Workflow at a glance

![Workflow diagram](screenshots/workflow-diagram.png)

```mermaid
flowchart TD
    A[POST /support-ticket] --> B[AI Ticket Analysis]
    B --> C{Priority is urgent?}
    C -->|Yes| D[Slack Alert]
    C -->|No: normal or low| E[Send Email Response]
    D --> F[Save to Google Sheets]
    E --> F
    F --> G[Respond to Webhook]
```

### Node responsibilities

| Node | Current behavior |
|---|---|
| Webhook | Receives a POST request at support-ticket and uses a response node. |
| AI Ticket Analysis | Requests JSON with category and priority; configured for model ID GPT-4 and temperature 0.3. |
| Check Priority | Parses the model response and checks whether priority equals urgent. |
| Slack Alert | Sends the urgent branch to #urgent-support. |
| Send Email Response | Sends an acknowledgment to the customer on the non-urgent branch. |
| Save to Database | Both notification branches converge on a Google Sheets insert into the Tickets tab. |
| Respond to Webhook | Attempts to return a JSON success response after the Sheets step. |

## Request contract

The exported workflow expressions refer to these fields:

| Field | Synthetic example | Purpose |
|---|---|---|
| ticket_id | DEMO-0001 | Ticket identifier and record correlation |
| customer_name | Example Customer | Notification context |
| customer_email | test@example.com | Email recipient |
| message | My demo order page returns an error. | AI classification and ticket record |

Example payload for a controlled test:

```json
{
  "ticket_id": "DEMO-0001",
  "customer_name": "Example Customer",
  "customer_email": "test@example.com",
  "message": "My demo order page returns an error."
}
```

Send it to the Test URL copied from your own n8n editor:

```bash
curl --request POST "$N8N_TEST_WEBHOOK_URL" \
  --header "Content-Type: application/json" \
  --data '{"ticket_id":"DEMO-0001","customer_name":"Example Customer","customer_email":"test@example.com","message":"My demo order page returns an error."}'
```

Set N8N_TEST_WEBHOOK_URL in your shell first. Do not publish a live webhook URL.

### Input-shape caveat

The current expressions refer to fields directly on the Webhook node's JSON item. Depending on the n8n Webhook node/version, incoming request fields may instead be nested under body. Inspect the actual Webhook execution output and normalize the payload or update downstream expressions consistently before testing the full flow. The example request is illustrative, not a guarantee that the current export will run without adjustment.

## AI classification contract

The prompt asks the model to return:

```json
{
  "category": "technical | billing | general",
  "priority": "urgent | normal | low"
}
```

These are prompt instructions, not an enforced schema in the exported workflow. The downstream priority check assumes valid JSON at the configured response path. A changed provider response shape, malformed JSON, missing field, or unexpected priority can cause a runtime error or an unintended route.

Do not treat an AI classification as a verified fact or as authorization to perform a consequential action. For real customer traffic, uncertain or malformed classifications should fail closed into a manual-review path.

## Google Sheets record

Create a spreadsheet tab named exactly Tickets and configure the headers expected by the existing insert mapping:

| Column | Value |
|---|---|
| ticket_id | Incoming ticket identifier |
| customer_name | Incoming customer name |
| customer_email | Incoming customer email |
| message | Incoming support message |
| category | Parsed AI category |
| priority | Parsed AI priority |
| status | Literal Open |
| created_at | n8n expression $now.toISO() |

The sheet is a simple append destination in this reference workflow. The export does not establish a unique constraint or duplicate-ticket protection.

## Credentials and setup

### Requirements

- A compatible n8n instance.
- OpenAI credentials and access to the configured model.
- Slack credentials and access to the intended alert channel.
- SMTP credentials and an authorized sender address.
- Google Sheets credentials and a spreadsheet with a Tickets tab.
- A private test environment with synthetic ticket data.

### Import and configure

1. Import workflow.json into n8n.
2. Confirm that the seven expected nodes and both priority branches are present.
3. Attach the OpenAI credential and inspect the actual model output structure.
4. Configure Slack and confirm that #urgent-support is the intended destination.
5. Configure SMTP and replace the placeholder sender address with an authorized address.
6. Replace YOUR_GOOGLE_SHEET_ID, configure Google Sheets access, and verify the eight-column mapping.
7. Inspect the Webhook output and resolve any top-level-versus-body field mismatch.
8. Test the AI parser with valid, malformed, missing, and unexpected output values.
9. Exercise both routing branches and verify the Sheets insert and webhook response.
10. Complete negative and failure-path tests before considering activation.

**SLA wording:** The current non-urgent email promises a response within 24 hours. Change this wording unless the support team can consistently meet that commitment; the workflow contains no SLA timer or enforcement.

## Verification plan

The following are manual acceptance tests, not evidence of tests already performed.

| Scenario | Expected check |
|---|---|
| Synthetic urgent ticket | Slack branch runs; email branch does not. |
| Synthetic normal ticket | Email branch runs; Slack branch does not. |
| Synthetic low-priority ticket | Email branch runs; Slack branch does not. |
| Valid classification | Category and priority map to the expected sheet columns. |
| Missing or malformed AI JSON | Must not silently become a safe classification; current export has no dedicated fallback. |
| Unexpected priority value | Confirm behavior explicitly; current routing only tests equality with urgent. |
| Webhook body nesting | Confirm every downstream expression resolves the intended input field. |
| Sheets permission/API failure | Confirm the workflow does not return a misleading success response. |
| Slack or SMTP failure | Inspect execution failure and ensure the ticket can still be recovered. |
| Duplicate ticket_id | Confirm current append behavior and define a deduplication policy before live use. |
| Long or hostile message | Check request limits and ensure message content cannot override workflow instructions. |

### Manual acceptance checklist

- [ ] Webhook receives a synthetic request and all four input fields resolve correctly.
- [ ] OpenAI output is present at the exact path consumed by the parser.
- [ ] Urgent priority reaches Slack only.
- [ ] Normal and low priorities reach the email node only.
- [ ] Both branches attempt one Google Sheets insert with the expected columns.
- [ ] Webhook response contains the intended ticket ID, category, and priority.
- [ ] Malformed model output and provider failures are tested.
- [ ] Duplicate tickets and downstream service failures are evaluated.
- [ ] No real customer data or public endpoint is used during initial validation.

## Known limitations and risk assessment

1. **No webhook authentication or abuse controls.** The exported Webhook node does not configure authentication, rate limiting, request-size limits, or spam protection.
2. **Input mapping may be version-dependent.** Expressions use top-level Webhook fields, while n8n may expose request data under body.
3. **Fragile model parsing.** The parser assumes a particular output shape and valid JSON.
4. **No enforced classification schema.** Prompt text does not constrain the model to the listed categories and priorities.
5. **No safe fallback or human-review route.** Malformed, uncertain, or provider-failed classifications do not have a dedicated controlled path.
6. **Asymmetric customer communication.** Urgent tickets alert Slack but do not traverse the email node.
7. **Unenforced 24-hour promise.** The email wording is not backed by SLA tracking.
8. **No idempotency or deduplication.** Replayed requests may create repeated rows and notifications.
9. **Limited failure recovery.** The export has no dedicated retry, dead-letter, or error workflow.
10. **Sensitive-data exposure.** Ticket content and email addresses pass through OpenAI, Slack, SMTP, and Google Sheets. Each service needs appropriate access, retention, and data-processing review.
11. **Webhook response depends on downstream execution.** A Sheets failure may prevent the intended response from being returned.

## Security and privacy guidance

- Use synthetic data until the complete data flow and provider policies have been reviewed.
- Keep API keys, OAuth tokens, SMTP passwords, and webhook secrets out of Git.
- Restrict webhook access with authentication, TLS, rate limits, and request-size limits before public exposure.
- Apply least-privilege permissions to Slack and Google Sheets.
- Minimize personal data sent to the model and downstream notification services.
- Configure execution-log retention and access controls in n8n.
- Treat ticket messages as untrusted input; do not allow message text to change system or routing instructions.
- Review applicable privacy, retention, and vendor requirements before processing real customer tickets.

## Recommended evolution path

A sensible hardening sequence is:

1. Normalize and validate the webhook payload at intake.
2. Add authentication, rate limiting, and request-size limits.
3. Enforce a strict output schema and handle parse/provider errors explicitly.
4. Route low-confidence, malformed, and sensitive tickets to human review.
5. Add stable ticket IDs, idempotency, and duplicate detection.
6. Add retry policies, explicit error responses, and operational alerts.
7. Replace the append-only sheet pattern with a durable ticket store when concurrency and scale require it.
8. Track notification delivery and response-time objectives rather than relying on email wording.
9. Add audit events, monitoring, retention controls, and a labeled evaluation set for classification quality.

## Repository files

- [workflow.json](workflow.json) — existing n8n workflow definition; not modified by this documentation update.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — workflow illustration.

## Design summary

This project demonstrates a foundational AI-assisted routing pattern: classify an incoming support request, branch on priority, notify the appropriate destination, record the ticket, and respond to the caller.

Its value is as a transparent learning example. Before production use, the highest-priority improvements are **validated inputs, schema-safe classification, fail-closed human review, idempotency, and explicit error handling**.

## License

This project is proprietary and intended for internal use or authorized clients. © 2026.
