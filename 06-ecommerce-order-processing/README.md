# 06 — E-commerce Order Processing with AI Fraud Review

![Level](https://img.shields.io/badge/Level-Foundation-6C757D) ![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71) ![Status](https://img.shields.io/badge/Status-Educational%20Reference-64748B)

An educational n8n workflow that accepts orders, checks basic fields, queries an inventory spreadsheet, asks an LLM for a fraud recommendation, and branches into a payment path or a security notification path.

> **Do not use with real payments or customers.** The exported workflow has no reliable payment confirmation, inventory reservation, idempotency, validated AI output, or authenticated webhook. This README documents what is present in `workflow.json`, not a tested checkout system.

## Architecture (current export)

![Workflow overview](screenshots/workflow-diagram.png)

```mermaid
flowchart TD
 A[POST /new-order] --> B{Validate Order}
 B -->|True| C[Google Sheets: Check Inventory]
 B -->|False| J[Respond to Webhook]
 C --> D[AI Fraud Detection]
 D --> E{AI recommendation equals approve?}
 E -->|Yes| F[Payment HTTP Request]
 F --> G[Update Inventory]
 G --> H[Send Confirmation Email]
 H --> I[Append Orders Sheet]
 E -->|No| K[Telegram Security Alert]
 K --> I
 I --> J
```

The label `Save to Database` in the graph refers to **Google Sheets append**, not a transactional database. The false validation path reaches the **same success-response node** as successful processing.

## Workflow nodes and actual behavior

| Node | Implementation | Limitation |
|---|---|---|
| Order Webhook | POST path `new-order`; response handled by a response node | No configured authentication or rate limiting. |
| Validate Order | Checks email and amount non-empty, amount greater than zero | No email-format, order-ID, product, quantity or ownership validation. |
| Check Inventory | Reads `Inventory` tab filtered by `product_id` | Does **not** compare requested quantity against available stock or reserve inventory. |
| AI Fraud Detection | GPT-4 prompt requests score, risk, flags, recommendation | Unvalidated free-form JSON and no independent deterministic risk policy. |
| Check AI Result | Parses `message.content` and compares `recommendation` to `approve` | Missing/malformed response can error; any other recommendation goes to security. |
| Process Payment | HTTP POST to an `example.com` payment URL | Placeholder only; no authenticated provider contract, success validation or idempotency key. |
| Update Inventory | Google Sheets update with `quantity = $json.quantity - 1` | Not based on ordered quantity; no confirmed matching-key input, atomic decrement or stock guard. |
| Send Confirmation Email | Sends static fulfillment promise | May receive payment/inventory node output instead of the original order fields. |
| Alert Security Team | Telegram message for non-approved recommendation | Uses potentially missing order fields after model output; no durable review queue. |
| Save to Database | Appends to `Orders` tab | Writes a questionable status expression and may lose order-field context. |
| Respond to Webhook | Returns a fixed `success` message | No distinct invalid, review, failed-payment or rejected response. |

## Intended intake contract (not enforced)

```json
{
  "order_id": "DEMO-0001",
  "customer_name": "Example Buyer",
  "customer_email": "buyer@example.com",
  "product_id": "SKU-001",
  "product_name": "Demo Product",
  "quantity": 2,
  "total_amount": 49.0
}
```

Use **only synthetic records** when testing. In many n8n Webhook configurations, the request body is available under `$json.body`. The current Validate Order expressions read `$json.customer_email` and `$json.total_amount` directly; inspect the actual input shape and normalize it before using downstream nodes.

### Suggested spreadsheet fields

- `Inventory`: `product_id`, `quantity` (with a unique product identifier and numeric nonnegative stock).
- `Orders`: `order_id`, `customer_name`, `customer_email`, `product_id`, `product_name`, `quantity`, `total_amount`, `fraud_score`, `risk_level`, `status`, `created_at`.

The exported workflow requires a real spreadsheet ID in three Google Sheets nodes. These columns are intended configuration, not database constraints.

## Important correctness and financial-safety findings

### 1. Inventory read is not an availability check

`Check Inventory` queries rows, but the graph has no `available >= requested` decision. A missing match can stop downstream processing because no items are emitted; a matching item still does not prove sufficient stock. There is no reservation or concurrency control.

### 2. Amount and order context can disappear

Each external node can replace the current `$json` item with its own response. `AI Fraud Detection` reads the output of `Check Inventory`, not a guaranteed canonical order object. `Process Payment` then reads `$json.total_amount` and `$json.order_id` after the AI response, where those fields may not exist. The email, Telegram, history append and webhook response also assume fields remain available after intermediate nodes. Preserve an explicitly normalized order object using stable references or a deliberate merge.

### 3. The payment URL is only a placeholder

`https://payment-gateway.example.com/api/charge` is not a configured payment provider. The workflow does not verify provider success status, charge ID, currency conversion, duplicate-charge prevention, or callback/webhook authentication. **Never treat an AI `approve` recommendation as authorization to charge a real customer.**

### 4. Inventory update can be wrong

The stock update uses `$json.quantity - 1`, which neither reads a trusted previous inventory value nor subtracts the requested order quantity. The Google Sheets update declares `product_id` as its match column but its explicit mapped values contain only `quantity`. Confirm the exact node behavior in the installed n8n version. Concurrent orders can oversell because Sheets does not provide a transactional stock decrement here.

### 5. Status may be falsely set to Approved

The Orders append uses `$('Check AI Result').item.json ? 'Approved' : 'Under Review'`. A nonempty item object is truthy on either routing branch, so it does not reliably distinguish approved and review cases. Write an explicit normalized routing result instead.

### 6. Invalid orders can receive a success response

The false output of `Validate Order` connects directly to `Respond to Webhook`, whose response is fixed as `status: success` and `Order processed successfully`. There is no separate validation-error response contract.

### 7. External effects precede durable recording

The approved route attempts payment, inventory change and email before the Orders append. The review route sends a Telegram alert before the append. Any later failure can leave an external action without an order record. Replays can create duplicate charges, notifications or rows.

## Suggested safe order state machine (not implemented)

```mermaid
flowchart TD
 A[Authenticated intake and strict validation] --> B[Persist order idempotency key]
 B --> C[Check and reserve stock atomically]
 C --> D[Validated fraud signals and human policy]
 D --> E{Decision}
 E -->|Review| F[Persist REVIEW_REQUIRED]
 E -->|Reject| G[Persist REJECTED]
 E -->|Approved and authorized| H[Create payment intent with idempotency]
 H --> I[Verify provider payment result]
 I --> J{Payment confirmed?}
 J -->|Yes| K[Commit inventory and order status]
 J -->|No or uncertain| L[Persist PAYMENT_PENDING or FAILED]
 K --> M[Send receipt once and persist delivery result]
```

Payment authorization and fraud assessment should be independently governed. For real payments, use a supported provider integration, keep payment credentials outside workflow exports, and verify the provider's server-side payment state before fulfillment.

## Controlled setup and manual verification

1. Import [`workflow.json`](workflow.json) into a disposable n8n instance; keep the workflow inactive.
2. Add an authorized test-only Google Sheet containing `Inventory` and `Orders` tabs; replace `YOUR_GOOGLE_SHEET_ID` in all three Sheet nodes.
3. Configure OpenAI and inspect the actual output path and JSON shape. Never place sensitive personal or payment details in the model prompt.
4. Configure a private test Telegram chat and a test-only SMTP sender/recipient.
5. Leave the payment URL as a nonfunctional placeholder or replace it **only with a provider-approved sandbox** after defining its response contract. Do not connect a real charge endpoint.
6. Test the n8n Webhook payload shape (`body` versus top-level fields) and normalize order fields.
7. Examine `Check Inventory` output, especially unknown product IDs and zero-stock results.
8. Exercise both `approve` and `review` classification outputs with synthetic data.
9. Check Orders row content, status, webhook response and per-node item context for both branches.
10. Keep the workflow disabled for real traffic until the release gates below are implemented and tested.

### Suggested acceptance cases

| Scenario | Required safe behavior in a future implementation |
|---|---|
| Missing customer email or invalid amount | Reject without calling AI or external services. |
| Missing product or insufficient stock | Reject or backorder without taking payment. |
| Invalid AI JSON, out-of-range score or unknown recommendation | Route to persistent manual review. |
| `review` or `reject` recommendation | Never charge based on model output. |
| Duplicate `order_id` | Return existing order state; do not create a second charge. |
| Payment times out after provider acceptance | Reconcile payment status before retrying. |
| Payment succeeds but stock update fails | Persist a recoverable partial state; do not blindly recharge. |
| Email fails after order confirmation | Retry only email through a delivery ledger. |
| Invalid intake routed to webhook response | Return a validation error, not success. |
| Approved and review branches | Store accurate, distinguishable status values. |

These are **test objectives, not passed tests**. The repository does not demonstrate end-to-end payment or inventory validation.

## Troubleshooting and operational risks

| Symptom | Likely cause |
|---|---|
| Validation fails for valid POST | Webhook body may be nested under `$json.body`. |
| AI receives stock row instead of order | Input to AI is Google Sheets output. |
| Charge payload lacks amount/order ID | The payment node reads the AI output item's `$json`. |
| Quantity becomes invalid or negative | Update expression uses an unexpected item and subtracts only one. |
| Review order recorded as Approved | Status expression tests object truthiness, not routing result. |
| Invalid request gets success JSON | False validation path shares the success response node. |
| Duplicate orders/charges after retry | No unique idempotency key or transaction ledger. |
| Customer sees an unsupported delivery promise | Confirmation template hardcodes `3-5 business days`. |

## Release gate before any real-money use

- [ ] Authenticated webhook and strict order schema with a stable unique ID.
- [ ] Explicit source-of-truth order context carried through every node.
- [ ] Stock check plus atomic reservation, requested-quantity validation, and concurrency safety.
- [ ] Strict model-output validation, deterministic rules, and review handling.
- [ ] Sandbox-tested payment provider contract, auth, currency, idempotency and reconciliation.
- [ ] Accurate state persistence **before** external side effects.
- [ ] Separate success, validation-error, pending-payment and review responses.
- [ ] Provider-result verification before customer confirmation or fulfillment.
- [ ] Durable audit trail and recoverable partial-failure states.
- [ ] Controlled retries, notifications and customer-data protections.
- [ ] Executed tests for duplicate orders, payment timeout, oversell and compensation.

## Project files

- [workflow.json](workflow.json) — original n8n export; unchanged by this documentation update.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — workflow illustration.

**Scope:** Documentation-only change. No payment calls, order processing, or deployed workflow changes are performed by this README.
