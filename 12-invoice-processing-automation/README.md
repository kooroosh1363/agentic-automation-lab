# Project 12 — Invoice Processing Automation

![Level](https://img.shields.io/badge/Level-Intermediate-0D6EFD)
![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71)
![Status](https://img.shields.io/badge/Status-Educational%20Reference-64748B)

An n8n learning project covering emailed invoice intake, Google Drive archiving, AI-assisted data extraction, purchase-order matching, review routing, and daily due-date reminders.

> **Scope and safety:** This is a reference workflow, not a validated accounts-payable system. Do not use it to authorize real financial obligations or payments. Its extraction, data handoff, duplicate detection and approval controls require implementation and testing.

## Architecture

![Workflow diagram](screenshots/workflow-diagram.png)

### Intake branch

~~~mermaid
flowchart TD
 A[IMAP Invoice email] --> B[Google Drive upload]
 B --> C[AI invoice extraction]
 C --> D[Read PurchaseOrders]
 D --> E[Match with PO]
 E --> F[Append InvoiceLog]
 F --> G{Approval required?}
 G -->|Yes| H[Email finance manager]
 G -->|No| I[Slack auto-approval alert]
~~~

### Reminder branch

~~~mermaid
flowchart TD
 A[Daily 09:00 schedule] --> B[Read InvoiceLog]
 B --> C[Check due dates]
 C --> D[Email finance team]
~~~

No actual payment execution or human approval callback is implemented. The reminder branch is independent of invoice intake.

## Node inventory

| Node | Checked-in configuration | Operational caveat |
|---|---|---|
| Email Trigger | IMAP `INBOX` with subject `Invoice` and downloaded attachments | No sender trust, attachment-type validation or duplicate control. |
| Save to Google Drive | Uploads binary field `attachment` | Other field names and multiple attachments are not handled. |
| OCR Invoice Extraction | Model ID `gpt-4-vision-preview`, prompt embeds binary data | No verified multimodal image/PDF transport or extracted-text stage. Check model availability. |
| Fetch Purchase Orders | Google Sheets `getAll` from `PurchaseOrders` | Its direct output does not retain the preceding AI response by default. |
| Match with PO | Code node reading `$input.first().json.message.content` | Expects model content despite receiving PO rows from Sheets. |
| Log Invoice | Appends to `InvoiceLog` | No uniqueness constraint and potential replacement of item context. |
| Check Approval Required | Switches on `$json.requires_approval` | Verify that the field survives the Sheets append. |
| Request Approval | Sends email to finance manager | Email is not an authenticated approve/reject mechanism. |
| Notify Auto-Approval | Slack message to finance channel | The label does not establish an authorized accounting approval. |
| Daily Payment Check | Cron `0 9 * * *` | Uses the n8n instance/workflow timezone. |
| Check Payment Due Dates | Compares JavaScript Dates | Can classify invoices due today as overdue. |
| Send Payment Reminders | Daily consolidated email | No send ledger, suppression or payment reconciliation. |

## Data requirements

Configure the three Google Sheets nodes with a real test spreadsheet ID instead of `YOUR_GOOGLE_SHEET_ID`.

The `PurchaseOrders` tab requires `po_number`, `vendor_name`, `total_amount`, `order_date` and `status`.

The `InvoiceLog` tab maps `invoice_id`, `invoice_number`, `invoice_date`, `due_date`, `vendor_name`, `total_amount`, `currency`, `matched_po`, `match_score`, `confidence_score`, `status`, `requires_approval`, `drive_url`, `received_at` and `processed_at`.

A proposed extraction object, for synthetic test data only:

~~~json
{
  "invoice_number": "DEMO-INV-001",
  "invoice_date": "2026-12-01",
  "due_date": "2027-01-10",
  "vendor_name": "Example Vendor",
  "total_amount": 110,
  "currency": "USD",
  "purchase_order_number": "DEMO-PO-001",
  "confidence_score": 95,
  "line_items": [{"description":"Demo part","quantity":2,"unit_price":50,"total":100}]
}
~~~

The export does not validate this schema. Currency, line totals, tax, invoice numbering, and vendor identity must be checked against trusted records.

## Critical implementation audit

### 1. Invoice and PO outputs are not joined

The graph runs `OCR Invoice Extraction → Fetch Purchase Orders → Match with PO`. The matching Code node starts with:

~~~js
const invoiceData = JSON.parse($input.first().json.message.content);
const purchaseOrders = $('Fetch Purchase Orders').all().map(item => item.json);
~~~

But `$input.first()` is the first **purchase-order row**, not a guaranteed model response. This can throw, and an empty PO sheet may emit no items so unmatched invoices disappear. Fix by persisting/normalizing invoice data, reading POs separately, and explicitly joining the datasets before matching.

### 2. Document extraction is not established

The AI prompt injects `$binary.attachment.data` after a Drive upload. Binary data is not necessarily text; the upload response may not preserve the original binary field. There is no PDF parser, page/image extraction, OCR validation, or readability fallback. Verify the supported model and correct multimodal data transport before relying on any extracted fields. Unreadable documents must enter manual review.

### 3. Matching heuristics are not financial controls

The present score table is:

| Matching result | Score |
|---|---:|
| PO number found, vendor and amount match | 100 |
| PO number found, vendor or amount matches | 70 |
| PO number found, neither matches | 50 |
| No PO match | 0 |

The amount comparison is `Math.abs(matchedPO.total_amount - invoiceData.total_amount) < 1`, i.e. **strictly less than one unit**, not inclusive ±1. It does not enforce currency equivalence, valid numerical input, tax treatment or line-item matching. The code uses model-reported `confidence_score >= 90` with score 100 to mark `auto_approved`. That confidence is not a verified probability and must not authorize an actual payment or binding approval.

### 4. No durable invoice identity or replay safety

`invoice_id` is built using `Date.now()`. A retried email can create a new ID, duplicate Drive upload, duplicate sheet row and duplicate finance notification. Add immutable invoice fingerprints and a uniqueness-backed ledger based on approved vendor identity, invoice number, currency, PO and source-file evidence.

### 5. Approval routing depends on a replaced item

`Log Invoice` sits between the matching code and the Switch, whose input is `$json.requires_approval`. Google Sheets may output different fields, making this branch fragile. Notifications also expect invoice fields to survive. Persist the canonical invoice record and pass its verified fields explicitly after appending.

### 6. Email does not implement an approval workflow

`Request Approval` asks a manager to approve or reject, but there is no authenticated decision callback, approver identity, approval timestamp, audit record, or transition into `approved` / `rejected`. Those states are referenced by the reminder logic without being implemented in the intake flow.

## Payment reminder date semantics

The daily script selects invoices with status `approved` or `auto_approved`, then compares `new Date(invoice.due_date)` with `new Date()`. A due date like `2026-12-25` is date-only, whereas today's timestamp includes a time; a due-today invoice may appear overdue depending on the timezone.

A production-ready reminder should compare calendar dates in the chosen business timezone. Define overdue as strictly before today; upcoming as today through the next three calendar days. Filter out paid, cancelled, disputed and on-hold records. Record reminder attempts and provider receipts to avoid repetitive unwanted messages.

## Controlled test setup

1. Import [workflow.json](workflow.json) into a disposable n8n instance; keep it inactive.
2. Configure a restricted IMAP test inbox with synthetic invoices only.
3. Replace `YOUR_GOOGLE_DRIVE_ID` and `YOUR_INVOICES_FOLDER_ID`; inspect the actual binary attachment key.
4. Replace `YOUR_GOOGLE_SHEET_ID`; create both tabs using the headers above.
5. Confirm a supported extraction model and proper file/image input format; add text extraction when necessary.
6. Fix the invoice/PO data join, including the zero-PO case, before attempting an end-to-end run.
7. Configure a private Slack test channel and restricted finance-manager SMTP inbox.
8. Check the output of `Log Invoice` and ensure invoice data remains available for the approval Switch.
9. Test date boundaries in the intended local timezone.
10. Do not send real payment/approval notifications until the release checklist below is satisfied.

## Recommended safer design

~~~mermaid
flowchart TD
 A[Validate invoice source and file] --> B[Persist received invoice with unique key]
 B --> C[Extract document text and evidence]
 C --> D{Valid and complete?}
 D -->|No| E[Manual-review queue]
 D -->|Yes| F[Load trusted vendor and PO records]
 F --> G[Deterministic amount and line-item matching]
 G --> H[Persist proposed match and review state]
 H --> I[Authorized finance decision]
 I --> J{Decision}
 J -->|Approved| K[Record approval and due date]
 J -->|Rejected| L[Record rejection and reason]
 J -->|Need corrections| E
 K --> M[Separate payment/reconciliation process]
 E --> N[Audited notifications]
 L --> N
 M --> N
~~~

This is a **proposed architecture**, not functionality implemented by `workflow.json`. Invoice approval and actual funds movement need separate authorization and audit controls.

## Verification matrix

| Scenario | Required safe result |
|---|---|
| Missing/unreadable attachment | Exception and review; no fabricated extraction. |
| No purchase orders | Invoice retained for review rather than lost. |
| AI malformed JSON or confidence missing | No automatic approval. |
| Invoice emailed twice | Deduplicated intake and notification. |
| Different PO currency | Never match purely by amount. |
| Amount differs by exactly 1 | Explicit boundary decision; not currently counted as a match. |
| Vendor mismatch with high AI confidence | No unreviewed approval. |
| InvoiceLog append fails | Recoverable invoice record and no blind replay. |
| Sheet output changes item fields | Approval routing still uses canonical invoice state. |
| Due yesterday, due today, due in three days | Correct date-only categorization. |
| Paid or disputed invoice | No unpaid-payment reminder. |
| Failed reminder email | Record provider error and retry only when safe. |

These are test objectives, **not evidence of tests already passed**.

## Troubleshooting

| Symptom | Inspect |
|---|---|
| AI gets no document text | Binary field, Drive output and missing text extraction stage. |
| Matching node throws on `message.content` | PurchaseOrders output replaced the model message. |
| No PO results stop workflow | Missing no-match branch. |
| Wrong approval branch | Whether Sheets append retained `requires_approval`. |
| Inaccurate automatic approval | Model confidence, currency, vendor and PO validations. |
| Due-today invoice appears overdue | Date-only vs timestamp comparison. |

## Security and operational controls

Invoices may contain private financial, tax and bank-account information. Use least-privilege credentials, restrict Drive/Sheets/Slack access, minimize logs, verify sender and document authenticity, and apply appropriate retention. Treat document content as untrusted AI input. Never accept updated bank-account/payment instructions merely because they appear in an invoice or LLM output; independently verify changes with the supplier.

## Production-readiness checklist

- [ ] Authenticated intake, attachment validation and invoice deduplication.
- [ ] Supported document extraction with source-page evidence.
- [ ] Explicit invoice/PO join, including empty and ambiguous matches.
- [ ] Type-safe currency, amount, tax and line-item validation.
- [ ] Trusted supplier identity and authorized PO reconciliation.
- [ ] Human finance approval; no model-only financial authorization.
- [ ] Durable invoice/decision/notification ledger and controlled retries.
- [ ] Correct timezone-safe date calculations and payment-state reconciliation.
- [ ] Executed integration and failure tests before live operations.

## Project files

- [workflow.json](workflow.json) — checked-in n8n export, unchanged.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — existing diagram.

**Change scope:** Documentation only. No live payment, invoice, credential or workflow was executed or modified.
