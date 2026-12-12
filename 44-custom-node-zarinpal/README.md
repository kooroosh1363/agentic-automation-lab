# n8n Custom Node: Zarinpal Payment Gateway

![Project](https://img.shields.io/badge/Project-44%20of%2050-6F42C1)
![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71)
![Language](https://img.shields.io/badge/Language-TypeScript-3178C6)
![Domain](https://img.shields.io/badge/Domain-Payments-critical)
![Status](https://img.shields.io/badge/Status-Reference%20Implementation-orange)

A TypeScript-based n8n custom node demonstrating payment-request creation, payment verification, and retrieval of unverified Zarinpal transactions through the Zarinpal IPG v4-style API.

**Project 44** in the Agentic Automation Lab series.

> **Important — not production-ready:** This is a reference implementation, not a complete payment-processing system. The source currently has important gaps around response validation, amount-unit certainty, duplicate verification, transaction idempotency, and error handling. Do not connect it to a live checkout or use it to grant goods/services until the provider contract and the production-readiness items in this document have been independently validated and implemented.

## Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Build](#build)
- [Install in n8n](#install-in-n8n)
- [Configure credentials](#configure-credentials)
- [Operations](#operations)
- [Input and output contracts](#input-and-output-contracts)
- [Payment lifecycle and safe orchestration](#payment-lifecycle-and-safe-orchestration)
- [Error handling and known implementation behavior](#error-handling-and-known-implementation-behavior)
- [Security checklist](#security-checklist)
- [Verification plan](#verification-plan)
- [Known limitations](#known-limitations)
- [Production-readiness roadmap](#production-readiness-roadmap)
- [Troubleshooting](#troubleshooting)
- [License and contribution notes](#license-and-contribution-notes)

## Overview

The **Zarinpal** node exposes three operations:

| Operation | Purpose | API endpoint in source |
|---|---|---|
| Create Payment | Request a payment and return an authority | `POST /request.json` |
| Verify Payment | Verify an authority against an amount | `POST /verify.json` |
| Get Unverified Payments | Retrieve payments awaiting verification | `POST /unverified.json` |

The Merchant ID and environment are stored in an n8n credential named **Zarinpal API**. The node selects a production or sandbox API base URL based on that credential.

The implementation processes each incoming n8n item in sequence and returns one output item for each successful operation/input item. When **Continue On Fail** is enabled in n8n, caught errors are returned as an `{ "error": "..." }` item.

## Features

- Three payment-related operations in one custom node.
- Production and sandbox environment selection through credentials.
- Merchant ID kept out of ordinary node parameters.
- Configurable callback URL and description for payment creation.
- Optional StartPay URL fields in create-payment output.
- A local mapping for selected Zarinpal error codes.
- Compatibility with standard n8n item-based execution patterns.

These are source-level capabilities, not a claim that the integration has passed live-provider certification or production testing.

## Architecture

```mermaid
flowchart TD
    A[n8n input items] --> B[Zarinpal node]
    B --> C[Read credential]
    C --> D{Environment}
    D -->|Production| E[Production API base]
    D -->|Sandbox| F[Sandbox API base]
    E --> G{Operation}
    F --> G
    G -->|Create Payment| H[POST request.json]
    G -->|Verify Payment| I[POST verify.json]
    G -->|Get Unverified| J[POST unverified.json]
    H --> K[Map authority and fee fields]
    I --> L[Map verification and reference fields]
    J --> M[Map unverified payment list]
    K --> N[n8n output items]
    L --> N
    M --> N
    H -. caught error .-> O{Continue On Fail?}
    I -. caught error .-> O
    J -. caught error .-> O
    O -->|Yes| P[Output error item]
    O -->|No| Q[Fail execution]
```

### API base URLs currently defined in source

| Environment | Base URL |
|---|---|
| Production | `https://api.zarinpal.com/pg/v4/payment` |
| Sandbox | `https://sandbox.zarinpal.com/pg/v4/payment` |

The node appends the operation-specific endpoint to this base URL. Confirm current endpoint, authentication, request, response, and sandbox behavior against the official Zarinpal documentation before deployment: [Zarinpal Developer Documentation](https://docs.zarinpal.com/).

## Repository structure

```text
44-custom-node-zarinpal/
├── credentials/
│   └── ZarinpalApi.credentials.ts
├── nodes/
│   └── Zarinpal/
│       ├── Zarinpal.node.ts
│       └── zarinpal.svg
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── tsconfig.json
└── README.md
```

The package metadata registers the compiled node and credential entry points under `dist/`. The build script compiles TypeScript and copies the SVG asset into the compiled node directory.

## Requirements

- Node.js and npm compatible with the package's TypeScript and n8n dependencies.
- A self-hosted n8n instance that supports the custom-node interfaces used here.
- A Zarinpal Merchant ID appropriate to the selected environment.
- Outbound HTTPS access from the n8n runtime to the Zarinpal API.
- A callback endpoint reachable by the payment provider and by the system that handles the callback.
- A durable application datastore for orders, payment attempts, and verification state. The node itself does not provide this datastore.

The package currently declares `n8n-workflow` and `n8n-core` using wildcard dependency versions. Pin and test a supported n8n compatibility range before distributing the package.

## Build

Run from the project directory:

```bash
cd 44-custom-node-zarinpal
npm ci
npm run build
```

The build script runs the TypeScript compiler and then copies `nodes/Zarinpal/zarinpal.svg` into `dist/nodes/Zarinpal/`.

For development-time compilation:

```bash
npm run dev
```

The watch command recompiles TypeScript when files change. It does not restart n8n or automatically reload an installed custom node.

### Package scripts

| Script | Current behavior |
|---|---|
| `build` | Runs `tsc` and copies the SVG asset |
| `dev` | Runs TypeScript in watch mode |

There is currently no dedicated `test`, `lint`, or standalone `typecheck` script in `package.json`.

## Install in n8n

Build the package before loading it. Use the installation method supported by your n8n version and deployment.

### Custom extensions directory

Set `N8N_CUSTOM_EXTENSIONS` to the absolute path of this project directory in the environment that starts n8n, then restart n8n.

**PowerShell**
```powershell
$env:N8N_CUSTOM_EXTENSIONS = "C:\path\to\agentic-automation-lab\44-custom-node-zarinpal"
npm run build
# Start or restart n8n from this PowerShell session.
```

**Linux/macOS**
```bash
export N8N_CUSTOM_EXTENSIONS="/absolute/path/to/44-custom-node-zarinpal"
npm run build
# Start or restart n8n from this shell.
```

For Docker deployments, the package must exist or be mounted inside the n8n container. A path that exists only on the host is not sufficient.

After restart, confirm that both the **Zarinpal** node and **Zarinpal API** credential type appear in the n8n editor. Review startup logs if either is missing.

## Configure credentials

1. In n8n, open **Credentials** and create **Zarinpal API**.
2. Enter the Merchant ID issued for the intended environment.
3. Choose **Production** or **Sandbox (Zarin-Gate)**.
4. Save the credential.
5. Add the **Zarinpal** node and select this credential.

The credential definition contains:

| Field | Type | Default | Notes |
|---|---|---|---|
| Merchant ID | String | Empty | Expected to be a Zarinpal Merchant ID |
| Environment | Options | Production | Production or Sandbox |

The current credential source defines Merchant ID as a regular string field, not a password-masked field. Treat it as sensitive configuration: restrict credential access and never commit it to source control.

Use separate credentials for sandbox and production. Do not switch a live workflow to production until the full payment lifecycle has been tested safely.

## Operations

### 1. Create Payment

Creates a payment request.

**Parameters**

| Parameter | Type | Required | Current default |
|---|---|---:|---|
| Amount (Toman) | Number | Yes | 1000 |
| Callback URL | String | Yes | Empty |
| Description | String | No | Empty |
| Return Start Pay URL | Boolean | No | true |

The source sends a POST request to `/request.json` with:

```json
{
  "merchant_id": "configured-merchant-id",
  "amount": 1000,
  "callback_url": "https://example.com/payment/callback",
  "description": "Order payment"
}
```

The example values are illustrative only. Do not use a real Merchant ID in documentation or workflow exports.

**Current output mapping**

```json
{
  "authority": "AUTHORITY_FROM_PROVIDER",
  "code": 100,
  "fee": 0,
  "expiryTime": 0,
  "startPayUrl": "https://www.zarinpal.com/pg/StartPay/AUTHORITY_FROM_PROVIDER",
  "sandboxStartPayUrl": "https://sandbox.zarinpal.com/pg/StartPay/AUTHORITY_FROM_PROVIDER/ZarinGate"
}
```

The two URL fields are included when **Return Start Pay URL** is enabled. The current implementation returns both URL variants regardless of the selected credential environment. This is a known risk; do not blindly pass either field to customers without selecting and validating the correct environment in downstream logic.

### 2. Verify Payment

Verifies a payment authority.

**Parameters**

| Parameter | Type | Required | Notes |
|---|---|---:|---|
| Authority | String | Yes | Authority returned by Create Payment |
| Amount (Toman) | Number | Yes | Must match the original request amount |

The source sends a POST request to `/verify.json` with:

```json
{
  "merchant_id": "configured-merchant-id",
  "authority": "AUTHORITY_FROM_PROVIDER",
  "amount": 1000
}
```

**Current output mapping**

```json
{
  "verified": true,
  "refId": 123456,
  "code": 100,
  "cardPan": "MASKED_CARD_VALUE",
  "cardHash": "PROVIDER_CARD_HASH",
  "fee": 0
}
```

The `verified` field is currently calculated only as `response.data.code === 100`. The node does not implement a separate idempotency store or a durable duplicate-callback state machine.

### 3. Get Unverified Payments

Requests the provider's unverified-payment list through `POST /unverified.json`.

The current source maps the response data to a single output item:

```json
{
  "count": 1,
  "payments": [
    {
      "authority": "AUTHORITY_FROM_PROVIDER",
      "amount": 1000,
      "date": "PROVIDER_DATE_VALUE"
    }
  ]
}
```

The implementation expects `response.data` to be an array. Validate the actual response shape against the current provider contract before relying on this operation.

## Input and output contracts

The node uses n8n's incoming items as the iteration unit. Operation parameters are read for each input item, and the selected operation is executed for that item.

Practical implications:

- Multiple input items can create multiple payment requests if the node is configured for Create Payment.
- Avoid accidentally connecting a multi-item stream to Create Payment; use a deliberate one-order/one-request design.
- Keep the original internal order ID and payment attempt ID in the surrounding workflow or durable datastore.
- The current output mapping does not automatically copy all incoming fields into each output item.
- The current implementation does not explicitly set `pairedItem` metadata on returned items. Validate downstream item linking if later nodes use expressions that reference earlier nodes.

## Payment lifecycle and safe orchestration

A browser redirect or callback query is **not proof of successful payment**. Treat the callback as a signal to initiate server-side verification.

A safer high-level design is:

```mermaid
sequenceDiagram
    participant Shop as Checkout / Shop
    participant DB as Order Database
    participant N8N as n8n Workflow
    participant ZP as Zarinpal
    Shop->>DB: Create order and payment attempt (PENDING)
    Shop->>N8N: Request payment creation
    N8N->>ZP: Create Payment
    ZP-->>N8N: Authority
    N8N->>DB: Persist authority against order/attempt
    Shop->>ZP: Customer completes checkout
    ZP-->>Shop: Redirect to callback
    Shop->>N8N: Callback authority + local order reference
    N8N->>DB: Load pending attempt and expected amount
    N8N->>ZP: Verify authority + exact stored amount
    ZP-->>N8N: Verification result
    N8N->>DB: Atomically record verified state and reference
    DB-->>Shop: Fulfil only once after durable PAID transition
```

Recommended controls around this node:

1. Create an immutable internal order/payment-attempt ID before requesting payment.
2. Persist the authority, amount, currency unit, environment, and order association.
3. On callback, load the expected amount from trusted storage; do not trust an amount supplied by the browser.
4. Verify server-to-server using the original authority and exact amount.
5. Make the transition to paid atomic and idempotent in the order datastore.
6. Fulfil the order only after the durable paid transition succeeds.
7. Handle already-verified or duplicate callbacks as a distinct business state, not as a second fulfilment.
8. Reconcile pending and unverified transactions with a scheduled process and an auditable operator workflow.

The custom node alone does not implement these controls.

## Error handling and known implementation behavior

The source includes a local error-code dictionary for selected provider codes, including `-9`, `-10`, `-11`, `-12`, `-15`, `-16`, `-22`, `-30`, `-50`, and `-54`.

Current request handling follows this general pattern:

- If `response.errors` is truthy, the node throws a `NodeOperationError`.
- If `continueOnFail()` is enabled, the caught error is returned as `{ "error": "message" }`.
- Otherwise, the execution fails.

### Important empty-array issue

The current code checks `if (response.errors)`. In JavaScript, an empty array is truthy:

```js
Boolean([]) === true
```

If the provider returns `errors: []` to mean no errors, this check may incorrectly treat a successful response as an error. The response contract should be checked and the implementation changed to validate the documented error shape (for example, a non-empty array or a documented error code).

### Other response assumptions

The node accesses fields such as `response.data.authority`, `response.data.code`, and `response.data.ref_id` without runtime schema validation. It also maps `(response.data || []).map(...)` for unverified payments. Malformed or changed provider responses may therefore produce unclear runtime failures.

### Error mapping is not a substitute for provider validation

The local dictionary is an application-maintained mapping. Keep unknown provider codes visible in diagnostics and review the official API documentation when the provider changes its response contract. Do not assume the dictionary is exhaustive or permanently current.

## Security checklist

- Store Merchant IDs in n8n credentials; never hard-code them in node parameters, code, or workflow notes.
- Restrict who can view and edit production credentials and payment workflows.
- Use HTTPS callback endpoints and validate callback inputs.
- Do not treat callback parameters or browser redirects as trusted payment confirmation.
- Avoid logging full provider payloads, card metadata, tokens, or unnecessary personal data.
- Keep sandbox and production credentials and workflows separate.
- Store order/payment state in a durable datastore with access controls and audit history.
- Redact sensitive values from error messages and support exports.
- Rotate credentials if exposed and review n8n execution-data retention settings.
- Confirm that downstream fulfilment is idempotent.

## Verification plan

There is no dedicated automated test suite or test script in the current package. The following is a test plan, **not a record of tests already passed**.

- [ ] `npm ci` completes from a clean checkout.
- [ ] `npm run build` completes successfully.
- [ ] The node and credential load in the intended n8n version.
- [ ] Production and sandbox credentials select the expected API base URL.
- [ ] Create Payment maps a valid success response correctly.
- [ ] Create Payment handles an empty `errors` array correctly.
- [ ] Create Payment handles provider errors and malformed/missing `data`.
- [ ] Verify Payment handles success, already-verified, amount mismatch, and invalid authority responses.
- [ ] Get Unverified handles empty, valid, and malformed response data.
- [ ] Amount values are validated for finite, positive, provider-accepted values.
- [ ] The exact amount unit is confirmed against the current provider contract.
- [ ] StartPay URL selection cannot send sandbox customers to production or vice versa.
- [ ] Continue On Fail output is safe, useful, and does not leak sensitive values.
- [ ] Duplicate callbacks cannot trigger duplicate fulfilment.
- [ ] Restart, timeout, retry, and provider-unavailable scenarios are exercised.
- [ ] Downstream n8n item linking behaves as expected.
- [ ] A reconciliation process can identify pending and unverified transactions.

Record the tested n8n version, provider environment, test date, and observed result for each item.

## Known limitations

1. No automated unit or integration tests are included in the current package.
2. The `response.errors` truthiness check can mis-handle an empty array.
3. API response objects are accessed without runtime schema validation.
4. The amount UI label says Toman, but the source sends the entered number unchanged; verify the current provider's required unit and do not assume a conversion occurs.
5. Create Payment returns both production-style and sandbox-style StartPay URL fields when enabled, independent of the selected environment.
6. Verification treats only code `100` as `verified: true`; duplicate/already-verified semantics are not modeled as a durable payment state.
7. No internal order ID, transaction ID, or idempotency key is created or persisted by the node.
8. Continue On Fail returns only an error message and loses structured operation/provider context.
9. The unverified-payment operation assumes `response.data` is an array.
10. Incoming item fields and explicit `pairedItem` metadata are not preserved in the mapped output.
11. Merchant ID is configured as a regular string field rather than a password-masked field.
12. The package uses wildcard n8n dependency versions and has no declared tested compatibility matrix.
13. The build copies an SVG asset, but the current checked-in `zarinpal.svg` is empty (0 bytes); a valid icon should be added.
14. No publish or production-deployment verification is included in the repository evidence.

## Production-readiness roadmap

Prioritize the following before considering real-money usage:

### Priority 0 — correctness and financial safety
- Correctly interpret the provider's documented `errors` response shape.
- Confirm and document the exact amount unit and enforce finite/positive/range validation.
- Select one environment-aware payment redirect URL.
- Validate all API response shapes before accessing nested fields.
- Define duplicate verification and already-verified behavior explicitly.
- Require durable order/authority/amount association and atomic, idempotent fulfilment in the surrounding system.

### Priority 1 — reliability and operations
- Add automated unit tests with representative provider fixtures.
- Add integration tests against the official sandbox.
- Return structured, redacted errors with operation and provider status context.
- Add safe timeout/retry policy that does not create duplicate payment requests.
- Preserve or deliberately document n8n item-linking behavior.
- Add reconciliation guidance for pending/unverified payments.

### Priority 2 — packaging and maintenance
- Replace the empty SVG with a valid node icon.
- Pin supported n8n dependency versions and test a compatibility matrix.
- Add lint, test, and type-check scripts plus CI.
- Review package contents, licensing consistency, and release process before publishing.

## Troubleshooting

| Symptom | Checks |
|---|---|
| Node is not visible in n8n | Rebuild, verify the custom extension path, restart n8n, and inspect startup logs |
| Credential type is missing | Confirm the compiled credential entry is registered and available to the n8n installation |
| Provider authentication fails | Check Merchant ID, selected environment, and current provider requirements |
| Payment request fails | Inspect the provider error code and confirm amount, callback URL, and description constraints |
| Verification reports false | Check the provider response code and ensure the original authority and exact stored amount are used |
| Customer is redirected to the wrong payment page | Review both returned StartPay URL fields and enforce environment-aware selection downstream |
| Successful response is treated as an error | Inspect the response's `errors` value; an empty array is truthy in the current implementation |
| Build fails while copying icon | Confirm the source SVG exists; note that the current file is empty and should be replaced with valid SVG content |
| Workflow creates multiple payment requests | Check the number of incoming items and ensure one intended request per order/payment attempt |

## License and contribution notes

The package metadata currently declares **MIT**. Confirm that the repository's license file and project-level licensing policy agree before redistributing or publishing the package.

Contributions should include focused changes, tests for payment and failure paths, and updated documentation. Never include real Merchant IDs, customer data, or payment credentials in commits, fixtures, screenshots, or issue reports.

## References

- [Zarinpal Developer Documentation](https://docs.zarinpal.com/)
- [n8n Custom Nodes Documentation](https://docs.n8n.io/integrations/creating-nodes/)

---

**Repository:** https://github.com/kooroosh1363/agentic-automation-lab  
**Project path:** `44-custom-node-zarinpal/`  
**Package:** `n8n-nodes-zarinpal`  
**License declared in package metadata:** MIT
