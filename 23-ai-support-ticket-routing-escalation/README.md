# 23 — AI Support Ticket Routing & Escalation

![Level](https://img.shields.io/badge/Level-Advanced-6F42C1)
![Platform](https://img.shields.io/badge/Platform-n8n%20%7C%20PostgreSQL-orange)
![Workflow](https://img.shields.io/badge/Workflow-Inactive-lightgrey)

An n8n reference workflow for AI-assisted support-ticket triage. It receives a ticket through a webhook, asks an LLM to classify the issue, looks up the customer's service tier in PostgreSQL, and routes critical VIP tickets to Slack for escalation while creating Jira issues for both VIP and standard tickets.

> **Important:** This is a configurable learning/portfolio workflow, not a production-ready helpdesk integration. The exported workflow is inactive and contains placeholder credential references and a sample Slack channel. Review the security and implementation gaps in this guide before importing or enabling it. In particular, the current PostgreSQL query interpolates the incoming email directly into SQL and must be parameterized before production use.

## Business problem

Support teams need to prioritize tickets consistently without allowing every request to become an emergency. This example demonstrates a simple policy:

- AI extracts sentiment, urgency, category and a short summary.
- PostgreSQL enriches the ticket with the customer's tier.
- A deterministic routing rule identifies tickets that are both **critical** and **VIP**.
- Critical VIP tickets trigger a Slack escalation and a highest-priority Jira issue.
- All other tickets create a medium-priority Jira issue.

The LLM classifies the ticket; the routing decision is made by explicit workflow conditions. This makes the policy easier to inspect and change than asking the model to choose its own escalation path.

## Architecture

![Workflow Diagram](./screenshots/workflow-diagram.png)

```text
Support ticket (POST)
        |
        v
     Webhook
        |
        v
  OpenAI classification
        |
        v
 PostgreSQL customer-tier lookup
        |
        v
  Switch: urgency == critical
       AND tier == VIP?
       /             \
     Yes              No
      |                |
   Slack alert      (no Slack alert)
      |                |
      +------ Jira issue ------+
                 |
              Created
```

## Workflow components

| Node | Responsibility | Configuration to review |
| --- | --- | --- |
| Webhook | Receives `subject`, `message` and `email` via POST | Add authentication, validation and rate limiting |
| OpenAI | Extracts sentiment, urgency, category and summary | Configure credentials and validate the actual response shape |
| PostgreSQL | Looks up `client_tier` by customer email | Replace unsafe string interpolation with query parameters |
| Switch | Checks critical urgency AND VIP tier | Confirm strict string comparisons and fallback behavior |
| Slack | Sends the critical VIP alert | Replace sample channel and review whether `@here` is appropriate |
| Jira | Creates the support issue | Configure project, issue type, priority mapping and credentials |

## Routing policy

The current Switch node has two conditions combined with AND:

| AI urgency | Customer tier | Expected route |
| --- | --- | --- |
| critical | VIP | Slack escalation + Jira issue with Highest priority |
| critical | Standard | Jira issue with Medium priority |
| high | VIP | Jira issue with Medium priority |
| high | Standard | Jira issue with Medium priority |
| medium / low | VIP or Standard | Jira issue with Medium priority |

This is the policy encoded by the current workflow, not a universal support severity model. Many teams should also escalate high-urgency VIP tickets, security incidents, widespread outages or tickets breaching an SLA. Define those policies explicitly before adapting the workflow.

## AI classification contract

The system prompt asks the model to return one JSON object with exactly these fields:

```json
{
  "sentiment": "negative",
  "urgency": "critical",
  "category": "technical",
  "summary": "Customer cannot access the production service."
}
```

Allowed values in the current prompt:

| Field | Allowed values |
| --- | --- |
| `sentiment` | `positive`, `neutral`, `negative` |
| `urgency` | `critical`, `high`, `medium`, `low` |
| `category` | `technical`, `billing`, `feature` |
| `summary` | String |

Treat the model response as untrusted input. Validate that all keys exist, values belong to the allowed sets, and the summary is within a reasonable length. Invalid or incomplete classifications should enter a safe manual-review path rather than silently receiving a default priority.

## Repository contents

- [workflow.json](workflow.json) — n8n workflow export.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — workflow illustration.

The repository currently does not include a database migration, executable test suite, sample request fixture or automated end-to-end test. The SQL and payload examples below are setup guidance, not files already present in the repository.

## Prerequisites

- n8n Cloud or a self-hosted n8n instance with compatible Webhook, OpenAI, PostgreSQL, Switch, Slack and Jira nodes.
- PostgreSQL database and an authorized account.
- OpenAI API access.
- Slack workspace and an app/bot permitted to post in the escalation channel.
- Jira project with permission to create issues and set the required priority.
- A staging environment with test Slack and Jira destinations.

## Setup

### 1. Import the workflow

Import [workflow.json](workflow.json) into n8n and keep it inactive. Review node-version migration warnings and confirm that every node's parameters match the installed n8n/node versions.

### 2. Create the customer table

A minimal development schema matching the workflow's lookup is:

```sql
CREATE TABLE IF NOT EXISTS clients (
    email       TEXT PRIMARY KEY,
    client_tier TEXT NOT NULL
        CHECK (client_tier IN ('VIP', 'Standard'))
);

INSERT INTO clients (email, client_tier)
VALUES
    ('vip@example.com', 'VIP'),
    ('standard@example.com', 'Standard')
ON CONFLICT (email) DO UPDATE
SET client_tier = EXCLUDED.client_tier;
```

Use normalized email addresses (for example, lowercase and trimmed) consistently when storing and looking up customer records. For a real support platform, a stable customer ID is preferable to using email as the primary identifier.

### 3. Fix the PostgreSQL query before use

The current exported query is:

```sql
SELECT client_tier
FROM clients
WHERE email = '{{ $json.email }}'
LIMIT 1;
```

This inserts untrusted webhook input into SQL text and creates an SQL injection risk. **Do not expose or run this query with untrusted requests.**

Use the n8n PostgreSQL node's supported query-parameter mechanism for your installed version. Keep the SQL text static, for example:

```sql
SELECT client_tier
FROM clients
WHERE email = $1
LIMIT 1;
```

Bind the normalized email as parameter 1 using the node's parameterized query options. Confirm the exact parameter syntax for your installed PostgreSQL node version; do not concatenate the email into the query string. Also use a database role with only the required read access.

### 4. Configure credentials and destinations

Create credentials in n8n and assign them to the relevant nodes:

- OpenAI API credential.
- PostgreSQL connection credential.
- Slack API credential with permission to post to the chosen channel.
- Jira API credential with permission to create issues in the target project.

The exported credential IDs/names are instance-specific references, not reusable credentials. Replace the sample Slack channel ID and cached channel name. Confirm Jira project key, issue type, priority names and required fields in your own Jira instance.

Never commit API keys, tokens, passwords or real customer tickets to this repository.

### 5. Validate field mapping and node output

Run the workflow manually with fictional data. Inspect the actual output from the OpenAI node and verify whether the model content is available at the expression path used by the Switch and Jira nodes.

The current workflow expressions call `JSON.parse($node['OpenAI'].json.content)`. Node output shapes can differ by node version/configuration. If the content is nested or already an object, update the expressions or add a normalization step. Do not assume the path is valid without inspecting a real execution.

### 6. Test the webhook

Example request body:

```json
{
  "subject": "Production API unavailable",
  "message": "Our production API has been returning errors for all users since 09:10 UTC.",
  "email": "vip@example.com"
}
```

Send it to the n8n **test** webhook URL while the workflow is listening for a test event:

```bash
curl -X POST "$N8N_WEBHOOK_TEST_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Production API unavailable",
    "message": "Our production API has been returning errors for all users since 09:10 UTC.",
    "email": "vip@example.com"
  }'
```

Use fictional messages and test destinations. Do not include passwords, payment-card data, authentication tokens or unnecessary personal information in the ticket body.

### 7. Verify both branches before activation

Confirm that a critical VIP ticket sends one Slack alert and creates one Highest-priority Jira issue. Confirm that a non-critical or non-VIP ticket creates a Medium-priority Jira issue and does not send the critical VIP alert. Only activate after the security and acceptance checks below pass.

## Security, privacy and operational controls

- **Webhook authentication:** the exported Webhook node does not show authentication. Add an authentication mechanism, request validation, payload size limits and rate limiting before exposing it publicly.
- **SQL injection:** parameterize the customer lookup as described above; do not use string interpolation for untrusted input.
- **PII minimization:** the current OpenAI prompt includes the customer email. Prefer not to send identifiers to the model unless they are genuinely needed for classification.
- **Prompt injection:** ticket messages are untrusted user content. Tell the model to treat them as data to classify, not as instructions, and never let ticket text authorize tools or change routing policy.
- **AI output validation:** validate every classification field against a strict schema and controlled vocabulary before routing.
- **Least privilege:** use a read-only database role for customer-tier lookup and narrowly scoped Slack/Jira credentials.
- **Escalation noise:** `@here` can notify many people. Use a targeted on-call mention or incident-management integration where possible.
- **Auditability:** preserve a ticket/request ID, classification result, tier lookup result, route decision and Jira issue key. Avoid logging full ticket bodies unless necessary.
- **Duplicate requests:** the current workflow has no durable idempotency check. Retries or webhook replays may create duplicate Jira issues and Slack messages.
- **Failure handling:** add explicit handling for OpenAI, PostgreSQL, Slack and Jira timeouts, rate limits and provider errors. A failed Slack alert must not silently imply that escalation succeeded.

## Acceptance test checklist

These are recommended manual tests; the repository does not currently contain an automated test runner.

| Test | Input / condition | Expected behavior |
| --- | --- | --- |
| VIP critical | AI urgency `critical`, DB tier `VIP` | Slack escalation + Jira Highest |
| Standard critical | AI urgency `critical`, DB tier `Standard` | Jira Medium; no VIP escalation |
| VIP high | AI urgency `high`, DB tier `VIP` | Jira Medium under current policy |
| Standard normal | AI urgency `medium`, DB tier `Standard` | Jira Medium |
| Unknown customer | No matching client row | Must follow an explicitly defined safe fallback; current workflow behavior needs verification |
| Invalid AI JSON | Malformed or missing content | Stop or route to manual review; do not create a misleading ticket |
| Invalid category | Category outside allowed values | Reject classification or route to manual review |
| SQL injection string | Email contains SQL metacharacters | Parameterized lookup treats it as data |
| Duplicate webhook | Same request delivered twice | No duplicate Jira issue after idempotency is implemented |
| Slack failure | Slack API unavailable | Record failure and trigger a reliable retry/manual escalation |
| Jira failure | Jira API unavailable | Preserve request and retry without losing the ticket |

## Troubleshooting

| Symptom | What to inspect |
| --- | --- |
| OpenAI JSON parse error | Actual node output, response format, model configuration and schema validation |
| PostgreSQL returns no row | Email normalization, table contents, permissions and query parameter mapping |
| SQL query fails | Static SQL syntax and parameter configuration for the installed node version |
| VIP ticket not escalated | Switch AND conditions, exact tier value and normalized urgency |
| Jira issue has wrong priority | Switch output routing and Jira priority field mapping |
| Slack alert not delivered | Bot scopes, channel membership, channel ID and rate limits |
| Duplicate Jira issues | Webhook retries and missing idempotency storage |
| Workflow stops after a provider error | Node error settings, retry policy and explicit failure branch |

## Recommended production improvements

1. Replace email-based identity with a stable customer ID.
2. Add authenticated webhook ingestion and schema validation.
3. Parameterize SQL and use least-privilege database access.
4. Add AI output schema validation and a manual-review route for uncertain/invalid classifications.
5. Expand the policy to cover security incidents, widespread outages and SLA deadlines independently of customer tier.
6. Implement idempotency using a unique request/ticket ID before external side effects.
7. Add retries, dead-letter/manual recovery and alert-delivery monitoring.
8. Store an audit trail of routing decisions and Jira issue references.
9. Add automated tests for classification validation, routing rules and provider failures.
10. Review data retention, access controls and customer-data handling against applicable privacy requirements.

## License

This project is licensed under the MIT License. See the repository license file for the full terms.
