# Exercise 4: Price Monitoring — Competitor Tracking with AI

![Level](https://img.shields.io/badge/Level-Foundation-6C757D)
![Platform](https://img.shields.io/badge/Platform-n8n-orange)
![Status](https://img.shields.io/badge/Status-Configuration%20Required-yellow)

An **n8n learning workflow** illustrating scheduled competitor-price collection, historical storage in Google Sheets, AI-assisted analysis, and notification through Telegram and email.

> **Important:** This is a configurable example, **not a production-ready or verified price scraper**. The exported workflow contains a placeholder competitor URL, credentials/IDs and expressions that require validation against a real site's response and your installed n8n node versions. Do not activate unattended until you have completed the checks below.

## Workflow at a glance

![Workflow Diagram](screenshots/workflow-diagram.png)

The included [workflow.json](workflow.json) defines these nodes:

| Stage | n8n node | Purpose |
| --- | --- | --- |
| 1 | Daily Schedule | Runs on a `0 9 * * *` cron schedule |
| 2 | Scrape Competitor Prices | HTTP request to the configured product URL |
| 3 | Get Price History | Reads rows from a Google Sheets tab |
| 4 | AI Price Analysis | Sends current/previous price context to OpenAI |
| 5 | Check Significant Changes | Routes potential alerts |
| 6 | Telegram Alert / Email Alert | Sends notifications |
| 7 | Save to History | Appends the price and analysis output |

**Scheduling:** `0 9 * * *` means 09:00 in the workflow's effective timezone, not necessarily your local timezone. Confirm the n8n instance/workflow timezone before enabling the schedule.

## Prerequisites

- A working n8n installation with compatible HTTP Request, Google Sheets, OpenAI, Telegram and Send Email nodes.
- Access to a permitted, stable competitor price source (ideally an official API or structured feed).
- Google Sheets access to a spreadsheet you own or are authorized to edit.
- Credentials for your chosen OpenAI model, Telegram bot and SMTP provider.
- An explicit understanding of rate limits, allowed scraping behavior and any data-protection requirements.

Keep all access tokens, passwords and API keys in **n8n credentials** or a secure secrets store. Never commit live credentials or customer information to this repository.

## Setup

1. **Import:** In n8n, import [workflow.json](workflow.json) and inspect any node migration warnings. Keep the workflow inactive during setup.
2. **Price source:** Replace `https://example-competitor.com/products` in **Scrape Competitor Prices** with a source you have permission to access. Check the actual response format in the node's test output.
3. **Normalize data:** Add or configure a parsing/normalization step *before* price comparison. The exported JSON does **not** contain a dedicated parser that converts arbitrary HTML into per-product prices. Aim for a predictable list of items with stable `product_id`, `currency`, `price` and `observed_at` fields.
4. **History sheet:** Create a Google spreadsheet with a tab called `PriceHistory` and these columns, matching the current append node:

   | date | prices | analysis |
   | --- | --- | --- |
   | ISO timestamp | JSON string of the captured price data | AI output or error/status notes |

   Replace `YOUR_GOOGLE_SHEET_ID` in **both** Google Sheets nodes with the real spreadsheet ID; authorize the appropriate Google credential.
5. **Historical comparison:** The existing **Get Price History** node fetches sheet rows, but the exported workflow does **not** explicitly join those rows to the latest scraped product identifiers or construct the `current_prices` and `previous_prices` fields referenced by the AI prompt. Add that matching/aggregation logic and test it before interpreting any change percentage.
6. **AI analysis:** Select an available model and bind the OpenAI credential. Require a predictable structured response, validate it before parsing, and handle missing, malformed or non-JSON responses.
7. **Alert channels:** Replace `YOUR_TELEGRAM_CHAT_ID`, `alerts@yourcompany.com` and `manager@yourcompany.com`; configure Telegram and SMTP credentials. Send test messages to your own destination first.
8. **Condition check:** Verify that **Check Significant Changes** actually evaluates a numeric count `> 0`. The exported IF node uses a string `isNotEmpty` condition on a length expression; this should not be relied upon as a correct numeric threshold without testing or correction.
9. **Activate only after testing:** Use manual executions with known sample prices, inspect each node output, then enable the schedule.

## Suggested comparison contract

Before asking an AI model for a narrative explanation, calculate price changes deterministically with validated numbers:

```json
{
  "product_id": "SKU-123",
  "currency": "USD",
  "previous_price": 100,
  "current_price": 88,
  "change_percent": -12,
  "is_significant": true
}
```

For nonzero previous prices:

```text
change_percent = ((current_price - previous_price) / previous_price) * 100
is_significant = abs(change_percent) > 10
```

A **12% decrease** is `-12`%; an increase is positive. The example's prose describes changes above 10%, but the implementation should decide explicitly whether alerts are for **drops only** or for **both increases and decreases**. Ignore or flag zero, missing, nonnumeric and mismatched-currency values instead of dividing or silently comparing incomparable prices.

Use AI for **interpretation and recommendations**, not as the sole source of numeric prices or arithmetic decisions. Keep the original observed values for auditing.

## Before production use: important limitations

The current exported workflow is a teaching artifact and has several known integration gaps:

- **HTTP response is not a price parser.** An HTTP response (especially an HTML page) does not automatically produce normalized `current_prices`.
- **The latest and previous prices are not explicitly paired.** The prompt refers to `current_prices` and `previous_prices`, but the exported nodes do not prepare those fields.
- **AI output shape is assumed.** Downstream expressions call `JSON.parse(...message.content)`; the actual output shape may differ by model/node version or contain invalid JSON.
- **The significance condition needs correction/testing.** The exported IF condition is not a clearly defined numeric comparison.
- **History writes may duplicate.** Both alert branches feed **Save to History**, while the false branch also feeds it; depending on execution semantics, multiple rows can be written for one run. Consolidate branches or implement an idempotent write strategy.
- **No comprehensive failure handling.** Timeouts, API rate limits, parsing errors, empty sheets, partial alert failures and retries need explicit handling.
- **No live execution guarantee.** This documentation review does not establish that imports, external integrations or alerts succeed in a real n8n instance.

For a production adaptation, add validated source parsing, deterministic matching/calculation, a single history-writing path, explicit error/retry handling, deduplication by product and observation time, and monitoring for failed runs.

## Verification checklist

- [ ] The source URL is authorized and returns usable data.
- [ ] Product IDs, currency and numeric price fields are normalized.
- [ ] Initial run with no history succeeds without a false alert.
- [ ] Unchanged price results in no alert.
- [ ] A change of exactly 10% follows the intended boundary rule.
- [ ] A decrease greater than 10% triggers the intended alert.
- [ ] A price increase is handled according to the documented policy.
- [ ] Zero/missing prices and currency mismatches are safely handled.
- [ ] Malformed AI responses do not crash notification expressions.
- [ ] Telegram and email tests reach only approved recipients.
- [ ] One scheduled observation creates at most one intended history entry.
- [ ] Retry behavior does not generate duplicate alerts.
- [ ] Workflow timezone and schedule are verified.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| HTTP node fails | URL validity, permission, authentication, rate limits and network access |
| No usable prices | Page format changed; add a parser or use a structured data feed |
| Empty/incorrect history | Spreadsheet ID, tab name, permissions, column mapping and product matching |
| AI parsing error | Node output shape, model selection, JSON validation and missing fields |
| False or missing alerts | Numeric IF condition, change-sign policy and threshold boundary |
| Duplicate sheet rows | Multiple incoming branches, retries and missing idempotency keys |
| No scheduled run | Workflow active state, timezone and n8n scheduler health |

## Graph-level audit: alert fan-out and history integrity

The following observations are based on the committed `workflow.json`, not on live execution results.

| Exported connection | Observed implication |
|---|---|
| `Check Significant Changes` true output → **Telegram Alert** and **Email Alert** | Both notifications are parallel branches, not an ordered sequence. One notification may succeed while the other fails. |
| Telegram Alert → **Save to History** | Successful Telegram branch can independently append a history row. |
| Email Alert → **Save to History** | Successful email branch can independently append another history row. |
| `Check Significant Changes` false output → **Save to History** | The non-alert path also writes a row. |

**Important:** On an alerting execution, two successful notification branches may cause **two history append operations**. The current workflow has no explicit join or run-level deduplication before persistence, so do not interpret sheet row count as the count of monitored observations. Conversely, a failed notification can prevent its branch from reaching the history node. A reporting system must distinguish observations, notification attempts, and delivery receipts.

### Misleading significance check

The IF node uses a string `isNotEmpty` operation on the expression `JSON.parse($json.message.content).significant_changes.length`. The intended rule is **number of qualifying changes greater than zero**, but the exported condition does not explicitly compare a number with zero. In particular, string conversion of the number `0` can produce nonempty text. This needs an explicit numeric IF expression, such as testing a validated array's `.length > 0`, followed by a controlled test with empty and nonempty arrays.

### History is currently not a normalized price database

The `Save to History` node stores `prices` as `JSON.stringify($('Scrape Competitor Prices').item.json)`, which can include the full HTTP response metadata rather than a normalized, per-product price list. Meanwhile, `Get Price History` outputs sheet rows, but there is no node that extracts the latest saved record per product or calculates a prior/current pair. As a result, **neither the AI prompt's current_prices/previous_prices nor a reproducible price-change percentage is established by the graph**.

Recommended canonical observation:

```json
{
  "observation_id": "SKU-123:2026-12-15T09:00:00Z",
  "product_id": "SKU-123",
  "source_url": "https://example.org/product/sku-123",
  "observed_at": "2026-12-15T09:00:00Z",
  "currency": "USD",
  "price": 88.0
}
```

Use a stable product identifier and an observation timestamp; store the original source evidence separately if needed. Never mix prices in different currencies without an explicit conversion policy, and do not divide by a zero or missing baseline.

## Suggested safe processing design

```mermaid
flowchart TD
    A[Scheduled fetch] --> B[Validate source response]
    B --> C[Parse product IDs, prices, currencies]
    C --> D[Load prior observation by product]
    D --> E[Calculate numeric price changes]
    E --> F[Persist one observation per product and run]
    F --> G{Validated significant change?}
    G -->|No| H[Finish without alert]
    G -->|Yes| I[Generate optional AI narrative]
    I --> J[Validate narrative and recipient policy]
    J --> K[Send alerts with delivery receipts]
    K --> L[Record per-channel outcome]
```

The diagram is a **proposed next iteration**, not functionality already present in the export. Persisting observations before notification ensures the price evidence remains available even if Telegram, email, or the model provider fails. A uniqueness constraint such as `(product_id, observed_at, source_id)` makes retries less likely to produce duplicate observations; true concurrency safety requires a transactional datastore.

## Operator runbook and failure matrix

| Scenario | What to inspect | Recommended response |
|---|---|---|
| Schedule did not run at expected time | Effective workflow timezone and cron `0 9 * * *` | Verify the timezone setting, then perform an authorized controlled run. |
| Source returned HTML rather than prices | HTTP `fullResponse` body and content type | Add a compliant parser or prefer an official structured feed. |
| Sheet is empty on first run | `Get Price History` result and downstream item count | Define a seed-baseline path; do not fabricate a previous price. |
| AI output is malformed or fields absent | OpenAI output path and JSON schema | Fail closed on alerting; preserve the raw observation for review. |
| 0 significant changes triggers alerts | IF `isNotEmpty` string condition | Replace with numeric `length > 0` after array validation. |
| Two history rows for one schedule | Both alert branches feed the append node | Consolidate before persistence, or write once upstream. |
| Telegram succeeds but email fails | Per-branch n8n execution and provider response | Record partial delivery; retry only the failed channel with deduplication. |
| Price change is unexpectedly large | Parsing, unit, currency, source and prior product match | Quarantine the observation until verified. |

### Release checklist

- [ ] Authorized source and stable parse contract confirmed.
- [ ] Request timeouts, rate limits, and source-change detection in place.
- [ ] Normalized product identifiers and currency-specific numeric prices validated.
- [ ] Empty-history bootstrap behavior defined.
- [ ] Prior/current values joined deterministically, not inferred by the model.
- [ ] Correct numeric threshold, including exactly 10%, tested.
- [ ] One history write per intended observation, even on alert fan-out.
- [ ] Telegram and email outcomes tracked independently.
- [ ] A persistent retry/incident queue exists for delivery failures.
- [ ] Secrets, recipient permissions and price-data retention reviewed.
- [ ] Tested failure injection covers API, Sheets, model, and notification outages.

These checks are a plan, **not passed tests**. No deployment, live scrape, or integration run is claimed.

## Files

- [workflow.json](workflow.json) — n8n export (requires configuration and validation).
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — existing workflow illustration.

## Responsible use

Respect website terms, robots/access policies, rate limits and applicable law. Prefer authorized APIs or feeds; do not bypass access controls. Store only the minimum necessary data and avoid inserting secrets or personal information into AI prompts or notification logs.

---

**Documentation scope:** This README describes the workflow as found in the repository and distinguishes intended behavior from functionality that still requires implementation or testing. It does not modify the exported workflow.
