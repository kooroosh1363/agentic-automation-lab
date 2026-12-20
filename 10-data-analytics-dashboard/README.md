# Project 10 — Data Analytics Dashboard with AI Insights

![Level](https://img.shields.io/badge/Level-Foundation-6C757D)
![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71)
![Status](https://img.shields.io/badge/Status-Educational%20Reference-64748B)

An educational n8n workflow exploring weekly business reporting with Google Sheets, an external metrics API, JavaScript KPI calculations, AI-generated insights, Telegram alerts, Slack reports, email, and a Google Sheets dashboard.

> **Deployment boundary:** The committed workflow is a **reference example**, not a working production analytics system. The current graph does not reliably combine the three data sources and the KPI Code node makes incompatible assumptions about input shapes. Do not rely on its financial metrics or AI forecasts until the pipeline is corrected and validated.

## Workflow overview

![Existing workflow diagram](screenshots/workflow-diagram.png)

```mermaid
flowchart TD
  A[Monday 08:00 schedule] --> B[Google Sheets: SalesData]
  A --> C[Google Sheets: MarketingData]
  A --> D[HTTP: External Metrics]
  B --> E[Calculate KPIs]
  C --> E
  D --> E
  E --> F[AI Data Analysis]
  F --> G{risk_level = high?}
  G -->|Yes| H[Telegram risk alert]
  G -->|No| I[Slack weekly report]
  H --> I
  I --> J[Email management report]
  J --> K[Append AnalyticsDashboard]
```

**Read this diagram as the exported connection graph, not a guarantee of correct aggregation.** The three incoming connections do not constitute an explicit all-inputs Merge/aggregation barrier.

## Components and configuration

| Node | Current configuration | What must be checked |
|---|---|---|
| Weekly Schedule | Cron `0 8 * * 1` | Runs Monday at 08:00 in the effective n8n workflow timezone. |
| Fetch Sales Data | Google Sheets `SalesData`, getAll | Replace `YOUR_GOOGLE_SHEET_ID`, configure credentials, and validate records. |
| Fetch Marketing Data | Google Sheets `MarketingData`, getAll | Validate period, spend, visitors and conversions. |
| Fetch External Metrics | GET `https://api.example.com/analytics/metrics` | This is a placeholder endpoint, not a live configured data source. |
| Calculate KPIs | Code node | Currently has critical array-shape and divide-by-zero risks. |
| AI Data Analysis | GPT-4 prompt requests insights, forecasts and risk level | No structured-output validation or calibrated forecast evaluation. |
| Check Risk Level | String equality against `high` | Missing/unknown values are not handled explicitly. |
| High Risk Alert | Telegram notification on high-risk branch | Alert precedes dashboard persistence. |
| Slack Report | Weekly report to `#analytics-reports` | Receives both regular and high-risk routes. |
| Email Report | Management email after Slack | Email failure prevents dashboard append. |
| Save to Dashboard | Google Sheets append to `AnalyticsDashboard` | There is no uniqueness constraint for the week/run. |

The workflow contains a single Slack and email sequence following the risk decision. **High-risk executions are intended to pass through Telegram first and then the same Slack/email path.**

## Critical implementation audit

### 1. Source fan-in is not a reliable join

`Weekly Schedule` fans out to Sales, Marketing and External HTTP nodes. All three connect directly to `Calculate KPIs`. A Code node with multiple incoming branches does **not automatically receive a single, validated bundle of all three sources**. Depending on execution and item context, the Code node may be triggered from different source branches; the references to other nodes may not yet be available.

**Recommended correction:** complete all fetches, normalize outputs, and join using explicit Merge/wait logic or a dedicated orchestration stage before calculating KPIs. Verify behavior with the actual n8n version.

### 2. Sales input is treated as an array but read as one object

The existing Code node assigns:

```js
const salesData = $input.first().json;
const totalRevenue = salesData.reduce(
  (sum, row) => sum + parseFloat(row.revenue || 0), 0
);
const totalOrders = salesData.length;
```

In n8n, `$input.first().json` is normally the JSON payload of **one input item**, not an array of rows. Calling `reduce()` on that object can throw. If the Code node is triggered by another incoming branch, the first input may not be sales data at all.

**Suggested pattern after a confirmed sales-only normalization step:**

```js
const salesRows = $input.all().map(item => item.json);
const revenues = salesRows.map(row => Number(row.revenue));
if (revenues.some(value => !Number.isFinite(value) || value < 0)) {
  throw new Error('Invalid sales revenue');
}
const totalRevenue = revenues.reduce((sum, value) => sum + value, 0);
const totalOrders = salesRows.length;
const avgOrderValue = totalOrders > 0 ? totalRevenue / totalOrders : null;
```

This snippet is **illustrative** and assumes each input item represents one validated sale. It is not a drop-in replacement for the entire multi-source Code node.

### 3. Marketing totals and divisions are not safe

The workflow reads `$('Fetch Marketing Data').first().json`, so only the first marketing row is considered. It then uses `conversions / visitors`, `spend / conversions` and `(revenue - spend) / spend` without guarding denominators.

Potential results include `Infinity`, `NaN`, misleading numbers or `toFixed()` values that appear numeric but are strings. A resilient KPI contract must define aggregation across a specific week, numeric conversion, zero-denominator behavior and units. Missing values should remain `null` or a documented unavailable state, never silently become business facts.

### 4. Weekly data is not actually scoped to a week

The schedule runs weekly, but the Google Sheets nodes use `getAll` with no date filters. The Code node labels the result `period: 'Weekly'` without filtering the underlying rows. A weekly KPI requires an explicit inclusive/exclusive date window and a consistent timezone, ideally with the period start and end persisted in the output.

### 5. AI interpretations and forecasts are unverified

The model receives the computed KPIs and is asked to produce trends, anomalies, a next-week forecast, a risk level and recommendations. No historical baseline, backtesting, forecast confidence interval, or reproducible anomaly rule is established by this workflow. The subsequent expressions repeatedly call `JSON.parse(...message.content)` and assume valid array and string fields.

Before enabling external notifications, validate AI output against a strict schema and keep **deterministic calculations separate from AI narrative**. Never treat an AI forecast as an audited financial projection.

### 6. Notification-before-persistence creates recovery gaps

Both routes reach Slack → email → Google Sheets append (the high-risk route includes Telegram first). If a notification succeeds but a later step fails, the dashboard may not be updated. A retry can send another alert or duplicate weekly report. Use a durable run ledger and record channel-specific send receipts; persist computed KPIs before notifications.

## Intended KPI definitions

| Metric | Calculation | Edge-case policy |
|---|---|---|
| Total revenue | Sum of validated order revenue in period | Specify currency and refund handling. |
| Total orders | Count unique eligible order IDs in period | Deduplicate cancelled/retried events. |
| Average order value | Revenue / eligible orders | Return `null` when orders = 0. |
| Conversion rate (%) | Conversions / visitors × 100 | Return `null` when visitors = 0. |
| Customer acquisition cost | Eligible marketing spend / acquired customers | Do not assume `conversions` = new customers; return `null` for zero denominator. |
| ROI (%) | (attributable return − cost) / cost × 100 | Define attribution and return basis; do not call revenue-minus-marketing-spend overall ROI without qualification. |

The current exported workflow simplifies several of these definitions. A validated production metric requires agreed business semantics, not only arithmetic.

## Proposed normalized reporting contract

```json
{
  "run_id": "weekly-2026-W51-demo",
  "period_start": "2026-12-14T00:00:00Z",
  "period_end_exclusive": "2026-12-21T00:00:00Z",
  "currency": "USD",
  "sources": {
    "sales": "SUCCESS",
    "marketing": "SUCCESS",
    "external": "SUCCESS"
  },
  "kpis": {
    "total_revenue": 12000,
    "total_orders": 80,
    "average_order_value": 150,
    "conversion_rate_percent": 4.2,
    "customer_acquisition_cost": 30,
    "marketing_return_on_spend_percent": null
  },
  "risk_status": "REVIEW_REQUIRED",
  "notification_status": "NOT_SENT"
}
```

All values are **synthetic examples**, not observed results. The present workflow does not emit this contract. Store individual provider receipts and warnings alongside it when implementing a durable reporting system.

## Recommended architecture (future version)

```mermaid
flowchart TD
  A[Schedule or replay by run ID] --> B[Determine week window]
  B --> C[Fetch and validate all sources]
  C --> D{All required sources available?}
  D -->|No| E[Persist degraded or failed run]
  D -->|Yes| F[Normalize, deduplicate, and join by period]
  F --> G[Calculate deterministic KPIs]
  G --> H[Validate units and reconcile totals]
  H --> I[Persist immutable run and KPI results]
  I --> J[Generate optional AI narrative]
  J --> K[Validate schema and risk policy]
  K --> L[Send approved channel notifications]
  L --> M[Persist delivery receipts]
  E --> M
```

## Setup and controlled test runbook

1. Import [`workflow.json`](workflow.json) into a disposable n8n environment; keep it inactive.
2. Create or authorize Google Sheets tabs named `SalesData`, `MarketingData` and `AnalyticsDashboard`. Update `YOUR_GOOGLE_SHEET_ID` in all three nodes.
3. Configure a permitted test analytics API endpoint and verify the response format, timeout and authentication.
4. Ensure the effective timezone matches the Monday 08:00 schedule.
5. Fix the source fan-in and array-vs-object assumptions **before** testing the current KPI node.
6. Test with two sales rows, two marketing rows and a known external API payload. Reconcile expected arithmetic manually.
7. Test empty sales, empty marketing, zero visitors, zero conversions, zero spend, negative/malformed numbers and currency mismatches.
8. Configure OpenAI, a private Telegram destination, a private Slack channel, and an authorized SMTP test address.
9. Validate the parsed AI response and confirm the high-risk versus ordinary routing paths.
10. Inspect the dashboard write and message counts; verify one intended weekly run record and no duplicate notifications.

**Dashboard columns in the existing append node:** `week`, `total_revenue`, `total_orders`, `avg_order_value`, `conversion_rate`, `cac`, `roi`, `risk_level`, `forecast`, `trends`, `insights`, `generated_at`.

## Failure and acceptance matrix

| Test case | Expected behavior after hardening |
|---|---|
| Three source branches complete in different orders | KPI computation runs only after deliberate source synchronization. |
| Sales source returns multiple items | All eligible records included exactly once. |
| No sales records | No `reduce` error; AOV is explicitly unavailable. |
| No visitors, conversions or spend | No division-by-zero, `NaN` or infinite values. |
| Source API unavailable | Run is marked degraded/failed; no misleading success report. |
| Duplicate order IDs | Revenue and order count follow documented deduplication. |
| Wrong reporting dates | Out-of-period records excluded. |
| Malformed AI JSON | Persist KPIs; narrative goes to review rather than breaking whole run. |
| High-risk case | Telegram plus normal report delivery attempted with receipts. |
| Email fails after Slack succeeds | Preserve partial delivery and avoid blindly repeating Slack. |
| Retry same weekly run | Upsert/uniqueness prevents duplicate reports or dashboard rows. |

These are **proposed test objectives**, not a record of passed automated or end-to-end integration tests.

## Security and maintenance

Use least-privilege Google Sheets, OpenAI, Slack, Telegram, SMTP and API credentials; keep all secrets in n8n's credential store. Limit analytics data shared with third-party AI providers and recipients, especially customer-level information. Define retention and audit rules, protect financial reports from unauthorized viewers, and verify source data lineage. Review n8n/node version compatibility before deployment.

## Project files

- [workflow.json](workflow.json) — original workflow export, unchanged by this documentation update.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — existing overview image.

**Scope:** This commit changes documentation only. No workflow nodes, credentials, external spreadsheets, or published reports are modified.
