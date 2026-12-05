# Enterprise Automation Platform — Capstone

![Level](https://img.shields.io/badge/Level-Capstone-D97706)
![n8n](https://img.shields.io/badge/n8n-2.4.6-FF6D5A)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Docker%20Compose-2496ED)
![Status](https://img.shields.io/badge/Status-Reference%20Architecture-64748B)

**Project 50** is the capstone of the n8n Enterprise practice series. It brings together workflow orchestration, AI-assisted triage, data validation, PostgreSQL persistence, dead-letter handling, human approval, error notification, and infrastructure monitoring.

The repository is an educational, production-oriented reference architecture. It is **not a production-ready service or a security-hardened deployment**. The current workflow exports contain deployment placeholders and important controls that must be completed before any public or customer-facing use.

## Contents

- [What this project demonstrates](#what-this-project-demonstrates)
- [Architecture](#architecture)
- [Workflow responsibilities](#workflow-responsibilities)
- [Request lifecycle and data contract](#request-lifecycle-and-data-contract)
- [Decision and failure behavior](#decision-and-failure-behavior)
- [Repository layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Configure and start infrastructure](#configure-and-start-infrastructure)
- [Import and connect workflows](#import-and-connect-workflows)
- [Send a test request](#send-a-test-request)
- [Observability](#observability)
- [Test scenarios](#test-scenarios)
- [Security review — read before exposure](#security-review--read-before-exposure)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Engineering evidence](#engineering-evidence)
- [Learning outcomes](#learning-outcomes)

## What this project demonstrates

The capstone explores how to decompose a multi-stage automation into bounded workflows with explicit contracts:

- **Orchestration:** a parent workflow coordinates child workflows and aggregates their outputs.
- **AI-assisted triage:** a model proposes priority/category/confidence fields; downstream logic applies a confidence gate.
- **Data quality:** records are validated before persistence; invalid records are routed to a dead-letter queue (DLQ).
- **Human-in-the-loop:** sensitive fulfillment waits for a decision rather than taking the routine automatic path.
- **Persistence:** PostgreSQL stores accepted requests and invalid-record evidence.
- **Operations:** a shared error workflow sends notifications, while Prometheus and Grafana provide a monitoring foundation.

The design goal is not to automate every request. It is to make the stage boundaries, decisions, and failure cases visible and reviewable.

## Architecture

```mermaid
flowchart TD
    A[Platform Webhook] --> B[Prepare Request / requestId]
    B --> C[Child 1: Intake and AI Triage]
    C --> D{Confidence >= 0.70?}
    D -->|No| R[Aggregate low-confidence result]
    D -->|Yes| E[Child 2: ETL and Warehouse]
    E --> F{Record valid?}
    F -->|No| G[Dead-letter queue]
    F -->|Yes| H[PostgreSQL warehouse upsert]
    G --> I[Child 3: Fulfillment]
    H --> I
    I --> J{Sensitive?}
    J -->|Yes| K[Wait for approval callback]
    J -->|No| L[Automatic fulfillment path]
    K --> M{Approved and token matches?}
    M -->|Yes| N[Approved fulfillment path]
    M -->|No| O[Rejected path]
    L --> P[Aggregate report]
    N --> P
    O --> P
    R --> P
    C -. error .-> Q[Global Error Handler]
    E -. error .-> Q
    I -. error .-> Q
    Q --> S[Slack notification]
```

<text-placeholder/>

### Infrastructure topology

```text
Docker Compose network: platform_net
├── n8n          :5678   workflow runtime and webhook
├── PostgreSQL   :5432   n8n database + initialized warehouse schema
├── Prometheus   :9090   scrapes n8n /metrics
└── Grafana      :3000   provisioned Prometheus datasource/dashboard
```

The Compose file defines PostgreSQL, n8n, Prometheus, and Grafana. Redis is mentioned in an earlier engineering-evidence narrative but is **not currently included in the Compose stack**.

## Workflow responsibilities

| Workflow export | Responsibility | Important boundary |
|---|---|---|
| `master-orchestrator.json` | Receives the request, assigns `requestId`, calls child workflows, aggregates output | Owns stage order and correlation |
| `sub-intake-ai-triage.json` | Calls the configured chat-completions endpoint and parses triage fields | Model output is untrusted input |
| `sub-etl-warehouse.json` | Validates required fields/email, writes valid records, routes invalid records to DLQ | Validation is intentionally minimal |
| `sub-fulfillment.json` | Routes sensitive requests through a Wait node and approval check | Current token check is a demo control, not reviewer identity authentication |
| `global-error-handler.json` | Formats execution failure context and sends a Slack notification | Notification is not a durable incident-management system |

### Parent/child execution

The parent uses n8n's **Execute Workflow** nodes with `waitForSubWorkflow: true`. Child workflows begin with an **Execute Workflow Trigger**. This makes the example synchronous: the parent waits for a child result before continuing.

This is easy to understand and inspect, but it couples the parent to child availability and latency. It is not a queue-based, independently scalable architecture.

## Request lifecycle and data contract

The webhook accepts a JSON request with these fields:

| Field | Required by example | Description |
|---|---|---|
| `request_id` | No | Caller-supplied correlation/idempotency candidate; generated when omitted |
| `channel` | No | Intake channel; defaults to `web` |
| `subject` | No | Short request subject |
| `message` | No | Request body used by the triage workflow |
| `customer_email` | Needed for warehouse validation | Customer contact email |

Example:

```json
{
  "request_id": "REQ-500",
  "channel": "web",
  "subject": "Enterprise onboarding",
  "message": "We need to onboard 200 employees next week.",
  "customer_email": "hr@company.com"
}
```

The parent normalizes these into camelCase fields and creates a `requestId`. Child workflows append results to a `stages` array where available. The final report includes the correlation ID, report timestamp, stage summaries, and a platform status.

**Important:** a correlation ID is not, by itself, an idempotency guarantee. The current sample scenarios describe duplicate-request behavior as a target; the repository does not yet demonstrate a complete end-to-end idempotency mechanism across every side effect.

## Decision and failure behavior

| Condition | Intended outcome | What the reference currently demonstrates |
|---|---|---|
| Triage confidence below `0.70` | Stop downstream stages and report escalation | Parent confidence gate |
| Invalid email or missing request ID at ETL | Do not write to warehouse; route record to DLQ | Basic field validation and DLQ branch |
| Sensitive request | Pause for explicit approval | n8n Wait node and approval-token comparison |
| Approval absent, false, or token mismatch | Do not take approved fulfillment branch | Boolean/token gate |
| Child workflow error | Notify operations | Shared Error Trigger workflow |
| Duplicate request | Avoid duplicate side effects | Listed as a test scenario; full idempotency is not yet proven |

Business outcomes such as a rejected approval should remain distinct from technical failures. A retry should not blindly repeat an external fulfillment action.

## Repository layout

```text
50-enterprise-automation-platform/
├── docs/
│   └── engineering-evidence.md
├── examples/
│   ├── sample-input.json
│   └── sample-output.json
├── infrastructure/
│   ├── docker-compose.yml
│   ├── postgres/init.sql
│   ├── prometheus/prometheus.yml
│   └── grafana/provisioning/
├── screenshots/
│   └── workflow-overview.png
├── tests/
│   └── test-cases.json
├── workflows/
│   ├── master-orchestrator.json
│   ├── sub-intake-ai-triage.json
│   ├── sub-etl-warehouse.json
│   ├── sub-fulfillment.json
│   └── global-error-handler.json
├── .env.example
├── .gitignore
└── README.md
```

## Prerequisites

- Docker Engine and Docker Compose plugin compatible with the Compose file.
- An n8n-compatible environment. The Compose default pins n8n to `2.4.6`; verify compatibility before changing it.
- An OpenAI-compatible chat-completions endpoint and API key.
- A Slack incoming webhook for error notifications.
- A fulfillment/action API endpoint if you intend to exercise the external action path.

## Configure and start infrastructure

### 1. Create the environment file

Run from the project directory:

```bash
cp .env.example .env
```

Replace every `CHANGE_ME` value. At minimum configure:

| Variable | Used by | Notes |
|---|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | PostgreSQL and n8n | Use a unique strong database password |
| `N8N_ENCRYPTION_KEY` | n8n | Set a persistent, high-entropy key and protect backups |
| `N8N_VERSION` | Compose | Defaults to `2.4.6`; pin a version you have tested |
| `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD` | Grafana | Replace the example credentials |
| `OPENAI_API_URL`, `OPENAI_API_KEY` | AI triage | Keep the key server-side |
| `ACTION_API_URL`, `APPROVAL_TOKEN` | Fulfillment example | Demo integration settings; see security limitations |
| `SLACK_WEBHOOK_URL` | Error notification | Treat the URL as a secret |

Do not commit `.env` or paste real credentials into issues, screenshots, or workflow exports.

### 2. Validate and launch

From the project directory:

```bash
docker compose --env-file .env -f infrastructure/docker-compose.yml config
docker compose --env-file .env -f infrastructure/docker-compose.yml up -d
docker compose --env-file .env -f infrastructure/docker-compose.yml ps
```

The explicit `--env-file` avoids ambiguity about Compose's environment-file lookup when the Compose file lives in a subdirectory.

### 3. Open local services

- n8n: http://localhost:5678
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000

These ports are published on the host by the current Compose file. Do not expose them directly to the public internet.

## Import and connect workflows

Import the five JSON files from `workflows/` into n8n.

1. Import all child workflows and the global error handler.
2. Copy the workflow IDs assigned by your n8n instance.
3. In `master-orchestrator.json`, replace:
   - `SUB_INTAKE_AI_TRIAGE_ID`
   - `SUB_ETL_WAREHOUSE_ID`
   - `SUB_FULFILLMENT_ID`
4. In the parent and child workflow settings, configure the error workflow reference where supported by the imported workflow.
5. Configure the PostgreSQL credential on the ETL database nodes.
6. Confirm the n8n process can access the required environment variables used by Code/HTTP nodes.
7. Configure the external fulfillment endpoint and approval callback URL for a controlled test environment.
8. Test every branch with non-production data before activating the public webhook.

Workflow IDs are generated by the n8n instance; placeholders in exported JSON must not be treated as real IDs. Credential objects are also instance-specific and must be configured locally.

## Send a test request

After importing and activating the parent workflow in a **private test environment**, send:

```bash
curl -X POST http://localhost:5678/webhook/platform \
  -H "Content-Type: application/json" \
  --data '{
    "request_id": "REQ-500",
    "channel": "web",
    "subject": "Enterprise onboarding",
    "message": "We need to onboard 200 employees next week.",
    "customer_email": "hr@company.com"
  }'
```

The webhook path is `/webhook/platform` in the current export. The example currently does not implement a production-grade webhook authentication layer. Keep it local/private until authentication, rate limiting, payload limits, and authorization have been added.

Inspect the n8n execution and verify each child workflow's input/output. A successful webhook response alone does not prove that the entire business process completed correctly.

## Observability

- **n8n:** inspect workflow executions and node-level failures.
- **Prometheus:** the supplied configuration scrapes `n8n:5678/metrics` every 15 seconds.
- **Grafana:** provisioning files configure a Prometheus datasource and an overview dashboard.
- **Slack:** the global error workflow sends a notification for captured workflow errors.

Monitoring is not equivalent to a complete observability or incident-response program. The current project does not define service-level objectives, alert thresholds, log retention, distributed tracing, or a tested on-call process.

## Test scenarios

The file `tests/test-cases.json` is a **scenario catalogue**, not an executable automated test suite. It records these expected behaviors:

| ID | Scenario | Expected result |
|---|---|---|
| CAP-01 | Valid low-risk request | `COMPLETED` |
| CAP-02 | Triage confidence below 0.7 | `ESCALATED_LOW_CONFIDENCE` |
| CAP-03 | Invalid customer email | `DLQ` |
| CAP-04 | Sensitive request approved | `FULFILLED_APPROVED` |
| CAP-05 | Sensitive request rejected | `REJECTED` |
| CAP-06 | Fulfillment child fails after ETL | `PARTIAL_FAILURE_RETRYABLE` |
| CAP-07 | Replayed `request_id` | `NO_DUPLICATE_SIDE_EFFECT` |

Before calling these scenarios verified tests, implement an automated harness that provisions isolated dependencies, imports workflows, drives each branch, asserts persisted state and external side effects, and cleans up test data. In particular, prove CAP-06 and CAP-07 with failure injection and replay tests.

## Security review — read before exposure

The current files are a learning reference, not a hardened public service. Important gaps visible in the repository include:

- The platform webhook export does not show a production authentication/authorization gate.
- The approval path compares a shared token and an `approved` boolean; it does not independently authenticate reviewer identity, bind approval to a specific immutable action payload, or provide a full approval audit ledger.
- The AI triage prompt and parser are a demonstration. Add strict schema validation, deterministic risk overrides, prompt-injection handling, input/output limits, and safe fallback behavior before using model output to trigger actions.
- The sample ETL validation is limited (for example, an email regex is not comprehensive business validation).
- The warehouse schema uses a primary key on request ID, but end-to-end duplicate protection for external fulfillment is not established by that fact.
- The error workflow posts to Slack; it is not a durable, tamper-evident audit store.
- The Compose file publishes service ports and uses example defaults. Apply network segmentation, TLS/reverse proxy, secret management, least privilege, backups, and access controls before deployment.

Never use real customer data or connect a live fulfillment system until these gaps have been addressed and reviewed.

## Known limitations

- Synchronous parent/child execution couples stage latency and availability.
- There is no durable cross-stage state machine or general compensation workflow for partial completion.
- Retry policy, backoff, dead-letter replay tooling, and idempotent external delivery need further implementation.
- No Redis service is present in the supplied Compose stack, despite an older mention in the engineering-evidence document.
- The scenario JSON is not a test runner; no claim of passing automated end-to-end tests is made here.
- The monitoring stack is a foundation, not a configured production SLO/alerting solution.
- The sample timezone is set to `Asia/Tbilisi`; change it to the deployment's intended timezone.

## Troubleshooting

| Symptom | First checks |
|---|---|
| Compose cannot resolve variables | Confirm `.env` exists in the project root and use the explicit `--env-file .env` command |
| n8n cannot connect to PostgreSQL | Check container health, database variables, and Compose network |
| Child workflow does not execute | Replace workflow ID placeholders and confirm the child has an Execute Workflow Trigger |
| AI request fails | Check endpoint URL, API key, provider model compatibility, and n8n execution details |
| Record enters DLQ | Inspect validation output and `errorReason`; verify the required request ID and email |
| Approval does not resume | Verify the Wait node resume URL, callback reachability, and expected token header |
| Prometheus has no n8n target | Check n8n health, metrics setting, and the Prometheus target `n8n:5678` |
| Grafana dashboard is empty | Confirm datasource provisioning and Prometheus scrape status |

## Engineering evidence

- [Engineering evidence and interview defense notes](docs/engineering-evidence.md)
- [Sample input](examples/sample-input.json)
- [Sample output](examples/sample-output.json)
- [Test scenario catalogue](tests/test-cases.json)
- [Workflow exports](workflows/)
- [Docker Compose stack](infrastructure/docker-compose.yml)

## Learning outcomes

| Domain | Concepts demonstrated |
|---|---|
| Workflow fundamentals | Webhooks, Code, IF/Switch, Merge, HTTP |
| Orchestration | Parent/child workflows, execution correlation, stage aggregation |
| Data engineering | PostgreSQL, validation, ETL, dead-letter routing |
| Reliability | Error triggers, explicit business outcomes, partial-failure analysis |
| Infrastructure | Docker Compose, persistent volumes, service health checks |
| Observability | Prometheus metrics, Grafana provisioning, Slack notifications |
| AI integration | LLM-assisted classification and confidence gating |
| Human control | Approval pause/resume and explicit rejection path |
| Architecture | Service boundaries, data contracts, operational trade-offs |

## Series retrospective

Project 50 connects the ideas explored across Projects 1–49 into one architecture. The central lesson is that enterprise automation is not simply a chain of nodes: it requires explicit contracts, identity and authorization, durable state, idempotency, recovery design, observability, and operational ownership.

**Repository:** https://github.com/kooroosh1363/agentic-automation-lab  
**Project:** `50-enterprise-automation-platform`  
**License/usage:** follow the repository's top-level license and usage terms.
