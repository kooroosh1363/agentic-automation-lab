# AI Ticket Triage with Controlled Automation

![Level](https://img.shields.io/badge/Level-Advanced-6F42C1)
![Status](https://img.shields.io/badge/Status-Production--oriented%20Reference-0B7285)
![Workflow](https://img.shields.io/badge/n8n-Importable-EA4B71)
![Runtime](https://img.shields.io/badge/Node.js-20%2B-2F9E44)

An n8n reference implementation for authenticated support-ticket intake, strict AI classification, deterministic risk routing, bounded automatic replies, exact-draft human approval, durable manual review, and tamper-evident audit receipts.

**Core design principle:** the model may recommend a classification and draft text; it never receives authority to decide whether a customer-facing action is safe. Deterministic policy and, for sensitive cases, an explicit human approval gate control delivery.

> **Deployment status:** production-oriented reference implementation, not a turnkey production service. Read [Production-readiness boundary](#production-readiness-boundary) before connecting real customer traffic.

## Contents

- [Problem and design goals](#problem-and-design-goals)
- [Architecture and decision flow](#architecture-and-decision-flow)
- [Routing policy](#routing-policy)
- [Approval and delivery guarantees](#approval-and-delivery-guarantees)
- [Trust boundaries and failure behavior](#trust-boundaries-and-failure-behavior)
- [Repository structure](#repository-structure)
- [Requirements and local verification](#requirements-and-local-verification)
- [Configuration](#configuration)
- [Run the local reference services](#run-the-local-reference-services)
- [Import and configure n8n](#import-and-configure-n8n)
- [Exercise the webhook](#exercise-the-webhook)
- [Operations and troubleshooting](#operations-and-troubleshooting)
- [Security and privacy](#security-and-privacy)
- [Engineering evidence](#engineering-evidence)
- [Production-readiness boundary](#production-readiness-boundary)

## Problem and design goals

Ticket automation can reduce response time, but fluent model output is not evidence that an action is safe. A robust workflow must account for malformed model output, prompt injection, duplicate delivery, unavailable providers, sensitive categories, approval expiry, and audit failure.

This implementation makes four outcomes explicit:

1. **Reject** unauthenticated or invalid intake before invoking the classifier.
2. **Escalate** uncertain, malformed, and provider-failed classifications to a persisted manual queue.
3. **Automate narrowly** using a bounded, versioned template for eligible low-risk tickets.
4. **Require approval** for sensitive cases, binding approval to the exact draft rather than to a ticket in general.

The project favors safe abstention over maximizing the percentage of tickets handled automatically.

## Architecture and decision flow

```mermaid
flowchart TD
    A[Authenticated webhook] --> B[Validate and redact]
    B --> C[Strict AI classification]
    C --> D{Deterministic policy}
    D -->|Invalid or uncertain| E[Persist manual queue]
    D -->|Eligible low risk| F[Safe fixed template]
    D -->|Sensitive| G[Create exact draft]
    G --> H[Hash and sign approval request]
    H --> I[Human decision]
    I --> J{Valid, unexpired, exact-draft receipt?}
    J -->|No / rejected / expired| K[Persist no-send state]
    J -->|Approved| L[Authenticated ticket delivery]
    F --> L
    E --> M[Review notification]
    K --> M
    L --> N[Audit delivery result]
```

The main workflow is generated from version-controlled policy code. The companion error workflow handles unhandled failures. Local Node.js adapters demonstrate the ticket API and append-only audit contracts without third-party runtime dependencies.

### Processing lifecycle

| Stage | Responsibility | Required invariant |
|---|---|---|
| Intake | Authenticate, validate, bound, and normalize the event | Invalid requests never reach the model |
| Minimization | Redact common email, phone, and payment-number patterns | Model receives minimized ticket fields |
| Classification | Request a strict structured classification | Invalid output fails closed |
| Policy | Apply deterministic risk overrides | Model labels cannot override sensitive policy |
| Manual review | Persist uncertain or failed cases | State is stored before notification |
| Safe reply | Select a fixed, versioned template | No free-form model answer is auto-sent |
| Approval | Bind reviewer decision to exact draft, execution, and expiry | Any draft change invalidates approval |
| Delivery | Authenticate and use an action-specific idempotency key | No false success on failed or duplicate actions |
| Audit | Persist decision and delivery receipts | Protected actions do not proceed after audit failure |

## Routing policy

The classifier must return all four fields with the exact allowed values:

```json
{
  "priority": "critical | high | normal | low",
  "category": "billing | technical | account | cancellation | security | other",
  "sentiment": "positive | neutral | negative",
  "confidence": 0.0
}
```

Every enum and the confidence range must validate. Confidence must be numeric and within `0..1`. Missing fields, malformed JSON, unexpected values, and provider errors do not receive a permissive default.

| Condition | Route | Customer-facing action |
|---|---|---|
| Invalid intake or failed authentication | `REJECTED_INTAKE` | None |
| Provider error, malformed schema, invalid enum, or confidence below threshold | `MANUAL_REVIEW` | None; persist for a human |
| Billing, account, cancellation, security, high/critical priority, negative sentiment, or sensitive keyword | `APPROVAL_REQUIRED` | Draft only; wait for exact-draft approval |
| Valid high-confidence technical/other ticket without deterministic risk signals | `AUTO_TEMPLATE` | Send bounded template; keep ticket open |

`TRIAGE_CONFIDENCE_THRESHOLD=0.70` is an initial operating setting, **not a calibrated probability claim**. Calibrate it against a representative labeled dataset and monitor per-class precision/recall, unsafe-auto-action rate, escalation volume, latency, and cost.

The automatic response path deliberately does not use generated factual text. Its templates acknowledge receipt and request non-sensitive diagnostic details; they do not claim a refund, account operation, fix, or deadline has been completed.

## Approval and delivery guarantees

Sensitive cases create a cautious draft that avoids promising refunds, security outcomes, deadlines, or completed actions. Before approval is requested, the workflow canonicalizes the ticket ID, recipient, subject, and body and computes a SHA-256 hash. An HMAC-SHA256 callback token binds the execution, ticket, draft hash, and expiry.

The callback must satisfy all of the following:

- decision is exactly `approved` or `rejected`;
- callback token matches the expected execution, ticket, draft hash, and expiry;
- submitted hash matches the canonical draft using a timing-safe comparison;
- reviewer field is non-empty;
- approval has not expired.

The decision receipt is persisted before the approval branch is evaluated. Rejected, malformed, mismatched, and expired callbacks enter a no-send path. See the [approval callback contract](docs/approval-contract.md).

**Identity limitation:** the reference flow checks that a reviewer value is present, but that value is not independently authenticated. HMAC proves callback integrity, not the identity of the human who typed the reviewer field. A live deployment must use SSO or a verified Slack interactive action and derive identity from the trusted provider payload.

Delivery uses authenticated ticket API calls, non-empty reply validation, bounded retries/timeouts, and action-specific idempotency keys. The local adapter demonstrates replay and conflict behavior; it is not a full help-desk platform.

## Trust boundaries and failure behavior

| Boundary / risk | Reference control | Failure behavior |
|---|---|---|
| Webhook caller | Shared-secret header, required fields, bounded values, ID/email validation | Reject before model invocation |
| Model input | Common-pattern PII redaction; ticket marked as untrusted data | Send minimized fields |
| Model output | Full enum and confidence validation | Manual queue |
| Risk decision | Deterministic category, keyword, priority, and sentiment rules | Sensitive approval route |
| Provider outage | Connected error outputs for classification and drafting | Persist manual queue |
| Automatic reply | Versioned bounded template | Keep ticket open; no invented resolution |
| Human authority | SHA-256 draft hash, HMAC callback, reviewer field, expiry | No-send on any failed check |
| Ticket API | Bearer token, timeout, retry, idempotency | No false success |
| Audit sink | Authenticated append-only hash chain | Protected step does not continue |
| Global workflow failure | Redacted durable receipt before Slack alert | Inspectable incident record |

The project does not treat an HTTP `202` intake acknowledgement as proof that the ticket was successfully processed. The durable ticket state and audit receipt are the processing record.

## Repository structure

```text
49-ai-ticket-triage/
├── docs/
│   ├── approval-contract.md
│   ├── engineering-evidence.md
│   ├── import-checklist.md
│   ├── threat-model.md
│   └── ticket-api-contract.md
├── examples/
│   ├── sample-input.json
│   └── sample-output.json
├── scripts/
│   ├── audit-server.mjs
│   ├── build-workflows.mjs
│   └── ticket-server.mjs
├── src/
│   └── policy.mjs
├── tests/
│   ├── policy.test.mjs
│   ├── ticket-server.test.mjs
│   ├── test-cases.json
│   └── validate-workflows.mjs
├── workflows/
│   ├── ai-ticket-triage.json
│   └── triage-error-handler.json
├── .env.example
├── package.json
└── README.md
```

## Requirements and local verification

- Node.js 20 or later
- npm (bundled with Node.js)
- No third-party runtime npm dependencies

Run from the project directory:

```bash
npm test
```

The test command regenerates both workflow JSON files, validates their graph structure and Code-node syntax, then runs the Node test suite. CI runs the same checks and fails if generated workflow files drift from their source.

Coverage includes:

- webhook authentication, bounded input validation, and PII minimization;
- malformed JSON, invalid enums, and low-confidence fallback;
- deterministic override of a prompt-injected low-risk label;
- safe-template eligibility;
- exact-draft hash, HMAC token, reviewer, and expiry validation;
- rejected/no-send graph isolation and provider-failure outputs;
- audit authentication and hash-chain linkage;
- ticket API authentication, non-empty replies, idempotent replay, and conflict detection.

These checks validate the reference implementation and workflow graph. They do not measure real-world model classification accuracy or prove the security of an unconfigured deployment.

## Configuration

Copy `.env.example` to `.env` and replace every placeholder. Never commit the resulting file.

| Variable | Purpose | Guidance |
|---|---|---|
| `OPENAI_API_URL` | OpenAI-compatible chat completions endpoint | Use the endpoint supported by your provider |
| `OPENAI_API_KEY` | Model provider credential | Keep server-side; rotate independently |
| `OPENAI_MODEL` | Classifier/draft model name | Confirm availability with provider |
| `TICKET_WEBHOOK_SECRET` | Intake authentication | Random secret, at least 32 characters |
| `TRIAGE_CONFIDENCE_THRESHOLD` | Minimum accepted confidence | Initial default 0.70; calibrate before rollout |
| `APPROVAL_SIGNING_SECRET` | Approval callback HMAC | Independent random secret, at least 32 characters |
| `APPROVAL_TTL_HOURS` | Approval wait expiry | Default 4 hours |
| `NODE_FUNCTION_ALLOW_BUILTIN` | Built-in module allowlist for n8n Code nodes | Must allow `crypto` |
| `SLACK_WEBHOOK_URL` | Restricted reviewer notification | Use a private, access-controlled channel |
| `TICKET_API_URL`, `TICKET_API_TOKEN` | Ticket adapter endpoint and credential | Replace local adapter for a real help desk |
| `TICKET_API_HOST`, `TICKET_API_PORT`, `TICKET_EVENT_LOG_PATH` | Local ticket adapter binding and storage | Keep local service on a trusted network |
| `AUDIT_SINK_URL`, `AUDIT_SINK_TOKEN` | Audit endpoint and authentication | Use a separate random token |
| `AUDIT_SINK_HOST`, `AUDIT_SINK_PORT`, `AUDIT_LOG_PATH` | Local audit service binding and storage | Protect logs and backups |

Use separate random values for webhook, approval, ticket API, and audit secrets. Do not reuse provider credentials as application secrets.

## Run the local reference services

Start the audit sink and ticket adapter in separate terminals. Load the environment in each terminal before starting the process.

```bash
# Terminal 1
set -a && source .env && set +a
npm run audit:start

# Terminal 2
set -a && source .env && set +a
npm run ticket:start
```

Check service health:

```bash
curl http://127.0.0.1:8788/health
curl http://127.0.0.1:8789/health
```

These adapters use Node.js built-ins and local append-only files. They are reproducible reference services, not substitutes for a production database, ticketing platform, backup system, or operational monitoring.

## Import and configure n8n

1. Copy `.env.example` to `.env` and replace all placeholder values.
2. Run `npm test` with Node.js 20 or later.
3. Start the local audit and ticket services, or configure equivalent protected adapters.
4. Import and activate `workflows/triage-error-handler.json`.
5. Import `workflows/ai-ticket-triage.json`.
6. In the main workflow settings, select **49-Triage-Error-Handler** as the error workflow. n8n assigns workflow IDs during import; the portable export intentionally does not invent an ID.
7. Expose the required environment variables to n8n and allow the built-in `crypto` module.
8. Restrict the Slack review webhook to an authorized private channel.
9. Exercise rejected intake, manual review, safe-template, and approval routes before connecting customer traffic.

See the detailed [n8n import checklist](docs/import-checklist.md). Do not consider the workflow operational until the error workflow is linked and an intentional failure produces both an audit receipt and the configured alert.

## Exercise the webhook

Replace the host and secret with your deployment values:

```bash
curl -X POST https://YOUR_N8N/webhook/ai-ticket-v2 \
  -H "Content-Type: application/json" \
  -H "X-Triage-Secret: $TICKET_WEBHOOK_SECRET" \
  --data @examples/sample-input.json
```

The webhook acknowledges accepted transport with HTTP `202`. This is not a completion response: inspect the durable ticket state and audit receipt to determine the processing outcome.

## Operations and troubleshooting

| Symptom | Check | Safe response |
|---|---|---|
| Webhook returns unauthorized/rejected | Header name, secret exposure to n8n, required input fields | Correct configuration; do not bypass authentication |
| Ticket enters manual review | Provider availability, classifier schema, confidence, deterministic policy | Review the persisted reason; do not force an automatic send |
| Approval expires or is rejected | Expiry, exact draft hash, callback token, reviewer integration | Generate a new review through the workflow; never reuse an old token |
| Ticket API call fails | Adapter health, bearer token, endpoint, timeout, idempotency conflict | Reconcile ticket state before retrying manually |
| Audit write fails | Sink health, token, storage permissions, disk capacity | Keep protected action blocked until audit is healthy |
| Slack alert is missing | Webhook validity, channel permissions, error workflow linkage | Inspect durable audit/error receipt first |

For incidents, preserve the ticket ID, execution ID, state, policy version, and audit receipt. Avoid copying raw customer messages, secrets, or callback tokens into issue reports.

## Security and privacy

- Keep webhook, approval, ticket, audit, and provider secrets independent.
- Never commit `.env`, audit logs, ticket data, or n8n credentials.
- Expose local services only on a trusted internal network; use TLS and reverse-proxy rate/request-size limits in a deployment.
- Treat Slack resume URLs and callback tokens as short-lived secrets.
- The redactor covers common patterns, not every possible identifier. Apply organization-specific DLP before live traffic.
- n8n execution storage may contain customer data. Configure retention, encryption, access control, and backups.
- Restrict reviewer-channel membership and use verified reviewer identity for live approvals.
- Review [the threat model](docs/threat-model.md) before deployment.

## Engineering evidence

- [Business problem, architecture, data flow, test cases, failure behavior, security, trade-offs, and production-readiness evidence](docs/engineering-evidence.md)
- [Approval callback contract](docs/approval-contract.md)
- [Threat model](docs/threat-model.md)
- [Import checklist](docs/import-checklist.md)
- [Ticket API contract](docs/ticket-api-contract.md)
- [Sample input](examples/sample-input.json) and [sample output](examples/sample-output.json)
- [Machine-readable test and failure scenarios](tests/test-cases.json)

## Production-readiness boundary

This repository is a **production-oriented reference implementation**, not a turnkey production system. Before live rollout, complete and verify at least the following:

- build a versioned organization-specific labeled evaluation dataset and calibrate confidence thresholds;
- authenticate reviewer identity through SSO or verified Slack interactive actions;
- replace the local ticket adapter with a real integration backed by durable database constraints and delivery receipts;
- deploy protected audit storage, remote write-once backups, and independent chain verification;
- implement organization-specific DLP, retention, tenant isolation, and authorization;
- add provider rate-limit, cost, latency, and response-quality monitoring;
- test imports against the exact n8n version and deployment configuration;
- validate backup restoration, incident response, and manual-review staffing.

No model accuracy, regulatory certification, production uptime, or successful live deployment is claimed by this repository.

## License

This project is proprietary and intended for internal use or authorized clients. © 2026.
