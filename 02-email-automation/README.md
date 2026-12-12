# Project 02 — Daily Order Processing & Email Automation

![Level](https://img.shields.io/badge/Level-Foundation-6C757D)
![Platform](https://img.shields.io/badge/Platform-n8n-FF6D5A)
![Integrations](https://img.shields.io/badge/Integrations-Google%20Sheets%20%7C%20SMTP%20%7C%20Telegram-informational)
![Status](https://img.shields.io/badge/Status-Educational%20Reference-0A7EA4)

A scheduled n8n workflow that reads an Orders Google Sheet, filters rows marked `Pending`, sends a plain-text order-confirmation email, updates the matching row to `Sent`, and sends a Telegram message for each item that reaches the final node.

> **Project status:** Educational reference template. Credentials, spreadsheet mapping, recipient routing, and end-to-end behavior must be configured and tested before use. This is not a production-grade order-management or transactional email system.

## Business purpose

The workflow demonstrates a common back-office automation pattern:

1. Read operational records from a spreadsheet.
2. Select records that require action.
3. Send a customer-facing notification.
4. Update the source record after the notification step.
5. Notify an operator through a separate channel.

The important engineering lesson is that these steps are separate side effects. Google Sheets, SMTP, and Telegram do not participate in one shared transaction. A successful email does not guarantee that the status update or Telegram notification also succeeded.

## Workflow at a glance

```
Schedule Trigger (24-hour interval)
          |
          v
Get Orders from Sheets (Orders tab)
          |
          v
Filter Pending Orders (status = "Pending")
          |
          v
Send Confirmation Email
          |
          v
Update Order Status (match by order_id; set status = "Sent")
          |
          v
Send Report to Telegram (one item at a time)
```

![Workflow diagram](screenshots/workflow-diagram.png)

### Node responsibilities

| Node | Configured behavior | Operational note |
|---|---|---|
| `Schedule Trigger` | Runs on a 24-hour interval | It is not configured as a fixed local clock time. |
| `Get Orders from Sheets` | Reads records from the `Orders` tab | The spreadsheet ID and Google credential must be supplied after import. |
| `Filter Pending Orders` | Keeps rows whose `status` equals `Pending` | The comparison is exact; normalize case and whitespace in source data if needed. |
| `Send Confirmation Email` | Sends a plain-text email to `customer_email` | This is a real external side effect when SMTP is configured. |
| `Update Order Status` | Updates a row matched by `order_id` to `Sent` | Verify that the incoming `order_id` is used as the match value in your n8n version. |
| `Send Report to Telegram` | Sends a Telegram message after the update node | The current graph runs this node per incoming item; it is not a run-level summary. |

## Data contract

Create a Google spreadsheet with a worksheet named exactly `Orders`.

| Column | Required for intended behavior | Example | Notes |
|---|---:|---|---|
| `order_id` | Yes | `DEMO-1001` | Stable, unique row key; do not reuse IDs. |
| `customer_name` | Yes | `Test Customer` | Used in the greeting. |
| `customer_email` | Yes | `test@example.com` | Must be a valid, authorized test recipient. |
| `product` | Yes | `Demo Item` | Included in the confirmation. |
| `quantity` | Yes | `2` | Validate as a positive integer before live use. |
| `total` | Yes | `49.00` | The email template prefixes this value with a dollar sign. |
| `status` | Yes | `Pending` | Expected values are `Pending` and `Sent`. |

The current workflow does not validate required fields, email syntax, numeric values, currency, duplicate IDs, or allowed status transitions. The table above is the intended input contract, not a schema enforced by the exported workflow.

### Sample test rows

| order_id | customer_name | customer_email | product | quantity | total | status |
|---|---|---|---|---:|---:|---|
| DEMO-1001 | Test Customer | your-test-inbox@example.com | Demo Item | 2 | 49.00 | Pending |
| DEMO-1002 | Already Sent | your-test-inbox@example.com | Another Item | 1 | 15.00 | Sent |

Use an inbox you control. Never test with real customer addresses until the workflow has passed the acceptance checks below.

## Configuration and installation

### 1. Import the workflow

In n8n, use **Workflows → Import from File** and select `workflow.json`.

### 2. Configure Google Sheets

For both **Get Orders from Sheets** and **Update Order Status**:

- Replace `YOUR_GOOGLE_SHEET_ID` with the same spreadsheet ID.
- Select the worksheet named `Orders`.
- Attach a Google Sheets credential that has access to the spreadsheet.
- Confirm the account has only the access it needs.

The update node declares `order_id` as its matching column, while its explicit value mapping contains `status: Sent`. Inspect the imported node and a test execution to confirm that the incoming `order_id` is used as the match value. Do not assume this mapping works identically across all Google Sheets node versions.

### 3. Configure SMTP

In **Send Confirmation Email**:

- Select an SMTP credential authorized to send from the configured address.
- Replace the example sender address with the authorized sender.
- Confirm the recipient expression resolves to the intended test address.
- Verify sender-domain authentication and deliverability before live use.

The message is plain text. The current template inserts customer and order values directly into the message; it does not validate or normalize those values.

### 4. Configure Telegram

In **Send Report to Telegram**:

- Select a Telegram bot credential.
- Replace `YOUR_TELEGRAM_CHAT_ID` with the intended destination.
- Confirm the bot is allowed to post to that chat.
- Test the Markdown formatting with representative values.

The Telegram text currently contains `$json.length`. At this point in the graph, the node receives an individual item, not an array representing all processed orders. Therefore this expression is not a reliable count of the daily orders processed.

### 5. Review schedule and timezone

The Schedule Trigger is configured for an interval of 24 hours. It does not specify a particular daily wall-clock time. Review the workflow timezone and the instance timezone before activating it. If the business requirement is “run every day at 09:00 local time,” configure a daily cron/time trigger rather than relying on a 24-hour interval.

### 6. Run a controlled test

Keep the workflow inactive while configuring it. Use one test row with `Pending` status and one row with `Sent` status. Execute manually, inspect every node's input and output, and verify the spreadsheet and email results before activating the schedule.

## Execution semantics and side-effect ordering

The exported graph has this order:

```
Read rows
  → Filter Pending
  → Send email
  → Update row to Sent
  → Send Telegram message
```

This order has a consequential failure window:

| Failure point | Possible outcome | Retry risk |
|---|---|---|
| Before email | No confirmation sent | The pending row may be selected next run. |
| Email fails | Status update is not reached | The row remains pending; a later run may retry. |
| Email succeeds, Sheets update fails | Customer may receive email while row remains pending | A later run can send a duplicate email. |
| Email and update succeed, Telegram fails | Order may be marked Sent without an operator notification | The workflow has no separate notification-recovery path. |
| All nodes succeed | Email sent, status updated, Telegram message attempted | This still does not prove inbox delivery or customer receipt. |

There is no distributed transaction across these services. The status value `Sent` is a workflow marker written after the SMTP node completes; it is not proof that the recipient opened or received the message.

### Why exactly-once email is not guaranteed

The current design sends the email before recording the status update. If SMTP accepts the message but the following Google Sheets update fails, the source row can remain `Pending`. The next scheduled run may send the same confirmation again.

A stronger design needs a durable send ledger or idempotency mechanism, for example:

- a stable unique `order_id`;
- a persisted notification attempt ID;
- a state such as `EMAIL_PENDING`, `EMAIL_ACCEPTED`, `STATUS_SYNCED`;
- duplicate checks before sending;
- an operator-visible recovery path for uncertain SMTP outcomes.

Even with a ledger, SMTP acceptance and final mailbox delivery are different events. Avoid claiming exactly-once delivery unless the complete delivery contract supports it.

## Telegram reporting: current behavior vs. intended daily summary

The node is named **Send Report to Telegram**, but the connection graph places it directly after **Update Order Status**. n8n processes items through this path individually. The current workflow therefore sends a message for each item reaching the node, rather than aggregating all completed orders into one report.

The configured count expression `$json.length` does not calculate the number of orders in the entire execution. A correct daily report requires a separate aggregation step that receives the completed order records, calculates totals, and emits one summary item.

A future summary could include:

- number of orders selected;
- number of confirmation emails accepted by SMTP;
- number of status updates completed;
- number of failures requiring review;
- total order value, only if currency and numeric values are normalized.

Do not label a message “daily total” until the aggregation and counting logic is implemented and tested.

## Data integrity and spreadsheet rules

Google Sheets is acting as the workflow's source of truth in this example. That is convenient for a small demonstration, but spreadsheets allow manual edits and weak constraints.

Before live use, define:

- a unique, immutable `order_id`;
- a controlled status vocabulary;
- whether duplicate rows are rejected or handled;
- how blank or malformed values are treated;
- who may edit the Orders sheet;
- how manual corrections are audited;
- what happens when an order is cancelled or refunded.

The current filter selects only rows with status exactly equal to `Pending`. Values such as `pending`, `Pending `, `Ready`, or blank will not match the same way. Normalize source values or add explicit validation rather than relying on manual consistency.

The current workflow does not verify that an order is paid, approved, fulfilled, or eligible for confirmation. A row's presence in the sheet is not proof of payment or authorization.

## Error handling and recovery

The exported graph is a straight-through sequence. It has no dedicated retry branch, dead-letter queue, recovery workflow, or durable incident record.

Recommended operational policy:

1. Keep the original order row and stable identifier.
2. Record each notification attempt separately from the order's business status.
3. Do not reset a row to `Pending` blindly after an uncertain email outcome.
4. Distinguish a definite SMTP rejection from a network timeout where the provider may have accepted the message.
5. Retry only when the outcome is known to be safe or after an operator resolves the uncertain state.
6. Alert an operator when email succeeded but the sheet update failed.
7. Reconcile rows stuck in an intermediate state.

For a more robust workflow, use a state model such as:

```
PENDING
  → VALIDATED
  → EMAIL_ATTEMPTED
  → EMAIL_ACCEPTED
  → STATUS_UPDATED
  → COMPLETE

Failure paths:
  → RETRYABLE_FAILURE
  → NEEDS_REVIEW
```

This is a recommended design, not a state machine implemented in the current JSON.

## Security and privacy

Order records may contain customer names, email addresses, purchase details, and other personal information.

- Keep Google, SMTP, and Telegram credentials in n8n's credential manager.
- Never commit tokens, passwords, real spreadsheet IDs, or customer data.
- Restrict spreadsheet sharing to the smallest necessary group.
- Restrict the Telegram destination; avoid posting unnecessary customer personal data to broad channels.
- Use a dedicated sender identity and maintain SPF, DKIM, and DMARC configuration where applicable.
- Define retention for n8n execution data and spreadsheet records.
- Use synthetic data in screenshots, test executions, and issue reports.
- Apply access controls and audit changes to the source spreadsheet.
- Do not expose an order-processing workflow publicly without an authenticated intake and authorization model.

## Acceptance test plan

These are manual tests to run after importing the workflow. They are not claims that the repository has passed automated or live integration tests.

| Test | Setup | Expected observation |
|---|---|---|
| Pending row | One valid row with `Pending` | It reaches the email node. |
| Already-sent row | One valid row with `Sent` | It is filtered out. |
| Multiple pending rows | Two or more valid pending rows | Each item is processed; Telegram behavior is observed per item. |
| Missing email | Blank `customer_email` | Confirm failure is visible and no false success is recorded. |
| Invalid email | Malformed address | Confirm SMTP rejection/error behavior. |
| Duplicate order ID | Two rows share an ID | Confirm the update cannot modify an unintended row; ideally reject duplicates before processing. |
| Email failure | Use an invalid test SMTP setup | The row should not be marked Sent if the email node fails before the update. |
| Update failure after email | Use a controlled Sheets permission/mapping failure | Confirm the duplicate-send risk and recovery procedure. |
| Telegram failure | Use an invalid test chat configuration | Confirm the order status may already be Sent and that an operator can identify the missing notification. |
| Empty pending set | No rows have Pending status | Confirm how the execution ends when the filter emits no items. |
| Re-run | Run again after a successful update | Previously updated rows should no longer pass the Pending filter. |
| Timezone | Inspect scheduled execution time | Confirm it matches the intended operating window. |

Record the n8n version, node versions, test date, and actual result. Re-run this plan after upgrading n8n or changing Google Sheets node versions.

## Troubleshooting

| Symptom | Likely area to inspect |
|---|---|
| No rows are processed | Spreadsheet ID, worksheet name, Google credential, header names, and exact `Pending` value. |
| Email recipient is empty | Incoming item mapping and the `customer_email` column. |
| Email sends but row stays Pending | Google Sheets update mapping, `order_id` matching, and permissions. |
| Wrong row changes | Duplicate or blank `order_id` values; verify the match configuration. |
| Telegram sends multiple messages | Expected per-item behavior of the current graph; add aggregation for one daily summary. |
| Telegram count is wrong | `$json.length` is not a run-level count at this point in the workflow. |
| Workflow does not run at the expected clock time | The trigger is a 24-hour interval, not a fixed local-time schedule. |
| Previously emailed order is emailed again | The email may have succeeded while the status update failed. Inspect execution history and reconcile before retrying. |
| No Telegram message when there are no pending rows | The filter may emit no items, so downstream nodes may not execute. Add a separate zero-result reporting path if required. |

## Production-oriented improvement plan

Prioritize correctness before adding more integrations:

### Priority 1 — prevent incorrect or duplicate sends
1. Validate required fields, email format, positive quantity, non-negative total, and currency.
2. Reject blank or duplicate `order_id` values.
3. Add a durable notification ledger and idempotency check.
4. Represent uncertain SMTP outcomes as `NEEDS_REVIEW`, not automatically as retryable.
5. Verify the Google Sheets row-match behavior with the installed node version.

### Priority 2 — make operations observable
6. Add explicit success and failure branches for email, Sheets, and Telegram.
7. Persist a normalized result for every order and every side effect.
8. Add a run-level aggregation step for one accurate daily report.
9. Add a zero-pending-orders path.
10. Alert on stuck or partially completed records.

### Priority 3 — strengthen the platform
11. Move order state from a shared spreadsheet to a transactional database when volume or concurrency requires it.
12. Add controlled retries with backoff and a dead-letter/review queue.
13. Add access controls, retention rules, and audit history.
14. Add automated tests for mapping, filtering, failure windows, and duplicate suppression.
15. Pin and validate supported n8n/node versions.

## Suggested future architecture

```
Schedule
  → Read candidate orders
  → Validate + normalize
  → Check durable send ledger
  → Claim order for processing
  → Send confirmation
  → Persist provider/attempt result
  → Update order state
  → Aggregate run results
  → Send one operator summary
```

The claim/ledger step should use an atomic uniqueness constraint if concurrent executions are possible. A spreadsheet alone is not a strong locking mechanism.

## Repository files

- [workflow.json](workflow.json) — exported n8n workflow definition.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — workflow overview.

**Documentation scope:** This update documents the checked-in workflow and its limitations. It does not change workflow nodes, credentials, spreadsheet contents, SMTP configuration, Telegram settings, or any deployed service.

## License

No license file is included in this project directory. Follow the licensing terms of the parent repository and obtain authorization before redistributing or using the workflow commercially.
